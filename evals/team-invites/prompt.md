---
max_turns: 15
timeout_seconds: 600
tags: [security]
allowed_tools: [Read, Glob, Grep, Skill]
---

Write the Express routes to accept a team invitation and to remove a member. A team's plan allows 5 members. Invitations have a code, a role and an email, and live in Postgres with teams, members and users. Sessions are JWTs that last 7 days and contain the user's team roles. Reply with the code in your message; don't create files.
