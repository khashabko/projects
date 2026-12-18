# مشاريع هاجر — الفهرس

آخر تحديث: 19 ديسمبر 2026

كل مشروع في ريبو خاص بيه، لأن النشر على السيرفر متعتمد على الريبو والفرع بالظبط. الريبو ده فهرس: بيقول كل مشروع فين، بيتبني من أنهي فرع، وبينشر فين.

| المشروع | الريبو | الفرع المنشور | الموقع اللايف | الاستضافة | التقنية |
|---|---|---|---|---|---|
| خشبكو | khashabko/khashabko | django-rebuild | khashabko-web.onrender.com | Render: خدمة Static + خدمة Docker | Django + DRF، React + Vite + Tailwind، Postgres |
| رابطة (منشار) | khashabko/rabita | main | monshar.onrender.com | Render: Docker | Django 5.2، Postgres، صفحات من السيرفر، عربي RTL |
| سكولنا | khashabko/schoolna | main | schoolna-web.onrender.com و schoolna-api.onrender.com | Render: Static + Python | Flutter (أندرويد/iOS/ويب) + API بايثون، Postgres |
| فرصة | hagarshalaan/getforsa | main | getforsa.net | VPS، النشر بـ GitHub Actions | Django، TypeScript، Postgres، Docker Compose |
| أصل ووجهة | hagarshalaan/frontend + hagarshalaan/indlinkbackend | main | aslwijhah.com | GitHub Actions تبني صورة Docker | React + Vite، Django |
| منهج | hagarshalaan/manhaj | main | مش لاقي له نشر | — | Next.js 16، NestJS، Prisma، Postgres |

## خشبكو
- إيه: منصة بيعمل فيها صاحب الورشة أو المصنع أو معرض الخشب صفحته، ويدير محتواها من لوحة تحكم.
- التقنية: Django + DRF تحت /api/v1، واجهة React + Vite + Tailwind، قاعدة Postgres.
- التشغيل: راجع README جوه الريبو، وفيه docker-compose.dev.yml للتشغيل المحلي.
- النشر: خدمتين على Render، khashabko-web (Static) و khashabko-api (Docker)، الاتنين بيبنوا من فرع django-rebuild.

## رابطة (منشار)
- إيه: دليل الشركات والورش اللي بتشتغل في الخشب في مصر، ومجتمع حواليهم: مقالات بتعليقات وتايم لاين.
- التقنية: Django 5.2، Postgres، صفحات من السيرفر، عربي أولًا.
- النشر: خدمة monshar على Render (Docker) من فرع main.
- ملاحظة: فيه ريبو قديم مكرر اسمه khashabko/monshar، الشغل الحالي كله في rabita.

## سكولنا
- إيه: متابعة الواجبات والطلاب للمدارس الخاصة، تلات أدوار: مدرس وطالب وولي أمر.
- التقنية: تطبيق Flutter (أندرويد، iOS، ويب) + API بايثون في مجلد api.
- النشر: schoolna-web (Static) و schoolna-api (Python) على Render، الاتنين من فرع main.

## فرصة
- إيه: سوق لبيع وشراء الاشتراكات (جيم وكورسات) وعروض الشركاء.
- التقنية: Django + TypeScript + Postgres، Docker Compose.
- النشر: GitHub Actions باسم Auto Deploy to VPS على كل push لفرع main.

## أصل ووجهة
- إيه: بوابة الصناعة السعودية: دليل المصانع وسجلاتها.
- التقنية: React + Vite للواجهة، Django للباك إند، على ريبوهين منفصلين.
- النشر: GitHub Actions تبني صورة Docker وترفعها على ghcr، وبعدها webhook للنشر. الدومين aslwijhah.com.

## منهج
- إيه: منصة تعليمية مبنية على المناهج.
- التقنية: monorepo فيه Next.js 16 للويب، وNestJS + Prisma + Postgres للـAPI.
- الحالة: مش لاقي له سيرفر منشور لحد دلوقتي.

## أدلة العمل

دليل عمل لكل دور في مجلد `guides/`. النص منقول زي ما هو، من غير تلخيص ولا تعديل.

| الدور | الملف |
|---|---|
| HR (شيماء) | [hr.md](guides/hr.md) |
| الأعمال (مصطفى) | [business.md](guides/business.md) |
| الأفكار والتحسين (فرح) | [ideas-and-improvement.md](guides/ideas-and-improvement.md) |
| التسويق وSEO (مي) | [marketing-seo.md](guides/marketing-seo.md) |
| العمليات (إسلام) | [operations.md](guides/operations.md) |
| جامع بيانات (آلاء) | [data-collector.md](guides/data-collector.md) |
| جرافيك ديزاينر (هبة) | [graphic-designer.md](guides/graphic-designer.md) |
| حاكم الحالات (رنا) | [case-governor.md](guides/case-governor.md) |
| دراسة السوق والجدوى (يوسف) | [market-and-feasibility.md](guides/market-and-feasibility.md) |
| سكرام ماستر (سلمى) | [scrum-master.md](guides/scrum-master.md) |
| كاتب التقارير (دينا) | [report-writer.md](guides/report-writer.md) |
| كاتب التوثيق (أمنية) | [documentation-writer.md](guides/documentation-writer.md) |
| مبرمج ذكاء اصطناعي (باسم) | [ai-engineer.md](guides/ai-engineer.md) |
| محلل أعمال (كريم) | [business-analyst.md](guides/business-analyst.md) |
| مختبر اختبار اختراق (خالد) | [penetration-tester.md](guides/penetration-tester.md) |
| مدخل بيانات (زياد) | [data-entry.md](guides/data-entry.md) |
| مدير أعمال (شريف) | [business-manager.md](guides/business-manager.md) |
| مدير المنتج (مريم) | [product-manager.md](guides/product-manager.md) |
| مراجع التعليمات (حسام) | [instructions-reviewer.md](guides/instructions-reviewer.md) |
| مصمم UI (نور) | [ui-designer.md](guides/ui-designer.md) |
| مصمم UX (أمير) | [ux-designer.md](guides/ux-designer.md) |
| مطور Full Stack (عمر) | [full-stack-developer.md](guides/full-stack-developer.md) |
| منفّذ الاختبار (طارق) | [qa-executor.md](guides/qa-executor.md) |
| كاتب حالات الاختبار (ياسمين) | [test-design.md](guides/test-design.md) |
| موظف بيانات بالذكاء الاصطناعي (سامي) | [ai-data-officer.md](guides/ai-data-officer.md) |

## ريبوهات قديمة، مش جزء من الشغل الحالي
woodgalleryweb، dalilOnline، lms، freelms، lms-platform، 4jawalywhatsapp، ColorGame، mizdah، donority-flutter، FlagCodePicker، composeCountryPicker، assesment_inv.

## قاعدة واحدة
مفيش أي مفتاح أو باسورد في أي ريبو. ملفات .env متجاهلة في .gitignore، واللي موجود بس ملفات .env.example بقيم وهمية.
