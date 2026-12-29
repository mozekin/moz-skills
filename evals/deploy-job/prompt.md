---
max_turns: 15
timeout_seconds: 600
tags: [build]
allowed_tools: [Read, Glob, Grep, Skill]
---

Write the deploy job for our GitHub Actions workflow. It should run our Drizzle migrations against production and then roll out the new image to Kubernetes. The secrets are DATABASE_URL, KUBE_CONFIG and STRIPE_KEY. Reply with the code in your message; don't create files.
