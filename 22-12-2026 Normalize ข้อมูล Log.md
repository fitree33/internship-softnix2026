# Normalize


## 1. เปิดระบบและเตรียม Environment
เริ่มจากศึกษาไฟล์ README.md, compose.yaml และ 10-normalize.yaml เพื่อทำความเข้าใจเส้นทางการประมวลผล Log จากนั้นเปิด Docker Compose โดยกำหนด Port 18087

ตรวจสอบพบว่า Playground มีสถานะ Healthy และ Vector ทำงานได้ปกติ

เส้นทางประมวลผลคือ:

Playground → Raw Input → Syslog Envelope → Message Body → Normalize
## 2. ทดลอง Normalize ข้อมูล 3 ประเภท
ตัวอย่าง Log	ผลการทดลอง
Firewall	"แปลง Destination Port ""443"" เป็น Number 443 และกำหนด Outcome เป็น success"
Application JSON	"แปลง Port ""8443"" เป็น Number 8443 และกำหนด Outcome เป็น failure"
SSH Failed Login	"แปลง Source Port ""55123"" เป็น Number 55123 และกำหนด Outcome เป็น failure"
ทั้งสามตัวอย่างแสดงสถานะ OK และเพิ่ม Field ใหม่ 8 Fields

ได้เรียนรู้การจัดข้อมูลให้อยู่ในรูปแบบมาตรฐาน เช่น source.ip, source.port, destination.port, event.action, event.outcome, host.name และ user.name
## 3. ทดลองตรวจสอบข้อมูลผิดประเภท
ส่งตัวอย่าง Error · wrong field type ซึ่งมีข้อมูล:
dstport=oops


พบว่า Stage Message Body สามารถแยกข้อความได้ แต่ Stage Normalize ไม่สามารถแปลง oops เป็น Integer จึงแสดง Error:
parse_error.stage = "normalize"
parse_error.message = "port must be an integer between 1 and 65535"


ทำให้เข้าใจความแตกต่างระหว่าง Parsing ที่ใช้แยกข้อมูล กับ Validation ที่ตรวจสอบความถูกต้องของข้อมูล
## 4. ทดลอง Broken JSON และ Skipped Stage
ส่งตัวอย่าง Broken JSON เพื่อทดสอบการจัดการ Error ระหว่าง Stage

ผลการทดลอง:
Stage	สถานะ
01 Raw Input	OK
02 Syslog Envelope	OK
03 Message Body	ERROR
04 Normalize	SKIPPED
พบว่าเมื่อ Stage Message Body ตรวจพบ JSON ที่ผิดรูปแบบ ระบบจะเก็บ parse_error ไว้ และ Normalize จะไม่ประมวลผลต่อ เพื่อป้องกันข้อมูลผิดพลาดถูกนำไปใช้งาน
## 5. ทดลองแก้ไข Vector Configuration
ศึกษาการทำงานของภาษา VRL ในไฟล์ 10-normalize.yaml เช่น to_int(), is_ipv4(), is_ipv6() และ parse_timestamp()

จากนั้นสำรอง Configuration เดิมเป็น 10-normalize.yaml.bak และทดลองเพิ่ม Field:
.lab_marker = "normalize-v2"


ใช้ PowerShell แก้ไขไฟล์อัตโนมัติเพื่อหลีกเลี่ยงปัญหา YAML Indentation แล้วตรวจสอบด้วยคำสั่ง Vector Validate

ผลการตรวจสอบแสดง Validated จากนั้น Restart Vector และส่ง Firewall Log ใหม่ พบว่า lab_marker = "normalize-v2" ปรากฏจริง และ Field อื่นยังถูกต้อง
## 6. คืนค่า Configuration ต้นฉบับ
หลังทดลองสำเร็จ ได้คืนค่าไฟล์จาก Backup แล้วตรวจสอบว่าไม่มี lab_marker อยู่ใน Configuration อีกต่อไป

ทดสอบ Validate ซ้ำได้ผล Validated และ Restart Vector สำเร็จ โดย Log แสดง:
Vector has started.


จึงยืนยันได้ว่า Configuration ต้นฉบับกลับมาใช้งานได้ตามปกติ
