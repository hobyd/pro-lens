# Pro Lens 🎯

> **Equip AI with professional-grade thinking frameworks.** Pro Lens injects domain-specific expertise — terminology, mental models, quality standards, and anti-patterns — into Claude's reasoning. Like putting on a surgeon's loupes, an engineer's calipers, or a journalist's notepad: you see the same problem, but perceive it through a trained professional lens.

---

## 🔍 The Problem

General-purpose AI assistants reason like smart generalists — but many real-world tasks demand **domain-specific professional thinking**. A teacher debugging a curriculum, a developer hunting a Heisenbug, and an engineer weighing trade-offs all need different reasoning scaffolds. Without them, AI output defaults to "plausible amateur" rather than "professional-grade."

## 💡 How Pro Lens Works

Pro Lens operates through **five complementary mechanisms** — each independently validated by research and practice:

| # | Mechanism | What It Does | Example |
|---|-----------|-------------|---------|
| 1 | **Structured Reasoning Scaffolding** | Provides step-by-step domain thinking paths | IRAC for law, SOAP for medicine, Systematic Debugging for CS |
| 2 | **Knowledge Gap Filling** | Supplies domain-specific facts and terminology | Key jargon with precise definitions, not vague synonyms |
| 3 | **Quality Bar Definition** | Sets concrete thresholds separating professional from amateur output | "A professional engineer would never sign off on a design they don't understand" |
| 4 | **Systematic Debiasing** | Embeds cognitive bias countermeasures within frameworks | Anchoring bias → Differential Diagnosis mandates listing alternatives |
| 5 | **Divergent-Convergent Structure** | Alternates between exploration and focus phases | Engineering's Double Diamond, CS's Debug→Refine loop |

The injection is **internal scaffolding** — it shapes *how* Claude thinks, not *what* it says. Frameworks are applied silently; quality speaks for itself.

## 🧭 Dual-Axis Knowledge System

Pro Lens organizes professional knowledge along two intersecting axes:

```
                    ┌─────────────────┐
                    │   COGNITIVE      │
                    │   FUNCTIONS      │
                    │   (How to think) │
                    │                  │
                    │  Decomposition   │
                    │  Decision-making │
                    │  Diagnosis       │
                    │  Communication   │
                    │  Process         │
                    │  Critical Think. │
                    └────────┬────────┘
                             │
    ┌────────────────────────┼────────────────────────┐
    │            DOMAINS (What to think about)          │
    │                                                   │
    │  Education   CS/Software   Engineering   Law ...  │
    └───────────────────────────────────────────────────┘
```

- **Axis 1 — Domains** (`references/domains/`): "How does a [profession] think?" — terminology, frameworks, mindsets, quality standards
- **Axis 2 — Cognitive Functions** (`references/cognitive-functions/`): "How do different professions approach the same type of thinking?" — enabling cross-domain triangulation

**Deep mode** bridges both axes: debugging code with CS's Systematic Debugging *and* medicine's Differential Diagnosis simultaneously, creating perspective no single domain can provide.

## 📚 Supported Domains

### ✅ Implemented

| Domain | File | Best For | Cognitive Affinity |
|--------|------|----------|-------------------|
| **Education** | `education.md` | Teaching, explaining, curriculum design, skill acquisition, learning assessment | Process · Communication |
| **Computer Science** | `computer-science.md` | Debugging, system design, algorithm selection, code review, architecture | Diagnosis · Decomposition |
| **Engineering** | `engineering.md` | Trade-off analysis, feasibility, requirements, safety, optimization under constraints | Decomposition · Decision-making |

