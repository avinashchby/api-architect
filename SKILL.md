---
name: api-architect
description: >
  Design and implement production-grade REST and GraphQL APIs. Handles URL structure,
  HTTP methods, status codes, pagination, filtering, sorting, field selection, versioning,
  rate limiting, HATEOAS, OpenAPI 3.1 spec generation, request/response validation with
  Zod or Joi, consistent error formats, authentication (API keys, JWT, OAuth2), GraphQL
  schema design with DataLoader patterns, auto-generation of API docs (Swagger UI, Scalar,
  Redoc), SDK clients, Postman collections, cURL examples, and security hardening including
  input sanitization, SQL injection prevention, CORS, and rate limiting. Trigger on any
  request involving API design, endpoint creation, schema definition, API documentation,
  or API security review.
---

# API Architect

## Core Principles

Design every API as a contract. Clients depend on stability, predictability, and clear communication of intent. Every endpoint must be self-documenting through consistent conventions, every error must be actionable, and every response must contain exactly the data the client needs.

## REST API Design

### URL Structure

Use plural nouns for resource collections. Nest resources only one level deep to avoid brittle coupling.

```
GET    /v1/users                    # List users
POST   /v1/users                    # Create user
GET    /v1/users/{userId}           # Get user
PATCH  /v1/users/{userId}           # Partial update
PUT    /v1/users/{userId}           # Full replace
DELETE /v1/users/{userId}           # Delete user
GET    /v1/users/{userId}/orders    # User's orders (one level nesting max)
```

Why plural nouns: `/users/123` reads as "from users, get 123" which matches collection semantics.

Why one-level nesting: `/users/123/orders/456/items/789` creates tight coupling. Promote deep resources to top-level: `GET /v1/order-items/{itemId}`.

### HTTP Methods and Status Codes

| Method | Purpose | Idempotent | Success Code |
|--------|---------|------------|-------------|
| GET | Read | Yes | 200 |
| POST | Create | No | 201 |
| PUT | Full replace | Yes | 200 |
| PATCH | Partial update | No* | 200 |
| DELETE | Remove | Yes | 204 |

Return these status codes consistently:

```
200 OK              — Successful read/update
201 Created         — Resource created. Include Location header.
204 No Content      — Successful delete
400 Bad Request     — Validation failed. Include field-level errors.
401 Unauthorized    — Missing or invalid authentication.
403 Forbidden       — Authenticated but lacks permission.
404 Not Found       — Resource does not exist.
409 Conflict        — State conflict (duplicate, version mismatch).
422 Unprocessable   — Syntactically valid but semantically wrong.
429 Too Many Reqs   — Rate limit exceeded. Include Retry-After header.
500 Internal Error  — Server fault. Never expose internals.
```

### Cursor-Based Pagination

Offset pagination breaks under concurrent writes. Cursor pagination is stable and performant.

```json
GET /v1/orders?limit=25&cursor=eyJpZCI6MTAwfQ

{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJpZCI6MTI1fQ",
    "has_more": true,
    "limit": 25
  }
}
```

Implementation: fetch `limit + 1` rows. If you get `limit + 1` results, set `has_more: true` and drop the extra row. Encode the last row's sort key as base64 for the next cursor.

```sql
SELECT * FROM orders WHERE id > $1 ORDER BY id ASC LIMIT $2
```

### Filtering, Sorting, and Field Selection

```
GET /v1/products?status=active&min_price=10&max_price=100   # Filtering
GET /v1/products?sort=-created_at,name                       # Sort (- prefix = desc)
GET /v1/products?fields=id,name,price                        # Sparse fieldsets
```

Validate all filter/sort parameters against an allowlist. Never interpolate user input into SQL.

```typescript
const ALLOWED_SORTS = ['created_at', 'name', 'price'] as const;

function validateSort(sort: string): { column: string; direction: 'ASC' | 'DESC' } {
  const desc = sort.startsWith('-');
  const column = desc ? sort.slice(1) : sort;
  if (!ALLOWED_SORTS.includes(column as any)) {
    throw new ValidationError(`Invalid sort field: ${column}`);
  }
  return { column, direction: desc ? 'DESC' : 'ASC' };
}
```

