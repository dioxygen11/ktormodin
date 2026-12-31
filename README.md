# ktormodin

A small server-side Fabric mod that stops farmland from being trampled.

mod เล็ก ๆ ฝั่ง server ที่กันไม่ให้ farmland พังเมื่อถูกเหยียบ ([อ่านภาษาไทย](#ภาษาไทย))

## Features

- Farmland stays farmland when players or mobs jump or fall on it

## Versions

| Version | Minecraft | Fabric Loader | Fabric API | Java |
|---|---|---|---|---|
| [2.0.0](https://github.com/dioxygen11/ktormodin/releases/tag/v2.0.0-mc1.21.11) (latest) | 1.21.11 | 0.19.2 or newer | Not needed | 21 or newer |
| [1.0.0](https://github.com/dioxygen11/ktormodin/releases/tag/v1.0.0-mc26.1.2) | 26.1.2 | 0.19.2 or newer | Required | 25 or newer |

Pick the file that matches your Minecraft version. See [CHANGELOG.md](CHANGELOG.md) for what changed.

## Install

**Where it goes:** Server. Players do not need to install it. It also works in single-player.

1. Install [Fabric Loader](https://fabricmc.net/use/).
2. Download the `.jar` for your Minecraft version from [Releases](https://github.com/dioxygen11/ktormodin/releases) and put it in the `mods` folder. Do not use the file ending in `-sources.jar`.
3. Put [Fabric API](https://modrinth.com/mod/fabric-api) for the same Minecraft version in the `mods` folder. Version 2.0.0 does not need it.

## Known issues

- Landing on farmland also causes no fall damage
- There is no config file

## Build from source

You need JDK 21.

```bash
./gradlew build
```

The mod is written to `build/libs/`.

Development notes are in [STATUS.md](STATUS.md) (Thai).

## ภาษาไทย

mod เล็ก ๆ ฝั่ง server ที่กันไม่ให้ farmland พังเมื่อถูกเหยียบ

- ผู้เล่นหรือ mob กระโดดหรือตกลงบน farmland แล้วดินไม่พัง

**วิธีลง:** ลง Fabric Loader แล้วโหลดไฟล์ `.jar` ที่ตรงกับเวอร์ชัน Minecraft จาก [Releases](https://github.com/dioxygen11/ktormodin/releases) ไปใส่ในโฟลเดอร์ `mods` รุ่น 2.0.0 ไม่ต้องใช้ Fabric API แต่รุ่น 1.0.0 ต้องใช้ ข้อจำกัดและแผนพัฒนาอยู่ใน [STATUS.md](STATUS.md)

## License

[CC0 1.0](LICENSE)
