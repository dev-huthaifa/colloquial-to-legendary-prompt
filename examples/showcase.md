# Showcase Examples: Intent-to-Execution Transformations (`v2.1`)

These examples illustrate **Intent Understanding**, **Verified / Inferred / Unknown Epistemic Control**, **Symptom-to-Layer Diagnosis**, **Realistic Engineering Controls** (no fake absolute guarantees), and **Adaptive Blueprints**.

---

## Example 1 (Flagship Hard Case): Offline Multi-Device Sync Without Cloud Hallucination

### 🗣️ User's Casual Input
> "ياخي عندي نظام سجناء يشتغل بدون نت، وأحياناً لما الموظف يضيف سجين ما تظهر بياناته عند بقية الأجهزة، أبغى تحل المشكلة بدون ما نخسر البيانات القديمة."

### 🧠 Intent & Epistemic Analysis
- **Domain:** Bug / Offline Synchronization & Data Integrity RCA (`Archetype 1`)
- **Goal:** Ensure newly added prisoner records reliably propagate across all local devices while preserving every existing historical record.
- **Hard Constraints:**
  1. **Strictly Offline (`يشتغل بدون نت`):** System operates without internet (e.g., local LAN server, peer-to-peer sync, or local database replication). **Do NOT hallucinate cloud services like Firebase, Supabase, or AWS.**
  2. **Data Preservation (`بدون ما نخسر البيانات القديمة`):** Non-destructive investigation and fix; zero unbacked schema/data mutations.
- **Epistemic Breakdown:**
  - `Verified:` Offline environment; multi-device setup; intermittent missing record propagation on add; existing records must be preserved.
  - `Unknown (Must Inspect First in Repo):` Actual local database engine (SQLite, Room, PostgreSQL on LAN, IndexedDB, etc.), current sync transport (LAN REST/WebSocket, shared DB, P2P, manual sync queue), ID generation strategy, and conflict-resolution rules.

### 🏆 Generated Adaptive Execution Prompt
```markdown
### 🎯 Objective
Diagnose and fix intermittent multi-device record synchronization failures when adding new prisoner records in an offline environment, while strictly preserving all existing local and historical records.

### 🔍 Observed Symptom & Hard Constraints
- **Symptom:** Newly created prisoner records on one device intermittently fail to appear on peer devices.
- **Offline Constraint (Non-Negotiable):** The system runs completely offline (no internet). Do not introduce cloud dependencies (no Firebase, external SaaS, or internet-bound queues).
- **Data Safety Constraint:** Do not run destructive migrations, table drops, or unverified sync overwrites against existing data.

### ⚖️ Epistemic Status (`Verified` vs. `Inspect First`)
- **Verified:** Multi-device offline workflow; intermittent propagation failure on record creation.
- **Unknown — Inspect in Step 1 Before Any Code Edit:**
  1. Current storage engine (local embedded DB vs. LAN database server).
  2. Existing sync transport & trigger mechanism (outbox queue, polling, LAN push, delta timestamps, or peer sync).
  3. Primary key / ID generation (auto-increment integer collisions across offline devices vs. UUID/ULID) and clock-skew handling.

### 🛡️ Investigation, Fix & Data-Preservation Plan
1. **Read-Only Discovery First:** Trace the "Add Prisoner" write path, local persistence layer, and sync/replication module; document the exact failure mode (e.g., silent sync queue drop, ID collision, uncommitted transaction, stale timestamp filter, or LAN timeout).
2. **Data Protection Controls:** Require a verified local database backup/snapshot procedure and read/write transaction atomicity before testing or applying any sync state changes.
3. **Targeted Sync Fix:** Ensure durable local write + retryable sync outbox, deterministic conflict/duplicate handling (idempotent record IDs), and explicit sync failure surfacing instead of silent drops.
4. **Verification Suite:** Write automated integration tests simulating:
   - Adding records across multiple offline nodes concurrently (including temporary LAN disconnection and reconnection).
   - Verifying 100% record convergence and confirming pre-existing historical records remain intact and unmodified.
```

