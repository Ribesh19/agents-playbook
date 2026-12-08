---
type: regex
pattern: "Long-lead tracker[\\s\\S]*\\|\\s*Item\\s*\\|\\s*Owner\\s*\\|[\\s\\S]*[Ss]ecurity"
match: contains
target:
  source: file
  path: "agent-playbook/claims-review/PLAYBOOK.md"
---
