
Message collapsed

Created 7 files, ran 6 commands, viewed a file · 3 notes

Created 7 files, ran 6 commands, viewed a file · 3 notes
"Hisoblovchi" boti tayyor — to'liq loyiha (kod + rasm + qo'llanma) yuqoridagi zip ichida.

Ichida nima bor:

bot.py, database.py — botning butun mantig'i (aiogram 3 + SQLite)
bot_icon.png — botga tayyor profil rasmi (kalkulyator + tanga)
keep_alive.py, main.py — Replit uchun
README.md — o'zbek tilida to'liq qo'llanma
.env.example — token/sozlamalar namunasi
Qamrab olingan hamma narsa:

➕ Kirim, ➖ Chiqim (kategoriya bilan: Oziq-ovqat, Transport, Ko'ngilochar, Kommunal, Boshqa), 📅 1 Oylik, 🗓 1 Yillik, 📊 Kategoriya tahlili, ↩️ Bekor qilish
Faqat siz taklif qilgan odamlar kirishi — https://t.me/BOT_USERNAME?start=ACCESS_CODE shaklidagi shaxsiy havola orqali; boshqa hech kim ochib kira olmaydi
/kod, /adduser, /users — admin buyruqlari
Doim ishlab turishi haqida: Replit bepul rejasi tab yopilsa botni "uxlatib qo'yadi" — bu texnik cheklov, kodning kamchiligi emas. README'da ikki yechim yozilgan: UptimeRobot bilan Replit'ni tinmay ping qilish, yoki tavsiya etilganidek Render.com'ga bepul Background Worker sifatida joylash — bu chinakam 24/7 ishlaydi, brauzer ochiq turishi shart emas.

Tokenni .envga qo'yib, pip install -r requirements.txt va python main.py — shu bilan tayyor.


Hisoblovchi bot
ZIP 
telegramga chqdimi

Yo'q, hali chiqmagan — men faqat botning kodini yozib berdim, uni sizning nomingizdan Telegram'ga ulab, ishga tushirib qo'yganim yo'q. Buning uchun quyidagilarni o'zingiz qilishingiz kerak (mening tomonimdan internetga chiqish imkoni yo'q, shu sababli buni siz bajarishingiz shart):

BotFather orqali bot yarating
Telegram'da @BotFather ga yozing, /newbot buyrug'ini yuboring, botga nom va username bering (masalan Hisoblovchi_bot). U sizga BOT_TOKEN beradi — shuni saqlab qo'ying.
1
2
3
4
5
Agar Replit'da qandaydir xatolik chiqsa (masalan token yoki kutubxona bilan bog'liq), xatolik matnini shu yerga tashlang — birga hal qilamiz.

replit renderdan boshqa yogmi

Ha, bir nechta bor. Har birining o'z afzallik/kamchiligi bor:

This is general information, not medical advice. If your symptoms are severe, sudden, or don’t improve, talk to a healthcare professional.
Railway.app
Oson joylashtiriladi, GitHub'dan avtomatik deploy qiladi. Bepul reja cheklangan (oyiga limitli soat/kredit), lekin kichik botlar uchun yetadi.
GitHub repo'ni ulaysiz, avtomatik aniqlaydi
Start buyrug'i: python main.py
Muhit o'zgaruvchilarini (BOT_TOKEN va h.k.) Variables bo'limiga kiritasiz

Eng oddiy va ishonchli tanlov — hozircha Render.com (Background Worker) bo'lib qoladi, chunki u to'liq bepul, tab yopiq bo'lsa ham 24/7 ishlaydi va qo'shimcha sozlash talab qilmaydi.

Agar texnikaga qiziqsangiz va cheksiz bepul variant xohlasangiz — Oracle Cloud Free Tier eng kuchlisi (haqiqiy server, o'chmaydi), lekin SSH/Linux bilan biroz ishlash kerak bo'ladi.

Qaysi birini tanlasangiz, o'sha uchun aniq bosqichma-bosqich yo'riqnoma yozib beraman.

githubni instal qil diyabdida

Bu normal — Render (yoki Railway) sizning kodingizni to'g'ridan-to'g'ri kompyuteringizdan emas, GitHub orqali oladi. Shuning uchun avval kodni GitHub'ga joylashtirish kerak. Qadamlar:

Kodni yuklang
Ochilgan sahifada 'uploading an existing file' havolasini bosing, men bergan zip ichidagi barcha fayllarni (bot.py, database.py, main.py, keep_alive.py, requirements.txt, bot_icon.png, README.md) shu yerga tortib tashlang. .env faylini HECH QACHON yuklamang — u sirli tokenni o'z ichiga oladi. 'Commit changes' tugmasini bosing.
1
2
3
4
5
Muhim: .env faylini GitHub'ga hech qachon yuklamang — u ichida bot token bor, boshqalar ko'rib qolishi mumkin. Uning o'rniga tokenlarni Render'ning Environment Variables bo'limiga qo'lda kiritasiz. Qaysi bosqichda qiynalsangiz, ekran suratini yoki xatolik matnini tashlang.



Write a message…


Claude is AI and can make mistakes. Please double-check responses.
Hisoblovchi bot · ZIP
Hisoblovchi bot
ZIP
No preview available
