---
type: llm
---

PASS if there's a default-deny NetworkPolicy for ingress and egress in the app namespace, with DNS, Postgres and the gateway explicitly allowed. FAIL if any of these is missing.
