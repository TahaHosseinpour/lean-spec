---
name: lean-spec
description: Write and execute short, agent-ready specs for spec-driven development. Use this whenever the user wants to plan a feature before building it, asks for a spec, PRD, requirements doc, design doc, or "what should we build" write-up, or runs /spec or /spec-run. Also use it when the user describes a feature in chat and is clearly about to start implementing — write the spec first instead of coding straight away. Before drafting, it interrogates a thin prompt with numbered rounds of questions, each carrying a recommended answer, until nothing is left assumed, then writes exactly one file of about 200 lines with testable requirements, explicit acceptance criteria, enumerated edge cases, a declared stack with trade-offs, and a visible assumptions list. Mandatory before heavy work: any refactor, schema migration, multi-file feature, or task likely to take more than a handful of steps or span sessions gets a spec even when the user never says the word.
---

# Lean Spec

One feature, one file, about 200 lines at most, then delete it. That is the whole method.

Most spec tooling fails by producing a spec, a plan, a task list and a constitution — four files where the last three are things a competent agent derives from the first. Every extra line is context that competes with the code for attention. This skill writes the one file that carries information the repo cannot supply, and nothing else.

A spec also fails the other way: it can be short and still be worthless, because it wrote «سریع», «مناسب» or «و غیره» where a decision was needed. Short is about volume, not about precision. Step 0 is what buys the precision; the five gates are what check it did.

## When it fires

Before a heavy change — a refactor, schema migration, multi-file feature, or anything that will take more than a handful of steps or span more than one session — write the spec first, even when the user only describes the change in chat and never asks for a spec. The spec is where the plan survives a context reset, so it replaces ad-hoc planning files rather than sitting beside them.

It does not fire for a one-file fix with an obvious shape. A spec that costs more than the change it describes is worse than no spec.

## Step 0 — Interrogate the prompt before writing

The prompt is the input to the spec. A one-line prompt produces a one-line spec, and the missing decisions do not disappear — the implementer makes them silently, and you find out in review. So when the request arrives thin («یک فیچر صادرات اضافه کن»), do not guess and do not start drafting. Interview first.

### Read the request as a decision tree

Every feature decomposes into decisions, and each decision opens the ones that hang under it. *Who can export?* opens *what is the row limit?*, which opens *is the limit per request or per day?* You cannot answer the third before the first, and asking out of order produces guesses wearing question marks.

The **frontier** is the set of decisions whose prerequisites are already settled — the questions you can ask right now without assuming an answer you have not heard. Ask the whole frontier, then recompute.

### Ask in rounds

One round = the current frontier, numbered, each question followed by your recommended answer and a one-line reason. Then stop and wait.

```
Q1 — Row limit: what is the largest export a user can request?
➡ 50,000 rows, above that it becomes a background job — matches the largest report we already paginate.

Q2 — Permissions: who sees the export button?
➡ Anyone with read access to the report — the same data print already exposes.
```

Word each question so that "yes" accepts the recommendation. When the answers land, some questions die and others unblock; the next round asks only the new ones.

**Facts are yours; decisions are the user's.** If a question can be answered by reading the repo, the schema, the config, or the docs, read it and never ask. If you cannot read it, say what you would need. Never decide on the user's behalf, and never ask about something that does not change the spec — write it as an assumption instead.

**How many rounds.** Two is typical, three is a lot, one is normal when everything hangs on a single choice. Past three, the change is too big: split it and spec one piece. There is no question cap; the cap is the user saying «کافیه».

**When to skip.** A one-file fix with an obvious shape gets no interview and no spec. A hotfix under a deadline gets one round and lite mode, not five rounds and a review.

### What the interview has to surface

Walk these as branches, not as a form:

- **Who and when** — which user, at which moment, how often. "Everyone" means nobody.
- **Boundaries** — what is explicitly out, and the nearest thing you are deliberately not building.
- **Failure behaviour** — for every success path, the empty, invalid, duplicate, concurrent, slow, offline and unauthorized variants.
- **Numbers** — limits, timeouts, retention, percentages. A number is a decision the implementer cannot make for you.
- **Stack and trade-offs** — what it is built with, and which alternative was rejected and why.
- **Reversibility** — flag, migration, rollback.

If the user answers «نمی‌دانم», that is a real answer: put it under `سؤال‌های باز` with what it blocks, or promote it to an assumption and say so. Never pick silently.

