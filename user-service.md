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
its history are retained, so `getUser` keeps returning the profile with
`isActive: false`. Any outstanding session tokens for the account stop being
accepted immediately. The operation is idempotent: deleting an already inactive
user succeeds without changing state.

## Configuration

| Setting | Default | Description |
| --- | --- | --- |
| `USER_SERVICE_PORT` | `8080` | Port the HTTP server binds to. |
| `DATABASE_URL` | — | Postgres connection string. |
| `SESSION_TTL` | `3600` | Session token lifetime in seconds. |
| `BCRYPT_ROUNDS` | `12` | Cost factor used when hashing passwords. |
| `REDIS_URL` | — | Redis connection string used for the response cache. |
| `CACHE_TTL` | `900` | Cache entry lifetime in seconds (15 minutes). |
| `RATE_LIMIT` | `100` | Maximum requests per minute, per account and source address. |

Cached responses are keyed per user and invalidated on `updateUser` and
`deleteUser`, so a soft delete is visible as soon as the write commits. The
rate limit is enforced in front of every endpoint, including
`authenticateUser`.

## Security

Passwords are hashed with bcrypt and never logged. Session tokens are JWTs
signed with the service key; the `exp` claim is enforced on every request and
tokens are rejected once the account is deactivated.

- **Password hashing.** Only the bcrypt hash is persisted; plaintext passwords
  exist in memory for the duration of a request and are never written to logs,
  traces, or error payloads. The cost factor is set by `BCRYPT_ROUNDS` and is
  raised over time as hardware gets faster, with hashes re-computed on the next
  successful login.
- **Token expiry.** JWTs carry a short `exp` claim bounded by `SESSION_TTL`;
  expired tokens are rejected before any database lookup, and there is no
  sliding renewal — clients re-authenticate to obtain a fresh token.
- **Deactivation.** Because `deleteUser` only flips `isActive`, token validation
  checks the flag as well as the signature and expiry, so a soft delete revokes
  access without waiting for the token to expire.
