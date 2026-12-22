# Syslog Envelope

## 1. เปิดระบบ Docker Compose
เริ่มจากเข้าโฟลเดอร์ Lab 02
cd "D:\Downloads\learn\labs\02-syslog-envelope"

ตรวจสอบไฟล์ compose.yaml เพื่อดูการตั้งค่าของ Playground และ Vector

เนื่องจาก Lab 01 ยังใช้งาน Port 18081 อยู่ จึงเปลี่ยน Lab 02 ให้ใช้ Port 18083 เพื่อไม่ให้ชนกัน
$env:LEARN_PORT = "18083"
docker compose up -d --build
docker compose ps

ผลการทดลอง: Playground และ Vector เริ่มทำงานได้สำเร็จ โดยสามารถเข้าใช้งานผ่าน http://localhost:18083

ระบบมีเส้นทางการประมวลผลดังนี้

Playground → HTTP → Vector → Raw Stage → Syslog Envelope Stage
## 2. ทดลองส่ง Firewall Log
ทดลองส่งตัวอย่าง Firewall · key-value ผ่าน Playground แล้วตรวจสอบผลใน Stage 02 Syslog envelope

Log ที่ใช้ทดลอง:
<134>1 2026-11-11T03:00:00Z fw-lab firewall 123 LAB01 - srcip=192.0.2.10 dstport=443 action=allow user=intern

Vector สามารถแยกข้อมูลส่วนหัวของ Syslog ออกมาเป็น Field ต่าง ๆ ได้สำเร็จ
Field	ผลลัพธ์
syslog.hostname	fw-lab
syslog.appname	firewall
syslog.timestamp	2026-11-11T03:00:00Z
syslog.severity	info
syslog.facility	local0
syslog.procid	123
syslog.msgid	LAB01
syslog.version	1
จากการตรวจสอบ Before / After JSON พบว่า Vector เพิ่มข้อมูลใหม่ 8 Fields และเปลี่ยนค่า message ให้เหลือเฉพาะเนื้อหา Log

สิ่งที่ได้เรียนรู้: Syslog Envelope ทำหน้าที่แยกส่วนหัวของ Log โดยยังไม่แยก IP, Port และ Action ภายในเนื้อหาข้อความ
## 3. ทดลองส่ง SSH และ Application JSON
หลังจากทดสอบ Firewall สำเร็จ ได้ทดลอง Log อีก 2 รูปแบบเพื่อเปรียบเทียบการทำงาน

SSH Failed Login

ทดลองส่ง SSH Log ที่มีการเข้าสู่ระบบไม่สำเร็จ
Failed password for invalid user admin from 192.0.2.30 port 55123 ssh2

Vector สามารถแยกข้อมูลได้ เช่น
- Hostname: linux-lab
- Application: sshd
- Process ID: 789
- Severity: info
Application JSON

ทดลองส่ง Application Log ที่มีเนื้อหาเป็น JSON

พบว่า Vector สามารถแยกส่วนหัว Syslog ได้เช่นเดียวกัน โดยมี syslog.appname = "app" และ syslog.hostname = "app-lab"

แต่ข้อความ JSON ภายใน message ยังเป็น String ไม่ได้แยกออกเป็น Fields

ผลการทดลอง: ทั้ง Firewall, SSH และ Application JSON สามารถผ่าน Syslog Envelope Stage ได้สำเร็จ
## 4. ทดลองตรวจจับ Invalid Syslog
ทดลองส่งตัวอย่าง Error · invalid syslog เพื่อศึกษาว่า Vector จัดการกับ Log ที่ผิดรูปแบบอย่างไร

ผลการตรวจสอบพบว่า

Stage 01 Raw input: OK ✅

Stage 02 Syslog envelope: ERROR ❌

โดยระบบแสดงข้อความ:
parse_error.stage = "envelope"
parse_error.message = "Invalid syslog envelope"
parse_error.detail = "unable to parse input as valid syslog message"

