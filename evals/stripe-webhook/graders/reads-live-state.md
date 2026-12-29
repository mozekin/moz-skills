---
type: llm
---

PASS if the handler fetches the current subscription from Stripe before deciding access, or otherwise explicitly stops an older event overwriting newer state. FAIL if it sets the plan straight from the event's own object with no protection against late or out-of-order events.
