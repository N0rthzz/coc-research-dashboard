# คู่มือติดตั้งและตั้งค่าด้วยตนเอง

คู่มือนี้ใช้ Windows PowerShell เป็นตัวอย่าง คำสั่ง Python ใช้ได้บน macOS/Linux เช่นกัน โดยเปลี่ยนคำสั่งสร้าง virtual environment ตามระบบปฏิบัติการ

## 1. เตรียมเครื่อง

ติดตั้ง Python 3.12 และ Git (ถ้าจะ clone repository) จากนั้นเปิด PowerShell ในโฟลเดอร์โปรเจกต์ ตรวจสอบ Python:

```powershell
py -3.12 --version
```

ถ้าใช้ ZIP ให้แตกไฟล์และเปิด PowerShell ในโฟลเดอร์ที่มี `server.py` และ `requirements.txt`.

## 2. สร้าง environment และติดตั้งแพ็กเกจ

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

ถ้า PowerShell แจ้งว่าไม่อนุญาตให้รัน activation script ให้ใช้คำสั่งนี้แทน ซึ่งติดตั้งแพ็กเกจลง virtual environment โดยตรง:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 3. สร้างไฟล์ตั้งค่า

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

ถ้ามี `.env` อยู่แล้วให้เก็บไฟล์เดิมและแก้เฉพาะค่าที่จำเป็น ไม่ต้องคัดลอกทับ เปิด `.env` ด้วย editor แล้วกำหนดอย่างน้อย:

```dotenv
ADMIN_USER=admin
ADMIN_PASSWORD=ใส่รหัสผ่านยาวและไม่ซ้ำ
STORAGE_BACKEND=local
```

ตั้ง `ADMIN_USER`/`ADMIN_PASSWORD` ก่อนเริ่มเซิร์ฟเวอร์ทุกครั้ง อย่าใส่เครื่องหมาย quote รอบค่าโดยไม่จำเป็น และอย่าแชร์หรือ commit `.env`.

### ตัวเลือก A: Google Sheets API + Service Account