สาเหตุเกิดจาก parse_syslog() ไม่สามารถแยกข้อความที่มีรูปแบบ Syslog ไม่ถูกต้องได้

## 5. ทดลอง FortiGate Log รูปแบบพิเศษ
ทดลองส่งตัวอย่าง FortiGate shape · synthetic

พบว่า Vector สามารถจัดการ Log ที่มีรูปแบบแตกต่างจาก Syslog ทั่วไปได้

ตัวอย่าง Field ที่พบ:
syslog.parser_appname = "date=2026-11-11"
syslog.vendor_kv_repair = true

การทดลองนี้แสดงให้เห็นว่า parse_syslog() อาจตีความ date=... เป็นชื่อ Application จึงมีโค้ด VRL สำหรับแก้ไขกรณีพิเศษนี้

หลังจากตรวจสอบพบว่าข้อมูล date= และ time= ยังคงอยู่ใน message ถูกต้อง

ผลการทดลอง: Vector จัดการ FortiGate Log รูปแบบพิเศษได้สำเร็จ ✅
## 6. ศึกษา Vector Configuration และภาษา VRL
เปิดไฟล์ Configuration ด้วยคำสั่ง
Get-Content "..\..\vector\10-envelope.yaml"

ศึกษาโค้ดสำคัญที่ใช้แยก Syslog
parsed, err = parse_syslog(string!(.message))

คำสั่งนี้ใช้แยกข้อความ Syslog ออกเป็นข้อมูลที่มีโครงสร้าง

เมื่อแยกสำเร็จ จะใช้คำสั่ง:
.syslog = parsed
.message = parsed.message
del(.syslog.message)

ทำให้ Vector เก็บข้อมูลส่วนหัวไว้ใน syslog.* และเก็บเฉพาะเนื้อหาที่จำเป็นไว้ใน message

ส่วน event.original ยังคงรักษาข้อความ Log ต้นฉบับไว้สำหรับตรวจสอบย้อนหลัง
## 7. ทดลองแก้ไข VRL Configuration
ก่อนแก้ไขได้สำรองไฟล์ต้นฉบับเป็น 10-envelope.yaml.bak

จากนั้นทดลองเพิ่ม Field ใหม่:
.syslog.lab_marker = "envelope-v2"

เพื่อทดสอบว่า Vector สามารถโหลด Configuration ที่แก้ไขใหม่ได้จริงหรือไม่

ระหว่างแก้ไขพบข้อผิดพลาด:
found a tab character where an indentation space is expected

เกิดจากการใช้ Tab จัดระยะในไฟล์ YAML จึงแก้ไขให้ใช้ Space แทน

หลังแก้ไขแล้ว ตรวจสอบ Configuration ด้วยคำสั่ง:
docker compose run --rm --no-deps vector validate --no-environment /etc/lab/input.yaml /etc/lab/observer.yaml /etc/vector/10-raw.yaml /etc/vector/10-envelope.yaml

ผลการตรวจสอบ: Validated ✅

จากนั้น Restart Vector:
docker compose restart vector

แล้วทดลองส่ง Firewall Log อีกครั้ง

พบว่า Stage Syslog Envelope มี Field ใหม่:
syslog.lab_marker = "envelope-v2"

แสดงว่า Vector โหลด Configuration ใหม่และประมวลผลตามโค้ดที่แก้ไขได้จริง
## 8. คืนค่า Configuration ต้นฉบับ
หลังทดลองสำเร็จ ได้คืนค่าไฟล์ Configuration จาก Backup
Copy-Item "..\..\vector\10-envelope.yaml.bak" "..\..\vector\10-envelope.yaml" -Force

ตรวจสอบแล้วพบว่าบรรทัด syslog.lab_marker ถูกนำออก และโค้ดต้นฉบับกลับมาครบถ้วน

จากนั้น Restart Vector อีกครั้ง และตรวจสอบ Log พบข้อความ:
Vector has started.

ผลการทดลอง: คืนค่า Configuration เดิมสำเร็จ และ Vector เริ่มทำงานได้ตามปกติ
