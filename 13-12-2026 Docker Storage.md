## 1. ตรวจสอบ Docker Compose Configuration
เริ่มจากเข้าโฟลเดอร์ Lab:
cd "D:\Downloads\learn\labs\00-network-and-paths"

ตรวจสอบ Configuration ด้วยคำสั่ง:
Get-Content .\compose.yaml

พบการตั้งค่า Storage ดังนี้:
volumes:
  - ./site:/www:ro
  - exercise-data:/state

ความหมายของ Storage ทั้ง 3 แบบ
ประเภท	ตำแหน่ง	หน้าที่
Bind Mount	./site:/www:ro	เชื่อมไฟล์เว็บไซต์บน Windows เข้ากับ Container
Named Volume	exercise-data:/state	เก็บข้อมูลให้คงอยู่แม้สร้าง Container ใหม่
Writable Layer	/tmp/volume-lab	เก็บข้อมูลภายใน Container


## 2. ทดลองแก้ไขไฟล์ HTML ผ่าน Bind Mount
เปิดไฟล์เว็บไซต์บน Windows:
notepad .\site\index.html

จากนั้นค้นหาข้อความเดิม:
<h1>Hello Docker network lab</h1>

แล้วแก้ไขเป็น:
<h1>Docker Bind Mount Test - FIT</h1>

บันทึกไฟล์ด้วย Ctrl + S


## 3. ตรวจสอบผลการแก้ไขผ่านหน้าเว็บไซต์
เปิดเว็บไซต์:

http://localhost:18082

พบว่าหัวข้อเว็บไซต์เปลี่ยนจาก:

Hello Docker network lab

เป็น:

Docker Bind Mount Test - FIT ✅

แสดงว่า Container สามารถอ่านไฟล์ HTML ที่แก้ไขจาก Windows ได้จริง

สิ่งสำคัญคือ ไม่ต้อง Build Docker Image ใหม่หลังจากแก้ไขไฟล์ HTML

เพราะ Docker ใช้ Bind Mount เชื่อมไฟล์จาก Host เข้ากับ Container โดยตรง

## 4. ตรวจสอบไฟล์ภายใน Container
เพื่อยืนยันว่าการเปลี่ยนแปลงไม่ได้เกิดขึ้นเฉพาะบน Browser จึงใช้คำสั่ง:
docker compose exec receiver grep -n "Docker Bind Mount Test" /www/index.html

ผลลัพธ์จริง:
5:<div class="intro">...<h1>Docker Bind Mount Test - FIT</h1>...


## 5. เปรียบเทียบ Storage ทั้ง 3 แบบ
นำผลการทดลองครั้งนี้มารวมกับหลักฐานจากข้อ 1 ที่เราทำไปก่อนหน้า
คุณสมบัติ	Bind Mount	Named Volume	Writable Layer
ตำแหน่งข้อมูล	Host (Windows)	Docker-managed volume	Container
แก้ไฟล์จาก Host ได้โดยตรง	✅	ไม่ใช่วิธีใช้งานหลัก	ไม่ใช่วิธีใช้งานหลัก
ข้อมูลอยู่หลัง Recreate	✅	✅	❌
เหมาะกับ	Source Code, HTML, Config	Database, Logs, Persistent Data	ไฟล์ชั่วคราว

<img width="1165" height="497" alt="Screenshot 2026-12-15 142943" src="https://github.com/user-attachments/assets/7f7e0873-3409-4cdc-acd9-404ea0fdf261" />

<img width="1458" height="406" alt="Screenshot 2026-12-15 143953" src="https://github.com/user-attachments/assets/fa837bae-9b66-459a-826b-296a5f8db76c" />


