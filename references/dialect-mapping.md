# Arabic Dialect & Tech Slang Mapping Reference

This reference equips the agent to decode casual Arabic across major dialects (Gulf/Saudi, Egyptian, Levantine, Maghrebi), Arabizi, and phonetic English tech terms into **precise software engineering root keywords**.

---

## 1. Multi-Dialect Intent & Keyword Dictionary

### Performance & Speed (الأداء والسرعة)
- **Gulf / Saudi:** `يهنق`, `ثقيل مرة`, `يبطي`, `يعلق`, `يفتح بسرعة`
- **Egyptian:** `بيهنج`, `تقيل أوي`, `بياخد وقت`, `عايزه طيارة`
- **Levantine:** `بيعلّق`, `بطيء كتير`, `تقيل`
- **Maghrebi:** `كيتبلوكا`, `ثقيل بزاف`, `كيعطل`
- **→ Formal Root Keywords:** `Latency reduction`, `Core Web Vitals (LCP, INP, CLS)`, `Code splitting`, `Lazy loading`, `Memoization`, `Database query indexing`, `N+1 query elimination`, `Caching (Redis / SWR)`.

### Crashes, Bugs & Debugging (الأعطال والأخطاء)
- **Gulf / Saudi:** `يطفي فجأة`, `يضرب كراش`, `ما يشتغل`, `يطلع لي كلام أحمر`
- **Egyptian:** `بيضرب إيرور`, `بيقفل لوحده`, `الشاشة بتبيض`, `باظ`
- **Levantine:** `عم يفصل`, `ضرب السيستم`, `طلع إيرور`
- **Maghrebi:** `كيطيح`, `فيه باگ`, `ما خدامش`
- **→ Formal Root Keywords:** `Root Cause Analysis (RCA)`, `Stack trace inspection`, `Unhandled Promise/Exception`, `React Error Boundary`, `Memory leak detection`, `Race condition mitigation`, `Deterministic reproduction`.

### UI/UX & Visual Craft (التصميم والواجهات)
- **Gulf / Saudi:** `فخم`, `يفتح النفس`, `مو مكرر`, `شكله بشري`, `متناسق`, `يشتغل بالجوال`
- **Egyptian:** `شكله شيك`, `مش شبه باقي المواقع`, `ناعم`, `شغال ع الموبايل`
- **Levantine:** `مرتب كتير`, `عصري`, `نظيف`
- **Maghrebi:** `زوين بزاف`, `پروفيسيونيل`, `متجاوب`
- **→ Formal Root Keywords:** `Editorial typography`, `Swiss grid alignment`, `Anti-AI-Slop design`, `Intentional whitespace`, `Micro-interactions`, `Responsive mobile-first layout`, `WCAG AA accessibility`, `RTL/BiDi mirroring`.

### Security & Data Protection (الأمان وحماية البيانات)
- **Common Slang:** `ما ينسرق`, `محمي`, `أمان`, `لا حد يخترقه`, `البيانات ما تضيع`
- **→ Formal Root Keywords:** `OWASP Top 10 hardening`, `Input sanitization`, `Parameterized queries`, `IDOR & Broken Access Control prevention`, `HttpOnly/Secure/SameSite cookies`, `Rate limiting`, `ACID transactions & Rollback`.

### Scale & Concurrency (الضغط والتزامن)
- **Common Slang:** `يتحمل ناس كثير`, `لو ضغطوا مع بعض`, `ما يتكرر الطلب`, `زحمة مستخدمين`
- **→ Formal Root Keywords:** `High concurrency`, `Load & stress testing`, `Row-level locking (SELECT FOR UPDATE)`, `Idempotency keys`, `Connection pooling`, `Exponential backoff with jitter`.

### Architecture & Maintainability (الهيكلة ونظافة الكود)
- **Common Slang:** `رتب الكود`, `ملخبط`, `أقدر أعدل عليه بعدين`, `نظفه`, `فصل الملفات`
- **→ Formal Root Keywords:** `Clean Architecture`, `SOLID principles`, `Separation of concerns`, `Modular decomposition`, `DRY`, `Safe incremental refactoring`.

---

## 2. Phonetic Arabic & Arabizi Normalization

| Phonetic / Arabizi Input | Normalized Technical Term |
| :--- | :--- |
| `سكل` / `سكيلز` / `skill` | Agent Skill (`SKILL.md`) |
| `برومت` / `برومبت` | Master / System Prompt |
| `باك اند` / `backend` | Backend API & Business Logic |
| `فرونت اند` / `frontend` | Frontend UI & Client State |
| `داتابيز` / `داتا بيز` | Database Schema / ORM / Queries |
| `اي بي اي` / `ربط` | REST / GraphQL / RPC API Integration |
| `كاش` / `تخزين مؤقت` | Caching Layer / Local Storage |
| `تست` / `تيست` / `فحص` | Automated Testing (Unit, Integration, E2E) |
| `ديبلوي` / `رفع` / `ببلش` | CI/CD & Production Deployment |
| `بوش` / `كوميت` / `برانش` | Git Push / Conventional Commit / Branch |
| `3ashan` / `msh` / `lazem` / `el app` | Context connectors ("because", "not", "must", "the app") |
