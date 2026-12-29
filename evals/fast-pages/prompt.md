---
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

Our dashboard calls GET /transactions, which returns all of a user's transactions, then filters to this month in the browser. It's slow for older customers. What should we do?
