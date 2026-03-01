# ✅ Development Task List

## Phase 1: Foundation & Auth (Current)
- [ . ] ออกแบบฐานข้อมูลและสร้างตาราง (MySQL)
- [ . ] สร้างไฟล์เชื่อมต่อ Database ด้วย PDO (Singleton Pattern)
- [ . ] ทำหน้า Login UI ด้วย Tailwind CSS
- [ . ] เขียนระบบ Login ผ่าน AJAX + jQuery Confirm แจ้งเตือนเมื่อสำเร็จ/พลาด
- [ . ] ระบบ Session Check เพื่อป้องกันการเข้าหน้า Dashboard โดยไม่ Login

## Phase 2: Equipment Management (CRUD)
- [ . ] หน้า Dashboard แสดงรายการอุปกรณ์ทั้งหมด
- [ . ] ระบบเพิ่ม/แก้ไข/ลบ อุปกรณ์ (Modal CRUD via AJAX)
- [ . ] ระบบตรวจสอบจำนวนคงเหลือ (Stock Validation)

## Phase 3: Borrowing Logic
- [ . ] ฟังก์ชันการยืมอุปกรณ์ (Insert Transaction + Update Stock)
- [ . ] ฟังก์ชันการคืนอุปกรณ์ (Update Transaction + Return Stock)
- [ . ] ประวัติการยืม-คืนส่วนตัว (User History)

## Phase 4: Report & UI Polishing
- [ . ] สรุปสถิติอุปกรณ์ที่ถูกยืมบ่อย (Dashboard Widget)
- [ . ] ตกแต่ง UI ให้ Friendly และรองรับ Mobile (Responsive)