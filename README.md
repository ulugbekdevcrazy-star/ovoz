# Ovoz

**Windows uchun ish stoli widgetlari: musiqa vizualizatori, pleyer, qo'shiq matni, ob-havo, soat, Pomodoro, tizim monitori va valyuta kursi.** Hammasi bitta rang palitrasida — palitra hozir chalinayotgan qo'shiq muqovasidan olinadi. Bepul.

![Neon shahar shabloni](images/t-neon.jpg)

## ⬇️ Yuklab olish

**[Ovoz Setup 1.0.0.exe — eng so'nggi versiya](../../releases/latest)**

Talablar: Windows 10 (2004 yoki undan yangi) yoki Windows 11, 64-bit. Boshqa hech narsa o'rnatish shart emas.

### O'rnatish
1. `Ovoz.Setup.1.0.0.exe` ni yuklab oling va ishga tushiring.
2. Windows **"Windows protected your PC"** deb ogohlantirsa: **More info → Run anyway** ni bosing. (Dastur raqamli imzo bilan imzolanmagan.)
3. Ochilgan oynada shablon tanlang. Keyin Ovoz soat yonidagi **tray**da turadi — bossangiz, boshqaruv oynasi ochiladi.

**0.5 dan yangilash:** avval Ovoz'ni yoping (tray → Chiqish), so'ng yangisini o'rnating. Sozlamalaringiz saqlanadi.

## 🎨 12 tayyor shablon
Bir bosishda butun ish stoli yangi ko'rinishga o'tadi. Yoqmasa — bir bosishda qaytasiz, o'zingiznikini ham saqlab qo'yasiz.

<p>
  <img src="images/t-studiya.jpg" width="49%" alt="Musiqa studiyasi">
  <img src="images/t-galaktika.jpg" width="49%" alt="Galaktika">
  <img src="images/t-dasturchi.jpg" width="49%" alt="Dasturchi">
  <img src="images/t-panel.jpg" width="49%" alt="Boshqaruv paneli">
</p>

## ✨ Widgetlar

| Widget | Nima qiladi |
|---|---|
| 🎵 **Vizualizator** | Kompyuterdagi har qanday ovozga javob beradi (Spotify, YouTube, brauzer, o'yin…). 9 uslub: Ustunlar, Ko'zgu, Cho'qqilar, LED tablo, To'lqin, Neon chiziq, Doira, Jonli shar, Galaktika. |
| ▶️ **Pleyer** | Muqova, vaqt chizig'i, play/keyingi/oldingi. Uslublar: karta, aylanuvchi plastinka, ixcham. |
| 📝 **Qo'shiq matni** | Qo'shiq bilan birga yuradi (lrclib.net): oqim, bitta qator yoki karaoke. |
| 🌊 **Suyuq ranglar** | Bass, o'rta va yuqori chastotaga qarab suzuvchi ranglar. |
| 🌤 **Ob-havo — "Osmon darchasi"** | Dumaloq darcha ichida jonli manzara: quyosh, oy, bulut, yomg'ir, qor, chaqmoq. 4 kunlik prognoz. |
| 🕐 **Soat** | 6 uslub: raqamli, ustma-ust, varaqli, strelkali, halqa va o'zbekcha so'z bilan. |
| 🍅 **Pomodoro** | Fokus taymeri, bildirishnoma va ovozli signal. |
| 📊 **Tizim** | CPU, RAM, GPU, disklar va tarmoq tezligi. |
| 💱 **Valyuta** | O'zbekiston Markaziy banki kursi, kunlik o'zgarish bilan. |

Yozuvlar ish stoli rasmiga moslashadi: widget ostidagi joy yorug' bo'lsa, o'zi to'q rangga o'tadi.

<p>
  <img src="images/t-karaoke.jpg" width="49%" alt="Karaoke">
  <img src="images/settings.png" width="49%" alt="Ranglar va fon">
</p>

## 🖐 Ctrl + touchpad (yangi)
**Ctrl** ni bosib, qimirlamay bir zum ushlab turing, keyin barmoqni suring:

| Harakat | Vazifasi |
|---|---|
| ↕ tepaga / pastga | Ovoz balandligi |
| ↔ chapga / o'ngga | Ekran yorug'ligi |
| Bosish: 1 / 2 / 3 marta | Play·pauza / keyingi / oldingi qo'shiq |
| Ikki barmoq bilan bosish | Ovozsiz |

Yoqish: **Ovoz → Touchpad**. Har bir harakatni boshqasiga almashtirsa bo'ladi. Oddiy sichqonchada ham ishlaydi.
Bu yangi imkoniyat — sizda g'alati ishlasa, [xabar bering](../../issues).

![Touchpad sozlamalari](images/touchpad.png)

## ⌨️ Foydalanish
- **Widgetlarni joylash:** Bosh sahifa → **Joylashtirish**, sichqoncha bilan torting, so'ng **Joylashtirishni tugatish**.
- **Ctrl+Alt+O** — widgetlarni yashirish / ko'rsatish · **Ctrl+Alt+P** — Pomodoro: boshlash / pauza.
- **Ob-havo:** Ovoz → Ob-havo → shahringizni qidirib tanlang.
- Widgetlar oynalar ortida, ish stolida turadi va **Win+D** bosilganda ham ko'rinib qoladi.

## 🔒 Maxfiylik
Ovoz shaxsiy ma'lumot yig'maydi. Internetga faqat shular uchun chiqadi:
- **lrclib.net** — qo'shiq matni (qo'shiq nomi va ijrochi);
- **open-meteo.com** — ob-havo (siz tanlagan shahar koordinatalari va shahar qidiruvi);
- **cbu.uz** — valyuta kursi;
- **api.github.com** — yangi versiya bormi (kuniga bir marta, o'chirsa bo'ladi).

Touchpad rejimi faqat Ctrl bosilganini va yana biror tugma bosilgan-bosilmaganini tekshiradi; qaysi tugma ekani yozilmaydi va yuborilmaydi.
Sozlamalar kompyuteringizda: `%APPDATA%\Ovoz\`.

## 🗑 O'chirish
Windows Sozlamalari → Ilovalar → **Ovoz** → O'chirish.
