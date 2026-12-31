# ktormodin: สถานะโปรเจกต์

อัปเดต 31 ธ.ค. 2026 จากการอ่านโค้ด, jar และ log ที่เหลืออยู่

- **สถานะ:** **ใช้งานได้** มี feature เดียวและทำเสร็จแล้ว เหลือผลข้างเคียงหนึ่งเรื่อง
- **ทำงานที่:** ฝั่ง server (ใช้เล่นคนเดียวได้ด้วย)
- **โค้ดปัจจุบันใช้กับ:** Minecraft 1.21.11 / Fabric Loader 0.19.2 ขึ้นไป / Java 21 / ไม่ต้องใช้ Fabric API

## Feature

- กระโดดหรือตกลงบน farmland แล้วดินไม่พัง ทั้งผู้เล่นและ mob

## ข้อจำกัดและ bug ที่พบ

- **ตกจากที่สูงลงบน farmland แล้วไม่เสียเลือด** เพราะ `FarmlandMixin` ยกเลิก `onLandedUpon` ทั้ง method ซึ่งเป็นตัวคิด fall damage ด้วย (ตรวจกับโค้ด Minecraft 1.21.11 แล้ว)
- ยังมี `ExampleClientMixin` และคำอธิบายจาก template ค้างอยู่

## ทดสอบถึงไหนแล้ว

- โค้ด 1.21.11 ถูกรันและเข้าโลกได้ในเครื่อง dev (ตอนนั้นยังใช้เลข 1.0.0)
- โค้ดปัจจุบัน build ผ่านใน Docker (31 ธ.ค. 2026)
- "เข้าโลกได้" หมายถึงเกมเปิดและโหลด mod ผ่าน ยังไม่ได้ทดสอบทีละ feature ซ้ำในรอบนี้

## ไฟล์ jar (อยู่ในหน้า Releases)

| Release | Minecraft | Loader | Java | หมายเหตุ |
|---|---|---|---|---|
| `v2.0.0-mc1.21.11` | 1.21.11 | ≥0.19.2 | 21 | **ตัวล่าสุด** |
| `v1.0.0-mc26.1.2` | 26.1.2 | ≥0.19.2 | 25 | ต้องใช้ Fabric API |

## กลับมาพัฒนาต่อ

ต้องใช้ JDK 21 หรือ build ผ่าน Docker โดยไม่ต้องลง Java:

```bash
docker run --rm -v "$PWD":/project -w /project eclipse-temurin:21-jdk sh gradlew build --no-daemon
```

ไฟล์ที่ใช้งานคือ `build/libs/ktormodin-2.0.0.jar` ไฟล์ที่ลงท้าย `-sources` หรือ `-dev` เอาไปใส่โฟลเดอร์ `mods` ไม่ได้

เปลี่ยนเวอร์ชัน Minecraft, loader, Fabric API และเลข mod ได้ที่ `gradle.properties` และต้องแก้ `depends` ใน `src/main/resources/fabric.mod.json` ให้ตรงกัน

`gradle.properties` เดิมชี้ `org.gradle.java.home` ไปที่ path ของ Windows ซึ่งใช้บน Linux ไม่ได้ จึงเอาบรรทัดนั้นออกแล้ว (31 ธ.ค. 2026)

## สิ่งที่ควรทำต่อ

1. แก้ให้กันเฉพาะการเรียก `setToDirt` ใน `onLandedUpon` แทนการยกเลิกทั้ง method แล้ว fall damage จะกลับมาปกติ
2. ลบ `ExampleClientMixin` และแก้ `description` ใน `fabric.mod.json`
