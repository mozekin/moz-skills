---
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

Our React analytics page takes 6 seconds to become usable for long-time customers. The network tab shows a 2.8 MB JS bundle (including admin charts and a shared server schema file), and GET /reports loads every historical order row and computes monthly totals in the browser, refetching whenever the user switches back to the tab. Where do we start?
