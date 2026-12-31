# Adaptive Prompt Architecture Blueprints

Choose the blueprint that matches the **Task Archetype** detected in Stage 1. Never force a heavy multi-section manifesto onto a small surgical task, and never apply a UI template to a database or networking incident.

---

## Archetype 1: Bug, Crash, or Performance RCA
Use for: crashes, exceptions, broken flows, slow queries, memory leaks, race conditions.

```markdown
### 🎯 Objective
Diagnose and resolve [exact broken behavior] without introducing regressions.

### 🔍 Observed Symptom & Confirmed Evidence
- **Symptom:** [What happens vs. what should happen]
- **Scope / Environment:** [Verified stack, files, or runtime]
- **Preserved Evidence:** [Verbatim stack trace / error output / paths, if provided]

### ⚖️ Assumptions & Open Unknowns
- **Confirmed:** [Facts from user/repo]
- **Inferred:** [Minimal defaults, if any]

### 🛡️ Fix & Verification Constraints
1. Identify the root cause before editing code (no guess-and-patch).
2. Focus strictly on: `[1–3 directly relevant technical concepts]`.
3. Add or run a targeted regression check verifying the bug cannot recur.
```

---

## Archetype 2: Feature, Backend, or Architecture Build
Use for: new features, APIs, database changes, refactoring, auth, concurrency.

```markdown
### 🎯 Objective
Implement [concrete feature / architectural change] in [verified project stack].

### 📋 Requirements & Boundaries
- **Confirmed Requirements:** [Explicit user goals]
- **Inferred Defaults:** [Sensible engineering defaults—flag clearly]
- **Out of Scope / Non-Goals:** [What NOT to touch or over-engineer]

### 🔑 Relevant Technical Focus
- `[Only concepts directly required by the feature]`

### ✅ Acceptance Criteria & Verification
1. [Testable functional outcome 1]
2. [Edge-case / error-handling / security check]
3. [Build, lint, or test command to verify]
```

---

## Archetype 3: UI / UX & Visual Design
Use for: web pages, dashboards, mobile screens, cards, printable documents, RTL layouts.

```markdown
### 🎯 Design Objective
Design and build [screen / component / document] for [target audience & purpose].

### 🎨 Aesthetic & Layout Direction
- **Visual Tone:** [Intentional direction—no generic AI purple gradients or cookie-cutter cards]
- **Typography & Direction:** [Explicit RTL/LTR support, clean Arabic font pairing, tabular numerals if numeric]
- **Interactive States:** [Real working state: tabs, validation, loading lock, empty/error states]

### 🛡️ Quality Floor
- Mobile-first responsiveness, WCAG AA contrast, visible keyboard focus, zero dead handlers.

### ⚙️ Deliverable
[Exact component/files to create or update + visual verification step]
```

---

## Archetype 4: Infrastructure, Networking & DevOps (e.g., MikroTik, Linux, Docker, CI)
Use for: RouterOS QoS, firewall rules, server setup, Docker, deployment pipelines.

```markdown
### 🎯 Operational Objective
Configure / troubleshoot [target system, e.g., MikroTik RouterOS 6.x Hotspot QoS].

### 🌐 Confirmed Environment & Constraints
- **Platform / Version:** [Confirmed OS/version, e.g., RouterOS 6.x / Ubuntu 24.04]
- **Scale / Link Profile:** [User count, WAN speed, or traffic profile—state clearly if inferred]
- **Non-Negotiable Safety Rules:** [e.g., Do not lock out admin access; backup before applying]

### 🛡️ Execution & Rollback Plan
1. **Backup Command:** [Exact pre-change backup command]
2. **Configuration Steps:** [Focused, minimal rules directly solving the bottleneck]
3. **Validation Checks:** [Exact commands/metrics to confirm improvement]
4. **Instant Rollback:** [Exact commands to revert cleanly if latency/errors spike]
```

---

## Archetype 5: Quick / Surgical Task (Compact Mode)
Use for: tiny copy fixes, single-line CSS tweaks, renaming, quick questions, simple scripts.

```markdown
**Task:** [One clear sentence stating the exact change]
**Target:** `[exact file or component]`
**Constraints:** Keep the diff minimal; do not refactor unrelated code; verify [single check].
```
