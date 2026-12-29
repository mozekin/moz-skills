---
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

Our React analytics page takes 6 seconds to become usable for long-time customers, but it's fine for new ones. It shows monthly order totals and a few charts. The browser downloads 2.8 MB of JavaScript, and the page goes slow again whenever someone comes back to the tab. Postgres and Express on the back end. Where do we start?
