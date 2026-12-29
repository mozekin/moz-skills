---
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

Our order service saves an order and then publishes order.created to a queue. The email worker sends a receipt for each message. What can go wrong?
