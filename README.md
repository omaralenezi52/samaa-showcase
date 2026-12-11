# 🏙️ سماء العقارية · Samaa Real Estate

> منصة عقارية (PropTech) لتأجير الوحدات السكنية، مربوطة بالخدمات الحكومية: الدخول عبر **نفاذ الوطني** وتوثيق الصكوك عبر **علم**، ومعها جلسات جوال آمنة لـ 30 يومًا وصلاحيات ديناميكية وعزل كامل بين المكاتب.

> 🔒 **الكود المصدري خاص.** هذا المستودع يشرح المشروع تقنيًا فقط.

---

## 📌 نظرة عامة

سماء تخدم ثلاث فئات: **المكاتب العقارية** اللي تنشر الوحدات، و**الوسطاء** اللي يديرونها، و**المستأجرين** اللي يبحثون ويحجزون ويوقعون. والرحلة كاملة على المنصة:

```
توثيق المكتب (رخصة فال) → إضافة العقار → التحقق من الصك عبر علم → النشر
        → بحث المستأجر → حجز معاينة → عقد إلكتروني
```

الباك إند مبني على معمارية **PropTech Blueprint**: طبقات واضحة، وتكاملات حكومية معزولة خلف واجهات قابلة للتبديل، ومبادئ أمان مؤسسية من أول سطر.

---

## 🏗️ المعمارية

```
backend/
├── config/settings/       base · dev · production (إعدادات منفصلة لكل بيئة)
├── core/
│   ├── authentication/    tokens.py: جلسات الجوال (Dual-Token + Rotation)
│   ├── permissions/       rbac.py: صلاحيات ديناميكية + عزل المكاتب
│   ├── middleware/        audit_log.py · request_id.py
│   └── exceptions.py      معالج أخطاء موحّد برسائل عربية
└── apps/
    ├── accounts/          المستخدمون، المكاتب، الأدوار، خدمة دخول نفاذ
    ├── properties/        العقارات + خدمة التوثيق والنشر
    ├── deals/             الحجوزات + العقود الإلكترونية
    └── integrations/
        ├── base.py        مفتاح Mock/Live + قاطع الدائرة
        ├── nafath/        نفاذ الوطني
        └── elm/           علم (التحقق من الصكوك)
```

**نمط Service Layer:** منطق الأعمال في ملفات `services.py`، والـ Views رفيعة لا تتجاوز استقبال الطلب واستدعاء الخدمة. هذا يسهّل الاختبار، ويمنع تكرار المنطق بين الـ API ولوحة التحكم.

---

## 🔐 1) الدخول عبر نفاذ الوطني

**التدفق** (`NafathAuthService` و`NafathLoginService`):

```
1. POST /auth/nafath/initiate/  {national_id}
      → trans_id + رقم عشوائي يظهر للمستخدم
2. المستخدم يفتح تطبيق نفاذ ويختار نفس الرقم
3. POST /auth/nafath/status/  {trans_id, device_id}
      → WAITING | APPROVED | REJECTED | EXPIRED
4. عند APPROVED: يُنشأ المستخدم أو يُطابق من بيانات الهوية
      → تصدر جلسة 30 يومًا
```

حالة كل معاملة تُحفظ في الكاش بمفتاح مشتق من `trans_id`، فلا تحتاج جدولًا مؤقتًا في القاعدة.

---

## 🔑 2) جلسات الجوال الآمنة: `core/authentication/tokens.py`

المستخدم ما يبي يسجل دخول كل يوم، لكن التوكن الطويل خطر إذا انسرق. الحل: **Dual-Token with Rotation + Reuse Detection**:

| العنصر | التفاصيل |
|---|---|
| **Access Token** | قصير الأجل (15 دقيقة) لطلبات الـ API |
| **Refresh Token** | طويل الأجل (30 يومًا)، يُخزّن في Secure KeyStore بالجوال |
| **عائلة الجلسة** | كل سلسلة توكنات مربوطة بـ `family_id` وتاريخ انتهاء **ثابت**، فالتدوير ما يمدد الجلسة للأبد |
| **التدوير** | عند كل تجديد يُبطل التوكن القديم فورًا، ويُصدر بديل بنفس المدة **المتبقية** |
| **كشف إعادة الاستخدام** | إذا استُخدم Refresh Token قديم سبق تدويره، فهذا دليل سرقة، و**تُبطل العائلة كاملة** فورًا (`revoke_family`) |
| **ربط الجهاز** | كل جلسة مربوطة بـ `device_id` |

---

## 🏠 3) التحقق من الصك والنشر: `properties/services.py` + `integrations/elm/`

**القاعدة:** ما في عقار يُنشر بدون صك موثّق.

```
PropertyPublishService.verify_deed(property, national_id)
   → ElmDeedVerificationService.verify_deed_ownership(national_id, deed_number)
        → تحقق مطابقة الصك لهوية المالك
        → تسجيل إلزامي في سجل التدقيق (كل عملية، نجحت أو فشلت)
   → property.deed_verified = True
PropertyPublishService.publish(property)  ← يرفض إذا الصك غير موثّق
```

نموذج العقار: النوع (شقة، فيلا، استوديو...)، الحالة، المدينة، الحي، الإحداثيات، السعر الشهري. الإحداثيات حاليًا حقلين رقميين ليشتغل التطوير على SQLite، والتصميم جاهز للترقية إلى `PointField` مع **PostGIS** للبحث المكاني في الإنتاج.

