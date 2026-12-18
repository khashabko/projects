# مشاريع هاجر — الفهرس

آخر تحديث: 19 ديسمبر 2026

كل مشروع في ريبو خاص بيه، لأن النشر على السيرفر متعتمد على الريبو والفرع بالظبط. الريبو ده فهرس: بيقول كل مشروع فين، بيتبني من أنهي فرع، وبينشر فين.

| المشروع | الريبو | الفرع المنشور | الموقع اللايف | الاستضافة | التقنية |
|---|---|---|---|---|---|
| خشبكو | khashabko/khashabko | django-rebuild | khashabko-web.onrender.com | Render: خدمة Static + خدمة Docker | Django + DRF، React + Vite + Tailwind، Postgres |
| رابطة (منشار) | khashabko/rabita | main | monshar.onrender.com | Render: Docker | Django 5.2، Postgres، صفحات من السيرفر، عربي RTL |
| سكولنا | khashabko/schoolna | main | schoolna-web.onrender.com و schoolna-api.onrender.com | Render: Static + Python | Flutter (أندرويد/iOS/ويب) + API بايثون، Postgres |
| فرصة | hagarshalaan/getforsa | main | getforsa.net | VPS عند Hostinger، النشر بـ GitHub Actions | Django، TypeScript، Postgres، Docker Compose |
| أصل ووجهة | hagarshalaan/frontend + hagarshalaan/indlinkbackend | main | aslwijhah.com | GitHub Actions تبني صورة Docker | React + Vite، Django |
| منهج | hagarshalaan/manhaj | main | مش لاقي له نشر | — | Next.js 16، NestJS، Prisma، Postgres |

## خشبكو
- إيه: منصة بيعمل فيها صاحب الورشة أو المصنع أو معرض الخشب صفحته، ويدير محتواها من لوحة تحكم.
- التقنية: Django + DRF تحت /api/v1، واجهة React + Vite + Tailwind، قاعدة Postgres.
- التشغيل: راجع README جوه الريبو، وفيه docker-compose.dev.yml للتشغيل المحلي.
- النشر: خدمتين على Render، khashabko-web (Static) و khashabko-api (Docker)، الاتنين بيبنوا من فرع django-rebuild.
- ملاحظة: الدومين khashabko.com لسه مش محجوز.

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
- النشر: GitHub Actions باسم Auto Deploy to VPS على كل push لفرع main، والسيرفر عند Hostinger.
- ملاحظة: الدومين getforsa.net مسجّل عند Hostinger على حساب أحمد.

## أصل ووجهة
- إيه: بوابة الصناعة السعودية: دليل المصانع وسجلاتها.
- التقنية: React + Vite للواجهة، Django للباك إند، على ريبوهين منفصلين.
- النشر: GitHub Actions تبني صورة Docker وترفعها على ghcr، وبعدها webhook للنشر. الدومين aslwijhah.com.

## منهج
- إيه: منصة تعليمية مبنية على المناهج.
- التقنية: monorepo فيه Next.js 16 للويب، وNestJS + Prisma + Postgres للـAPI.
- الحالة: مش لاقي له سيرفر منشور لحد دلوقتي.

## ريبوهات قديمة، مش جزء من الشغل الحالي
woodgalleryweb، dalilOnline، lms، freelms، lms-platform، 4jawalywhatsapp، ColorGame، mizdah، donority-flutter، FlagCodePicker، composeCountryPicker، assesment_inv.

## قاعدة واحدة
مفيش أي مفتاح أو باسورد في أي ريبو. ملفات .env متجاهلة في .gitignore، واللي موجود بس ملفات .env.example بقيم وهمية.
