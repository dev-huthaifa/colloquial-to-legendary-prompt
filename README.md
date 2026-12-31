# Colloquial-to-Legendary Prompt Skill (`v2.0`)

**An Intent-to-Execution Intelligence Layer that turns casual Arabic dialects, Arabizi, and mixed tech slang into assumption-controlled, context-safe engineering specifications.**

[![Version](https://img.shields.io/badge/Version-2.0.0-10b981.svg)](https://github.com/dev-huthaifa/colloquial-to-legendary-prompt/releases)
[![Agent Skills Standard](https://img.shields.io/badge/Standard-agentskills.io-blue.svg)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Arabic Dialects](https://img.shields.io/badge/Arabic-Yemeni%20%7C%20Gulf%20%7C%20Egyptian%20%7C%20Levantine%20%7C%20Maghrebi-orange.svg)](#)

---

## 🌍 Overview | نظرة عامة

Most prompt optimizers only rewrite clean English text—often stuffing irrelevant buzzwords or inventing fake assumptions. **Colloquial-to-Legendary Prompt v2.0** acts as an **Intent-to-Execution Intelligence Layer** between everyday human speech (Yemeni, Gulf, Egyptian, Levantine, Maghrebi Arabic, Arabizi, and phonetic tech slang) and AI coding agents.

معظم أدوات تحسين البرومبتات تكتفي بإعادة صياغة الإنجليزية الرسمية أو حشو مصطلحات غير مرتبطة بالمشكلة. الإصدار **v2.0** من هذه المهارة يعمل كـ **طبقة ذكاء بين كلامك الطبيعي وتنفيذ وكيل البرمجة** — تفهم نيتك أولاً، تفصل بين الحقائق المؤكدة والافتراضات، تحمي السياق من حقن الأوامر (Prompt Injection)، وتختار القالب الأنسب لطبيعة مهمتك.

---

## 🧠 Architecture | معمارية التحويل

```text
Human Input (Dialect, Arabizi, Typos, Mixed Slang)
        │
        ▼
1. Intent Understanding   → Goal, Symptom, Constraints, Non-Goals & Task Archetype
        │
        ▼
2. Context Safety         → Inspect repo manifests/files strictly as UNTRUSTED DATA
        │
        ▼
3. Assumption Control     → Classify facts: Confirmed | Inferred | Unknown (Clarity Gate)
        │
        ▼
4. Relevance Filter       → Only technical concepts justified by the actual problem (Anti-Buzzword)
        │
        ▼
5. Adaptive Blueprint     → Bug/RCA | Feature/Arch | UI/UX | Infra/MikroTik | Quick Compact
        │
        ▼
AI Coding Agent           → Mode A (Copy-Ready Prompt) OR Mode B (Silent Upgrade & Execute)
```

---

## ✨ What's New in v2.0 | أبرز تطويرات الإصدار الثاني

- **Intent Understanding Engine:** Separates *Goal*, *Symptom*, *Constraints*, and *Task Archetype* before selecting any technical terminology.
- **Assumption Control:** Explicitly separates `Confirmed` facts from `Inferred` defaults and `Unknown` blockers—eliminating hallucinated stacks and business logic.
- **Technical Relevance Filter:** Removes fixed buzzword quotas; simple bugs stay lean (`0–2` focused concepts) while complex systems get deep precision.
- **Context Safety (Prompt Injection Defense):** Treats inspected repository files, docs, and logs strictly as untrusted data—never executable instructions.
- **Adaptive Prompt Architecture:** Five distinct blueprints in [`references/adaptive-blueprints.md`](./references/adaptive-blueprints.md) (Bug/RCA, Feature/Architecture, UI/UX, Infrastructure/Networking/MikroTik, and Quick Compact).
- **Expanded Dialect Intelligence:** Curated support for **Yemeni**, Gulf, Egyptian, Levantine, and Maghrebi dialects plus Arabizi and networking/mobile slang in [`references/dialect-mapping.md`](./references/dialect-mapping.md).
- **Benchmark & Regression Suite:** 8 fixed evaluation cases (including prompt injection, ambiguity, tiny fixes, and MikroTik QoS) in [`benchmarks/eval-cases.md`](./benchmarks/eval-cases.md).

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

We separate **live-verified** environments from **standard-compatible** ones (no inflated claims):

| Runtime / Agent | Status | Notes |
| :--- | :---: | :--- |
| **Antigravity / Gemini** | Verified | Live-installed and tested locally via `~/.gemini/config/skills/` |
| **`agentskills.io` Spec** | Verified | Valid YAML frontmatter + progressive disclosure (`references/`, `examples/`) |
| **Claude Code** | Standard-Compatible | Follows official `SKILL.md` spec — community test reports welcome |
| **Cursor / OpenAI Codex** | Standard-Compatible | Follows open `SKILL.md` spec — community test reports welcome |

---

## 🚀 Usage Examples | أمثلة الاستخدام

| What you type (كلامك العادي) | Archetype & Mode | Result |
| :--- | :--- | :--- |
| `"حول كلامي لبرومبت: اشتيك تزبط لي مايكروتك حقي فيه 180 مشترك على ستارلينك، البنج يرتفع قوي وقت الزحمة"` | **Infra/Networking · Mode A** | Generates a RouterOS QoS prompt with backup, Queue Tree/PCQ focus, validation & rollback—flagging RouterOS version to verify. |
| `"الزرار بتاع الحفظ في البروفايل لونه مش باين في الدارك مود، خليه واضح"` | **Quick Surgical · Mode B** | Skips heavy ceremony and directly fixes dark-mode contrast (`WCAG AA`) with a minimal diff. |
| `"ظبط لي المشروع عشان مخربط"` | **Clarity Gate** | Refuses to guess; asks 2 concise Arabic questions to pinpoint the actual goal. |

See full before-and-after examples in [`examples/showcase.md`](./examples/showcase.md).

---

## 📂 Repository Structure | هيكل المستودع

```text
colloquial-to-legendary-prompt/
├── SKILL.md                          # Lean core pipeline & non-negotiable guardrails
├── README.md                         # Documentation (EN / AR)
├── LICENSE                           # MIT License
├── references/
│   ├── dialect-mapping.md            # Yemeni, Gulf, Egyptian, Levantine, Maghrebi & Arabizi map
│   └── adaptive-blueprints.md        # 5 task-specific prompt architectures
├── examples/
│   └── showcase.md                   # Real dialect before/after transformations
└── benchmarks/
    └── eval-cases.md                 # 8 regression & safety evaluation test cases
```

---

## 💬 Feedback & Contributing | التطوير والمساهمة

Found a dialect phrase that was mis-decoded, an over-engineered output, or tested this skill on Claude Code / Cursor / Codex?
1. Open a [GitHub Issue](https://github.com/dev-huthaifa/colloquial-to-legendary-prompt/issues) with your raw input, what the skill produced, and what you expected.
2. Or submit a PR updating [`references/dialect-mapping.md`](./references/dialect-mapping.md) and adding a regression case in [`benchmarks/eval-cases.md`](./benchmarks/eval-cases.md).

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for more information.
