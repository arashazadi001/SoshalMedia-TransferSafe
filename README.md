# SafeShare — فاز ۱ تا ۳

## فاز ۱ — زیرساخت
- `app/models/` — تمام Entityهای بخش ۴ سند (User, RefreshToken, Recipient, ...)
- `app/db/base.py` — `BaseEntity` مشترک + کمک‌تابع soft-delete
- `alembic/env.py` — پیکربندی async از ابتدا
- `docker-compose.yml` + `Dockerfile` — postgres، redis، api، worker
- `scripts/*.ps1` — اسکریپت‌های PowerShell

## فاز ۲ — احراز هویت (SC-01, SC-02, SC-03, SC-23)
- `app/core/security.py` — هش رمز (Argon2id)، JWT، هش Refresh Token
- `app/core/deps.py` — استخراج کاربر جاری از JWT، `require_roles(...)`
- `app/core/rate_limit.py` — محدودیت ۱۰ req/min روی `/api/auth/*`
- `app/core/errors.py` — `AppError` + کدهای خطا (معادل ErrorCodes.cs)
- `app/services/auth_service.py` — ورود با قفل حساب بعد از ۵ تلاش ناموفق
  (۱۵ دقیقه قفل)، چرخش Refresh Token با تشخیص reuse، تغییر رمز
- `app/services/user_service.py` — CRUD کاربران، جلوگیری از self-demote و
  self-deactivate برای Admin
- `app/services/audit_service.py` — نوشتن AuditLog (فیلدهای حساس redact می‌شوند)
- Endpoints: `POST /api/auth/login|refresh|logout|change-password`,
  `GET /api/auth/me`, `GET|POST|PUT|PATCH|DELETE /api/users...`
- `scripts/seed.py` / `scripts/seed.ps1` — ساخت کاربر Admin اولیه

## فاز ۳ — مخاطبان (SC-04, SC-05, SC-06)
- `app/services/recipient_service.py` — CRUD مخاطب با چند هویت پلتفرمی،
  خطای ۴۰۹ برای هویت تکراری (طبق unique constraint فاز ۱)
- `app/services/recipient_group_service.py` — گروه‌بندی + مدیریت عضویت،
  حذف مخاطب هم عضویت‌هایش را پاک می‌کند (SC-05)
- `app/services/import_service.py` — پیش‌نمایش/درج CSV با `import_token`
  کش‌شده در Redis (بدون نیاز به آپلود دوباره‌ی فایل در commit)
- Endpoints: `GET|POST /api/recipients...`, `.../import/preview`,
  `.../import/commit`, `.../export`, `GET|POST|PUT|DELETE
  /api/recipient-groups...`, `.../members`

## راه‌اندازی (ویندوز)

```powershell
cd C:\Projects\safeshare
.\scripts\setup.ps1
docker compose up -d postgres redis
.\scripts\migrate.ps1        # توجه: باید یک migration بسازید - پایین را ببینید
.\scripts\seed.ps1           # ساخت کاربر admin
.\scripts\run-dev.ps1
```

### ⚠️ قدم مهم قبل از اولین اجرا: ساخت Migration

چون این کد در محیطی بدون دسترسی به Postgres نوشته شده، migration اولیه
تولید **نشده**. بعد از `docker compose up -d postgres`، این را اجرا کنید:

```powershell
. .\.venv\Scripts\Activate.ps1
alembic revision --autogenerate -m "phase1_to_phase3_initial"
alembic upgrade head
```

تست کن: `http://localhost:8000/health` و مستندات OpenAPI روی
`http://localhost:8000/docs`.

## تست‌ها

```powershell
.\scripts\test.ps1
```

تست‌های فعلی (`tests/`) فقط منطق خالص (هش/JWT، اعتبارسنجی ردیف CSV) را
پوشش می‌دهند و به دیتابیس نیاز ندارند. تست‌های یکپارچه با Testcontainers
طبق برنامه‌ی سند به فاز ۹ موکول شده‌اند.

