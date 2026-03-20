# API Security Audit Checklist

Run through this checklist before any API goes to production. Each item addresses a specific attack vector.

## Authentication

- [ ] All endpoints require authentication except explicitly public ones (health check, docs, login).
- [ ] API keys are hashed (SHA-256) before storage. Plain text keys exist only at creation time.
- [ ] API keys use prefixes (`sk_live_`, `sk_test_`) for environment identification.
- [ ] JWTs use asymmetric signing (RS256 or ES256), not symmetric (HS256).
- [ ] JWT expiry is 15 minutes or less. Refresh tokens handle renewal.
- [ ] Refresh tokens rotate on every use. Old refresh tokens are invalidated immediately.
- [ ] Failed authentication returns 401 with a generic message. Never reveal whether the user exists.
- [ ] Brute-force protection: lock accounts or enforce exponential backoff after 5 failed attempts.

## Authorization

- [ ] Every endpoint checks permissions after authentication. Authentication alone is never sufficient.
- [ ] Resource access is verified against the authenticated user. `GET /users/123` checks that the caller owns or has access to user 123.
- [ ] Admin endpoints are on a separate route prefix or require elevated scopes.
- [ ] IDOR (Insecure Direct Object Reference) testing: verify that changing IDs in URLs does not leak other users' data.

## Input Validation

- [ ] All request bodies are validated against a schema (Zod, Joi, JSON Schema).
- [ ] All query parameters are validated against an allowlist.
- [ ] String inputs have maximum length limits to prevent memory exhaustion.
- [ ] Numeric inputs have range limits.
- [ ] File uploads have size limits, type allowlists, and are scanned for malware.
- [ ] JSON parsing has a body size limit (e.g., 1MB) configured at the framework level.

```typescript
app.use(express.json({ limit: '1mb' }));
```

## SQL Injection Prevention

- [ ] Every database query uses parameterized queries or prepared statements.
- [ ] No string concatenation or template literals in SQL queries.
- [ ] ORM queries (if used) are reviewed for raw query escape hatches.
- [ ] Database user has minimum required privileges (no DROP, no schema modification in production).

## Injection and XSS

- [ ] HTML output is escaped. API responses with `Content-Type: application/json` are safe by default but any rendered HTML must be escaped.
- [ ] User-generated content in emails or notifications is sanitized.
- [ ] `Content-Type: application/json` is set on all JSON responses.
- [ ] `X-Content-Type-Options: nosniff` prevents MIME sniffing.

## Transport Security

- [ ] TLS 1.2+ is required on all endpoints. No plaintext HTTP.
- [ ] `Strict-Transport-Security` header is set with `max-age=31536000; includeSubDomains`.
- [ ] Certificate pinning is implemented for mobile clients calling your API.
- [ ] Internal service-to-service communication uses mTLS or signed tokens.

## CORS

- [ ] CORS origins are explicitly listed. Never use `origin: '*'` with `credentials: true`.
- [ ] Only required HTTP methods are allowed.
- [ ] Only required headers are in `Access-Control-Allow-Headers`.
- [ ] Preflight responses are cached (`Access-Control-Max-Age`).

## Rate Limiting

- [ ] Rate limits are applied to all endpoints.
- [ ] Unauthenticated endpoints have stricter limits than authenticated ones.
- [ ] Login/registration endpoints have aggressive rate limiting (10-20 req/min).
- [ ] Rate limit headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`) are included in responses.
- [ ] `Retry-After` header is included in 429 responses.
- [ ] Rate limiting is applied per API key or IP, not per endpoint.

## Data Exposure

- [ ] Responses never include passwords, secrets, internal IDs, or stack traces.
- [ ] Error messages in production do not reveal implementation details (no SQL errors, no file paths).
- [ ] Sensitive fields are excluded from logs (passwords, tokens, credit card numbers).
- [ ] Pagination limits are enforced server-side. Clients cannot request `limit=1000000`.
- [ ] GraphQL queries have depth and complexity limits to prevent abuse.

```typescript
// GraphQL depth limiting
import depthLimit from 'graphql-depth-limit';
const server = new ApolloServer({
  validationRules: [depthLimit(5)],
});
```

## Monitoring and Incident Response

- [ ] All authentication failures are logged with IP, timestamp, and attempted identifier.
- [ ] All authorization failures are logged.
- [ ] Anomalous patterns trigger alerts (spike in 401s, unusual geographic access, bulk data export).
- [ ] Request IDs are generated server-side and included in all logs and responses.
- [ ] API access logs are retained for 90+ days.
- [ ] There is a documented process for revoking compromised API keys within minutes.

## Dependency Security

- [ ] Dependencies are audited for known vulnerabilities (`npm audit`, `pip audit`).
- [ ] Dependency updates are automated (Dependabot, Renovate).
- [ ] Lock files are committed and reviewed.
- [ ] No dependencies with known critical CVEs in production.

## Infrastructure

- [ ] API servers do not run as root.
- [ ] Database credentials are in environment variables or a secrets manager, never in code.
- [ ] Secrets are never logged, even at debug level.
- [ ] Health check endpoints (`/healthz`, `/readyz`) do not expose sensitive information.
- [ ] Error responses in production use generic messages. Stack traces are disabled.

```typescript
// Express: disable stack traces in production
if (process.env.NODE_ENV === 'production') {
  app.set('env', 'production'); // Disables stack in error pages
}
```
