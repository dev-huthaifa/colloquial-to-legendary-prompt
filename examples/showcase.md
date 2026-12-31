# Showcase Examples: Intent-to-Execution Transformations (v2.0)

These examples demonstrate **Intent Understanding**, **Assumption Control**, **Technical Relevance Filtering**, **Adaptive Blueprints**, and **Context Safety** across real Arabic dialects.

---

## Example 1: Networking / MikroTik QoS (Yemeni Dialect)

### 🗣️ User's Casual Input
> "اشتيك تزبط لي مايكروتك حقي فيه 180 مشترك على ستارلينك، ذلحين البنج يرتفع قوي وقت الزحمة والألعاب تقطع، بس لا تفصل النت على الناس"

### 🧠 Intent & Assumption Breakdown
- **Archetype:** Infrastructure / Networking (`Archetype 4`)
- **Confirmed:** MikroTik router, ~180 users, Starlink WAN, gaming ping spikes during peak load, zero-downtime constraint.
- **Inferred:** Hotspot/NAT setup; needs backup + rollback before applying rules.
- **Unknown (Worth Noting):** RouterOS version (6.x vs 7.x) and exact peak/floor WAN speeds.
- **Relevant Technical Focus:** `Queue Tree`, `PCQ fair queuing`, `Mangle packet marking`, `Bufferbloat control` *(zero unrelated buzzwords like Kubernetes or SQL)*.

### 🏆 Generated Adaptive Prompt
```markdown
### 🎯 Operational Objective
Stabilize gaming latency and prevent peak-hour packet loss for ~180 concurrent users on a Starlink-fed MikroTik router without disconnecting active sessions.

### 🌐 Confirmed Environment & Constraints
- **Platform:** MikroTik RouterOS (verify v6.x vs v7.x before choosing queue type: `default-small` vs `fq_codel`)
- **Scale / Link:** ~180 active users over variable-bandwidth Starlink WAN
- **Safety Constraint:** Zero service interruption during deployment; keep admin/Winbox access protected

### 🛡️ Execution & Rollback Plan
1. **Backup First:** Run `/system backup save name=pre-qos-backup` and `/export file=pre-qos-config`.
2. **Traffic Classification & Shaping:** Separate gaming/DNS/ACK traffic from bulk downloads using Mangle rules + Queue Tree with PCQ per-user fairness, capping parent limits below Starlink saturation to eliminate bufferbloat.
3. **Validation:** Monitor continuous ping to `1.1.1.1` and queue drop counters under load.
4. **Instant Rollback:** Provide exact disable/restore commands if latency worsens.
```

---

## Example 2: Concurrency Crash & Duplicate Orders (Gulf Dialect)

### 🗣️ User's Casual Input
> "ياخي التطبيق عندي لما يدخلون ناس كثير يضرب كراش والطلب يتكرر مرتين، ابغاك تشوف له حل جذري وما يضيع بيانات العملاء"

### 🧠 Intent & Assumption Breakdown
- **Archetype:** Bug, Crash & Performance RCA (`Archetype 1`)
- **Confirmed:** Crashes under high load, duplicate order creation, strict zero-data-loss requirement.
- **Relevant Technical Focus:** `Race condition mitigation`, `Idempotency keys`, `ACID transactions & Rollback`, `Connection pooling`.

### 🏆 Generated Adaptive Prompt
```markdown
### 🎯 Objective
Diagnose and eliminate application crashes and duplicate order submissions under concurrent traffic spikes while guaranteeing zero customer data loss.

### 🔍 Observed Symptom & Confirmed Evidence
- **Symptom:** Duplicate orders are created and the service crashes during concurrent traffic spikes.
- **Scope:** Order creation endpoint, database transaction layer, and connection pool config in the current workspace.

### ⚖️ Assumptions & Open Unknowns
- **Confirmed:** Duplicate records must be prevented; existing customer data must never be lost.
- **Inferred:** Inspect actual backend framework and DB driver from repository manifests before writing code.

### 🛡️ Fix & Verification Constraints
1. Identify the exact race condition and crash root cause before editing.
2. Focus strictly on: `Idempotency-Key enforcement`, `ACID database transactions with rollback`, `Row-level locking`, and `Connection pool limits`.
3. Add a concurrent request test simulating parallel submissions of the same order to verify zero duplicates.
```

---

## Example 3: Quick Surgical Fix — Anti-Overengineering Check (Egyptian Dialect)

### 🗣️ User's Casual Input
> "الزرار بتاع الحفظ في صفحة البروفايل لونه مش باين في الوضع الليلي، غيره خليه واضح"

### 🧠 Intent & Assumption Breakdown
- **Archetype:** Quick / Surgical Task (`Archetype 5`)
- **Relevant Technical Focus:** `WCAG AA contrast` *(no bloated 5-section enterprise prompt!)*.

### 🏆 Generated Compact Prompt
```markdown
**Task:** Fix the Save button's text/background contrast in Dark Mode on the Profile page so it meets WCAG AA readability.
**Target:** Profile page Save button styles (locate exact component in repo).
**Constraints:** Change only the dark-mode button color tokens; do not refactor unrelated styles; verify contrast in both light and dark themes.
```

---

## Example 4: Ambiguous Request — Clarity Gate in Action

### 🗣️ User's Casual Input
> "ظبط لي المشروع عشان فيه مشاكل"

### 🧠 Decision
- **Unknown (Blocker):** Zero actionable target—unclear whether the issue is a bug, UI polish, performance, or deployment.
- **Action:** Do **NOT** invent a fake prompt. Pause and ask 2 quick Arabic questions:
  1. المشكلة الحالية في **أخطاء/كراش بالكود**، أم **بطء الأداء**، أم **شكل الواجهة**؟
  2. هل في **صفحة معينة أو رسالة خطأ** ظهرت لك تقدر ترسلها؟
