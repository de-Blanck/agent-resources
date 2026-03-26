---
name: empirical-critique
description: Evaluate code, architecture, or design decisions through social science statistical lenses. Use when reviewing changes, debugging, or assessing feature designs to surface assumptions, variance risks, and untested hypotheses.
---

# Empirical Critique

Evaluate software decisions using statistical reasoning from the social sciences.

## When to Use

- After implementing a feature, before committing — as a complement to `/code-review`
- When debugging a persistent or elusive issue
- When evaluating a design decision or UI change
- When reviewing test coverage for rigor, not just percentage

## Input

**Default:** Use current staged/committed changes or the topic under discussion.

**If argument provided:**
- File path or directory: Analyze that code
- GitHub issue number/URL: Fetch context with `scripts/gh_issue_phase.sh get-issue $ARG`

## Method

Run the four statistical lenses below against the changes or decision. Not every lens applies to every situation — use judgment about which are relevant, but consider all four before skipping any.

### Lens 1: Descriptive Statistics — Who and What Are We Optimizing For?

Ask:
- **Median vs. outlier:** Is this code optimized for the typical case or an edge case? If benchmarking, are we measuring the median device/user, or a skewed sample?
- **Mode (most frequent path):** Does the primary code path or UI flow serve the most common usage pattern? Or does it prioritize a rare scenario at the cost of the common one?
- **Standard deviation (edge-case boundaries):** Are error-handling and fallback paths mapped to realistic variance? A robust system handles 3 sigma; an over-engineered one handles 6 sigma nobody will hit.

**Output a brief finding:** State what the code optimizes for and whether that matches the actual distribution of usage.

### Lens 2: Inferential Statistics — Is This Feature a Tested Hypothesis?

Ask:
- **Null hypothesis:** What is the default assumption if this feature did not exist? What would users do instead?
- **Test as p-value:** Do the tests rigorously prove the feature works, or do they merely confirm the happy path? A test suite that only checks "it doesn't crash" has a p-value of 0.5 — it proves nothing.
- **Sample size:** Are we testing enough scenarios (inputs, states, user types) to draw a valid conclusion, or are we generalizing from a single case?

**Output a brief finding:** State the implicit hypothesis the code embodies and how well the tests validate it.

### Lens 3: Correlation vs. Causation — Are We Fixing the Root Cause?

Ask:
- **Confounding variables:** If debugging, is the proposed fix addressing the actual independent variable, or a correlated symptom? Would this fix still work if the correlated factor changed?
- **Regression thinking:** Can we trace the causal chain from input to bug? If not, recommend adding logging or telemetry to isolate the true cause before patching.
- **Vanity metrics:** If measuring success, are we tracking meaningful outcomes (task completion, error rate) or easily gamed proxies (lines of code, time-on-page)?

**Output a brief finding:** State whether the change targets a cause or a correlation, and what evidence supports that distinction.

### Lens 4: Reliability and Validity — Does This Do What It Claims?

Ask:
- **Reliability (consistency):** Given the same inputs, does this always produce the same output? Are there hidden state dependencies, race conditions, or non-deterministic behaviors? Pure functions and deterministic components score high.
- **Construct validity:** Does this component actually represent what the user thinks it represents? Does a "save" button save? Does an "error" message describe the actual error? Does the API name match its behavior?
- **Internal consistency:** Do related components behave consistently with each other? If two similar operations use different patterns, that signals low internal consistency.

**Output a brief finding:** State the reliability and validity assessment with specific examples.

## Output Format

```markdown
## Empirical Critique

### Summary
[One sentence: the biggest statistical concern found]

### Lens Findings

#### Descriptive: Optimization Target
- **Finding:** [What the code optimizes for vs. what it should]
- **Risk:** [Low/Medium/High]
- **Action:** [Specific recommendation, or "None needed"]

#### Inferential: Hypothesis Strength
- **Hypothesis:** [What the code implicitly claims]
- **Test rigor:** [Weak/Moderate/Strong — with reasoning]
- **Action:** [Missing tests or scenarios to add]

#### Correlation: Causal Integrity
- **Finding:** [Root cause vs. symptom assessment]
- **Risk:** [Low/Medium/High]
- **Action:** [Logging to add, or deeper investigation needed]

#### Reliability & Validity: Consistency
- **Finding:** [Determinism and construct validity assessment]
- **Risk:** [Low/Medium/High]
- **Action:** [Specific fix or "Consistent as-is"]

### Verdict
[Pass / Pass with caveats / Needs revision]
[If caveats or revision: list the specific items to address]
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Applying all four lenses with equal depth every time | Focus on the 1-2 lenses most relevant to the change |
| Treating this as a replacement for code review | This is a complementary lens, not a substitute for `/code-review` |
| Getting philosophical instead of specific | Every finding must reference specific code, files, or behaviors |
| Demanding telemetry where none is feasible | Recommend telemetry proportional to the project's maturity |
| Over-indexing on test quantity | Focus on test validity (do they test the right thing?) not just coverage |

## What NOT to Do

- Do NOT use this to block subjective design preferences — it is about empirical reasoning, not taste
- Do NOT invent statistical metrics that don't apply (no fake p-values)
- Do NOT repeat findings already covered by `/code-review` — focus on what this lens uniquely reveals
- Do NOT require A/B testing infrastructure for every change — scale recommendations to context
