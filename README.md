<div dir="rtl">

# نواة · موقع شركة تقنية مؤتمت بالكامل بـ n8n

موقع شركة تقنية (اسم وهمي للعرض) مربوط بنظامين أتمتة على **n8n**:
العملاء يطلبون مشاريعهم من الموقع ويتقيّمون تلقائياً، والموارد البشرية تسجّل الموظف الجديد وتتجهّز كل خطوات استقباله بدون تدخل يدوي.

**🔗 الموقع:** https://brazilianbrown91-web.github.io/nawah-automation/

![الصفحة الرئيسية](docs/home.png)

---

## وش المشكلة اللي يحلها؟

| بدون أتمتة | مع النظام |
|---|---|
| طلبات العملاء توصل إيميل وتضيع بين الرسائل | كل طلب يُحفظ في قاعدة بيانات برقم خاص |
| فريق المبيعات ما يعرف مين يكلّم أول | تقييم تلقائي من 100 وتصنيف SQL / MQL / Nurture مع تصعيد فوري للعملاء المؤهلين |
| العميل ما يدري إن طلبه وصل | تأكيد فوري في الموقع وعلى الإيميل |
| تجهيز الموظف الجديد يعتمد على ذاكرة HR | قائمة تجهيز تلقائية لفريق IT بزر تأكيد |
| المدير ينسى يتابع الموظف الجديد | تذكير تلقائي بجلسة متابعة بعد أول أسبوع |

---

## طريقة العمل

```mermaid
flowchart LR
    subgraph الموقع
        A[index.html<br/>فورم اطلب مشروعك]
        B[hr.html ← hr-setup.html<br/>بوابة الموظفين]
    end
    subgraph n8n
        C[Webhook<br/>project-request] --> D[Lead Scoring] --> E[(leads)]
        E --> F{تصنيف العميل}
        F -->|SQL 70+| G[تصعيد فوري لفريق المبيعات]
        F -->|MQL 45-69| H[إحالة لفريق المبيعات]
        F -->|Nurture| Q[حفظ للمتابعة]
        E --> I[تأكيد للعميل]
        J[Webhook<br/>new-employee] --> K{رمز HR}
        K -->|صحيح| L[(onboarding)] --> M[ترحيب + إشعار المدير]
        M --> N[قائمة IT بانتظار التأكيد] --> O[انتظار أسبوع] --> P[تذكير المتابعة]
    end
    A -- POST JSON --> C
    B -- POST JSON --> J
```

---

## 1) نظام استقبال وتقييم العملاء المحتملين

**الملف:** [`workflows/lead-management.json`](workflows/lead-management.json) · **الصفحة:** [`index.html`](index.html)

1. العميل يعبّي فورم «اطلب مشروعك» في الموقع
2. الطلب يوصل n8n عبر **Webhook** وتنظَّف بياناته
3. يُحسب **تقييم العميل من 100** بقواعد واضحة
4. يُحفظ في جدول `leads`
5. يُصنَّف العميل (Lead Qualification) ويتوجّه حسب تصنيفه (الجدول تحت)
6. العميل يستلم تأكيد على إيميله، والموقع يعرض له رقم طلبه
7. **كل يوم 9 الصبح** يوصل مدير المبيعات تقرير بطلبات آخر 24 ساعة: العدد حسب كل تصنيف، وجدول مرتب بالتقييم

### قواعد التقييم (Lead Scoring)

| المعيار | النقاط |
|---|---|
| الميزانية | أكثر من 150 ألف = 40 · 50-150 ألف = 35 · 10-50 ألف = 25 · غير محددة = 15 · أقل من 10 آلاف = 10 |
| موعد البدء | فوراً = 30 · خلال شهر = 25 · خلال 3 أشهر = 15 · يستكشف = 5 |
| وضوح الوصف | 150+ حرف = 20 · 60+ حرف = 12 · أقل = 5 |
| جهة رسمية | كتب اسم شركة = 10 |

### تصنيف العميل (Lead Qualification)

| التقييم | التصنيف | الإجراء |
|---|---|---|
| 70 وفوق | **مؤهّل للمبيعات (SQL)** | تصعيد فوري لفريق المبيعات، والتواصل خلال ساعة |
| 45 إلى 69 | **مؤهّل تسويقياً (MQL)** | إحالة لفريق المبيعات، والتواصل خلال يوم عمل |
| أقل من 45 | **قيد الرعاية (Nurture)** | يُحفظ في قاعدة العملاء للمتابعة لاحقاً |

---

## 2) نظام تجهيز الموظفين الجدد (Onboarding)

