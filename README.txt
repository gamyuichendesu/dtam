DTAM Data Hub Dashboard — ไฟล์เว็บไซต์ (Static · Mockup) v8 · 18/12/2569
(รวม feedback 03/12/69: ยาสมุนไพร + Provider ID)

ไฟล์ทั้งหมด 9 ไฟล์ อยู่ระดับเดียวกัน (ไม่มีโฟลเดอร์ย่อย) — ต้องอัปโหลดครบทุกไฟล์
  index.html      แดชบอร์ดยาสมุนไพร (หน้าแรก)
  service.html    แดชบอร์ดการให้บริการแพทย์แผนไทย
  provider.html   DTAM Provider ID Dashboard (หน้า 1 ภาพรวม / หน้า 2 รายชื่อบุคลากร + สถานะ)
  kpi.html        แดชบอร์ด KPI 2570 + รายงานผล & ตั้งค่าความเชื่อมโยง
  flow.html       สรุปเงื่อนไขและ Flow ของแต่ละแดชบอร์ด
  import.html     นำเข้าข้อมูล (ใหม่ v8)
  tor.html        Checklist ขอบเขตงาน TOR (ใหม่ v8)
  support.js      ตัวแสดงผลหน้าเว็บ (ถ้าขาด หน้าจะแสดง {{...}})
  units.js        ทะเบียนหน่วยบริการ 42,514 แห่ง (บีบอัด ~0.7 MB)

Vercel
  - อัปเดตโปรเจกต์เดิม: แทนที่ไฟล์ทั้งหมดด้วยชุดนี้ แล้ว Deploy ใหม่ (หรือ push ขึ้น Git ที่ผูกไว้)
  - โปรเจกต์ใหม่: วางไฟล์ทั้ง 9 ที่ root · Framework Preset = Other · Build Command / Output Directory = ว่าง
  - ตรวจหลัง deploy: เปิด https://<โดเมน>/units.js และ /support.js ต้องเห็นโค้ด (ไม่ใช่ 404)
  - ถ้ายังเห็นหน้าเดิม: กด Ctrl+Shift+R (ล้างแคช) และเช็กว่าเปิดโดเมน Production ไม่ใช่ลิงก์ Preview เก่า
  - ลิงก์ Preview (-<ทีม>.vercel.app) ถูกล็อกด้วย Vercel Authentication — ใช้โดเมน Production
    หรือปิดที่ Project Settings > Deployment Protection

Web Server อื่น: วางไฟล์ทั้ง 9 ในโฟลเดอร์เดียวกัน · ทดสอบในเครื่องด้วย  python -m http.server 8080

ข้อจำกัด (Mockup)
  - ตัวเลขทุกหน้าเป็นข้อมูลจำลอง · หน้า KPI / Import บันทึกค่าไว้เฉพาะหน้าที่เปิดอยู่ (รีเฟรชแล้วหาย)
  - ซิงก์ Google Sheet / Export / ดาวน์โหลด เป็นการจำลอง · ฟอนต์โหลดจาก Google Fonts

แหล่งข้อมูล: แผนที่ @svg-maps/thailand (CC BY 4.0) · ทะเบียน KPI 2570 จากระบบ DTAM KPI 2570