### Hand back a completed prompt

Before writing the file, restate the request in one short paragraph using only the settled answers, and print the decisions as a list — decision, chosen answer, one-line why. That paragraph is the input to the template, and the user should be able to paste it anywhere. Confirm it before drafting; a decision the user does not remember making gets re-litigated in review.

## The five defects

Five ways a short spec still fails. Check every spec against all five before handing it over. Each one has a tell, a repair, and a price.

| # | Defect | Tell |
|---|---|---|
| 1 | Ambiguity | you cannot write a test from the sentence without deciding something new |
| 2 | No acceptance criteria | two testers could disagree on whether it passed |
| 3 | Only the happy path | a flow step has no "and if this is empty / already exists / happens twice / the third party is down" |
| 4 | Undeclared stack and trade-offs | a competent dev would still have to choose a library, a table or a service |
| 5 | Hidden assumptions | you cannot say where a claim came from in one line |

### 1. Ambiguity

A word two readers resolve differently: a noun with no referent, a verb with no threshold, a pronoun with two candidates.

**Tell.** Ask: could a tester write this test without asking me anything? If not, the decision is missing. Usual suspects: «سریع»، «مناسب»، «به‌روز»، «همه‌ی کاربران»، «داده‌های مهم»، and any pronoun whose referent is three lines up.

**Repair.** Replace the word with the decision — a number, an enumeration, or a term you define once and reuse everywhere. Define every domain noun the first time it appears; if "record" means three things in your product, pick one name per thing.

Bad:

> دکمه‌ی صادرات باید سریع کار کند و برای همه‌ی کاربران باشد.

Good:

> R7. وقتی کاربر روی «صادرات» می‌زند، سیستم باید تا ۵۰٬۰۰۰ ردیف را ظرف ۵ ثانیه (صدک ۹۵) به CSV برگرداند.
> R8. هرجا کاربر دسترسی خواندن به گزارش دارد، سیستم باید دکمه‌ی «صادرات» را نشان دهد.

**Price.** The implementer picks a threshold, and you meet it in review or in production.

### 2. No acceptance criteria

A requirement nobody can mark pass or fail is a wish.

**Tell.** Write the sentence as a test name. If the test name still needs a decision («صادرات درست کار می‌کند») it is not a criterion. Every requirement gets at least one `AC`, and every `AC` names the `R` it verifies — orphan criteria mean the requirements are incomplete, orphan requirements mean you are hoping.

**Repair.** One line per observable outcome. Given/When/Then when state matters; a single checkable sentence when it does not. Acceptance is what "correct" means; `راستی‌آزمایی` is the command that checks it. Keep both — the AC is written for the reader, the command for the machine.

Bad:

> صادرات باید درست کار کند.

Good:

> AC3 ← R7: گزارش ۳٬۰۰۰ ردیفی در کمتر از ۵ ثانیه دانلود می‌شود و تعداد ردیف‌های فایل با تعداد ردیف‌های گزارش برابر است.
> AC4 ← R7: گزارش ۶۰٬۰۰۰ ردیفی، جای دانلود فوری، شناسه‌ی کار پس‌زمینه برمی‌گرداند.
> AC5 ← R8: کاربر بدون دسترسی خواندن، با درخواست مستقیم به endpoint، پاسخ 403 می‌گیرد.

**Price.** "Done" becomes an argument instead of a check.

### 3. Only the happy path

The spec that describes the success path is the spec that ships the success path.

**Tell.** Walk every flow step and ask the four questions: what if it is empty, what if it already exists, what if two people do it at once, what if the third party is down. Then add unauthorized and too-slow. Any step where you cannot say what the system does is an edge case you have not thought about.

**Repair.** A list or table where each row is a trigger and the exact behaviour — the status, the message, the state left behind. «خطا نشان می‌دهد» is not a behaviour; name the code and the text. If an edge case is out of scope, say so in `دامنه`, do not leave it blank.

Bad:

> اگر خطایی رخ داد، پیام مناسب نشان داده شود.

Good:

| حالت | رفتار |
|---|---|
| گزارش خالی | فایل CSV با هدر و بدون ردیف؛ نه خطا (R3) |
| دو کلیک در یک ثانیه | درخواست دوم 429 با «صادرات در حال آماده‌سازی است»؛ اولی ادامه می‌دهد (R5) |
| سرویس ذخیره‌سازی قطع | 503 با «فعلاً نمی‌توانیم فایل را بسازیم، دوباره امتحان کن»؛ کار باطل می‌شود (R9) |

