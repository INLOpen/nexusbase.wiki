## 1. แนวคิดหลัก

การทำ Data Replication แบบ Leader-Follower โดยใช้ WAL เป็นแหล่งข้อมูลหลัก (Source of Truth) เพื่อให้ข้อมูลมีความสอดคล้องและคงทนระหว่างโหนดต่าง ๆ ในระบบกระจายตัว

*   **Leader (Primary):** โหนดที่รับการเขียนข้อมูลทั้งหมด (Put, Delete, RemoveSeries, DeletesByTimeRange) และบันทึกการเปลี่ยนแปลงลงใน WAL.
*   **Follower (Secondary):** โหนดที่เชื่อมต่อไปยัง Leader เพื่อรับ WAL Entries ที่มีการเปลี่ยนแปลง แล้วนำไปประยุกต์ใช้กับ Storage Engine ของตัวเอง.
*   **WAL (Write-Ahead Log):** เป็นบันทึกที่สมบูรณ์ของทุกการเปลี่ยนแปลงข้อมูล โดยแต่ละรายการจะถูกกำหนดด้วย `Sequence Number (SeqNum)` ที่เพิ่มขึ้นเรื่อย ๆ.
*   **WAL Streaming:** Leader จะเปิด Endpoint ให้ Follower สามารถร้องขอและสตรีม WAL Entries ได้.
*   **Idempotent Application:** การประยุกต์ใช้ WAL Entries บน Follower จะต้องสามารถทำซ้ำได้โดยไม่ก่อให้เกิดผลลัพธ์ที่ผิดพลาด (เช่น ถ้าได้รับรายการเดิมซ้ำ จะต้องสามารถข้ามได้).

## 2. ขั้นตอนการพัฒนา (Phased Approach)

เราจะแบ่งการพัฒนาออกเป็น 3 Phases หลัก:

### Phase 1: การเปิดเผย WAL Stream บน Leader (Server-side Changes)

**เป้าหมาย:** ให้ Leader สามารถส่ง WAL Entries ให้ Follower ได้

1.  **ขยาย Protocol (gRPC):**
    *   เพิ่ม gRPC Service สำหรับ Replication โดยเฉพาะใน `api/tsdb/tsdb.proto` (หรือสร้าง `api/tsdb/replication.proto` ใหม่).
    *   **Service Definition (ตัวอย่าง):**
        ```protobuf
        service ReplicationService {
          rpc StreamWAL (StreamWALRequest) returns (stream WALEntry) {}
          rpc GetLatestSequenceNumber (google.protobuf.Empty) returns (LatestSequenceNumberResponse) {}
          rpc GetSnapshot (SnapshotRequest) returns (stream SnapshotChunk) {} // สำหรับการซิงค์ข้อมูลเริ่มต้นขนาดใหญ่
        }

        message StreamWALRequest {
          uint64 from_sequence_number = 1; // เริ่มสตรีม WAL ตั้งแต่ SeqNum นี้
        }

        message LatestSequenceNumberResponse {
          uint64 latest_sequence_number = 1;
        }

        // WALEntry ใน Protocol ควรสะท้อนถึงโครงสร้างใน core/wal/wal.go
        // อาจจะต้องมีการ Mapping FieldValues (map[string]any) ให้เป็น protobuf.Struct
        message WALEntry {
            enum EntryType {
                PUT_EVENT = 0;
                DELETE = 1;
                DELETE_SERIES = 2;
                DELETE_RANGE = 3;
                PUT_BATCH = 4;
            }
            EntryType entry_type = 1;
            bytes key = 2;
            bytes value = 3; // สำหรับ PutEvent/PutBatch (encoded FieldValues)
            uint64 sequence_number = 4;
            // สำหรับ DeleteRange, value จะเป็น encoded start_ts, end_ts
        }

        // สำหรับ Snapshot (ยังไม่ละเอียดมากนัก)
        message SnapshotRequest {
            // อาจจะระบุว่าต้องการ Snapshot ของอะไรบ้าง (เช่น meta data, sst files)
        }
        message SnapshotChunk {
            string file_path_relative = 1; // เช่น \"sst/123.sst\", \"string_mapping.log\"
            bytes content = 2; // เนื้อหาของไฟล์ chunk เล็กๆ
        }
        ```
    *   รัน `protoc` เพื่อสร้างโค้ด Go ใหม่.

