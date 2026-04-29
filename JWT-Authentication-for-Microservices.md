## Status
Accepted

## Context
Our microservices (users-service and gameyapi) need to verify user identity efficiently. Traditional session-based auth creates bottlenecks because every service must query a central database to validate a session, increasing latency and risk of a single point of failure.

## Decision
We will use JSON Web Tokens (JWT) for stateless authentication.

Flow: The users-service issues a signed token containing userId and username upon login.

Security: JWT_SECRET is managed via .env (local) and GitHub Secrets (production).

Validation: Consumer services verify tokens locally using the shared secret, bypassing the database entirely.

## Consequences

Performance: Local verification eliminates database round-trips.

Scalability: Stateless design allows services to scale horizontally with ease.

Decoupling: gameyapi stays independent of the user database.

But also...
Revocation: Tokens are valid for 2 hours; there is no native way to kill a session instantly.

Security: Compromise of the JWT_SECRET allows full user impersonation.

Overhead: Token data is sent with every request, slightly increasing payload size.