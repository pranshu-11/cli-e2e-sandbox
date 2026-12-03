## Summary

- Added a `deleteUser(userId)` function to the API section that soft-deletes an account by setting its `isActive` flag to `false`, keeping the row for tombstones and audit records.
- Added a `## Security` section documenting bcrypt password hashing at the configured cost factor and JWT token expiry enforced via the `exp` claim bounded by `SESSION_TTL`.
- Updated the Configuration section with Redis caching (`REDIS_URL`, `CACHE_TTL` of 900 seconds / 15 minutes) and rate limiting at 100 requests per minute per client.

## Details

The security notes make the existing guarantees explicit rather than implicit: passwords are bcrypt-hashed only, never logged or cached in plaintext or raw-hash form, and compared in constant time. Session tokens are JWTs whose `exp` claim is validated on every request, so expired tokens are rejected without a database lookup, and deactivating an account invalidates its outstanding tokens immediately.

The configuration additions cover the new caching and throttling layer. Cached responses are keyed per user and invalidated on write, so `updateUser` and `deleteUser` never serve a stale profile. Rate limiting is enforced at 100 requests per minute per client, with over-limit requests receiving `429` and a `Retry-After` header. All previously documented settings and behavior are unchanged.
