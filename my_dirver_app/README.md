# my_driver_app

تطبيق الفلاتر بتاع Ability (توصيل/رحلات).

## الهيكل

| الفولدر | المحتوى |
|---|---|
| `lib/main.dart` | نقطة دخول التطبيق. |
| `lib/screens/rider/` | شاشات الراكب: طلب رحلة، البحث عن سواق، السواق في الطريق، نهاية الرحلة، المحفظة، الرئيسية. |
| `lib/screens/` | الشاشات المشتركة: تسجيل دخول، OTP، إنشاء حساب، بروفايل، إعداد بروفايل. |
| `lib/features/ride/` | أوفيرلاي طلب الرحلة وشاشة الملاحة. |
| `lib/model/` | الموديلات: user، trip request، rating. |
| `lib/services/` + `lib/presentation/services/` | خدمات الـ API والـ auth provider. |
| `lib/data/repositories/` + `lib/presentation/repositories/` | مستودعات البيانات (auth، rating). |
| `lib/mock/` | قاعدة بيانات وخدمات وهمية للتجربة من غير سيرفر. |
| `lib/widgets/` + `lib/presentation/widgets/` | ودجتس مشتركة (رفع مستندات). |

## التشغيل

```bash
flutter pub get
flutter run
```

الباك إند في `backend/` (FastAPI): `uvicorn main:app --reload`.
