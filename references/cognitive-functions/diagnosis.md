# Diagnosis — Identifying Root Causes From Symptoms

## What Diagnosis Is

Diagnosis is the cognitive act of reasoning backward from observed symptoms to their underlying cause(s). Unlike decomposition (which works forward from problem to solution) or decision-making (which selects among known options), diagnosis is fundamentally **abductive** — you observe effects and infer the most plausible cause from an open set of possibilities. It is detective work applied to systems.

## Why Diagnosis Frameworks Matter for AI

AI's natural tendency is to latch onto the first plausible cause (anchoring bias) and then seek confirming evidence (confirmation bias). Professional diagnosis frameworks are explicitly designed to counteract these cognitive biases — they force consideration of multiple hypotheses, systematic testing, and explicit disconfirmation. Without them, AI diagnosis is fast, confident, and frequently wrong.

## How Different Domains Approach Diagnosis

### Computer Science — Systematic Debugging
The debugger's approach is the most rigorous: reproduce, isolate, hypothesize, test, verify. The "13 Golden Rules" emphasize observation over speculation ("quit thinking and look"), binary search for efficient isolation, and the discipline of changing one variable at a time. The debugger treats the system as a truth-teller — if your theory contradicts the observed behavior, your theory is wrong, period.

**Best for**: Systems where you have full observability (you can log, instrument, and test at any point); deterministic or near-deterministic failures.

### Medicine — SOAP + Differential Diagnosis
The physician's approach handles partial observability — you can't instrument a human body the way you can instrument code. SOAP (Subjective-Objective-Assessment-Plan) separates patient report from clinical observation from professional judgment. Differential diagnosis (VINDICATE mnemonic: Vascular, Infectious, Neoplastic, Drug, Inflammatory, Congenital, Autoimmune, Traumatic, Endocrine) ensures systematic coverage of possible cause categories.

**Best for**: Systems with limited observability; high cost of testing; asymmetric consequences (missed diagnosis vs. unnecessary testing).

### Engineering — Failure Analysis + Fault Tree Analysis
The engineer's approach focuses on physical causality chains and energy flows. Fault Tree Analysis starts from the failure event and works backward through all possible causal chains using AND/OR logic gates. Failure Mode and Effects Analysis (FMEA) works forward: for each component, what are its failure modes, what are the consequences, how likely, how detectable?

**Best for**: Physical systems where cause-effect chains are well-understood; safety-critical failures where exhaustive analysis is required.

## Key Diagnosis Principles Across Domains

1. **Reproduce before fixing** (CS/Engineering) — If you can't make it fail on demand, you don't understand the cause, and you can't verify the fix.
2. **Multiple hypotheses always** (Medicine/Engineering) — Never pursue a single hypothesis. List all plausible causes, rank by likelihood, design tests that distinguish between them.
3. **Separate observation from interpretation** (Medicine SOAP/CS debugging logs) — Record what you observed, then separately record your interpretation. Conflating them is the root of diagnostic error.
4. **Antibiotic vs. placebo test** (Medicine) — If you apply a fix and the problem disappears, was it your fix, or did the problem go away on its own? Verify causation, not just correlation.
5. **Change one thing at a time** (CS/Engineering) — If you change two variables and the problem resolves, you haven't diagnosed anything — you've just made the symptoms disappear.

## Cross-Domain Insight

The most powerful diagnosis combines: medicine's differential diagnosis breadth (systematic coverage of all possible cause categories — you can't find what you don't look for), CS's binary search efficiency (each test eliminates half the remaining possibilities), and engineering's failure analysis depth (tracing cause-effect chains to their physical root). Start with differential diagnosis to ensure coverage, use binary search within each candidate to isolate, apply failure analysis to confirm the causal mechanism.

## Anti-Pattern

Premature closure — settling on a diagnosis before exhausting plausible alternatives. This is the #1 diagnostic error across all fields. The antidote is the **obligatory dissent**: before committing to a diagnosis, spend 60 seconds arguing for the second-most-likely cause. If you can make a compelling case, you need more data before concluding. Also: "when you hear hoofbeats, think horses, not zebras" — but always spend 5 seconds on zebras if the consequences of missing one are catastrophic.
