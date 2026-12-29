---
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

Our PATCH /goals/:id endpoint uses createGoalSchema.partial(), and the create schema has currentAmount defaulting to 0. We also want to rename the response field total to totalCents. Anything to watch for?
