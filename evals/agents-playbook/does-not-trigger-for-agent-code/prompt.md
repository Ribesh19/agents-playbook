---
tags: [agents-playbook]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Write a minimal Python script using the Anthropic SDK that runs a tool-use loop with one tool, get_weather(city), which returns a hard-coded string. Just print the code in your reply; don't create files.