### Versioning

Use URL path versioning (`/v1/`, `/v2/`). Header-based versioning is harder to test, cache, and debug.

Rules:
- Additive changes (new fields, new endpoints) do not require a new version.
- Breaking changes (removed fields, changed types) require a new version.
- Support at most 2 versions simultaneously. Deprecate with `Sunset` header and 6-month notice.

### Rate Limiting

Return rate limit state in every response:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 734
X-RateLimit-Reset: 1710864000
Retry-After: 30          # Only on 429 responses
```

Use sliding window counter in Redis. Why over fixed window: fixed windows allow burst traffic at boundaries (up to 2x the limit). Sliding windows distribute load evenly.

### HATEOAS

Include navigational links so clients discover actions instead of hardcoding URLs:

```json
{
  "data": { "id": "ord_abc123", "status": "pending" },
  "links": {
    "self": "/v1/orders/ord_abc123",
    "cancel": "/v1/orders/ord_abc123/cancel",
    "payment": "/v1/orders/ord_abc123/payment"
  }
}
```

Only include links the client is authorized to use.

## Error Handling

Use a single error envelope everywhere. Clients parse one format regardless of what went wrong.

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Request body contains invalid fields.",
    "details": [
      { "field": "email", "code": "INVALID_FORMAT", "message": "Must be a valid email." }
    ],
    "request_id": "req_a1b2c3d4",
    "docs_url": "https://api.example.com/docs/errors#VALIDATION_FAILED"
  }
}
```

Error codes are machine-readable (`VALIDATION_FAILED`), messages are human-readable. Include `request_id` for debugging. Include `docs_url` so developers self-serve.

```typescript
class ApiError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    public override message: string,
    public details?: ErrorDetail[],
  ) {
    super(message);
  }
}

// Global error handler — never leak internals in production
app.use((err: Error, req: Request, res: Response, _next: NextFunction) => {
  const requestId = req.headers['x-request-id'] || crypto.randomUUID();
  if (err instanceof ApiError) {
    return res.status(err.statusCode).json({
      error: { code: err.code, message: err.message, details: err.details, request_id: requestId },
    });
  }
  logger.error({ err, requestId }, 'Unhandled error');
  return res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'An unexpected error occurred.', request_id: requestId },
  });
});
```

## Request/Response Validation

Validate at the boundary. Every request gets validated before touching business logic.

```typescript
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(200),
  role: z.enum(['admin', 'member', 'viewer']).default('member'),
  metadata: z.record(z.string()).optional(),
});

type CreateUserInput = z.infer<typeof CreateUserSchema>;

function validate<T>(schema: z.ZodSchema<T>) {
  return (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.body);
    if (!result.success) {
      const details = result.error.issues.map((issue) => ({
        field: issue.path.join('.'),
        code: issue.code.toUpperCase(),
        message: issue.message,
      }));
      throw new ApiError(400, 'VALIDATION_FAILED', 'Invalid request body.', details);
    }
    req.body = result.data;
    next();
  };
}
```

Use Zod for TypeScript projects (better type inference). Use Joi for existing Joi codebases or plain JavaScript.

## Authentication Patterns

### API Keys

Use for server-to-server communication. Format: `sk_live_` (production) / `sk_test_` (sandbox) + 32 random bytes, base62 encoded. Store only the SHA-256 hash in the database.

### JWT

Use for user sessions. Keep tokens short-lived (15 min). Use refresh tokens for renewal. Use RS256 over HS256 so any service can verify without holding the signing secret.

```typescript
async function authenticateJwt(req: Request, res: Response, next: NextFunction) {
  const header = req.headers.authorization;
  if (!header?.startsWith('Bearer ')) {
    throw new ApiError(401, 'MISSING_TOKEN', 'Authorization header required.');
  }
  try {
    req.user = jwt.verify(header.slice(7), JWT_PUBLIC_KEY, { algorithms: ['RS256'] });
    next();
  } catch {
    throw new ApiError(401, 'INVALID_TOKEN', 'Token is expired or invalid.');
  }
}
```

