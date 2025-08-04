เอกสารนี้อธิบายโครงสร้างข้อมูลภายในที่ใช้ในโปรเจกต์ ตั้งแต่รูปแบบของ Key-Value ไปจนถึงโครงสร้างของไฟล์ที่จัดเก็บลงบนดิสก์ การทำความเข้าใจโครงสร้างเหล่านี้เป็นสิ่งสำคัญในการพัฒนาระบบ

## 1. โมเดลข้อมูลหลัก (Core Data Model)

ข้อมูลพื้นฐานที่สุดในระบบคือ **Data Point** ซึ่งประกอบด้วยองค์ประกอบหลัก 4 ส่วน:
-   **Metric Name**: ชื่อของข้อมูลที่วัด (เช่น `cpu.usage`, `http.requests`)
-   **Tags**: ชุดของ Key-Value ที่ใช้ระบุและจำแนกข้อมูล (เช่น `host=server-1`, `region=us-east`)
-   **Timestamp**: เวลาที่ข้อมูลถูกบันทึก (เก็บในรูปแบบ Nanosecond Unix Timestamp)
-   **Fields**: ชุดของค่าที่วัดได้ ณ เวลานั้นๆ (เช่น `value=99.5`, `status_code=200`)

## 2. โครงสร้าง Key ภายใน (Internal Key Format)

เพื่อให้การจัดเก็บและค้นหาข้อมูลทำได้อย่างมีประสิทธิภาพ Data Point จะถูกแปลงให้อยู่ในรูปแบบของ Key-Value ภายใน โดย Key มีโครงสร้างที่ออกแบบมาเพื่อการเรียงลำดับ (Sorting) โดยเฉพาะ

**โครงสร้าง:** `Series Key + Timestamp`

```
+------------------------------------------+---------------------+
|                Series Key                |      Timestamp      |
|            (variable length)             |      (8 bytes)      |
+------------------------------------------+---------------------+
```

### 2.1. Series Key

`Series Key` เป็นตัวระบุที่ไม่ซ้ำกันสำหรับ Time Series หนึ่งๆ (การรวมกันของ Metric Name และชุดของ Tags) มีโครงสร้างดังนี้:

**โครงสร้าง:** `Metric Name + NULL_BYTE + Sorted Tag Pairs`

```
+-----------------+-----------+----------------------------------+
|   Metric Name   | NULL_BYTE |      Sorted Tag Pairs String     |
|  (e.g., "cpu")  |   (0x00)  | (e.g., "host=a,region=b,zone=c") |
+-----------------+-----------+----------------------------------+
```

-   **Sorted Tag Pairs**: Tag Key-Value ทั้งหมดจะถูกนำมาเรียงตามตัวอักษรของ Key ก่อน แล้วจึงนำมาต่อกันเป็นสตริง การทำเช่นนี้ช่วยให้มั่นใจได้ว่า Time Series เดียวกัน (แม้จะส่ง Tag มาในลำดับที่ต่างกัน) จะมี `Series Key` ที่เหมือนกันเสมอ

### 2.2. Timestamp

-   เป็น `uint64` ขนาด 8 ไบต์ ที่เข้ารหัสแบบ Big Endian
-   การนำ Timestamp มาไว้ท้ายสุดของ Key ทำให้ข้อมูลของ Series เดียวกันถูกจัดกลุ่มเข้าด้วยกัน และเรียงตามเวลาโดยอัตโนมัติในที่จัดเก็บข้อมูล (เช่น LSM-Tree)

## 3. โครงสร้าง Value ภายใน (Internal Value Format)

`Value` ของแต่ละ Key คือข้อมูล Fields ที่ถูกเข้ารหัส (Encode) ให้อยู่ในรูปแบบไบนารีที่กระชับ โครงสร้างนี้ช่วยให้สามารถเก็บ Field ได้หลายประเภท (ตัวเลข, สตริง, boolean) ใน Data Point เดียวกัน

-   **การเข้ารหัส**: ใช้ฟังก์ชัน `core.EncodeFields` และ `core.DecodeFieldsFromBytes` ในการแปลง `map[string]core.PointValue` ไป-กลับจาก `[]byte`

## 4. โครงสร้างไฟล์บนดิสก์ (On-Disk Formats)

โปรเจกต์ใช้ไฟล์หลายประเภทในการจัดเก็บข้อมูลอย่างถาวรและมีประสิทธิภาพ

### 4.1. Write-Ahead Log (WAL)

-   **วัตถุประสงค์**: รับประกันความทนทานของข้อมูล (Durability) โดยการบันทึกทุกการเปลี่ยนแปลงลงดิสก์ก่อน
-   **โครงสร้าง**: ประกอบด้วย Header และตามด้วย Log Records ที่แต่ละรายการมี `Length`, `Data` และ `Checksum`
-   **Log Record Data**: ภายใน Data ของแต่ละ Log Record จะมี `EntryType` (Put, Delete), `SequenceNumber`, `Key` และ `Value`
-   (สำหรับรายละเอียดเพิ่มเติม ดูได้ที่ `docs/file-fortmat/wal-format.html`)

### 4.2. Index Files

-   **วัตถุประสงค์**: ช่วยให้การค้นหาข้อมูลทำได้อย่างรวดเร็ว
-   **`string_mapping.log`**: แปลง Metric Name และ Tag Key/Value ที่เป็นสตริงให้เป็น ID ตัวเลข (uint64) เพื่อลดขนาดพื้นที่จัดเก็บ
-   **`series_mapping.log`**: แปลงชุดของ ID (ที่ได้จาก string mapping) ให้เป็น `SeriesID` ที่ไม่ซ้ำกัน
-   **Tag Index (SSTable)**: เป็น Inverted Index ที่เก็บข้อมูลว่า `SeriesID` ใดบ้างที่มี Tag Key-Value คู่หนึ่งๆ โดยใช้ Roaring Bitmap เพื่อบีบอัดรายการ `SeriesID` อย่างมีประสิทธิภาพ
-   (สำหรับรายละเอียดเพิ่มเติม ดูได้ที่ `docs/file-fortmat/index-format.html`)