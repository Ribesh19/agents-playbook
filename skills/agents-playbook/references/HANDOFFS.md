# Hand-offs to technical skills

This playbook covers the process. Several steps need engineering work that other skills or tools do better. At those points, hand off: state what the work must achieve (from the playbook's artifacts), let the technical skill or the team do it, then return and check the step's exit gate.

Before handing off, check which skills the harness actually has. Names differ between harnesses and installs, so match by purpose, not by exact name. If none fits, give the team the requirements and continue the playbook.

## Where hand-offs happen

| Step | Work to hand off | Look for a skill or tool that… | Pass it |
| --- | --- | --- | --- |
| 04 | MCP server design and build | builds MCP servers (for example an "MCP builder" skill) | The reads and writes per workflow step, grouped per source system; the task-shaped tool list from the agent design |
| 04 | Runtime, sandboxing, hosting | covers the chosen runtime or sandbox platform | Isolation, credential and network decisions; hosting constraints |
| 06 | Agent prototype and first working version | builds agents in the team's chosen framework or SDK (for example a "build agents", agent SDK or model API skill) | The SOP, the ARD scope, the target-state workflow, the agent design, the entitlements |
| 06, 08 | The agent's own **skills** (one of its four building blocks) | creates and tests Agent Skills (for example a "skill creator" skill) | The SOP sections each skill encodes, plus the failure cluster being fixed |
| 07 | Eval harness, graders, review UI | builds evals or test harnesses for the chosen stack | The acceptance criteria, grader list and weights, golden dataset location |
| 09 | Deployment to production | covers the team's deployment platform | The promotion checklist and entitlements |

## Choosing a framework (Step 06)

The playbook is framework-neutral. When the team has not chosen one, help them decide using constraints already captured in Steps 02–05, not preference:

- **Where the agent's behavior lives.** Prefer setups where instructions, tools and skills are files under version control. Hillclimbing (Step 08) patches these primitives and ships versioned releases, so they must be diffable and reviewable.
- **Durability.** Long or scheduled work needs sessions that survive restarts and deploys.
- **Isolation.** If the agent runs generated or untrusted code, it needs a sandbox (Step 04).
- **Connections.** Managed auth to source systems and MCP servers, matching the entitlements in Step 05.
- **Evals.** The framework must let one command run the golden dataset and report a score (Step 07).
- **Existing platform.** If the business unit already runs an agent platform, build on it (Step 04). A new framework per use case repeats the "one platform per use case" failure mode.

Record the choice and its reasons in the decision log in `PLAYBOOK.md`.

## Writing the agent's own skills (Steps 06 and 08)

Skills are how the agent learns "how the work is done here". Treat each one like a small product:

1. **One skill per coherent part of the SOP,** named for what it does, with a description that says when it applies.
2. **Draft, then test on real cases** from the golden dataset, comparing runs with and without the skill so you know it helps.
3. **Have SMEs review outputs,** not the skill text. Their corrections become eval cases (Step 07) and skill edits (Step 08).
4. **Generalize fixes.** Patch for the failure cluster, not the single case, and explain the reason in the skill instead of adding rigid rules.
5. **Version skills with the agent release** so every score maps to the exact skill text that produced it.
