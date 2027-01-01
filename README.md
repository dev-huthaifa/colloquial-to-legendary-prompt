# Colloquial-to-Legendary Prompt Skill (`v2.1`)

**An Intent-to-Execution Intelligence Layer that turns casual Arabic dialects, Arabizi, and mixed tech slang into accurate, assumption-controlled, context-safe engineering specifications.**

[![Version](https://img.shields.io/badge/Version-2.1.0-10b981.svg)](https://github.com/dev-huthaifa/colloquial-to-legendary-prompt/releases)
[![Agent Skills Standard](https://img.shields.io/badge/Standard-agentskills.io-blue.svg)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Arabic Dialects](https://img.shields.io/badge/Arabic-Yemeni%20%7C%20Gulf%20%7C%20Egyptian%20%7C%20Levantine%20%7C%20Maghrebi-orange.svg)](#)

---

## 🌍 Core Philosophy | الفلسفة الهندسية

> **Do not make the AI merely sound more professional at phrasing a request—make it more accurate at understanding what the human actually wants.**
>
> لا تجعل الذكاء الاصطناعي يبدو أكثر احترافية في صياغة الطلب فحسب؛ بل اجعله **أكثر دقة في فهم ما يريده الإنسان فعلاً** قبل لمس الكود.

Most prompt optimizers rewrite formal English text while stuffing unrelated buzzwords or inventing unconfirmed tech stacks. **Colloquial-to-Legendary Prompt v2.1** operates as an **Intent-to-Execution Intelligence Layer** for real-world developer speech across **Yemeni, Gulf, Egyptian, Levantine, and Maghrebi Arabic dialects**, **Arabizi**, and phonetic tech slang.

---

## 🧠 Architecture | معمارية التحويل

```text
Human Input (Dialect, Arabizi, Typos, Mixed Tech Slang)
        │
        ▼
1. Scope & Intent Engine  → Actionable task? Extract Goal, Symptom, Hard Constraints & Domain
        │
        ▼
2. Safe Context Grounding → Inspect repo manifests/storage/sync code as UNTRUSTED DATA
        │
        ▼
3. Epistemic Control      → Tag facts: Verified | Inferred | Unknown (Inspect-First / Clarity Gate)
        │
        ▼
4. Diagnosis → Relevance  → Symptom → Layer Diagnosis → 0..N strictly justified concepts
        │
        ▼
5. Adaptive Specification → Bug/Sync RCA | Feature/Arch | UI/UX | Infra/MikroTik | Quick Compact
        │
        ▼
AI Coding Agent           → Mode A (Copy-Ready Spec) OR Mode B (Silent Upgrade & Execute)
```

---

## ✨ Key Capabilities (`v2.1`) | القدرات الرئيسية

- **Precision Triggering:** Activates only on actionable engineering/design/ops tasks or explicit prompt-crafting requests—never hijacks normal Arabic chitchat or simple conceptual Q&A.
- **Symptom → Layer Diagnosis (Zero Buzzword Stuffing):** Treats slang like `"يهنق"` or `"ما يظهر عند بقية الأجهزة"` as *symptoms* requiring layer diagnosis first. Allows `0` extra keywords when plain analysis is cleaner.
- **Epistemic Control (`Verified` / `Inferred` / `Unknown`):** Never fabricates unconfirmed tools (e.g., never assumes `Firebase` or `Redis` on an offline system). Mandates read-only inspection first when local storage or sync mechanisms are unknown.
- **Engineering Realism:** Translates human wishes like `"بدون ما نخسر البيانات"` into verifiable mechanisms (pre-change backups, atomic transactions, idempotency, conflict resolution, and consistency tests) rather than impossible absolute slogans.
- **Context Safety (Prompt Injection Defense):** Treats repository files, comments, and logs strictly as untrusted data—never executable instructions.
- **Multi-Dialect Intelligence (Including Yemeni Sub-Dialects):** Curated mapping for Yemeni (Sana'ani, Taizzi, Adeni, Hadhrami), Gulf, Egyptian, Levantine, Maghrebi, and Arabizi in [`references/dialect-mapping.md`](./references/dialect-mapping.md).
- **10-Case Golden Benchmark Suite:** Includes hard offline multi-device synchronization, MikroTik QoS, prompt injection, tiny UI fixes, and negative-trigger tests in [`benchmarks/eval-cases.md`](./benchmarks/eval-cases.md).

---

## 📦 Installation | طريقة التثبيت

### 1. Using `skills` CLI
```bash
npx skills add dev-huthaifa/colloquial-to-legendary-prompt
```

### 2. Manual Installation
Copy the `colloquial-to-legendary-prompt` directory into your agent's skills path:
- **Antigravity / Gemini (Global):** `~/.gemini/config/skills/colloquial-to-legendary-prompt/`
- **Claude Code (Global):** `~/.claude/skills/colloquial-to-legendary-prompt/`
- **Project-Level (Team Shared):** `.agents/skills/colloquial-to-legendary-prompt/`

---

## 🔌 Agent Compatibility | حالة التوافق

We distinguish **live-verified** environments from **standard-compatible** ones:

| Runtime / Agent | Status | Notes |
| :--- | :---: | :--- |
| **Antigravity / Gemini** | Verified | Live-installed and tested locally via `~/.gemini/config/skills/` |
| **`agentskills.io` Spec** | Verified | Valid YAML frontmatter + progressive disclosure (`references/`, `examples/`) |
| **Claude Code** | Standard-Compatible | Follows official `SKILL.md` spec — community test reports welcome |
| **Cursor / OpenAI Codex** | Standard-Compatible | Follows open `SKILL.md` spec — community test reports welcome |

---

## 🚀 Flagship Examples | أمثلة واقعية

| Raw Input (كلام المستخدم) | How `v2.1` Handles It |
| :--- | :--- |
| `"ياخي عندي نظام سجناء يشتغل بدون نت، وأحياناً لما الموظف يضيف سجين ما تظهر بياناته عند بقية الأجهزة، أبغى تحل المشكلة بدون ما نخسر البيانات القديمة"` | **Offline Sync RCA:** Respects `"بدون نت"` (zero cloud/Firebase hallucination), mandates read-only inspection of current local DB & sync queue first, checks offline ID/conflict hazards, and enforces backup + multi-device convergence tests. |
| `"اشتيك تزبط لي مايكروتك حقي فيه 180 مشترك على ستارلينك، البنج يرتفع قوي وقت الزحمة"` | **Infra / Networking:** Flags RouterOS version (`6.x` vs `7.x`) to confirm, includes pre-change backup, Queue Tree/PCQ shaping, ping validation, and instant rollback. |
| `"الزرار بتاع الحفظ في البروفايل لونه مش باين في الدارك مود، خليه واضح"` | **Quick Surgical:** Outputs a compact 3-line WCAG AA contrast directive with `0` bloated buzzwords. |

See full outputs in [`examples/showcase.md`](./examples/showcase.md).

---

## 📂 Repository Structure | هيكل المستودع

```text
colloquial-to-legendary-prompt/
├── SKILL.md                          # Core pipeline, scope gate & epistemic rules
├── README.md                         # Documentation (EN / AR)
├── LICENSE                           # MIT License
├── references/
│   ├── dialect-mapping.md            # Yemeni, Gulf, Egyptian, Levantine, Maghrebi & symptom diagnosis
│   └── adaptive-blueprints.md        # 5 domain-adaptive specification blueprints
├── examples/
│   └── showcase.md                   # End-to-end transformations (including offline sync)
└── benchmarks/
    └── eval-cases.md                 # 10 golden regression & safety test cases
```

---

## 💬 Feedback & Contributing | التطوير والمساهمة

Found a dialect expression that was misread or tested the skill on another coding agent?
Open a [GitHub Issue](https://github.com/dev-huthaifa/colloquial-to-legendary-prompt/issues) with your raw input and expected behavior, or submit a PR adding a regression case to [`benchmarks/eval-cases.md`](./benchmarks/eval-cases.md).

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for more information.
