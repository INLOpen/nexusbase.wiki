## 1. บทนำ (Introduction)

หัวใจสำคัญของระบบ Query ใน NexusBase คือการนำ **Iterator Pattern** มาใช้อย่างกว้างขวาง รูปแบบการออกแบบนี้ช่วยให้เราสามารถเข้าถึงและประมวลผลข้อมูลที่จัดเก็บอยู่ในแหล่งต่างๆ (Memtable, SSTables) ได้อย่างมีประสิทธิภาพและเป็นมาตรฐานเดียวกัน โดยไม่ต้องเปิดเผยโครงสร้างภายในที่ซับซ้อนของแต่ละแหล่งข้อมูล

Iterator Pattern เปรียบเสมือน "สายพานลำเลียง" ที่ดึงข้อมูลออกมาทีละชิ้น (one-item-at-a-time) แทนที่จะโหลดข้อมูลทั้งหมดเข้ามาในหน่วยความจำในครั้งเดียว ซึ่งเป็นสิ่งจำเป็นอย่างยิ่งเมื่อต้องจัดการกับข้อมูลอนุกรมเวลาที่มีขนาดใหญ่มาก

## 2. Core Interface (`iterator.Interface`)

Iterator ทั้งหมดในระบบจะ implement interface พื้นฐานเดียวกัน:

```go
// core/iterator/iterator.go

type Interface interface {
    // Next advances the iterator to the next entry.
    // It returns false when the iteration is finished or an error has occurred.
    Next() bool

    // At returns the current key, value, entry type, and sequence number.
    // The returned slices are only valid until the next call to Next().
    At() ([]byte, []byte, core.EntryType, uint64)

    // Error returns any error that was encountered by the iterator.
    Error() error

    // Close releases any resources held by the iterator.
    Close() error
}
```

## 3. ประเภทของ Iterators ใน NexusBase

NexusBase ใช้ Iterator หลายประเภทที่สามารถ "ซ้อน" หรือ "ประกอบ" กันเพื่อสร้าง Query Pipeline ที่ซับซ้อนได้:

### 3.1. Base Iterators (ตัวอ่านข้อมูลพื้นฐาน)

*   **`memtableIterator`**: วนอ่านข้อมูลจาก `Memtable` (ข้อมูลในหน่วยความจำ)
*   **`sstableIterator`**: วนอ่านข้อมูลจากไฟล์ `SSTable` หนึ่งไฟล์บนดิสก์

### 3.2. MergingIterator (ตัวรวมข้อมูล)

นี่คือ Iterator ที่สำคัญที่สุดในระบบ Query
*   **วัตถุประสงค์:** รับ Base Iterators หลายๆ ตัว (จาก Memtable และ SSTable ทุกชั้น) เข้ามา แล้วรวมผลลัพธ์ให้กลายเป็นลำดับข้อมูลเดียวที่จัดเรียงตาม Key และ Sequence Number อย่างถูกต้อง
*   **กลไกการทำงาน:** ใช้โครงสร้างข้อมูลแบบ **Min-Heap** เพื่อดึงข้อมูลที่มี Key เล็กที่สุด (และ Sequence Number สูงสุดสำหรับ Key เดียวกัน) ออกมาจาก Iterator ทั้งหมดได้อย่างมีประสิทธิภาพ
*   **การจัดการข้อมูลซ้ำซ้อน:** `MergingIterator` จะส่งคืนข้อมูลเวอร์ชันล่าสุด (ที่มี Sequence Number สูงสุด) ออกมาก่อนเสมอ และข้ามเวอร์ชันที่เก่ากว่าของ Key เดียวกันไปโดยอัตโนมัติ

### 3.3. Decorator Iterators (ตัวตกแต่ง/ประมวลผล)

Iterator เหล่านี้จะ "ห่อหุ้ม" (wrap) Iterator ตัวอื่นเพื่อเพิ่มความสามารถในการประมวลผล:

*   **`Skipping...Iterator`**: ทำหน้าที่กรองข้อมูลที่ถูกลบ (Tombstone) ทั้งแบบ Point, Series, และ Range ออกไปจากผลลัพธ์
*   **`DownsamplingIterator`**: ทำหน้าที่รวมข้อมูลดิบให้กลายเป็นข้อมูลสรุปตามช่วงเวลา (เช่น ค่าเฉลี่ยรายนาที)
*   **`AggregatingIterator`**: ทำหน้าที่รวมข้อมูลทั้งหมดจาก Iterator ที่รับเข้ามาให้เหลือผลลัพธ์เพียงค่าเดียว (เช่น `sum`, `count` ของข้อมูลทั้งหมดในช่วงเวลาที่กำหนด)

## 4. การประกอบร่างเป็น Query Pipeline

พลังที่แท้จริงของ Iterator Pattern คือความสามารถในการประกอบ (Composability) เมื่อมีการ Query ข้อมูล ระบบจะสร้างสายพานการประมวลผลโดยการนำ Iterator มาต่อกันเป็นชั้นๆ

**ตัวอย่าง:** การ Query ข้อมูลสรุปรายนาที (`AGGREGATE BY 1m`)

```
                                       +-------------------------+
                                       |   Client Result Stream  |
                                       +-------------------------+
                                                  ^
                                                  |
                                +-----------------------------------+
                                |  MultiFieldDownsamplingIterator   | (Step 4: สรุปข้อมูลเป็นรายนาที)
                                +-----------------------------------+
                                                  ^
                                                  |
                                  +-------------------------------+
                                  |      MergingIterator          | (Step 3: รวมข้อมูลและคัดกรอง Tombstone)
                                  | (with Tombstone skipping logic) |
                                  +-------------------------------+
                                                  ^
                                                  |
           +--------------------------------------+--------------------------------------+
           |                                      |                                      |
+--------------------+                 +--------------------+                 +--------------------+
|  memtableIterator  | (Step 2)        | sstableIterator (L0) | (Step 2)        | sstableIterator (L1) | (Step 2)
+--------------------+                 +--------------------+                 +--------------------+
           ^                                      ^                                      ^
           |                                      |                                      |
    +------------+                       +------------------+                     +------------------+
    |  Memtable  | (Step 1: Data Source) | SSTable Files L0 | (Step 1)            | SSTable Files L1 | (Step 1)
    +------------+                       +------------------+                     +------------------+
```

## 5. ประโยชน์ที่ได้รับ

1.  **ประสิทธิภาพด้านหน่วยความจำ (Memory Efficiency):** ประมวลผลข้อมูลทีละรายการ ไม่จำเป็นต้องโหลดข้อมูลทั้งหมดซึ่งอาจมีขนาดใหญ่มากเข้ามาใน RAM
2.  **ลด Latency (Low Time to First Result):** Client สามารถเริ่มรับผลลัพธ์แรกได้ทันทีที่ Iterator ตัวบนสุดประมวลผลเสร็จ โดยไม่ต้องรอให้การ Query ทั้งหมดเสร็จสิ้น
3.  **ความยืดหยุ่นและการนำกลับมาใช้ใหม่ (Flexibility & Reusability):** สามารถสร้าง Query Pipeline ที่ซับซ้อนได้โดยการนำ Iterator พื้นฐานมาประกอบกัน ทำให้โค้ดสะอาดและง่ายต่อการบำรุงรักษา