---

## Example 2: Networking / MikroTik QoS (Yemeni Dialect)

### 🗣️ User's Casual Input
> "اشتيك تزبط لي مايكروتك حقي فيه 180 مشترك على ستارلينك، ذلحين البنج يرتفع قوي وقت الزحمة والألعاب تقطع، بس لا تفصل النت على الناس"

### 🧠 Intent & Epistemic Analysis
- **Domain:** Infrastructure / Networking (`Archetype 4`)
- **Verified:** MikroTik router, ~180 users, Starlink WAN, peak-hour latency spikes, no active session disconnects allowed.
- **Unknown (Inspect/Confirm):** RouterOS version (`v6.x` vs `v7.x`) and actual Starlink min/max throughput.

### 🏆 Generated Adaptive Prompt
```markdown
### 🎯 Operational Objective
Reduce peak-hour gaming latency spikes (bufferbloat) for ~180 users on a Starlink-fed MikroTik router without dropping active sessions.

### 🌐 Environment & Unknowns to Confirm
- **Confirmed:** MikroTik router, ~180 users, variable Starlink WAN, live production traffic.
- **Confirm Before Applying:** RouterOS version (`6.x` queue types vs `7.x` `fq_codel`) and measured WAN floor/ceiling speeds.

### 🛡️ Execution & Rollback Plan
1. **Backup First:** `/system backup save name=pre-qos` and `/export file=pre-qos`.
2. **Traffic Shaping:** Classify real-time gaming/DNS/ACK packets separately from bulk downloads via Mangle + Queue Tree with PCQ per-user fairness, keeping parent ceiling safely below Starlink saturation.
3. **Validation:** Continuous ping check (`1.1.1.1`) and queue drop monitoring during peak load.
4. **Instant Rollback:** Exact commands to disable new scheduler/queues and restore previous parent limits immediately if latency degrades.
```

---

## Example 3: Concurrency Crash & Duplicate Orders (Gulf Dialect — Realistic Controls)

### 🗣️ User's Casual Input
> "ياخي التطبيق عندي لما يدخلون ناس كثير يضرب كراش والطلب يتكرر مرتين، ابغاك تشوف له حل جذري وما يضيع بيانات العملاء"

### 🏆 Generated Adaptive Prompt
```markdown
### 🎯 Objective
Diagnose and resolve concurrent traffic crashes and duplicate order creation while enforcing verifiable transaction and data-recovery controls.

### 🔍 Observed Symptom & Epistemic Status
- **Verified Symptom:** Duplicate order creation and service crashes under concurrent load.
- **Inspect First:** Locate the actual order controller, DB transaction wrapper, retry middleware, and connection pool settings in the repository (do not assume unverified DB engines).

### 🛡️ Fix & Verifiable Data-Integrity Controls
1. **Root Cause Isolation:** Pinpoint the unguarded race window and crash stack trace before modifying code.
2. **Integrity Mechanisms:** Enforce atomic database transactions with rollback on partial failure, API-level idempotency keys (plus UI submit locking), and safe connection-pool bounds.
3. **Verification:** Run parallel request tests submitting identical orders concurrently to verify single-record creation, clean error handling, and record consistency before and after failure injection.
```

---

## Example 4: Tiny UI Tweak — Anti-Overengineering (Egyptian Dialect)

### 🗣️ User's Casual Input
> "الزرار بتاع الحفظ في صفحة البروفايل لونه مش باين في الوضع الليلي، غيره خليه واضح"

### 🏆 Generated Compact Prompt (`0` Extra Buzzwords)
```markdown
**Task:** Fix the Save button color contrast in Dark Mode on the Profile page so text and background are clearly legible (WCAG AA).
**Target:** Locate the Profile page Save button component/styles in the workspace.
**Constraints:** Modify only the dark-mode button tokens; do not touch unrelated layout or components; verify both light and dark themes.
```
