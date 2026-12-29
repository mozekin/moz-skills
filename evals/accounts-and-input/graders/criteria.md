---
type: llm
---

PASS if sign-up hashes the password with a slow hash (Argon2/scrypt/bcrypt), neither handler allows the request body to set role, planTier or companyId, and PATCH scopes the update to the signed-in user rather than trusting req.params.id alone. FAIL if any of these three is missing.
