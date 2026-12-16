## Summary

- Added a `deleteUser(userId)` API function that soft-deletes accounts by setting the `isActive` flag to `false`, preserving the row for tombstone reads.
- Added Redis cache configuration (`REDIS_CACHE_TTL`, 15-minute TTL) and rate limiting configuration (`RATE_LIMIT_PER_MINUTE`, 100 requests per minute).
- Documented security notes covering bcrypt password hashing and JWT token expiry enforcement.

## Details

The user service documentation now describes soft deletion so callers can deactivate accounts without losing the underlying record, while `getUser` continues to return `isActive: false` for deactivated accounts.

Configuration has been expanded to cover the Redis cache with a 15-minute TTL and per-client rate limiting at 100 requests per minute. The Security section documents that passwords are hashed with bcrypt and never logged, and that session JWTs are signed by the service key with the `exp` claim enforced on every request and rejected once an account is deactivated.
