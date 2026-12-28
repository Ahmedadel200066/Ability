# Ability

تطبيق توصيل/رحلات (شبه أوبر): تطبيق موبايل بـ **Flutter** وباك إند بـ **FastAPI**. المشروع في مرحلة مبكرة: الشاشات والهيكل جاهزين، والباقي ربط الباك إند وOTP حقيقي.

## صور

صفحات الويب اللي في الريبو شغالة كملفات HTML مستقلة، ودي صور حقيقية منها في المتصفح:

| الصفحة | الصورة |
|---|---|
| تسجيل السواق (`driver-registration.html`) | ![تسجيل السواق](docs/screenshots/driver-registration.png) |
| أونبوردنج السواق (`driver-onboarding.html`) | ![أونبوردنج السواق](docs/screenshots/driver-onboarding.png) |
| طلبات السواق الواردة (`driver_incoming_request.html`) | ![طلبات السواق](docs/screenshots/driver_incoming_request.png) |
| البروفايل (`Profile.html`) | ![البروفايل](docs/screenshots/Profile.png) |

شاشات تطبيق الفلاتر نفسها لسه مفيش صور ليها: محتاجة تشغيل على جهاز أو محاكي (خطوات التشغيل تحت)،
وهتتضاف أول ما يتشغل.

## المكونات

| الفولدر/الملف | الوصف |
|---|---|
| `my_dirver_app/` | تطبيق الفلاتر (شاشات الراكب والتسجيل والمحفظة + خدمات mock للتجربة). التفاصيل في `my_dirver_app/README.md`. |
| `my_dirver_app/backend/` | باك إند FastAPI مبدئي (`main.py` + `database.py` + `models.py`، قاعدة SQLAlchemy). |
| `Elite_Backend/` | باك إند FastAPI مربوط بـ Supabase (تسجيل مستخدمين/سواقين، وحساب مسافات بالإحداثيات). |
| `driver-registration.html` | صفحة تسجيل سواق جديد. |
| `driver-onboarding.html` | أونبوردنج السواق (رفع مستندات/رخصة). |
| `driver_incoming_request.html` | شاشة الطلبات الواردة للسواق. |
| `Profile.html` | صفحة البروفايل. |

## الوضع الحالي

- جاهز: هيكل التطبيق، شاشات الراكب كاملة (طلب رحلة → بحث → تتبع → إنهاء → تقييم)، شاشات التسجيل وOTP والبروفايل، خدمات mock، وباك إندان مبدئيان.
- الباقي: ربط التطبيق بالباك إند الحقيقي، OTP حقيقي، استكمال الرحلات والدفع والإشعارات، وتوحيد الباك إندين.

## التشغيل

```bash
# التطبيق
cd my_dirver_app
flutter pub get
flutter run

# الباك إند
cd my_dirver_app/backend
pip install fastapi uvicorn sqlalchemy
uvicorn main:app --reload
```

## Support

[Support this project on Buy Me a Coffee](https://buymeacoffee.com/medoadel20y).
