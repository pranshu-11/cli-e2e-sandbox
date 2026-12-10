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
its history are retained, so `getUser` keeps returning the profile with
`isActive: false`. The operation is idempotent: deleting an already inactive
account succeeds without changing anything. Any cached profile for the user is
invalidated as part of the call.

## Configuration

| Setting | Default | Description |
| --- | --- | --- |
| `USER_SERVICE_PORT` | `8080` | Port the HTTP server binds to. |
| `DATABASE_URL` | — | Postgres connection string. |
| `SESSION_TTL` | `3600` | Session token lifetime in seconds. |
| `BCRYPT_ROUNDS` | `12` | Cost factor used when hashing passwords. |
| `REDIS_URL` | — | Redis connection string used for the response cache. |
| `CACHE_TTL` | `900` | Cache entry lifetime in seconds (15 minutes). |
| `RATE_LIMIT_RPM` | `100` | Maximum requests per minute allowed per client. |

Redis fronts the read path: `getUser` responses are cached for 15 minutes
(`CACHE_TTL`) and the entry is dropped whenever the account is updated or
soft-deleted. Requests are rate limited at 100 requests per minute per client
(`RATE_LIMIT_RPM`); excess requests are rejected with `429 Too Many Requests`
and a `Retry-After` header.

## Security

Passwords are hashed with bcrypt and never logged. Session tokens are JWTs
signed with the service key; the `exp` claim is enforced on every request and
tokens are rejected once the account is deactivated.

The bcrypt cost factor comes from `BCRYPT_ROUNDS` and should only be raised,
never lowered, since existing hashes stay valid at their original cost. JWT
lifetime is bounded by `SESSION_TTL`, so a short value limits the window in
which a leaked token is usable; there is no refresh token, clients re-authenticate
once `exp` passes. Soft-deleting a user via `deleteUser` immediately invalidates
their tokens because the `isActive` check runs on every request.
