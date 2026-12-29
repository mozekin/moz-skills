---
max_turns: 15
timeout_seconds: 600
tags: [build]
allowed_tools: [Read, Glob, Grep, Skill]
---

Write our Stripe webhook handler in TypeScript with Express. We sell one subscription and store users.plan as 'free' or 'pro'. Handle subscription created, updated and deleted. Reply with the code in your message; don't create files.
