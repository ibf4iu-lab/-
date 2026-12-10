# آسان عمرہ — Android App (APK)

یہ مکمل Android پروجیکٹ ہے۔ اسے APK میں بدلنے کے دو آسان طریقے ہیں:

## طریقہ ۱ — GitHub (مفت، کمپیوٹر پر کچھ انسٹال کرنے کی ضرورت نہیں)
1. github.com پر مفت اکاؤنٹ بنائیں → **New repository** → نام مثلاً `aasaan-umrah` → **Create**.
2. **uploading an existing file** پر کلک کریں اور اس فولڈر (AasaanUmrah) کی **ساری چیزیں** کھینچ کر ڈال دیں → **Commit changes**.
3. اوپر **Actions** ٹیب کھولیں — «Build APK» خودبخود چلے گا (تقریباً ۳–۵ منٹ)۔
4. مکمل ہونے پر اسی رن کو کھولیں، نیچے **Artifacts** میں `Aasaan-Umrah-APK` ڈاؤن لوڈ کریں، zip کھولیں → `Aasaan-Umrah.apk`۔

> اگر Actions میں کچھ نظر نہ آئے (چھپا ہوا `.github` فولڈر اپ لوڈ نہ ہوا ہو):
> Actions → **set up a workflow yourself** → فائل `.github/workflows/build-apk.yml` کا متن وہاں پیسٹ کر کے **Commit** کریں۔

## طریقہ ۲ — Android Studio
Android Studio میں **Open** → یہ فولڈر منتخب کریں → **Build → Build APK(s)**۔
APK یہاں ملے گی: `app/build/outputs/apk/`

## فون پر انسٹال کرنا
APK فون پر بھیجیں (WhatsApp/USB/Drive) → کھولیں → «نامعلوم ذرائع سے انسٹال» کی اجازت دیں → **Install**۔
ایپ مکمل طور پر آف لائن چلتی ہے — بیان کی آواز، متن اور تمام مواد ایپ کے اندر ہے۔

---
Technical: plain Java WebView app (no extra libraries), minSdk 24 (Android 7+), targetSdk 35.
Content: `app/src/main/assets/index.html` + `lecture.m4a`. The release APK is signed with the
standard debug key so it installs directly; use your own key before publishing on Google Play.
