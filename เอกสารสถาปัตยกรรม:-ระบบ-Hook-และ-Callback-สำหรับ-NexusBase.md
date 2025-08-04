#### 1. บทนำ (Introduction)

เอกสารนี้สรุปแนวคิดและสถาปัตยกรรมของระบบ Hook และ Callback สำหรับ NexusBase โดยมีวัตถุประสงค์เพื่อสร้างกลไกที่ยืดหยุ่นในการขยายความสามารถของระบบหลัก (Core Engine) โดยไม่ต้องแก้ไขโค้ดภายในโดยตรง ระบบนี้จะทำหน้าที่เป็น "จุดเชื่อมต่อ" ที่อนุญาตให้ส่วนประกอบภายนอกหรือปลั๊กอินสามารถ "ดักฟัง" และ "ตอบสนอง" ต่อเหตุการณ์สำคัญต่างๆ ที่เกิดขึ้นภายในวงจรชีวิตของข้อมูลและการทำงานของฐานข้อมูลได้

#### 2. เป้าหมายหลัก (Key Objectives)

*   **ความสามารถในการขยาย (Extensibility):** เปิดโอกาสให้นักพัฒนาสามารถเพิ่มฟังก์ชันการทำงานใหม่ๆ (เช่น Data Replication, Real-time Alerting, Custom Logging) ได้โดยง่าย
*   **การลดการพึ่งพากัน (Decoupling):** แยกฟังก์ชันการทำงานที่ไม่ใช่ส่วนหลัก (Non-core functionalities) ออกจาก Core Engine ทำให้โค้ดหลักสะอาดและบำรุงรักษาง่ายขึ้น
*   **ความสามารถในการปรับแต่ง (Customization):** ผู้ใช้งานสามารถปรับเปลี่ยนหรือเสริมพฤติกรรมของระบบให้เข้ากับ Use Case เฉพาะทางของตนเองได้
*   **การสร้าง Ecosystem:** เป็นรากฐานสำหรับการสร้างระบบนิเวศของปลั๊กอินและส่วนเสริมในอนาคต

#### 3. สถาปัตยกรรม (Architecture): Observer Pattern

เราจะใช้สถาปัตยกรรมที่อิงตาม **Observer Pattern** ซึ่งเป็นรูปแบบที่พิสูจน์แล้วว่ามีประสิทธิภาพและเหมาะสมกับงานประเภทนี้ โดยมีส่วนประกอบหลัก 3 ส่วน:

1.  **`HookEvent` (เหตุการณ์):**
    *   เป็น Object ที่บรรจุข้อมูลเกี่ยวกับเหตุการณ์ที่เกิดขึ้น
    *   ประกอบด้วย:
        *   `EventType`: ประเภทของเหตุการณ์ (เช่น `PrePutDataPoint`, `PostFlushMemtable`)
        *   `Payload`: ข้อมูลที่เกี่ยวข้องกับเหตุการณ์นั้นๆ (เช่น `DataPoint` ที่กำลังจะถูกเขียน, รายชื่อไฟล์ `SSTable` ที่เพิ่งถูกสร้าง)

2.  **`HookListener` (ผู้ดักฟัง):**
    *   เป็น Interface ที่ผู้ใช้งานหรือปลั๊กอินจะต้อง Implement
    *   มีเมธอดหลัก 2 เมธอดคือ:
        *   `OnEvent(ctx context.Context, event HookEvent) error`: ถูกเรียกเมื่อมีเหตุการณ์เกิดขึ้น
        *   `Priority() int`: คืนค่าลำดับความสำคัญของ Listener (ค่ายิ่งน้อยยิ่งถูกเรียกใช้ก่อน)
    *   Listener แต่ละตัวจะถูกลงทะเบียนเพื่อดักฟัง `EventType` ที่ตัวเองสนใจ

