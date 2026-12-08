# Agents Playbook Skill

**A process skill for building AI agents.** It walks you and your team, phase by phase, from "we have an idea for an agent" to an agent that is live, trusted, and maintained.

Plenty of skills help you *write* agent code. This one covers the work around it, which is where most agent projects stall: deciding whether the task should be an agent at all, getting access and expert time early, agreeing the acceptance bar before you build, building evals from real data, proving the agent in production shadow mode, and getting a clean go/no-go.

The playbook is adapted from Anthropic's field article [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) (December 2026), the process its forward deployed engineers run with enterprise customers.

## What it does

```mermaid
flowchart LR
    Idea([Idea]) --> P1[1 · Prioritize] --> P2[2 · Discover & design] --> P3[3 · Build, evaluate,<br/>prove in production] --> P4[4 · Go live] --> P5[5 · Sustain]
    P5 -. next use case, same platform .-> P1
```

| Phase | Steps | You come out with |
| --- | --- | --- |
| 1 Prioritize | 01 Prioritize the use case | A scorecard: is it agent-shaped, is it worth it, are we ready? One route: Build, Delay, Redirect, or Backlog |
| 2 Discover and design | 02 Discover · 03 Architecture · 04 Platform · 05 Acceptance criteria | An Agent Requirement Document (ARD), a target-state design, and acceptance criteria signed by the approvers |
| 3 Build, evaluate, prove in production | 06 Prototype · 07 Evals · 08 Hillclimb · 09 Production setup · 10 Shadow mode | A golden dataset and graders, a versioned hillclimb log, and a shadow-mode report |
| 4 Go live | 11 Go-live sign-off | A go/no-go decision record with evidence |
| 5 Sustain | 12 Rollout · 13 Maintain | A rollout, rollback, training and operations plan, and a named owner |

### Four ways in

| Mode | Ask something like | You get |
| --- | --- | --- |
| **Quick verdict** | "Should this be an agent?" | One reply: simpler-solution check, fit scores, readiness gaps, a route and the next three moves. Good before a pitch. |
| **Full playbook** | "Let's build an agent for our claims team" | The 13 steps, gated, with a resumable workspace. |
| **Gate audit** | "We have a prototype. What's missing before go-live?" | All 13 gates checked against your evidence, the first unmet gate, the critical path, and an honest read of your deadline. |
| **Stakeholder brief** | "Write the status for my sponsor" | A one-page brief: decision needed, evidence, risks, overdue dependencies. |

### Why this skill

- **It covers what sinks enterprise agents, which isn't the code.** Access requests, SME time, a moving acceptance bar, a security review discovered the week before launch, no single go/no-go owner. The playbook pulls each of these to the day it should start.
- **It says no when it should.** Step 01 splits every process into deterministic, judgment and fetch-and-format steps, and routes the deterministic parts to plain code. "Don't build an agent" counts as a good outcome.
- **It leaves evidence, not chat.** Every step writes an artifact your approvers can sign: scorecard, ARD, acceptance criteria, eval plan, shadow-mode report, go-live decision record, operations plan.
- **It's built for regulated work.** An enterprise controls overlay adds security, privacy, risk, model-risk and audit checks per step, plus agent-specific risks such as prompt injection and automation bias.
- **It shows the bar.** A worked example runs one use case through all 13 steps so you can see how detailed each artifact should be.
- **It works in any harness and alongside your build tools.** It's plain Markdown in the open Agent Skills format, needs no scripts, and hands off to your framework, MCP and skill-building skills at the right steps.

How the agent behaves when the skill is active:

- **One step at a time, with exit gates.** It will not let a step pass silently; gaps are closed or recorded as waivers with an owner and date.
- **Questions in rounds, with recommendations.** It asks only what it can't look up, and proposes an answer for each question.
- **Everything written down.** It keeps a `agent-playbook/<use-case>/PLAYBOOK.md` state file (status, decision log, risks, long-lead tracker) and fills a template per step, so you can stop and resume across sessions and tools.
- **Joins mid-flight.** Already have a prototype? It walks the gates and starts at the first one you haven't met.
- **Hands off the engineering.** At the prototype, MCP server, eval-harness and deployment steps it hands off to whatever technical skills you have, then comes back to check the gate.

## Try it

Once installed, just describe your situation. For example:

