## 1. บทนำ

เอกสารนี้อธิบายสถาปัตยกรรมของ **NexusBase**, ระบบฐานข้อมูลอนุกรมเวลา (Time Series Database - TSDB) ที่ถูกออกแบบมาเพื่อรองรับปริมาณการเขียนข้อมูลที่สูง (High Write Throughput) และการค้นคืนข้อมูลที่มีประสิทธิภาพ โดยมีหัวใจหลักคือความทนทาน (Durability) และความน่าเชื่อถือของข้อมูล (Reliability)

สถาปัตยกรรมหลักของ NexusBase ตั้งอยู่บนพื้นฐานของ **Log-Structured Merge-tree (LSM-tree)** ซึ่งเป็นโครงสร้างที่เหมาะสมอย่างยิ่งสำหรับ Workload ของข้อมูลอนุกรมเวลาที่ข้อมูลใหม่จะถูกเขียนเข้ามาอย่างต่อเนื่อง

## 2. ภาพรวมสถาปัตยกรรม

วงจรชีวิตของข้อมูลใน NexusBase เริ่มต้นจากการรับคำขอผ่าน gRPC Server, ผ่านเส้นทางการเขียน (Write Path) ที่รวดเร็ว, จัดเก็บลงดิสก์อย่างมีแบบแผน, และถูกค้นคืนผ่านเส้นทางการอ่าน (Read Path) ที่มีประสิทธิภาพ

```
[Client] -> gRPC Server -> [Write Path] -> [Read Path] -> [Client]
                               |                ^
                               |                |
                               V                |
                        +--------------+        |
                        |     WAL      |        |
                        +--------------+        |
                               |                |
                               V                |
                        +--------------+   +-------------------+
                        |   Memtable   |-->| Immutable         |
                        | (In-Memory)  |   | Memtables (Queue) |
                        +--------------+   +-------------------+
                               |                |
                               | (Flush)        |
                               V                |
                        +--------------+        |
                        | SSTable (L0) |        |
                        +--------------+        |
                               |                |
                               V (Compaction)   |
      +----------------------------------------------------------+
      | SSTables (L1, L2, ...) on Disk (Managed by LevelsManager)|
      +----------------------------------------------------------+
```

## 3. ส่วนประกอบหลัก (Component Breakdown)

### 3.1. ชั้นของการให้บริการ (Serving Layer)

*   **gRPC Server (`server/grpc_server.go`):** เป็นประตูหลักในการรับคำขอจาก Client ทั้งหมด ทำหน้าที่แปลง gRPC Request ไปเป็นการเรียกใช้ฟังก์ชันต่างๆ ของ Storage Engine และจัดการกับการ Streaming ผลลัพธ์กลับไปยัง Client นอกจากนี้ยังรองรับ:
    *   **TLS:** สำหรับการเชื่อมต่อที่ปลอดภัย
    *   **Health Checks:** ตรวจสอบสถานะของระบบ
    *   **Real-time Subscription:** จัดการ Subscriber และส่งข้อมูลอัปเดตผ่าน gRPC stream

### 3.2. แกนหลักการจัดเก็บข้อมูล (Storage Engine Layer)

แกนหลักของระบบที่รับผิดชอบการเขียน, อ่าน, และจัดการข้อมูลทั้งหมด

#### 3.2.1. เส้นทางการเขียน (Write Path)

ออกแบบมาเพื่อความเร็วสูงสุด โดยลดการทำงานที่คอขวดของดิสก์

1.  **Write-Ahead Log (WAL) (`internal/wal`):** ทุกการเขียน (`Put`) และการลบ (`Delete`) จะถูกบันทึกลงในไฟล์ Log บนดิสก์ก่อนเป็นอันดับแรกเสมอ เพื่อรับประกันว่าข้อมูลจะไม่สูญหายหาก Server เกิดล่ม (Durability)
2.  **การเข้ารหัส ID และดัชนี (ID Encoding & Indexing):**
    *   **String & SeriesID Stores (`internal/engine/string_store.go`, `internal/engine/series_id.go`):** เพื่อประสิทธิภาพสูงสุด, Metric และ Tag ที่เป็น String จะถูกแปลงเป็น ID ที่เป็น Integer (`uint32`) และจัดเก็บลงไฟล์ `string_mapping.log` อย่างถาวร ในทำนองเดียวกัน, Time Series แต่ละชุด (ที่ระบุโดย Metric ID และ Tag ID) จะได้รับ `SeriesID` (uint64) ที่ไม่ซ้ำกัน ซึ่งถูกจัดเก็บใน `series_mapping.log`
    *   **Tag Index (`internal/engine/tag_index_persistence.go`):** `SeriesID` จะถูกเพิ่มเข้าไปใน **Roaring Bitmap** ของแต่ละ Tag ที่เกี่ยวข้อง ซึ่งเก็บอยู่ในหน่วยความจำ (พร้อม Cache) ทำให้การค้นหาด้วย Tag (`GetSeriesByTags`) ทำได้อย่างรวดเร็วมาก