2.  **Implementation บน Leader Server:**
    *   ใน `server/grpc_server.go` (หรือสร้าง `server/replication_server.go` ใหม่) Implement `ReplicationService` interface.
    *   **`StreamWAL` Method:**
        *   รับ `from_sequence_number`.
        *   เข้าถึง `WAL` ของ `engine.StorageEngineInterface` (ต้องมีการเปิดเผย `WALInterface` จาก Engine).
        *   อ่าน `WALEntry` จาก WAL โดยเริ่มตั้งแต่ Segment File และ Record ที่ระบุโดย `from_sequence_number`.
        *   สตรีม `WALEntry` ออกไป.
        *   จัดการการอ่านข้าม WAL Segment Files และการปิด Stream อย่างสง่างามเมื่อถึง EOF ของ WAL.
        *   **ข้อควรพิจารณา:** การสตรีมควร `block` จนกว่าจะมีข้อมูลใหม่เข้ามาใน WAL หรือ `context` ถูกยกเลิก.
    *   **`GetLatestSequenceNumber` Method:**
        *   เข้าถึง `engine.sequenceNumber` ของ `StorageEngine` (เป็น `atomic.Uint64`) และส่งค่าปัจจุบันกลับไป.
    *   **`GetSnapshot` Method (ซับซ้อน):**
        *   เรียก `engine.CreateSnapshot()` ไปยัง Directory ชั่วคราวบน Leader.
        *   สแกน Directory Snapshot ที่สร้างขึ้น.
        *   สตรีมแต่ละไฟล์ใน Snapshot (Manifest, SSTables, String/Series Mappings, WAL Directory contents) ออกเป็น `SnapshotChunk` ไปยัง Follower.
        *   **ข้อควรพิจารณา:** ควรมีการจำกัด Bandwidth ในการสตรีม Snapshot เพื่อไม่ให้กระทบต่อการทำงานปกติของ Leader.

### Phase 2: การพัฒนาฝั่ง Follower (Client-side / Internal Engine Changes)

**เป้าหมาย:** สร้างโปรแกรม Follower ที่สามารถรับและประยุกต์ใช้การเปลี่ยนแปลงข้อมูลจาก Leader ได้

1.  **สร้าง Replication Client (โปรแกรมใหม่):**
    *   สร้าง Go Program ใหม่: `cmd/wal-follower/main.go`.
    *   เชื่อมต่อไปยัง Leader gRPC Server.
    *   เป็นตัวหลักในการควบคุม `StorageEngine` ของ Follower.

2.  **การปรับปรุง Storage Engine สำหรับ Follower Role:**
    *   **เมธอด `ApplyReplicated*`:** ใน `engine/engine_api.go` หรือ `engine/engine.go`
        *   เพิ่มเมธอดเช่น `ApplyReplicatedPut(ctx context.Context, point core.DataPoint, seqNum uint64)`
        *   เพิ่มเมธอดเช่น `ApplyReplicatedDeleteSeries(ctx context.Context, metric string, tags map[string]string, seqNum uint64)`
        *   **กลไกสำคัญ:** เมธอดเหล่านี้ **ต้องไม่เขียนลง WAL ของ Follower เอง** และ **ไม่ต้องเพิ่ม `engine.sequenceNumber` ของ Follower**.
        *   ใช้ `seqNum` ที่ได้รับจาก Leader เพื่อใส่ลงใน Memtable / Tombstone Maps โดยตรง.
        *   ยังคงดำเนินการอัปเดต Memtable, Tag Index, Active Series, Deleted Series/Ranges ปกติ.
        *   จะมีการเรียก `Flush` และ `Compaction` ปกติบน Follower แต่ไม่มีการเขียน WAL.