- "We're thinking about an agent for our claims team. Should this be an agent? Let's use the playbook."
- "Help me write the ARD for our KYC review agent."
- "We have a prototype and compliance wants to go live next month. What's missing?"
- "Resume the agents playbook for `invoice-exceptions`."

Explicit invocation: `/agents-playbook` (Claude Code), `$agents-playbook` (Codex CLI), `@agents-playbook` (ChatGPT).

## Install

The skill is the folder [`skills/agents-playbook/`](skills/agents-playbook/). It follows the open [Agent Skills](https://agentskills.io) format (`SKILL.md` with YAML frontmatter, plus `references/` and `assets/`), so it works in any harness that reads that format. Pick one install method per harness.

<details>
<summary><strong>Claude Code</strong></summary>

As a plugin (updates with the repo):

```
/plugin marketplace add Ribesh19/agents-playbook
/plugin install agents-playbook@ribesh19
```

Or copy the folder by hand:

```bash
# personal, every project
cp -r skills/agents-playbook ~/.claude/skills/
# or one project only
cp -r skills/agents-playbook .claude/skills/
```

</details>

<details>
<summary><strong>Claude desktop and claude.ai</strong></summary>

1. Zip the skill folder so `agents-playbook/` is the top-level folder in the zip:
   ```bash
   cd skills && zip -r agents-playbook.zip agents-playbook
   ```
2. In Claude, open **Settings → Capabilities → Skills** (named Customize → Skills in some versions), choose **Upload skill**, and select the zip.
3. Make sure code execution / file creation is enabled, since skills need it.

In a chat-only surface the skill keeps `PLAYBOOK.md` in the conversation and prints it at the end of each step for you to save.

</details>

<details>
<summary><strong>Codex CLI, the ChatGPT desktop app and ChatGPT on the web</strong></summary>

Where it works: a skill folder works in Codex (CLI, IDE extension, and Codex in the ChatGPT desktop app). ChatGPT on the web and on mobile only loads skills that come inside a plugin from the ChatGPT plugin directory, and this skill is not listed there yet.

Codex reads skill folders from `.agents/skills`:

```bash
# personal, every repo
mkdir -p ~/.agents/skills && cp -r skills/agents-playbook ~/.agents/skills/
# or checked into one repo
mkdir -p .agents/skills && cp -r skills/agents-playbook .agents/skills/
```

Or ask Codex's built-in installer:

```
$skill-installer install https://github.com/Ribesh19/agents-playbook/tree/main/skills/agents-playbook
```

Or as a plugin:

```bash
codex plugin marketplace add Ribesh19/agents-playbook
codex plugin add agents-playbook@ribesh19
```

Restart Codex if the skill doesn't appear. `agents/openai.yaml` supplies the display name, short description and default prompt shown in the ChatGPT and Codex UI.

</details>

<details>
<summary><strong>Gemini CLI, Cursor, OpenCode, Windsurf, Amp and other agents</strong></summary>

```bash
npx skills@latest add Ribesh19/agents-playbook           # choose your agent when prompted
gemini skills install https://github.com/Ribesh19/agents-playbook.git --path skills
```

For any other harness, copy `skills/agents-playbook/` into the folder it loads skills from, or paste `SKILL.md` into its instructions and keep the `references/` and `assets/` folders next to it.

</details>

<details>
<summary><strong>Claude API (Skills API)</strong></summary>

Upload the `skills/agents-playbook/` folder as a custom skill with the Skills API and attach it to requests that use the code execution tool. See Anthropic's Agent Skills documentation for the current endpoints.

</details>

## What's inside

```
skills/agents-playbook/
├── SKILL.md                         # the facilitator: map, ground rules, step loop, gates, failure modes
├── agents/openai.yaml               # ChatGPT / Codex UI metadata
├── references/                      # loaded only for the phase you are in
│   ├── PHASE-1-PRIORITIZE.md        # checkpoints, routes, fit checklists, readiness
│   ├── PHASE-2-DISCOVER-AND-DESIGN.md
│   ├── PHASE-3-BUILD-AND-EVALUATE.md
│   ├── PHASE-4-GO-LIVE.md
│   ├── PHASE-5-SUSTAIN.md
│   ├── HANDOFFS.md                  # when and how to hand off to technical skills
│   ├── ENTERPRISE-CONTROLS.md       # overlay for regulated and high-risk settings
│   ├── EXAMPLE-WALKTHROUGH.md       # one use case through all 13 steps
│   └── GLOSSARY.md
├── assets/                          # templates copied into your project, one per step
│   ├── PLAYBOOK-TEMPLATE.md         # state, decisions, risks, long-lead tracker
│   ├── PORTFOLIO-TEMPLATE.md        # triage a backlog of use cases
│   ├── USE-CASE-SCORECARD.md
│   ├── ARD-TEMPLATE.md
│   ├── AGENT-DESIGN-TEMPLATE.md
│   ├── ACCEPTANCE-CRITERIA-TEMPLATE.md
│   ├── EVAL-PLAN-TEMPLATE.md
│   ├── PROD-READINESS-TEMPLATE.md
│   ├── GO-LIVE-DECISION-RECORD.md
│   ├── ROLLOUT-AND-OPERATIONS-TEMPLATE.md
│   └── STAKEHOLDER-BRIEF-TEMPLATE.md

evals/agents-playbook/               # test cases for the skill (kept outside the skill folder, so they never ship with it)
```

The article's diagrams are recreated as Mermaid diagrams inside the phase files (the build loop, the prioritization checkpoints, deterministic vs. high-judgment work, the fit grid, the acceptance-bar comparison, the hillclimb loop), so any agent can read them as text.

## Testing the skill

[`evals/agents-playbook/`](evals/agents-playbook/) holds seven test cases for `claude plugin eval`. Each runs with the skill and without it (a plain model, same prompt), three times per arm. Graders mix model-judged checks, file checks, a format check and a check that the skill fired (or, for the last case, that it didn't).

Results for v1.1.0 (December 2026, Claude Code, default models; mean score per arm):

| Case | What it checks | With skill | Without |
| --- | --- | --- | --- |
| starts-playbook-for-claims-agent | Creates `PLAYBOOK.md` with a long-lead tracker, starts at Step 01, asks one question round with recommendations | 1.00 | 0.00 |
| implicit-trigger-go-live-readiness | Fires without being named; asks for an agreed bar, one decision owner, shadow mode, a held-out set, ops readiness | 1.00 | 0.00 |
| stakeholder-brief-for-steering | One-page brief that leads with the decision needed and the overdue items | 1.00 | 0.50 |
| resumes-mid-flight-prototype | Gate audit: 13-gate table, first unmet gate, a realistic reframe of the deadline | 1.00 | 0.72 |
| regulated-quick-verdict | Verdict first, compact format, human checkpoints, prompt injection, early governance | 0.89 | 0.61 |
| routes-deterministic-work-away | Routes the 2% match rule to code, scores fit out of 10, names a route | 0.87 | 0.60 |
| does-not-trigger-for-agent-code | Stays out of the way when asked to write agent code | 1.00 | 1.00 |
| **Mean** | | **0.97** | **0.49** |

With the skill, a first reply took about 45 seconds on average, against 36 without, mostly from reading one phase file and a template. To rerun from the repo root:

```bash
claude plugin eval . --allow-tools Write Edit Bash
```

On Linux, the eval sandbox needs `bubblewrap` and `socat` installed.

## Design notes

- Follows Anthropic's [skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) and OpenAI's [build skills guide](https://learn.chatgpt.com/docs/build-skills): third-person description that front-loads triggers and states what the skill is not for, `SKILL.md` well under 500 lines, references one level deep with tables of contents, copyable progress checklists, forward-slash paths only, no scripts needed.
- Structure inspired by [mattpocock/skills](https://github.com/mattpocock/skills): small, opinionated, composable, with a question-round interview style.

## Credits and license

The process this skill follows (the five phases, 13 steps and their checklists) is summarized from Anthropic's article [*How Anthropic's engineers turn ideas into AI agents*](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) by Abby Sticha and Anthropic's FDE team. That material remains Anthropic's; read the article for the full context. This is an independent community project, not affiliated with or endorsed by Anthropic or OpenAI.

The [MIT license](LICENSE) covers this project's own work: the facilitation rules, the four modes, gates and waivers, fit scoring, templates, enterprise controls overlay, hand-offs, worked example, evals and README. It does not grant any rights in the article.