**الملف:** [`workflows/employee-onboarding.json`](workflows/employee-onboarding.json) · **الصفحات:** [`hr.html`](hr.html) ← [`hr-setup.html`](hr-setup.html)

بوابة التسجيل خطوتين، كل خطوة صفحة مستقلة:

| الخطوة 1: بيانات الموظف | الخطوة 2: المباشرة والتجهيز |
|---|---|
| ![بيانات الموظف](docs/hr-step1.png) | ![المباشرة والتجهيز](docs/hr-step2.png) |

1. موظف HR يعبّي بيانات الموظف في `hr.html` (الاسم، الإيميل، المسمى، القسم)، وتنتقل للخطوة الثانية
2. في `hr-setup.html` يشوف ملخص الخطوة الأولى، ويحدد تاريخ المباشرة والجهاز وإيميل المدير، ويكتب رمز HR، وبعدها يرسل الطلب كامل لـ n8n
3. n8n يتحقق من الرمز، ويرد على البوابة فوراً
4. يُحفظ الموظف في جدول `onboarding`
5. **رسالة ترحيب** للموظف بتفاصيل يومه الأول
6. **إشعار للمدير المباشر** بالمطلوب منه قبل المباشرة
7. **قائمة تجهيز لفريق IT** (جهاز، إيميل، صلاحيات، VPN) فيها زر «تم التجهيز»، والنظام ينتظر الضغطة
8. بعد التأكيد تتحدّث الحالة ويتبلّغ المدير إن كل شي جاهز
9. **بعد أسبوع من المباشرة** يوصل المدير تذكير بجلسة متابعة 1:1

---

## التقنيات

- **n8n**: Webhook · Edit Fields · Switch · If · Data Table · Gmail (إرسال وانتظار موافقة) · Wait · Aggregate · Schedule · Respond to Webhook
- **الموقع**: HTML و CSS و JavaScript بدون مكتبات، متجاوب مع الجوال، وعربي RTL
- **الاستضافة**: GitHub Pages

بدون نودات معقدة، وبدون كود برمجي داخل n8n. كل المنطق مبني بنودات أساسية وتعبيرات n8n.

---

## التشغيل على حسابك

1. في n8n: **Import from File** واستورد الملفين اللي في `workflows/`
2. سوّ جدولين Data Table:
   - `leads`: `request_id, client_name, company, email, phone, project_type, budget, timeline, description, lead_score (number), lead_level, status, submitted_at (date)`
   - `onboarding`: `employee_id, employee_name, employee_email, job_title, department, start_date (date), manager_email, device, status, created_at (date)`
3. اربط حساب **Gmail**، وعبّ خانات الإيميل اللي مكتوب فيها placeholder
4. غيّر `YOUR_HR_CODE` في نود «التحقق من رمز HR» إلى رمز خاص فيك
5. اضغط **Publish** على الـ workflowين
6. عدّل `WEBHOOK_URL` في `index.html` و `hr-setup.html` لروابط n8n حقك

---

## هيكل المشروع

```
├── index.html                     موقع الشركة + فورم طلب مشروع
├── hr.html                        بوابة HR - الخطوة 1: بيانات الموظف
├── hr-setup.html                  بوابة HR - الخطوة 2: المباشرة والتجهيز
├── assets/hr.css                  تنسيق مشترك لصفحات البوابة
├── workflows/
│   ├── lead-management.json       نظام العملاء المحتملين
│   └── employee-onboarding.json   نظام تجهيز الموظفين
└── docs/                          صور العرض
```

<p align="center"><img src="docs/mobile.png" width="260" alt="الموقع على الجوال"></p>

---

> «نواة للحلول التقنية» شركة وهمية مسوّاة لعرض المشروع. الأسماء والبيانات في الصور تجريبية.

</div>

---

### English summary

**Nawah** is a demo tech-company website wired to two **n8n** automations:

- **Lead management**: the "Request a project" form posts to an n8n webhook, which scores the lead out of 100 with transparent rules, qualifies it as SQL / MQL / Nurture, stores it in an n8n Data Table, escalates SQLs and refers MQLs to sales by email, confirms to the client, and sends a daily 9 AM digest to the sales manager.
- **Employee onboarding**: a code-protected HR portal posts a new hire. n8n welcomes the employee, briefs the manager, emails IT a provisioning checklist with an approval button (send-and-wait), then reminds the manager about a 1:1 after the first week.

Built only with core n8n nodes and no Code nodes. The site is vanilla HTML/CSS/JS hosted on GitHub Pages.