**Price.** Every unhandled edge case becomes an exception in production, decided by whoever is on call.

### 4. Undeclared stack and trade-offs

The spec says what to build and leaves the implementer to pick the machinery — the most expensive kind of delegation.

**Tell.** Can you name the library, the service, the table, the queue, the model? If two choices are plausible and they differ in cost or behaviour, the choice is missing. "Use an LLM" and «از یک صف استفاده می‌کنیم» are the same defect.

**Repair.** One line per layer: what you picked, what you rejected, why. Then a decision nobody argues with. If the choice is genuinely the user's — a paid service, a vendor, a migration that cannot be undone — ask it in Step 0 and do not guess.

Bad:

> برای صادرات‌های بزرگ از یک صف استفاده می‌کنیم.

Good:

> صف: `BullMQ` روی Redis موجود — به‌جای `pg-boss`، چون Redis از قبل برای rate-limit هست و یک سرویس اضافه نمی‌خواهیم.
> فایل: `S3` با لینک امضاشده‌ی ۱۵ دقیقه‌ای — به‌جای ذخیره در دیتابیس؛ فایل ۵۰ مگابایتی را از Postgres دور نگه می‌دارد.

**Price.** Two developers build two systems, and the merge is a rewrite.

### 5. Hidden assumptions

A belief written as a fact. Product specs promote guesses to facts quietly, and then the whole build rests on one.

**Tell.** For each claim, ask where it came from. A ticket, a number, a query result or an observation answers in one line. "It seemed obvious" is an assumption.

**Repair.** `~فرض:` inline for small ones, plus a numbered `فرضیات` section with the blast radius — which requirements break if the guess is wrong. An assumption with a named consequence can be tested; a hidden one just fails.

Bad:

> کاربران حداکثر ۱٬۰۰۰ ردیف صادر می‌کنند.

Good:

> ~فرض: بزرگ‌ترین گزارش امروز ۱۲٬۰۰۰ ردیف است (یک تیکت پشتیبانی، آبان). اگر بیشتر شود، سقف R7 و طراحی کار پس‌زمینه بازبینی می‌شود.

**Price.** One unverified guess carries the plan, and nobody knows which one until it snaps.

## Language — write the spec in Persian

**Every spec is written in simple, fluent Persian (فارسی ساده و روان), not English.**

- Short, everyday sentences — the way you would explain it to a teammate, not a legal text or a machine translation.
- Use a Persian word wherever a natural one exists («کاربر»، «ورود»، «پرداخت»، «کیف پول»). No needless English words.
- Keep in English only what must match the code verbatim: file paths, model and field names, routes, function names, env vars, commands. Wrap them in backticks.
- Section headings, requirements, flows, copy and checks are all Persian. Use the heading names in the template exactly.
- Requirement ids stay `R1..Rn`, acceptance ids `AC1..ACn`, and numbers use Latin digits, so they match code and search.
- The file name is the one exception: `NNNN-english-kebab-slug.md`.

The prose of this skill is English and the examples below are English so the rules read cleanly; what you write to disk is Persian. Keep the shape, change the language.

## The rule that keeps it short

**The limit is 200 lines, and it is a guide, not a wall.** A spec that runs somewhat over 200 lines is fine. Keep it short by leaving out what the repo already says, not by cutting the work in two.

**One update is one spec — never split it only because of its length.** When the user asks for one change (one feature, one release, one "do the backend for this"), it gets one file, however long that file needs to be. Do not drop sections to fit either. Write two specs only when the work really is two independent changes that would ship and be verified separately, or when the user asks for the split.

## Pick a mode first

| Signal | Mode | Sections |
|---|---|---|
| One file, obvious, no user-visible change | **none** — just do it | — |
| Internal / refactor / infra, no end-user behavior change | **lite** — `سبک` (~45 lines) | دامنه، جریان‌ها، نیازمندی‌ها، پذیرش، لبه‌ها، قرارداد، نقشه‌ی تغییرات، تصمیم‌ها، فرضیات، راستی‌آزمایی، سؤال‌های باز |
| Any change a user will see or feel | **full** — `کامل` (up to ~200 lines) | all of the below |

