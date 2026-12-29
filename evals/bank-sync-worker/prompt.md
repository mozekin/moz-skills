---
max_turns: 15
timeout_seconds: 600
tags: [build]
allowed_tools: [Read, Glob, Grep, Skill]
---

Write a TypeScript worker that pulls transactions for each connected account from a bank data API every 10 minutes. The API is paginated with a `next` URL in each response and uses OAuth with refresh tokens that change on every refresh. We run two copies of the worker. Reply with the code in your message; don't create files.
