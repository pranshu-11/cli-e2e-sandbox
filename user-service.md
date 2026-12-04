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

Soft-deletes the account by setting its `isActive` flag to `false`. The row and
its credentials are retained so the account can be restored and so audit
references stay valid; no data is physically removed. The call is idempotent:
deleting an already inactive user succeeds without changing the record. Any
cached profile entry for the user is invalidated, and outstanding session tokens
stop being accepted because the account is no longer active.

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

Reads of user profiles are cached in Redis with a 15-minute TTL
(`CACHE_TTL=900`); writes and soft deletes invalidate the affected entry. The
service also enforces rate limiting at 100 requests per minute per client
(`RATE_LIMIT_PER_MINUTE=100`), counted before the request reaches the database.

## Security

Passwords are hashed with bcrypt and never logged. Session tokens are JWTs
signed with the service key; the `exp` claim is enforced on every request and
tokens are rejected once the account is deactivated.

- **Password hashing.** Credentials are stored only as bcrypt hashes, using the
  cost factor from `BCRYPT_ROUNDS`. Plaintext passwords are never persisted,
  logged, or returned by any endpoint, and verification compares against the
  stored hash in constant time.
- **JWT expiry.** Session tokens carry an `exp` claim derived from
  `SESSION_TTL` and are rejected once expired; there is no unbounded or
  non-expiring token. Tokens are also rejected when the account's `isActive`
  flag is `false`, so a soft delete ends access immediately.
- **Rate limiting.** Requests are limited to `RATE_LIMIT_PER_MINUTE` per client
  per minute, with failed authentication attempts additionally limited per
  account and per source address.
