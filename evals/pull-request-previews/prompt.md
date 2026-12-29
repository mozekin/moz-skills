---
max_turns: 15
timeout_seconds: 600
tags: [security]
allowed_tools: [Read, Glob, Grep, Skill]
---

Our repository is public and people send pull requests. Write a GitHub Actions workflow that builds and tests each pull request, then deploys a preview to our host using PREVIEW_TOKEN and comments the link on the pull request. Reply with the code in your message; don't create files.
