# Parse Syslog Envelope

## 1. เตรียมระบบและเปิด Docker Compose
เริ่มจากเข้าโฟลเดอร์ 02-syslog-envelope ตรวจสอบ Container ที่กำลังทำงาน และกำหนด Port 18082 สำหรับ Playground เพื่อใช้ในการทดลอง

จากนั้นรัน docker compose up -d --build และตรวจสอบสถานะด้วย docker compose ps พบว่า Playground มีสถานะ Healthy และ Vector ทำงานได้ตามปกติ
## 2. ทดลองแยกข้อมูล Syslog
ทดลองส่ง Log จำนวน 3 ประเภท ได้แก่ Firewall, Application JSON และ SSH Failed Login ผ่าน Playground
ประเภท Log	ผลการทดลอง
Firewall	แยก Hostname, Appname, Severity และ Timestamp ได้สำเร็จ
Application JSON	แยกส่วนหัว Syslog ได้ โดยเก็บเนื้อหา JSON ไว้ใน Message
SSH Failed Login	แยกข้อมูลเครื่องต้นทางและบริการ SSH ได้สำเร็จ
จากการทดลองพบว่า Vector ใช้ parse_syslog() ในการแยกส่วนหัวของ Syslog ออกมาเป็น Field เช่น syslog.hostname, syslog.appname และ syslog.severity

นอกจากนี้ยังได้เปรียบเทียบข้อมูลก่อนและหลังการประมวลผล พบว่า event.original ยังคงเก็บ Log ต้นฉบับ ส่วน message จะเหลือเฉพาะเนื้อหาข้อความหลังแยกส่วนหัว
## 3. ทดลองตรวจสอบข้อผิดพลาดของ Log
ทดสอบ Error Samples จำนวน 2 รูปแบบ

Invalid Syslog: ระบบแสดง Error ที่ Stage Syslog Envelope เนื่องจาก parse_syslog() ไม่สามารถแยกข้อความที่มีโครงสร้าง Syslog ไม่ถูกต้องได้

Broken JSON: ระบบยังแสดงสถานะ OK ที่ Stage Syslog Envelope เนื่องจากส่วนหัว Syslog ถูกต้อง แม้เนื้อหา JSON ภายในจะผิดรูปแบบก็ตาม

ทำให้เข้าใจว่าแต่ละ Stage ของ Log Pipeline มีหน้าที่ตรวจสอบข้อมูลแตกต่างกัน และข้อผิดพลาดอาจถูกตรวจพบในขั้นตอนที่ต่างกัน
## 4. ศึกษาและแก้ไข Vector Configuration
ศึกษาไฟล์ 10-envelope.yaml เพื่อทำความเข้าใจคำสั่ง VRL เช่น parse_syslog(), การจัดเก็บข้อมูลใน .syslog และการสร้าง parse_error

จากนั้นสำรอง Configuration ต้นฉบับและทดลองเพิ่ม Field:
.syslog.lab_marker = "envelope-v2"


ใช้ PowerShell แก้ไขไฟล์ Configuration และตรวจสอบความถูกต้องด้วย Vector Validate ซึ่งได้ผล Validated

หลัง Restart Vector และส่ง Firewall Log อีกครั้ง พบว่า Field syslog.lab_marker แสดงค่า envelope-v2 ตามที่กำหนด แสดงว่า Vector สามารถโหลด Configuration ที่แก้ไขใหม่ได้จริง
## 5. คืนค่า Configuration ต้นฉบับ
หลังการทดลอง ได้คืนค่าไฟล์ 10-envelope.yaml จาก Backup และตรวจสอบว่าไม่มี Field ทดลองหลงเหลืออยู่

จากนั้น Validate Configuration อีกครั้งได้ผล Validated และ Restart Vector สำเร็จ โดย Log แสดงข้อความ Vector has started ไม่มีข้อผิดพลาดในช่วงเริ่มต้นล่าสุด
