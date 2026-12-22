# Message Parser

## 1. ติดตั้งและเปิด Lab 03
เข้าโฟลเดอร์ D:\Downloads\learn\labs\03-message-parser แล้วตรวจสอบไฟล์ compose.yaml และ README.md

กำหนด Port 18085 เพื่อหลีกเลี่ยงการชนกับ Lab ก่อนหน้า จากนั้นเปิดระบบด้วย Docker Compose
$env:LEARN_PORT = "18085"
docker compose up -d --build
docker compose ps


ผลการตรวจสอบพบว่า Playground มีสถานะ healthy และ Vector มีสถานะ Up สามารถเข้าใช้งานผ่าน http://localhost:18085

เส้นทางประมวลผลคือ:
Playground

01 Raw Input — เก็บ Log ต้นฉบับ

02 Syslog Envelope — แยกข้อมูลส่วนหัว

03 Message Body — แยกข้อมูลด้วย Parser


## 2. ทดลองแยกข้อมูล Firewall Log
ส่งตัวอย่าง Firewall · key-value ผ่าน Playground และตรวจสอบ Stage 03 Message Body

พบว่า Vector ใช้ parse_key_value() แยกข้อมูลจากข้อความรูปแบบ key=value ได้สำเร็จ โดยได้ srcip=192.0.2.10, dstport=443, action=allow และ user=intern

ผลการทดลองแสดง 5 Fields ที่เพิ่มใหม่ และ parser = "key_value" โดยทุกค่าที่แยกออกมายังคงเป็น String รวมถึง Port 443
## 3. ทดลองแยกข้อมูล Application JSON
ส่งตัวอย่าง Application · JSON เพื่อเปรียบเทียบกับ Firewall Log

Vector เลือก parse_json() และแยกข้อมูลได้สำเร็จ ได้แก่ action=deny, dstport=8443, srcip=192.0.2.20 และ user=alice

ผลที่ได้คือ Stage 03 แสดง OK และ parser = "json" แสดงให้เห็นว่า Log คนละรูปแบบสามารถถูกแปลงให้มีโครงสร้างข้อมูลคล้ายกันได้
## 4. ทดลองแยกข้อมูล SSH ด้วย Regex5. ทดลองแยกข้อมูล SSH ด้วย Regex
ส่งตัวอย่าง SSH failed login · regex ซึ่งเป็น Log การเข้าสู่ระบบ SSH ไม่สำเร็จ

Vector ใช้ parse_regex() ดึงข้อมูลได้ 7 Fields ได้แก่ Username admin, IP 192.0.2.30, Source Port 55123, วิธี Authentication password, Action ssh-login-failed, Outcome failure และ Parser regex

การทดลองนี้ทำให้เข้าใจว่า Regular Expression สามารถใช้ดึงข้อมูลจากข้อความที่ไม่ได้อยู่ในรูปแบบ JSON หรือ Key-Value ได้
## 5. ทดลองจัดการ Error
ทดลองส่ง Log ผิดรูปแบบสองกรณี

Broken JSON: ระบบแสดง parse_error.stage = "body" และ JSON body must be a valid object โดยสาเหตุคือโครงสร้าง JSON ไม่ถูกต้อง

Unsupported Body: ระบบแสดง parser = "unsupported" และ No body parser for this message เพราะข้อความไม่ตรงกับ Parser ที่รองรับ

ทั้งสองกรณีเป็นผลการตรวจจับข้อผิดพลาดตามที่ออกแบบไว้ ไม่ใช่การทำงานล้มเหลวของ Container
## 6. ศึกษาและทดลองแก้ไข VRL
เปิดไฟล์ 10-body.yaml เพื่อศึกษาเงื่อนไขการเลือก Parser จากเนื้อหา Log และชื่อ Application

สำรองไฟล์เป็น 10-body.yaml.bak ก่อนทดลองเพิ่ม Field:
.lab_marker = "body-v2"


ระหว่างแก้ไขพบ YAML Error เพราะใช้ Tab แทน Space จึงแก้ไข Indentation แล้ว Validate อีกครั้งจนได้ผล Validated

จากนั้น Restart Vector และส่ง Firewall Sample ใหม่ พบว่า Stage Message Body เพิ่ม Field:
lab_marker = "body-v2"


พร้อมกับข้อมูล Firewall เดิมที่ยังถูกต้อง แสดงว่า Vector สามารถโหลด Configuration ใหม่และประมวลผล VRL ที่แก้ไขได้จริง
## 7. คืนค่า Configuration ต้นฉบับ
คืนค่าไฟล์ 10-body.yaml จาก Backup และตรวจสอบว่าไม่มี Field lab_marker หลงเหลือ

จากนั้น Validate Configuration อีกครั้งได้ผล Validated และ Restart Vector สำเร็จ โดย Log ล่าสุดแสดง Vector has started เมื่อวันที่ 22 ธันวาคม 2569
ผลการทดลองทั้งหมด
หัวข้อการทดลอง	ผลลัพธ์
Docker Compose และ Playground	ผ่าน
Firewall Key-Value Parser	ผ่าน
Application JSON Parser	ผ่าน
SSH Regex Parser	ผ่าน
Broken JSON Error	ตรวจจับถูกต้อง
Unsupported Body Error	ตรวจจับถูกต้อง
ศึกษา VRL Configuration	เสร็จแล้ว
เพิ่ม Field ทดลอง body-v2	ผ่าน
Validate และ Restart	ผ่าน
คืนค่า Configuration ต้นฉบับ
