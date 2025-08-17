เอกสารนี้อธิบายการทำงานของกลไก **Dead Letter Queue (DLQ)** ซึ่งเป็นฟีเจอร์สำคัญใน `engine_flush.go` ที่ช่วยเพิ่มความทนทานและความเสถียรให้กับระบบฐานข้อมูล

## 1. DLQ คืออะไร และมีไว้ทำไม?

**Dead Letter Queue (DLQ)** ในบริบทนี้ คือกลไก "กู้ภัย" สำหรับข้อมูลใน Memtable ที่ไม่สามารถถูก Flush ลงเป็นไฟล์ SSTable ได้สำเร็จ แม้ว่าจะพยายามซ้ำแล้วซ้ำอีกก็ตาม (เช่น เกิดปัญหา Disk I/O error อย่างต่อเนื่อง)

**เป้าหมายหลัก:** เพื่อป้องกันไม่ให้ Memtable ที่มีปัญหาเพียงอันเดียว มาขัดขวางการทำงานของระบบทั้งหมด (System-wide stall) หากไม่มีกลไกนี้ เมื่อการ Flush ล้มเหลวซ้ำๆ คิวของ Memtable ที่รอการ Flush (`immutableMemtables`) จะสะสมมากขึ้นเรื่อยๆ จนในที่สุดหน่วยความจำของระบบจะเต็มและทำให้ Engine ล่มได้

DLQ ช่วยแก้ปัญหานี้โดยการย้ายข้อมูลจาก Memtable ที่มีปัญหาไปเก็บไว้ในที่ปลอดภัย (ไฟล์ `.dlq`) และอนุญาตให้ Engine สามารถ Flush Memtable อื่นๆ ในคิวต่อไปได้ตามปกติ

## 2. กระบวนการทำงาน

การทำงานของ DLQ ถูกควบคุมโดยฟังก์ชัน `processImmutableMemtables` ซึ่งเป็นลูปหลักที่จัดการการ Flush ข้อมูลใน background ครับ

```mermaid
graph TD
    subgraph "กระบวนการ Flush ใน processImmutableMemtables"
        A["Memtable ในคิว"] --> B{"พยายาม Flush"};
        B -- "สำเร็จ" --> C["สร้างไฟล์ SSTable"];
        B -- "ล้มเหลว (เช่น Disk I/O Error)" --> D{"ลองใหม่ < 3 ครั้ง?"};
        D -- "ใช่" --> E["รอ (Exponential Backoff)"];
        E --> B;
        D -- "ไม่ (ครบ 3 ครั้งแล้ว)" --> F["เรียกใช้ moveToDLQ"];
    end
    F --> G(("สร้างไฟล์ .dlq ในไดเรกทอรี dlq"));
    C --> H(("ไฟล์ SSTable ในไดเรกทอรี sst"));
```

1.  **การพยายาม Flush และการลองใหม่ (Retry Logic):**
    *   เมื่อมี Memtable ที่ต้อง Flush ระบบจะเรียกใช้ฟังก์ชัน `flushMemtableToSSTable`
    *   หากการ Flush ล้มเหลว ระบบจะ **ไม่ยอมแพ้ทันที** แต่จะเพิ่มค่า `FlushRetries` และรอเป็นระยะเวลาหนึ่ง (Exponential Backoff) ก่อนจะพยายาม Flush ใหม่อีกครั้ง
    *   ค่าคงที่ `maxFlushRetries` ถูกกำหนดไว้เป็น **3 ครั้ง**

2.  **การตัดสินใจย้ายไปยัง DLQ:**
    *   หากการ Flush ล้มเหลวครบ 3 ครั้งแล้ว ระบบจะถือว่า Memtable นี้มีปัญหาที่ไม่สามารถแก้ไขได้โดยอัตโนมัติ
    *   ณ จุดนี้ ระบบจะเรียกใช้ฟังก์ชัน `moveToDLQ(memToFlush)` เพื่อเริ่มกระบวนการ "กู้ภัย"

