# สารบัญ
## ทั่วไป
- [ประเภทของการสำรองข้อมูล](./ประเภทของการสำรองข้อมูล-(Types-of-Data-Backup))
- [เปรียบเทียบ: การสำรองข้อมูล (Backup) กับ สแนปช็อต (Snapshot)](./เปรียบเทียบ:-การสำรองข้อมูล-(Backup)-กับ-สแนปช็อต-(Snapshot))
- [Skip List](./แนวคิดโครงสร้างข้อมูล-Skip-List)
- [Write-Ahead Log (WAL)](./Write‐Ahead-Log-(WAL))
- [Bloom Filter](./Bloom-Filter)

## Time-Series Database
- [นิยาม ฐานข้อมูลอนุกรมเวลา (Time-series Database)](./นิยาม:-ฐานข้อมูลอนุกรมเวลา-(Time‐Series-Database))
- [แนวทางการเลือกใช้ Time-Series Database ที่เหมาะสม](./แนวทางการเลือกใช้-Time‐Series-Database-(TSDB)-ที่เหมาะสม)
- [Read vs. Write Amplification: Trade‐off หลักใน LSM‐Tree](./Read-vs.-Write-Amplification:-Trade‐off-หลักใน-LSM‐Tree)
- [การเข้ารหัสแบบเดลต้า (Delta Encoding)](./การเข้ารหัสแบบเดลต้า-(Delta-Encoding))
- [การเปรียบเทียบ: Roaring Bitmap กับ Inverted Index แบบปกติสำหรับ Tag Index](./การเปรียบเทียบ:-Roaring-Bitmap-กับ-Inverted-Index-แบบปกติสำหรับ-Tag-Index)

## Go Language
- [Iterator Pattern ในภาษา Go](./Iterator-Pattern-ในภาษา-Go)
- [sync.Pool และการจัดการหน่วยความจำ](./sync.Pool-และการจัดการหน่วยความจำ)

## Nexusbase
- [สถาปัตยกรรมของ Nexusbase](./%E0%B8%AA%E0%B8%96%E0%B8%B2%E0%B8%9B%E0%B8%B1%E0%B8%95%E0%B8%A2%E0%B8%81%E0%B8%A3%E0%B8%A3%E0%B8%A1-NexusBase)
- [สถาปัตยกรรมหลัก: Log‐Structured Merge‐Tree (LSM‐Tree)](./%E0%B8%AA%E0%B8%96%E0%B8%B2%E0%B8%9B%E0%B8%B1%E0%B8%95%E0%B8%A2%E0%B8%81%E0%B8%A3%E0%B8%A3%E0%B8%A1%E0%B8%AB%E0%B8%A5%E0%B8%B1%E0%B8%81:-Log%E2%80%90Structured-Merge%E2%80%90Tree-(LSM%E2%80%90Tree))
- [Data Structure](./Data-Structure)
- [โมเดลข้อมูลและการทำดัชนี (Data Model & Indexing)](./โมเดลข้อมูลและการทำดัชนี-(Data-Model-&-Indexing))
- [การจัดการวงจรชีวิตข้อมูล (Data Lifecycle Management)](./การจัดการวงจรชีวิตข้อมูล-(Data-Lifecycle-Management))
- [กระบวนการเบื้องหลังอัตโนมัติ (Automated Background Processes)](./กระบวนการเบื้องหลังอัตโนมัติ-(Automated-Background-Processes))
- [การทำงานของ Dead Letter Queue (DLQ) ใน engine_flush.go](./การทำงานของ-Dead-Letter-Queue-(DLQ)-ใน-engine_flush.go)
- [แนวคิดการทำ Compaction](./แนวคิดการทำ-Compaction)
- [กระบวนการ Compaction เชิงลึก (A Deep Dive into Compaction)](./กระบวนการ-Compaction-เชิงลึก-(A-Deep-Dive-into-Compaction))
- [การเปรียบเทียบ: Leveled Compaction กับ Tiered Compaction](./การเปรียบเทียบ:-Leveled-Compaction-กับ-Tiered-Compaction)
- [การปรับจูนกลยุทธ์ Compaction: tombstoneWeight vs. overlapWeight](./การปรับจูนกลยุทธ์-Compaction:-tombstoneWeight-vs.-overlapWeight)
- [การควบคุม Concurrency ใน Compaction ด้วย Semaphore](./การควบคุม-Concurrency-ใน-Compaction-ด้วย-Semaphore)
- [กลไก Checkpointing และการลบ WAL](./กลไก-Checkpointing-และการลบ-WAL)
- [การทำ Data Replication ด้วย WAL (Write-Ahead Log)](./แนวคิด:-การทำ-Data-Replication-ด้วย-WAL-(Write‐Ahead-Log))
- [รูปแบบการออกแบบ: Iterator Pattern](./รูปแบบการออกแบบ:-Iterator-Pattern)
- [ระบบ Hook และ Callback](./เอกสารสถาปัตยกรรม:-ระบบ-Hook-และ-Callback-สำหรับ-NexusBase)
- [การออกแบบไฟล์ Snapshot (.nbb) เพื่อรองรับ Partial Restore](./การออกแบบไฟล์-Snapshot-(.nbb)-เพื่อรองรับ-Partial-Restore)

## Advance
- [Memory Mapped Files (mmap)](./Memory‐Mapped-Files-(mmap))
- [การจัดการหน่วยความจำด้วย Memory Arena (Experimental)](./สถาปัตยกรรมขั้นสูง:-การจัดการหน่วยความจำด้วย-Memory-Arena)