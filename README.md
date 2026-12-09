# Workout Interval Timer

เว็บแอปจับเวลาออกกำลังกายแบบปรับแต่งโปรแกรมได้เอง ออกแบบมาสำหรับใช้งานบน **Tablet** เป็นหลัก รองรับโหมด **Offline PWA** และเปิดเต็มจอได้เหมือนแอปจริง

## ฟีเจอร์หลัก

- **2 โหมดจับเวลา**
  - **Auto Interval**: นับถอยหลังสลับช่วงฝึกและช่วงพักอัตโนมัติ (เหมาะกับ HIIT / Tabata / Circuit)
  - **Manual Work**: จับเวลาเดินหน้าไม่จำกัดขณะเล่นเวท นับจำนวนครั้งเอง แล้วกดปุ่ม **พัก** เพื่อนับถอยหลังเวลาพักอัตโนมัติ
- **ปรับแต่งโครงสร้างโปรแกรมได้อิสระ**
  - ตั้งค่า **Warm-up**, แบ่ง **Blocks** ตามกลุ่มกล้ามเนื้อ, จำนวนท่า, จำนวนเซต, พักสั้น/พักใหญ่ และ **Cool-down**
  - ใส่ **ชื่อท่า** และ **จำนวนครั้งเป้าหมาย (Target Reps)** ต่อท่าได้ (ไม่บังคับกรอก)
- **หน้าจอจับเวลาอ่านง่ายระยะไกล**
  - เปลี่ยนสีพื้นหลังเต็มจอตามช่วงเวลา (Warm-up / Work / Short Rest / Long Rest / Cool-down / Completed)
  - แสดงชื่อท่า, จำนวนครั้งเป้าหมาย, และแถบ **ถัดไป (Next Up)** ระหว่างช่วงพัก
- **พร้อมใช้งานจริงขณะออกกำลังกาย**
  - เสียง Beep ผ่าน Web Audio API (ไม่ต้องพึ่งไฟล์เสียง) + สั่นเตือน + **Screen Wake Lock** กันหน้าจอดับ
  - บันทึกโปรแกรมและประวัติการฝึกลงเครื่อง (`localStorage`) พร้อม **Export / Import JSON**

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite 8
- **UI & Styling**: Tailwind CSS v4, shadcn/ui, Lucide Icons
- **PWA & Validation**: `vite-plugin-pwa`, Zod
- **Testing**: Vitest, React Testing Library, fast-check

## Quick Start

```bash
cd client
npm install
npm run dev
```

คำสั่งอื่นๆ ที่ใช้บ่อย (รันภายในโฟลเดอร์ `client/`):

```bash
npm test        # รัน Unit & Integration Tests
npm run build   # Build สำหรับ Production + PWA Service Worker
```

## Deploy บน Netlify

โปรเจกต์ตั้งค่า `netlify.toml` (`base = "client"`, `publish = "dist"`, Node 22) และ Security Headers (`client/public/_headers`) ไว้พร้อมแล้ว:

1. Push โค้ดขึ้น GitHub แล้วเชื่อม Repo ใน **Netlify** (ระบบจะ Build & Deploy ให้อัตโนมัติ)
2. เมื่อได้ลิงก์ `https://...` แล้ว เปิดบน Tablet:
   - **iPad (Safari)**: แตะ **Share** → **Add to Home Screen**
   - **Android Tablet (Chrome)**: แตะเมนู **⋮** → **Install app**
