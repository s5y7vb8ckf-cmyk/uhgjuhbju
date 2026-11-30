# MILO TV Premium Android Project

واجهة عربية RTL بتصميم سينمائي فاخر: أسود فحمي، ذهبي هادئ، هيدر رسمي، مساحة Hero، صفوف محتوى، بحث، تفاصيل، مفضلة ومشغل فيديو HTML5.

## Build APK
Workflow موجود في `.github/workflows/build-apk.yml`. ارفع المشروع إلى GitHub، ثم من Actions شغّل Build workflow. عند نجاح البناء حمّل artifact باسم `MILO-TV-APK`.

## Data source
واجهة التطبيق تتصل بواجهة Google Apps Script في `index.html` لقراءة `action=home`. تأكد أن الشيت يحتوي بيانات محتوى مسموح بعرضه وروابط صور/فيديو مناسبة.


## Device compatibility
- Android phone: touch, portrait/landscape responsive layout, bottom navigation.
- TV / large screen: Android TV / Google TV launcher category (Leanback), focus rings and directional remote navigation (D-pad), Enter/OK to open cards, Back/Escape to close dialogs/search.
- Responsive large-screen styling is applied for TV-like devices.


## Updated design palette
Light premium theme: white and soft gray backgrounds, calm blue accents, no gold. Responsive phone/TV layout and remote focus styling retained.
