# Step 01 · Use case scorecard: <use case name>

> Date: <YYYY-MM-DD> · Facilitated with: <names>

## 1. Definition

- **Trigger** (one sentence): 
- **Inputs** (one sentence): 
- **Done looks like** (one sentence): 
- **Who does it today, and how often**: 

## 2. Rule out simpler solutions

| Workflow step | Deterministic / Judgment / Fetch-and-format | Best handled by (code, ML, solver, single API call, existing product, agent) |
| --- | --- | --- |
| | | |

Is the whole process deterministic once the rules are written down? **Yes / No**. If yes, route to Redirect.

## 3. Checkpoint 1: agent-shaped?

Score 0 = no, 1 = partly, 2 = yes. Each total: 7 or more is high, 6 or less is low. A 0 on Definability or Error tolerance is a red flag: not agent-shaped yet.

| Technical fit | Score | Reason |
| --- | --- | --- |
| Orchestration: multiple steps and systems with reasoning between them | | |
| Judgment: interpretation of context, ambiguity or policy | | |
| Steerability: an SOP, policy or template exists or can be written in days | | |
| Verifiable output: structured and checkable | | |
| Definability: trigger, inputs and done each stated in one sentence | | |
| **Technical total (/10)** | | |

| Commercial fit | Score | Reason |
| --- | --- | --- |
| Business value: measurable outcome (cost, cycle time, capacity, revenue, risk) | | |
| Volume and frequency: clears ROI once cost per case is counted | | |
| Error tolerance: the workflow can absorb the agent's failure modes (with which controls?) | | |
| Compensating controls: layered so one miss doesn't reach the output | | |
| Durability: still worth having in a year | | |
| **Commercial total (/10)** | | |

**Quadrant:** Highest priority build / Prove the tech case / Prove the business case / Deprioritize
**Red flags (any 0):** 
**Checkpoint 1 answer:** Yes / Yes, with a proof first (what proof, by when) / No
**Watch-outs for this quadrant:** 

## 4. Checkpoint 2: ready to build?

| Area | ✅ In place / 📅 Firm date / ❌ Missing | Detail | Owner | Date |
| --- | --- | --- | --- | --- |
| Systems and environments (APIs named, credentials, network, prod-like test env) | | | | |
| Process knowledge (SOPs, decision logic, instinctive edge cases) | | | | |
| Data access (live read access, snapshots) | | | | |
| People (business DRI, SMEs with weekly time, connector engineer, exec sponsor, adopting teams) | | | | |
| Security and compliance (review path started, runs parallel to build) | | | | |

Copy every 📅 or ❌ item into the long-lead tracker in `PLAYBOOK.md`.

## 5. Route

**Route:** Build / Delay / Redirect / Backlog

- Reason: 
- If Delay, what must change (owner, date): 
- If Redirect, recommended tool or approach: 
- If Build, dedicated team: 
