---
max_turns: 15
timeout_seconds: 600
tags: [security]
allowed_tools: [Read, Glob, Grep, Skill]
---

Write the Kubernetes manifests to run our web app and its background worker in a namespace called app. Both use Postgres, which runs in the namespace data. Traffic comes in through a gateway in the namespace edge. Reply with the code in your message; don't create files.
