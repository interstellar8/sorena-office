# سورنا آفیس | Sorena Office

اپ اندرویدی سبک و آفلاین برای خواندن و ویرایش **PDF، Word، PowerPoint و Excel** با هسته **Rust**، ترمیم متن فارسی درهم PDF و دستیار هوشمند آفلاین.

A light, offline Android office app for reading and editing **PDF, Word, PowerPoint and Excel**, with a **Rust** core, Persian scrambled-text repair and an offline smart assistant.

## 📥 دانلود | Download

**[دانلود مستقیم Sorena Office v1.3 (APK)](https://github.com/interstellar8/sorena-office/releases/download/v1.3/SorenaOffice-v1.3.apk)**

همه نسخه‌ها: [Releases](https://github.com/interstellar8/sorena-office/releases)

- نسخه: v1.3 (versionCode 4) — حدود ۱٫۵ مگابایت
- اندروید ۸ به بالا (minSdk 26)، پکیج `com.sorena.office`
- کاملاً آفلاین، بدون مجوز اینترنت

## ✨ قابلیت‌ها | Features

- **PDF:** خواندن با زوم و اسکرول عمودی/افقی، ویرایش (قلم، هایلایت، شکل، متن، امضا، مهر، پاک‌کن) با Undo/Redo، ادغام و جدا کردن، فشرده‌سازی، تبدیل به عکس، واترمارک، اسکن با دوربین، مقایسه و تعمیر PDF
- **ترمیم فارسی:** متن فارسی درهم و برعکس PDF را سالم و راست‌چین می‌کند (حروف چسبان، ي/ک عربی، نیم‌فاصله)
- **Word / PowerPoint / Excel:** خواندن و ویرایش DOCX، نمایش و ویرایش PPTX، جدول XLSX قابل ویرایش
- **۱۵ فونت فارسی** (وزیرمتن، نسخ کتابی، نستعلیق، ساحل، شبنم و…) و تغییر فونت کل PDF
- **دستیار هوشمند آفلاین ✨:** چت با سند، خلاصه‌سازی، بازنویسی با لحن‌های مختلف، اصلاح نگارش، فلش‌کارت و تست، ترجمه آفلاین
- **ذخیره و اشتراک به همه پسوندها:** ‎.pdf ‎.docx ‎.pptx ‎.xlsx ‎.rtf ‎.txt ‎.html ‎.md ‎.csv ‎.png ‎.jpg
- تم سفید و دارک، اندازه دقیق صفحه‌ها برای انتقال به لپ‌تاپ، پیش‌فرض‌شدن در فایل‌منیجر

## 🛠 ساخت | Build

سورس کامل در `SorenaOffice-source.zip` است (بدون کلید امضا). هسته Rust در `rust-core/` (no_std، arm64، از طریق JNI) برای ترمیم متن فارسی، آمار و جستجو استفاده می‌شود و فال‌بک جاوا دارد. رابط کاربری جاوا بدون کتابخانه خارجی است و APK با `build-apk.sh` ساخته می‌شود.

## ⚠️ محدودیت‌ها | Limitations

- PDF رمزدار باز نمی‌شود و OCR برای PDF اسکنی وجود ندارد
- قالب‌های قدیمی باینری ‎.doc/.ppt/.xls پشتیبانی نمی‌شوند (فقط OOXML)
- ویرایش PDF به‌صورت حاشیه‌نویسی و ذخیره تخت‌شده است، نه ویرایش برداری متن اصلی
- دستیار هوشمند کاملاً آفلاین و روی دستگاه است (مدل ابری نیست)
