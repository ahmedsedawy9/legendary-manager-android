# LEGENDARY MANAGER 3D — Starter 0.1

## ما الذي يحتويه هذا الإصدار؟
- هيكل مشروع Unity 3D مبدئي.
- نواة تشغيل تنشئ بيانات مسيرة تجريبية.
- نماذج بيانات المدرب والنادي واللاعب.
- فريق تجريبي من 25 لاعباً.
- تشكيل 4-3-3 أولي.
- جدول دوري تجريبي من 4 أندية.
- حفظ محلي بصيغة JSON داخل Application.persistentDataPath.
- ملف إعداد أولي لـ GitHub Actions / GameCI للبناء على Android.

هذا **ليس إصداراً نهائياً** ولا يحتوي بعد على ملعب ثلاثي الأبعاد أو أنيميشن مباريات حية. هذه الحزمة هي أساس البرمجة الذي سنبني عليه داخل Unity Editor أو بيئة بناء Unity سحابية.

## مهم: كيف تفتح المشروع؟
1. أنشئ مشروع Unity جديداً باستخدام قالب **3D (URP)** من Unity Hub / Unity Editor.
2. اختر إصدار Unity 6 LTS واحداً وثبّته مع Android Build Support و Android SDK & NDK Tools و OpenJDK.
3. انسخ مجلد `Assets` من هذه الحزمة إلى مجلد مشروع Unity الجديد، ووافق على الدمج.
4. افتح المشروع في Unity وانتظر استيراد الملفات.
5. أنشئ Scene باسم `MainMenu` واحفظها في `Assets/Scenes/`.
6. أنشئ GameObject فارغاً باسم `GameBootstrap` وأضف إليه سكربت `GameBootstrap.cs`.
7. اضغط Play. ستظهر بيانات المسيرة التجريبية في Console.

## إعدادات Android
من Unity:
- File > Build Profiles (أو Build Settings حسب إصدار Unity)
- اختر Android ثم Switch Platform.
- Player Settings: Package Name = `com.legendarymanager.game`
- Scripting Backend = IL2CPP
- Target Architectures = ARM64
- فعّل Internet Access = Auto/Require حسب الحاجة؛ اللعبة مصممة لتعمل Offline ولا تحتاج اتصالاً أثناء اللعب.

## ملفات البناء السحابي
يوجد نموذج workflow في:
`.github/workflows/android-build.yml`

يتطلب مستودع GitHub وإعداد Unity license secrets. لحساب Unity Personal: شغّل workflow باسم `Request Unity Personal License Activation File` من تبويب Actions، نزّل ملف ALF الناتج، ارفعه إلى صفحة تفعيل Unity للحصول على ملف ULF، ثم أضف محتوى ULF في GitHub Actions Secret باسم `UNITY_LICENSE`، وأضف `UNITY_EMAIL` و`UNITY_PASSWORD` كـ Secrets. لا تضع كلمة مرور Unity أو ملف الترخيص داخل ملفات المشروع أو المحادثة. راجع تعليمات GameCI الرسمية قبل التنفيذ.

## حدود هذه الحزمة
- أسماء الأندية واللاعبين بيانات خيالية تجريبية.
- نظام الدوري الحالي نموذج أولي وليس كل الدوريات.
- نتيجة المباراة في هذه المرحلة محاكاة بياناتية وليست مباراة 3D حية.
- يجب فتح المشروع واختباره في Unity قبل اعتباره صالحاً للبناء.
