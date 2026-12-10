# Template reference

Two things here: the EARS patterns in their Persian form, and a filled Persian example to copy the tone from.

## EARS patterns

| Pattern | Use for | Shape |
|---|---|---|
| Event | something the user or system triggers | `وقتی <رویداد>، سیستم باید <پاسخ>.` |
| Unwanted | errors, invalid input, failure modes | `اگر <شرط>، آنگاه سیستم باید <پاسخ>.` |
| State | behavior that holds while something is true | `تا وقتی <وضعیت>، سیستم باید <پاسخ>.` |
| Optional | behavior tied to a flag or tier | `هرجا <قابلیت> فعال است، سیستم باید <پاسخ>.` |
| Ubiquitous | always true, no trigger | `سیستم باید <قید>.` |

Complex conditions nest: `تا وقتی <وضعیت>، وقتی <رویداد>، سیستم باید <پاسخ>.` Use sparingly — if you need three clauses, it is two requirements.

Non-functional constraints are ubiquitous requirements, not a separate section:
`سیستم باید در صدک 95 ظرف 300ms پاسخ دهد.`

## Filled example (full mode, 62 lines)

```markdown
# ورود با لینک جادویی
کاربری که رمز ندارد، می‌تواند با لینکی که به ایمیلش می‌رسد وارد شود.

وضعیت: پیش‌نویس · حالت: کامل
سنجه: ثبت‌نام→اولین ورود 44% → 60% تا پایان پاییز

## مسئله
- چه کسی: کاربران تازه، همان لحظه‌ای که بعد از ثبت‌نام به صفحه‌ی ورود می‌رسند
- مشکل: 31% هیچ‌وقت رمز نمی‌سازند؛ پشتیبانی هفته‌ای حدود 40 تیکت بازیابی رمز می‌گیرد
- شاهد: برچسب پشتیبانی `pw-reset`، شهریور (412 تیکت)

## دامنه
شامل:
- درخواست لینک، باز کردن لینک، ساختن نشست
خارج از دامنه:
- ورود سازمانی (SSO)، passkey، حذف ورود با رمز برای کاربران فعلی

## جریان‌ها
### ورود با لینک
1. کاربر ایمیلش را در /login وارد می‌کند → سیستم لینک را می‌فرستد و پیام تأیید نشان می‌دهد
2. کاربر لینک را باز می‌کند → سیستم توکن را بررسی می‌کند → نشست ساخته می‌شود و به /app می‌رود
حالت‌های دیگر:
- توکن منقضی شده → برگشت به /login با پیام انقضا و ایمیل از قبل پرشده
- ایمیل ناشناخته → همان صفحه‌ی تأیید (تا وجود حساب لو نرود)

## نیازمندی‌ها
R1. وقتی کاربر ایمیلی ثبت‌شده را می‌فرستد، سیستم باید یک توکن یک‌بارمصرف با اعتبار 15 دقیقه ایمیل کند.
R2. وقتی کاربر ایمیلی ناشناخته را می‌فرستد، سیستم باید همان پیام تأیید را نشان دهد و چیزی نفرستد.
R3. وقتی یک توکن معتبر و مصرف‌نشده باز می‌شود، سیستم باید نشست بسازد و توکن را مصرف‌شده علامت بزند.
R4. اگر توکن منقضی یا قبلاً مصرف شده باشد، آنگاه سیستم باید به /login?reason=expired برگرداند.
R5. تا وقتی از درخواست قبلی برای یک ایمیل کمتر از 60 ثانیه گذشته، سیستم باید درخواست‌های بعدی را رد کند.
R6. سیستم باید توکن‌ها را هش‌شده ذخیره کند، هرگز به‌صورت متن ساده.

## وضعیت‌ها و متن‌ها
- تأیید: «ایمیلت را ببین — لینک ورود را به {email} فرستادیم.»
- منقضی: «این لینک منقضی شده. می‌توانیم یک لینک تازه بفرستیم.»
- دکمه: «لینک ورود را برایم بفرست»

## قرارداد
​```ts
POST /auth/magic        { email: string } -> 202 {}
GET  /auth/magic/:token -> 302 /app | 302 /login?reason=expired
table auth_tokens { id, user_id, token_hash, expires_at, consumed_at }
​```

## نقشه‌ی تغییرات
- جدید    `src/auth/magic.ts` — صدور و مصرف توکن
- جدید    `migrations/0043_auth_tokens.sql` — جدول بالا
- ویرایش  `src/routes/login.tsx` — دکمه‌ی تازه و حالت تأیید
- ویرایش  `src/email/templates/` — یک قالب تازه
- دست‌نخورده: مسیر ورود با رمز، middleware نشست، `src/auth/oauth.ts`
- دامنه‌ی اثر: هر چیزی که `sessions` را می‌خواند — ورود ادمین به‌جای کاربر از آن استفاده می‌کند

## تصمیم‌ها
- توکن 15 دقیقه‌ای یک‌بارمصرف به‌جای 24 ساعته‌ی چندبارمصرف — اصلی‌ترین راه حمله همین استفاده‌ی دوباره است
- پاسخ یکسان برای ایمیل ناشناخته به‌جای 404 — تا نشود حساب‌ها را شناسایی کرد

## انتشار
- فلگ `auth.magic_link` · فقط ثبت‌نام‌های تازه · 10% → 100%

## راستی‌آزمایی
- [ ] R1,R2,R5 → `pnpm test auth/magic.request`
- [ ] R3,R4 → `pnpm test auth/magic.consume`
- [ ] R6 → `pnpm test auth/magic.storage`
- [ ] سنجه → داشبورد «ثبت‌نام→اولین ورود»

## سؤال‌های باز
- ؟ از فرستنده‌ی ایمیل فعلی استفاده کنیم یا یکی تازه اضافه کنیم — مانع R1
```

## Lite mode

Drop «سنجه»، «مسئله»، «وضعیت‌ها و متن‌ها»، «انتشار». Keep the rest. A lite spec that runs past ~35 lines is usually a full-mode change in disguise — check whether a user notices the difference.
