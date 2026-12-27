# Ephemeral Auth Service

A small, reusable auth backend for testing engineering solutions, without writing an auth module every time.

It works like a real auth service, with signup, login, JWT access tokens and rotating refresh tokens. It has no database: users live in Redis and are deleted automatically after 4 hours.

> **Status:** v1, in development. For test and learning projects only, not for real customer data.

## Why this exists

Suppose you want to test a fix for duplicate order creation using an idempotency key. You need logged-in users, but auth is not the problem you are solving.

With this service running, your Order Service only adds token verification and reads the user ID. The rest of the code stays about orders.

## Where to use it

- Idempotency keys and duplicate request handling
- Rate limiting per user
- Distributed locks and race conditions
- Caching user-specific data
- Service-to-service communication
- Load tests that need logged-in users

**Do not use it** for production, or to store real users' data.

## Features

- **Real token flow:** 15-minute RS256 access tokens and refresh tokens that change on every use
- **Easy to plug in:** other services verify tokens with a public key and need no shared JWT secret
- **Cleans up after itself:** users are deleted 4 hours after signup
- **Longer retention when needed:** emails set privately through an environment variable are kept for 2 days
- **Stable user IDs:** the same email gets the same ID after signing up again
- **Bounded memory:** up to 1000 active users plus retained ones, and one session per user
- **Protected access:** every endpoint except the public key endpoint needs a service API key
- **Safe under parallel requests:** signup and refresh use atomic Redis Lua scripts
- **Private by design:** emails are kept out of logs, tokens and Redis keys

## How it works

```text
Client --> Your test service -- X-API-Key --> Auth Service --> Redis
                 |                                |
                 +------ gets the public key -----+
```

Your test service verifies access tokens itself, so it does not call the auth service on every request.

## Tech stack

Java 21, Spring Boot 4, Spring Security, Redis 7 and Docker Compose

## Run locally

**1. Create your configuration**

```bash
cp .env.example .env
```

Set these values in `.env`:

```bash
AUTH_SERVICE_API_KEY=   # openssl rand -hex 32
AUTH_ID_SECRET=         # openssl rand -hex 32
AUTH_RETAINED_EMAILS=   # optional, comma-separated
```

Never commit `.env`.

**2. Start Redis and the service**

```bash
docker compose up -d
set -a; source .env; set +a
./mvnw spring-boot:run
```

The service runs on `http://localhost:9000`.

**3. Sign up and log in**

```bash
curl -X POST http://localhost:9000/auth/signup \
  -H "X-API-Key: $AUTH_SERVICE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"user@example.com","password":"a-strong-password"}'

curl -X POST http://localhost:9000/auth/login \
  -H "X-API-Key: $AUTH_SERVICE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"a-strong-password"}'
```

## API

| Method | Endpoint | Purpose | Needs |
|---|---|---|---|
| POST | `/auth/signup` | Create a temporary user | API key |
| POST | `/auth/login` | Get access and refresh tokens | API key |
| POST | `/auth/refresh` | Get a new token pair | API key |
| POST | `/auth/logout` | End the session | API key |
| GET | `/auth/me` | Get the current user | API key and access token |
| GET | `/.well-known/jwks.json` | Get the public signing key | Nothing |

## Use it in your Spring Boot project

Add the **OAuth2 Resource Server** dependency, then configure:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:9000
          jwk-set-uri: http://localhost:9000/.well-known/jwks.json
```

Read the user ID in a controller:

```java
@PostMapping("/orders")
public Order create(@AuthenticationPrincipal Jwt jwt, @RequestBody CreateOrder request) {
    return orderService.create(jwt.getSubject(), request);
}
```

Keep the service API key on your backend. Never put it in browser code.

## Known limits

- An access token stays valid after logout until it expires, up to 15 minutes.
- Emails are not verified.
- A new login replaces the user's previous session.
- Clients must send one refresh request at a time. Reusing a refresh token ends the session.

See [PROJECT_DETAILS.md](PROJECT_DETAILS.md) for the full design, Redis layout and test plan.