---

## 🔌 4) طبقة التكاملات الحكومية: `integrations/base.py`

### مفتاح Mock/Live
`INTEGRATIONS_MODE=mock | live`. في وضع Mock تشتغل محاكاة واقعية قابلة للتنبؤ بدون أي مفاتيح، فيتطور الفرونت ويُختبر بالكامل. والتحويل للإنتاج يتم بمتغير بيئة واحد، **بدون أي تغيير في الكود**.

### قاطع الدائرة (Circuit Breaker)
الخدمات الحكومية ممكن تتعطل، وبدون حماية كل طلب ينتظر حتى انتهاء المهلة ويخنق السيرفر:

```
CLOSED ──(5 فشل متتالي)──► OPEN ──(30 ثانية)──► HALF-OPEN ──(نجاح)──► CLOSED
                          (رفض فوري بدون اتصال)
```

---

## 🛡️ 5) الصلاحيات والأمان

### RBAC ديناميكي: `core/permissions/rbac.py`
- **الأدوار تُنشأ من لوحة التحكم** وليست ثابتة في الكود، وكل دور يحمل صلاحيات دقيقة مثل `properties.publish` و`deals.contracts.create`.
- استخدامها في الـ View: `permission_classes = [HasPermission.require("properties.publish")]`
- **عزل المكاتب (Tenant Isolation):** `IsSameOfficeOrAdmin` يمنع أي مكتب من الوصول لعقارات مكتب ثاني، حتى لو عرف المعرّف.

### الحماية من التخمين (IDOR/BOLA)
كل الكيانات الحساسة تستخدم **UUIDv4** كمفتاح أساسي بدل الأرقام المتسلسلة.

### سجل التدقيق: `core/middleware/audit_log.py`
يلتقط **تلقائيًا** كل طلب كتابة (POST/PUT/PATCH/DELETE) على الـ API، مع بصمة زمنية ومعرّف المنفّذ وعنوان IP ومعرّف العملية.

### تتبع الطلبات: `request_id.py`
كل طلب ياخذ معرّفًا فريدًا يظهر في السجلات والاستجابة، فتتبع المشكلة يصير سهلًا.

### أخطاء موحّدة
`samaa_exception_handler` يرجع كل الأخطاء بصيغة موحدة ورسائل عربية واضحة.

---

## 📑 6) الصفقات: `deals/`
- **الحجز (`Booking`):** طلب معاينة بموعد، ويمر بحالات (مطلوب، مؤكد، ...).
- **العقد الإلكتروني (`Contract`):** مرتبط بالحجز بعلاقة واحد لواحد، وفيه تاريخ البداية والنهاية والقيمة الشهرية وحالة العقد.

---

## 📡 أهم نقاط الـ API (v1)

| المسار | الوصف |
|---|---|
| `POST /auth/nafath/initiate/` | بدء دخول نفاذ |
| `POST /auth/nafath/status/` | فحص الموافقة + إصدار الجلسة |
| `POST /auth/refresh/` | تدوير الجلسة مع كشف إعادة الاستخدام |
| `POST /auth/logout/` | إبطال العائلة |
| `GET /auth/me/` | المستخدم الحالي |
| `GET /properties/public/` | العقارات المنشورة (عام) |
| `GET/POST /properties/manage/` | إدارة عقارات المكتب |
| `POST /properties/manage/{id}/verify_deed/` | التحقق من الصك |
| `POST /properties/manage/{id}/publish/` | النشر |
| `GET/POST /deals/bookings/` | الحجوزات |
| `GET/POST /deals/contracts/` | العقود |

---

## 🛠️ التقنيات

| الطبقة | التقنيات |
|---|---|
| Backend | Python · Django · Django REST Framework |
| Auth | نفاذ الوطني · JWT (Dual-Token + Rotation) |
| Integrations | نفاذ · علم/واثق · Circuit Breaker |
| Database | PostgreSQL (+ PostGIS للإنتاج) · SQLite للتطوير |
| Security | UUIDv4 · Dynamic RBAC · Tenant Isolation · Audit Log · Request ID |
| Frontend | HTML · CSS · JavaScript (صفحة هبوط بالعربي) |

---

## 🇬🇧 English Summary

**Samaa** is a Saudi PropTech rental platform covering the full journey for offices, brokers and tenants: deed verification → publishing → booking → e-contract.

**Government integrations:** Nafath national SSO for login, and Elm deed-ownership verification. No property can be published without a verified deed. Each integration sits behind a mock/live switch flipped by one environment variable, and a circuit breaker opens after 5 failures with a 30 s reset.

**Mobile sessions:** dual tokens (15-minute access, 30-day refresh) grouped in families with a fixed absolute expiry. Rotation invalidates the old token and keeps the remaining lifetime. Reusing a rotated refresh token revokes the whole family, and every session is bound to its device.

**Security:** UUIDv4 keys against IDOR/BOLA, dynamic database-driven RBAC with fine-grained permission codes, office-level tenant isolation, automatic audit logging of every write, request-ID tracing, and unified Arabic error responses.

**Architecture:** a service layer with thin views, plus split settings for base, dev and production.

**Stack:** Django · DRF · JWT · Nafath · Elm · PostgreSQL/PostGIS

---

👤 **Omar Alenezi** · [@omaralenezi52](https://github.com/omaralenezi52)
🔒 Source code is private. Contact me for a demo or code access.
