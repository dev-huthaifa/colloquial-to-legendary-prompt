# Multi-Dialect Arabic & Tech Slang Reference

Curated, high-signal mapping for decoding everyday Arabic dialects (**Yemeni**, **Gulf/Saudi**, **Egyptian**, **Levantine**, **Maghrebi**), **Arabizi**, and phonetic tech slang.

> **Relevance Rule:** Never dump every listed keyword into a prompt. Pick **only** the 1–4 technical concepts directly justified by the user's symptom and verified project stack.

---

## 1. Regional Dialect Intent Patterns

### A. Yemeni Dialect (اللهجة اليمنية)
Common phrasing patterns and engineering intents:
- **Request / Action verbs:** `اشتي` / `اشتيك` (I want / I want you to), `زبط` / `زبطه` (fix / configure properly), `سوّي` (build / make), `عدّل` (modify), `ذلحين` / `دحين` (right now), `حقي` (mine / my project).
- **Bugs & Failures:** `خربان` (broken), `ماشي` / `ما بش` / `ما فيش` (none / missing / not returning data), `فلت` / `يطفى` (crashes / disconnects / drops), `مخربط` (messy / broken layout or spaghetti code), `يعلق قوي` / `يتأخر قوي` (severe latency / hangs).
- **Networking / MikroTik / ISP (common local usage):** `النت يقطع` (packet loss / WAN drops), `البنج يرتفع` (latency spikes / bufferbloat), `الضغط قوي` (high concurrent load), `المشتركين كثير` (high hotspot user count), `وزّع السرعة بالعدل` (fair bandwidth sharing via PCQ / Queue Tree), `أولوية الألعاب` (low-latency gaming queue priority).
- **UI & Polish:** `مرتب` / `يواجه` / `فخم` (polished, credible UI), `ما يتلخبط العربي` (clean RTL/BiDi layout & typography).

### B. Gulf / Saudi Dialect (اللهجة الخليجية / السعودية)
- **Performance:** `يهنق`, `ثقيل مرة`, `يبطي`, `يعلق`, `يفتح بسرعة`
- **Bugs / Crashes:** `يطفي فجأة`, `يضرب كراش`, `ما يشتغل`, `يطلع لي كلام أحمر`
- **UI / UX:** `فخم`, `يفتح النفس`, `مو مكرر`, `شكله بشري`, `متناسق`, `يشتغل بالجوال`
- **Data / Scale:** `يتحمل ناس كثير`, `الطلب يتكرر`, `ما تضيع البيانات`

### C. Egyptian Dialect (اللهجة المصرية)
- **Performance:** `بيهنج`, `تقيل أوي`, `بياخد وقت`, `عايزه طيارة`
- **Bugs / Crashes:** `بيضرب إيرور`, `بيقفل لوحده`, `الشاشة بتبيض`, `باظ`, `مش شغال`
- **UI / UX:** `شكله شيك`, `مش شبه باقي المواقع`, `ناعم`, `شغال ع الموبايل`

### D. Levantine Dialect (اللهجة الشامية)
- **Performance:** `بيعلّق`, `بطيء كتير`, `تقيل`
- **Bugs / Crashes:** `عم يفصل`, `ضرب السيستم`, `طلع إيرور`, `مو شغال`
- **UI / UX:** `مرتب كتير`, `عصري`, `نظيف`

### E. Maghrebi Dialect (اللهجة المغاربية)
- **Performance:** `كيتبلوكا`, `ثقيل بزاف`, `كيعطل`
- **Bugs / Crashes:** `كيطيح`, `فيه باگ`, `ما خدامش`
- **UI / UX:** `زوين بزاف`, `پروفيسيونيل`, `متجاوب`

---

## 2. Intent-to-Candidate Technical Concepts (Filter Before Use!)

| Underlying Intent | Candidate Concepts (Select ONLY What Applies) |
| :--- | :--- |
| **Frontend Slowness / Lag** | `Core Web Vitals (LCP, INP)`, `Lazy loading`, `Code splitting`, `Memoization`, `Unnecessary re-renders` |
| **Backend / DB Slowness** | `Query indexing`, `N+1 query elimination`, `Caching`, `Pagination`, `Connection pooling` |
| **Crashes / Silent Failures** | `Root Cause Analysis (RCA)`, `Stack trace isolation`, `Unhandled exception/rejection`, `Null-safety`, `Error Boundary` |
| **Duplicate Actions / Traffic Spikes** | `Race condition mitigation`, `Idempotency keys`, `ACID transactions & Rollback`, `Row-level locking`, `Rate limiting` |
| **UI Craft & Arabic Layout** | `Editorial typography`, `Responsive mobile-first`, `Anti-AI-Slop`, `WCAG AA accessibility`, `RTL/BiDi isolation` |
| **Security & Privacy** | `OWASP Top 10`, `Input sanitization`, `Parameterized queries`, `IDOR / Access Control`, `HttpOnly/Secure cookies`, `AES-256-GCM` |
| **Networking / RouterOS / QoS** | `Queue Tree`, `PCQ fair queuing`, `Mangle packet marking`, `Bufferbloat control`, `MSS clamping`, `Rollback safety` |
| **Code Cleanup / Refactoring** | `Separation of concerns`, `Modular refactoring`, `SOLID principles`, `Dead code removal`, `Regression tests` |

---

## 3. Phonetic Arabic & Arabizi Normalization

| Phonetic / Arabizi Input | Normalized Technical Term |
| :--- | :--- |
| `سكل` / `سكيلز` / `سكلز` | Agent Skill (`SKILL.md`) |
| `برومت` / `برومبت` | Execution Prompt / Specification |
| `باك اند` / `فرونت اند` | Backend / Frontend |
| `داتابيز` / `داتا بيز` | Database Schema / Queries |
| `اي بي اي` / `اند بوينت` | REST / GraphQL API Endpoint |
| `كاش` / `تخزين مؤقت` | Caching Layer / Local Storage |
| `بنج` / `لاتنسي` / `كيو او اس` | Ping / Latency / QoS |
| `تست` / `تيست` / `تيستر` | Automated Testing / QA |
| `ديبلوي` / `ببلش` / `رفع` | Deployment / Release |
| `بوش` / `كوميت` / `برانش` / `بي ار` | Git Push / Commit / Branch / Pull Request |
| `3ashan` / `msh` / `lazem` / `el app` | Context connectors ("because", "not", "must", "the app") |
