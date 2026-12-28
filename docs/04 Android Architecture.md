---
cssclasses: [rtl]
tags: [lets-collaborate, architecture, android]
project: Lets Collaborate
status: approved
created: 2026-12-27
---

# 🏗️ معمارية تطبيق Android

> [!info] الغرض
> كيف يُبنى التطبيق وبأي مكتبات. القرارات نفسها في [[01 Decisions]] من D-104 إلى D-111.

## تدفق البيانات (D-104)

```
Compose ← ViewModel ← Repository ← Room ⇄ المزامنة ⇄ Firestore
```

- **القراءة:** الشاشة تراقب Room فقط، ولا تنتظر الشبكة.
- **الكتابة:** يُحفظ التغيير وسجله في جدول **العمليات المعلّقة** في معاملة واحدة، ثم يرسله WorkManager بترتيب حدوثه.
- **الاستقبال:** تُكتب التغييرات القادمة من Firestore في Room، فتتحدث الشاشة وحدها.
- **التعارض:** حسب D-90 وD-97.

## الوحدات (D-105)

| الوحدة | المحتوى | تعتمد على |
|---|---|---|
| `:domain` | Kotlin خالص: النماذج وقواعد التكرار والسلاسل والصلاحيات وواجهات الـ Repository | لا شيء |
| `:data` | Room وFirestore والمزامنة ورفع الملفات | `:domain` |
| `:app` | الشاشات والتنقل والإشعارات وإعداد Hilt، مع مجلد لكل ميزة | `:domain` و`:data` |

## المكتبات

> [!note] الإصدارات
> آخر إصدار مستقر بتاريخ 2026-12-24. تُراجع عند إنشاء المشروع.

| الغرض | المكتبة | الإصدار |
|---|---|---|
| الواجهة | Compose BOM + Material 3 | 2026.12.00 |
| التنقل | Navigation 3 | 1.2.2 |
| حقن الاعتماديات | Hilt | 2.61 |
| قاعدة البيانات | Room 3 (D-107) | 3.0.3 |
| الإعدادات | DataStore | 1.3.0 |
| المهام الخلفية | WorkManager | 2.12.0 |
| الخادم | Firebase BOM: Auth وFirestore وFCM وCrashlytics وApp Check | 35.3.0 |
| الدخول بحساب Google | Credential Manager | 1.6.0 |
| الاتصال بـ Edge Functions | Retrofit + kotlinx.serialization | يُحدد لاحقًا · 1.13.0 |
| الصور | Coil | 3.7.0 |
| تشغيل الصوت | Media3 | 1.11.2 |
| الرسائل الطويلة | Paging | 3.5.3 |
| إنشاء QR ومسحه | ZXing + Google Code Scanner | 3.6.0 · 16.1.0 |
| الاختبار | JUnit وTurbine وFirebase Emulator | Turbine 1.2.1 |

**من النظام دون مكتبة:** `AlarmManager` للتذكير، و`MediaRecorder` لتسجيل الصوت، و`HijrahDate` للتاريخ الهجري.

## الملفات (D-108)

1. يطلب التطبيق من Edge Function رابطًا للرفع أو التنزيل، ومعه رمز دخول Firebase.
2. تتحقق الدالة من الرمز ومن الصلاحية في Firestore.
3. تعيد رابطًا مؤقتًا، فيرفع التطبيق الملف أو ينزّله مباشرة من Supabase Storage.

**السبب:** قواعد Supabase Storage لا تستطيع قراءة أعضاء المجموعة من Firestore.

## التذكيرات (D-109)

- مع إذن المنبه الدقيق: يصل التذكير في وقته.
- دون الإذن: يصل، وقد يتأخر قليلًا.
- تُعاد جدولة التذكيرات بعد إعادة تشغيل الجهاز أو تغيّر الوقت أو المنطقة الزمنية.

---
← [[03 Open Questions]] · [[Projects/Lets Collaborate/00 Start Here|البداية]] · [[05 Data Model]] →