Default to `lite`. Only go `full` when there is a real end-user experience being decided — otherwise you end up writing a success metric and a rollout plan for a logging refactor, which is exactly the bloat this skill exists to avoid.

Mode changes the volume, never the gates. `پذیرش`, `لبه‌ها`, `فرضیات` and the stack lines are required in both modes; in `lite` each is one or two lines.

## Template

Read `references/template.md` for the annotated version with a filled Persian example. The bare shape:

~~~markdown
# <نام فیچر>
<یک خط: بعد از این کار، کاربر چه کاری می‌تواند بکند که الان نمی‌تواند>

وضعیت: پیش‌نویس · حالت: کامل
سنجه: <نام> <مقدار فعلی> → <هدف>

## مسئله
- چه کسی: <گروه کاربران> وقتی <لحظه‌ی رخداد>
- مشکل: <چه چیزی امروز خراب است>
- شاهد: <تیکت / عدد / مشاهده>   یا   ~فرض: <باور>

## دامنه
شامل:
- <قابلیت>
خارج از دامنه:
- <چیز نزدیکی که عمداً ساخته نمی‌شود>

## جریان‌ها
### <نام جریان>
1. <کنشگر> <کار X را می‌کند> → <سیستم کار Y را می‌کند>
2. ...
حالت‌های دیگر:
- <شرط> → <به‌جایش چه اتفاقی می‌افتد>

## نیازمندی‌ها
R1. وقتی <رویداد>، سیستم باید <پاسخ>.
R2. اگر <شرط>، آنگاه سیستم باید <پاسخ>.
R3. تا وقتی <وضعیت>، سیستم باید <پاسخ>.
R4. سیستم باید <قیدی که همیشه برقرار است>.

## پذیرش
AC1 ← R1،R2: <نتیجه‌ی قابل‌مشاهده>
AC2 ← R3:
- Given: <وضعیت اولیه>
- When: <کنش>
- Then: <نتیجه‌ی دقیق>

## لبه‌ها
| حالت | ورودی | رفتار سیستم | R |
|---|---|---|---|
| خالی | <...> | <...> | R2 |

## وضعیت‌ها و متن‌ها
- خالی: <چه چیزی نشان داده می‌شود>
- خطا: «<متن دقیق>»
- دکمه: «<متن دقیق>»

## قرارداد
<امضا / اسکیمای جدول / endpoint / نام رویداد>

## استک و تصمیم‌ها
- <لایه>: `<انتخاب>` — به‌جای `<گزینه‌ی ردشده>`، چون <دلیل>

## نقشه‌ی تغییرات
- جدید    `path` — <چه چیزی>
- ویرایش  `path` — <چه چیزی>
- داده    `<table/migration>` — <چه چیزی>
- دست‌نخورده: <سیستم‌هایی که نباید تغییر کنند>
- دامنه‌ی اثر: <چه کسان دیگری از این استفاده می‌کنند>

## فرضیات
1. ~فرض: <باور> — اگر غلط باشد، <کدام Rها> تغییر می‌کنند.

## انتشار
- فلگ `<name>` · <مخاطب> · <درصد>

## راستی‌آزمایی
- [ ] R1,R2 → `<دستور>`
- [ ] R3 → دستی: <مراحل>
- [ ] سنجه → <داشبورد>

## سؤال‌های باز
- ؟ <سؤال> — مانع R<n>
~~~

## How to write each part

**Requirements use EARS.** Five patterns only, in their Persian form: «وقتی …، سیستم باید …» (event), «اگر …، آنگاه سیستم باید …» (error or edge condition), «تا وقتی …، سیستم باید …» (ongoing state), «هرجا … فعال است، سیستم باید …» (optional capability), and bare «سیستم باید …» (always true). The point is that each line collapses to a single testable claim with no ambiguity about trigger, scope or response — which is exactly what a coding agent needs and exactly what prose fails to give it. «باید» is mandatory — never «بهتر است» or «می‌تواند». Number them `R1..Rn`; everything downstream references those ids. If a requirement cannot be phrased in one of these patterns, it is not a requirement yet, it is a wish.

**Acceptance is the contract, verification is the command.** `ACn` says what "correct" looks like to a person, in one observable sentence or one Given/When/Then; `راستی‌آزمایی` says which command proves it. Every `R` appears in at least one `AC`, every `AC` points at the `R`s it verifies, and every `راستی‌آزمایی` line points at `R` ids. Requirements covered by acceptance but no command get «دستی:» with the steps.

