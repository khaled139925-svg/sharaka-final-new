# شراكة - منصة الخدمات المتكاملة

## تعليمات الإعداد

هذا مشروع نظيف جديد تم نسخه من المشروع الأصلي بدون أي مشاكل pnpm أو git history قديمة.

### الخطوات:

1. **فتح المشروع في Visual Studio Code**
   - افتح المجلد `sharaka-clean` في VS Code

2. **تثبيت الحزم**
   ```bash
   npm install
   ```

3. **تشغيل الخادم في وضع التطوير**
   ```bash
   npm run dev
   ```

4. **بناء المشروع للإنتاج**
   ```bash
   npm run build
   ```

### هيكل المشروع

```
sharaka-clean/
├── client/              # React Frontend
│   ├── src/
│   │   ├── pages/      # صفحات التطبيق
│   │   ├── components/ # مكونات React
│   │   ├── contexts/   # React Contexts
│   │   ├── hooks/      # Custom Hooks
│   │   ├── lib/        # مكتبات مساعدة
│   │   └── main.tsx    # نقطة الدخول
│   └── public/         # ملفات ثابتة
├── server/             # Express Backend
│   ├── _core/         # ملفات النواة
│   │   ├── index.ts   # نقطة دخول الخادم
│   │   ├── trpc.ts    # تكوين tRPC
│   │   ├── context.ts # Context Builder
│   │   └── ...
│   ├── routers.ts     # tRPC Routers
│   ├── db.ts          # Database Helpers
│   └── storage.ts     # Storage Helpers
├── drizzle/           # Database Schema
│   ├── schema.ts      # جداول قاعدة البيانات
│   └── migrations/    # عمليات الهجرة
├── package.json       # npm dependencies
├── package-lock.json  # npm lock file
├── vite.config.ts     # Vite Configuration
├── tsconfig.json      # TypeScript Configuration
└── .npmrc             # npm Configuration
```

### ملفات مهمة

- **package.json**: جميع الحزم والسكريبتات (npm فقط، بدون pnpm)
- **.npmrc**: إعدادات npm (legacy-peer-deps=true)
- **.gitignore**: الملفات المستثناة من git
- **drizzle.config.ts**: إعدادات قاعدة البيانات
- **vite.config.ts**: إعدادات Vite للـ Frontend

### السكريبتات المتاحة

```bash
npm run dev          # تشغيل الخادم في وضع التطوير
npm run build        # بناء المشروع للإنتاج
npm run test         # تشغيل الاختبارات
npm run db:push      # دفع تغييرات قاعدة البيانات
npm run format       # تنسيق الأكواد
```

### رفع المشروع إلى GitHub

1. افتح Terminal في VS Code (Ctrl + `)
2. قم بتشغيل الأوامر التالية:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/sharaka-platform.git
   git branch -M main
   git push -u origin main
   ```

### ملاحظات مهمة

- ✅ المشروع يستخدم **npm** فقط (بدون pnpm)
- ✅ جميع الأكواد من المشروع الأصلي موجودة
- ✅ لا توجد أي مشاكل git history قديمة
- ✅ المشروع جاهز للنشر على Manus أو أي منصة أخرى
- ✅ package-lock.json موجود وصحيح
- ✅ .npmrc يفرض استخدام npm

### التكنولوجيات المستخدمة

- **Frontend**: React 19 + Vite + Tailwind CSS 4
- **Backend**: Express 5 + tRPC 11
- **Database**: MySQL/TiDB + Drizzle ORM
- **Authentication**: Manus OAuth
- **Package Manager**: npm (بدون pnpm)

---

**تم الإنشاء:** 2026-02-23
**الإصدار:** 1.0.0
**الحالة:** جاهز للإنتاج ✅
