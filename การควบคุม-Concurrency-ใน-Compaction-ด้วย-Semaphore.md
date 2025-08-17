## ปัญหา: Pool Exhaustion จาก High Concurrency

ในระหว่างกระบวนการ Compaction โดยเฉพาะการรวม SSTable หลายๆ ไฟล์ (`mergeMultipleSSTables`) ระบบจะสร้าง goroutine จำนวนมากเพื่ออ่านข้อมูลจาก Block ต่างๆ พร้อมกัน

พฤติกรรมนี้ทำให้เกิดปัญหา **"Pool Exhaustion"** ขึ้นกับ `BufferPool` ของเรา:
1.  **Demand Spike:** goroutine จำนวนมาก (อาจจะหลายร้อย) พยายามขอ `bytes.Buffer` จาก `BufferPool` ในเวลาเดียวกัน
2.  **Pool Depletion:** `BufferPool` ที่มีขนาดจำกัด (เช่น 16384) จะถูกใช้งานจนหมดอย่างรวดเร็ว
3.  **High Allocation:** เมื่อ Pool ว่างเปล่า goroutine ที่เหลือทั้งหมดจะถูกบังคับให้สร้าง Buffer ใหม่ผ่าน `newFunc()` ซึ่งทำให้เกิด Memory Allocation จำนวนมหาศาลและสร้างภาระให้กับ Garbage Collector (GC) อย่างหนัก

การเพิ่มขนาด Pool ไปเรื่อยๆ เป็นเพียงการแก้ปัญหาที่ปลายเหตุและไม่ยั่งยืน

## แนวทางการแก้ไข: ใช้ Semaphore เพื่อจำกัด Concurrency

วิธีแก้ปัญหาที่ต้นเหตุและมีประสิทธิภาพที่สุดคือการ **จำกัดจำนวน goroutine ที่สามารถอ่าน Block ได้พร้อมกัน** โดยใช้ **Semaphore**

### Semaphore ทำงานอย่างไร?

ลองนึกภาพว่าเรามี **"ใบอนุญาตทำงาน" (Permits)** อยู่จำนวนจำกัด (เช่น 8 ใบ) และการอ่านข้อมูลจาก Block แต่ละครั้งเปรียบเสมือน **"คนงาน" (goroutine)** ที่ต้องมาเบิกใบอนุญาตไป 1 ใบก่อนจึงจะเริ่มทำงานได้

- **Semaphore** คือกล่องที่เก็บใบอนุญาตเหล่านี้ (ใน Go เราจะใช้ buffered channel `chan struct{}`)
- เมื่อคนงานต้องการอ่าน Block มันจะพยายามหยิบใบอนุญาตจากกล่อง (`sem <- struct{}{}`)
  - ถ้ามีใบอนุญาตเหลือ: มันจะหยิบไป 1 ใบแล้วไปทำงานได้ทันที
  - ถ้าใบอนุญาตหมด: คนงานคนนี้จะต้อง **รอ (block)** อยู่หน้ากล่องจนกว่าจะมีคนงานคนอื่นทำงานเสร็จแล้วเอาใบอนุญาตมาคืน
- เมื่อคนงานทำงานเสร็จ มันจะนำใบอนุญาตมาคืนที่กล่อง (`<-sem`) ทำให้คนงานคนถัดไปที่รออยู่สามารถหยิบไปทำงานต่อได้

ด้วยกลไกนี้ เราสามารถรับประกันได้ว่าจะมี "คนงาน" (goroutine ที่อ่าน Block) ทำงานพร้อมกันได้ไม่เกินจำนวนที่เรากำหนด (เช่น 8 คน) ตลอดเวลา

### การนำไปใช้ในโค้ด

1.  **เพิ่ม Semaphore ใน `CompactionManager`**:
    - เพิ่ม field `blockReadSemaphore chan struct{}` เข้าไปใน `CompactionManager`
    - Initialize channel นี้ใน `NewCompactionManager` ด้วยขนาดที่เหมาะสม เช่น `runtime.NumCPU()`

2.  **ส่ง Semaphore ลงไปยัง `sstableIterator`**:
    - แก้ไข `SSTable.NewIterator` ให้รับ `sem chan struct{}` เป็น parameter
    - `sstableIterator` จะเก็บ semaphore นี้ไว้

3.  **ใช้งาน Semaphore ใน `readBlock`**:
    - แก้ไข `sstable.readBlock` ให้รับ `sem chan struct{}` เป็น parameter
    - ที่จุดเริ่มต้นของฟังก์ชัน ให้ทำการ "ขอใบอนุญาต": `sem <- struct{}{}`
    - ใช้ `defer` เพื่อให้แน่ใจว่า "ใบอนุญาต" จะถูกคืนเสมอเมื่อฟังก์ชันทำงานเสร็จ: `defer func() { <-sem }()`

### ประโยชน์ที่ได้รับ

- **แก้ปัญหา Pool Exhaustion:** ควบคุมอุปสงค์ (Demand) ของ Buffer ทำให้ Pool ไม่หมดลงอย่างรวดเร็ว
- **ลด Memory Allocation:** เมื่อ Pool ไม่หมด ระบบก็ไม่จำเป็นต้องสร้าง Buffer ใหม่
- **ลดภาระ CPU และ I/O:** การจำกัด Concurrency ช่วยลดการสลับ Context (Context Switching) ของ CPU และป้องกันไม่ให้ระบบปฏิบัติการถูกถล่มด้วย I/O request จำนวนมากพร้อมกัน (I/O Throttling)
- **เพิ่มเสถียรภาพของระบบ:** ทำให้ระบบโดยรวมมีเสถียรภาพมากขึ้นในระหว่างที่มีภาระงานหนักจากการ Compaction
