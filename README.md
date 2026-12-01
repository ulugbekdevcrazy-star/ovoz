# Ovoz

**Windows uchun ish stoli widgetlari: musiqa vizualizatori, qo'shiq matni, ob-havo, soat, Pomodoro, tizim monitori va valyuta kursi.** Hammasi bitta rang palitrasida — palitra hozir chalinayotgan qo'shiq muqovasidan olinadi.

![Ovoz widgetlari](images/preview.png)

## ⬇️ Yuklab olish

**[Ovoz Setup 0.5.0.exe — eng so'nggi versiya](../../releases/latest)**

Talablar: Windows 10 (2004 yoki undan yangi) yoki Windows 11, 64-bit. Boshqa hech narsa o'rnatish shart emas.

### O'rnatish
1. `Ovoz Setup 0.5.0.exe` ni yuklab oling va ishga tushiring.
2. Windows **"Windows protected your PC"** deb ogohlantirsa: **More info → Run anyway** ni bosing. (Dastur raqamli imzo bilan imzolanmagan — kichik loyihalarda bu odatiy holat.)
3. Ilova soat yonidagi **tray**da paydo bo'ladi (♪ belgisi). Uni bossangiz — sozlamalar ochiladi.

## ✨ Imkoniyatlar

| Widget | Nima qiladi |
|---|---|
| 🎵 **Vizualizator** | Kompyuterdagi har qanday ovozga javob beradi (Spotify, YouTube, brauzer, o'yin…). Ko'rinishlar: Ustunlar, Ko'zgu, To'lqin, Doira. Ostida hozir chalinyotgan qo'shiq. |
| 📝 **Lyrics** | Qo'shiq matni qo'shiq bilan birga yuradi (lrclib.net). Vaqtni surish tugmasi bor. |
| 🌊 **Fluid** | Bass, o'rta va yuqori chastotaga qarab suzuvchi rangli suyuqlik. |
| 🌤 **Ob-havo — "Osmon darchasi"** | Dumaloq darcha ichida jonli manzara: quyosh nurlari, oy va yulduzlar, bulut, yomg'ir, qor, tuman, chaqmoq. Atrofida kunning min/max harorat yoyi. |
| 🕐 **Soat** | 24/12 soat, o'zbekcha sana. |
| 🍅 **Pomodoro** | 25/5/15 daqiqalik fokus taymer, bildirishnoma va ovozli signal. Istalgan joydan: **Ctrl+Alt+P**. |
| 📊 **Tizim monitori** | CPU, RAM, GPU, disklar va tarmoq tezligi — mini grafiklar bilan. |
| 💱 **Valyuta** | O'zbekiston Markaziy banki kursi (USD, EUR, RUB va boshqalar), kunlik o'zgarish bilan. |

**Uyg'un dizayn:** barcha widgetlar bir xil ranglarda; qo'shiq almashganda ranglar ham birga, yumshoq o'zgaradi. Xohlasangiz o'chirib, har biriga o'z rangingizni berasiz.

<p>
  <img src="images/w-clear-night.png" width="49%" alt="Ob-havo — tun">
  <img src="images/w-snow.png" width="49%" alt="Ob-havo — qor">
</p>

## 🖱 Foydalanish
- **Widgetni siljitish:** Sozlamalar → Umumiy → "Widgetlarni qulflash"ni o'chiring, so'ng widgetni sichqoncha bilan torting. O'lcham — o'ng pastki burchakdagi tutqich.
- **Joylab bo'lgach qulflang** — shunda widgetlar orqali ish stoliga bemalol bosiladi.
- **Ob-havo:** Sozlamalar → Ob-havo → shahringizni qidirib tanlang.
- Har bir widgetni sozlamalarda alohida yoqish/o'chirish, o'lchami, shaffofligi va ranglarini o'zgartirish mumkin.
- Widgetlar oynalar ortida, ish stolida turadi va **Win+D** bosilganda ham ko'rinib qoladi.

![Sozlamalar](images/settings.png)

## 🔒 Maxfiylik
Ovoz hech qanday shaxsiy ma'lumot yig'maydi va yubormaydi. Internetga faqat quyidagilar uchun murojaat qilinadi:
- **lrclib.net** — qo'shiq matni (qo'shiq nomi va ijrochi);
- **open-meteo.com** — ob-havo (faqat siz tanlagan shahar koordinatalari);
- **cbu.uz** — valyuta kursi.

Sozlamalar kompyuteringizda saqlanadi: `%APPDATA%\Ovoz\settings.json`.

## 🗑 O'chirish
Windows Sozlamalari → Ilovalar → **Ovoz** → O'chirish.
