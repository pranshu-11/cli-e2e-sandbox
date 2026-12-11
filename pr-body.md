## Summary

- Added `deleteUser(userId)` to the API section: soft-deletes an account by setting `isActive` to `false`, keeps the row for tombstones and audit foreign keys, invalidates sessions, and is idempotent.
- Extended the Configuration section with `REDIS_URL`, `CACHE_TTL` (900s / 15 minutes) and `RATE_LIMIT_PER_MINUTE` (100), plus notes on cache eviction and `429` / `Retry-After` responses.
- Documented the security posture around bcrypt password hashing and JWT `exp` enforcement, including rejection of tokens for deactivated accounts.

## Details

**Security.** The `## Security` section records that passwords are hashed with bcrypt (cost factor `BCRYPT_ROUNDS`, default `12`) and never logged, and that session tokens are JWTs signed with the service key whose `exp` claim is enforced on every request. Because `deleteUser` only flips `isActive`, deactivation has to be enforced at token validation time rather than by deleting credentials — the docs now state that tokens are rejected once an account is deactivated, which is what makes the soft-delete safe.

**Configuration.** Read responses for `getUser` are cached in Redis with a 15-minute TTL, and the cache entry is evicted on `updateUser` and `deleteUser` so a soft-deleted account is not served as active from cache. Requests are rate limited to 100 per minute per client, with excess requests receiving `429` and a `Retry-After` header; this complements the existing per-account and per-address throttling on `authenticateUser`.

All pre-existing content is unchanged; the diff is additive only (+16 lines).
