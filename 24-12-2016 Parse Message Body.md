# Parse Message Body

 ## 1. เตรียมระบบและเปิด Docker Compose
เริ่มจากเข้าโฟลเดอร์ 03-message-parser และตรวจสอบ Container ที่กำลังทำงาน จากนั้นกำหนด Port 18085 สำหรับ Playground แล้วเปิดระบบด้วยคำสั่ง docker compose up -d --build

ตรวจสอบด้วย docker compose ps พบว่า Playground มีสถานะ Healthy และ Vector ทำงานได้ตามปกติ

เส้นทางการประมวลผล Log ประกอบด้วย 3 Stage คือ

Raw Input → Syslog Envelope → Message Body
## 2. ทดลองแยกข้อมูล Log ด้วย Parser 3 ประเภท
ทดลองส่ง Security Log ผ่าน Playground เพื่อศึกษาการแยกข้อมูลจากข้อความให้เป็น Structured Data
ประเภท Log	Parser ที่ใช้	ผลการทดลอง
Firewall	parse_key_value()	แยก Source IP, Destination Port, Action และ Username
Application JSON	parse_json()	แยกข้อมูล JSON เช่น IP, Port, Action และ Username
SSH Failed Login	parse_regex()	แยก Username, Source IP, Source Port และผลการ Login
ผลการทดลองพบว่า Vector สามารถเลือก Parser ตามรูปแบบ Log ได้ถูกต้อง โดยจัดเก็บข้อมูลที่แยกได้ไว้ใน parsed.*

นอกจากนี้ยังพบว่าหมายเลข Port เช่น "443" และ "55123" ยังคงเป็น String ซึ่งต้องนำไปแปลงเป็น Integer ในขั้นตอน Normalize ต่อไป
## 3. ทดลองตรวจสอบข้อผิดพลาดของ Log
ทดลองส่ง Error Samples จำนวน 2 รูปแบบ

Broken JSON: ระบบตรวจพบ JSON ที่มีโครงสร้างผิดรูปแบบ และแสดง parse_error.stage = "body" พร้อมข้อความ JSON body must be a valid object

Unsupported Body: ระบบตรวจพบว่าไม่มี Parser รองรับข้อความที่ส่งเข้ามา และแสดง parser = "unsupported" พร้อมข้อความ No body parser for this message

ทำให้เข้าใจความแตกต่างระหว่างกรณีที่เลือก Parser ได้แต่แยกข้อมูลไม่สำเร็จ กับกรณีที่ไม่มี Parser เหมาะสมกับข้อความนั้น
## 4. ศึกษาและแก้ไข Vector Configuration
ศึกษาไฟล์ 10-body.yaml เพื่อทำความเข้าใจเงื่อนไขการเลือก Parser และการจัดการข้อผิดพลาดด้วยภาษา VRL

จากนั้นสำรองไฟล์ต้นฉบับเป็น 10-body.yaml.bak และทดลองเพิ่ม Field ใหม่:
.lab_marker = "body-v2"


ใช้ PowerShell แก้ไขไฟล์ Configuration แล้วตรวจสอบด้วย Vector Validate ซึ่งแสดงผล Validated

หลัง Restart Vector ได้ทดลองส่ง Firewall Log อีกครั้ง พบว่า Field lab_marker แสดงค่า body-v2 ตามที่กำหนด และข้อมูล Firewall เดิมยังแยกได้อย่างถูกต้อง
## 5. คืนค่า Configuration ต้นฉบับ
หลังทดลองสำเร็จ ได้คืนค่าไฟล์ 10-body.yaml จาก Backup และตรวจสอบว่าไม่มี Field lab_marker หลงเหลืออยู่

จากนั้น Validate Configuration อีกครั้งได้ผล Validated และ Restart Vector สำเร็จ โดย Log ล่าสุดแสดง Vector has started ไม่มีข้อผิดพลาดในช่วงเริ่มต้น
