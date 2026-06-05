# 🎨 HTML Customization Options

## 📝 ข้อความ (copy-paste แทนของเดิม)

### Hero
- **Title:** "HAVE A GOOD DEAL TCG" → ชื่อร้านอื่นได้
- **Subhead:** "รับฝากขาย + ขายส่วนตัว"
- **Tagline:** "การ์ด Pokemon • One Piece • Vintage" → เปลี่ยนประเภทได้

### Profile / "ทำไมเลือกเรา"
- ทั้ง 6 features เปลี่ยนได้ (ข้อความ + emoji)

### สินค้า (Product Cards) — 6 ใบ
แต่ละใบปรับได้:
- **ชื่อการ์ด** (e.g. "Charizard ex")
- **Grade + Set** (e.g. "PSA 10 • 151 JP")
- **ราคา** (e.g. "฿8,500")
- **Badge** (ขายเอง / ฝากขาย / Reserved)
- **Emoji แทนรูป** (ตอนนี้ใช้ emoji เป็น placeholder)

### ฝากขาย
- **% ค่าฝากขาย** (ตอนนี้ 10%)
- **ขั้นตอน + เหมาะกับ** (แก้ข้อความได้)

### ข่าว/อัปเดต
- 3 ข่าวปัจจุบัน (แก้/เพิ่ม/ลดได้)

### ติดต่อ
- **FB:** facebook.com/HaveagooddealTCG ← เปลี่ยนได้
- **Telegram:** @____ ← ใส่ username
- **LINE:** @____ ← ใส่ ID

### FAQ
- 4 คำถาม/คำตอบ

---

## 🎨 Design (CSS variables)

อยู่บนสุดของไฟล์ ใน `:root { ... }`:
```css
--bg: #0A0A0A;          /* พื้นหลัก (ดำ) */
--bg-alt: #141414;       /* พื้น section สลับ */
--gold: #D4AF37;         /* สีทอง accent */
--text: #FFFFFF;         /* ข้อความหลัก */
--text-dim: #A0A0A0;     /* ข้อความรอง */
```

**เปลี่ยนธีมได้:**
- `--gold: #D4AF37` → เงิน `#C0C0C0` / แดง `#DC2626` / น้ำเงิน `#3B82F6`
- `--bg: #0A0A0A` → ขาว `#FFFFFF` (light theme)
- `--bg: #1E3A8A` → น้ำเงินเข้ม (TCG Pokémon feel)

---

## 🖼️ รูปสินค้า (ตอนนี้ใช้ emoji)

แทน emoji ด้วยรูปจริง:
```html
<!-- เดิม -->
<div class="product-img" style="...">🃏</div>

<!-- ใหม่ (รูปจริง) -->
<img class="product-img" src="images/charizard.jpg" alt="Charizard ex">
```

**วิธีใส่:**
1. สร้าง folder `~/Desktop/haveagooddeal/images/`
2. ใส่รูป charizard.jpg, luffy.jpg, etc.
3. แก้ HTML ให้ `<img>` ชี้ไปที่ `images/[file]`

---

## 🗑️ เพิ่ม/ลด section

**ลด (ลบ section ที่ไม่ต้องการ):**
- ข่าว/อัปเดต → ลบได้
- FAQ → ลบได้
- Stats bar ใน Hero → ลบได้

**เพิ่ม section ใหม่:**
- รีวิวลูกค้า (testimonials)
- วิดีโอ (YouTube embed)
- ตารางราคา (price table)
- แผนที่ (Google Maps)

---

## 🚀 Deploy หลัง custom เสร็จ

ทางเลือก:
1. **Netlify Drop** (เร็วสุด) — ลาก folder ใส่
2. **Vercel** (ต้อง token)
3. **GitHub Pages** (ฟรี, ต้อง git)

---

## 💡 คำถาม:

พี่อยาก custom อะไรบ้าง? บอกมา — ฉัน generate ใหม่:
1. **ข้อความ** (ชื่อร้าน, ราคา, FB link, etc.)
2. **สี/ธีม** (เงิน/น้ำเงิน/light)
3. **รูปสินค้า** (ถ้ามี)
4. **เพิ่ม/ลด section**
5. **Deploy** (เลือก 1 จาก 3)

พี่บอก "เอาอันนี้..." มา ฉันแก้ + ส่ง HTML ใหม่ให้ 🌟
