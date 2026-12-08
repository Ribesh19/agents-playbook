# Enterprise controls overlay

> This overlay is this skill's own addition. It is not part of the source article.

Apply this overlay in regulated or high-risk settings: financial services, insurance, healthcare, public sector, or any agent that touches customers' money, rights, safety or personal data. It adds checks to the existing steps; it does not replace the organization's own policies, legal advice or regulatory obligations. Ask which frameworks apply to them and use their terms.

## Contents

- [Who to involve, and when](#who-to-involve-and-when)
- [Additions by step](#additions-by-step)
- [Agent-specific risks to cover](#agent-specific-risks-to-cover)

## Who to involve, and when

Bring these functions in during Phase 1 or 2, not at go-live. List each in the long-lead tracker with an owner.

| Function | Typically needs | Engage at |
| --- | --- | --- |
| Information security | Architecture and threat review, identity and access design, vendor assessment of the model provider | Steps 01, 04 |
| Privacy / data protection | Lawful basis, data minimization, impact assessment where required, data residency | Steps 01, 02 |
| Risk and compliance | Critical errors, risk tiering, human checkpoints, regulatory mapping | Step 05 |
| Model risk management (where it exists) | Model inventory entry, validation of evals, monitoring plan | Steps 05, 07, 13 |
| Internal audit | Evidence trail, change control, segregation of duties | Steps 05, 11 |
| Legal | Customer-facing disclosures, contractual limits on data use | Steps 01, 12 |
| Operations / service owner | Runbooks, on-call, rollback, training | Steps 11, 12 |

## Additions by step

| Step | Add |
| --- | --- |
| 01 | Record the data classes involved and whether any decision affects a customer's rights or money. A "yes" raises the readiness bar and usually the error-tolerance answer. |
| 02 | Capture which steps are controls today (maker-checker, reconciliations, approvals) so the target state keeps or replaces each one explicitly. |
| 03 | Keep segregation of duties: an agent that prepares a decision should not also approve it. Mark every irreversible action. |
| 04 | Give the agent its own identity (not a shared or human account), least-privilege entitlements, short-lived credentials, network egress limited to named destinations, and logs that capture tool calls and inputs without leaking sensitive data. Confirm where prompts and outputs are processed and retained. |
| 05 | Map each critical error to the regulation or policy it protects. Add fairness or consistency checks where outcomes affect people (for example, accuracy by segment, language or document type). Define the audit record kept per case. |
| 07 | Agree data handling for eval sets (masking, access, retention) before any data moves. Keep eval sets and results as evidence. Include adversarial cases such as instructions hidden in documents or emails the agent reads. |
| 08 | Keep a change log tying each release to its eval results, so auditors can reconstruct why a version shipped. |
| 09 | Run the security review's findings to closure before shadow mode. Confirm the kill switch works. |
| 10 | Keep shadow-mode results by segment, not only overall. |
| 11 | The decision record names the policy owner who accepts residual risk. Governance documents and procedures describe the process with the agent in it. |
| 12 | Tell affected users or customers what they need to know about the agent's role, as legal advises. Keep a manual fallback staffed until review is reduced. |
| 13 | Register the agent in the model or AI system inventory if one exists. Treat model upgrades as changes that need regression evidence. Review entitlements on a schedule. |

## Agent-specific risks to cover

Ask about each in Step 05 and confirm the control in Step 11:

- **Prompt injection** through content the agent reads (documents, emails, web pages, tickets). Control: least privilege, no write actions on untrusted input without a human checkpoint, adversarial eval cases.
- **Over-broad tool access.** Control: task-shaped tools with narrow scopes; write tools separated from read tools.
- **Silent failure.** Control: errors and timeouts route to a person, never to an automatic "pass".
- **Data leakage** into logs, traces or third-party systems. Control: redaction in observability, retention limits.
- **Drift** from model upgrades, policy changes or a shifting input mix. Control: regression evals, sampled QA, drift alerts (Step 13).
- **Automation bias,** where reviewers rubber-stamp the agent. Control: measure override rates; spot-check approved cases; make overriding normal in training.
