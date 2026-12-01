## 1. เปิดระบบ Docker หลังจากหยุดใช้งานหลายวัน
ตอนแรกเราเจอ Error:
failed to connect to the docker API
The system cannot find the file specified.


สาเหตุ: Docker Engine ยังไม่ทำงาน

สิ่งที่ทำ:
1. เปิด Docker Desktop
2. รอให้ Docker Engine เริ่มทำงาน
3. เข้าโฟลเดอร์ 07-clickhouse
4. ตรวจสอบสถานะ Container
คำสั่งที่ใช้:
cd "D:\Downloads\learn\labs\07-clickhouse"
docker compose ps -a


ผลลัพธ์: พบ Container เดิมครบทั้งหมด แต่ส่วนใหญ่หยุดทำงานอยู่


## 2. เปิด Kafka, Playground และ syslog-ng กลับมาทำงาน
ใช้คำสั่ง:
docker compose start kafka playground


docker compose up -d --no-deps syslog-ng


ตรวจสอบสถานะ:
docker compose ps -a


ผลลัพธ์: ทั้ง 3 บริการกลับมาทำงานและมีสถานะ Healthy ✅


## 3. ตรวจสอบปัญหา ClickHouse
ClickHouse เดิมใช้ Version:
26.8.33.10


พบว่า Container หยุดทำงานด้วย:
Exited (139)


เราทดสอบตัวโปรแกรม ClickHouse โดยตรง:
docker run --rm --entrypoint clickhouse clickhouse/clickhouse-server:26.8.33.10 --version


จากนั้นตรวจสอบ Exit Code:
$LASTEXITCODE


ผลลัพธ์:
139

## 4. ทดลอง ClickHouse Version ใหม่
เราทดลอง Version:
26.8.36.3


ด้วยคำสั่ง:
docker run --rm --entrypoint clickhouse clickhouse/clickhouse-server:26.8.36.3 --version


ผลลัพธ์:
ClickHouse local version 26.8.36.3 (official build).


ตรวจสอบ Exit Code:
0


สรุปผลการทดสอบ:
Version	Exit Code	ผลลัพธ์
26.8.33.10	139	❌ Segmentation Fault
26.8.36.3	0	✅ ทำงานสำเร็จ

จึงเลือกทดลองใช้ Version ใหม่กับโปรเจกต์
## 5. แก้ไข Docker Compose และเปิด ClickHouse สำเร็จ
เราแก้ไขไฟล์ compose.yaml

จาก:
image: clickhouse/clickhouse-server:26.8.33.10


เป็น:
image: clickhouse/clickhouse-server:26.8.36.3


ตรวจสอบ Configuration:
docker compose config --quiet


จากนั้นเริ่ม ClickHouse:
docker compose up -d --no-deps clickhouse


ตรวจสอบสถานะ:
docker compose ps clickhouse


ผลลัพธ์:
Up (healthy)


แก้ปัญหา ClickHouse สำเร็จ
## 6. เปิด Vector และตรวจสอบการทำงาน
หลังจาก ClickHouse กลับมาทำงานแล้ว เราเปิด Vector
docker compose up -d --no-deps vector


ตรวจสอบสถานะ:
docker compose ps vector


ตรวจสอบ Log:
docker compose logs --tail 50 vector


พบข้อความ:
INFO vector: Vector has started.
INFO vector::topology::builder: Healthcheck passed.
