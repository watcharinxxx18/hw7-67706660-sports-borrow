ออกแบบโครงสร้างไฟล์ให้เป็นระเบียบ (Separation of Concerns) และ Schema ของฐานข้อมูล



#### 📁 Project Structure
```text
/
├── config/             # ไฟล์เชื่อมต่อ Database (PDO)
├── controllers/        # ไฟล์ PHP สำหรับประมวลผล Logic (AJAX Target)
├── public/             # เก็บ Assets (CSS, JS, Images)
├── views/              # หน้าจอ UI (Login, Dashboard, Inventory)
├── includes/           # Header, Footer, Sidebar
├── docker-compose.yml
└── .htaccess           # ตั้งค่า Security และ Pretty URL