3.  **กระบวนการใน `moveToDLQ`:**
    *   **สร้างไฟล์ DLQ:** ระบบจะสร้างไฟล์ใหม่ในไดเรกทอรี `data/dlq/` โดยมีชื่อไฟล์ที่ไม่ซ้ำกัน เช่น `memtable-failed-1678886400000.dlq`
    *   **วนลูปข้อมูลใน Memtable:** ระบบจะอ่านข้อมูลทุกรายการ (Key-Value) ที่อยู่ใน Memtable ที่มีปัญหา
    *   **แปลงเป็น JSON:** ข้อมูลแต่ละรายการ (รวมถึง Key, Value, EntryType, และ SeqNum) จะถูกแปลงให้อยู่ในรูปแบบ JSON ซึ่งเป็นรูปแบบที่มนุษย์สามารถอ่านและทำความเข้าใจได้ง่าย
    *   **เขียนลงไฟล์:** ข้อมูล JSON ของแต่ละรายการจะถูกเขียนลงในไฟล์ `.dlq` ที่สร้างไว้

## 3. โค้ดส่วนที่สำคัญ

โค้dส่วนหลักที่ควบคุม Logic นี้อยู่ในไฟล์ `engine/engine_flush.go`

```go
// processImmutableMemtables คือลูปหลักที่จัดการการ Flush
func (e *storageEngine) processImmutableMemtables(writeCheckpoint bool) {
    // ... (โค้ดส่วนต้น)

	// This function now contains the retry logic.
	for {
		err := e.flushMemtableToSSTable(ctx, memToFlush)
		if err == nil {
			// ... (กรณีสำเร็จ)
			return
		}

		// Failure
		memToFlush.FlushRetries++
		// ตรวจสอบจำนวนครั้งที่ล้มเหลว
		if memToFlush.FlushRetries >= maxFlushRetries {
			e.logger.Error("Memtable flush failed after max retries. Attempting to move to DLQ.", "memtable_size", memToFlush.Size(), "retries", memToFlush.FlushRetries, "error", err)
			// เรียกใช้ moveToDLQ
			if dlqErr := e.moveToDLQ(memToFlush); dlqErr != nil {
				e.logger.Error("CRITICAL: Failed to move memtable to DLQ. Data might be lost.", "error", dlqErr, "memtable_size", memToFlush.Size())
			}
			return // Give up on this memtable
		}

		// ... (โค้ดส่วนการรอเพื่อลองใหม่)
	}
}

// moveToDLQ คือฟังก์ชันที่ย้ายข้อมูลไปยังไฟล์ DLQ
func (e *storageEngine) moveToDLQ(mem *memtable.Memtable) error {
	// ... (โค้ดตรวจสอบ dlqDir)
	dlqFileName := fmt.Sprintf("memtable-failed-%d.dlq", e.clock.Now().UnixNano())
	dlqFilePath := filepath.Join(e.dlqDir, dlqFileName)
	file, err := os.Create(dlqFilePath)
	// ... (จัดการ error)
	defer file.Close()

	encoder := json.NewEncoder(file)
	iter := mem.NewIterator(nil, nil, types.Ascending)
	defer iter.Close()

	// วนลูปอ่านข้อมูล
	for iter.Next() {
		cur, err := iter.At()
		// ...
		// สร้าง struct เพื่อแปลงเป็น JSON
		entry := struct {
			Key       []byte
			Value     []byte
			EntryType core.EntryType
			SeqNum    uint64
		}{cur.Key, cur.Value, cur.EntryType, cur.SeqNum}
		// เขียน JSON ลงไฟล์
		if err := encoder.Encode(entry); err != nil {
			// ...
		}
	}
	// ...
	return nil
}
```

## 4. สรุป

กลไก DLQ ใน `engine_flush.go` เป็นการออกแบบที่ชาญฉลาดและมีความสำคัญอย่างยิ่ง มันช่วยให้ระบบสามารถทำงานต่อไปได้อย่างต่อเนื่องแม้จะเจอปัญหาในการเขียนข้อมูลลงดิสก์ และในขณะเดียวกันก็ยังคง **รักษาข้อมูลที่ไม่สามารถ Flush ได้** ไว้ในรูปแบบที่สามารถนำไปตรวจสอบและกู้คืนได้ในภายหลัง ซึ่งเป็นคุณสมบัติที่จำเป็นสำหรับระบบฐานข้อมูลที่ต้องการความน่าเชื่อถือสูงครับ

