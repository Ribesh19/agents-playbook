---
tags: [agents-playbook]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

We want to build an AI agent for our accounts payable team. Every invoice gets matched to a PO and a goods receipt; if quantities and prices match within 2% it's approved, otherwise it goes to a clerk. About 4,000 invoices a month. Can you help me figure out if this should be an agent and plan it?
