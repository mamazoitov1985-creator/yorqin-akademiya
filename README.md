# Yorqin Akademiya — Telegram Mini App

Matematika va ingliz tili uchun Ibrat akademiyasi uslubidagi yorqin rangli **Telegram Mini App**!

## Ichida nimalar bor
- **Telegram WebApp SDK (`telegram-web-app.js`)**: to'liq ekran (`expand()`), vertikal surishdan himoya (`disableVerticalSwipes()` — son o'qi slayderi bilan qulay ishlash uchun).
- **Avtomatik profil**: Telegram'dan ochilganda foydalanuvchining ismi va `@username` belgisi avtomatik chiqadi.
- **Vibratsiya (`HapticFeedback`)**: tugma bosish, to'g'ri/noto'g'ri javob va xarid paytida telefon yumshoq tebranadi.
- **Telegram Back tugmasi (`BackButton`)**: dars, o'yin yoki modal oynalardan yuqori chap tugma bilan qulay qaytish.
- **Bulutli saqlash (`CloudStorage`)**: natijalar (`XP`, yulduzlar, seriya, tugatilgan missiyalar) ham `localStorage`, ham Telegram `CloudStorage` da saqlanadi.
- **Ommaviy Tailwind CDN**: `https://cdn.tailwindcss.com` ulangan — barcha telefon va brauzerlarda ishlaydi.

## Ishga tushirish (3 qadam)

### 1. Bepul HTTPS hostingga joylash
Telegram Mini App faqat **HTTPS** manzillarini ochadi. `yorqin-akademiya-tma` papkasidagi **`index.html`** faylini quyidagilardan biriga yuklang:

- **Netlify Drop (eng tez):** [app.netlify.com/drop](https://app.netlify.com/drop) sahifasiga `yorqin-akademiya-tma` papkasini tashlang → tayyor `https://...netlify.app` manzil olasiz.
- **GitHub Pages:** yangi repository oching, `index.html` faylini yuklang → **Settings → Pages → Deploy from a branch (`main` / root)**.
- **Vercel / Cloudflare Pages:** papkani yoki GitHub repozitoriyni ulang.

### 2. `@BotFather` da bot va Mini App ulash
1. Telegram'da **@BotFather** ga kiring.
2. `/newbot` yuboring → botga nom va `...bot` bilan tugaydigan username yarating.
3. **Menu tugmasi orqali ochish (eng osoni):**
   - `/setmenubutton` yuboring → botni tanlang.
   - 1-qadamda olgan **HTTPS** manzilni yuboring.
   - Tugma nomini yozing: `Akademiya`.
4. **Yoki alohida havola (`t.me/bot/yorqin`) yaratish:**
   - `/newapp` yuboring → botni tanlang.
   - Nom: `Yorqin Akademiya`, qisqa tavsif va 640×360 rasm yuklang.
   - **Web App URL** ga **HTTPS** manzilni yuboring.
   - Qisqa nom kiriting (masalan: `yorqin`).

### 3. Telegram'da ochish
O'z botingizga kiring → `/start` bosing → chap pastdagi **Akademiya** tugmasini (yoki `https://t.me/sizning_bot/yorqin` havolasini) bosing!
