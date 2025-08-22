# 📝 CHANGELOG

## \[0.1.0] - بدء المشروع

* إنشاء بيئة افتراضية ومشروع Django وهيكل أولي.

---

## \[0.2.0] - إعداد اللغة والـ Templates و Static

* تعديل ملف **`settings.py`**:

  * تغيير اللغة الافتراضية إلى `ar` وضبط التوقيت على `Africa/Cairo`.
  * ضبط مسار القوالب: `DIRS = [BASE_DIR / "templates"]`.
  * إضافة إعدادات static/media (`STATIC_URL`, `STATICFILES_DIRS`, `MEDIA_URL`, `MEDIA_ROOT`).
  * التأكد من وجود `django.template.context_processors.request` ضمن الـ context processors.
* إنشاء مجلد `templates` وإضافة ملف `base.html` كقالب رئيسي.
* إنشاء ملف `home.html` لعرض الصفحة الرئيسية.
* تعديل ملف `urls.py` داخل `config` لعرض الصفحة الرئيسية.
* إنشاء دالة `home` في ملف `views.py` وربطها بـ `home.html`.
* حل مشكلة `TemplateDoesNotExist` عن طريق تثبيت مسار القوالب بشكل صحيح.
* حل مشكلة `Invalid block tag: 'static'` بإضافة `{% load static %}` في أول سطر من `base.html`.
* اختبار السيرفر وظهور الصفحة الرئيسية بدون مشاكل 🎉.