## جزئیات تصمیم‌های معادل‌سازی و ریزتصمیم‌های فاز ۲/۳

ببینید `DECISIONS.md`.

## فاز ۴ — Frontend Shell

پوشه‌ی `web/` یک اپ Next.js 16 (App Router) با:

- `app/layout.tsx` — RTL کامل (`dir="rtl" lang="fa"`)، فونت Vazirmatn لوکال، dark mode
- `app/(auth)/login` — صفحه‌ی ورود متصل به `POST /api/auth/login`
- `app/change-password` — تغییر رمز اجباری (`mustChangePassword`)
- `app/(dashboard)/layout.tsx` — sidebar + header + محافظت از مسیر (ریدایرکت به ورود)
- `app/(dashboard)/recipients` و `.../recipients/groups` — CRUD کامل مخاطبان،
  گروه‌بندی، و ورود گروهی CSV (preview → commit) - متصل به فاز ۳ بک‌اند
- `lib/api-client.ts` — axios با تزریق خودکار توکن + رفرش خودکار روی ۴۰۱
- `stores/` — Zustand (`authStore` بدون persist، `uiStore` با persist برای تم/سایدبار)
- `components/ui/*` — پریمیتیوهای دستی به سبک shadcn (Radix + cva)

### راه‌اندازی فرانت‌اند

```powershell
cd web
copy .env.local.example .env.local
npm install
npm run dev
```

⚠️ قبل از `npm run build`، فایل‌های فونت Vazirmatn (woff2) را در
`web/public/fonts/` قرار دهید (جزئیات در `web/lib/fonts.ts`). بدون این
فایل‌ها، build با خطای «module not found» متوقف می‌شود.

## فاز ۵ — محتوا، قالب، پیوست (SC-07, SC-08, SC-09, SC-10)

- `app/services/sanitize_service.py` — whitelist تگ HTML + تولید plain-text
- `app/services/template_variable_service.py` — موتور متغیر (`{{FullName}}` و ...)
- `app/services/template_service.py` + `endpoints/templates.py` —
  CRUD قالب + `POST /api/templates/{id}/preview`
- `app/services/dispatch_draft_service.py` + `endpoints/dispatch_jobs.py` —
  زیرمجموعه‌ی مینیمال Draft (فقط برای لنگر پیوست‌ها؛ بقیه در فاز ۷)
- `app/services/attachment_service.py` + `endpoints/attachments.py` —
  آپلود/حذف/دانلود پیوست با اعتبارسنجی magic-number، thumbnail تصویر

### فرانت‌اند فاز ۵
- `components/features/content/rich-text-editor.tsx` — ویرایشگر Tiptap
  (پررنگ/مورب/لیست/لینک) + دکمه‌ی افزودن ایموجی و متغیر
- `components/features/content/emoji-picker.tsx` — انتخابگر ایموجی
- `components/features/content/attachment-uploader.tsx` — آپلود فایل/استیکر
- `components/features/templates/*` — صفحه‌ی `/templates` (CRUD + پیش‌نمایش)
- `app/(dashboard)/compose/page.tsx` — گام ۱ از ۴ ویزارد Compose (محتوا + پیوست)

جزئیات تصمیم‌ها (به‌خصوص چرا بخشی از DispatchJob زودتر ساخته شد) در
`DECISIONS.md`.

## فاز ۶ — Adapter پلتفرم‌ها (SC-17, SC-18, SC-19)

- `app/services/platform/base.py` — رابط مشترک `PlatformSender` (معادل
  `IPlatformSender` سند)، `SendRequest`/`SendResult`
- `app/services/platform/resolver.py` — `resolve_sender(platform, credentials)`
- `app/services/platform/adapters/` — یک فایل به‌ازای هر پلتفرم:
  `telegram_adapter.py`, `bale_adapter.py`, `rubika_adapter.py`,
  `eitaa_adapter.py`, `whatsapp_adapter.py`, `sms_adapter.py`