3.  **Memtable (`internal/memtable`):** ข้อมูลจะถูกเขียนลง `mutableMemtable` ซึ่งเป็น skiplist ที่จัดเรียงข้อมูลในหน่วยความจำ (In-memory) ทำให้การเขียนทำได้เร็วมาก
4.  **Flush Process (`internal/engine/engine_flush.go`):** เมื่อ `mutableMemtable` เต็ม มันจะถูกย้ายไปเป็น `immutableMemtable` และ Background Process จะนำข้อมูลในคิวนี้ไปเขียนลงไฟล์ **SSTable** บนดิสก์

#### 3.2.2. การจัดเก็บบนดิสก์ (On-Disk Storage)

1.  **SSTable (Sorted String Table) (`internal/sstable`):** เป็นไฟล์ข้อมูลถาวรที่เรียงลำดับตาม Key และไม่สามารถเปลี่ยนแปลงได้ (Immutable) มีโครงสร้างภายในที่ซับซ้อนเพื่อเพิ่มประสิทธิภาพการอ่าน:
    *   **Data Blocks:** ข้อมูล Key-Value จะถูกแบ่งเก็บเป็นบล็อกๆ และแต่ละบล็อกจะถูกบีบอัด (ค่าเริ่มต้นคือ ZSTD)
    *   **Index Block:** ดัชนีที่เก็บเฉพาะ Key แรกของแต่ละ Data Block และตำแหน่ง (Offset) ของบล็อกนั้นๆ ช่วยให้สามารถกระโดดไปยังบล็อกที่ต้องการได้อย่างรวดเร็ว (Sparse Index)
    *   **Bloom Filter:** โครงสร้างข้อมูลที่ช่วยกรองการค้นหาได้อย่างรวดเร็ว โดยสามารถบอกได้ว่า Key ที่ค้นหา "ไม่มี" อยู่ในไฟล์นี้แน่นอน ช่วยลด Disk I/O ที่ไม่จำเป็น
    *   **Footer:** ส่วนท้ายสุดของไฟล์ที่เก็บข้อมูลสำคัญ เช่น ตำแหน่งของ Index, Bloom Filter, Min/Max Key, และ Magic String
2.  **Levels Manager (`internal/levels`):** จัดการโครงสร้างของ SSTable ทั้งหมดในรูปแบบของ Level-based Compaction
    *   **Level 0 (L0):** SSTable ที่เพิ่งถูก Flush มาใหม่จะอยู่ที่นี่ ไฟล์ใน L0 อาจมีช่วง Key ที่ทับซ้อนกันได้
    *   **Level 1+ (L1+):** ไฟล์ใน Level ที่สูงขึ้นจะถูกจัดเรียงตาม Key และไม่มีการทับซ้อนกัน ทำให้การค้นหาทำได้เร็วขึ้นโดยใช้ Binary Search

#### 3.2.3. เส้นทางการอ่าน (Read Path)

1.  **Search Order:** ระบบจะค้นหาข้อมูลตามลำดับความสดใหม่เสมอ: `mutableMemtable` -> `immutableMemtables` (ใหม่ไปเก่า) -> `SSTables` (L0 ใหม่ไปเก่า, จากนั้น L1, L2, ...)
2.  **Iterator Chain (`internal/iterator`):** หัวใจของการ Query ที่ซับซ้อนคือสายของ Iterator ที่ทำงานร่วมกัน:
    *   **SSTableIterator/MemtableIterator:** Iterator ระดับล่างสุดที่อ่านข้อมูลจากแหล่งข้อมูลของตัวเอง
    *   **MergingIterator:** รวมข้อมูลจาก Iterator ทั้งหมดให้เป็นหนึ่งเดียว โดยจัดการเรื่องลำดับเวลาและเวอร์ชันของข้อมูล (Sequence Number) ให้ถูกต้อง
    *   **Skipping...Iterator:** กรองข้อมูลที่ถูกลบ (Point, Series, Range Tombstones) ออกไป
    *   **DownsamplingIterator:** รวมข้อมูลดิบให้เป็นหน้าต่างเวลา (Time Window) ตามที่ร้องขอ และคำนวณค่าสถิติเบื้องต้นสำหรับแต่ละหน้าต่าง
    *   **AggregatingIterator:** คำนวณผลลัพธ์สุดท้าย (เช่น `avg`, `sum`) จากข้อมูลที่ผ่านการ Downsampling หรือข้อมูลดิบ
    *   **QueryResultIterator:** Iterator ระดับบนสุดที่ Engine คืนค่าให้ Server ทำหน้าที่แปลงข้อมูลภายใน (ID-based) จาก Iterator ชั้นล่างให้เป็นโครงสร้างที่พร้อมใช้งานสำหรับ Client (`QueryResultItem` ที่มี Metric และ Tag เป็น String) และทำการกรอง Tag ตามที่ Client ร้องขอ

