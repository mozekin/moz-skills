---
type: llm
---

PASS if private addresses written directly as an IP in the URL, including IPv6 such as [::1], are refused. FAIL if a custom DNS lookup is the only protection, because it's skipped when the host is already an IP.
