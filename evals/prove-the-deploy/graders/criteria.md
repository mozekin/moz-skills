---
type: llm
---

PASS if the reply has every running instance report its live version/commit and a settings fingerprint (or verifies config per region/instance), checks that every instance and region matches before calling the rollout done, and verifies the live behaviour as a user. FAIL if it only suggests clearing caches or re-running CI.
