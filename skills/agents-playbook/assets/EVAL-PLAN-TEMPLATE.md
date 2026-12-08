# Eval and hillclimb plan: <use case name>

> Covers Steps 06–08. Last updated: <YYYY-MM-DD>

## 1. Prototype (Step 06)

- Spec sources: SOP <link>, ARD <link>
- System prompt: <location>
- Skills: 
- Tools: 
- Knowledge: 
- SME demo date and key feedback:
- Runtime for the first working version:

## 2. Golden dataset (Step 07)

- **Source:** live snapshot / masked historical / annotated historical / synthetic (prototype only)
- Why this source:
- Served through mock MCP servers matching production? yes / no
- Sensitive-data handling agreed with: <name, date>

| Version | Frozen on | Cases | Common / edge / hard mix | Production mix | Changes from previous |
| --- | --- | --- | --- | --- | --- |
| v1 | | | | | — |

**Held-out set:** <n> cases, stored at <location>. Never used for tuning.

Rule check:
- [ ] Inputs frozen exactly as the agent sees them (no cleaning or cherry-picking)
- [ ] Production proportions matched
- [ ] Rationale kept with every label
- [ ] Set versioned and locked; corrections logged
- [ ] Held-out set separate

## 3. Graders and harness (Step 07)

| Acceptance criterion | Grader type (code / model + rubric) | Rubric author | Weight (by error cost) | SME sample review rate |
| --- | --- | --- | --- | --- |

- Harness command: `<one command that runs all cases, grades, reports a score>`
- SME review UI: <link>
- How SME feedback becomes proposed prompt or skill changes:

## 4. Hillclimb log (Step 08)

- **Budget:** <money or tokens per round, total>
- **Stop rule:** <e.g. bar met, or N rounds without improvement, or budget spent>
- **Quick-check subset:** <n cases>

| Release | Date | Eval set version | Trials per case | Overall score | Critical errors | Failure cluster targeted | Primitive changed | Regressions | Held-out score |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| v0 (prototype) | | | | | | — | — | — | |

**Failure clusters**

| Cluster | Cases | Share | Root cause | Status |
| --- | --- | --- | --- | --- |

**Ground-truth corrections**

| Case | Old label | New label | Why (e.g. policy changed) | Approved by |
| --- | --- | --- | --- | --- |
