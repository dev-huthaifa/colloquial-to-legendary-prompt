# Colloquial-to-Legendary Prompt Skill

**Turn casual Arabic dialects, Arabizi, and messy tech slang into senior-level, context-aware AI engineering prompts.**

[![Agent Skills Standard](https://img.shields.io/badge/Standard-agentskills.io-blue.svg)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Arabic Dialects](https://img.shields.io/badge/Arabic-Gulf%20%7C%20Egyptian%20%7C%20Levantine%20%7C%20Maghrebi-orange.svg)](#)

---

## 🌍 Overview | نظرة عامة

Most prompt optimizers only understand clean English. **Colloquial-to-Legendary Prompt** is an open-standard Agent Skill (`SKILL.md`) built specifically to decode natural, everyday Arabic dialects (Gulf/Saudi, Egyptian, Levantine, Maghrebi), Arabizi, and phonetic tech slang—mapping them to exact software engineering root keywords and assembling an authoritative Master Prompt.

معظم أدوات تحسين الأوامر تدعم الإنجليزية الفصحى فقط. هذه المهارة المفتوحة المصدر مصممة لفهم **الكلام العادي واللهجات العربية المختلفة** والمصطلحات التقنية المكتوبة بالعربي، وتحويلها تلقائياً إلى **برومبت هندسي احترافي** غني بالكلمات المفتاحية والمصدرية، مع ربطه بسياق مشروعك الحقيقي.

---

## ✨ Key Features | المميزات الرئيسية

- **Multi-Dialect & Arabizi Decoding:** Understands regional expressions (`يهنق`, `يضرب كراش`, `كيتبلوكا`, `فخم`, `3ashan`) and phonetic tech terms (`باك اند`, `داتابيز`, `سكل`, `برومت`).
- **Context-Aware Grounding:** Automatically inspects your project's manifest (`package.json`, `pubspec.yaml`, `pyproject.toml`) and rules (`AGENTS.md`, `CLAUDE.md`) so generated prompts match your real stack.
- **Zero-Placeholder Policy:** Never outputs incomplete templates like `[insert framework here]`. Every prompt is self-contained and ready to run.
- **Preservation Guardrails:** Keeps raw stack traces, file paths, URLs, and code snippets 100% intact.
- **Dual Operating Modes:**
  - **Mode A (Prompt Generator):** Outputs a clean, copy-ready Master Prompt when you ask to craft or improve a prompt.
  - **Mode B (Silent Upgrade & Execute):** Silently upgrades your casual request into a senior spec and executes it immediately when you ask to build or fix something.
- **Progressive Disclosure Architecture:** Keeps `SKILL.md` lean while offloading extensive dialect dictionaries to [`references/dialect-mapping.md`](./references/dialect-mapping.md).

---

## 📦 Installation | طريقة التثبيت

### 1. Using `skills` CLI (Claude Code, Cursor, Codex, etc.)
```bash
npx skills add dev-huthaifa/colloquial-to-legendary-prompt
```

### 2. Manual Installation (Antigravity / Claude Code / Any Agent)
Copy the `colloquial-to-legendary-prompt` folder into your global or project skills directory:

- **Antigravity (Global):** `~/.gemini/config/skills/colloquial-to-legendary-prompt/`
- **Claude Code (Global):** `~/.claude/skills/colloquial-to-legendary-prompt/`
- **Project-Level (Team Shared):** `.agents/skills/colloquial-to-legendary-prompt/`

---

## 🚀 Usage Examples | أمثلة الاستخدام

| What you type (كلامك العادي) | Mode Triggered | Result |
| :--- | :--- | :--- |
| `"حول كلامي لبرومبت: ابغا التطبيق يتحمل زحمة وما يضيع طلبات العملاء"` | **Mode A (Prompt Output)** | Extracts `High concurrency`, `Idempotency keys`, `ACID transactions` and outputs a complete Master Prompt ready to copy. |
| `"سوي لي صفحة دخول فخمة بالرياكت ومو مكررة وتشتغل ع الجوال"` | **Mode B (Silent Execute)** | Upgrades request internally to Senior Design Engineer specs (`Anti-AI-Slop`, `WCAG AA`, `Mobile-first`) and builds the UI immediately. |

See full before-and-after examples in [`examples/showcase.md`](./examples/showcase.md).

---

## 📂 Repository Structure | هيكل المستودع

```text
colloquial-to-legendary-prompt/
├── SKILL.md                        # Core skill instructions & workflow
├── README.md                       # Documentation (EN / AR)
├── LICENSE                         # MIT License
├── references/
│   └── dialect-mapping.md          # Multi-dialect & Arabizi → Root Keywords dictionary
└── examples/
    └── showcase.md                 # Before/After transformation examples
```

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for more information.
