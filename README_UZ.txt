STARGIFT — BOT + MINI APP (Railway)
==================================

FAYLLAR
- stargift_bot.py: mavjud aiogram bot + Mini App API + web server
- static/index.html: Mini App interfeysi
- requirements.txt: Python kutubxonalari
- Procfile: Railway start buyrug'i
- .env.example: Environment namuna

RAILWAY DEPLOY
1. ZIP ichidagi fayllarni GitHub repository root qismiga joylang.
2. Railway'da shu GitHub repository'ni Deploy qiling.
3. Settings -> Networking -> Generate Domain orqali public domain yarating.
4. Variables bo'limiga quyidagilarni kiriting:
   BOT_TOKEN = BotFather'dagi bot token
   ADMIN_ID = 9275277619
   ADMIN_USERNAME = salomovz
   WEBAPP_URL = https://Railway-bergan-domain.up.railway.app
   DATA_DIR = /data
5. Railway'da Volume yarating va /data manziliga ulang (SQLite bazasi saqlanishi uchun).
6. Build: pip install -r requirements.txt
   Start: python -u stargift_bot.py
7. Deploy/redeploy qiling. Botda /start bosing; STARGIFT DO'KONINI OCHISH tugmasi chiqadi.

MUHIM
- BOT_TOKEN va TG_SESSION'ni GitHub'ga yozmang.
- WEBAPP_URL https:// bilan boshlanishi shart.
- Mini App faqat Telegram ichidan ochilganda autentifikatsiya qilinadi.
- Buyurtma Mini App'dan bazaga yoziladi va admin chatiga xabar boradi.
- Mijoz to'lov chekini bot chatiga rasm/PDF qilib yuboradi; admin mavjud paneldan tekshiradi.
- Stars/Premium yetkazib berish hozir admin tomonidan bajariladi. Gift avtomatik yuborilishi TG_SESSION sozlanganiga bog'liq.
