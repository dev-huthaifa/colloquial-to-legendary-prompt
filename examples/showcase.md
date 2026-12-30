# Showcase Examples: Casual Input → Legendary Prompt

---

## Example 1: Performance & Crash Issue (Gulf / Saudi Dialect)

### 🗣️ User's Casual Input
> "ياخي التطبيق عندي لما يدخلون ناس كثير يضرب كراش والطلب يتكرر مرتين، ابغاك تشوف له حل جذري وما يضيع بيانات العملاء"

### 🔑 Extracted Root Keywords
`High concurrency` · `Race condition` · `Idempotency keys` · `ACID transactions` · `Row-level locking` · `Connection pooling` · `Root Cause Analysis (RCA)`

### 🏆 Generated Legendary Master Prompt
```markdown
### 🎯 Role & Authority
Act as a Staff Backend & Reliability Engineer specializing in high-concurrency distributed systems and database integrity.

### 📌 Core Objective
Diagnose and eliminate duplicate order submissions and application crashes under concurrent traffic spikes, guaranteeing zero customer data loss.

### 🔑 Root Keywords & Technical Scope
- **Concepts:** `Race condition mitigation`, `Idempotency-Key enforcement`, `ACID database transactions`, `Row-level locking`, `Connection pool management`, `Graceful error handling`.

### 🛡️ Constraints & Quality Bar
1. Wrap all multi-step order/payment mutations in atomic database transactions with full rollback on partial failure.
2. Enforce idempotency at the API boundary so duplicate concurrent clicks/retries never create duplicate records.
3. Preserve all existing customer records and log structured diagnostics without leaking internal stack traces.

### ⚙️ Execution Plan
1. Inspect order creation endpoints, database connection config, and retry middleware.
2. Identify the exact race condition and unguarded critical sections.
3. Implement atomic locking, idempotency checks, and concurrency stress tests to verify zero duplicates under parallel load.
```

---

## Example 2: Frontend UI Request (Egyptian / Mixed Slang)

### 🗣️ User's Casual Input
> "عايز صفحة تسجيل دخول وحساب جديد بالرياكت شكلها فخم ومش شبه مواقع الذكاء الاصطناعي البنفسجية، وتشتغل ع الموبايل كويس"

### 🔑 Extracted Root Keywords
`React` · `Anti-AI-Slop` · `Editorial typography` · `Responsive mobile-first` · `Interactive form validation` · `WCAG AA accessibility` · `Micro-interactions`

### 🏆 Generated Legendary Master Prompt
```markdown
### 🎯 Role & Authority
Act as a Senior Design Engineer and Frontend Architect crafting distinctive, production-grade React interfaces.

### 📌 Core Objective
Build a responsive, fully interactive Sign-In and Sign-Up experience in React with a bespoke visual identity that avoids generic AI templates.

### 🔑 Root Keywords & Technical Scope
- **Concepts:** `Anti-AI-Slop aesthetic`, `Deliberate typography & 4-token palette`, `Mobile-first responsive layout`, `Client-side validation`, `Accessible focus & ARIA states`.

### 🛡️ Constraints & Quality Bar
1. Avoid cliché purple/indigo gradients, generic card shadows, and placeholder `onClick` handlers.
2. Wire full interactive state: tab/mode switching (Sign In / Sign Up), inline field validation, password visibility toggle, loading lock on submit, and clear actionable error states.
3. Ensure WCAG AA contrast, keyboard navigation, and seamless RTL/LTR support if Arabic text is used.

### ⚙️ Execution Plan
1. Define a compact 4-hex color system, typography pairing, and layout structure before coding.
2. Build the modular React components with clean state management and subtle feedback transitions.
3. Audit responsiveness across mobile and desktop viewports.
```
