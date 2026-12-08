# Glossary

Use these terms consistently in every artifact.

| Term | Meaning |
| --- | --- |
| **Acceptance bar** | The set of acceptance criteria and targets agreed in Step 05 and locked before production testing. A gate for go-live, not a ceiling. |
| **Acceptance criteria** | Everything approvers judge the agent on: accuracy targets, critical errors, human-in-the-loop checkpoints, entitlements, interaction, business metrics. |
| **Agent-shaped** | A use case that needs model reasoning (multi-step orchestration, judgment, steerable by an SOP, checkable output, definable) and has real business impact. |
| **ARD (Agent Requirement Document)** | The agent's equivalent of a product requirement document, started on day one of discovery. |
| **Baseline metrics** | Today's volume, cycle time, error rate and quality measure, recorded in discovery as the value baseline. |
| **Business DRI** | The directly responsible individual on the business side, with authority to settle disputed cases and conflicting information. |
| **Compensating controls** | Layered checks (maker-checker, reconciliations, attestations) so one missed check does not put an agent error into the final output. |
| **Critical errors** | A short list, agreed with risk and compliance, of mistakes the agent must never make or that must always be caught. Tiered by risk. |
| **Entitlements** | What the agent may read, what it may write, and what stays human-only. |
| **Eval harness** | Tooling where one command runs every case through the agent, grades the results and reports a comparable score. |
| **Golden dataset** | Real cases with the inputs the agent sees and the outputs the work should produce. Versioned and locked per hillclimb round. |
| **Grader** | A check that scores one acceptance criterion: code-based for exact matches, or a model scoring against an SME rubric for judgment. |
| **Held-out set** | Cases never used for hillclimbing, checked before each release to catch tuning to the eval set. |
| **Hillclimbing** | Iteratively refining prompts, tools and skills to improve eval performance until the acceptance bar is met. |
| **Long-lead item** | Work owned by other teams that can take longer than the build: access, environments, security and architecture review, SME time. |
| **MCP server** | A Model Context Protocol server exposing a source system's reads and writes to the agent as task-shaped tools. Usually one per source system. |
| **Mock MCP server** | An MCP server serving production snapshots with the same shape as its production equivalent, used for evals. |
| **Primitives** | The parts you patch while hillclimbing: system prompt, tools, skills (and knowledge). |
| **Production shadow mode** | The agent runs on live cases beside the current process, without its output being acted on. SMEs grade both on the same rubric. |
| **Rollback trigger** | A condition specific enough that the on-call person can roll back without a meeting. |
| **Route** | The outcome of Step 01: Build, Delay, Redirect, or Backlog. |
| **SME** | Subject matter expert: a person who does or deeply knows the work today. |
| **SOP** | Standard operating procedure: the written description of how the work is done. |
| **Target state** | The redesigned end-to-end workflow with the agent in it, written at the same detail as the current state. |
| **Waiver** | A recorded exception to a gate: what is missing, why it is acceptable, owner, closing date. |
