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

Soft-deletes the account by setting `isActive` to `false`. The row is never
removed: credentials, profile fields, and audit references stay in place so the
account can be restored and so `getUser` can keep returning a tombstone. Any
outstanding session tokens for the user stop validating immediately, because
token checks reject deactivated accounts.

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
`deleteUser`, so a soft delete is visible to callers without waiting for the
entry to expire. Rate limiting is applied per client at 100 requests per minute;
requests over the limit are rejected with `429` and a `Retry-After` header.

## Security

Passwords are hashed with bcrypt and never logged. Session tokens are JWTs
signed with the service key; the `exp` claim is enforced on every request and
tokens are rejected once the account is deactivated.

bcrypt hashes are stored with their salt and cost factor embedded, so
`BCRYPT_ROUNDS` can be raised later and existing hashes still verify; rehashing
happens on the next successful login. Plaintext passwords never leave the
request handler and never reach logs, traces, or the cache.

JWT tokens carry a short `exp` claim bounded by `SESSION_TTL` (one hour by
default). Expired tokens are rejected before any database lookup, clock skew
tolerance is limited to a few seconds, and deactivating an account through
`deleteUser` invalidates its tokens immediately rather than at expiry.
