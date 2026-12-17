# Vector Raw
## การศึกษา Raw Log และการประมวลผลข้อมูลด้วย Vector

1. เปิดระบบ Docker Compose โดยใช้ Playground และ Vector สำหรับทดลองส่ง Log
2. ทดสอบ Log 4 รูปแบบ ได้แก่ Firewall, JSON, SSH และ Error Sample พบว่าทั้งหมดผ่าน Raw Stage
3. ตรวจสอบ Before / After JSON เพื่อดูการเปลี่ยนแปลงของข้อมูลก่อนและหลังประมวลผล
4. ศึกษา event.original ซึ่งใช้เก็บข้อความ Log ต้นฉบับ ส่วน message ใช้สำหรับประมวลผลในขั้นตอนถัดไป
5. ศึกษา JSON Transport Wrapper เพื่อเข้าใจความแตกต่างระหว่างข้อมูลที่ใช้ส่ง Log กับข้อมูลที่ผ่านการประมวลผล
6. ทดลองแก้ไข VRL Configuration โดยเพิ่ม Field lab_marker = "raw-v2" ในไฟล์ 10-raw.yaml
7. ตรวจสอบ Configuration และ Restart Vector พบว่า Field ใหม่แสดงผลบน Playground ได้สำเร็จ
8. คืนค่า Configuration ต้นฉบับ และ Restart Vector อีกครั้ง เพื่อไม่ให้กระทบ Lab อื่น
✅ ผลการทดลอง
- ทดสอบ Log ทั้ง 4 รูปแบบสำเร็จ
- เข้าใจความแตกต่างระหว่าง Raw Log และ Parsed Log
- สามารถแก้ไขและตรวจสอบ VRL Configuration ได้
- คืนค่าระบบกลับสู่สถานะเดิมเรียบร้อย

  <img width="1917" height="962" alt="Screenshot 2026-12-17 154422" src="https://github.com/user-attachments/assets/eca4f5e7-e26e-473b-b85e-1bbc78330634" />
<img width="1912" height="933" alt="Screenshot 2026-12-17 154239" src="https://github.com/user-attachments/assets/682f4557-ab02-4a1e-b14c-a1d0b6b7af69" />
<img width="1461" height="852" alt="Screenshot 2026-12-17 153953" src="https://github.com/user-attachments/assets/a95b8633-c2c6-492c-8682-177cc54a6a21" />
<img width="1190" height="517" alt="Screenshot 2026-12-17 153010" src="https://github.com/user-attachments/assets/2771b2ea-5863-4e98-8f0e-e61545091228" />
<img width="1236" height="562" alt="Screenshot 2026-12-17 152957" src="https://github.com/user-attachments/assets/01694207-d78a-4541-8e60-47779de7d561" />
<img width="1203" height="520" alt="Screenshot 2026-12-17 150626" src="https://github.com/user-attachments/assets/d512a8d9-2bb5-456b-b91e-b1cda2cc945a" />
<img width="1201" height="595" alt="Screenshot 2026-12-17 150611" src="https://github.com/user-attachments/assets/162a5a53-e12f-4f3b-86c2-cabf371514f9" />
<img width="1256" height="511" alt="Screenshot 2026-12-17 145755" src="https://github.com/user-attachments/assets/f6dcf179-881e-46b7-8f04-a1b2f273f361" />
<img width="1200" height="560" alt="Screenshot 2026-12-17 145713" src="https://github.com/user-attachments/assets/f730c991-e856-4e73-ba44-3461e1873766" />
