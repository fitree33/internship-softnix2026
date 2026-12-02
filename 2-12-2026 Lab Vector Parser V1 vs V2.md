# Vector Parser V1 vs V2

## 1. เริ่มต้นระบบ Log Pipeline
วันนี้เริ่มจากการเปิด Docker Containers ที่เคยหยุดทำงานไว้ ได้แก่
- Kafka — รับและเก็บ Log
- syslog-ng — รับ Log แล้วส่งไป Kafka
- Vector — ประมวลผลและแปลงโครงสร้าง Log
- ClickHouse — จัดเก็บข้อมูล
- Playground — ใช้ส่ง Log ตัวอย่างและดูผลลัพธ์
โครงสร้าง Pipeline ที่ใช้:
Playground
syslog-ng
Kafka
Vector
ClickHouse


## 2. สำรอง Parser V1 และแก้เป็น V2
ไฟล์ที่แก้ไข:

D:\Downloads\learn\vector\10-body.yaml

สำรองไฟล์ต้นฉบับเป็น 10-body.yaml.bak ก่อนแก้ไข เพื่อให้สามารถย้อนกลับไปใช้ Configuration เดิมได้

จากนั้นเพิ่ม Field ใหม่ใน SSH Parser:
.parsed = {"srcip": parsed.ip, "srcport": parsed.port, "user": parsed.user, "action": "ssh-login-failed", "outcome": "failure", "auth_method": parsed.method}


การแก้ไขนี้ทำให้ Parser V2 สามารถดึงประเภทการยืนยันตัวตน (auth_method) จากข้อความ SSH Log ได้ เช่น password
## 3. แก้ไขข้อผิดพลาด YAML และตรวจสอบ Vector
ระหว่างแก้ไฟล์พบ Error:
did not find expected key at line 27 column 31


สาเหตุที่เป็นไปได้คือการจัด Indentation ไม่ถูกต้อง จึงปรับโค้ดให้อยู่ในรูปแบบที่ YAML อ่านได้

จากนั้นตรวจสอบ Configuration อีกครั้ง ได้ผล:
√ Loaded [...]
√ Transforms configuration
Validated


Restart Vector และตรวจสอบ Log พบว่า:
Vector has started.
Healthcheck passed.


แสดงว่า Vector โหลด Configuration ที่แก้ไขใหม่ได้สำเร็จ
## 4. ทดสอบด้วย SSH Log เดิม
ใช้ตัวอย่าง Log เดียวกันทั้งสองรุ่น:
<86>1 2026-11-11T03:02:00Z linux-lab sshd 789 LAB03 - Failed password for invalid user admin from 192.0.2.30 port 55123 ssh2


ทดสอบผ่าน Playground แล้ว Export JSON ของทั้งสองรุ่นออกมาเปรียบเทียบ

ผลจากไฟล์ยืนยันว่า Raw Log เหมือนกัน โดยมีค่า raw_sha256 ตรงกัน

## 5. ผลการเปรียบเทียบ Parser V1 และ V2
<img width="831" height="348" alt="Screenshot 2026-12-02 161414" src="https://github.com/user-attachments/assets/c7b65be8-cc14-4eb9-8f90-8d13f3e016da" />


ผลลัพธ์แสดงว่า Parser V2 เพิ่ม Field auth_method ได้สำเร็จ โดยไม่ทำให้ข้อมูลเดิมสูญหาย







<img width="1252" height="777" alt="Screenshot 2026-12-02 155802" src="https://github.com/user-attachments/assets/9bede6cd-564d-457f-a549-7a8c029ec46a" />

<img width="1462" height="687" alt="Screenshot 2026-12-02 155234" src="https://github.com/user-attachments/assets/f62a033d-fc31-4c35-89bc-a915a25a16db" />

<img width="1815" height="872" alt="Screenshot 2026-12-02 155207" src="https://github.com/user-attachments/assets/c3f29b8c-b091-401a-bfce-a6eeb7419186" />
<img width="1457" height="658" alt="Screenshot 2026-12-02 155147" src="https://github.com/user-attachments/assets/d311eecb-2c8a-49d8-bf92-71b4010e2dc9" />

