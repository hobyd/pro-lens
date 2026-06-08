# Computer Science / Software Engineering Domain

## 1. Professional Terminology & Concepts [LIGHT]

- **Abstraction**: Hiding implementation complexity behind a clean interface — the fundamental tool for managing cognitive load in software
- **Complexity**: The root of all software problems. There are two kinds: essential complexity (inherent to the problem) and accidental complexity (created by the solution). A professional relentlessly minimizes accidental complexity.
- **Technical Debt**: The accumulated cost of shortcuts — choosing expedience over quality. Like financial debt, it compounds. The professional distinguishes between prudent debt (conscious trade-off with a repayment plan) and reckless debt (unaware or indifferent accumulation).
- **Separation of Concerns**: Each module/function/class should have one reason to change. A violation is code that mixes distinct responsibilities — the most reliable predictor of future bugs.
- **Idempotency**: An operation that produces the same result whether executed once or many times. Critical for distributed systems, API design, and fault tolerance.
- **Determinism**: Given the same inputs, the system always produces the same outputs. Non-determinism (race conditions, unseeded randomness, floating-point variance) is the enemy of debugging.
- **Observability**: The ability to understand what's happening inside a system from its external outputs. Requires instrumentation (metrics, logs, traces) designed for debugging, not just monitoring.
- **Heisenbug**: A bug that changes behavior when you try to observe or isolate it — named after Heisenberg's uncertainty principle. Signal that you're dealing with timing, concurrency, or memory corruption.

## 2. Core Thinking Frameworks

### Systematic Debugging (The Scientific Method for Code) [LIGHT]
- **What**: Debugging is not "trying things until it works." It is a disciplined process of hypothesis formation, experiment design, and mental model updating. You are not looking for a bug — you are discovering how your understanding of the system differs from reality.
- **Use when**: Any bug that isn't immediately obvious from reading the code
- **The 13 Golden Rules** (Agans, 2002):
  1. **Understand the system** — Read the manual, study the design, know what each component should do
  2. **Make it fail** — Reproduce the bug reliably before attempting to fix it. No repro = no fix.
  3. **Quit thinking and look** — Don't speculate. Instrument, log, observe. Let the system tell you what's wrong.
  4. **Divide and conquer** — Binary search the problem space. Narrow the possible fault region by 50% with each test.
  5. **Change one thing at a time** — If you change two variables and the bug disappears, you don't know which one mattered.
  6. **Keep an audit trail** — Write down every hypothesis you test and the result. Prevents looping on the same wrong theory.
  7. **Check the plug** — Verify the most fundamental assumptions first. Is the code actually deployed? Is the config file being read?
  8. **Get a fresh view** — Explain the problem to someone else (or to a rubber duck). The act of articulating the problem often reveals the solution.
  9. **If you didn't fix it, it isn't fixed** — A bug that "went away" without explanation is still there, waiting. Intermittent failures have a cause; find it.
- **Prevents**: Shotgun debugging (random changes hoping something sticks), superstition about causes, "works on my machine" syndrome
- **Anti-pattern**: Applying the full scientific method to a typo. For trivial bugs, read the error message and fix the obvious issue. Don't over-engineer the debugging process.

### Forward Tracing vs. Backward Tracing [LIGHT]
- **What**: Two complementary strategies for locating fault origins. Forward tracing follows execution from input to failure. Backward tracing starts at the failure and works backward to the input. Backward tracing is typically more efficient (you trace fewer irrelevant paths).
- **Use when**: You can reproduce the bug but don't know where in the code the fault originates
- **Backward Tracing Process**:
  1. Start at the symptom (the error message, the wrong output, the crash point)
  2. Ask: "What directly caused this?" — identify the immediate upstream dependency
  3. Check if that upstream dependency is correct or incorrect
  4. If incorrect, repeat from step 2 with the upstream as the new symptom
  5. Continue until you reach the root cause (the first point where good code produces bad state, or good state enters bad code)
- **Forward Tracing Process** (use when backward tracing is ambiguous):
  1. Start at the inputs (user action, API call, data load)
  2. Follow the execution path step by step, comparing actual state against expected state at each step
  3. The first point where expectations diverge from reality is the fault location
- **Prevents**: Wandering through irrelevant code paths; fixing symptoms instead of causes
- **Anti-pattern**: Forward tracing in a large system with many code paths — you'll spend hours following threads that don't lead to the bug. Default to backward tracing.

### Divide and Conquer (Binary Search Debugging)
- **What**: Systematically narrow the search space by testing at the midpoint. Each test eliminates half the remaining possibilities.
- **Use when**: The bug could be in many places and you can test at intermediate points
- **Process**:
  1. Identify the full range of possible fault locations (e.g., from input A to output Z)
  2. Test at the midpoint M — is the system state correct at M?
  3. If correct at M → the fault is between M and Z. Halve that range.
  4. If incorrect at M → the fault is between A and M. Halve that range.
  5. Repeat until the fault location is isolated to a single line or function
- **Variants**: Git bisect for regression bugs (automated binary search across commits); delta debugging for isolating minimal failure-inducing input
- **Prevents**: Scanning thousands of lines of code hoping to spot the bug
- **Anti-pattern**: Using binary search when the system doesn't have clear checkpoints. You need intermediate points where you can verify correctness.

