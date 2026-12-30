---
name: colloquial-to-legendary-prompt
description: >-
  Translates casual, colloquial, or dialect-heavy user requests (including Gulf, Egyptian, Levantine, Maghrebi Arabic, Arabizi, and mixed tech slang) into an authoritative, context-aware, keyword-rich formal Master Prompt—and either executes it immediately or outputs it ready to copy. Use whenever a user speaks casually, uses dialect, mixes Arabic with phonetic English terms, or explicitly asks to turn a rough idea into a professional prompt.
license: MIT
version: 1.0.0
author: dev-huthaifa
---

# Colloquial-to-Legendary Prompt Architect

Bridge the gap between **natural human speech** (any Arabic dialect, casual phrasing, or messy tech slang) and **precision AI engineering prompts**. This skill decodes intent, grounds the prompt in actual repository context, extracts authoritative root keywords, and eliminates ambiguity before execution or output.

For full multi-dialect dictionaries and Arabizi normalization tables, read [references/dialect-mapping.md](./references/dialect-mapping.md).
For before/after transformation examples, see [examples/showcase.md](./examples/showcase.md).

---

## 1. The 5-Stage Transformation Pipeline

```text
[Casual / Dialect / Messy Input]
        │
        ▼
1. Context Grounding      → Inspect repo stack, rules (AGENTS.md / CLAUDE.md), & git pulse
        │
        ▼
2. Dialect Decoding       → Map slang & phonetic terms to formal root keywords
        │
        ▼
3. Clarity Gate           → Clear? Proceed. Critical business ambiguity? Ask 1–3 smart questions
        │
        ▼
4. Master Prompt Assembly → Zero-placeholder blueprint + preserved error traces/paths
        │
        ▼
5. Mode Execution         → Mode A: Output Prompt to Copy  |  Mode B: Silent Upgrade & Execute
```

---

## 2. Stage Rules & Guardrails

### Stage 1: Silent Context Grounding (Before Crafting)
Never craft a generic prompt in a vacuum when working inside a project:
- Quickly check the project manifest (`package.json`, `pubspec.yaml`, `pyproject.toml`, `Cargo.toml`) or rules file (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) if not already in context.
- Ground the prompt's **Tech Stack** and **Constraints** in the real libraries and conventions actually used in the workspace.

### Stage 2: Dialect Decoding & Root Keyword Extraction
- Read [references/dialect-mapping.md](./references/dialect-mapping.md) whenever the input contains regional Arabic idioms, Arabizi, or phonetic tech spellings.
- Extract **4–8 precise engineering root keywords** (e.g., `Idempotency keys`, `Core Web Vitals`, `ACID rollback`, `OWASP Top 10`, `Swiss grid`) that steer the executing model into senior-level behavior.

### Stage 3: The Clarity Gate (Smart Socratic Check)
- **Proceed immediately** if intent is clear or inferable from the codebase.
- **Pause and ask (max 2–3 concise multiple-choice questions in simple Arabic)** ONLY when a critical business decision is missing (e.g., auth method: Email+Password vs. OTP, payment gateway choice, or destructive data deletion) or the request has zero actionable target (e.g., "ظبط المشروع" with no hint of what is broken).

### Stage 4: Hard Prompt Engineering Rules
1. **Zero-Placeholder Policy:** Never output unfinished template brackets like `[insert your framework]`, `{file_path}`, or `[paste code here]`. Fill values from project context or write concrete, self-contained specifications.
2. **Preservation Guardrails:** Never alter, summarize away, or corrupt any raw **file paths, URLs, CLI flags, code snippets, or Stack Traces** provided by the user. Keep them verbatim inside fenced blocks.
3. **Skill Routing:** Explicitly name any relevant specialized skills to activate alongside execution (e.g., `frontend-design`, `deep-debugger-and-rca`, `senior-tester-and-reliability-engineer`, `test-driven-development`).

---

## 3. Master Prompt Blueprint

```markdown
### 🎯 Role & Authority
Act as a [Specific Senior Persona] with deep mastery in [Actual Project Stack / Domain].

### 📌 Core Objective
[Unambiguous, production-grade statement of the desired outcome.]

### 🔑 Root Keywords & Technical Scope
- **Core Concepts:** `[Keyword 1]`, `[Keyword 2]`, `[Keyword 3]`, `[Keyword 4]`
- **Target Scope:** [Exact files, modules, or UI flows grounded in the repo]
- **Recommended Skills:** [Matching skills if applicable]

### 🛡️ Constraints & Quality Bar (Non-Negotiable)
1. [Concrete engineering/design constraint]
2. [Security, performance, or accessibility standard]
3. [Preserved code/error context if provided by user]

### ⚙️ Execution Plan & Deliverable
1. [Step 1: Inspect / Design]
2. [Step 2: Implement / Refactor]
3. [Step 3: Verify / Test]
- **Expected Output:** [Exact deliverable format]
```

---

## 4. Operating Modes

- **Mode A — Prompt Generator Mode (توليد البرومبت للنسخ):**
  *Triggered when* the user asks to write, rewrite, or optimize a prompt (e.g., `"حول كلامي لبرومبت"`, `"اكتب لي برومبت احترافي"`, `"optimize this prompt"`).
  *Action:* List the **Extracted Root Keywords** in 2 lines, then present the **Legendary Master Prompt** in a clean, ready-to-copy code block (do not execute code changes).

- **Mode B — Silent Upgrade & Execute Mode (الترقية الصامتة والتنفيذ الفوري):**
  *Triggered when* the user asks directly to build, fix, debug, or design something in casual/dialect language.
  *Action:* Perform Stages 1–4 internally, activate matching skills, and execute the solution directly at a Senior Engineer standard.
