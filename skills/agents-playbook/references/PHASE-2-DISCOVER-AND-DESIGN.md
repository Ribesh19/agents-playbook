# Phase 2 · Discover and design

Learn how the work is really done today, redesign it with an agent in it, design the platform it runs on, and agree in writing what the agent will be judged on. Discovery and design run together; each sharpens the other.

## Contents

- [Step 02 · Discover the use case](#step-02--discover-the-use-case)
- [Step 03 · Design the agent architecture](#step-03--design-the-agent-architecture)
- [Step 04 · Design the agent platform](#step-04--design-the-agent-platform)
- [Step 05 · Design the acceptance criteria](#step-05--design-the-acceptance-criteria)
- [Phase 2 exit gate](#phase-2-exit-gate)

## Step 02 · Discover the use case

**Goal:** capture the current-state workflow and baseline, and turn it into an Agent Requirement Document (ARD).

**Output:** [ARD-TEMPLATE.md](../assets/ARD-TEMPLATE.md), filled in.

In most organizations, how the work is done is not written down, or is written down and out of date. It lives with busy people, so discovery must spend their time well.

**Discovery moves fastest with:** well-defined SOPs; edge cases stated clearly; one business DRI who settles conflicting information; SMEs with dedicated review time; and recordings of discovery sessions that an AI assistant can analyze afterwards.

**How to run it:**

1. **Create the ARD on day one,** before most sections can be filled in. The gaps in the draft become the agenda for each session. A targeted session beats an open-ended interview.
2. Run **deep-dive sessions** with SMEs and engineers. Watch the workflow end to end. Capture each step, the systems and tools used, the decisions made, and where cases go when they don't fit.
3. **Record the baseline metrics:** volume, cycle time, error rate, and whatever quality measure the team already uses. These are the value baseline the agent is compared against later.
4. Give every risk and dependency an **owner** while still in discovery. Issues found now are resolved alongside the build; the same issues found the week before go-live push the date.
5. Use the draft to test **scope**. Too narrow, and it won't scale. Too wide, and it isn't technically feasible.

**ARD sections:** business problem and impact; current-state workflow; proposed agent scope; guardrails and human review; evaluation and success criteria; security and governance; roles, risks and timeline.

**If you have session recordings or transcripts,** offer to analyze them: extract steps, systems, decision points, exceptions and contradictions, then list the open questions for the DRI.

**Exit gate (Step 02):**

- [ ] Every ARD section has content or a named open question with an owner.
- [ ] Current-state workflow written step by step, with systems and decision points.
- [ ] Baseline metrics recorded, with source and date.
- [ ] Scope judged neither too narrow to scale nor too wide to build.

## Step 03 · Design the agent architecture

**Goal:** reimagine the process with an agent in it, then design the agent for that process.

**Output:** sections 1–2 of [AGENT-DESIGN-TEMPLATE.md](../assets/AGENT-DESIGN-TEMPLATE.md).

1. **Reimagine the process first.** What should the end-to-end workflow look like with an agent in it? Some steps disappear, some are added, the flow itself may change. Plan how it fits with the neighbouring workflows that depend on it.
2. **Write the target state** at the same level of detail as the current state, so SMEs can lay them side by side and confirm nothing they do today was dropped. For each step: who does it (agent or person), what people now do differently, where a person reviews the agent's work, and what happens to a case the agent cannot handle.
3. **Then design the agent:** the triggers, the tools, the decision points, the escalation paths, and how the work splits into sub-agents and tools. Start from simple composable patterns (prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer) and add autonomy only where the workflow needs it. See Anthropic's "Building effective agents".

```mermaid
flowchart LR
    T([Trigger]) --> A{Agent}
    A -->|tool call| S1[(System A)]
    A -->|tool call| S2[(System B)]
    A -->|delegates| SA[Sub-agent]
    A --> R{Confident and<br/>within entitlements?}
    R -- Yes --> O([Output to user / system])
    R -- No --> H[Human review queue]
    H --> O
```

Use a diagram like this in the design doc, with real names.

**Exit gate (Step 03):**

- [ ] Target-state workflow written at current-state detail, and confirmed side by side by SMEs.
- [ ] Every step assigned to agent or person; review points and the fallback for unhandled cases defined.
- [ ] Triggers, tools, decision points, escalation paths and sub-agent split documented.

## Step 04 · Design the agent platform

**Goal:** design what connects the agent to company systems and where it runs.

**Output:** section 3 of [AGENT-DESIGN-TEMPLATE.md](../assets/AGENT-DESIGN-TEMPLATE.md).

On the first build, design the platform alongside the use case, because it is hard to get right in the abstract. After that, **reuse it**: each new agent in the same business unit should build on the platform, not redesign it. One platform per enterprise or business unit works; one per use case does not. A shared runtime and MCP gateway cut this step dramatically for later use cases.

**Three parts:**

| Part | Design decisions |
| --- | --- |
| **MCP servers** | List the reads and writes each workflow step needs. Group them into servers, usually one per source system. Design tools around the agent's tasks, not as a mirror of every API endpoint. See "Writing effective tools for agents". |
| **Agent runtime** | The sandboxed environment where the agent runs and its tools execute. Decide isolation, credential handling, and network access. See "Securely deploying AI agents". |
| **Supporting infrastructure** | Container lifecycle management, session state storage, and observability. Set these up early to save time in production setup. |

**Hosting:** managed by the model provider, by a third party, or self-hosted on your own infrastructure. Teams usually decide from existing constraints rather than the agent itself: where the data may go, what the platform team already runs, who maintains the agent after handover, and how much infrastructure they want to (and can) operate.

**Questions to ask:**

1. Is there already an agent platform, MCP gateway or runtime in this business unit we should build on?
2. For each system the agent touches: read, write, or both? Which credentials and network path?
3. Where may this data be processed and stored?
4. Who operates the platform after the build team leaves?

**Exit gate (Step 04):**

- [ ] Reads and writes per step listed and grouped into MCP servers; task-shaped tools sketched.
- [ ] Runtime isolation, credentials and network access decided.
- [ ] State storage, container lifecycle and observability covered.
- [ ] Hosting decided with its reasons; platform reuse (or the plan to reuse) recorded.

## Step 05 · Design the acceptance criteria

**Goal:** agree, in writing and before the build, everything the approvers will judge the agent on.

**Output:** [ACCEPTANCE-CRITERIA-TEMPLATE.md](../assets/ACCEPTANCE-CRITERIA-TEMPLATE.md), signed off.

| Criterion | What to define |
| --- | --- |
| Accuracy targets | How accuracy is measured, sampling coverage, and the regression-testing approach. |
| Critical errors | A short list, agreed with risk and compliance, of mistakes the agent must never make or that must always be caught. Tier risks and set an accuracy target per tier. |
| Human-in-the-loop checkpoints | Guardrails on high-risk or irreversible actions. |
| Entitlements | What the agent may read, what it may write, and what stays human-only. |
| Interaction | How the agent is triggered, where users see its output, how they escalate or override it. |
| Business metrics | Leading and lagging measures, and how each is baselined. |

**Rules for the bar:**

1. Agree it **in writing with the people who will sign off** go-live, before the build starts. Name the single decision owner now.
2. Treat specific numbers as a **starting point**. Adjust them once real experiments on real data show what is achievable.
3. **Lock the targets before production testing.** A bar that keeps moving is a top reason go-live slips.
4. The bar is a **gate, not a ceiling**. The team can keep improving the agent after launch.

```mermaid
flowchart TB
    subgraph BAD["Bar set after the results"]
      direction LR
      b1[Agent reaches the bar] --> b2[Approvers raise the bar or<br/>bring up undiscussed edge cases] --> b3[Team sent back to hillclimbing] --> b1
    end
    subgraph GOOD["Bar agreed at design time"]
      direction LR
      g1["Phase 2: criteria agreed<br/>with the people who sign off"] --> g2["Phase 3: evidence<br/>gathered against that bar"] --> g3["Phase 4: a mechanical<br/>go / no-go decision"]
    end
```

**Questions to ask:**

1. Who signs off go-live, and who is the single person who makes the final call?
2. What are the mistakes that must never reach the output? Which risk tier is each?
3. What does today's process achieve on accuracy? (The agent's bar is usually set relative to it.)
4. Which actions are irreversible and need a human checkpoint?
5. Which business metric would make the sponsor call this a success in six months?

**Exit gate (Step 05):**

- [ ] All six criteria areas filled in.
- [ ] Critical errors agreed with risk and compliance, tiered, with per-tier targets.
- [ ] Single go-live decision owner named.
- [ ] Signed (or written approval recorded) by every approver; date and lock point recorded.

## Phase 2 exit gate

- [ ] Steps 02–05 gates all met or waived with owner and date.
- [ ] Long-lead tracker reviewed: access, environment and security review on track for Phase 3.
- [ ] Eval data source decided (live snapshot preferred; see Step 07).
