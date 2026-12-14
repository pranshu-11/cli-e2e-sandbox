# User Service

The user service owns accounts, credentials, and session lifecycle for the
platform API.

## Overview

`user-service` exposes a small HTTP surface in front of the `users` table and
the credential store. It is stateless: every request carries a bearer token and
the service validates it before touching the database.

## API

### `authenticateUser(email, password)`

Looks up the account by email, verifies the supplied password against the
stored hash, and returns a signed session token on success. Failed attempts are
rate limited per account and per source address.

### `getUser(userId)`

Returns the public profile for a user: id, email, display name, and the
`isActive` flag. Soft-deleted accounts are returned with `isActive: false` so
callers can render a tombstone instead of a 404.

### `updateUser(userId, patch)`

Applies a partial update to the mutable profile fields. Email changes require a
verification round-trip before they take effect.

### `deleteUser(userId)`

Soft-deletes an account by setting its `isActive` flag to `false`. The row and
its credentials are retained so the account can be restored and so audit trails
stay intact; no data is physically removed. Sessions issued to the account stop
validating immediately, and subsequent `getUser` calls return the tombstone
described above.

## Configuration

| Setting | Default | Description |
| --- | --- | --- |
| `USER_SERVICE_PORT` | `8080` | Port the HTTP server binds to. |
| `DATABASE_URL` | — | Postgres connection string. |
| `SESSION_TTL` | `3600` | Session token lifetime in seconds. |
| `BCRYPT_ROUNDS` | `12` | Cost factor used when hashing passwords. |
| `REDIS_URL` | — | Redis connection string used for the shared cache. |
| `CACHE_TTL` | `900` | Cache entry lifetime in seconds (15 minutes). |
| `RATE_LIMIT_PER_MINUTE` | `100` | Request ceiling per client, per minute. |

## Security

Passwords are hashed with bcrypt and never logged. Session tokens are JWTs
signed with the service key; the `exp` claim is enforced on every request and
tokens are rejected once the account is deactivated.

- **Password hashing.** Passwords are stored only as bcrypt hashes at the
  configured `BCRYPT_ROUNDS` cost. Plaintext passwords never reach logs, traces,
  or the cache, and verification is a constant-time comparison against the hash.
- **Token expiry.** JWTs carry a short `exp` claim bounded by `SESSION_TTL`
  (one hour by default). Expired tokens are rejected before any database access,
  and deactivating an account invalidates its outstanding tokens immediately.
- **Rate limiting.** Requests are capped at `RATE_LIMIT_PER_MINUTE` (100 per
  minute) per client, with failed authentication attempts limited per account
  and per source address.
- **Cache scope.** Only public profile data is cached in Redis under the
  `CACHE_TTL` window; credentials and tokens are never written to the cache.