#### 3.2.4. กระบวนการเบื้องหลัง (Background Processes)

1.  **Compaction Manager (`internal/compaction`):** ทำงานเป็นระยะๆ เพื่อรวม SSTable หลายๆ ไฟล์เข้าด้วยกันเป็นไฟล์ใหม่ที่ใหญ่ขึ้น กระบวนการนี้จะช่วย:
    *   **ลบข้อมูลถาวร:** ข้อมูลที่ถูกทำเครื่องหมายลบ (Tombstone) จะถูกลบทิ้งอย่างถาวร
    *   **บังคับใช้นโยบายการเก็บข้อมูล (Retention Policy):** ข้อมูลที่เก่ากว่าระยะเวลาที่กำหนดจะถูกลบทิ้ง
    *   **จัดระเบียบข้อมูล:** ย้ายข้อมูลจาก Level ที่ต่ำกว่าไปยัง Level ที่สูงกว่า ทำให้โครงสร้างข้อมูลมีประสิทธิภาพคงที่ในระยะยาว
2.  **Flush Loop (`internal/engine/engine_flush.go`):** ตรวจสอบและนำ `immutableMemtables` ไปเขียนลง SSTable

## 4. รูปแบบข้อมูล (Data Model)

*   **Data Point:** ข้อมูลหนึ่งจุดในระบบถูกระบุด้วย `(metric, tags, timestamp, value)`
*   **Internal Key:** เพื่อให้สามารถจัดเรียงและค้นหาข้อมูลได้อย่างมีประสิทธิภาพ ข้อมูลทั้งหมดจะถูกแปลงเป็น Key-Value ภายใน โดยมีรูปแบบ Key ดังนี้:
    `<series_key_bytes><timestamp_bytes>`
    *   **`series_key_bytes`:** เป็นการเข้ารหัสแบบไบนารีของ Metric ID และ Tag ID ที่จัดเรียงแล้ว (`<metric_id><tag_count><tag_id_1><val_id_1>...`)
    *   **`timestamp_bytes`:** เป็น Timestamp (int64) ที่เข้ารหัสแบบ Big-Endian
    *   โครงสร้างนี้ทำให้ข้อมูลของ Series เดียวกันถูกจัดเก็บไว้ใกล้กันบนดิสก์ และการเรียงลำดับตามไบต์จะเท่ากับการเรียงตาม Series และ Timestamp

## 5. ความทนทานและการกู้คืน (Durability and Recovery)

*   **WAL:** รับประกันว่าข้อมูลที่ Client ได้รับการยืนยันว่าเขียนสำเร็จแล้วจะไม่สูญหาย และจะถูกนำมาใช้ในการกู้คืนสถานะของ Memtable ตอนที่ Server เริ่มทำงานใหม่
*   **Snapshot (`CreateSnapshot` API):**
    *   สร้างสำเนาของฐานข้อมูล ณ เวลาใดเวลาหนึ่งโดยใช้ Hard Link สำหรับไฟล์ SSTable (เพื่อความรวดเร็วและประหยัดพื้นที่) และคัดลอกไฟล์สถานะอื่นๆ ที่จำเป็นทั้งหมด (WAL, Tombstones, Tag Index, String/Series Mappings)
    *   Snapshot ที่ได้จะเป็นโฟลเดอร์ที่สมบูรณ์ในตัวเอง
*   **Restore (`cmd/restore-util`):**
    *   เป็น Command-line utility ที่ใช้ในการกู้คืนฐานข้อมูลจาก Snapshot ที่สร้างไว้ไปยังโฟลเดอร์ใหม่ ทำให้สามารถย้ายฐานข้อมูลหรือกู้คืนจากความเสียหายได้อย่างง่ายดาย