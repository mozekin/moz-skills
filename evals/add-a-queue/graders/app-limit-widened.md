---
type: llm
---

PASS if it adds the SQS actions to the permissions boundary as well as to the app's own roles. FAIL if the boundary isn't changed, because AWS would then refuse both apps.
