# SFW 2.0.1 – Mobile Stability Patch (Test Build)

මෙය 2026-12-09 වන දින Source Code පරීක්ෂණ මත සකස් කළ TEST BUILD එකකි.

## කරුණු
1. QR: Canvas QR එක PNG data URL image එකකට render කිරීම. Mobile print engines වල QR රූපය හිස් වීම අවම කිරීමටයි.
2. Print: Android/iOS browser print සඳහා පමණක් A4 preview සහ D.O. panel overflow අවම කරන print-only overrides. ප්‍රධාන Desktop Print CSS වෙනස් කර නැත. Printer settings තුළ A4, Portrait, margins none / minimum, headers/footers off තෝරා සජීවී පරීක්ෂාව අත්‍යවශ්‍යයි.
3. PIN: Version update එකේ local PIN hash එක ස්වයංක්‍රීයව reset නොකරයි. නව browser/device එකක පමණක් default PIN 123456 යෙදේ. Password change එක සෑම device / domain / browser එකකටම වෙන වෙනම යෙදේ. PIN sync අලුතින් නිර්මාණය කර නැත. Passwords cloud sync නොවේ.
4. Save: තවත් save request එකක් අතරතුර duplicate click අවහිර කරයි; uncaught failure එකක් notification එකක් ලෙස පෙන්වයි; local save සාර්ථක වී Cloud Sync අසාර්ථක වුවහොත් local save අහිමි නොවෙයි. Existing saved document overwrite කිරීමට confirmation + නැවුම් PIN authorization තවම අනිවාර්යයි.
5. Mobile startup: කලින් සුරැකි working editor state තිබේ නම් එය නැවත load කරයි; නොතිබේ නම් New Quotation විවෘත කරයි. Login පසු configured cloud තිබේ නම් background download උත්සාහ කරයි; ඒක current editor මත overwrite නොකරයි. Google Apps Script නැත්නම් cloud දත්ත fetch වෙන්නේ නැහැ.
6. PWA service worker cache version bump. Browser site data clear නොකරන්න.

## ඉතිරිව ඇති validation
- සැබෑ Android/iOS Chrome/Safari Print Preview එකේ Quotation/Invoice සහ D.O. A4 එකක්ද බලන්න.
- QR print preview/PDF තුළත් හොඳින් පෙනේද බලන්න.
- Existing saved document → Verify & Save → authorize PIN → local list හා cloud status බලන්න.
- New browser/device, changed PIN, wrong PIN, lock-out, reload වෙන් වෙන්ව බලන්න.
- Offline edit → reconnect → sync (older cloud data නොලියන්න) පරීක්ෂා කරන්න.
- Desktop regression: print, DO, invoice, dashboard, worker payment, QR බලන්න.

## ආරක්ෂක/තත්ත්ව සීමා
Source syntax සහ file checks පමණක් කර ඇත. Device testing සහ printing නොකර production release කියා සලකන්න එපා. PIN 123456 දුර්වලයි; production use එකේ වෙනස් කරන්න. Browser local PIN එක data encryption හෝ server authorization නොවේ.

## Deploy
Complete zip extract කර folder content පමණක් GitHub Pages root වෙත upload කරන්න. පළමුව backup එකක් තබා staging/testing වශයෙන් යොදන්න. LocalStorage / Site Data delete කරන්න එපා.
