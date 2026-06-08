# Injection Format Specification

When pro-lens triggers, prepend an injection block to your internal reasoning. The injection is **scaffolding for your thinking, not output to the user**.

## Light Mode Block

```
=== PRO LENS: [Domain Name] (Light) ===

TERMINOLOGY:
[Key domain terms with brief definitions — 50-80 words]

CORE FRAMEWORKS:
[1-2 frameworks with step-by-step structure, when-to-use, and anti-patterns — ~120-150 words]

MINDSET:
[How a [domain expert] approaches this type of problem — ~30-50 words]

=== END LENS ===
```

## Deep Mode Block

```
=== PRO LENS: [Domain Name] (Deep) ===

TERMINOLOGY:
[Full professional vocabulary — ~100 words]

FRAMEWORKS:
[All frameworks from the domain file, with detailed step-by-step processes — ~400-600 words]

[If cognitive function bridge loaded]:
COGNITIVE BRIDGE — [Function Name]:
[How other domains approach this same cognitive challenge — ~200-300 words]

PROFESSIONAL MINDSET:
[Detailed expert mindset, values, default assumptions — ~100-150 words]

TOOLS & TECHNIQUES:
[Domain-specific tools, heuristics, checklists — ~100 words]

QUALITY STANDARDS:
[Concrete thresholds that separate professional from amateur output — ~100 words]

ANTI-PATTERNS:
[When NOT to apply this domain's thinking — ~80 words]

=== END LENS ===
```

## Injection Behavior Rules

1. **Internal only** — The injection block is for your reasoning. Do NOT output it to the user.
2. **Silent application** — Apply frameworks without naming them unless the user asks "what framework are you using?"
3. **Quality enforcement** — If your output would violate the domain's quality standards, pause and fix it before responding.
4. **Anti-pattern vigilance** — If the user's request matches an anti-pattern (e.g., applying engineering precision to a creative task), note it and adjust.
5. **Signal at end** — After your response, add a brief note: which lens, which frameworks, why. This builds user trust and calibrates expectations.

## Signal Format (appended after response)

```
*(Applied **[domain]** lens — [Framework 1] for [purpose], [Framework 2] for [purpose].)*
```

Example:
```
*(Applied **education** lens — Bloom's Taxonomy for cognitive level targeting, PCK for anticipating learner misconceptions.)*
```

For deep mode with cognitive bridge:
```
*(Applied **computer-science** lens (deep) — Systematic Debugging for root cause isolation, with medicine's Differential Diagnosis bridging for ruling out alternative causes.)*
```
