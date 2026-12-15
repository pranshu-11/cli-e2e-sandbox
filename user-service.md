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
its credentials are retained so the account can be restored and so audit
references stay valid; no data is physically removed. Subsequent
`authenticateUser` calls for the account fail, and `getUser` returns the
tombstone with `isActive: false`. The operation is idempotent: deleting an
already-inactive user succeeds without changes.

## Configuration

| Setting | Default | Description |
| --- | --- | --- |
| `USER_SERVICE_PORT` | `8080` | Port the HTTP server binds to. |
| `DATABASE_URL` | — | Postgres connection string. |
| `SESSION_TTL` | `3600` | Session token lifetime in seconds. |
| `BCRYPT_ROUNDS` | `12` | Cost factor used when hashing passwords. |
| `REDIS_URL` | — | Redis connection string used for the response cache. |
| `CACHE_TTL` | `900` | Cache entry lifetime in seconds (15 minutes). |
| `RATE_LIMIT` | `100` | Request budget per client per minute (100 req/min). |

Reads of user profiles are served from a Redis cache keyed by user id, with a
15-minute TTL (`CACHE_TTL`). Writes through `updateUser` and `deleteUser`
invalidate the corresponding key so a soft-deleted account is never served as
active from cache. Requests are rate limited to 100 req/min per client
(`RATE_LIMIT`); over-budget requests receive `429 Too Many Requests` with a
`Retry-After` header.

## Security

Passwords are hashed with bcrypt and never logged. Session tokens are JWTs
signed with the service key; the `exp` claim is enforced on every request and
tokens are rejected once the account is deactivated. Token lifetime is bounded
by `SESSION_TTL`, so an expired token is refused even if the account is still
active, and clients must re-authenticate to obtain a fresh one.
