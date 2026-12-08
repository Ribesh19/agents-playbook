# Phase 1 · Prioritize

Decide whether this use case is agent-shaped, whether it is worth building, and whether the organization is ready to build it now.

## Contents

- [Before Step 01: ambition and pace](#before-step-01-ambition-and-pace)
- [Step 01 · Prioritize the use case](#step-01--prioritize-the-use-case)
  - [The two checkpoints and four routes](#the-two-checkpoints-and-four-routes)
  - [Rule out simpler solutions first](#rule-out-simpler-solutions-first)
  - [Checkpoint 1: is it agent-shaped?](#checkpoint-1-is-it-agent-shaped)
  - [The fit grid](#the-fit-grid)
  - [Checkpoint 2: is it ready to build?](#checkpoint-2-is-it-ready-to-build)
  - [Facilitation](#facilitation)
  - [Exit gate](#exit-gate)

## Before Step 01: ambition and pace

Use cases are chosen inside a strategy. Before scoring, ask once per organization (and record the answers in `PLAYBOOK.md` or `PORTFOLIO.md`):

- **Ambition:** how far toward the frontier does the organization want to go?
- **Pace:** piece by piece, many transformations in parallel, or a separate AI-native rebuild of part of the business?
- **Readiness to change:** how will people and ways of working be prepared?

If nobody can answer, note it as a risk and continue. The playbook works for a single use case, but priorities will shift without a strategy.

## Step 01 · Prioritize the use case

**Goal:** narrow a backlog (often tens to hundreds of ideas) to the use cases that are high value and ready to build, and give each candidate a clear route.

**Inputs:** a one-paragraph description of the use case; who does the work today; rough volume.

**Output:** a completed [USE-CASE-SCORECARD.md](../assets/USE-CASE-SCORECARD.md), and for a backlog, [PORTFOLIO-TEMPLATE.md](../assets/PORTFOLIO-TEMPLATE.md).

### The two checkpoints and four routes

```mermaid
flowchart LR
    C(["Candidate use case<br/>from a customer, team or backlog"]) --> Q1{"Checkpoint 1<br/>Is it agent-shaped?"}
    Q1 -- Yes --> Q2a{"Checkpoint 2<br/>Ready to build?"}
    Q1 -- No --> Q2b{"Checkpoint 2<br/>Ready to build?"}
    Q2a -- Ready --> BUILD["BUILD<br/>Go to Phase 2"]
    Q2a -- Not yet --> DELAY["DELAY<br/>Stays on the roadmap<br/>while the gaps close"]
    Q2b -- Ready --> REDIRECT["REDIRECT<br/>Use other tooling: an existing<br/>AI product, plain code, ML, a solver"]
    Q2b -- Not yet --> BACKLOG["BACKLOG<br/>Revisit as models and<br/>readiness change"]
```

Every candidate leaves Step 01 with exactly one route. Only **Build** continues to Phase 2. **Delay** needs a short list of what must change and who owns each item.

| | Ready to build (Checkpoint 2) | Not ready yet |
| --- | --- | --- |
| **Agent-shaped** (Checkpoint 1 yes, including "yes, with a proof first") | Build | Delay |
| **Not agent-shaped** | Redirect to the better tool | Backlog |

How the fit scores turn into a Checkpoint 1 answer is set out under [The fit grid](#the-fit-grid).

### Rule out simpler solutions first

Before scoring, ask whether something else does the job better:

| If the work is mostly… | Prefer |
| --- | --- |
| Already covered by an existing AI product the team can buy or use | That product |
| Fully deterministic once the rules are written down | Plain code or workflow automation |
| Prediction from historical data | A classical ML model |
| Optimization under constraints | An operations-research solver |
| A one-pass classification or summary | A single model API call |

Real processes are mixed. Walk the process **step by step** and mark each step as deterministic, judgment, or fetch-and-format. Recommend code for the deterministic steps even when the whole process becomes an agent.

```mermaid
flowchart TB
    subgraph D["Deterministic: same steps, same order, every time"]
      direction TB
      d1[Task arrives] --> d2[Pull the data] --> d3[Apply the rules] --> d4[Compute the result] --> d5[Deliver output]
    end
    subgraph J["High judgment: the agent picks its route from what it finds"]
      direction TB
      j1[Task arrives] --> j2[Read the documents]
      j1 --> j3[Query the systems]
      j1 --> j4[Check policy or precedent]
      j2 --> j5[Reconcile the figures]
      j3 --> j6[Flag for human review]
      j4 --> j7[Revise the approach]
      j7 --> j3
      j5 --> j8[Answer, with rationale]
      j6 --> j8
      j3 --> j8
    end
```

The classic mistake is an agent built for work that turns out to be fully deterministic once someone writes the rules down. If the left-hand picture fits, route to **Redirect**.

### Checkpoint 1: is it agent-shaped?

Ask each question. "Yes" or "mostly yes" across both halves points to an agent build. Score each 0 (no), 1 (partly), 2 (yes) in the scorecard and keep a one-line reason. Each half totals out of 10: **7 or more is high, 6 or less is low.** The totals are a guide, not a formula: write the reason next to every score so the team can argue with it.

**Technical fit: can an agent do this work well?**

| Criterion | Ask |
| --- | --- |
| Orchestration | Does the work cross several steps and systems, with reasoning between them? |
| Judgment | Does each case need interpretation of context, ambiguity or policy, rather than fixed rules? |
| Steerability | Is there a written SOP, policy or template to steer the agent? If not, could someone write one within days? |
| Verifiable output | Is the output structured and checkable (a report, filing, extraction, decision memo)? |
| Definability | Can you state the trigger, the inputs, and what "done" looks like, in one sentence each? |

**Commercial fit: should we build it?**

| Criterion | Ask |
| --- | --- |
| Business value | Is there a measurable outcome the business cares about: cost, cycle time, capacity, revenue, risk? |
| Volume and frequency | Is there enough volume that automation clears an ROI bar once cost per case is counted? |
| Error tolerance | Can the workflow tolerate how this agent fails? If not, what review and controls would make it tolerable? |
| Compensating controls | Are controls layered (maker-checker, reconciliations, attestations) so one missed check does not put an agent error into the final output? |
| Durability | Will this still be worth having in a year, or will new model capabilities make it unnecessary soon? |

### The fit grid

Place the use case using the two halves of the checklist:

```mermaid
quadrantChart
    title Where does the use case land?
    x-axis Low technical fit --> High technical fit
    y-axis Low commercial fit --> High commercial fit
    quadrant-1 Highest priority build
    quadrant-2 Prove the tech case
    quadrant-3 Deprioritize
    quadrant-4 Prove the business case
```

| Quadrant | Meaning | Watch out |
| --- | --- | --- |
| High technical, high commercial | Highest priority build | — |
| Low technical, high commercial | Agent candidate: prove the tech case | Confirm that reasoning beats rules or robotic process automation before committing. Risk: over-engineering. |
| High technical, low commercial | Agent candidate: prove the business case | Put the right human-in-the-loop controls in place and show the work repeats at scale before expanding. |
| Low on both | Deprioritize | — |

**Red flags override the totals.** A 0 on **Definability** or **Error tolerance** means the use case is not agent-shaped yet, whatever the totals say: nobody can state what done looks like, or nobody can live with how it fails. A 0 on any other criterion is a named risk the route must address.

**From the grid to Checkpoint 1:**

| Grid result | Checkpoint 1 answer |
| --- | --- |
| Highest priority build, no red flags | **Yes**, agent-shaped |
| Prove the tech case, or prove the business case, no red flags | **Yes, with a proof first.** The first Build milestone is a time-boxed proof of the weak half (a prototype on real cases, or a cost-per-case model against the baseline), with a stop date |
| Deprioritize, or any red flag | **No**, not agent-shaped yet |
| The whole process is deterministic once written down | **No**: route the work to plain code |

### Checkpoint 2: is it ready to build?

A use case can be agent-shaped and valuable and still not be ready. For each item, the answer must be **in place** or **has a firm date**. Only then is a dedicated team assigned.

| Area | Ready means |
| --- | --- |
| Systems and environments | Source systems and APIs named; credentials and network paths confirmed; a test environment that mirrors production, so connectors and the production environment are not blocked later. |
| Process knowledge | Current SOPs, documented decision logic, and the edge cases experienced people handle by instinct. |
| Data access | Read access to live production data, ideally with a way to snapshot it, so evals come from real systems rather than hand-picked history. |
| People | A business DRI who can settle disputed cases; SMEs with dedicated weekly review time; an engineer who can build and deploy connectors; an executive sponsor who can unblock; and teams ready to adopt new ways of working. |
| Security and compliance | The review path identified and started early enough to run in parallel with the build, not at go-live. |

Most schedule risk sits in this table. Add every item that is not yet in place to the **long-lead tracker** in `PLAYBOOK.md` with an owner and a date, and start access requests, environment provisioning and reviews on day one.

### Facilitation

Suggested first round (adapt to what you already know):

1. Describe the trigger, inputs and "done" in one sentence each. (Definability)
2. Walk me through how one case is handled today, step by step. Which steps follow fixed rules? (Deterministic split)
3. Roughly how many cases per week, and what does one cost today in time or money? (Volume, value)
4. What is the worst plausible mistake, and what catches it today? (Error tolerance, controls)
5. Who would be the business DRI, and which SMEs could give weekly review time? (People readiness)

Then a second round on whatever scored 0 or 1, and on readiness dates.

### Exit gate

- [ ] Simpler solutions considered step by step; deterministic steps marked for code.
- [ ] Technical and commercial checklists scored with reasons; grid quadrant, red flags and Checkpoint 1 answer recorded.
- [ ] Every readiness item is in place or has an owner and a firm date.
- [ ] Long-lead items (access, environments, security review) started or scheduled.
- [ ] Route recorded: Build, Delay, Redirect, or Backlog. For Delay, the list of what must change.
- [ ] For Build: a dedicated team named, including the business DRI and SMEs.