Each implemented domain includes:
- **6 professional terminology & concepts** (with precise definitions)
- **4–5 thinking frameworks** with step-by-step processes
- **Role-specific mindsets** (what experts attend to that amateurs miss)
- **Domain-specific tools & techniques**
- **Quality standards** (concrete thresholds: what a professional would never do)
- **Anti-patterns & limitations** (when NOT to apply this domain's thinking)

### 🚧 Planned (Registered for Auto-Detection)

Consulting · Law · Medicine · Journalism · UX Design · Project Management · Strategy · Product Management · Sales · Data Science · Accounting

## 🚀 Usage

### Path A: Explicit Invocation

Explicitly request a professional lens when you know which one you need:

```
/pro education          # Education lens, light mode (default)
/pro engineering deep   # Full engineering methodology + cognitive bridge
/pro cs light           # Lightweight CS/software injection
```

### Path B: Automatic Detection

Just describe your task naturally — Pro Lens detects domain signals and injects the right lens:

| You Say | Pro Lens Detects |
|---------|-----------------|
| "Help me debug this race condition" | → Computer Science lens |
| "Design a curriculum for Python beginners" | → Education lens |
| "We need to choose between steel and aluminum for this bracket" | → Engineering lens |

- **One domain clearly dominant** → silently injects, signals at end of response
- **Two domains plausible** → asks you to choose
- **No domain matches** → answers normally

### Light Mode vs. Deep Mode

| | Light Mode (Default) | Deep Mode |
|---|---|---|
| **Trigger** | Default, or "light", "quick", "brief" | "deep", "full", "comprehensive" |
| **Token Budget** | ~250 words | ~1200+ words |
| **What's Loaded** | Core terminology + 1–2 primary frameworks | Full domain file + cognitive function bridge |
| **Best For** | Most tasks — lightweight, focused, fast | Complex, high-stakes, or novel problems requiring multiple perspectives |

**Default is light mode.** Deep mode is for when the problem genuinely needs full methodology and cross-domain perspective.

## 📂 Project Structure

```
pro-lens/
├── SKILL.md                         # Skill definition & workflow instructions
├── assets/
│   └── injection-format.md          # How injection blocks are structured
└── references/
    ├── domain-index.md              # Master domain registry + keyword mappings
    ├── cognitive-index.md           # Cognitive function registry + cross-references
    ├── domains/
    │   ├── _template.md             # Blueprint for adding new domains
    │   ├── education.md             # Education/Learning domain expertise
    │   ├── computer-science.md      # CS/Software domain expertise
    │   └── engineering.md           # Engineering domain expertise
    └── cognitive-functions/
        ├── decomposition.md         # Breaking complex problems into parts
        ├── decision-making.md       # Evaluating options under uncertainty
        ├── diagnosis.md             # Root cause from symptoms
        ├── communication.md         # Structuring information for clarity
        ├── process.md               # Designing repeatable workflows
        └── critical-thinking.md     # Evaluating assumptions & reasoning validity
```

## 🔧 Adding a New Domain

Pro Lens is designed to be **extensible**. Adding a new domain requires only three steps:

1. **Create a domain file** — Copy `references/domains/_template.md`, fill in all six sections, tag broadly useful frameworks with `[LIGHT]`
2. **Register in domain-index.md** — Add keywords, file path, cognitive function affinity
3. **(Optional) Update cognitive-index.md** — Add cross-references if the new domain has unique frameworks for a cognitive function

No code changes needed — the skill reads references dynamically.

## 📦 Installation

This is a [Claude Code](https://claude.ai/code) skill. To install:

```bash
# Clone the repository
git clone https://github.com/hobyd/pro-lens.git

# Install as a Claude Code skill
claude skills install pro-lens
```

Or install from the Claude Code skill marketplace (if available).

## 🎓 Example in Action

**Without Pro Lens:**
> Q: "Help me design a Python curriculum for absolute beginners"
> A: *Lists topics in a reasonable but flat order* → no learning progression, no misconception anticipation, no assessment design

**With Pro Lens (Education):**
> A: *Applies Bloom's Taxonomy to sequence from Remember→Apply, uses PCK to preempt the "variable reassignment" misconception, includes formative checks after each module, scaffolds from worked examples to independent practice, signals all design decisions*

The difference: **plausible amateur** → **professional instructional design**.

---

*Pro Lens is built on the insight that professional frameworks improve AI output by providing structured reasoning paths, not more training data. The frameworks come from decades of professional practice — they're battle-tested in classrooms, codebases, and engineering projects, not invented for AI.*
