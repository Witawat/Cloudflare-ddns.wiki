# Cloudflare DDNS Updater

โปรแกรมอัปเดต DNS record บน Cloudflare อัตโนมัติเมื่อ IP สาธารณะเปลี่ยน — รันเป็น Windows Service หรือ macOS LaunchAgent พร้อม **Web UI** (localhost) ดูสถานะ/ตั้งค่า · **แจ้งเตือน Telegram** · **Cloudflare Tunnel** (cloudflared) · **สแกนพอร์ต**

> ระบบ: **Windows 10/11 x64** (เต็ม) · **macOS 12+** (Apple Silicon/Intel) · Windows 7 ไม่รองรับ

---

## สารบัญ Wiki

| หน้า | เนื้อหา |
|---|---|
| [Getting-Started](Getting-Started) | หา Cloudflare API Token · สร้าง Telegram Bot · ตั้งค่า Tunnel ครั้งแรก — ใช้เวลาน้อยกว่า 1 นาที |
| [Usage](Usage) | คู่มือใช้งานฉบับละเอียด: ติดตั้ง · wizard · Web UI ทีละส่วน · Telegram commands · config.ini ฉบับเต็ม · ความปลอดภัย |
| [Tunnel](Tunnel) | คู่มือ Cloudflare Tunnel ฉบับละเอียด: สร้าง token · เลือกชนิด protocol (HTTP/HTTPS/TCP/UDP) · ผูก/แก้ไข hostname · แก้ปัญหา |
| [Troubleshooting](Troubleshooting) | แก้ปัญหาทั่วไป: Service · Cloudflare API/DDNS · Web UI · Telegram · Tunnel · Heartbeat |
| [MacOS](MacOS) | ติดตั้ง/ใช้งานบน macOS (LaunchAgent, cloudflared สำหรับ Apple Silicon/Intel) |
| [Changelog](Changelog) | ประวัติการเปลี่ยนแปลงเวอร์ชัน |

---

## เริ่มต้นเร็ว

```cmd
REM ใช้ exe ที่ build แล้ว (ไม่ต้องติดตั้ง Python)
dist\cloudflare-ddns.exe setup        REM wizard ตั้งค่าครั้งแรก
dist\cloudflare-ddns.exe dry-run      REM ตรวจรอบเดียว ไม่แตะ record/state
dist\cloudflare-ddns.exe              REM เปิด Web UI + เบราว์เซอร์ให้อัตโนมัติ
install.bat                           REM ติดตั้งเป็น Windows Service
```

เปิด Web UI ที่ `http://127.0.0.1:8123`

## ลิงก์ภายนอก

- ที่มา/โค้ด: [github.com/Witawat/Cloudflare-ddns](https://github.com/Witawat/Cloudflare-ddns)
- เปิด Issue (แนบ: เวอร์ชัน exe, log ล่าสุด, config ที่ลบ token ออกแล้ว): https://github.com/Witawat/Cloudflare-ddns/issues
- README หลัก: ดูใน repo หน้าแรก

*พบปัญหา? ดู [Troubleshooting](Troubleshooting) ก่อนเปิด Issue*