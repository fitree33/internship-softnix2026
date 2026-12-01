# แบบฝึกข้อ 2: Vector หยุด แต่ Producer ยังส่ง Log

## 1. เปิดระบบ Docker กลับมาทำงาน
เริ่มต้นวันนี้เราตรวจสอบ Container ด้วยคำสั่ง:
docker compose ps
docker compose ps -a


พบว่า Container หลักหยุดทำงานและขึ้นสถานะ Exited (255)

จากนั้นเปิดบริการกลับมา ได้แก่:
- Kafka
- Playground
- syslog-ng
- Vector
- ClickHouse
ผลลัพธ์: ระบบทั้งหมดกลับมาทำงานได้ โดย ClickHouse ใช้ Version 26.8.36.3 ที่เราแก้ปัญหาไว้ก่อนหน้านี้
## 2. ทดลองส่ง SSH Log ผ่าน Playground
เข้าเว็บไซต์:

http://localhost:18081

เลือก Sample ประเภท SSH Failed Login แล้วส่งเข้าสู่ Pipeline

ระบบสามารถประมวลผลข้อมูลจนถึง Stage Normalize ได้สำเร็จ

ตัวอย่างข้อมูลที่ Vector แยกออกมา:
Field	Value
event.action	ssh-login-failed
event.outcome	failure
user.name	admin
source.ip	192.0.2.30
source.port	55123
host.name	linux-lab

สิ่งที่ได้เรียนรู้: Vector สามารถแปลง Raw Log ให้เป็นข้อมูลแบบมีโครงสร้าง เพื่อใช้ในการค้นหา วิเคราะห์ และตรวจจับเหตุการณ์ด้าน Security
## 3. จำลองเหตุการณ์ Vector หยุดทำงาน
ใช้คำสั่ง:
docker compose stop vector


จากนั้นส่ง Synthetic Logs ผ่าน Playground จำนวน 3 รายการ
ลำดับ	ประเภท Log	ตัวอย่างเหตุการณ์
1	SSH	Login ไม่สำเร็จ
2	Firewall	อนุญาตการเชื่อมต่อ
3	Application	ปฏิเสธการเชื่อมต่อ

ผลที่พบ:
- Playground ยังส่ง Log ได้
- Stage Snapshots แสดง 0 / 4
- ทุก Stage ขึ้น WAITING
เนื่องจาก Vector หยุดทำงาน จึงยังไม่มีการประมวลผล Log ใหม่
## 4. ตรวจสอบ Log ที่ syslog-ng
ใช้คำสั่ง:
docker compose exec syslog-ng tail -n 3 /var/log/learn/transport.ndjson


ผลลัพธ์: พบ Log ทั้ง 3 รายการที่ส่งระหว่าง Vector หยุดทำงาน

แสดงว่า syslog-ng ยังสามารถรับ Log ได้ตามปกติ
## 5. ตรวจสอบ Kafka Consumer Lag
ใช้คำสั่ง:
docker compose exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka:9092 --describe --group vector-learn


พบผลลัพธ์:
CURRENT-OFFSET  4
LOG-END-OFFSET  7
LAG             3


ความหมาย:
- Current Offset = 4
- Log End Offset = 7
- Lag = 3
แสดงว่ามี Log ใหม่ 3 รายการอยู่ใน Kafka และรอ Vector กลับมาอ่าน

จากนั้นใช้ Kafka Console Consumer อ่าน Record ที่ Offset 4–6 โดยตรง พบข้อมูลครบทั้ง 3 รายการ

สิ่งที่ได้เรียนรู้: Kafka ยังเก็บข้อมูลไว้ แม้ Consumer จะหยุดทำงานชั่วคราว
## 6. เปิด Vector กลับมาทำงาน
เปิด Vector ด้วยคำสั่ง:
docker compose start vector


จากนั้นตรวจสอบ Consumer Lag อีกครั้ง

ผลลัพธ์:
CURRENT-OFFSET  7
LOG-END-OFFSET  7
LAG             0

## 7. ตรวจสอบข้อมูลใน ClickHouse ด้วย SQL
หลังจาก Vector กลับมาทำงาน เราตรวจสอบฐานข้อมูล ClickHouse

พบตาราง:
Table	จำนวนแถวที่รายงาน
learn.events	4
learn.dead_letter	0

จากนั้นใช้คำสั่ง:
DESCRIBE TABLE learn.events;


เพื่อดูโครงสร้างตาราง เช่น run_id, event_id, source_ip, user_name, action และ raw

สุดท้ายใช้ SQL ค้นหาข้อมูลจาก Run ID ของ Log ทั้ง 3 รายการที่ส่งตอน Vector หยุด
ผลลัพธ์ที่ได้จริง
Log	Action	Username	Source IP
Firewall	allow	intern	192.0.2.10
SSH	ssh-login-failed	admin	192.0.2.30
Application	deny	alice	192.0.2.20

 พบข้อมูลครบทั้ง 3 รายการใน ClickHouse
พิสูจน์ว่า Log ที่ค้างอยู่ใน Kafka สามารถถูก Vector นำกลับมาประมวลผลและบันทึกลงฐานข้อมูลได้สำเร็จ

<img width="1882" height="847" alt="Screenshot 2026-12-01 143121" src="https://github.com/user-attachments/assets/68d3a407-97bc-4812-8152-025fdc930e6f" />
<img width="1882" height="866" alt="Screenshot 2026-12-01 143128" src="https://github.com/user-attachments/assets/e74272e7-da59-435b-b88e-a3b10281b381" />

<img width="1471" height="341" alt="Screenshot 2026-12-01 144018" src="https://github.com/user-attachments/assets/f2eddd89-3ecb-42c7-bce4-e2577fd1a90b" />
<img width="1635" height="608" alt="Screenshot 2026-12-01 144135" src="https://github.com/user-attachments/assets/12403d5f-7d53-403c-86cd-e7ff10dabfc4" />

<img width="1462" height="696" alt="Screenshot 2026-12-01 145526" src="https://github.com/user-attachments/assets/af606970-d145-40f7-b658-00079ff8cc46" />
<img width="1166" height="783" alt="Screenshot 2026-12-01 150531" src="https://github.com/user-attachments/assets/d3c23dc7-4942-40ca-9234-6e2cfe3b59ab" />

<img width="1210" height="355" alt="Screenshot 2026-12-01 150543" src="https://github.com/user-attachments/assets/cda33975-9c1b-4cdc-9c2b-4c74ebfa6710" />
<img width="1473" height="268" alt="Screenshot 2026-12-01 150640" src="https://github.com/user-attachments/assets/5d404fd4-d4f5-4941-b978-db22fe78ea28" />








