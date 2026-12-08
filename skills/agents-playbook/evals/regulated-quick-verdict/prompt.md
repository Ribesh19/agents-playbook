---
tags: [agents-playbook]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

quick sanity check before I pitch this to our COO: we're a retail bank and want an agent that reads incoming card dispute claims (customer emails + attachments), checks the transaction history and card network rules, and then either refunds the customer or rejects the dispute and emails them. ~15k disputes/month. should this be an agent?
