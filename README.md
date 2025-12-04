# نظام حجز رحلات الطيران — مشروع مبدئي

هذا مشروع مبدئي لنظام حجوزات طيران وفق المواصفات المرسلة. يحتوي على: backend (Express + Sequelize + PostgreSQL) و frontend (React).

تشغيل محلي سريع (مثال):
- إعداد قاعدة بيانات PostgreSQL وتعيين URL في متغير البيئة DATABASE_URL
- في مجلد backend: npm install && npm run dev
- في مجلد frontend: npm install && npm start

الملفات الأساسية:
- backend/: خادم Express ونماذج Sequelize
- frontend/: تطبيق React مع صفحات CRUD مبدئية
- db/schema.sql: سكريبت إنشاء الجداول
