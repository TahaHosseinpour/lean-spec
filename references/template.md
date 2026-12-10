# Template reference

Three things here: the EARS patterns in their Persian form, the four sections that carry the quality gates, and a filled Persian example to copy the tone from.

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

## The four gate sections

These four are what separate a spec from a wish. They are required in both modes; only their size changes.

**پذیرش (Acceptance).** One `ACn` per observable outcome, each pointing at the `R`s it verifies. Use Given/When/Then when the state matters, one checkable sentence when it does not. Write it for a person: "correct" has to be decidable without reading the implementation.

```
AC3 ← R7: گزارش ۳٬۰۰۰ ردیفی در کمتر از ۵ ثانیه دانلود می‌شود و تعداد ردیف‌های فایل با گزارش برابر است.
AC4 ← R7:
- Given: گزارش ۶۰٬۰۰۰ ردیفی
- When: کاربر «صادرات» را می‌زند
- Then: پاسخ 202 و شناسه‌ی کار برمی‌گردد؛ فایل بعد از آماده شدن برای دانلود می‌آید
```

**لبه‌ها (Edge cases).** A table, one row per trigger, each with the exact behaviour and the `R` that binds it. The row set to cover: empty, invalid, duplicate, concurrent, too large, too slow, unauthorized, third party down. «خطا نشان می‌دهد» is not a behaviour.

```
| حالت | ورودی | رفتار | R |
|---|---|---|---|
| خالی | گزارش بدون ردیف | فایل با هدر، بدون خطا | R3 |
| هم‌زمانی | دو کلیک در ۱ ثانیه | دومی 429 «صادرات در حال آماده‌سازی است» | R5 |
```

**استک و تصمیم‌ها (Stack and trade-offs).** One line per layer: chosen, rejected, why. No rejected alternative means the decision was not made.

```
- صف: `BullMQ` روی Redis موجود — به‌جای `pg-boss`، چون Redis از قبل هست و سرویس اضافه نمی‌خواهیم
- فایل: `S3` با لینک ۱۵ دقیقه‌ای — به‌جای ذخیره در دیتابیس، تا فایل ۵۰ مگابایتی از Postgres دور بماند
```

**فرضیات (Assumptions).** Every unproven claim, numbered, with what breaks if it is wrong. The blast radius is the useful half.

```
1. ~فرض: بزرگ‌ترین گزارش امروز ۱۲٬۰۰۰ ردیف است (تیکت آبان) — اگر غلط باشد، R7 و طراحی کار پس‌زمینه تغییر می‌کند.
```

## Filled example (full mode, 92 lines)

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
R7. اگر ارسال ایمیل شکست بخورد، آنگاه سیستم باید توکن را باطل کند و 503 با متن «فعلاً نمی‌توانیم ایمیل بفرستیم» برگرداند.

## پذیرش
AC1 ← R1,R3: کاربر با ایمیل ثبت‌شده، لینک را دریافت می‌کند و با یک بار باز کردنش به /app می‌رسد.
AC2 ← R2: ایمیل ناشناخته همان پیام تأیید را می‌بیند و در صندوق پستی چیزی نمی‌رسد.
AC3 ← R4: کلیک دوم روی همان لینک به /login?reason=expired می‌رسد.
AC4 ← R5: دو درخواست در 30 ثانیه، فقط یک ایمیل تولید می‌کند.
AC5 ← R6: هیچ ستونی در `auth_tokens` مقدار توکن خام ندارد.

## لبه‌ها
| حالت | ورودی | رفتار | R |
|---|---|---|---|
| تکراری | کلیک دوم روی همان لینک | 302 به /login?reason=expired | R4 |
| نامعتبر | توکن دستکاری‌شده | همان صفحه‌ی انقضا، بدون افشای دلیل | R4 |
| هم‌زمانی | دو تب، همان لینک | اولی نشست می‌سازد، دومی هم همان نشست را می‌گیرد | R3 |
| سقف نرخ | درخواست ششم در دقیقه | 429 با «کمی صبر کن و دوباره امتحان کن» | R5 |
| خطای بیرونی | 5xx از سرویس ایمیل | 503 با متن بالا، توکن باطل | R7 |
| ناموجود | ایمیل حذف‌شده بین ارسال و کلیک | همان صفحه‌ی انقضا | R2 |

## وضعیت‌ها و متن‌ها
- تأیید: «ایمیلت را ببین — لینک ورود را به {email} فرستادیم.»
- منقضی: «این لینک منقضی شده. می‌توانیم یک لینک تازه بفرستیم.»
- دکمه: «لینک ورود را برایم بفرست»

## قرارداد
POST /auth/magic        { email: string } -> 202 {} | 429 | 503
GET  /auth/magic/:token -> 302 /app | 302 /login?reason=expired
table auth_tokens { id, user_id, token_hash, expires_at, consumed_at }

## استک و تصمیم‌ها
- ایمیل: `Resend` با دامنه‌ی `mail.<domain>` — به‌جای SMTP مستقیم، چون وضعیت تحویل و bounce را برمی‌گرداند
- توکن: 32 بایت تصادفی با `randomBytes` و هش `sha256` — به‌جای JWT، چون ابطال فوری لازم است
- نشست: همان جدول `sessions` فعلی — به‌جای نشست بی‌حالت، تا خروج فوری کار کند

## نقشه‌ی تغییرات
- جدید    `src/auth/magic.ts` — صدور و مصرف توکن
- جدید    `migrations/0043_auth_tokens.sql` — جدول بالا
- ویرایش  `src/routes/login.tsx` — دکمه‌ی تازه و حالت تأیید
- ویرایش  `src/email/templates/` — یک قالب تازه
- دست‌نخورده: مسیر ورود با رمز، middleware نشست، `src/auth/oauth.ts`
- دامنه‌ی اثر: هر چیزی که `sessions` را می‌خواند — ورود ادمین به‌جای کاربر از آن استفاده می‌کند

## فرضیات
1. ~فرض: نرخ درخواست ورود کمتر از 200 در دقیقه است (میانگین فعلی 12) — اگر بیشتر شود، R5 باید به سهمیه‌ی جدا تبدیل شود.
2. ~فرض: کاربران هدف ایمیل شخصی دارند، نه صندوق مشترک — اگر غلط باشد، لینک بین چند نفر می‌چرخد و R3 باید به نشست تک‌دستگاه محدود شود.

## انتشار
- فلگ `auth.magic_link` · فقط ثبت‌نام‌های تازه · 10% → 100%

## راستی‌آزمایی
- [ ] R1,R2,R5 → `pnpm test auth/magic.request`
- [ ] R3,R4 → `pnpm test auth/magic.consume`
- [ ] R6 → `pnpm test auth/magic.storage`
- [ ] R7 → دستی: قطع کلید `RESEND_API_KEY` و ارسال درخواست
- [ ] سنجه → داشبورد «ثبت‌نام→اولین ورود»

## سؤال‌های باز
- ؟ از فرستنده‌ی ایمیل فعلی استفاده کنیم یا یکی تازه اضافه کنیم — مانع R1
```

## Lite mode

Drop «سنجه»، «مسئله»، «وضعیت‌ها و متن‌ها»، «انتشار». Keep the rest, one or two lines each. A lite spec that runs past ~45 lines is usually a full-mode change in disguise — check whether a user notices the difference.

The four gate sections stay. A lite spec still needs `پذیرش` and `لبه‌ها`; without them it is a changelog entry, not a spec.