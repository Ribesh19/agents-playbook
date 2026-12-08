# Rollout and operations plan: <use case name>

> Covers Steps 12–13. Owner: <tech lead> + <SME lead> · Last reviewed: <YYYY-MM-DD>

## 1. Rollout (Step 12)

- **Shape:** all at once / phased by case type / time-boxed pilot
- Why:

| Wave | Case types or users | Start | Entry evidence |
| --- | --- | --- | --- |
| 1 | (best shadow-mode performers) | | |
| 2 | | | |

**Human review reduction**, agreed with business and risk:

| Stage | Review level | Evidence needed to move to the next stage | Agreed by |
| --- | --- | --- | --- |
| Launch | 100% / <x>% | | |
| Stage 2 | | | |
| Steady state | | | |

## 2. Cutover and rollback (Step 12)

- In-flight cases at cutover are handled by:
- **Rollback trigger** (specific enough to act on without a meeting):
- Rollback steps:
- On-call for the first weeks:

## 3. Training and change management (Step 12)

Training covers: what it does · what it does not do · how to escalate · how to override (and that overriding is expected).

| User group | What gets easier | What changes in their day | What stays with them | Training date |
| --- | --- | --- | --- | --- |

## 4. Maintenance (Step 13)

**Owned assets**

| Asset | Location | Last updated |
| --- | --- | --- |
| Runbooks | | |
| Eval suite (golden + held-out) | | |
| Prompts and skills | | |
| Rollback procedure | | |

**Release process:** changes to prompts, tools or the model → review → regression evals → staged rollout. Process link:

**Measurement**

| Signal | Method | Frequency | Alert threshold | Who is alerted |
| --- | --- | --- | --- | --- |
| Live output quality | Sampled QA | | | |
| Regression | Eval suite on every change and model upgrade | per change | | |
| Drift | | | | |
| Cost per case | | | | |

- Reviewer-found errors added to the golden dataset by:

**SOP ↔ agent sync**

- When the SOP changes, the agent's instructions are updated by <who>, in the same release.
- Decisions SMEs made during the build are written back into the SOP by <who>, by <date>.
