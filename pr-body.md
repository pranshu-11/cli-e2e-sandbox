## Summary

- Added a `deleteUser(userId)` endpoint to the API section that soft-deletes an account by setting its `isActive` flag to `false`, keeping the row and its history so `getUser` still returns a tombstone profile.
- Extended the Configuration table with the Redis response cache (`REDIS_URL`, `CACHE_TTL` of 900 seconds / 15 minutes) and a `RATE_LIMIT` of 100 requests per minute per account and source address.
- Documented the existing `## Security` section covering bcrypt password hashing and JWT `exp` claim enforcement, including rejection of tokens for deactivated accounts.

## Details

**Security.** Passwords are hashed with bcrypt at a configurable cost factor (`BCRYPT_ROUNDS`, default `12`) and are never logged. Session tokens are JWTs signed with the service key; the `exp` claim is enforced on every request, and tokens are rejected once the account is deactivated. The new `deleteUser` path relies on that same check, so soft-deleting an account invalidates outstanding sessions on their next request without needing a separate revocation store.

**Configuration.** The service now documents its Redis-backed response cache and its rate limiting alongside the existing port, database, session TTL, and bcrypt settings. The cache uses a 15-minute TTL (`CACHE_TTL=900`), and rate limiting is capped at 100 requests per minute per account and per source address, matching the throttling already applied to failed authentication attempts.

**Compatibility.** All changes are documentation-only: existing sections, endpoints, and settings are unchanged, and no defaults were modified. `deleteUser` is idempotent, so repeated calls against an already inactive account succeed without further changes.
