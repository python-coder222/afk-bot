# MindStudio-AFK-BOT ULTRA

Minecraft Java AFK botlarini **Telegram** va **veb-panel** orqali boshqarish tizimi.
Hamma Python kodi bitta faylda: `app.py`.

## 1. O'rnatish

Python 3.10+ kerak.

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## 2. Telegram botni sozlash

1. Telegramda **@BotFather** ga yozing → `/newbot` → nom va username bering.
2. BotFather bergan **tokenni** nusxalang.
3. Tokenni kodga yozmang, muhit o'zgaruvchisi sifatida bering (pastda).

**Admin:** Telegram ID `8354817361` (deko-team.aternos.me egasi) admin sifatida o'rnatilgan.
Shu akkauntda `/start` bosilganda menyuda **👑 ADMIN PANEL** tugmasi chiqadi:
statistika, foydalanuvchilarni bloklash/ochish, barcha botlarni ko'rish va boshqarish,
hammasini to'xtatish, hammaga xabar yuborish, deko-team.aternos.me holatini tekshirish.
Boshqa ID kerak bo'lsa: `ADMIN_TELEGRAM_ID` o'zgaruvchisi.

## 3. Ishga tushirish

**Linux / macOS**
```bash
export TELEGRAM_BOT_TOKEN="123456:ABC..."
export DASHBOARD_PASSWORD="kuchli-parol-yozing"
python app.py
```

**Windows (PowerShell)**
```powershell
$env:TELEGRAM_BOT_TOKEN="123456:ABC..."
$env:DASHBOARD_PASSWORD="kuchli-parol-yozing"
python app.py
```

Veb-panel: `http://localhost:8080` (parol: `DASHBOARD_PASSWORD`).

