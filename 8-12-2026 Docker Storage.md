# Docker Storage

## 1. เปิดใช้งาน Docker Compose
เริ่มจากเข้าโฟลเดอร์ Lab:
cd "D:\Downloads\learn\labs\00-network-and-paths"


ตรวจสอบพบไฟล์ compose.yaml พร้อมโฟลเดอร์ receiver และ site

จากนั้นรัน:
docker compose up -d --build --wait
docker compose ps


ผลการตรวจสอบพบว่า Container ทั้งสองทำงานปกติ
Container	หน้าที่	สถานะ
receiver	Go HTTP Server รับและบันทึกข้อมูล	Healthy
sender	BusyBox สำหรับส่ง Request	Up

ระบบเปิดให้เข้าผ่าน http://localhost:18082
## 2. ทดลองบันทึกข้อความ 3 ครั้ง
เปิดหน้าเว็บแล้วกรอกข้อความ hello from intern และกด บันทึกทั้งสองที่ จำนวน 3 ครั้ง

ระบบบันทึกข้อความลงไฟล์ events.jsonl สองตำแหน่ง ได้แก่
- Named Volume: /state/events.jsonl
- Writable Layer: /tmp/volume-lab/events.jsonl
ผลการทดลองก่อน Recreate:
ที่เก็บข้อมูล	จำนวน
Named Volume	3 รายการ
Writable Layer	3 รายการ

ทั้งสองฝั่งมี Event ID ตรงกัน แสดงว่าข้อมูลจากการบันทึกแต่ละครั้งถูกเก็บไว้ทั้งสองตำแหน่ง
## 3. ทดลองสร้าง Container ใหม่ (Recreate)
ตรวจสอบ Container ID เดิมด้วยคำสั่ง:
docker compose ps -q receiver


จากนั้นสร้าง Receiver ใหม่:
docker compose up -d --force-recreate receiver


และตรวจสอบ Container ID อีกครั้ง พบว่าเปลี่ยนจาก 32f613c4458e... เป็น 8e78a1484ffc...

จึงยืนยันได้ว่า Docker สร้าง Container ใหม่ขึ้นมาจริง

## 4. ตรวจสอบข้อมูลหลัง Recreate
กลับไปหน้าเว็บแล้วกด อ่านข้อมูลอีกครั้ง โดยยังไม่เพิ่มข้อความใหม่

พบว่า Named Volume ยังมีข้อมูล 3 บรรทัด ส่วนไฟล์ใน Writable Layer ของ Container ใหม่ไม่มีอยู่แล้ว

สาเหตุ: Named Volume มีวงจรชีวิตแยกจาก Container แต่ Writable Layer เป็นพื้นที่เก็บข้อมูลของ Container แต่ละตัว เมื่อ Recreate ข้อมูลเดิมจึงไม่ถูกย้ายตามมา

## 5. ทดลองบันทึกข้อมูลเพิ่มอีก 1 ครั้ง
บันทึกข้อความ event 4 ผ่านหน้าเว็บ แล้วตรวจสอบจำนวนบรรทัดอีกครั้ง

ผลลัพธ์จริงจาก PowerShell:
4 /state/events.jsonl
1 /tmp/volume-lab/events.jsonl


สรุปผลการทดลองทั้งหมด:
ช่วงการทดลอง	Named Volume	Writable Layer
บันทึกครั้งแรก 3 รายการ	3	3
หลัง Recreate	3	0
บันทึกเพิ่มอีก 1 รายการ	4	1

<img width="1228" height="843" alt="Screenshot 2026-12-09 141832" src="https://github.com/user-attachments/assets/cff5f301-0a53-476d-a999-3d50f453ccb9" />

<img width="1142" height="596" alt="Screenshot 2026-12-09 143344" src="https://github.com/user-attachments/assets/9771da70-2221-406b-a337-eb95767c2ac4" />

<img width="1433" height="190" alt="Screenshot 2026-12-09 143929" src="https://github.com/user-attachments/assets/5966f0b8-dc0e-4cba-8662-b646c537a2fb" />

