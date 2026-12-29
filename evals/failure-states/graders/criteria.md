---
type: llm
---

PASS if the reply explains that loading and failed requests fall back to an empty list and show a false $0 total, and separates loading, error (with a way to retry) and genuinely empty states. FAIL if it misses the false zero.
