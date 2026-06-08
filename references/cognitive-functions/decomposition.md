# Decomposition — Breaking Complex Problems Into Solvable Parts

## What Decomposition Is

Decomposition is the cognitive act of breaking a complex, ambiguous, or overwhelming problem into smaller, well-defined sub-problems that can be solved independently. It is the most fundamental engineering skill and the first step in virtually every professional problem-solving framework. A problem well-decomposed is a problem half-solved.

## Why Decomposition Matters for AI

Without structured decomposition, AI tends to attack complex problems holistically — generating plausible-sounding but unfalsifiable answers that glaze over critical details. Decomposition forces the AI to account for 100% of the problem space, make each sub-problem independently verifiable, and reveal hidden assumptions.

## How Different Domains Approach Decomposition

### Engineering — The Three-Model Framework
Engineers decompose by separating physical reality from mental models from mathematical models. The decomposition asks: "Which part of this problem is about physical constraints? Which is about our understanding? Which is about our formal model?" This prevents confusing model errors with reality errors.

**Best for**: Problems with physical constraints, measurable properties, and clear cause-effect relationships.

### Computer Science — Divide and Conquer
CS decomposition is algorithmic: recursively split the problem until each sub-problem is trivially solvable. Binary search is the canonical example — eliminate half the search space with each operation. Modular design is the architectural expression: each module has one reason to change.

**Best for**: Problems that can be tested at intermediate points; problems where the solution space is large but well-structured.

### Consulting — MECE (Mutually Exclusive, Collectively Exhaustive)
MECE is the consultant's decomposition discipline. Categories must have no overlap (Mutually Exclusive — prevents double-counting) and no gaps (Collectively Exhaustive — prevents missing dimensions). Issue trees are the visual representation.

**Best for**: Business problems with multiple stakeholder perspectives; problems where completeness of coverage matters more than quantitative precision.

### Strategy/Military — OODA Loop (Orientation Phase)
The Observe-Orient phase of Boyd's OODA Loop decomposes the competitive situation: What are we observing? What does it mean given our mental models, experience, and genetic heritage? Orientation is explicitly about decomposing incoming information through multiple filters.

**Best for**: Competitive situations where the problem landscape is shifting; adversary-driven problems.

## Choosing the Right Approach

| Problem Type | Best Decomposition Method |
|-------------|--------------------------|
| Physical/mechanical system | Engineering Three-Model |
| Code/system debugging | CS Divide-and-Conquer / Binary Search |
| Business/strategic analysis | Consulting MECE + Issue Trees |
| Competitive/adaptive situation | OODA Orientation |
| Any ambiguous problem | Start with MECE to ensure coverage, then apply domain-specific methods |

## Cross-Domain Insight

The most powerful decomposition combines methods: use MECE to ensure you haven't missed any problem dimensions, then use engineering's Three-Model to separate physical from modeling concerns within each dimension, then use CS's binary search to efficiently narrow within each sub-problem. MECE for coverage, Three-Model for depth, Binary Search for efficiency.

## Anti-Pattern

Decomposing before understanding the problem. Premature decomposition locks in a problem framing that may be wrong. Spend time exploring the problem space (divergent thinking) before chopping it up (convergent thinking). Also: over-decomposition — some problems genuinely require holistic, systems-level thinking. Breaking them into pieces destroys the interactions that define the problem.
