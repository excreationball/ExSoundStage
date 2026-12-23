# ExSoundStage (PWA สำหรับ iPhone & GitHub Pages)

แอปเมโทรนอม Loop Step Sequencer และเครื่องเล่น Backing Track / MultiTrack สำหรับเวทีแสดงสด รองรับการเปิดแบบเต็มจอ (Standalone PWA) บน iPhone โดยไม่ล้นขอบจอ พร้อมไอคอนหูฟัง Glassmorphism ฟ้า–ม่วง

## ไฟล์ที่ต้องอัปโหลดขึ้น GitHub Repository
อัปโหลดทั้ง 6 ไฟล์นี้ไว้ที่โฟลเดอร์หลัก (Root) ของ Repository:
- `index.html` — ตัวแอปหลัก (ExSoundStage)
- `manifest.json` — ตั้งค่าชื่อแอป โทนสี และโหมดเต็มจอ (Standalone)
- `sw.js` — Service Worker สำหรับโหลดเร็วและเปิดแบบออฟไลน์ได้
- `apple-touch-icon.png` — ไอคอนหน้าจอโฮมสำหรับ iPhone (180×180)
- `icon-192.png` — ไอคอน PWA ขนาด 192×192
- `icon-512.png` — ไอคอน PWA ความละเอียดสูง 512×512

## วิธีเปิดใช้งานบน GitHub Pages
1. สร้างหรือเปิด Repository บน GitHub (เช่น `exsoundstage`) แบบ **Public**
2. กด **Add file → Upload files** แล้วอัปโหลดไฟล์ทั้งหมดจากโฟลเดอร์นี้ (ยกเว้น `README.md` จะอัปหรือไม่ก็ได้) จากนั้นกด **Commit changes**
3. ไปที่ **Settings → Pages**
4. ตรง **Build and deployment → Source** เลือก `Deploy from a branch`
5. เลือก Branch เป็น `main` โฟลเดอร์ `/ (root)` แล้วกด **Save**
6. รอประมาณ 1–2 นาที จะได้ลิงก์ เช่น `https://<username>.github.io/exsoundstage/`

## วิธีติดตั้งเป็นแอปเต็มจอบน iPhone
1. เปิดลิงก์ GitHub Pages ด้วย **Safari** บน iPhone
2. กดปุ่ม **Share (แชร์)** ด้านล่างจอ
3. เลือก **Add to Home Screen (เพิ่มไปยังหน้าจอโฮม)** แล้วกด **Add**
4. ไอคอนหูฟัง Glassmorphism จะขึ้นบนหน้าจอโฮม กดเปิดจะได้หน้าจอเต็มไม่มีแถบเบราว์เซอร์
