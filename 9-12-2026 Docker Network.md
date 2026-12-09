# Docker Network


## 1. เตรียมระบบ Docker Network
ใช้ระบบจาก Lab 00 ข้อ 1 ซึ่งเปิด Container ไว้แล้ว 2 ตัว ได้แก่
Container	หน้าที่
sender	BusyBox ใช้ส่ง HTTP Request
receiver	Go HTTP Server รับ Request และบันทึกข้อมูล

ทั้งสอง Container อยู่ใน Docker Compose Network เดียวกัน ชื่อ cybot-learn-network_default

## 2. ทดลองส่ง HTTP POST จาก Sender ไป Receiver
ใช้ PowerShell สั่งให้ Sender ส่ง JSON ผ่าน HTTP POST ไปยัง Receiver
docker --% compose exec sender wget -qO- --header="Content-Type: application/json" --post-data="{\"message\":\"log from sender\"}" http://receiver:8080/api/notes


ระหว่างทดลองพบปัญหา:
wget: bad address 'from'


เกิดจากการจัดการเครื่องหมายคำพูดของ JSON ใน Windows PowerShell ทำให้ Arguments ถูกแยกผิด

หลังแก้ไขด้วย docker --% สามารถส่ง Request ได้สำเร็จ

ผลลัพธ์ที่ได้รับ:
{
  "id": "eb99abd727c3ddec",
  "message": "log from sender",
  "saved_at": "2026-12-09T07:59:06.1439842Z"
}


แสดงว่า Receiver ได้รับข้อมูลและตอบกลับผ่าน HTTP API สำเร็จ
## 3. ตรวจสอบข้อมูลที่ Receiver บันทึก
หลังจากส่ง POST สำเร็จ ได้ตรวจสอบจำนวนข้อมูลทั้งสองตำแหน่งด้วยคำสั่ง:
docker compose exec receiver wc -l /state/events.jsonl
docker compose exec receiver wc -l /tmp/volume-lab/events.jsonl


ผลการตรวจสอบ:
Storage	ก่อนส่ง	หลังส่ง
Named Volume /state	4	5
Writable Layer /tmp/volume-lab	1	2

ยืนยันว่าการส่ง HTTP Request จาก Sender สามารถทำให้ Receiver บันทึกข้อมูลลงทั้ง Named Volume และ Writable Layer ได้จริง
## 4. ทดลองอ่านข้อมูลด้วย HTTP GET
ใช้คำสั่ง:
docker compose exec sender wget -qO- http://receiver:8080/api/state


ผลลัพธ์ API แสดงข้อมูล:
- persistent.count = 5 — ข้อมูลใน Named Volume
- ephemeral.count = 2 — ข้อมูลใน Writable Layer
- instance = "8e78a1484ffc" — Container ID ของ Receiver
- พบข้อความ log from sender ในประวัติทั้งสองฝั่ง โดยมี Event ID ตรงกัน
การทดลองนี้ยืนยันว่า Sender สามารถ ส่งและอ่านข้อมูลผ่าน HTTP ระหว่าง Container ได้ ไม่ใช่เพียงแค่ส่งข้อมูลอย่างเดียว
## 5. ทดลองใช้ localhost ภายใน Sender
ทดลองใช้คำสั่ง:
docker compose exec sender wget -T 2 -qO- http://localhost:8080


ผลลัพธ์:
wget: can't connect to remote host (127.0.0.1): Connection refused


การเชื่อมต่อล้มเหลวตามที่คาด เพราะ localhost ภายใน Sender หมายถึงตัว Sender เอง ซึ่งไม่มี HTTP Server เปิดอยู่ที่ Port 8080

<img width="1470" height="565" alt="Screenshot 2026-12-09 154540" src="https://github.com/user-attachments/assets/cf979883-2714-4ad0-ba2e-4bc1246aa7fb" />