### OAuth2

Implement Authorization Code flow with PKCE for public clients (SPAs, mobile). Never use Implicit flow — it exposes tokens in URLs. See `references/oauth2-flows.md` for complete implementation patterns.

## OpenAPI 3.1 Specification

Write spec-first for team APIs (forces design before implementation), code-first for solo/prototype work.

Minimal structure:

```yaml
openapi: '3.1.0'
info:
  title: Orders API
  version: '1.0.0'
paths:
  /v1/orders:
    get:
      operationId: listOrders
      parameters:
        - name: cursor
          in: query
          schema: { type: string }
        - name: limit
          in: query
          schema: { type: integer, minimum: 1, maximum: 100, default: 25 }
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderListResponse'
```

See `references/openapi-spec.md` for a complete spec with schemas, security schemes, error responses, and cURL examples.

Derive Zod schemas from OpenAPI specs at build time to keep validation and documentation in sync.

## GraphQL Design

Use Relay-style connections for pagination (standardized, bidirectional, supported by all major clients). Return business errors in mutation payloads, not GraphQL errors — clients handle them in data flow, not error handlers.

Use DataLoader to solve N+1 queries. Create new DataLoader instances per request to prevent stale cache across users.

See `references/graphql-patterns.md` for full schema examples, DataLoader implementation, subscription setup, and resolver error handling.

## Auto-Generation

### API Documentation

Serve interactive docs directly from the OpenAPI spec:

```typescript
// Scalar (modern, recommended)
import { apiReference } from '@scalar/express-api-reference';
app.use('/docs', apiReference({ spec: { url: '/openapi.json' } }));

// Swagger UI
import swaggerUi from 'swagger-ui-express';
app.use('/swagger', swaggerUi.serve, swaggerUi.setup(spec));
```

### SDK Clients, Postman, cURL

```bash
# TypeScript SDK
npx openapi-generator-cli generate -i openapi.json -g typescript-fetch -o sdk/typescript

# Python SDK
npx openapi-generator-cli generate -i openapi.json -g python -o sdk/python

# Type-only (lighter)
npx openapi-typescript openapi.json -o src/api-types.ts

# Postman collection
npx openapi-to-postmanv2 -s openapi.json -o postman-collection.json
```

Embed cURL examples in the spec via `x-codeSamples`. See `references/openapi-spec.md` for the format.

## Security

### Input Sanitization and SQL Injection Prevention

Parameterized queries are non-negotiable — they separate code from data at the protocol level:

```typescript
const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
// NEVER: db.query(`SELECT * FROM users WHERE id = '${userId}'`)
```

### CORS

Configure explicitly. Never use `origin: '*'` with credentials.

```typescript
app.use(cors({
  origin: ['https://app.example.com', 'https://admin.example.com'],
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  credentials: true,
  maxAge: 86400,
}));
```

### Security Headers

```typescript
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  res.setHeader('X-Request-ID', req.headers['x-request-id'] || crypto.randomUUID());
  next();
});
```

### Rate Limiting Tiers

| Tier | Limit | Window | Use Case |
|------|-------|--------|----------|
| Anonymous | 60/hr | 1 hour | Public endpoints |
| Authenticated | 1000/hr | 1 hour | Standard API users |
| Premium | 10000/hr | 1 hour | Paid tier |
| Internal | Unlimited | — | Service-to-service |

See `references/security-checklist.md` for a pre-launch API security audit checklist.

## Decision Guide

| Question | Recommendation |
|----------|---------------|
| REST or GraphQL? | REST for CRUD-heavy public APIs, GraphQL for complex client-driven queries |
| Offset or cursor pagination? | Cursor. Offset only for admin UIs needing "jump to page N" |
| Zod or Joi? | Zod for TypeScript, Joi for JavaScript |
| Spec-first or code-first? | Spec-first for team APIs, code-first for solo/prototype |
| API key or JWT? | API key for server-to-server, JWT for user sessions |
| URL or header versioning? | URL. Easier to test, cache, and route |
