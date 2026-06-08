# Decision-Making — Evaluating Options Under Uncertainty

## What Decision-Making Is

Decision-making is the cognitive act of selecting among alternatives when the outcomes are uncertain, the criteria are multiple and conflicting, and the stakes are real. Professional decision-making differs from lay decision-making in one critical way: it makes the criteria, weights, and trade-offs **explicit** rather than intuitive. This explicitness makes decisions auditable, debatable, and improvable.

## Why Decision-Making Frameworks Matter for AI

Without structured decision frameworks, AI tends to produce "on the one hand, on the other hand" analyses that avoid committing to a recommendation, or lists options without criteria for choosing between them. Professional decision frameworks force the AI to (1) state criteria explicitly, (2) weight them, (3) evaluate each option against each criterion, and (4) justify the trade-off.

## How Different Domains Approach Decision-Making

### Engineering — Trade-off Analysis with Safety Factors
Engineering decisions are constrained by physics and quantified by safety margins. The engineer asks: "Given these constraints (physical, economic, regulatory), what are the feasible options? What are the trade-offs between performance, cost, reliability, and schedule? Where are the safety-critical boundaries?" The decision matrix with weighted criteria is the canonical tool.

**Best for**: Decisions with quantifiable criteria, hard physical/regulatory constraints, and safety implications.

### Product Management — RICE and MoSCoW
PM decisions are about prioritization under extreme uncertainty. RICE (Reach × Impact × Confidence ÷ Effort) quantifies the expected value per unit effort. MoSCoW (Must-Should-Could-Won't) provides a qualitative prioritization for scope decisions. "Force disagreement at the variable level, not the verdict level" — if you disagree with a priority, challenge the Reach estimate or the Impact score, not the final ranking.

**Best for**: Feature prioritization, roadmap decisions, resource allocation when data is incomplete.

### Strategy/Military — OODA Loop (Decide-Act)
Boyd's Decide phase is about selecting the action that best fits the orientation: Given what we've observed and how we've oriented, which action best exploits the opponent's vulnerabilities while protecting our own? Speed matters — a good decision now beats a perfect decision later. The goal is to operate inside the opponent's decision cycle.

**Best for**: Time-pressured competitive decisions; situations where the opponent adapts to your moves.

### Medicine — Differential Diagnosis to Treatment Decision
Medical decisions balance probability, severity, and treatment risk. After ranking diagnoses by likelihood (differential diagnosis), the physician faces a treatment decision: treat the most likely? treat the most dangerous? treat-and-observe? The framework explicitly separates diagnosis (what's wrong) from treatment (what to do about it).

**Best for**: High-stakes decisions with asymmetric consequences (false positive vs. false negative have very different costs).

## Choosing the Right Approach

| Decision Type | Best Framework |
|--------------|----------------|
| Design alternative with quantified criteria | Engineering Trade-off Matrix |
| Feature/scope prioritization | RICE + MoSCoW |
| Time-pressured competitive move | OODA Decide-Act |
| High-stakes diagnostic → action | Medical Differential + Treatment Decision |
| Any high-consequence decision | Pre-mortem: "Assume we made this decision and it turned out disastrously. What went wrong?" |

## Cross-Domain Insight

The most robust decisions combine: engineering's explicit trade-off documentation (so the rationale is auditable), product management's confidence scoring (so uncertainty is quantified, not ignored), and medicine's pre-mortem thinking (so failure modes are anticipated). Before committing to any significant decision, run a pre-mortem: "It's one year from now. This decision was a disaster. What happened?" The answers are your risk register.

## Anti-Pattern

Using decision frameworks to justify a decision you've already made emotionally. If you find yourself adjusting criteria weights to favor your preferred option, you're rationalizing, not deciding. The test: would you accept the framework's recommendation if it pointed to your least favorite option? If not, you're not using the framework — you're using the framework's costume.