- `app/services/crypto.py` — رمزنگاری AES-256-GCM اعتبارنامه‌ها
- `app/services/platform_config_service.py` + `endpoints/platforms.py` —
  `GET/PUT /api/platform-configs`, `POST /api/platform-configs/{platform}/test`

### فرانت‌اند فاز ۶
- صفحه‌ی `/platforms` — کارت هر پلتفرم با وضعیت فعال/غیرفعال، آخرین
  نتیجه‌ی تست اتصال، و دیالوگ ویرایش اعتبارنامه (فقط Admin)

جزئیات و ریسک‌های شناخته‌شده (به‌خصوص جریان آپلود فایل روبیکا و محدودیت
پیام آزاد واتس‌اپ) در `DECISIONS.md`.

## کاربران و نقش‌ها

سامانه **ثبت‌نام عمومی نداره** - این یک تصمیم امنیتی عمدی طبق سند اصلیه
(بخش ۸: کنترل دسترسی نقش‌محور). فقط یک مدیر (Admin) می‌تونه کاربر جدید
بسازه:

- صفحه‌ی `/users` (فقط برای Admin در sidebar دیده می‌شه) - ساخت/ویرایش/
  فعال‌سازی-غیرفعال‌سازی/حذف کاربر، تعیین نقش
- سه نقش: **Admin** (دسترسی کامل، شامل تنظیمات پلتفرم و کاربران و رخدادها)،
  **Operator** (ارسال + مدیریت مخاطبان/قالب‌ها)، **Viewer** (فقط مشاهده)
- کاربر تازه‌ساخته‌شده باید در اولین ورود رمز عبورش رو عوض کنه
  (`mustChangePassword`)
- یک Admin نمی‌تونه حساب خودش رو غیرفعال/حذف کنه یا نقش خودش رو پایین
  بیاره (محدودیت‌های `SELF_DEACTIVATE_FORBIDDEN`/`SELF_DEMOTE_FORBIDDEN`
  که از فاز ۲ در بک‌اند بودن، حالا در UI هم اعمال می‌شن - دکمه‌ها برای
  خودِ کاربر غیرفعالن)

اولین کاربر (Admin) با `python scripts/seed.py` ساخته می‌شه (رمزش از
`SEED_ADMIN_PASSWORD` در `.env`).

## راهنمای پلتفرم‌ها — چطور هرکدوم رو راه بندازیم

### ⚠️ نکته‌ی مهم و مشترک بین بله، تلگرام، روبیکا، ایتا

این چهار پلتفرم همه **بر پایه‌ی ربات (Bot API)** کار می‌کنن، نه شماره
تلفن. این یعنی:

- شناسه‌ی واقعی هر گیرنده یک عدد به اسم **`chat_id`** است، **نه شماره
  تلفنش**. صرفاً اینکه کسی اپ بله/تلگرام نصب داره و شماره‌اش رو دارید
  کافی نیست و اصلاً از نظر فنی امکان ارسال با شماره تلفن به این پلتفرم‌ها
  وجود نداره.
- **گیرنده حتماً باید یک‌بار خودش با ربات شروع به گفتگو کنه** (روی دکمه‌ی
  Start بزنه). این محدودیتِ خودِ پلتفرمه (برای جلوگیری از اسپم)، نه
  محدودیت این پروژه. تا وقتی این اتفاق نیفتاده، هر تلاش برای ارسال با
  خطای دائمی («chat not found») رد می‌شه و اصلاً retry هم نمی‌خوره.
- ✅ **برای تلگرام و بله، این مرحله دیگه خودکاره** (قابلیتی که در همین
  بازبینی اضافه شد - بخش «ثبت‌نام خودکار گیرنده» پایین). برای روبیکا و
  ایتا هنوز باید دستی انجام بشه (توضیح در بخش خودشون).

### ثبت‌نام خودکار گیرنده (تلگرام و بله)

به‌جای پیدا کردن دستی `chat_id`، الان یک جریان کامل خودکار وجود داره:

