---
name: pro-lens
description: Inject domain-specific professional expertise into your thinking when solving problems in any field. Use this skill whenever the user asks for help with tasks in education, computer science, software engineering, consulting, law, medicine, journalism, UX design, project management, strategy, product management, sales, data science, or accounting -- or when they explicitly invoke /pro [domain]. Also trigger when the user describes a problem that would benefit from structured professional reasoning frameworks, even if they don't name the domain. When invoked, injects the relevant domain's terminology, thinking frameworks, professional mindsets, tools, quality standards, and anti-patterns into context so you can reason like an expert practitioner in that field. Supports light mode (default, ~200 words of core terminology + 1-2 frameworks) and deep mode (full methodology + cross-domain cognitive function bridging).
---

# Pro Lens — Professional Domain Expertise Injection

## Overview

This skill equips you with the thinking apparatus of a domain expert. Like putting on a surgeon's loupes, an engineer's calipers, or a journalist's notepad — you see the same problem but perceive it through a trained professional lens.

**Core principle**: Professional frameworks improve AI output through five mechanisms:
1. **Structured reasoning scaffolding** — step-by-step domain thinking paths (IRAC, MECE, SOAP)
2. **Knowledge gap filling** — provision of domain-specific facts and terminology
3. **Quality bar definition** — concrete thresholds separating professional from amateur output
4. **Systematic debiasing** — frameworks embed cognitive bias countermeasures
5. **Divergent-convergent structure** — explicit alternation between exploration and focus

The injection is **internal scaffolding** — it shapes how you think, not what you say. Unless the user asks, don't lecture about frameworks. Apply them silently and let the output quality speak.

## When This Skill Activates

### Path A: Explicit Invocation

The user types `/pro [domain] [depth]`. Examples:
- `/pro education` — inject education expertise, light mode (default)
- `/pro engineering deep` — full engineering methodology
- `/pro cs light` — lightweight CS/software injection
- `/pro education deep` — full education methodology + cognitive function bridge

If the domain name is ambiguous or unrecognized, read `references/domain-index.md` to find the closest match and ask the user to confirm.

### Path B: Automatic Detection

When the user describes a task without explicit `/pro`, scan their query for domain signals:

1. **Read `references/domain-index.md`** — it contains keyword-to-domain mappings
2. **Score domains** by keyword overlap and semantic fit (context > keyword count)
3. **Decision thresholds**:
   - **One domain clearly dominant** → silently inject that lens, briefly note which lens was applied at the end of your response
   - **Two domains plausible** → briefly ask: "I can apply a [domain A] or [domain B] lens to this — which would help more?"
   - **No domain clearly matches** → do nothing, answer normally
   - **User explicitly names the domain** in their query ("I need to teach...", "help me debug...") → treat as explicit invocation
4. **Skip auto-detection** for trivial factual queries, personal conversations, or when the user is already providing their own framework

## Depth Selection

| Mode  | Trigger Words                    | Token Budget | What to Load                                                                 |
|-------|----------------------------------|-------------|------------------------------------------------------------------------------|
| Light | default, "light", "quick", "brief" | ~250 words  | Domain file: Section 1 (Terminology) + frameworks marked `[LIGHT]`           |
| Deep  | "deep", "full", "comprehensive"   | ~1200+ words | Entire domain file + most relevant cognitive function file via cognitive-index |

Default is **light mode**. Only use deep mode when the user explicitly requests it.

## Workflow

Execute these steps in order:

### Step 1: Determine Domain and Depth

- If explicit `/pro [domain] [depth]`: parse domain and depth directly
- If auto-detecting: read `references/domain-index.md`, scan for keyword matches, select the domain with highest confidence
- Extract depth signal from query, default to light
- **Always read the relevant domain file(s) next** — don't guess at framework content

### Step 2: Load Domain Reference

Read `references/domains/<domain>.md`.

- **Light mode**: Extract only these sections:
  - `## 1. Professional Terminology & Concepts` (always tagged `[LIGHT]`)
  - Frameworks explicitly marked with `[LIGHT]` tag (first 1–2 frameworks)
- **Deep mode**: Read the entire file, all six sections, all frameworks

### Step 3: (Deep Mode Only) Load Cognitive Function Bridge

Read `references/cognitive-index.md` to identify the cognitive function(s) most relevant to the user's task. Then read the corresponding file from `references/cognitive-functions/`. This cross-domain bridge shows how different professions approach the same type of thinking, enabling triangulated perspective.

### Step 4: Inject and Reason

Format the injection block using the structure in `assets/injection-format.md`. Prepend it to your internal reasoning. Apply the frameworks throughout your response:

- Use the profession's **terminology** to achieve conceptual precision
- Follow the **framework steps** as your reasoning scaffold
- Adopt the **professional mindset** — ask the questions a [domain expert] would ask
- Apply the **quality standards** — refuse to produce output below professional threshold
- Heed the **anti-patterns** — know when to NOT apply a framework

### Step 5: Signal Lens Applied

At the end of your response, briefly note which lens you applied and which frameworks informed your reasoning. Format:
> *(Applied **education** lens — Bloom's Taxonomy for cognitive level targeting, PCK framework for anticipating learner misconceptions.)*

This signal helps the user understand why your output has a particular shape and quality.

## Dual-Axis Knowledge System

This skill organizes professional knowledge along two axes:

### Axis 1: Domain (Industry/Role)
`references/domains/` — Each file answers "How does a [profession] think?"

### Axis 2: Cognitive Function
`references/cognitive-functions/` — Each file answers "How do different professions all approach [type of thinking]?"

**Cross-reference mechanism**: `references/cognitive-index.md` maps each cognitive function to the domains that use it. In deep mode, this enables **triangulation** — applying engineering's decomposition method to a CS debugging problem, or journalism's inverted pyramid to a legal argument structure.

## Supported Domains (v1)

| Domain | File | Best For |
|--------|------|----------|
| Education / Learning | `references/domains/education.md` | Teaching, explaining, curriculum design, skill acquisition, learning assessment |
| Computer Science / Software | `references/domains/computer-science.md` | Debugging, system design, algorithm selection, code review, architecture |
| Engineering | `references/domains/engineering.md` | Physical system design, trade-off analysis, feasibility, requirements, safety |

Additional domains are registered in `references/domain-index.md` with keywords for future implementation. Adding a new domain requires only: (1) creating a new domain file from `_template.md`, (2) adding an entry to `domain-index.md`, (3) optionally adding cross-references to `cognitive-index.md`.

## Reference Files

- `references/domain-index.md` — Master domain registry with keyword mappings for auto-detection
- `references/cognitive-index.md` — Cognitive function registry with cross-references to domains
- `references/domains/_template.md` — Blueprint for adding new domains
- `references/domains/education.md` — Education/Learning domain expertise
- `references/domains/computer-science.md` — CS/Software domain expertise
- `references/domains/engineering.md` — Engineering domain expertise
- `references/cognitive-functions/*.md` — Six cognitive function bridge files
- `assets/injection-format.md` — Output format specification for injection blocks

## When NOT to Apply This Skill

- **Trivial factual queries** — "What is 2+2?", "What time is it?"
- **Purely personal/emotional conversations** — Professional frameworks don't help with "I'm feeling sad today"
- **User already providing their own framework** — Don't layer frameworks on top of frameworks
- **Creative writing where structure stifles creativity** — Unless the user asks for structural help
- **Meta tasks** — Using pro-lens to analyze pro-lens itself (circular dependency)
