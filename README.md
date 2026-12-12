# Grand Hotel — mehmonxona xonalarini bron qilish tizimi

PHP, MySQL, JavaScript (AJAX) va Bootstrap asosida.

## Imkoniyatlar
- Ro‘yxatdan o‘tish va login
- Xona qidirish, saralash, bron qilish va bekor qilish
- Mehmonlar fikri
- Admin panel: xonalarni qo‘shish, tahrirlash, o‘chirish

## Ishga tushirish (OpenServer)
1. Fayllarni loyiha papkasiga joylang.
2. `baza.sql` faylini phpMyAdmin orqali import qiling.
3. `db.php` dagi MySQL host nomini tekshiring (`mysql-8.4`).
4. Saytda ro‘yxatdan o‘ting, keyin:
   `UPDATE users SET rol='admin' WHERE login='loginingiz';`

> GitHub Pages PHP ni ishlatmaydi: sayt lokal serverda yoki PHP hostingda ishlaydi.
