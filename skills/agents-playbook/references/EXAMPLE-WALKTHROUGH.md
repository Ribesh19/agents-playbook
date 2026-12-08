# Worked example: invoice exceptions agent

A compact, fictional run through all 13 steps, to show the level of detail each artifact needs. All numbers are illustrative. Use it to calibrate your own drafts, not as a source of facts.

## Contents

- [The setup](#the-setup)
- [Phase 1 · Step 01](#phase-1--step-01)
- [Phase 2 · Steps 02–05](#phase-2--steps-0205)
- [Phase 3 · Steps 06–10](#phase-3--steps-0610)
- [Phase 4 · Step 11](#phase-4--step-11)
- [Phase 5 · Steps 12–13](#phase-5--steps-1213)
- [What made it work](#what-made-it-work)

## The setup

A mid-size manufacturer's accounts payable team handles about 4,000 supplier invoices a month. The finance director asks for "an AI agent for AP".

## Phase 1 · Step 01

**Simpler solutions first.** Walking the process step by step:

| Step | Type | Best handled by |
| --- | --- | --- |
| Capture invoice fields from PDF | Fetch-and-format | Existing invoice-capture product |
| Three-way match (invoice, PO, goods receipt) within 2% | Deterministic | ERP matching rules (plain code) |
| Approve matched invoices | Deterministic | ERP workflow |
| Investigate failed matches (about 900 a month) and propose a fix | Judgment | **Agent candidate** |
| Approve payment of an exception | Human decision | Clerk (stays human) |

So the "AP agent" becomes a narrower use case: **investigate failed matches and draft the resolution for a clerk.** Matching itself is routed to **Redirect**.

**Checkpoint 1 (exceptions agent).** Technical 8/10: multi-system (ERP, receiving, supplier email), judgment on partial deliveries and price changes, an exceptions SOP exists, output is a checkable resolution memo; "done" is definable. Commercial 7/10: about 12 clerk-minutes per exception, high volume, errors are caught by the clerk's approval (a compensating control), durable; durability scored 1 because invoice-capture vendors are adding exception handling. Both halves are 7 or more and no criterion scored 0, so the quadrant is highest priority build. Commercial sits right on the line, so Step 02's baseline must confirm the minutes saved.

**Checkpoint 2.** ERP read API ✅; test environment 📅 (four weeks); SOP ✅ but two years old; live data snapshots 📅 (needs data-owner approval); business DRI ✅ (AP manager); SMEs 📅 (two senior clerks, four hours a week, from next month); internal audit review ❌ not started.

**Route: Delay** for three weeks, with four long-lead items started on day one: test environment, snapshot approval, SME time, internal audit kickoff. Re-scored to **Build** when they landed.

## Phase 2 · Steps 02–05

**Step 02, discovery.** The ARD was opened on day one. Three 45-minute sessions with the senior clerks, recorded and analyzed afterwards. Findings: seven exception causes cover 92% of cases (partial delivery, late goods receipt, unit-of-measure mismatch, freight line, price change, duplicate, wrong PO). The SOP was missing the unit-of-measure and freight rules that clerks applied by instinct. Baseline: 900 exceptions a month, median resolution 2.1 days, 3% of resolutions later reversed.

**Step 03, architecture.** The target state removes the clerk's manual lookups; the clerk now approves a drafted resolution instead of building one. Pattern: a router classifies the cause, then a single agent investigates with read-only tools and writes a resolution memo with evidence. Cases it cannot classify go to the clerk queue unchanged.

**Step 04, platform.** No existing agent platform, so this build creates one for Finance: two MCP servers (ERP, supplier email archive), tools shaped around tasks (`find_receipts_for_po`, `get_price_history`), not around endpoints. Runtime self-hosted in the finance cloud account because supplier banking data may not leave it. The Finance platform team will operate it after launch.

**Step 05, acceptance criteria** (agreed in writing with the AP manager, finance controller and internal audit; the controller is the single go-live owner):

| Area | Agreed |
| --- | --- |
| Accuracy | Tier 1 (payment amount or payee affected): 98% correct resolution; Tier 2 (timing, documentation): 90% |
| Critical errors | Proposing payment to a changed bank account; approving a duplicate; any write to the ERP |
| Human checkpoints | Every resolution approved by a clerk at launch |
| Entitlements | Read: ERP AP and purchasing, receiving, supplier email. Write: none. Human-only: payment approval, vendor master changes |
| Interaction | Triggered by a failed match; memo shown in the clerk's queue; one-click reject with reason |
| Business metrics | Leading: clerk acceptance rate. Lagging: median resolution time, reversal rate |

Targets were set as a starting point, adjusted once after the first experiments on real data (Tier 2 lowered from 95% to 90%, with audit's agreement), then locked before production testing.

## Phase 3 · Steps 06–10

**Step 06, prototype.** Built from the SOP and ARD in a week; the clerks' reaction to the demo surfaced two missing exception causes.

**Step 07, evals.** Golden dataset v1: a snapshot of every exception in three months (about 2,600 cases), served through mock MCP servers with production's shape. 600 cases held out, sampled so that Tier 1 (payment amount or payee) has 300 of them: enough to tell a 98% agent from a 95% one, which 150 mixed cases could not. Graders: code checks for amounts and payee; a model grader against a clerk-written rubric for the reasoning, with clerks reviewing 10% of the model grades. Missed critical errors weighted ten times a false alarm.

**Step 08, hillclimb.** Budget and stop rule set first: eight full rounds or two rounds without gain.

| Release | Score | Cluster fixed | Note |
| --- | --- | --- | --- |
| v0 | 61% | — | Prototype |
| v1 | 74% | Stopped before checking goods receipts | Added a verification step to the skill |
| v2 | 81% | Wrong tool for freight lines | Rewrote the freight tool description |
| v3 | 79% | Unit-of-measure conversions | Regressed on price changes; reverted part of the change |
| v4 | 91% | Unit-of-measure, done properly | Held-out set: 89% |
| v5 | Tier 1 98.4%, Tier 2 92% | Price-change rationale | Six labels corrected (policy had changed); held-out 96.7% / 91%: Tier 1 below the bar, so not promoted |
| v6 | Tier 1 98.6%, Tier 2 92% | Supplier credit notes netted twice | Held-out 98.3% / 90.5%: both tiers meet the bar |

**Step 09, production.** Servers and runtime promoted, tools repointed at production with a dedicated agent identity, memo panel added to the clerk queue, smoke test passed on one live exception.

**Step 10, shadow mode.** Four weeks, 820 live exceptions, graded alongside the clerks on the same rubric. Two integration issues found that never appeared in test (attachments over 10 MB, a second ERP company code). Eleven new errors added to the golden dataset (v2). Cost per case and latency within the expected range. Strongest case types: partial delivery and late goods receipt.

## Phase 4 · Step 11

Evidence laid against each criterion; no critical errors in shadow mode. Operational readiness: owner named, rollback trigger defined, clerks trained, AP procedure updated. **The controller recorded GO**; sponsor and internal audit signed the same day. The meeting took 20 minutes because nobody was seeing the bar for the first time.

## Phase 5 · Steps 12–13

**Step 12.** Phased rollout: partial delivery and late goods receipt first, the other causes four weeks later. Review: 100% clerk approval at launch; moving to a 25% sample on Tier 2 requires eight weeks at or above target with no critical errors. Rollback trigger: "any proposed payment to a changed bank account, or Tier 1 accuracy below 97% on the weekly sample: switch the memo panel off." Training message for clerks: the agent does the lookups; you keep the decision, and rejecting a memo is expected.

**Step 13.** Owner: the AP systems lead plus a senior clerk. Prompt, tool and model changes go through finance change control with the full eval suite. Weekly sampled QA; alerts on acceptance-rate drift and cost per case. When the freight policy changed in month three, the skill and the SOP were updated in the same release.

**Lap retrospective.** The Finance MCP servers, runtime and eval harness now exist, so the next use case (supplier onboarding checks) starts at Step 01 on the same platform.

## What made it work

- Narrowing "an AP agent" to the judgment-heavy exceptions in Step 01.
- Starting the test environment, data approval and audit review on day one.
- A single go-live owner named in Step 05, and a bar locked before shadow mode.
- Fixing the most common failure cluster each round, and correcting the ground truth when the policy had changed.
- Holding v5 back when the held-out set missed the Tier 1 bar, even though the golden dataset passed.
