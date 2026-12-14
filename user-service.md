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

Soft-deletes the account by setting its `isActive` flag to `false`. The row is
kept so that `getUser` can still return a tombstone and so that audit records
keep a valid foreign key; no credentials or profile data are erased. The call is
idempotent: deleting an already inactive user succeeds without changes. Sessions
belonging to the account are rejected on their next request because the token
check consults `isActive`.

## Configuration

| Setting | Default | Description |
| --- | --- | --- |
| `USER_SERVICE_PORT` | `8080` | Port the HTTP server binds to. |
| `DATABASE_URL` | — | Postgres connection string. |
| `SESSION_TTL` | `3600` | Session token lifetime in seconds. |
| `BCRYPT_ROUNDS` | `12` | Cost factor used when hashing passwords. |
| `REDIS_URL` | — | Redis connection string used for the response cache. |
| `CACHE_TTL` | `900` | Cache entry lifetime in seconds (15 minutes). |
| `RATE_LIMIT_PER_MINUTE` | `100` | Maximum requests per client per minute. |

Cached reads are keyed per user and invalidated on `updateUser` and
`deleteUser`, so a soft delete is visible immediately rather than after the
15-minute TTL expires. Rate limiting is enforced at 100 requests per minute per
client; requests over the limit receive `429 Too Many Requests` with a
`Retry-After` header.

## Security

Passwords are hashed with bcrypt and never logged. Session tokens are JWTs
signed with the service key; the `exp` claim is enforced on every request and
tokens are rejected once the account is deactivated.

### Password hashing

Passwords are stored only as bcrypt hashes, generated with the cost factor from
`BCRYPT_ROUNDS` (default `12`). The plaintext password is never persisted,
logged, or included in error messages, and verification uses a constant-time
comparison against the stored hash. Raising the cost factor is safe for existing
accounts: hashes carry their own cost, so old hashes keep verifying and can be
re-hashed on the next successful login.

### Token expiry

Session tokens are JWTs whose `exp` claim is set from `SESSION_TTL` (default
`3600` seconds). Expiry is checked on every request before any database access,
so an expired token is rejected with `401 Unauthorized` even if the signature is
valid. Clients are expected to re-authenticate through `authenticateUser` rather
than extend a token in place, and there is no refresh-token endpoint.