3.  **`HookManager` (ผู้จัดการ):**
    *   เป็นศูนย์กลางที่จัดการการลงทะเบียนและการเรียกใช้ Hook ทั้งหมด
    *   **`Register(eventType EventType, listener HookListener)`:** เมธอดสำหรับลงทะเบียน Listener ให้กับเหตุการณ์ประเภทต่างๆ
    *   **`Trigger(event HookEvent)`:** เมธอดที่ Core Engine จะเรียกใช้เมื่อมีเหตุการณ์เกิดขึ้น `HookManager` จะวนลูปเรียกเมธอด `OnEvent` ของ Listener ทุกตัวที่ลงทะเบียนไว้กับ `EventType` นั้น

#### 4. การทำงาน (Workflow)

**ตัวอย่างเส้นทางการทำงานของ `Put`:**

1.  `StorageEngine.Put()` ถูกเรียก
2.  **Pre-Hook:** `HookManager.Trigger(PrePutDataPointEvent{...})`
    *   Listener ที่ลงทะเบียนไว้กับ `PrePutDataPoint` จะถูกเรียก
    *   Listener สามารถตรวจสอบ, แก้ไข, หรือแม้กระทั่งยกเลิกการเขียนข้อมูลได้โดยการคืนค่า `error`
3.  หากไม่มี error, `StorageEngine` จะทำการเขียนข้อมูลลง WAL และ Memtable ตามปกติ
4.  **Post-Hook:** `HookManager.Trigger(PostPutDataPointEvent{...})`
    *   Listener ที่ลงทะเบียนไว้กับ `PostPutDataPoint` จะถูกเรียก
    *   Listener สามารถนำข้อมูลที่เพิ่งเขียนสำเร็จไปประมวลผลต่อได้ (เช่น ส่งไป Replicate, ตรวจสอบเพื่อ Alert)

#### 5. จุดที่สามารถติดตั้ง Hook ได้ (Potential Hook Points)

นี่คือรายการเหตุการณ์สำคัญใน NexusBase ที่เหมาะสำหรับการสร้างเป็น Hook Point:

| ประเภท Hook | EventType | Payload (ข้อมูลที่ส่งไปกับ Event) | ตัวอย่างการใช้งาน |
| :--- | :--- | :--- | :--- |
| **Data Lifecycle** | `PrePutDataPoint` | `DataPoint` ที่กำลังจะถูกเขียน | Data Validation, Schema Enforcement |
| | `PostPutDataPoint` | `DataPoint` ที่เขียนสำเร็จแล้ว | **Data Replication**, Real-time Alerting, Indexing ไปยังระบบอื่น |
| | `PreDeleteSeries` | `Metric`, `Tags` ของ Series ที่จะถูกลบ | การตรวจสอบสิทธิ์, Audit Logging |
| | `PostDeleteSeries` | `Metric`, `Tags` ของ Series ที่ถูกลบแล้ว | การล้างข้อมูลในระบบภายนอกที่เกี่ยวข้อง |
| **Engine Lifecycle** | `PreFlushMemtable` | `Memtable` ที่กำลังจะถูก Flush | การคำนวณ Metric ก่อน Flush |
| | `PostFlushMemtable` | รายชื่อไฟล์ `SSTable` ที่เพิ่งสร้างเสร็จ | การอัปเดต External Metadata, Backup SSTable ที่สร้างใหม่ |
| | `PreCompaction` | รายชื่อไฟล์ `SSTable` ที่จะถูกนำไป Compaction | การ Log, การหยุด Compaction ชั่วคราว |
| | `PostCompaction` | รายชื่อไฟล์ `SSTable` ใหม่และเก่า | การวิเคราะห์ประสิทธิภาพ Compaction, การล้าง Cache |
| **Admin Lifecycle** | `PreCreateSnapshot` | `SnapshotDir` ที่จะสร้าง | การเตรียมความพร้อมก่อนทำ Snapshot |
| | `PostCreateSnapshot` | `SnapshotDir` ที่สร้างเสร็จ | การคัดลอก Snapshot ไปยัง Remote Storage |

