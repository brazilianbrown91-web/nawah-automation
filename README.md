<div dir="rtl">

# نواة · نظام استقبال وتقييم طلبات المشاريع بـ n8n

موقع شركة تقنية (اسم وهمي للعرض) مربوط بأتمتة على **n8n**:
العميل يطلب مشروعه من الموقع، والطلب يتقيّم ويتصنّف تلقائياً ويوصل لفريق المبيعات حسب أولويته.

**🔗 الموقع:** https://brazilianbrown91-web.github.io/nawah-automation/

![الصفحة الرئيسية](docs/home.png)

---

## وش المشكلة اللي يحلها؟

| بدون أتمتة | مع النظام |
|---|---|
| طلبات العملاء توصل إيميل وتضيع بين الرسائل | كل طلب يُحفظ في قاعدة بيانات برقم خاص |
| فريق المبيعات ما يعرف مين يكلّم أول | تقييم تلقائي من 100 وتصنيف SQL / MQL / Nurture مع تصعيد فوري للعملاء المؤهلين |
| العميل ما يدري إن طلبه وصل | تأكيد فوري في الموقع وعلى الإيميل |
| المدير ما يعرف وش صار في الطلبات | تقرير يومي 9 الصبح بطلبات آخر 24 ساعة |

---

## طريقة العمل

```mermaid
flowchart LR
    subgraph الموقع
        A[index.html<br/>فورم اطلب مشروعك]
    end
    subgraph n8n
        C[Webhook<br/>project-request] --> D[Lead Scoring] --> E[(leads)]
        E --> F{تصنيف العميل}
        F -->|SQL 70+| G[تصعيد فوري لفريق المبيعات]
        F -->|MQL 45-69| H[إحالة لفريق المبيعات]
        F -->|Nurture| Q[حفظ للمتابعة]
        E --> I[تأكيد للعميل]
        R[كل يوم 9 الصبح] --> S[تقرير المدير]
    end
    A -- POST JSON --> C
```

---

## نظام استقبال وتقييم العملاء المحتملين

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

## التقنيات

- **n8n**: Webhook · Edit Fields · Switch · Data Table · Gmail · Aggregate · Schedule · Respond to Webhook
- **الموقع**: HTML و CSS و JavaScript بدون مكتبات، متجاوب مع الجوال، وعربي RTL
- **الاستضافة**: GitHub Pages

بدون نودات معقدة، وبدون كود برمجي داخل n8n. كل المنطق مبني بنودات أساسية وتعبيرات n8n.

---

## التشغيل على حسابك

1. في n8n: **Import from File** واستورد [`workflows/lead-management.json`](workflows/lead-management.json)
2. سوّ Data Table اسمه `leads`: `request_id, client_name, company, email, phone, project_type, budget, timeline, description, lead_score (number), lead_level, status, submitted_at (date)`
3. اربط حساب **Gmail**، وعبّ خانات الإيميل اللي مكتوب فيها placeholder
4. اضغط **Publish**
5. عدّل `WEBHOOK_URL` في `index.html` لرابط n8n حقك

---

## هيكل المشروع

```
├── index.html                     موقع الشركة + فورم طلب مشروع
├── workflows/
│   └── lead-management.json       نظام العملاء المحتملين
└── docs/                          صور العرض
```

<p align="center"><img src="docs/mobile.png" width="260" alt="الموقع على الجوال"></p>

---

> «نواة للحلول التقنية» شركة وهمية مسوّاة لعرض المشروع. الأسماء والبيانات في الصور تجريبية.

</div>

---

### English summary

**Nawah** is a demo tech-company website wired to an **n8n** lead-management automation: the "Request a project" form posts to an n8n webhook, which scores the lead out of 100 with transparent rules, qualifies it as SQL / MQL / Nurture, stores it in an n8n Data Table, escalates SQLs and refers MQLs to sales by email, confirms to the client, and sends a daily 9 AM digest to the sales manager.

Built only with core n8n nodes and no Code nodes. The site is vanilla HTML/CSS/JS hosted on GitHub Pages.
