# Phase 5 · Sustain

Roll the agent out, reduce human review as it earns trust, and name an owner who keeps measuring it. Unlike Phases 1–4, this phase does not end until the agent is retired.

## Contents

- [Step 12 · Plan the rollout](#step-12--plan-the-rollout)
- [Step 13 · Maintain the agent](#step-13--maintain-the-agent)
- [What the lap leaves behind](#what-the-lap-leaves-behind)

## Step 12 · Plan the rollout

**Goal:** a rollout, review-reduction, cutover, rollback, training and change-management plan.

**Output:** sections 1–3 of [ROLLOUT-AND-OPERATIONS-TEMPLATE.md](../assets/ROLLOUT-AND-OPERATIONS-TEMPLATE.md).

**Choose the rollout shape:**

| Shape | Use when |
| --- | --- |
| All at once | Shadow mode was strong across every case type and the blast radius is small. |
| Phased by case type | Performance differed by case type. Start with the types where the agent did best in shadow mode, then widen. |
| Time-boxed pilot | Stakeholders need a bounded trial before committing. |

**Bring human review down the same way.** Most agents in regulated work launch with a person checking some or all output. Agree in advance with the business and risk teams **what evidence lets review drop** to a smaller sample.

```mermaid
flowchart LR
    R1["Launch<br/>review 100% of output"] -- "agreed evidence met" --> R2["Review a large sample"]
    R2 -- "agreed evidence met" --> R3["Review a small sample<br/>+ critical-error checks"]
    R3 -. "drift or critical error" .-> R1
```

**Cutover and rollback:**

- Plan the cutover before go-live, **including cases already in flight.**
- Define a **rollback trigger** specific enough that whoever is on call can act on it without a meeting (for example: "critical-error rate above X in any 24 hours" or "any write outside entitlements").

**Training:** everyone who works with the agent needs to know what it does, what it does not do, how to escalate, and how to override it. Make clear that **overriding it is expected**, not a sign that something broke.

**Change management:** training alone rarely changes how people work. For each user group, explain **why** to use it: what gets easier, what changes in their day, and what stays with them.

**Exit gate (Step 12):**

- [ ] Rollout shape chosen, with the case-type order if phased.
- [ ] Review-reduction stages and the evidence for each agreed with business and risk.
- [ ] Cutover plan covers in-flight cases; rollback trigger is specific and actionable.
- [ ] Training and per-group change-management messages ready.

## Step 13 · Maintain the agent

**Goal:** the agent keeps working and keeps getting better after the build team moves on.

**Output:** section 4 of [ROLLOUT-AND-OPERATIONS-TEMPLATE.md](../assets/ROLLOUT-AND-OPERATIONS-TEMPLATE.md).

1. **Name the owner before go-live,** usually the use case's tech lead together with the SME lead. The owner keeps the runbooks, eval suite, prompts and rollback procedure current, so people other than the original team can run and change the agent.
2. **Join the company's release process.** Changes to prompts, tools or the model are reviewed, tested against the eval suite, and rolled out in stages, like any production system. Review release and governance frameworks early, and adapt them for agents where needed.
3. **Measure the agent:**
   - Sampled QA on live output.
   - Regression evals on every change, **including model upgrades.**
   - Alerts on drift and on cost per case.
   - Every wrong case reviewers find goes into the golden dataset.
   With the eval suite in place, a model upgrade becomes a routine change rather than a project.
4. **Keep the agent and the SOP in step.** When a procedure changes, update the agent's instructions at the same time, so it never works from old and new guidance side by side. In reverse, every decision SMEs made during the build goes back into the SOP, so people benefit too.

```mermaid
flowchart LR
    LIVE[Live agent] --> QA[Sampled QA]
    QA -- "wrong case" --> GD[(Golden dataset)]
    CH["Change: prompt, tool,<br/>model upgrade, SOP update"] --> REG[Regression evals] --> STAGE[Staged release] --> LIVE
    GD --> REG
    LIVE --> MON["Alerts: drift,<br/>cost per case"]
    MON -. "breach" .-> RB[Rollback trigger]
```

**Exit gate (Step 13, checked again at every review):**

- [ ] Owner (tech lead + SME lead) named and accepted.
- [ ] Runbooks, eval suite, prompts and rollback procedure documented and current.
- [ ] Agent changes go through the company release process with regression evals.
- [ ] QA sampling, drift alerts and cost-per-case alerts running.
- [ ] SOP ↔ agent instruction sync process agreed.

## What the lap leaves behind

The production agent is only one output. Record in `PLAYBOOK.md` which of these now exist and can be reused:

- Use case prioritization checkpoints
- MCP servers
- Agent runtime
- Eval suite
- Acceptance-criteria framework
- Runbooks
- A team that has been through the loop once

The long pole is rarely the build; it is environment setup, system access, expert availability, scope and sign-off. Before the next use case, note what shortened (or would have shortened) those: technical readiness checked before kickoff, SMEs with real time allocated, and acceptance criteria agreed with approvers up front. The next use case restarts at Step 01 on the same platform.
