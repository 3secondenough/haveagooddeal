# 🃏 Have A Good Deal TCG — Workflow

## 📁 ไฟล์ในโปรเจกต์

```
haveagooddeal/
├── index.html       ← หน้าเว็บ (ลูกค้าเห็น)
├── admin.html       ← หน้า Admin (พี่จัดการสินค้า)
├── products.json    ← ข้อมูลสินค้า (พี่แก้ตรงนี้)
└── README.md        ← ไฟล์นี้
```

## 🚀 วิธีใช้งาน

### 1️⃣ **เปิด local server** (ทดสอบบนเครื่อง)

```bash
cd ~/Desktop/haveagooddeal
python3 -m http.server 8000
```

แล้วเปิด browser:
- **เว็บลูกค้า:** http://localhost:8000
- **หน้า Admin:** http://localhost:8000/admin.html

### 2️⃣ **เพิ่ม/แก้/ลบ สินค้า** (3 วิธี)

#### **วิธี A: ใช้หน้า Admin (ง่ายสุด)**
1. เปิด http://localhost:8000/admin.html
2. กด **+ เพิ่มสินค้าใหม่** หรือ **✏️ Edit** ที่ row
3. กรอกฟอร์ม → **💾 Save**
4. กด **📋 Copy JSON** → paste ลง `products.json` (เปิดใน TextEdit)
5. Reload เว็บ

#### **วิธี B: แก้ products.json ตรงๆ** (เร็วกว่า)
1. เปิด `products.json` ใน TextEdit
2. เพิ่ม/ลบ/แก้ block ของสินค้า
3. Save
4. Reload เว็บ

#### **วิธี C: Import/Export**
1. เปิด admin.html
2. กด **📂 Import JSON** เลือกไฟล์
3. แก้ในฟอร์ม
4. กด **📥 Export JSON** เพื่อ save

### 3️⃣ **อัปโหลดรูป** (Cloudinary)

1. Login https://console.cloudinary.com/
2. **Media Library** → **Upload** → ลากรูป
3. คลิกรูป → copy **URL** (เช่น `https://res.cloudinary.com/djc8rh75r/image/upload/v123/charizard.jpg`)
4. ใส่ใน admin.html → field "URL รูป"
5. Save + Copy JSON

**Tip:** Optimize URL ด้วย transformation:
```
https://res.cloudinary.com/djc8rh75r/image/upload/w_600,h_600,c_fill,q_auto,f_auto/v123/charizard.jpg
```
- `w_600` = กว้าง 600px
- `c_fill` = crop เต็ม
- `q_auto,f_auto` = optimize quality + format

### 4️⃣ **Deploy ออนไลน์**

**Netlify Drop (ง่ายสุด):**
1. ไป https://app.netlify.com/drop
2. ลาก folder `haveagooddeal` ใส่
3. ได้ URL `xxx.netlify.app` ทันที

**Vercel:**
1. Push โปรเจกต์ขึ้น GitHub
2. vercel.com → Import repo → Deploy

**Custom domain:**
- ซื้อ `haveagooddealtcg.com` (~350฿/ปี) ที่ Namecheap/Porkbun
- ตั้ง DNS ใน Netlify/Vercel dashboard

### 5️⃣ **หลัง deploy: แก้ products.json**

เมื่อ deploy แล้ว พี่แก้ `products.json` ผ่าน:
- **Netlify:** dashboard → Deploys → drag new products.json
- **Vercel:** git push → auto deploy
- **GitHub:** commit + push

## 📦 products.json Schema

```json
{
  "_comment": "Product List",
  "products": [
    {
      "id": 1,                              // unique number
      "name": "Charizard ex",                // ชื่อการ์ด *
      "set": "PSA 10 • 151 JP",             // เกรด + Set
      "price": 8500,                         // ราคา (ตัวเลขเท่านั้น) *
      "badge": "Self",                       // Self / Consign / Reserved / Sold
      "badgeClass": "orange",                // orange / green / yellow
      "image": "https://...",                // URL รูป (ว่าง = ใช้ emoji)
      "emoji": "🃏",                         // ถ้าไม่มีรูป
      "status": "in-stock",                  // in-stock / reserved / sold
      "fbPostUrl": "https://facebook.com/..." // optional
    }
  ]
}
```

## 🎨 เปลี่ยนธีมเว็บ

แก้ CSS ใน `index.html` (บนสุด):
```css
:root {
  --blue: #1B8FBF;     /* เปลี่ยนสีหลัก */
  --orange: #F5A06E;   /* เปลี่ยนสี accent */
}
```

**ตัวอย่างธีมอื่น:**
- แดง-ดำ: `--blue: #DC2626; --orange: #FBBF24;`
- เขียว-ดำ: `--blue: #059669; --orange: #F59E0B;`
- ม่วง-ชมพู: `--blue: #7C3AED; --orange: #EC4899;`

## 🆘 Troubleshooting

**เว็บไม่แสดงสินค้า:**
- เปิด console (F12) → ดู error
- เช็คว่า serve ผ่าน http://localhost:8000 (ไม่ใช่ file://)
- เช็ค products.json syntax (ใช้ jsonlint.com)

**รูปไม่ขึ้น:**
- เปิด URL รูปใน browser ตรงๆ ดูว่าโหลดได้มั้ย
- เช็ค HTTPS (เว็บต้องเป็น https ยกเว้น localhost)
- ลอง URL อื่นจาก Cloudinary

**Admin เปิดไม่ได้:**
- ต้อง serve ผ่าน http (ไม่ใช่ file://) เพราะ fetch ไม่ทำงาน
- รัน `python3 -m http.server 8000` ใน folder

## 📞 ติดต่อ

- FB: https://facebook.com/HaveagooddealTCG
- Telegram: @haveagooddeal
- LINE: @haveagooddeal
