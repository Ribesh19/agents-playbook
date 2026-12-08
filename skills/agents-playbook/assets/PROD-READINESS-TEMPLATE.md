# Production readiness and shadow mode: <use case name>

> Covers Steps 09–10. Release promoted: <vX> · Last updated: <YYYY-MM-DD>

## 1. Production environment (Step 09)

| # | Item | Owner | Done | Notes |
| --- | --- | --- | --- | --- |
| 1 | MCP servers, containers and runtime deployed from test to production | | | |
| 2 | Every tool repointed at production systems of record with production credentials | | | |
| 3 | Integrated with surrounding systems (case management, ticketing, document stores) | | | |
| 4 | Trigger implemented (schedule / upstream event / user request) | | | |
| 5 | Agent UI deployed for users and reviewers | | | |
| 6 | Agent identity, access controls and entitlements match the acceptance criteria | | | |

**Smoke test:** every tool reachable ☐ · one case completed end to end ☐ · date: ____

## 2. Shadow-mode report (Step 10)

- Period: <from> to <to> · Live cases: <n>
- Rubric used (same for agent and current process): <link>

| Measure | Agent | Current process | Acceptance target |
| --- | --- | --- | --- |
| Accuracy (overall) | | | |
| Accuracy by risk tier | | | |
| Critical errors | | | |
| Cycle time / latency | | | |
| Cost per case | | | |

**By case type** (drives the phased rollout)

| Case type | Volume | Agent accuracy | Current accuracy | Ready for rollout first? |
| --- | --- | --- | --- | --- |

**Integration issues found in production**

| Issue | Impact | Fix | Status |
| --- | --- | --- | --- |

- New errors added to the golden dataset: <n>, now eval set version <vN>
- Hillclimb releases during shadow mode: 
