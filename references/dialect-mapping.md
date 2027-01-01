# Multi-Dialect Arabic & Symptom-to-Diagnosis Reference

Curated reference for decoding everyday Arabic dialects (**Yemeni**, **Gulf/Saudi**, **Egyptian**, **Levantine**, **Maghrebi**), **Arabizi**, and phonetic tech slang.

> **Critical Engineering Rule (Symptom ≠ Solution):**
> A dialect word like `"يهنق"` or `"خربان"` describes an **observed symptom**, NOT a specific tool. Always follow:
> **1. Decode Phrase (Symptom/Constraint) → 2. Diagnose Layer in Project → 3. Pick Only Justified Concepts (0 if none needed).**

---

## 1. Regional Dialect Intelligence

### A. Yemeni Dialect (اللهجة اليمنية — صنعاني، تعزي/إبي، عدني، حضرمي)
- **Intent & Request Verbs:**
  - `اشتي` / `اشتيك` / `شأ` (I want / I want you to)
  - `سبره` / `زبطه` / `صلحه` (configure / fix properly)
  - `ذلحين` / `دحين` (right now) · `فيسع` / `بالعجل` (fast / low latency)
  - `حقي` / `حقنا` (my / our system or project) · `قدو` / `قده` (it is already...)
- **Negation, Missing Data & Constraints:**
  - `ما بش` / `ما فيش` / `ماشي` (there is none / missing / returns empty)
  - `بدون نت` / `طافي النت` (strictly offline / local LAN / air-gapped — **never assume cloud!**)
  - `لا تعفسه` / `لا تخربه` (do not break working behavior / non-destructive change)
- **Failures, Sync & Performance Symptoms:**
  - `خربان` / `مخربط` / `معفوس` (broken behavior, corrupted state, or tangled layout/code)
  - `فلت` / `يفلت` / `يطفى` (crashes abruptly, drops session, or disconnects)
  - `يعلّق قوي` / `ثقيل قوي` / `يتأخر` (hangs or high latency — requires layer diagnosis first)
  - `ما يطلع عند البقية` / `ما يوصل للأجهزة الثانية` (multi-device state/replication mismatch)
- **Networking / MikroTik / ISP Context:**
  - `البنج يرتفع وقت الزحمة` (congestion-induced latency / bufferbloat)
  - `وزع السرعة بالعدل بين المشتركين` (per-user fair queuing — e.g., PCQ / Queue Tree)
  - `النت يقطع على الألعاب` (packet loss or bulk traffic starving real-time UDP packets)

### B. Gulf / Saudi Dialect (اللهجة الخليجية / السعودية)
- **Symptoms:** `يهنق` / `يعلق` (freezes), `ثقيل مرة` / `يبطي` (high latency), `يضرب كراش` / `يطفي فجأة` (crash), `الطلب يتكرر` (duplicate submission), `ما يظهر عند بقية الأجهزة` (sync/propagation failure).
- **Constraints & Goals:** `بدون ما نخسر البيانات القديمة` (data preservation & non-destructive migration), `فخم ومو مكرر` (distinctive UI craft), `يتحمل زحمة` (concurrency resilience).

### C. Egyptian Dialect (اللهجة المصرية)
- **Symptoms:** `بيهنج` / `تقيل أوي` (lag/freeze), `بيضرب إيرور` / `بيقفل لوحده` / `الشاشة بتبيض` (unhandled exception / white screen), `باظ` / `مش شغال` (broken flow), `مش مسمّع في باقي الأجهزة` (sync failure).
- **Goals:** `عايزه طيارة` (fast response), `شكله شيك ومش شبه قوالب الذكاء الاصطناعي` (bespoke UI), `شغال ع الموبايل` (mobile-first).

### D. Levantine Dialect (اللهجة الشامية)
- **Symptoms & Goals:** `بيعلّق` / `بطيء كتير` (freeze/slow), `عم يفصل` / `ضرب السيستم` (disconnect/crash), `مو شغال` (broken), `مرتب وعصري` (clean modern UI).

### E. Maghrebi Dialect (اللهجة المغاربية)
- **Symptoms & Goals:** `كيتبلوكا` / `كيعطل` / `ثقيل بزاف` (blocks/lags), `كيطيح` / `فيه باگ` / `ما خدامش` (crashes/buggy), `زوين وبروفيسيونيل` (polished UI).

---

## 2. Symptom → Diagnostic Layer → Candidate Concepts

Never attach all concepts below. First determine **which layer** owns the problem:

| User Symptom / Constraint | Step 1: What to Diagnose First | Step 2: Candidate Concepts (Pick ONLY Matching Layer) |
| :--- | :--- | :--- |
| **"يهنق / يعلق / كيتبلوكا"** (Hangs / Slow) | Is it UI rendering, heavy file upload, slow API/DB query, or network saturation? | *UI:* `Main-thread blocking`, `Memoization` · *DB:* `Query plan / Indexing`, `N+1 queries` · *Network:* `Queue shaping / Bufferbloat` |
| **"ما يظهر عند بقية الأجهزة بدون نت"** (Offline multi-device mismatch) | How are devices connected (LAN server, P2P, file/USB sync)? What local DB & sync queue exist? | `Offline-first synchronization`, `Local outbox/sync queue`, `Conflict resolution (timestamps/UUID/versioning)`, `LAN replication`, **NO cloud assumptions** |
| **"الطلب يتكرر / لخبطة وقت الزحمة"** (Duplicates under load) | Is double-submit happening on UI button, API retry, or concurrent DB write? | `UI submit lock`, `Idempotency keys`, `Atomic DB transactions`, `Row/optimistic locking` |
| **"بدون ما نخسر البيانات القديمة"** (Protect existing data) | Where does live data reside and how are migrations/writes executed? | `Pre-change backup & restore check`, `Non-destructive migration`, `Transactional rollback`, `Record consistency verification` |
| **"يضرب كراش / الشاشة بتبيض"** (Crash / White screen) | Check exact stack trace, null/undefined boundary, or OOM/resource leak. | `Root Cause Analysis (RCA)`, `Unhandled exception handling`, `Error Boundary`, `Regression test` |
| **"فخم / مو مكرر / ما يتلخبط العربي"** (Polished Arabic UI) | Check target platform (Web/Mobile/PDF) and RTL/LTR content mix. | `Intentional typography`, `Responsive layout`, `RTL/BiDi isolation`, `WCAG AA contrast` |

---

## 3. Phonetic Arabic & Arabizi Normalization

| Phonetic / Arabizi Input | Normalized Meaning |
| :--- | :--- |
| `سكل` / `سكيلز` / `برومت` | Agent Skill (`SKILL.md`) / Execution Prompt |
| `باك اند` / `فرونت اند` | Backend / Frontend |
| `داتابيز` / `لوكال ستورج` | Database / Local Storage |
| `سينك` / `مزامنة` / `اوفلاين` | Data Synchronization / Offline-First |
| `اي بي اي` / `اند بوينت` | API Endpoint |
| `بنج` / `لاتنسي` / `كيو او اس` | Ping / Latency / QoS |
| `تست` / `تيست` / `ديبلوي` | Automated Test / Deployment |
| `بوش` / `كوميت` / `برانش` / `بي ار` | Git Push / Commit / Branch / Pull Request |
| `3ashan` / `msh` / `lazem` / `bidoun net` | "because" / "not" / "must" / "offline (without internet)" |
