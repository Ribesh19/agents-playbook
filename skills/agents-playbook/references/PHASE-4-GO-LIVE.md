# Phase 4 · Go live

Make the go/no-go decision from the evidence and finalize sign-off.

## Step 11 · Finalize go-live sign-off

**Goal:** a recorded go or no-go decision, made by one owner, against the bar agreed in Step 05, using evidence gathered in Phase 3.

**Output:** [GO-LIVE-DECISION-RECORD.md](../assets/GO-LIVE-DECISION-RECORD.md).

If Phases 2 and 3 were done well, this step is close to mechanical. The approvers are confirming a bar they set, with evidence they asked for.

```mermaid
flowchart LR
    AC["Acceptance criteria<br/>(locked in Step 05)"] --> CMP{Evidence meets<br/>every criterion?}
    EV["Evidence pack<br/>(Steps 07-10)"] --> CMP
    CMP -- Yes --> OPS{Operations ready?<br/>owner, rollback trigger,<br/>trained team, governance docs}
    CMP -- No --> NOGO["No-go: record gaps,<br/>return to Step 08 or 10"]
    OPS -- Yes --> GO["Go: sponsor and<br/>governance sign-off recorded"]
    OPS -- No --> HOLD["Hold: close the<br/>operational gaps first"]
```

**How to run it:**

1. Lay each acceptance criterion next to its evidence. Mark met, not met, or met with a waiver.
2. Check the **critical-errors list** on its own. One unresolved critical error is a no-go unless the approvers explicitly accept it in writing.
3. Confirm **operational readiness** (see below).
4. The single decision owner records go or no-go, with the evidence.
5. Collect sign-off from the business sponsor and every required governance stakeholder.

**Two failure modes are still common here:**

| Failure mode | What it looks like | Fix |
| --- | --- | --- |
| No single decision owner | Several stakeholders each hold part of the decision, so nobody can make the call and go/no-go stalls. | Name one owner (ideally back in Step 05). Others advise; one decides. |
| Operations are not ready | No named owner, no rollback trigger, no trained team. In regulated settings, governance documents still describe the old process. | Pull Step 12 and 13 planning forward; update governance documents before launch. |

**Questions to ask:**

1. Who is the one person making this call today?
2. Is there any criterion where the evidence is thin or the approvers will want more?
3. Who is on call in week one, and what exactly triggers a rollback?
4. Do the governance and procedure documents describe the process with the agent in it?

**Exit gate (Step 11):**

- [ ] Every acceptance criterion has evidence and a status.
- [ ] Critical errors: none outstanding, or written acceptance from the approvers.
- [ ] Operational readiness confirmed: owner, rollback trigger, trained team, updated governance documents.
- [ ] Decision recorded by the single owner; sponsor and governance sign-offs recorded with dates.
