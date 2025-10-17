# Offline Eslatma — PWA package (GitHub Pages ready)

Men siz uchun PWA paketini tayyorladim: `index.html`, `manifest.json`, `service-worker.js`, va `icons/` ichida SVG ikonkalar.

Qanday qilib joylash va .apk olish (tez yoʻl — GitHub Pages + PWABuilder)
1. Yangi GitHub repo yarating (misol: `offline-reminder`).
2. Lokal papkada quyidagilarni joylashtiring (shu fayllar):
   - index.html
   - manifest.json
   - service-worker.js
   - icons/icon-192.svg
   - icons/icon-512.svg
3. Git orqali push qiling:
   - git init
   - git add .
   - git commit -m "Initial PWA"
   - git branch -M main
   - git remote add origin https://github.com/YOUR_USERNAME/offline-reminder.git
   - git push -u origin main
4. GitHub repo > Settings > Pages > Source: `main` branch, `/ (root)` → Save. Bir necha daqiqa kuting, sayt `https://YOUR_USERNAME.github.io/offline-reminder/` ga chiqadi.
5. Brauzer (Chrome) da `Application` devtools → Manifest va Service Worker bo'limlarini tekshiring. Lighthouse → PWA auditini ishlating.
6. PWABuilder (https://www.pwabuilder.com) ga o‘ting va sayt URL manzilingizni kiriting. PWABuilder sizni yo‘l‑yo‘riq bilan olib boradi va Android paketini yaratadi.
7. Yuklangan `.apk` faylni telefoningizga o‘rnating yoki Play Console ga yuklash uchun `.aab` olishingiz mumkin.

Eslatmalar va cheklovlar
- Bu PWA demo sahifa sahifa ochiq bo‘lsa setTimeout + WebAudio orqali signal chaladi. Brauzer yoki device toʻliq yopiqligida yoki tab kill qilinganida audio ishlamaydi — agar ilova tizim darajasida toʻliq ishonchli ishlashi kerak bo‘lsa, native Android yechim zarur.
- PWABuilder orqali yaratilgan APK ba'zi fon cheklovlariga bogʻliq bo‘lishi mumkin. Agar sizga toʻliq native alarm, boot-reschedule va ishonchli audio kerak bo‘lsa, keyingi bosqich — WebView + native scheduler yoki toʻliq Android ilova bo‘ladi.

Agar xohlasangiz, men:
- GitHub uchun toʻliq `git` buyruqlarini tayyorlab beraman (siz nomingizni qoʻshasiz).
- yoki men siz uchun GitHub repo yaratib (agar GitHub access bo'lsa) fayllarni push qilib bera olaman — yoki sizga PWABuilder bosqichini batafsil yurar ekanman ko‘rsataman.
