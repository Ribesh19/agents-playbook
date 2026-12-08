---
tags: [agents-playbook]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Our steering committee meets tomorrow. Write me the status brief for them from our playbook state below.

```markdown
# Agent playbook: KYC document review
> Slug: `kyc-review` · Started: 2026-09-01 · Last updated: 2026-12-01

## Status
| Phase | Step | Status | Gate |
| --- | --- | --- | --- |
| 1 Prioritize | 01 | done | ✅ |
| 2 Discover & design | 02 ARD | done | ✅ |
| | 03 Architecture | done | ✅ |
| | 04 Platform | done | ⚠️ waived: shared MCP gateway not ready, direct connectors used |
| | 05 Acceptance criteria | in progress | ❌ critical-error tiers not signed by Compliance |
| 3 Build & evaluate | 06 Prototype | done | ✅ |
| | 07 Evals | in progress | ⚠️ 420-case snapshot v1 frozen; no held-out set yet |
| | 08 Hillclimb | in progress | ❌ v3: 91% overall vs 95% draft target |

**Current step:** 05 and 08 in parallel · **Route:** Build

## People
| Role | Name |
| --- | --- |
| Executive sponsor | Dana Ruiz (COO) |
| Go-live decision owner | not named |
| Business DRI | Priya Shah |

## Long-lead tracker
| Item | Owner | Needed by | Status |
| --- | --- | --- | --- |
| Production read access to case system | IT Access (M. Chen) | 2026-11-15 | overdue |
| Security architecture review | InfoSec (J. Okafor) | 2026-12-15 | in progress |
| SME weekly time (2 analysts x 4h) | Priya Shah | 2026-10-01 | only 2h/week granted |

## Risks
| Risk | Owner |
| --- | --- |
| Acceptance bar may move: Compliance wants 98% on sanctions hits | Priya Shah |
```