1. ใน [Google Cloud Console](https://console.cloud.google.com/) เลือกหรือสร้าง project แล้วเปิด **Google Sheets API**.
2. สร้าง Service Account และสร้าง JSON key เก็บไว้ในที่ปลอดภัย
3. สร้าง Google Spreadsheet แล้วคัดลอก Spreadsheet ID จาก URL `https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit`.
4. กด Share ที่ชีตและเพิ่มอีเมลของ Service Account ด้วยสิทธิ์ **Editor**.
5. แก้ `.env`:

   ```dotenv
   STORAGE_BACKEND=google_sheets
   GOOGLE_SHEETS_SPREADSHEET_ID=ใส่-spreadsheet-id
   GOOGLE_SERVICE_ACCOUNT_JSON={"type":"service_account",...}
   ```

   ใส่เนื้อหา JSON key ทั้งก้อนเป็นบรรทัดเดียวในค่า `GOOGLE_SERVICE_ACCOUNT_JSON` และเก็บ `.env` เป็นความลับ
6. เมื่อเริ่มระบบครั้งแรก แอปจะสร้างแท็บ `publications`, `staff_programs`, `changes` และใส่ข้อมูลจาก `data.json` เฉพาะเมื่อแท็บ `publications` ยังว่าง

### ตัวเลือก B: Google Sheets ผ่าน Apps Script

ใช้ตัวเลือกนี้ถ้า Apps Script `Code.gs` และ Web App ถูกตั้งค่าไว้แล้ว:

```dotenv
STORAGE_BACKEND=apps_script
GOOGLE_APPS_SCRIPT_URL=https://script.google.com/macros/s/DEPLOYMENT_ID/exec
GOOGLE_APPS_SCRIPT_API_KEY=ใส่-api-key
```

URL ต้องเป็น Web App URL ที่ลงท้าย `/exec`. ดูขั้นตอนอัปเดต Apps Script และ deploy เวอร์ชันใหม่ใน [ROW_CRUD_SETUP.md](ROW_CRUD_SETUP.md) หรือ [SINGLE_REQUEST_SETUP.md](SINGLE_REQUEST_SETUP.md) ให้ใช้คู่มือที่ตรงกับ `Code.gs` ในโปรเจกต์ Apps Script ของคุณ

### ตัวเลือก C: JSON ในเครื่อง

ตั้ง `STORAGE_BACKEND=local`. เมื่อเริ่มครั้งแรก แอปจะสร้าง `storage/` และไฟล์ข้อมูลจาก `data.json`. ไฟล์ที่เปลี่ยนแปลงจะอยู่ใน `storage/` ไม่ได้เขียนกลับ `data.json`.

## 4. เริ่มและหยุดเซิร์ฟเวอร์

```powershell
python server.py
```

เปิด <http://localhost:8000> แล้วกรอก `ADMIN_USER` และ `ADMIN_PASSWORD`. หยุดเซิร์ฟเวอร์โดยกลับไปที่ PowerShell แล้วกด `Ctrl+C`. ค่าเริ่มต้น bind เฉพาะ `127.0.0.1`; หากต้องการเข้าจากเครื่องอื่นในเครือข่าย ให้ตั้ง `HOST=0.0.0.0` และจำกัดการเข้าถึงผ่าน firewall/proxy ที่เหมาะสม

ถ้าต้องการเปลี่ยน port ตั้ง `PORT` ใน `.env` เช่น `PORT=8080` แล้วเปิด port นั้นแทน

## 5. ตรวจการเชื่อมต่อและข้อมูล

- หน้าเว็บเปิดได้และแสดง dashboard หลังล็อกอิน
- Google Sheets: ตรวจว่ามีสามแท็บที่แอปใช้ และมีข้อมูลใน `publications`
- Apps Script: การแก้ชีตโดยตรงไม่อัปเดต cache ทันที ให้กด **↻ Sync Sheets** หรือ restart เซิร์ฟเวอร์
- Local: ตรวจไฟล์ `storage/publications.json`, `storage/staff_programs.json`, `storage/changes.jsonl`

ทดสอบ Create/Update/Delete ด้วยรายการชั่วคราวก่อนแก้ข้อมูลจริง หากใช้ Apps Script และคำขอล้มเหลวหลังบันทึก ให้ Sync Sheets และตรวจแท็บ `changes` ก่อนลองซ้ำ

## แก้ปัญหาที่พบบ่อย

- **แจ้งให้ตั้ง `ADMIN_USER`/`ADMIN_PASSWORD`:** ตรวจว่า `.env` อยู่โฟลเดอร์เดียวกับ `server.py` และติดตั้ง `python-dotenv` จาก `requirements.txt` แล้ว
- **เชื่อม Google Sheets ไม่ได้:** ตรวจ Spreadsheet ID, แชร์ชีตให้ Service Account เป็น Editor, เปิด Google Sheets API และตรวจว่า JSON key ทั้งก้อนอยู่ใน `.env` ถูกต้อง
- **Apps Script แจ้ง URL/API key ไม่ถูกตั้ง:** ตรวจ `GOOGLE_APPS_SCRIPT_URL` (ลงท้าย `/exec`) และ `GOOGLE_APPS_SCRIPT_API_KEY`; ตรวจ Script Property ที่ตรงกันและ deployment ล่าสุด
- **port 8000 ถูกใช้งาน:** ตั้ง `PORT` เป็น port อื่นใน `.env` แล้วเริ่มใหม่
- **ข้อมูลไม่ตรงกับชีต (Apps Script):** กด **↻ Sync Sheets** เพื่อโหลดข้อมูลล่าสุดเข้า cache
- **ข้อมูล local หายหลังย้ายเครื่อง:** คัดลอกโฟลเดอร์ `storage/` ไปด้วย; `data.json` เป็นข้อมูลตั้งต้น ไม่ใช่ไฟล์เก็บการแก้ไขปัจจุบัน
