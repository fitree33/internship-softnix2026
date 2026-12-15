# Network and Docker Paths

เตรียมระบบ Docker Compose
เริ่มจากเข้าโฟลเดอร์ Lab
cd "D:\Downloads\learn\labs\00-network-and-paths"

เปิดใช้งานระบบ
docker compose up -d --build --wait
docker compose ps

ระบบประกอบด้วย Container 2 ตัว
Container	หน้าที่
sender	BusyBox ใช้ส่ง HTTP Request
receiver	Go HTTP Server รับข้อมูลและบันทึกไฟล์


สามารถเข้าใช้งานหน้าเว็บไซต์ผ่าน http://localhost:18082


## 1: ทดลอง Named Volume และ Writable Layer
สิ่งที่ทำ
เริ่มจากทดลองบันทึกข้อความผ่านหน้าเว็บไซต์จำนวน 3 ครั้ง โดยระบบจะบันทึกข้อมูลลง Storage สองตำแหน่งพร้อมกัน
ประเภท Storage	ตำแหน่ง
Named Volume	/state/events.jsonl
Writable Layer	/tmp/volume-lab/events.jsonl


ตรวจสอบจำนวนข้อมูลด้วยคำสั่ง
docker compose exec receiver wc -l /state/events.jsonl
docker compose exec receiver wc -l /tmp/volume-lab/events.jsonl

ผลการทดลองครั้งแรก: ทั้งสองตำแหน่งมีข้อมูล 3 รายการเท่ากัน

จากนั้นทดลองสร้าง Receiver Container ใหม่
docker compose up -d --force-recreate receiver

ผลลัพธ์
ช่วงการทดลอง	Named Volume	Writable Layer
ก่อน Recreate	3	3
หลัง Recreate	3	0
บันทึกเพิ่มอีก 1 ครั้ง	4	

## 2: ทดลอง Docker Network
สิ่งที่ทำ
ทดลองให้ Container sender ส่ง HTTP Request ไปยัง Container receiver ผ่าน Docker Network

โครงสร้างการทำงานคือ

BusyBox Sender → Docker DNS → Go Receiver → Storage

เริ่มจากส่ง HTTP POST พร้อมข้อความ log from sender
docker --% compose exec sender wget -qO- --header="Content-Type: application/json" --post-data="{\"message\":\"log from sender\"}" http://receiver:8080/api/notes

ระหว่างทดลองพบปัญหาการส่ง JSON ผ่าน PowerShell เนื่องจากการตีความเครื่องหมายคำพูด จึงแก้โดยใช้ docker --%

หลังจากแก้ไข สามารถส่งข้อมูลได้สำเร็จ

จากนั้นทดลองอ่านข้อมูลผ่าน HTTP GET
docker compose exec sender wget -qO- http://receiver:8080/api/state

พบว่า Receiver ส่งข้อมูล JSON กลับมาได้ตามปกติ
ผลลัพธ์
การตรวจสอบ	ผล
HTTP POST จาก Sender ไป Receiver	✅ สำเร็จ
HTTP GET ผ่าน Docker Network	✅ สำเร็จ
Named Volume	5 รายการ
Writable Layer	2 รายการ
Event ID ของข้อความที่ส่ง	ตรงกันทั้งสองฝั่ง


จากนั้นทดลองเรียก localhost:8080 ภายใน Sender
docker compose exec sender wget -T 2 -qO- http://localhost:8080

ผลลัพธ์
wget: can't connect to remote host (127.0.0.1): Connection refused

เป็นผลที่คาดหวัง เพราะ localhost ภายใน Sender หมายถึง Sender เอง ไม่ใช่ Receiver

## 3: เปรียบเทียบ Docker Storage ทั้ง 3 แบบ
สิ่งที่ทำ
ตรวจสอบไฟล์ compose.yaml
Get-Content .\compose.yaml

พบการตั้งค่า
volumes:
  - ./site:/www:ro
  - exercise-data:/state

จากนั้นทดลองใช้ Bind Mount โดยเปิดไฟล์ HTML บน Windows
notepad .\site\index.html

แก้ข้อความหัวข้อเว็บไซต์จาก
<h1>Hello Docker network lab</h1>

เป็น
<h1>Docker Bind Mount Test - FIT</h1>

