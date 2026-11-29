ضع ملفات MP4 داخل هذا المجلد بالأسماء التالية تماماً:
project-01.mp4
project-02.mp4
project-03.mp4

مهم: بعد نسخ الملفات إلى هذا المجلد، ارفع مجلد assets/videos كاملاً إلى Netlify/GitHub. تأكد أن الأسماء مطابقة تماماً، فخوادم Linux تفرق بين الأحرف الكبيرة والصغيرة. يفضّل MP4 بترميز H.264 للفيديو وAAC للصوت.

أضيفت عناصر HTML5 video فعلية في projects.html وprojects-en.html مع controls وplaysinline وpreload=metadata.

لإضافة فيديو رابع أو أكثر:
1) انسخ الملف إلى assets/videos مثل project-04.mp4.
2) افتح projects.html وprojects-en.html وأضف بطاقة video جديدة داخل #project-video-grid، أو أضف البيانات إلى قائمة extraVideos في js/projects-gallery.js.
3) أضف صورة غلاف poster اختيارياً داخل assets/images.

لإضافة صور أخرى: انسخ الصور إلى assets/images ثم أضف عنصراً إلى قائمة extraImages في js/projects-gallery.js.
