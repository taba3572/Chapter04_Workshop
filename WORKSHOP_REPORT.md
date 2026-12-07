# บันทึกการฝึกปฏิบัติ CS34204 — Workshop บทที่ 4 (W01–W16)

> เอกสารสรุปขั้นตอนการทำงาน ผลการรันจริง และภาพหน้าจอประกอบการศึกษาตามสไลด์ `CS34204_Ch04_Lecture_Revised.pdf` (L01–L36)

---

## สรุปขั้นตอนที่ดำเนินการทั้งหมด (Workflow สำหรับศึกษา)

1. **ตรวจสอบสภาพแวดล้อมเครื่อง (Environment Inspection)**
   - ตรวจพบว่าเครื่องมีเฉพาะ .NET Runtime (`6.0.36`, `8.0.34`, `9.0.23`) แต่ยังไม่มี `.NET SDK` สำหรับคอมไพล์ C# และยังไม่มี `git` / `gh`
   - ติดตั้ง **.NET SDK 8.0.428** ลงในโปรไฟล์ผู้ใช้ (`%USERPROFILE%\.dotnet`) ด้วย `dotnet-install.ps1`
   - ติดตั้ง **Git (MinGit 2.56.1)** และ **GitHub CLI (`gh` 2.106.1)** ผ่าน `winget`
2. **สร้างและตรวจสอบการรันโปรเจกต์ทั้งหมด (Build & Run Verification)**
   - รัน `python 04_TestCases/verify.py` เพื่อทดสอบ build และ run ครบทั้ง 16 โปรเจกต์ (`01_Starter`, `02_StageCode/W02–W15`, `03_Completed`) รวม 34 กรณีทดสอบ — ผลลัพธ์ **PASS 34/34** และสร้างไฟล์ `04_TestCases/runtime_report.json`
3. **ทดลองกรณีพิเศษตามคู่มือในแต่ละขั้น (Guided Experiments)**
   - **W07**: ทดลองเปลี่ยน `target = 100` (ไม่พบในอาร์เรย์) -> แสดง `Not found` และอาร์เรย์ `Original` ยังคงลำดับเดิมจากการใช้ `Clone()`
   - **W09**: ทดลองเพิ่มแถวว่าง `new int[0]` ใน Jagged Array -> แสดง `Student 4: | No scores` ป้องกันการหารด้วยศูนย์
   - **W11**: ทดลอง `scores.Remove(100)` -> คืนค่า `False` โดยไม่เกิด Error และขนาด List ยังคงเดิม
4. **บันทึกภาพหน้าจอผลการรันทุกขั้น (W01–W16)**
   - บันทึกภาพโค้ด `Program.cs` คู่กับผลรันจริงจาก Terminal ครบทั้ง 16 ขั้นในโฟลเดอร์ [`screenshots/`](./screenshots)

---

## ตารางสรุปผลการฝึกปฏิบัติ W01–W16 (เชื่อมโยงสไลด์ L01–L36)

| ขั้น | หัวข้อ | สไลด์อ้างอิง | โฟลเดอร์โปรเจกต์ | ภาพผลการรัน |
|---|---|---|---|---|
| **W01** | เตรียม .NET SDK และรัน Starter | L01–L05 | [`01_Starter`](./01_Starter) | ![W01](./screenshots/W01_Starter.png) |
| **W02** | แก้ไขข้อความและรัน Starter | L06 | [`02_StageCode/W02`](./02_StageCode/W02) | ![W02](./screenshots/W02.png) |
| **W03** | Array 1 มิติ และลูป `for` | L04–L07, L09 | [`02_StageCode/W03`](./02_StageCode/W03) | ![W03](./screenshots/W03.png) |
| **W04** | แก้ไขสมาชิกผ่าน Index และลูป `foreach` | L06, L08 | [`02_StageCode/W04`](./02_StageCode/W04) | ![W04](./screenshots/W04.png) |
| **W05** | หาผลรวมและค่าเฉลี่ย (Accumulator & Casting) | L10–L11 | [`02_StageCode/W05`](./02_StageCode/W05) | ![W05](./screenshots/W05.png) |
| **W06** | หาค่าสูงสุดและต่ำสุด (Max / Min) | L12 | [`02_StageCode/W06`](./02_StageCode/W06) | ![W06](./screenshots/W06.png) |
| **W07** | Linear Search / `Clone()` / `Array.Sort()` + ทดลอง `target=100` | L13–L15 | [`02_StageCode/W07`](./02_StageCode/W07) | ![W07](./screenshots/W07.png) |
| **W08** | อาร์เรย์สองมิติ `int[,]` และ `GetLength()` | L16–L19 | [`02_StageCode/W08`](./02_StageCode/W08) | ![W08](./screenshots/W08.png) |
| **W09** | อาร์เรย์ซ้อน `int[][]` (Jagged Array) + ทดลอง `new int[0]` | L20–L22 | [`02_StageCode/W09`](./02_StageCode/W09) | ![W09](./screenshots/W09.png) |
| **W10** | `List<T>`: `Add()`, `AddRange()`, `Insert()` | L23–L24 | [`02_StageCode/W10`](./02_StageCode/W10) | ![W10](./screenshots/W10.png) |
| **W11** | `List<T>`: `Remove()`, `RemoveAt()`, `Contains()`, `IndexOf()`, `Sort()` + ทดลอง `Remove(100)` | L25–L27 | [`02_StageCode/W11`](./02_StageCode/W11) | ![W11](./screenshots/W11.png) |
| **W12** | แปลงข้อมูลระหว่าง Array และ `List<T>` (`ToArray()`) | L28–L29 | [`02_StageCode/W12`](./02_StageCode/W12) | ![W12](./screenshots/W12.png) |
| **W13** | การจัดการ String (`Trim`, `Replace`, `ToUpper`, `Substring`, `Equals`) | L30–L33, L35 | [`02_StageCode/W13`](./02_StageCode/W13) | ![W13](./screenshots/W13.png) |
| **W14** | `Split()`, `int.TryParse()`, `string.Join()` | L34, L36 | [`02_StageCode/W14`](./02_StageCode/W14) | ![W14](./screenshots/W14.png) |
| **W15** | โปรแกรมประมวลผลคะแนนแบบโต้ตอบ (`75,82,abc,90,79`) | L36 | [`02_StageCode/W15`](./02_StageCode/W15) | ![W15](./screenshots/W15.png) |
| **W16** | ทดสอบอัตโนมัติ 10 กรณี (`03_Completed` + `verify.py`) | L36 | [`04_TestCases`](./04_TestCases) | ![W16](./screenshots/W16_TestCases.png) |
