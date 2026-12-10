---
name: lean-spec
description: Write and execute short, agent-ready specs for spec-driven development, written in simple, fluent Persian. Use this whenever the user wants to plan a feature before building it, asks for a spec, PRD, requirements doc, design doc, or "what should we build" write-up (اسپک، سند نیازمندی، طراحی فیچر), or runs /spec or /spec-run. Also use it when the user describes a feature in chat and is clearly about to start implementing — write the spec first instead of coding straight away. Mandatory before heavy work: any refactor, schema migration, multi-file feature, or task likely to take more than a handful of steps or span sessions gets a spec even when the user never says «اسپک». Produces exactly one file of about 200 lines at most, never a folder of plan/tasks/constitution files.
---

# Lean Spec

One feature, one file, about 200 lines at most, then delete it. That is the whole method.

Most spec tooling fails by producing a spec, a plan, a task list and a constitution — four files where the last three are things a competent agent derives from the first. Every extra line is context that competes with the code for attention. This skill writes the one file that carries information the repo cannot supply, and nothing else.

## When it fires

Before a heavy change — a refactor, schema migration, multi-file feature, or
anything that will take more than a handful of steps or span more than one
session — write the spec first, even when the user only describes the change in
chat and never asks for a spec. The spec is where the plan survives a context
reset, so it replaces ad-hoc planning files rather than sitting beside them.

It does not fire for a one-file fix with an obvious shape. A spec that costs
more than the change it describes is worse than no spec.

## Language — write the spec in Persian

**Every spec is written in simple, fluent Persian (فارسی ساده و روان), not English.**

- Short, everyday sentences — the way you would explain it to a teammate, not a legal text or a machine translation.
- Use a Persian word wherever a natural one exists («کاربر»، «ورود»، «پرداخت»، «کیف پول»). No needless English words.
- Keep in English only what must match the code verbatim: file paths, model and field names, routes, function names, env vars, commands. Wrap them in backticks.
- Section headings, requirements, flows, copy and checks are all Persian. Use the Persian headings in the template below exactly.
- Requirement ids stay `R1..Rn`, and numbers use Latin digits, so they match code and search.
- The file name is the one exception: `NNNN-english-kebab-slug.md`.

## The rule that keeps it short

**The limit is 200 lines, and it is a guide, not a wall.** A spec that runs somewhat over 200 lines is fine. Keep it short by leaving out what the repo already says, not by cutting the work in two.

**One update is one spec — never split it only because of its length.** When the user asks for one change (one feature, one release, one "do the backend for this"), it gets one file, however long that file needs to be. Do not drop sections to fit either. Write two specs only when the work really is two independent changes that would ship and be verified separately, or when the user asks for the split.

## Pick a mode first

| Signal | Mode | Sections |
|---|---|---|
| One file, obvious, no user-visible change | **none** — just do it | — |
| Internal / refactor / infra, no end-user behavior change | **lite** — `سبک` (~35 lines) | دامنه، جریان‌ها، نیازمندی‌ها، قرارداد، نقشه‌ی تغییرات، تصمیم‌ها، راستی‌آزمایی، سؤال‌های باز |
| Any change a user will see or feel | **full** — `کامل` (up to ~200 lines) | all of the below |

Default to `lite`. Only go `full` when there is a real end-user experience being decided — otherwise you end up writing a success metric and a rollout plan for a logging refactor, which is exactly the bloat this skill exists to avoid.

## Template

Read `references/template.md` for the annotated version with a filled Persian example. The bare shape:

```markdown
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

## وضعیت‌ها و متن‌ها
- خالی: <چه چیزی نشان داده می‌شود>
- خطا: «<متن دقیق>»
- دکمه: «<متن دقیق>»

## قرارداد
​```ts
// signatures / schema / endpoint / event names
​```

## نقشه‌ی تغییرات
- جدید    `path` — <چه چیزی>
- ویرایش  `path` — <چه چیزی>
- داده    `<table/migration>` — <چه چیزی>
- دست‌نخورده: <سیستم‌هایی که نباید تغییر کنند>
- دامنه‌ی اثر: <چه کسان دیگری از این استفاده می‌کنند>

## تصمیم‌ها
- <X> به‌جای <Y> — <دلیل>

## انتشار
- فلگ `<name>` · <مخاطب> · <درصد>

## راستی‌آزمایی
- [ ] R1,R2 → `<دستور>`
- [ ] R3 → دستی: <مراحل>
- [ ] سنجه → <داشبورد>

## سؤال‌های باز
- ؟ <سؤال> — مانع R<n>
```

## How to write each part

**Requirements use EARS.** Five patterns only, in their Persian form: «وقتی …، سیستم باید …» (event), «اگر …، آنگاه سیستم باید …» (error or edge condition), «تا وقتی …، سیستم باید …» (ongoing state), «هرجا … فعال است، سیستم باید …» (optional capability), and bare «سیستم باید …» (always true). The point is that each line collapses to a single testable claim with no ambiguity about trigger, scope or response — which is exactly what a coding agent needs and exactly what prose fails to give it. «باید» is mandatory — never «بهتر است» or «می‌تواند». Number them `R1..Rn`; everything downstream references those ids. If a requirement can't be phrased in one of these patterns, it isn't a requirement yet, it's a wish.

**Flows carry the sequence, Requirements carry the contract.** They overlap on purpose — the flow shows a human how the pieces connect, the requirements give the agent something to test. Keep flows few — the happy path plus the ones that actually matter; a large update may need three or four.

**«نقشه‌ی تغییرات» (Change Map) is the blast radius, not a task list.** File paths and one clause each, no verbs like «پیاده‌سازی کن». The «دست‌نخورده» (Untouched) line is the highest-value line in the whole document: agents over-build, and naming the systems that must not change prevents more damage than any amount of positive instruction. Fill it from an actual repo read, never from guesswork.

**Copy means the literal string.** Write the button text and the error text, in the exact Persian the user will see. If you leave it out, the agent invents wording and you rewrite all of it later.

**Mark assumptions.** Anything not backed by a ticket, a number or a direct observation gets `~فرض:`. Product specs quietly promote guesses to facts, and then the whole build rests on one.

**Delete empty sections.** An empty section is worse than a missing one — «نامشخص» and «ندارد» read as instructions to an agent. If «انتشار» has nothing real in it, remove the heading.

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

- Written in simple, fluent Persian; English only for identifiers in backticks
- Around the line limit for its mode (200 for full; a little over is fine) — and one update is still one file
- Every requirement is one EARS pattern with an id
- «دست‌نخورده» names at least one thing
- Every «راستی‌آزمایی» line maps to at least one `R` id
- No banned words, no empty sections, no «نامشخص»
- Every unproven claim carries `~فرض:`
- Open questions that block a requirement say which one