1. **یک‌بار برای هر ربات**: وارد **پلتفرم‌ها** بشید، اعتبارنامه‌ی
   (توکن) تلگرام/بله رو ثبت و فعال کنید، و دکمه‌ی **«ثبت Webhook»** رو
   بزنید. این کار به ربات می‌گه هر وقت کسی باهاش پیام رد و بدل کرد، به
   سرور ما خبر بده.
   - ⚠️ این فقط وقتی کار می‌کنه که `PUBLIC_BASE_URL` در `.env` یک آدرس
     **عمومی و HTTPS واقعی** باشه (نه `localhost`). برای تست محلی از
     ابزاری مثل [ngrok](https://ngrok.com) استفاده کنید
     (`ngrok http 8000` و آدرس `https://xxxx.ngrok-free.app` رو در
     `PUBLIC_BASE_URL` بذارید).
2. برای هر مخاطب (کارمند)، توی صفحه‌ی **مخاطبان**، روی آیکون ✉️ («لینک
   دعوت») بزنید، پلتفرم (تلگرام یا بله) رو انتخاب کنید، و لینک ساخته‌شده
   رو کپی کنید.
3. این لینک رو از هر راهی (پیامک، ایمیل، حضوری، ...) به کارمند بدید.
4. کارمند لینک رو باز می‌کنه، پلتفرم خودش صفحه‌ی ربات رو با دکمه‌ی
   **Start** نشون می‌ده. کارمند فقط کافیه Start رو بزنه.
5. همون لحظه، سرور ما `chat_id` واقعی کارمند رو خودکار به رکورد مخاطبش
   وصل می‌کنه (وضعیتش در جدول مخاطبان از «هنوز تأیید نشده» به
   «تأییدشده» تغییر می‌کنه) و یک پیام تأیید («✅ ثبت شما با موفقیت انجام
   شد») هم براش می‌فرسته.
6. از این به بعد، ارسال به این مخاطب از طریق این پلتفرم کار می‌کنه -
   بدون هیچ کار دستی‌ای.

لینک دعوت تا **۴۸ ساعت** (قابل تنظیم با `REGISTRATION_TOKEN_EXPIRE_HOURS`)
معتبره؛ بعدش باید لینک جدید بسازید.

### بله (Bale)

۱. با اکانت بله‌تون به [@botfather](https://ble.ir/botfather) (طبق
   [مستندات رسمی dev.bale.ai](https://dev.bale.ai)) پیام بدید و دستور
   `/newbot` رو بزنید؛ یک نام و username برای ربات انتخاب کنید. یک توکن
   (شبیه `123456789:AAxxxx...`) بهتون می‌ده.
۲. وارد **پلتفرم‌ها ← بله** بشید، توکن رو وارد کنید، فعالش کنید، «تست
   اتصال» و بعد **«ثبت Webhook»** رو بزنید.
۳. برای هر مخاطب، از صفحه‌ی مخاطبان لینک دعوت بسازید و طبق مراحل بالا
   به کارمند بدید.

*(اگه به هر دلیلی webhook در دسترستون نیست - مثلاً محیط توسعه‌ی بدون
دامنه‌ی عمومی - همچنان می‌شه دستی هم `chat_id` رو پیدا کرد: بعد از اینکه
کارمند به ربات پیام داد، به `https://tapi.bale.ai/bot<TOKEN>/getUpdates`
سر بزنید و زیر `message.chat.id` عدد رو بردارید و مستقیم در فرم مخاطب
وارد کنید.)*

### تلگرام

دقیقاً مثل بله (@BotFather در خودِ تلگرام، `/newbot`، توکن، «ثبت
Webhook»، و همون جریان لینک دعوت).

### روبیکا و ایتا

مراحل ساخت ربات مشابه بله/تلگراره، ولی **ثبت‌نام خودکار (webhook) فعلاً
فقط برای تلگرام/بله پیاده شده** - چون مستندات عمومی این دو پلتفرم برای
webhook به‌اندازه‌ی کافی قطعی نبود که با اطمینان پیاده بشه (جزئیات در
`DECISIONS.md`). برای این دو، `chat_id` رو باید دستی از طریق API خودِ
ربات (بعد از اینکه کارمند بهش پیام داد) پیدا کنید و مستقیم در فرم مخاطب
وارد کنید.

### واتس‌اپ (WhatsApp Business Cloud API)

- شناسه‌ی گیرنده اینجا واقعاً **شماره تلفنه** (فرمت بین‌المللی، مثل
  `989121234567+`) - نه chat_id.
- ولی یک محدودیت جدی از طرف Meta وجود داره: پیام آزاد (متن/عکس/فایل)
  فقط تو یکی از این دو حالت تحویل داده می‌شه:
  1. گیرنده **قبلاً** خودش به شماره‌ی کسب‌وکار پیام داده (پنجره‌ی
     ۲۴ساعته‌ی باز شده)، یا
  2. از یک **Message Template از پیش تأییدشده در Meta Business Manager**
     استفاده بشه.
  - **این نسخه از پروژه فقط پیام آزاد رو پشتیبانی می‌کنه، نه Template.**
    یعنی برای اولین پیام به کارمندی که هیچ‌وقت به شماره‌ی کسب‌وکار پیام
    نداده، ارسال رد می‌شه. یا باید از کارمندها بخواید یک‌بار پیامی به
    شماره‌ی کسب‌وکار بفرستن، یا Template تأییدشده اضافه بشه (کار آینده).
- راه‌اندازی: باید یک WhatsApp Business Account + اپ در
  [developers.facebook.com](https://developers.facebook.com/docs/whatsapp/cloud-api/get-started)
  بسازید و `accessToken` + `phoneNumberId` رو از اونجا بگیرید.

### پیامک (SMS)

- **تنها پلتفرمی که واقعاً کافیه فقط شماره تلفن گیرنده رو داشته باشید** -
  هیچ اقدامی از طرف گیرنده لازم نیست، چون پیامک معمولی (بدون نیاز به
  اپ یا Start زدن) به هر شماره‌ای می‌رسه.
- درگاه پیش‌فرض [Kavenegar](https://kavenegar.com) - از پنلش یک
  `apiKey` و یک `senderLine` (شماره خط ارسال‌کننده‌ی تأییدشده) بگیرید.
- اگه شرکت از درگاه دیگه‌ای (ملی‌پیامک، ippanel و ...) استفاده می‌کنه،
  فقط `app/services/platform/adapters/sms_adapter.py` نیاز به تعویض
  داره (طبق SC-17، بقیه‌ی برنامه دست‌نخورده می‌مونه).

### خلاصه‌ی سریع

| پلتفرم | شناسه‌ی واقعی گیرنده | گیرنده باید کاری بکنه؟ | ثبت‌نام خودکار؟ |
|---|---|---|---|
| بله / تلگرام | `chat_id` (عدد، **نه** شماره تلفن) | ✅ بله - باید یک‌بار ربات رو Start بزنه | ✅ خودکار (لینک دعوت + webhook) |
| روبیکا / ایتا | `chat_id` (عدد، **نه** شماره تلفن) | ✅ بله - باید یک‌بار ربات رو Start بزنه | ❌ فعلاً دستی |
| واتس‌اپ | شماره تلفن | ⚠️ برای اولین پیام بله (یا قبلاً پیام داده، یا Template لازمه که این نسخه نداره) | — |
| پیامک | شماره تلفن | ❌ خیر - فقط شماره کافیه | — |

## چیزی که هنوز پیاده نشده (به‌روزرسانی)
فاز ۹ (تست یکپارچه با Testcontainers، E2E با Playwright)، webhook خودکار
برای روبیکا/ایتا (فعلاً فقط تلگرام/بله)، Message Template واتس‌اپ (برای
ارسال به کارمندی که هیچ‌وقت به شماره‌ی کسب‌وکار پیام نداده).
