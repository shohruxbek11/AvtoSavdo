# AutoSavdo — Online-savdoni avtomatlashtirish loyihasi

Loyiha alohida **Foydalanuvchi (Online do'kon)** va **Admin panel** qismlariga ajratilgan hamda har birining HTML, CSS va JavaScript fayllari alohida papkalarda joylashtirilgan.

## Fayllar tuzilmasi
- `index.html` — Foydalanuvchi (Online do'kon) HTML sahifasi
- `css/style.css` — Online do'kon stillari
- `js/app.js` — Online do'kon mantiqi (ro'yxatdan o'tish, login, qat'iy telefon/parol validatsiyasi, 24 ta mahsulot, filtr, savatcha, zakaz berish, kuzatish)
- `admin.html` — Admin panel HTML sahifasi
- `css/admin.css` — Admin panel stillari
- `js/admin.js` — Admin panel mantiqi (admin login, boshqaruv paneli, grafiklar, Drag & Drop Kanban, ombor, CRM, promokod, avtomatizatsiya, Telegram bot simulyatori, tahlil)

## Demo kirish ma'lumotlari
- **Admin panel (`admin.html`):**
  - Login: `admin`
  - Parol: `admin123`
- **Foydalanuvchi (`index.html`):**
  - **Kirish → Ro'yxatdan o'tish** bo'limidan to'liq telefon raqami (`+998 90 123 45 67`), kamida 6 belgili parol va manzil bilan ro'yxatdan o'ting.

## Ishga tushirish (real-vaqt sinxronizatsiya uchun)
```bash
python3 -m http.server 8000
```
- Do'kon: `http://localhost:8000/index.html`
- Admin:  `http://localhost:8000/admin.html`