บันทึกไฟล์และ Refresh เว็บไซต์

พบว่าหัวข้อเว็บไซต์เปลี่ยนตามทันที โดยไม่ต้อง Build Docker Image ใหม่

ตรวจสอบไฟล์ภายใน Container
docker compose exec receiver grep -n "Docker Bind Mount Test" /www/index.html

ผลลัพธ์พบข้อความใหม่ภายใน Container จริง
เปรียบเทียบ Storage ทั้ง 3 ประเภท
Storage	หน้าที่	หลัง Recreate
Bind Mount	เชื่อมไฟล์บน Windows กับ Container	ข้อมูลบน Host ยังอยู่
Named Volume	เก็บข้อมูลแบบ Persistent	ข้อมูลยังอยู่
Writable Layer	เก็บข้อมูลภายใน Container	ข้อมูลเดิมไม่ติดมา

## 4: Restart vs Recreate vs Down
ข้อนี้เป็นการทดลองเรื่อง Container Lifecycle เพื่อดูว่าคำสั่งจัดการ Container แต่ละแบบส่งผลต่อข้อมูลอย่างไร
การทดลองที่ 1 — Restart
รันคำสั่ง
docker compose restart receiver

จากนั้นตรวจสอบจำนวน Event
Storage	ก่อน Restart	หลัง Restart
Named Volume	6	6
Writable Layer	3	3


ผล: ข้อมูลยังอยู่ครบทั้งสองตำแหน่ง เพราะเป็นการ Restart Container เดิม
การทดลองที่ 2 — Force Recreate
รันคำสั่ง
docker compose up -d --force-recreate receiver

ผลการทดลอง
Storage	ก่อน Recreate	หลัง Recreate
Named Volume	6	6
Writable Layer	3	0


ผล: Named Volume ยังคงเก็บข้อมูลได้ แต่ Writable Layer ของ Container เดิมไม่ติดมากับ Container ใหม่
การทดลองที่ 3 — Down แล้ว Up
ก่อนทดลองบันทึกข้อมูลเพิ่มเป็น 7 รายการใน Named Volume และ 1 รายการใน Writable Layer

จากนั้นรัน
docker compose down
docker compose up -d --wait

ผลการทดลอง
Storage	ก่อน Down	หลัง Down + Up
Named Volume	7	7
Writable Layer	1	0


ผล: Docker ลบ Container และ Network แต่ยังเก็บ Named Volume ไว้
การทดลองที่ 4 — Down -v แล้ว Up
ก่อนลบข้อมูล ได้สำรองไฟล์จาก Container มาเก็บไว้บน Windows
docker cp cybot-learn-network-receiver-1:/state/events.jsonl .\events-backup.jsonl

สำรองสำเร็จ โดยไฟล์อยู่ที่

D:\Downloads\learn\labs\00-network-and-paths\events-backup.jsonl

จากนั้นทดลองลบ Container พร้อม Named Volume
docker compose down -v

แล้วเปิดระบบใหม่
docker compose up -d --wait

ตรวจสอบข้อมูลผ่าน API
docker compose exec sender wget -qO- http://receiver:8080/api/state

ผลลัพธ์จริง
{
  "ephemeral": {
    "count": 0,
    "events": []
  },
  "instance": "c30bc864a932",
  "persistent": {
    "count": 0,
    "events": []
  }
}

ผล: ข้อมูลทั้งสองตำแหน่งเหลือ 0 รายการ เพราะ Named Volume เดิมถูกลบ และ Docker สร้าง Volume ใหม่ขึ้นมา
สรุปข้อ 4
คำสั่ง	Named Volume	Writable Layer
Restart	✅ ข้อมูลอยู่	✅ ข้อมูลอยู่
Force Recreate	✅ ข้อมูลอยู่	❌ ข้อมูลเดิมหาย
Down + Up	✅ ข้อมูลอยู่	❌ ข้อมูลเดิมหาย
Down -v + Up	❌ ข้อมูลเดิมหาย	❌ ข้อมูลเดิมหาย

<img width="1456" height="566" alt="Screenshot 2026-12-15 151605" src="https://github.com/user-attachments/assets/4068f7ac-2050-4a37-9580-54870629f3d6" />
