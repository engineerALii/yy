# دليل رفع موقع «تجميعتي» على Cloudflare Workers

تمت تهيئة المشروع بالكامل للعمل على **Cloudflare Workers** باستخدام **`@opennextjs/cloudflare` (`1.21.0`)** مع دعم Next.js `16.5.1`، وتفعيل `observability` (Logs + Traces)، وحجم رفع مضغوط **~1.79 MiB** (متوافق حتى مع الخطة المجانية لـ Cloudflare Workers!).

---

## الطريقة 1: الرفع التلقائي من GitHub (موصى به — يعمل على Linux + Node 22)

1. ارفع المشروع على مستودع **GitHub**.
2. افتح **Cloudflare Dashboard** ← **Workers & Pages** ← **Create** ← **Import a repository** واختر مستودعك.
3. اضبط أوامر البناء والنشر:
   - **Build command:** `npm run cf:build`
   - **Deploy command:** `npx wrangler deploy`
   - **Root directory:** `/`
4. أضف المتغيرات في **Build & Runtime Environment Variables**:
   - `NODE_VERSION` = `22`
   - `NEXT_PUBLIC_SUPABASE_URL` = `https://nqcraolervrrpxtudpjy.supabase.co`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` = `sb_publishable_LTHbeYXDJWDnI5huRatl3Q_os_qi69V`
   - `NEXT_PUBLIC_SITE_URL` = رابط موقعك على Cloudflare (مثل `https://tajme3ti.YOUR_SUBDOMAIN.workers.dev` أو الدومين الخاص بك)
   - *(اختياري — سرّي)* `SUPABASE_SERVICE_ROLE_KEY` = مفتاح Secret من Supabase (أضفه كـ **Secret** وليس نصاً عادياً).

---

## الطريقة 2: الرفع المباشر من جهازك عبر Wrangler CLI

1. سجّل الدخول إلى حسابك في Cloudflare (مرة واحدة فقط):
   ```bash
   npx wrangler login
   ```
2. ارفع الموقع مباشرة:
   ```bash
   npm run deploy
   ```
3. *(اختياري)* لإضافة مفتاح السيرفر السري بأمان دون وضعه في الكود:
   ```bash
   npx wrangler secret put SUPABASE_SERVICE_ROLE_KEY
   ```

---

## خطوة مهمة في Supabase بعد النشر (لتفعيل تسجيل الدخول والإيميلات)

1. افتح لوحة **Supabase** ← **Authentication** ← **URL Configuration**.
2. غيّر **Site URL** إلى رابط موقعك المنشور (مثلاً `https://tajme3ti.YOUR_SUBDOMAIN.workers.dev`).
3. أضف في **Redirect URLs**:
   - `https://tajme3ti.YOUR_SUBDOMAIN.workers.dev/api/auth/callback`
   - *(وإذا ربطت دوميناً مخصصاً أضف `https://yourdomain.com/api/auth/callback`)*.

---

## أوامر مفيدة محلياً
- `npm run cf:build` — بناء حزمة Cloudflare Workers في `.open-next/`.
- `npm run preview` — معاينة نسخة Cloudflare محلياً داخل `workerd`.
- `npm run cf:dry-run` — اختبار البناء والتعبئة دون النشر الفعلي.
- `npm run cf-typegen` — إعادة توليد أنواع `cloudflare-env.d.ts` عند تعديل `wrangler.jsonc`.
