# api-architect

Design and implement production-grade REST and GraphQL APIs — from URL structure and pagination to OpenAPI specs, SDK generation, and pre-launch security audits.

![License](https://img.shields.io/badge/license-MIT-blue) ![Agent Compatible](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Gemini%20CLI%20%7C%20Copilot-green)

## What It Does

API Architect treats every endpoint as a contract: clients depend on stability, predictability, and clear communication of intent. The skill covers the full surface area of API development — REST conventions (URL structure, HTTP methods, status codes, cursor pagination, filtering, sorting, versioning, HATEOAS) and GraphQL (Relay-style connections, DataLoader N+1 prevention, subscriptions, query depth limiting). It generates OpenAPI 3.1 specs and derives Zod validation schemas from them to keep documentation and runtime validation in sync. It also automates downstream artifacts: Swagger UI / Scalar / Redoc interactive docs, TypeScript and Python SDK clients, Postman collections, and cURL examples — all from a single spec. Security is first-class: input sanitization, parameterized queries, tiered rate limiting with Redis sliding windows, CORS, security headers, and a pre-launch audit checklist covering authentication, authorization, injection, transport, monitoring, and dependency hygiene.

## When to Use This

- Designing a new REST or GraphQL API from scratch and need consistent URL structure, method semantics, and response envelopes.
- Adding pagination to a resource collection and deciding between cursor-based and offset approaches.
- Writing or generating an OpenAPI 3.1 spec and wiring it to interactive docs, SDK clients, or Postman collections.
- Implementing authentication (API keys, JWT with RS256, OAuth2 Authorization Code + PKCE) and need the correct storage, signing, and rotation patterns.
- Conducting a pre-launch security review covering SQL injection, CORS misconfiguration, rate limiting gaps, and data exposure risks.
- Designing a GraphQL schema with proper pagination connections, DataLoader batching, and mutation error handling.

## Key Features

- **Cursor-based pagination** with base64-encoded sort-key cursors; explains why offset pagination breaks under concurrent writes.
- **Consistent error envelope** with machine-readable `code`, human-readable `message`, field-level `details`, `request_id`, and `docs_url`.
- **Zod / Joi request validation** at the boundary, with middleware that converts schema failures into structured 400 responses.
- **Three auth patterns** — hashed API keys with `sk_live_`/`sk_test_` prefixes, short-lived JWTs signed with RS256, and OAuth2 PKCE flow with refresh token rotation.
- **OpenAPI 3.1 spec-first workflow** with auto-generation of TypeScript/Python SDKs, Postman collections, and interactive docs (Scalar, Swagger UI, Redoc).
- **GraphQL with DataLoader** — per-request loader instances prevent stale cache across users; query depth and complexity limits prevent resource exhaustion.
- **Tiered rate limiting** using Redis sliding window counters (anonymous → authenticated → premium → internal).
- **Pre-launch security checklist** across eight domains: authentication, authorization, input validation, SQL injection, transport, CORS, rate limiting, and monitoring.

## Quick Start

### Install (copy to your agent's skills directory)

```bash
# Claude Code
cp -r ~/Claude\ Code\ Skills/api-architect ~/.claude/skills/

# Or symlink for auto-updates
ln -s ~/Claude\ Code\ Skills/api-architect ~/.claude/skills/api-architect
```

### For other agents

```bash
# Cursor
cp -r ~/Claude\ Code\ Skills/api-architect .cursor/skills/

# Codex CLI
cp -r ~/Claude\ Code\ Skills/api-architect .codex/skills/

# Gemini CLI
cp -r ~/Claude\ Code\ Skills/api-architect .gemini/skills/
```

## Usage Examples

```
Design a REST API for a multi-tenant SaaS order management system. Include URL structure, pagination, filtering, versioning strategy, and a full OpenAPI 3.1 spec.
```

```
I have a GraphQL API returning N+1 queries when resolving order → customer relationships. Add DataLoader batching and show me how to wire it into Apollo Server's context per request.
```

```
Add OAuth2 Authorization Code + PKCE authentication to my SPA. I need the full flow: PKCE generation, authorization URL, code exchange, refresh token rotation, and secure token storage.
```

```
Generate a TypeScript SDK, Postman collection, and Scalar docs page from my existing openapi.json file.
```

```
Run a pre-launch security audit on my Express REST API. Check authentication, authorization, injection prevention, CORS, rate limiting, and data exposure.
```

## Skill Structure

```
api-architect/
├── SKILL.md                          (395 lines — core instructions: REST design, GraphQL, auth, OpenAPI, security, auto-generation)
└── references/
    ├── graphql-patterns.md           (203 lines — full schema, DataLoader, subscriptions, query depth limiting, resolver error handling)
    ├── oauth2-flows.md               (200 lines — PKCE flow, client credentials, refresh rotation, token storage by client type, scope design)
    ├── openapi-spec.md               (240 lines — complete Orders API spec, security schemes, error schemas, cURL and JS code samples)
    └── security-checklist.md         (118 lines — pre-launch audit checklist across authentication, authorization, injection, transport, CORS, rate limiting, monitoring)
```

Total: 1,156 lines across 5 files.

## Part of Forge Skills

This skill is part of the [Forge Skills](../README.md) collection — 23 production-grade agent skills for modern development.

## License

MIT