3.  **กลไก Bootstrap (การซิงค์ข้อมูลเริ่มต้น):**
    *   **เมื่อ `wal-follower` เริ่มทำงาน:**
        *   สอบถาม `GetLatestSequenceNumber` จาก Leader.
        *   ตรวจสอบ `latest_applied_sequence_number` ของ Follower เอง (อ่านจาก `checkpoint.Read()` ใน Data Directory ของ Follower).
        *   **กรณีที่ 1: Bootstrap เต็ม (Initial Sync):**
            *   ถ้า `follower_latest_seqNum` น้อยกว่า Leader มาก (เช่น ค่าเริ่มต้น 0) หรือ `checkpoint` เสียหาย.
            *   เรียก `GetSnapshot` จาก Leader.
            *   เมื่อได้รับ `SnapshotChunk` มาเรื่อย ๆ, ให้บันทึกลงใน Data Directory ชั่วคราวของ Follower.
            *   เมื่อ Snapshot เสร็จสมบูรณ์, `engine.RestoreFromSnapshot()` ไปยัง Data Directory จริงของ Follower.
            *   ตั้งค่า `engine.sequenceNumber` ของ Follower ให้ตรงกับ `SequenceNumber` ใน Snapshot Manifest ที่ได้รับจาก Leader.
        *   **กรณีที่ 2: Delta Sync (ตามหลังไม่มาก):**
            *   ถ้า `follower_latest_seqNum` ใกล้เคียงกับ Leader.
            *   เรียก `StreamWAL` จาก Leader โดยระบุ `from_sequence_number = follower_latest_seqNum + 1`.

4.  **WAL Consumer และ Applier Loop:**
    *   goroutine หลักใน `wal-follower/main.go` จะวนลูปเพื่อ:
        *   รับ `WALEntry` จาก gRPC `StreamWAL`.
        *   **Idempotency Check:** ถ้า `entry.SeqNum <= engine.sequenceNumber.Load()` ของ Follower, ให้ข้ามรายการนี้ไป (รายการนี้เคยถูกประยุกต์ใช้แล้ว หรือเป็นรายการเก่ากว่าที่เราสนใจ).
        *   สำหรับแต่ละ `WALEntry` ที่ได้รับ:
            *   เรียกเมธอด `ApplyReplicated*` ที่เหมาะสมบน `StorageEngine` ของ Follower (เช่น `engine.ApplyReplicatedPut`, `engine.ApplyReplicatedDeleteSeries`).
            *   หลังจากประยุกต์ใช้สำเร็จ, อัปเดต `engine.sequenceNumber` ของ Follower ให้เป็น `entry.SeqNum` ที่เพิ่งได้รับมา.
        *   **Checkpointing:** เขียน `checkpoint.Write()` ไปยัง Data Directory ของ Follower เป็นระยะ. โดย `LastSafeSegmentIndex` จะอิงจาก WAL Segment Index ของ Leader ที่สอดคล้องกับ `engine.sequenceNumber` ที่ประยุกต์ใช้ไปแล้ว (อาจจะต้องให้ Leader ส่ง `WALSegmentIndex` มากับ `WALEntry` ด้วย).

### Phase 3: การปรับปรุง, ความคงทน, และการดำเนินงาน

