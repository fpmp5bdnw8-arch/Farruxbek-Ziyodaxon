# Online to'y taklifnomasi — Farruxbek va Ziyodaxon

## O'zgartirish
`index.html` ichidagi `const CONFIG = {...}` qismida:
- `cards` — to'yona karta raqami, egasining ismi, turi (Uzcard/Humo). Bir nechta karta qo'shsa bo'ladi.
- `venue.yandex` / `venue.google` — restoranning aniq xarita havolasi.
- `program` — kun dasturi (bo'sh bo'lsa ko'rinmaydi).
- `music` — mp3 fayl nomi (faylni shu papkaga qo'ying).

## Shaxsiy havola
Havola oxiriga `?mehmon=Ism` qo'shing: `https://sizning-sayt.vercel.app/?mehmon=Akmal%20aka`
→ sahifa "Hurmatli Akmal aka!" deb ochiladi.

## Vercel'ga yuklash
1. Papkani GitHub'ga yuklang (yoki terminalda: `npx vercel`).
2. vercel.com → Add New → Project → repozitoriyni tanlang → Deploy.
3. Tayyor havolani mehmonlarga yuboring. Domen kerak bo'lsa: Settings → Domains.
