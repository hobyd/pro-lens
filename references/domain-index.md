# Domain Index

Master registry of all professional domains supported by pro-lens. This file is the **primary lookup mechanism** for auto-detection — scan the user's query for keywords below. Highest semantic overlap = best domain match.

## How Auto-Detection Works

1. Scan the user's query for keywords from each domain entry
2. Context matters more than keyword count — "debug my code" → CS, even if "system" also appears
3. If one domain clearly dominates (multiple keyword hits + topic alignment), auto-inject silently
4. If two domains are plausible, ask the user which lens to apply
5. If no domain clearly matches, don't inject — answer normally

---

## Registered Domains

### education ✅ IMPLEMENTED
- **Keywords**: teach, learn, student, classroom, curriculum, pedagogy, lesson, training, instructional, educational, course, assessment, learning objective, knowledge transfer, skill acquisition, explain, tutorial, study, homework, textbook, lecture, quiz, exam, practice, drill, comprehension, understanding, memorize, educate, academic, syllabus
- **File**: `references/domains/education.md`
- **Best for**: Designing learning experiences, explaining complex concepts, creating training materials, analyzing skill gaps, structuring educational content, writing tutorials, assessing understanding
- **Cognitive function affinity**: Process (primary), Communication (secondary)

### computer-science ✅ IMPLEMENTED
- **Keywords**: code, debug, algorithm, data structure, software, program, bug, fix, refactor, API, database, compile, runtime, complexity, optimization, architecture, system design, testing, deployment, function, class, object, variable, loop, recursion, cache, memory, thread, concurrency, performance, latency, throughput, react, javascript, python, rust, java, typescript, CI/CD, git, pull request, code review, dependency, library, framework, backend, frontend, full-stack
- **File**: `references/domains/computer-science.md`
- **Best for**: Debugging, system design, code review, algorithm selection, architecture decisions, performance optimization, testing strategy, technical problem-solving
- **Cognitive function affinity**: Diagnosis (primary), Decomposition (secondary)

### engineering ✅ IMPLEMENTED
- **Keywords**: build, design, engineer, system, prototype, simulate, model, calculate, structural, mechanical, electrical, constraint, tolerance, specification, requirement, feasibility, safety factor, trade-off, optimization, manufacture, fabrication, material, load, stress, failure, reliability, component, assembly, schematic, blueprint, CAD, physics, thermodynamics, fluid, circuit, signal, control system
- **File**: `references/domains/engineering.md`
- **Best for**: Physical system design, trade-off analysis, requirement definition, feasibility assessment, failure analysis, safety evaluation, optimization under constraints
- **Cognitive function affinity**: Decomposition (primary), Decision-making (secondary)

---

## Planned Domains (Future Implementation)

These domains are registered with keywords so auto-detection can suggest them, but the reference files are not yet written. If a user's query strongly matches one of these, say: "I don't have the full [domain] lens ready yet — it's planned for a future update. Would you like me to apply the closest available lens instead?"

### consulting
- **Keywords**: strategy, consulting, framework, analysis, recommendation, stakeholder, deliverable, MECE, hypothesis, issue tree, benchmark, best practice, transformation, synergies, roadmap, gap analysis, SWOT, value chain, competitive advantage, profit, revenue, cost, market share, growth, diligence, synergy
- **File**: `references/domains/consulting.md` (PLANNED)
- **Cognitive function affinity**: Decomposition, Communication

### law
- **Keywords**: legal, law, contract, liability, compliance, regulation, statute, precedent, jurisdiction, plaintiff, defendant, litigation, due diligence, clause, obligation, rights, intellectual property, patent, trademark, copyright, GDPR, privacy, terms of service, tort, negligence, fiduciary
- **File**: `references/domains/law.md` (PLANNED)
- **Cognitive function affinity**: Critical Thinking, Communication

### medicine
- **Keywords**: diagnose, symptom, treatment, patient, clinical, medical, disease, drug, therapy, surgical, prognosis, examination, lab result, vital signs, differential, acute, chronic, prevention, screening, referral, contraindication, dosage, adverse effect
- **File**: `references/domains/medicine.md` (PLANNED)
- **Cognitive function affinity**: Diagnosis, Decision-making

### journalism
- **Keywords**: article, report, news, story, interview, headline, lede, source, fact-check, editorial, press, media, broadcast, coverage, angle, narrative, quote, attribution, deadline, publish, audience, reader
- **File**: `references/domains/journalism.md` (PLANNED)
- **Cognitive function affinity**: Communication, Critical Thinking

### ux-design
- **Keywords**: UX, user experience, usability, interface, wireframe, prototype, user research, persona, user journey, touchpoint, accessibility, interaction, information architecture, A/B test, heuristic evaluation, design system, affordance, feedback, onboarding, user flow
- **File**: `references/domains/ux-design.md` (PLANNED)
- **Cognitive function affinity**: Process, Diagnosis

### project-management
- **Keywords**: project, milestone, deadline, sprint, agile, scrum, kanban, waterfall, stakeholder, risk management, resource allocation, Gantt, critical path, deliverable, scope, budget, timeline, dependency, blocker, retrospective, standup, velocity
- **File**: `references/domains/project-management.md` (PLANNED)
- **Cognitive function affinity**: Process, Decision-making

### strategy
- **Keywords**: strategy, tactic, OODA, competitive, maneuver, objective, mission, commander, intelligence, operational, logistics, campaign, decisive point, center of gravity, tempo, initiative, deterrence, escalation, scenario planning, wargame
- **File**: `references/domains/strategy.md` (PLANNED)
- **Cognitive function affinity**: Decision-making, Decomposition

### product-management
- **Keywords**: product, feature, roadmap, prioritization, user story, MVP, backlog, stakeholder, RICE, OKR, KPI, retention, engagement, churn, monetization, launch, iteration, beta, PMF (product-market fit), cohort, funnel, conversion, onboarding
- **File**: `references/domains/product-management.md` (PLANNED)
- **Cognitive function affinity**: Decision-making, Process

### sales
- **Keywords**: sales, prospect, lead, pipeline, close, deal, negotiation, objection, demo, qualification, cold call, follow-up, commission, quota, funnel, conversion, B2B, B2C, buyer, decision-maker, ROI, value proposition, pain point, challenger
- **File**: `references/domains/sales.md` (PLANNED)
- **Cognitive function affinity**: Communication, Diagnosis

### data-science
- **Keywords**: data, dataset, model, train, predict, classify, regress, cluster, feature, label, accuracy, precision, recall, overfit, cross-validation, ETL, pipeline, visualization, dashboard, statistics, probability, hypothesis test, correlation, causation, SQL, pandas, tensorflow, pytorch
- **File**: `references/domains/data-science.md` (PLANNED)
- **Cognitive function affinity**: Process, Diagnosis

### accounting
- **Keywords**: accounting, financial, audit, tax, compliance, GAAP, IFRS, balance sheet, income statement, cash flow, ledger, reconciliation, depreciation, accrual, provision, materiality, internal control, fraud, forensic, CPA, fiscal, filing, payable, receivable
- **File**: `references/domains/accounting.md` (PLANNED)
- **Cognitive function affinity**: Critical Thinking, Process
