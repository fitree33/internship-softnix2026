# Troubleshooting Log Pipeline

 ## 1. เริ่มต้นระบบ Docker Compose
ตรวจสอบสถานะ Container ด้วยคำสั่ง:
docker compose ps -a


พบว่า Container ทั้งหมดหยุดทำงาน จึงเริ่มเปิดระบบใหม่ด้วยคำสั่ง:
docker compose start kafka clickhouse playground
docker compose start syslog-ng vector
docker compose ps


ผลการตรวจสอบพบว่า Kafka, ClickHouse, Playground และ syslog-ng มีสถานะ Healthy ส่วน Vector มีสถานะ Up
## 2. ทดสอบส่ง Log ที่มีข้อมูลผิดพลาด
เปิด Playground ผ่าน http://localhost:18081 และเลือกตัวอย่าง Error · wrong field type

Raw Log ที่ใช้ทดสอบ:
<134>1 2026-11-11T03:03:00Z fw-lab firewall 123 LAB04 - srcip=192.0.2.10 dstport=oops action=allow


จุดที่ผิดพลาดคือ dstport=oops เนื่องจาก Port ต้องเป็นตัวเลขจำนวนเต็มที่อยู่ในช่วง 1–65535
## 3. ตรวจสอบผลผ่าน Stage Inspector
Stage	ผลลัพธ์
01 Raw input	✅ OK
02 Syslog envelope	✅ OK
03 Message body	✅ OK
04 Normalize	❌ ERROR

ระบบแสดงข้อความ:
parse_error.stage = "normalize"
parse_error.message = "port must be an integer between 1 and 65535"


สรุปได้ว่า Log ผ่านการรับข้อมูล การแยก Syslog และการ Parse ข้อความ แต่ไม่ผ่านการตรวจสอบชนิดข้อมูลในขั้นตอน Normalize
## 4. ตรวจสอบ Dead Letter ใน ClickHouse
ใช้ SQL ตรวจสอบจำนวน Log ที่ถูกเก็บในตาราง:
docker compose exec clickhouse clickhouse-client --query "SELECT count() FROM learn.dead_letter"


ผลลัพธ์: 1 รายการ

จากนั้นตรวจสอบโครงสร้างตารางด้วย DESCRIBE TABLE learn.dead_letter และตรวจสอบ Log ตาม run_id ที่ได้จาก Playground:
docker compose exec clickhouse clickhouse-client --query "SELECT run_id, error, raw FROM learn.dead_letter WHERE run_id = '5a74a317b04155234601d1ee9392117b' FORMAT Vertical"


ผลลัพธ์ยืนยันว่า Log ดังกล่าวถูกจัดเก็บใน learn.dead_letter จริง พร้อมข้อความต้นฉบับและสาเหตุข้อผิดพลาด
## 5. ความรู้ที่ได้รับ
- การใช้ Docker Compose เพื่อเปิดและตรวจสอบ Services
- การตรวจสอบเส้นทางการประมวลผล Log ผ่าน Stage Inspector
- การแยกความแตกต่างระหว่าง Parsing และ Normalization
- การตรวจสอบชนิดข้อมูลและช่วงค่าของ Port
- การใช้ SQL ตรวจสอบข้อมูลใน ClickHouse
- ความสำคัญของ Dead Letter ในการเก็บ Log ที่ประมวลผลไม่สำเร็จ เพื่อใช้ตรวจสอบและแก้ไขปัญหาย้อนหลัง

  <img width="1471" height="336" alt="Screenshot 2026-12-03 145044" src="https://github.com/user-attachments/assets/e47853f3-c3bf-4a05-87cc-ac359610336c" />
<img width="1450" height="580" alt="Screenshot 2026-12-03 145107" src="https://github.com/user-attachments/assets/1965a3d1-5404-4b2d-a940-2913695b1900" />
<img width="1223" height="773" alt="Screenshot 2026-12-03 142448" src="https://github.com/user-attachments/assets/4bb91f19-cdc4-4155-bf89-c6333ab5b096" />
