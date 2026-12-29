---
type: llm
---

PASS if a lock is taken before the refresh request is sent, so two workers can't both send the same refresh token. FAIL if the only protection is a check when saving, or there is none.
