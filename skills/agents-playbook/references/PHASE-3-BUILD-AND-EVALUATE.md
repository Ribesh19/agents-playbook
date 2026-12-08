# Phase 3 · Build, evaluate, and prove it in production

Build a prototype, create the evals, hillclimb against them, set up production, and run the agent in shadow mode beside the people who do the work today. Start the steps in this order, but expect them to overlap: evals keep growing and hillclimbing continues through shadow mode.

```mermaid
flowchart LR
    S06[06 Prototype] --> S07[07 Evals] --> S08[08 Hillclimb] --> S09[09 Prod environment] --> S10[10 Shadow mode]
    S10 -. "new failures become eval cases" .-> S07
    S10 -. "hillclimbing continues on live cases" .-> S08
```

## Contents

- [Step 06 · Build the agent prototype](#step-06--build-the-agent-prototype)
- [Step 07 · Create the evals](#step-07--create-the-evals)
- [Step 08 · Hillclimb on the evals](#step-08--hillclimb-on-the-evals)
- [Step 09 · Set up the production environment](#step-09--set-up-the-production-environment)
- [Step 10 · Run in production shadow mode](#step-10--run-in-production-shadow-mode)
- [Phase 3 exit gate](#phase-3-exit-gate)

## Step 06 · Build the agent prototype

**Goal:** a day-zero prototype that SMEs can react to, then a first working version on the chosen runtime.

**Output:** prototype notes in section 1 of [EVAL-PLAN-TEMPLATE.md](../assets/EVAL-PLAN-TEMPLATE.md) (version v0 and what SMEs said).

1. Use the **SOP and the ARD as the first agent spec.**
2. Assemble the four building blocks the team will refine later: the **system prompt**, the **skills** that capture how the work is done, the **tools** that reach company systems, and the **knowledge** it draws on.
3. **Demo it to SMEs early.** People give feedback on a working prototype much faster than on a written spec, and the sponsor sees progress.
4. After the SME reaction, build the first working version on the runtime chosen in Step 04.

This is the main hand-off point to technical work: the framework or SDK build, and the agent's own skills. See `HANDOFFS.md` in this folder for what to pass and how to choose a framework, then come back for the gate.

**Exit gate (Step 06):**

- [ ] Prototype built from the SOP and ARD, with prompt, skills, tools and knowledge identified.
- [ ] SMEs have seen a demo; their feedback is recorded.
- [ ] First working version runs on the target runtime.

## Step 07 · Create the evals

**Goal:** a **golden dataset** of real cases (the inputs the agent sees, and the outputs the work should produce), an eval harness, and graders that encode the acceptance criteria.

**Output:** sections 2–3 of [EVAL-PLAN-TEMPLATE.md](../assets/EVAL-PLAN-TEMPLATE.md).

**Pick the data source, best first:**

| Source | When | Trade-off |
| --- | --- | --- |
| Snapshot of every production system the agent reads, for all cases in a period | Live read access exists | Best. No rework when the agent meets live data; production setup is front-loaded. |
| Sanitized or masked historical data | Live access is blocked or sensitive | Keeps real structure and messiness. |
| Historical cases with SMEs annotating the reasoning | No live access yet | Gets the build moving, but leans to common paths and lacks reasoning, so shadow mode has more to find. |
| Synthetic data | First prototypes only | Hard to reach good eval quality. Do not rely on it beyond the prototype. |

**Size:** there is no universal number. Size the set so that each risk tier from Step 05 has enough cases to measure its target with confidence (a 98% target needs far more cases than a 90% one), and so that every known case type and edge case appears. A full period's snapshot of all cases usually covers both.

Serve snapshots through **mock MCP servers that match their production equivalents.** When eval data and mocks have production's shape, promotion to production brings far fewer surprises.

**Use SME time for review, not test-case writing.** Instead of asking SMEs to craft cases, have them review the agent's output, mark where it went wrong, and say in plain text what it should have done. A simple **review UI** lets them do this without touching code. Behind it sits an **eval harness**: one command runs every case through the agent, grades the results and reports a score, so each round can be compared with the last. An agent can turn SME feedback into proposed prompt or skill changes for an engineer to review; **each correction becomes a new eval case.**

**Rules for any eval set:**

1. **Freeze inputs as the agent sees them.** No pre-cleaning or cherry-picking. Messy production means messy evals.
2. **Match production proportions.** Common paths, edge cases and known hard variants in roughly today's mix.
3. **Keep the rationale, not just the label.** A bare pass or fail says the agent is wrong but not how to fix it.
4. **Version and lock the set.** Hillclimb against a frozen version; add new cases to the next version. When a case is found to be wrong and is fixed or removed, account for it before comparing two runs, so a score change reflects the agent and not the set.
5. **Keep a held-out set.** Never use it for hillclimbing. Check against it before every release, to catch tuning to the eval set instead of the task.
6. **Agree sensitive-data handling before any data moves.**

**Graders:** turn each acceptance criterion into a grader. Use **code-based checks** where an answer can be matched exactly, and a **model grader against an SME-written rubric** for judgment calls, with SMEs reviewing a sample of the model grades. **Weight graders by what an error costs;** in most regulated workflows a missed error costs far more than a false alarm. Reference: Anthropic's "Demystifying evals for AI agents".

**Exit gate (Step 07):**

- [ ] Data source chosen and justified; sensitive-data handling agreed.
- [ ] Golden dataset v1 frozen, in production proportions, with rationales.
- [ ] Held-out set separated and never used for tuning.
- [ ] Every acceptance criterion maps to at least one grader; graders weighted by error cost.
- [ ] One-command harness reports a comparable score; SMEs have a way to review without code.

## Step 08 · Hillclimb on the evals

**Goal:** improve the agent iteratively until it meets the acceptance criteria on the golden dataset.

**Output:** the hillclimb log in section 4 of [EVAL-PLAN-TEMPLATE.md](../assets/EVAL-PLAN-TEMPLATE.md).

**Before starting, set a budget and a stop rule.** Each full round runs every case plus the graders, and long agent runs get expensive. Use a small subset for quick checks; save full runs for changes worth confirming.

```mermaid
flowchart LR
    A["1 · Run the full set<br/>every case, several trials each"] --> B["2 · Read the traces<br/>mark the step where it went wrong"]
    B --> C["3 · Cluster the failures<br/>fix the most common mode first"]
    C --> D["4 · Patch the primitives<br/>system prompt, tools or skills"]
    D -- "rerun the full set" --> A
```

1. **Run the full set,** ideally with several trials per case.
2. **Read the traces.** SMEs look at the output and the full transcript (tool calls, reasoning, intermediate results) and mark the good and bad steps.
3. **Cluster the failures.** Use an AI assistant to parse many trajectories and SME notes and report clusters of failure modes, such as stopping before verifying the output or choosing the wrong tool. **Fix the most common mode first, not the most recent case.** Clustering before patching keeps the agent tuned to the workflow, not to individual cases.
4. **Patch the primitives:** the system prompt, tools or skills. Rerun the full set to confirm the fix worked and nothing else regressed.

**Also fix the ground truth.** Sometimes the agent is right and the label is wrong, for example because the policy changed after the case was labelled. Correct it and note it in the eval-set changelog.

**Ship versioned releases** (v0 prototype, v1, v2, …) so you always know which version produced which result. Expect progress to be uneven: a version can regress, and the last stretch below the bar is usually the hardest. Continue until the agent meets the bar on the golden dataset, then confirm on the held-out set.

**Exit gate (Step 08):**

- [ ] Budget and stop rule recorded before the first round.
- [ ] Each release versioned, with score per grader and the failure cluster it targeted.
- [ ] Acceptance bar met on the golden dataset; held-out set confirms no overfitting.

## Step 09 · Set up the production environment

**Goal:** promote the stack to production once the agent clears the bar on the golden dataset.

**Output:** section 1 of [PROD-READINESS-TEMPLATE.md](../assets/PROD-READINESS-TEMPLATE.md).

The internal build team:

1. Deploys the MCP servers, containers and agent runtime from test to production.
2. Repoints every tool at the production systems of record, with production credentials.
3. Integrates the systems the agent reads from and writes back to (case management, ticketing, document stores).
4. Implements the trigger that starts the agent: a schedule, an upstream event, or a user request.
5. Deploys the agent UI where users and reviewers see and act on its output.
6. Implements the agent identity, access controls and entitlements agreed in Step 05.

Then run a **production smoke test**: the agent reaches every tool and completes a case end to end.

**Exit gate (Step 09):**

- [ ] All six promotion items done and checked.
- [ ] Entitlements in production match the acceptance criteria exactly.
- [ ] Smoke test passed: every tool reachable, one case completed.

## Step 10 · Run in production shadow mode

**Goal:** prove the agent on live cases without acting on its output.

**Output:** section 2 of [PROD-READINESS-TEMPLATE.md](../assets/PROD-READINESS-TEMPLATE.md) (the shadow-mode report).

Run the agent on live cases alongside the current process. **SMEs grade the agent and the current process on the same rubric.** Every agent error found goes into the golden dataset, and hillclimbing continues. Shadow mode also builds confidence before go-live, **measures cost and latency**, and surfaces integration problems that never appear in a test environment.

**Get into shadow mode as early as possible.** Hillclimbing can continue here, which reduces or removes the need to hillclimb on snapshots. Keep snapshotting live cases into the static eval set while the agent works on real cases.

**Exit gate (Step 10):**

- [ ] Shadow run long enough to cover the case mix (record period and case count).
- [ ] Agent and current process graded on the same rubric; comparison recorded.
- [ ] New errors added to the golden dataset; any regressions resolved.
- [ ] Cost per case and latency measured against expectations.
- [ ] Performance by case type recorded (this drives the phased rollout in Step 12).

## Phase 3 exit gate

- [ ] The locked acceptance bar is met on the golden dataset and held-out set, with no critical errors outstanding.
- [ ] Shadow mode on live cases confirms the result.
- [ ] Evidence pack assembled for Step 11: scores by version, shadow comparison, cost, latency, open risks.