1.  **การจัดการความผิดพลาด (Error Handling):**
    *   **Network Disconnect:** Follower ต้องมี Logic ในการเชื่อมต่อซ้ำ (Retry Logic) ไปยัง Leader ด้วย Exponential Backoff.
    *   **Leader Failure:** Follower ต้องสามารถตรวจจับได้ (gRPC Stream จะขาด). ควรมีกลไกในการรอ Leader กลับมา หรือเปลี่ยนไปหา Leader ใหม่ (ในอนาคตอาจจะมี Discovery Service).
    *   **WAL Corruption/Truncation on Leader:** หาก `StreamWAL` คืน Error ที่ไม่ใช่ `io.EOF` หรือ `context.Canceled` (เช่น `io.ErrUnexpectedEOF` หรือ Checksum Error), Follower ควรพิจารณาทำการ Bootstrap ใหม่ (เรียก `GetSnapshot`).
    *   **Out-of-Order/Missing Entries:** `SeqNum` จะช่วยตรวจจับได้. หาก Follower ได้รับ `entry.SeqNum` ที่ไม่ต่อเนื่อง (มี Gap), จะต้องหยุดสตรีมปัจจุบันและร้องขอ `StreamWAL` ใหม่จาก `my_latest_applied_seqNum + 1`. หากยังแก้ไขไม่ได้ อาจต้อง Trigger Bootstrap.

2.  **ประสิทธิภาพ:**
    *   **Batching:** Leader ควร Batch `WALEntry` หลายรายการเป็น `WALEntry` ชนิด `PutBatch` หรือ `ReplicationBatch` ที่มีขนาดใหญ่ขึ้น เพื่อลด Overhead ของ Network. (Protocol มี `PUT_BATCH` แล้ว)
    *   **Concurrency:** Follower สามารถใช้ Worker Goroutine หลายตัวในการประยุกต์ใช้ `WALEntry` พร้อมกันได้ (ถ้า Entries นั้น ๆ ไม่มี Conflict กัน เช่น เป็นคนละ Series Key). แต่เริ่มต้นควรทำแบบ Sequential ก่อนเพื่อความง่าย.
    *   **Buffering:** ใช้ Buffered Channel สำหรับ `StreamWAL` บน Leader และ Buffered Channel/Reader บน Follower เพื่อลด Latency และเพิ่ม Throughput.

3.  **Metrics และ Monitoring:**
    *   **Replication Lag:**
        *   `Leader.LatestSequenceNumber` (จาก `GetLatestSequenceNumber`).
        *   `Follower.AppliedSequenceNumber` (ค่า `engine.sequenceNumber.Load()` ของ Follower).
        *   คำนวณ `Leader.LatestSequenceNumber - Follower.AppliedSequenceNumber` (เป็นจำนวน Entries).
    *   **Replication Throughput:** จำนวน `WALEntry` ที่ประยุกต์ใช้ต่อวินาทีบน Follower.
    *   **Network Health:** Latency, Packet Loss ระหว่าง Leader-Follower.
    *   ใช้ `expvar` หรือ Prometheus เพื่อเปิดเผย Metrics เหล่านี้.

4.  **Configuration:**
    *   เพิ่มส่วน Configuration ใน `config.yaml` สำหรับ:
        *   **Role:** `leader` หรือ `follower`.
        *   **Leader Address:** สำหรับ Follower ในการเชื่อมต่อ.
        *   **Snapshot Interval/Threshold:** Leader ควรสร้าง Snapshot อัตโนมัติเป็นระยะเพื่อให้ Follower Bootstrap ได้เร็วขึ้น.
        *   **Follower Catch-up Strategy:** กำหนด Threshold ว่าเมื่อไหร่ควรใช้ `StreamWAL` vs. `GetSnapshot`.
        *   **Replication Sync Mode:** (อาจไม่จำเป็นถ้า WAL Sync Mode ปกติเพียงพอ).

5.  **การจัดการ Tombstones:**
    *   `core.EntryTypeDelete`, `core.EntryTypeDeleteSeries`, `core.EntryTypeDeleteRange` ใน WAL จะต้องถูกประยุกต์ใช้บน Follower อย่างถูกต้อง เพื่อให้ข้อมูลใน Memtable, SSTables และ Index ของ Follower ถูกลบตาม Leader.

## 3. แผนการทดสอบ

*   **Unit Tests:**
    *   `ReplicationService` บน Leader: ทดสอบการสตรีม WAL Entries ที่ถูกต้อง, การจัดการ `from_sequence_number`, การจัดการ EOF.
    *   `engine.ApplyReplicated*` เมธอด: ทดสอบว่าไม่เขียน WAL ซ้ำ, อัปเดต Memtable/Indexes ถูกต้อง.
    *   WAL Consumer/Applier บน Follower: ทดสอบ Idempotency, การจัดการ SeqNum Gap, การประยุกต์ใช้ประเภทต่างๆ.