| O'zgaruvchi | Majburiy | Izoh |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | ha | Telegram bot tokeni |
| `DASHBOARD_PASSWORD` | ha | Veb-panel paroli (bo'sh bo'lsa panelga kirib bo'lmaydi) |
| `ADMIN_TELEGRAM_ID` | yo'q | Standart: `8354817361` |
| `PORT` / `HOST` | yo'q | Standart: `8080` / `0.0.0.0` |
| `DB_PATH` | yo'q | Standart: `mindstudio.db` |
| `COOKIE_SECURE` | yo'q | HTTPS orqasida `1` qiling |
| `MAX_BOTS_PER_USER` | yo'q | Standart: 3 (admin cheklanmagan) |
| `CARD_NUMBER` | **ha (to'lov uchun)** | Balans to'ldirish kartasi raqami |
| `CARD_HOLDER` | yo'q | Karta egasining ismi (foydalanuvchiga ko'rsatiladi) |
| `ADMIN_USERNAME` | tavsiya | Admin username (@siz), to'lov rad etilganda ko'rsatiladi |
| `BOT_PRICE` / `BOT_DAYS` | yo'q | Standart: `5000` so'm / `7` kun |

Hosting qilsangiz: faqat **bitta jarayon** ishga tushiring (botlar xotirada ishlaydi),
va panelni HTTPS (reverse proxy) orqasiga qo'ying.

## 3.0. To'lov tizimi

- **1 ta bot = 5 000 so'm = 7 kun.** Admin (`8354817361`) botlari bepul va cheksiz.
- **Yaratish:** foydalanuvchi bot yaratadi, balansdan 5 000 so'm yechiladi va bot darhol serverga ulanadi.
  To'lovdan oldin server tekshiriladi: server o'chiq yoki versiya qo'llab-quvvatlanmasa, bot yaratilmaydi va pul olinmaydi.
  7 kunlik muddat **birinchi muvaffaqiyatli ulanishdan** boshlanadi. Agar bot hech qachon ulana olmasa, pul balansga avtomatik qaytariladi.
- **Muddat tugaganda:** bot to'xtaydi. Balans yetarli bo'lsa «✅ Ha, to'lash / ❌ Yo'q» so'raladi (Ha: yana 7 kun, Yo'q: bot to'xtab turadi).
  Balans yetarli bo'lmasa, to'ldirish tugmasi chiqadi. To'xtagan botni qayta ishga tushirish yana 5 000 so'm turadi.
- **Balansni to'ldirish** («💰 BALANS»): summa tanlanadi, karta va summa ko'rsatiladi, «✅ To'lov yuborildi» bosiladi,
  so'ng chek rasmi yuboriladi. Chek (foydalanuvchi ismi, username, Telegram ID, summa bilan) adminga boradi.
  Admin ✅ bossa summa balansga qo'shiladi; ❌ bossa foydalanuvchiga «To'lov rad etildi» va admin username yuboriladi.
  Admin panelidagi «💳 Kutilayotgan to'lovlar» orqali tasdiqlanmaganlarni qayta ko'rish mumkin.
- Admin buyrug'i: `/addbalance <telegram_id> <summa>` (qo'lda balans qo'shish, sinov uchun qulay).
- Eski botlar (to'lov tizimidan oldin yaratilgan, admin emas) keyingi ishga tushirishda to'lov so'raydi.
- Muddat tekshiruvi har 30 soniyada ishlaydi. To'lovlar faqat chek asosida admin qo'lda tasdiqlanadi (avtomatik to'lov tizimi yo'q).

## 3.1. Telegram bot javob bermasa (/start ishlamasa)

1. Konsolda ishga tushganda quyidagi qatorni qidiring: `Telegram bot ishga tushdi: @username`.
   Bu qator yo'q bo'lsa, xato sababi shu yerda ko'rinadi.
2. Brauzerda `http://localhost:8080/health` ni oching: `telegram` maydoni `ishlayapti` bo'lishi kerak,
   aks holda `error` maydonida sabab yoziladi (token yo'q/noto'g'ri, kutubxona yo'q, tarmoq, Conflict).
   Bosh sahifadagi «Telegram bot» kartasida ham shu holat ko'rinadi.
3. Eng ko'p uchraydigan sabablar:
   - `TELEGRAM_BOT_TOKEN` o'rnatilmagan yoki noto'g'ri (@BotFather dan qayta oling).
   - `python-telegram-bot` o'rnatilmagan yoki eski versiya: `pip install -U -r requirements.txt` (kerak: 21.x).
   - **Conflict**: shu token bilan boshqa joyda ham bot ishlayapti (boshqa kompyuter, Render, eski jarayon).
     Token bitta joyda ishlashi kerak; boshqasini to'xtating.
   - Botga Telegramda to'g'ri username orqali yozayotganingizni tekshiring (log'dagi `@username`).
4. Gunicorn bilan ishga tushirsangiz faqat bitta worker ishlating:
   `gunicorn app:app -w 1 --threads 8 -b 0.0.0.0:$PORT`

## 4. Muhim cheklovlar (halol ma'lumot)

- **Versiyalar.** O'yinga kirish quyidagi versiyalarda mavjud: `1.16.5, 1.18, 1.18.1, 1.18.2, 1.19.1, 1.19.2, 1.20, 1.20.1, 1.20.3, 1.20.4, 1.21, 1.21.1`.
  Boshqa versiyalarda (jumladan **1.21.11** va 26.x) bot ulanishni uydirmaydi: server holatini
  (versiya, o'yinchilar, ping) ko'rsatadi va o'zbekcha ogohlantirish beradi. Yangi versiya qo'shish uchun
  `PROTO` jadvaliga o'sha versiyaning paket ID larini qo'shish kerak.
- **Online-mode.** Bot Microsoft parolini so'ramaydi va autentifikatsiyani aylanib o'tmaydi. Server
  online-mode talab qilsa, aniq xato xabari chiqadi. Aternos'da kirish uchun serverda
  "Cracked" ruxsat berilgan bo'lishi kerak.
- **Harakat.** Bot dunyoni ko'rmaydi (to'siq/fizika yo'q): oddiy yurish va sakrash paketlarini yuboradi.
  Server qaytarib tortishi (rubber-band) mumkin. Bu Aternos o'chirish tizimini aylanib o'tish vositasi emas.
- Dashboard bitta parol bilan himoyalangan admin ko'rinishi: barcha botlar ko'rinadi, veb-panelda
  yaratilgan botlar admin ID siga bog'lanadi. Telegram foydalanuvchilari faqat o'z botlarini ko'radi.

## 5. Sinov holati

Sinab ko'rildi: sintaksis, baza, tekshiruvlar, API va CSRF/auth, SSE, egalik izolyatsiyasi,
o'z fake-serverimga qarshi login/config/keepalive/harakat oqimi (754, 760, 765, 767).
**Sinalmadi:** haqiqiy to'lov (karta) va haqiqiy Minecraft serverga ulanish va haqiqiy `python-telegram-bot` bilan Telegram
(sinov muhitida tarmoq yo'q edi). Birinchi ishga tushirishda `Loglar` ni kuzating.
