# Shopping Cart Homework 3 — Free-source image assets

ชุดภาพสำหรับฝึกทำหน้าตา Shopping Cart จากโจทย์ด้วย HTML/CSS (ไม่มี backend)

## ภายในโฟลเดอร์

- `assets/covers/google-docs-cover.svg` + `.png`: ภาพหน้าปกสินค้าสีฟ้า ทำขึ้นใหม่ให้หน้าตาใกล้โจทย์
- `assets/covers/google-slides-cover.svg` + `.png`: ภาพหน้าปกสินค้าสีส้ม ทำขึ้นใหม่ให้หน้าตาใกล้โจทย์
- `assets/brand/job-passcard-inspired.svg` + `.png`: โลโก้จำลองที่ทำขึ้นใหม่ตามโทนภาพโจทย์ (ไม่ใช่โลโก้ทางการ)
- `assets/icons/`: SVG ไอคอนโอเพนซอร์ส ได้แก่ file-lines, file-powerpoint, trash-can, cart-shopping, magnifying-glass, ticket, chevron-down, check, circle-check, user, bag-shopping, lock, arrow-right, circle-info และเวอร์ชันปรับสีบางส่วน
- `assets-contact-sheet.png`: ภาพรวมไฟล์เพื่อดูตัวอย่าง
- `FONT-AWESOME-LICENSE.txt`: ใบอนุญาตของชุดไอคอนต้นฉบับ

## แหล่งที่มาและสิทธิ์

ไอคอนใน `assets/icons` คัดลอกจาก **Font Awesome Free 6.7.2** โดย Fonticons, Inc., `https://fontawesome.com/`

ไอคอน SVG ใช้ใบอนุญาต **Creative Commons Attribution 4.0 International (CC BY 4.0)**

- Official project: https://github.com/FortAwesome/Font-Awesome
- License: https://fontawesome.com/license/free
- License terms: https://creativecommons.org/licenses/by/4.0/

การใช้/เผยแพร่ต่อ **ต้องให้เครดิต** Font Awesome / Fonticons, Inc. และแจ้งการดัดแปลงหากมี ไฟล์ SVG ต้นฉบับยังคงข้อมูลเครดิตใน Comment ภายในไฟล์; โปรดเก็บไฟล์ `FONT-AWESOME-LICENSE.txt` นี้ไปกับโปรเจกต์หากเผยแพร่ไฟล์ด้วย

หน้าปกสินค้าทั้งสองเป็นงานจัดองค์ประกอบขึ้นใหม่สำหรับแบบฝึกหัด โดยนำสัญลักษณ์ `file-lines` และ `file-powerpoint` จาก Font Awesome มาเป็นส่วนหนึ่งของภาพ จึงยังต้องให้เครดิต Font Awesome เมื่อใช้งานด้วย ไม่ใช่รูปหน้าปกอย่างเป็นทางการของ Google Docs/Slides; ชื่อ Google เป็นเครื่องหมายการค้าของเจ้าของสิทธิ์

โลโก้ Job Passcard เป็น **ภาพวาดจำลองใหม่** ที่ทำให้คล้ายภาพประกอบที่ได้รับ ไม่ใช่ทรัพย์สินหรือโลโก้อย่างเป็นทางการขององค์กรนั้น เหมาะสำหรับงานฝึก UI เท่านั้น

## ใช้งานใน HTML

```html
<img src="./assets/covers/google-docs-cover.png" alt="Google Docs course">
<img src="./assets/covers/google-slides-cover.png" alt="Google Slides course">
<img src="./assets/icons/trash-can.svg" alt="Remove item">
<img src="./assets/brand/job-passcard-inspired.svg" alt="Job Passcard">
```

ใช้ CSS ปรับขนาดรูป เช่น `width: 100px; border-radius: 14px; object-fit: cover;` และสร้าง Cart layout / Badge / Level dots / Progress / Buttons ด้วย HTML/CSS โดยไม่ต้องใช้รูปทั้งหมด