*   **Integration Tests:**
    *   ตั้งค่า Leader และ Follower ภายใน Test Environment.
    *   ทดสอบ Scenario:
        *   **Initial Sync:** Follower เริ่มต้นจาก 0.
        *   **Continuous Replication:** เขียนข้อมูลจำนวนมากบน Leader แล้วตรวจสอบความสอดคล้องบน Follower.
        *   **Leader Restart:** Leader ถูก Restart ระหว่าง Replication, Follower สามารถเชื่อมต่อและ Resume ได้ถูกต้อง.
        *   **Follower Restart:** Follower ถูก Restart, สามารถ Resume ได้จาก Checkpoint.
        *   **Network Partition/Delay:** จำลอง Network Issue แล้วทดสอบการ Recovery.
        *   **Snapshotting:** ทดสอบการสร้างและใช้ Snapshot.
        *   **Deletions:** ทดสอบ `Delete`, `DeleteSeries`, `DeletesByTimeRange` และการ Replication.
*   **Performance Tests:**
    *   วัด Replication Lag, Throughput ภายใต้ Load ที่แตกต่างกัน.

## 4. Diagram สถาปัตยกรรม (ASCII Art)
```mermaid
graph TD
    subgraph "Leader Node"
        L_ClientWrites["Client Writes (gRPC/NBQL)"] --> L_Engine["Storage Engine"]
        L_Engine --> L_WAL["WAL Dir (Segment Files)"]
        L_WAL -- "WAL Records" --> L_Service["gRPC Replication Service"]
    end

    subgraph "Follower Node"
        F_Client["Replication Client (gRPC)"]
        F_Applier["WAL Entry Applier"]
        F_Engine["Storage Engine (Follower)"]
        F_Checkpoint["Checkpoint (Local SeqNum)"]

        F_Client --> F_Applier
        F_Applier -- "Apply (bypass WAL)" --> F_Engine
        F_Engine --> F_Checkpoint
    end

    %% Main Replication Flow
    L_Service -- "Stream WAL Entries" --> F_Client

    %% Bootstrap/Control Flow
    F_Client -- "1.GetLatestSeqNum()" --> L_Service
    F_Client -- "2.GetSnapshot() or StreamWAL()" --> L_Service
```

**คำอธิบายแผนภาพ:**

*   **ฝั่ง Leader:**
    1.  `Client Writes` เข้ามาที่ `Storage Engine`.
    2.  `Storage Engine` บันทึกการเปลี่ยนแปลงลงใน `WAL Dir`.
    3.  `gRPC Replication Service` อ่านข้อมูลจาก `WAL` เพื่อเตรียมส่งให้ Follower.

*   **ฝั่ง Follower:**
    1.  **Bootstrap:** `Replication Client` จะติดต่อ `gRPC Replication Service` ของ Leader เพื่อขอ `LatestSequenceNumber` และตัดสินใจว่าจะซิงค์ข้อมูลแบบ `GetSnapshot` (ถ้าตามหลังมาก) หรือ `StreamWAL` (ถ้าตามหลังไม่มาก).
    2.  **Continuous Replication:** `Replication Client` รับสตรีม `WAL Entries` จาก Leader.
    3.  `WAL Entry Applier` รับข้อมูลจาก Client, ตรวจสอบความถูกต้อง (Idempotency) และส่งต่อไปยัง `Storage Engine` ของตัวเอง.
    4.  `Storage Engine` ของ Follower นำการเปลี่ยนแปลงไปใช้ **โดยไม่เขียนลง WAL ของตัวเอง** และอัปเดต `Checkpoint` เพื่อบันทึก `SequenceNumber` ล่าสุดที่ประมวลผลสำเร็จ.