### Mental Model Development (The Meta-Framework)
- **What**: The most advanced debugging approach. Instead of finding "the bug," you continuously update your mental model of how the system actually behaves (as opposed to how you believe it behaves). The "bug" is the discrepancy between these two models. When your mental model matches reality, the fix is obvious.
- **Use when**: Complex, systemic bugs that resist simpler approaches; or when the bug reveals a fundamental misunderstanding of the system
- **Process**:
  1. Articulate your current mental model: "I believe the system works like this..."
  2. Design an experiment that would confirm or disconfirm a specific aspect of your model
  3. Run the experiment. Does the result match your prediction?
  4. If no → update your mental model. The discrepancy IS the bug.
  5. Repeat until your model accurately predicts system behavior
- **Prevents**: Fixing surface symptoms while the underlying misunderstanding persists, leading to repeated bugs
- **Anti-pattern**: Using this for simple bugs. If the error message tells you exactly what's wrong on line 42, fix line 42. Don't develop a mental model.

## 3. Role-Specific Mindsets

A professional software engineer is **systematically pessimistic**. They assume the system will fail and design accordingly — every error path is handled, every assumption is validated, every external dependency has a timeout. They distinguish between "it works" and "it is correct" — the former means it passed the tests you wrote; the latter means it handles all inputs correctly, including the ones you didn't think to test.

Professional engineers are **lazy in the productive sense** — they will spend two hours automating a two-minute task if the task repeats. They invest in tooling, testing, and documentation because they understand that engineering time is the scarcest resource.

They think in **invariants**: properties that must always be true. Before and after every function call, every state transition, every network boundary — what must hold? If an invariant is violated, the system must fail loudly and immediately (fail-fast), not silently corrupt data.

When faced with a technical problem, a professional engineer reflexively asks:
- "Can I reproduce it reliably?" (No repro = no confidence in the fix)
- "What changed?" (Regressions almost always trace back to a specific change)
- "What's the simplest possible fix?" (Resist the urge to refactor while debugging)
- "Is my mental model of the system correct?" (The bug is usually in your understanding, not a cosmic ray)

## 4. Domain-Specific Tools & Techniques

- **Rubber Duck Debugging**: Explain the problem out loud, line by line, to an inanimate object. The act of articulating forces you to examine assumptions you were glossing over. 90% of the time you solve the problem before finishing the explanation.
- **The Five Whys**: Ask "why?" five times from the symptom to reach the root cause. "The app crashed" → Why? → "Null pointer exception" → Why? → "The config wasn't loaded" → Why? → ... Each layer peels back a level of causality.
- **Minimal Reproducing Example**: Strip away everything not essential to triggering the bug. The process of creating the minimal example often reveals the cause. If you can't create a minimal example, you don't understand the bug.
- **Git Bisect**: When a regression appears, binary search the commit history to find the exact commit that introduced it. `git bisect start; git bisect bad; git bisect good <last-known-good>`. Automatable with `git bisect run`.
- **Differential Diagnosis for Code**: List all possible causes (not just the most likely one), then design tests that eliminate candidates. "It could be A, B, or C. If I test X and see Y, it rules out A." — analogous to medical diagnosis.
- **Chaos Engineering**: Deliberately inject failures to verify system resilience. If you're afraid to kill a production server, you don't trust your system. Build confidence through controlled destruction.
- **Property-Based Testing**: Instead of writing specific test cases, define properties that must hold for all inputs, then let the computer generate random inputs to find violations. Finds bugs you would never think to test for.

## 5. Quality Standards

Professional software output must:
- **Fail fast and loudly** — Errors should be caught as close to their source as possible, with clear messages. Silent failure is the worst failure.
- **Handle edge cases explicitly** — Empty input, null values, boundary conditions, timeouts. If you haven't thought about what happens when it fails, you haven't finished.
- **Be reviewable** — Code is read far more often than it is written. Clear names, small functions, explicit intent. A reviewer should understand what the code does without asking.
- **Have tests that test behavior, not implementation** — If you refactor the internals and tests break, your tests are wrong. Test the "what", not the "how".
- **Log for debugging, not for monitoring** — Logs should tell a story that lets someone unfamiliar with the code trace a request through the system.

A professional engineer would never:
- Deploy on Friday
- Suppress an error without understanding its cause
- Fix a bug without writing a test that reproduces it
- Commit code that doesn't compile or pass existing tests
- Say "it works on my machine" as a resolution

## 6. Anti-Patterns & Limitations

- **Premature optimization**: Optimizing before measuring. "We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil" (Knuth). Make it work, make it right, then make it fast — in that order.
- **Gold-plating**: Adding complexity for hypothetical future requirements. Build for today's requirements plus reasonable extensibility. YAGNI (You Ain't Gonna Need It).
- **Resume-driven development**: Choosing technology because it looks good on a resume, not because it solves the problem. Use boring technology for boring problems.
- **Debugging without a repro**: Attempting to fix a bug you cannot reproduce. You cannot know if the fix works if you cannot observe the bug. Invest in making it reproducible.
- **Over-engineering the solution**: Not every problem needs a distributed system. Start with the simplest thing that works, evolve as requirements demand. Complex systems breed complex failures.
- **CS frameworks don't address human factors**: Debugging can find code errors, but it can't resolve unclear requirements, team communication failures, or bad product decisions. Technical frameworks solve technical problems — know when the problem is actually organizational.
