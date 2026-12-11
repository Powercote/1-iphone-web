# X1 iPhone Web App

เว็บไซต์ข้อมูลอุปกรณ์พื้นฐานสำหรับ GitHub Pages

## ไฟล์ในโฟลเดอร์หลัก
- `index.html` — หน้าเว็บไซต์หลัก
- `manifest.webmanifest` — ข้อมูลเว็บแอปสำหรับ Add to Home Screen
- `sw.js` — Service Worker สำหรับแคชไฟล์
- `icon.svg` — ไอคอนเว็บแอป

## เผยแพร่ด้วย GitHub Pages
1. อัปโหลดไฟล์ทั้งหมดนี้เข้า repository โดยตรงที่โฟลเดอร์หลัก (root) ของ branch `main`
2. ไปที่ Settings → Pages
3. เลือก `Deploy from a branch`, branch `main`, folder `/(root)` แล้วกด Save
4. รอ GitHub Pages เผยแพร่ แล้วเปิด URL ของ Pages

## ข้อจำกัดและความเป็นส่วนตัว
เว็บนี้อ่านเฉพาะข้อมูลทั่วไปที่เบราว์เซอร์เปิดเผย เช่น ภาษา สถานะออนไลน์ และข้อมูลแพลตฟอร์มที่มีให้
เว็บไม่อ่าน Serial Number หรือ UDID และไม่มีฟังก์ชันปลดล็อก/บายพาส iCloud, Activation Lock หรือ Find My
ข้อมูลที่แสดงทำงานในเบราว์เซอร์และไม่มีการส่งข้อมูลอุปกรณ์ไปยังเซิร์ฟเวอร์โดยโค้ดหน้านี้

## ติดตั้งบน iPhone
เปิดเว็บไซต์ผ่าน HTTPS ใน Safari → Share → Add to Home Screen
