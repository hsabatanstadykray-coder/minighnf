# فضائي — القنوات المباشرة

واجهة عربية لمشاهدة دليل القنوات من ملف البيانات المرفق، مع مشغل مباشر وHLS.js، بحث وتصنيفات ومفضلة وقائمة متابعة حديثة.

## البيانات ومصدر API

- عنوان المصدر مأخوذ كما هو من `api_base` في بيانات القنوات: `https://mob.ytvplus.buzz/ytvplus`.
- يتضمن `channels.json` نسخة محلية من القنوات الـ 1,460 وروابط بثها كي يعمل الدليل عند تعذر الوصول للمصدر.
- زر التحديث يعيد تحميل النسخة المحلية ثم يحاول طلب عنوان API؛ إذا لم يُرجع الخادم قائمة JSON متوافقة، يستمر التطبيق بالنسخة المحلية. قد يتطلب الخادم ترويسة أو مساراً خاصاً؛ الملف المرفق لا يحدد ذلك.
- القنوات التي توفر رابط HLS تشغل عبر مشغل الفيديو، وروابط صفحات البث تُعرض داخل إطار مضمن. تشغيل بعض الروابط يعتمد على دعم مزود البث وسياسات المتصفح.

## التشغيل

افتح `index.html` من خادم محلي أو استضف مجلد التطبيق. مثال:

```sh
python3 -m http.server 8080
```

ثم افتح `http://localhost:8080` داخل مجلد `minighnf`. يتطلب المشغل الاتصال لتحميل HLS.js من CDN عند الحاجة.

## Android

The Android module copies the web app files into its WebView assets during `preBuild`. Open `android/` with Android Studio and build the app. The WebView allows playback pages inside the app and permits the local data file and API request from its bundled HTML origin.