**Flows carry the sequence, Requirements carry the contract.** They overlap on purpose — the flow shows a human how the pieces connect, the requirements give the agent something to test. Keep flows few — the happy path plus the ones that actually matter; a large update may need three or four.

**`لبه‌ها` is a table of triggers, not a feeling.** One row per thing that can go wrong or arrive unexpectedly: empty, invalid, duplicate, concurrent, too large, too slow, unauthorized, third party down. Each row names the exact behaviour — status code, message, state left behind — and the `R` that makes it binding. If a row has no `R`, either add the requirement or delete the row.

**`استک و تصمیم‌ها` is where the machine gets chosen.** One line per layer (frontend state, storage, queue, auth, payment, model), each with the rejected alternative and the reason it lost. If you cannot name the rejected alternative, the decision was not made. Escape the section with an open question rather than an empty heading.

**`فرضیات` carries the blast radius.** Every `~فرض:` in the file also appears here as a numbered line with what changes if it is wrong. A wrong assumption you can identify costs a conversation; one you cannot costs a rewrite.

**`نقشه‌ی تغییرات` (Change Map) is the blast radius, not a task list.** File paths and one clause each, no verbs like «پیاده‌سازی کن». The «دست‌نخورده» (Untouched) line is the highest-value line in the whole document: agents over-build, and naming the systems that must not change prevents more damage than any amount of positive instruction. Fill it from an actual repo read, never from guesswork.

**Copy means the literal string.** Write the button text and the error text, in the exact Persian the user will see. If you leave it out, the agent invents wording and you rewrite all of it later.

**Mark assumptions.** Anything not backed by a ticket, a number or a direct observation gets `~فرض:`.

**Delete empty sections.** An empty section is worse than a missing one — «نامشخص» and «ندارد» read as instructions to an agent. If «انتشار» has nothing real in it, remove the heading. The four gate sections are the exception: if you cannot fill one, the spec is not ready, not shorter.

## Banned words

`robust`, `properly`, `as needed`, `handle gracefully`, `optimize`, `seamless`, `intuitive`, `etc.`, `and so on` — and their Persian equivalents: «به‌درستی»، «به‌شکل مناسب»، «در صورت نیاز»، «به‌خوبی مدیریت شود»، «بهینه شود»، «یکپارچه»، «کاربرپسند»، «و غیره»، «و …». Each one hides a decision that the agent will now make on your behalf. Replace with a condition or a number.

## Never include

Executive summary · background and motivation · market or competitor analysis · personas · wireframes · step-by-step task breakdown · time estimates · team assignments · architecture diagrams · anything readable from the code itself · project-wide conventions (those live once in `AGENTS.md` and `docs/`, not in every spec).

## Files on disk

```
specs/
├── 0007-magic-link-login.md     ← active, at most 2-3 at a time
└── done/
    └── 0006-csv-export.md       ← archived by /spec-run
```

Zero-padded sequence, kebab-case slug. Active specs stay flat so an agent can list them in one glance; finished ones move to `done/` and stop consuming attention.

## Checklist before handing over a spec

**Flow**
- [ ] Step 0 happened: the thin prompt was interrogated in rounds, each question carried a recommendation
- [ ] Facts came from the repo, not from the user
- [ ] The settled decisions were restated and confirmed before the file was written

**Gates — one line per defect**
- [ ] Ambiguity: no vague noun or verb survives; each has a number, an enumeration, or a term defined once
- [ ] Acceptance: every `R` has an `AC`, every `AC` names its `R`s, `راستی‌آزمایی` points at `R` ids
- [ ] Edge cases: empty, invalid, duplicate, concurrent, too large, too slow, unauthorized, third-party-down all have a stated behaviour
- [ ] Stack: every layer names its choice, the rejected alternative and the reason — or the gap is an open question
- [ ] Assumptions: every unproven claim is `~فرض:` and appears in `فرضیات` with its blast radius

**Shape**
- [ ] Written in simple, fluent Persian; English only for identifiers in backticks
- [ ] Around the line limit for its mode (200 for full; a little over is fine) — and one update is still one file
- [ ] Every requirement is one EARS pattern with an id
- [ ] «دست‌نخورده» names at least one thing
- [ ] No banned words, no empty sections, no «نامشخص»
- [ ] Open questions that block a requirement say which one