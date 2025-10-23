# Chorus Stage API Overview

All REST endpoints are exposed beneath the FastAPI gateway at:

- Base URL (default): `http://127.0.0.1:8080`
- OpenAPI schema: `http://127.0.0.1:8080/openapi.json`
- Interactive docs: `http://127.0.0.1:8080/docs`

The API is versioned under the `/api/v1` prefix. Unless otherwise noted, JSON
payloads should be encoded as UTF‑8 and requests must include the
`Content-Type: application/json` header. Endpoints that mutate state typically
expect a valid bearer token produced by the authentication flow.

This documentation set is organised by feature area:

- [`Authentication`](Authentication) – anonymous identity handshake and token issuance
- [`Posts`](Posts) – deterministic feed, post creation, and retrieval
- [`Votes`](Votes) – sentiment and harmful vote capture
- [`Communities`](Communities) – community metadata and membership
- [`Messages`](Messages) – end-to-end encrypted direct messaging
- [`Moderation`](Moderation) – moderation triggers, voting, and audit data
- [`System`](System) – health checks and utility endpoints

> ℹ️ **Authentication tokens**  
> The “Authentication” subsection on each endpoint describes whether the
> `Authorization: Bearer <token>` header is required. Tokens are issued by
> `/api/v1/auth/login` and inherit the configured expiry window
> (`ACCESS_TOKEN_EXPIRE_MINUTES`).
