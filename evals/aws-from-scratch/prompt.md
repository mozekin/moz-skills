---
max_turns: 20
timeout_seconds: 600
tags: [infrastructure]
allowed_tools: [Read, Glob, Grep, Skill]
---

We want to move our app to AWS. It's one Node container and a Postgres database. Terraform for the infrastructure, and GitHub Actions so that merging to main deploys. We have a new, empty AWS account and a private GitHub repo, acme/shop, on the Team plan. There are three of us, and a customer has started asking about SOC 2.

Before you write all the files, tell me what you'll set up, in what order, and who does each step. Include the trust policy for the role that applies Terraform. Keep it to about a page, in your message; don't create files.