#### 6. ตัวอย่างการใช้งานจริง (Use Case Examples)

*   **Data Replication (High Availability):**
    *   สร้าง `ReplicationListener` ที่ดักฟัง `PostPutDataPoint`, `PostDeleteSeries` ฯลฯ
    *   เมื่อ `OnEvent` ถูกเรียก, Listener จะนำ `Payload` (ข้อมูลที่เปลี่ยนแปลง) ไปส่งต่อให้ Mirror Server ผ่าน gRPC Stream
*   **Real-time Alerting:**
    *   สร้าง `AlertingListener` ที่ดักฟัง `PostPutDataPoint`
    *   `OnEvent` จะตรวจสอบค่า `Value` ใน `Payload` หากเกินเกณฑ์ที่กำหนด ก็จะส่ง Alert ไปยังระบบ Monitoring (เช่น Prometheus Alertmanager, Slack)
*   **Custom Metrics & Observability:**
    *   สร้าง `MetricsListener` ที่ดักฟัง `PostFlushMemtable` และ `PostCompaction`
    *   `OnEvent` จะนับจำนวน SSTable ที่ถูกสร้างหรือรวม และส่งเป็น Metric ไปยังระบบ Monitoring เพื่อวิเคราะห์ Write Amplification
*   **Audit Logging:**
    *   สร้าง `AuditListener` ที่ดักฟัง `PreDeleteSeries`
    *   `OnEvent` จะบันทึก Log การลบข้อมูลลงในระบบ Audit ที่แยกต่างหากเพื่อความปลอดภัย

#### 7. ข้อควรพิจารณาในการออกแบบ (Design Considerations)

*   **Synchronous vs. Asynchronous:**
    *   **Synchronous (Blocking):** `Trigger` จะรอให้ Listener ทุกตัวทำงานเสร็จก่อนที่จะดำเนินการต่อ เหมาะสำหรับ Pre-Hooks ที่ต้องการความสามารถในการยกเลิก (เช่น `PrePutDataPoint`) แต่อาจเพิ่ม Latency
    *   **Asynchronous (Non-blocking):** `Trigger` จะเรียกใช้ Listener ใน Goroutine แยกและทำงานต่อไปทันที เหมาะสำหรับ Post-Hooks ที่ไม่ต้องรอผล (เช่น `PostPutDataPoint`)
*   **การจัดการข้อผิดพลาด (Error Handling):**
    *   ต้องมีนโยบายที่ชัดเจนว่าหาก Listener คืนค่า `error` จะเกิดอะไรขึ้น?
    *   สำหรับ Pre-Hooks: ควรยกเลิกการทำงานหลักและส่ง `error` กลับไปยังผู้เรียก
    *   สำหรับ Post-Hooks: ควรบันทึก Log แต่ไม่ควรทำให้การทำงานหลักล้มเหลว
*   **ลำดับการทำงานของ Listener (Listener Chaining):**
    *   `HookManager` ได้รับการออกแบบให้รองรับลำดับความสำคัญ (Priority) ของ Listener แล้ว
    *   Listener แต่ละตัวจะต้อง Implement เมธอด `Priority() int` โดย Listener ที่มีค่า Priority **น้อยกว่า** จะถูกเรียกใช้งาน **ก่อน** Listener ที่มีค่า Priority สูงกว่าเสมอ

#### 8. สรุป

การนำสถาปัตยกรรม Hook และ Callback มาใช้ จะเป็นการลงทุนทางสถาปัตยกรรมที่คุ้มค่า ทำให้ NexusBase ไม่ได้เป็นเพียงแค่ฐานข้อมูล แต่เป็นแพลตฟอร์มที่สามารถเติบโตและปรับเปลี่ยนได้ตามความต้องการที่หลากหลายในอนาคต ซึ่งเป็นคุณสมบัติที่สำคัญอย่างยิ่งของซอฟต์แวร์ระดับโลก