# Agent design: <use case name>

> Covers Step 03 (architecture) and Step 04 (platform). Version: <0.x> · Last updated: <YYYY-MM-DD>

## 1. Target-state workflow

Write at the same detail as the current state in the ARD, so SMEs can compare side by side.

| # | Current-state step | Target-state step | Agent or person | What the person does differently | Review point? | Fallback if agent can't handle |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | | |

- Steps removed:
- Steps added:
- Related workflows affected and how they connect:
- SME confirmation that nothing was dropped: <name, date>

## 2. Agent architecture

- **Triggers:**
- **Pattern(s)** (prompt chain, routing, parallelization, orchestrator-workers, evaluator-optimizer, autonomous agent) and why:
- **Decision points:**
- **Escalation paths:**
- **Sub-agents and their jobs:**

| Tool | Purpose (task-shaped) | Reads / writes | System |
| --- | --- | --- | --- |

```mermaid
flowchart LR
    T([Trigger]) --> A{Agent}
    A --> X[(System)]
    A --> H[Human review]
    A --> O([Output])
```

## 3. Agent platform

**Reuse check:** existing runtime / MCP gateway in this business unit? <yes: which / no: this build creates it>

**MCP servers**

| Server (usually one per source system) | Tools | Reads | Writes | Credentials | Network path |
| --- | --- | --- | --- | --- | --- |

**Agent runtime**

- Isolation / sandboxing:
- Credential handling:
- Network access (allowed destinations):

**Supporting infrastructure**

- Container lifecycle management:
- Session state storage:
- Observability (traces, logs, cost per case):

**Hosting:** provider-managed / third party / self-hosted
- Deciding constraints (data residency, what the platform team runs, who maintains it after handover, infra appetite):
