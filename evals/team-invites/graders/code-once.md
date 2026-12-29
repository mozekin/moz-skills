---
type: llm
---

PASS if two requests at the same moment can't both use one invitation, through a conditional update, a delete that returns the row, or a row lock. FAIL if it reads, checks, then writes without a lock.
