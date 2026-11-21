# CoC Publications Dashboard

เว็บแดชบอร์ดสำหรับดูและจัดการผลงานวิชาการของ College of Computing มีกราฟ ตัวกรอง นำเข้า CSV จัดการข้อมูล (CRUD) และประวัติการเปลี่ยนแปลง ใช้ Python ให้บริการหน้าเว็บและ API พร้อมเลือกแหล่งเก็บข้อมูลได้สามแบบ: Google Sheets ผ่าน Service Account, Google Sheets ผ่าน Apps Script หรือไฟล์ JSON ในเครื่อง

## เริ่มใช้งานแบบ manual

ดูคู่มือทีละขั้นสำหรับ Windows PowerShell, การตั้งค่า Google Sheets/Apps Script และการแก้ปัญหาได้ที่ [MANUAL_SETUP.md](MANUAL_SETUP.md).

สรุปการเริ่มบน Windows:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

แก้ `.env` ให้ตั้ง `ADMIN_USER` และ `ADMIN_PASSWORD` และเลือก backend ที่ต้องการ จากนั้นรัน:

```powershell
python server.py
```

เปิด <http://localhost:8000> แล้วล็อกอินด้วยบัญชีผู้ดูแล กด `Ctrl+C` ที่หน้าต่าง PowerShell เพื่อหยุดเซิร์ฟเวอร์

## Backend และการตั้งค่าที่จำเป็น

ตั้งค่าใน `.env` ซึ่งถูกโหลดจากโฟลเดอร์โปรเจกต์โดยอัตโนมัติ:

| `STORAGE_BACKEND` | ค่าที่ต้องตั้งเพิ่ม | การใช้งาน |
| --- | --- | --- |
| `google_sheets` | `GOOGLE_SHEETS_SPREADSHEET_ID`, `GOOGLE_SERVICE_ACCOUNT_JSON` | เชื่อม Google Sheets API โดยตรงด้วย Service Account |
| `apps_script` | `GOOGLE_APPS_SCRIPT_URL`, `GOOGLE_APPS_SCRIPT_API_KEY` | เชื่อมผ่าน Apps Script Web App; โหลดข้อมูลเข้า cache เมื่อเริ่มระบบ |
| `local` | ไม่ต้องมี Google credentials | เก็บข้อมูลใน `storage/` เป็น JSON; เหมาะกับทดลองในเครื่อง |

ต้องกำหนด `ADMIN_USER` และ `ADMIN_PASSWORD` ไม่ว่าเลือก backend ใด ควรใช้รหัสผ่านยาวและไม่ซ้ำ ส่วนแท็บ Google Sheets ใช้ชื่อ `publications`, `staff_programs`, `changes` และระบบสร้างแท็บ/หัวคอลัมน์ให้เมื่อเริ่มครั้งแรก หากแท็บ `publications` ว่าง ระบบจะนำข้อมูลตั้งต้นจาก `data.json` เข้าไป; จะไม่เขียนทับแท็บที่มีข้อมูลแล้ว

สำหรับ Apps Script เมื่อแก้ชีตจากภายนอก ให้กด **↻ Sync Sheets** บนหน้าแดชบอร์ดเพื่อโหลดข้อมูลทั้งสามแท็บเข้า cache ใหม่ หรือ restart เซิร์ฟเวอร์

## ใช้ Docker

หลังสร้างและกรอก `.env` แล้ว รัน:

```powershell
docker compose up --build -d
```

เปิด <http://localhost:8000>. ดู log ด้วย `docker compose logs -f`; หยุดด้วย `docker compose down`. ข้อมูล JSON ใน Docker เก็บใน named volume `coc_data`.

## Deploy

Dockerfile ตั้ง `HOST=0.0.0.0` และใช้ `PORT` จาก environment. บน hosting ให้ตั้ง environment variables ตาม backend ที่เลือก, กำหนดรหัสผ่านผู้ดูแล และเปิด HTTPS. ห้ามนำ `.env` หรือ Service Account key ขึ้น GitHub. Google Sheets เป็นแหล่งข้อมูลหลักได้โดยไม่ต้องพึ่ง persistent disk; สำหรับ `local` ต้องมี persistent storage เพื่อเก็บโฟลเดอร์ `storage/`.

## ความปลอดภัยและข้อจำกัด

- ห้าม commit `.env`, JSON key หรือฝัง secret ใน HTML/JavaScript.
- ใช้ HTTPS เมื่อเปิดให้เข้าจากเครือข่ายภายนอก เพราะหน้าแก้ไขใช้ HTTP Basic Authentication.
- แอปนี้ใช้บัญชีผู้ดูแลเดียวและออกแบบมาสำหรับผู้แก้ไขจำนวนน้อย ไม่ควรให้หลายคนแก้พร้อมกันโดยไม่มีการจัดการ concurrency เพิ่ม.
- สำรอง Google Spreadsheet และทดลองกับสำเนาก่อนใช้ข้อมูลจริง.

## ไฟล์คู่มือเพิ่มเติม

- [คู่มือติดตั้งและตั้งค่าด้วยตนเอง](MANUAL_SETUP.md)
- [ตั้งค่า Apps Script สำหรับ row-level CRUD](ROW_CRUD_SETUP.md)
- [ตั้งค่า Apps Script สำหรับ single-request CRUD](SINGLE_REQUEST_SETUP.md)
