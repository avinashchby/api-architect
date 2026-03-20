# OAuth2 Implementation Patterns

## Authorization Code Flow with PKCE

Use this for all public clients (SPAs, mobile apps, CLIs). PKCE prevents authorization code interception attacks without requiring a client secret.

### Flow

```
1. Client generates code_verifier (43-128 chars, URL-safe random)
2. Client computes code_challenge = base64url(sha256(code_verifier))
3. Client redirects user to authorization endpoint
4. User authenticates and consents
5. Auth server redirects back with authorization code
6. Client exchanges code + code_verifier for tokens
7. Auth server validates code_challenge matches, issues tokens
```

### Step-by-Step Implementation

#### 1. Generate PKCE Parameters

```typescript
import crypto from 'node:crypto';

function generatePkce(): { verifier: string; challenge: string } {
  const verifier = crypto.randomBytes(32).toString('base64url');
  const challenge = crypto
    .createHash('sha256')
    .update(verifier)
    .digest('base64url');
  return { verifier, challenge };
}
```

#### 2. Build Authorization URL

```typescript
function buildAuthUrl(params: {
  authEndpoint: string;
  clientId: string;
  redirectUri: string;
  scope: string;
  codeChallenge: string;
  state: string;
}): string {
  const url = new URL(params.authEndpoint);
  url.searchParams.set('response_type', 'code');
  url.searchParams.set('client_id', params.clientId);
  url.searchParams.set('redirect_uri', params.redirectUri);
  url.searchParams.set('scope', params.scope);
  url.searchParams.set('code_challenge', params.codeChallenge);
  url.searchParams.set('code_challenge_method', 'S256');
  url.searchParams.set('state', params.state);
  return url.toString();
}
```

Why `state` parameter: prevents CSRF attacks. Generate a random string, store it in session, and verify it matches when the callback arrives.

#### 3. Exchange Code for Tokens

```typescript
async function exchangeCode(params: {
  tokenEndpoint: string;
  clientId: string;
  code: string;
  redirectUri: string;
  codeVerifier: string;
}): Promise<TokenResponse> {
  const response = await fetch(params.tokenEndpoint, {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      client_id: params.clientId,
      code: params.code,
      redirect_uri: params.redirectUri,
      code_verifier: params.codeVerifier,
    }),
  });

  if (!response.ok) {
    const error = await response.json();
    throw new OAuthError(error.error, error.error_description);
  }

  return response.json();
}

interface TokenResponse {
  access_token: string;
  token_type: 'Bearer';
  expires_in: number;
  refresh_token?: string;
  scope: string;
}
```

#### 4. Refresh Token Rotation

```typescript
async function refreshAccessToken(params: {
  tokenEndpoint: string;
  clientId: string;
  refreshToken: string;
}): Promise<TokenResponse> {
  const response = await fetch(params.tokenEndpoint, {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      grant_type: 'refresh_token',
      client_id: params.clientId,
      refresh_token: params.refreshToken,
    }),
  });

  if (!response.ok) {
    // Refresh token may be expired or revoked — force re-authentication
    throw new OAuthError('REFRESH_FAILED', 'Re-authentication required.');
  }

  return response.json();
}
```

Always implement refresh token rotation: each refresh request returns a new refresh token and invalidates the old one. This limits the damage from a leaked refresh token.

## Client Credentials Flow

Use for machine-to-machine communication where no user is involved (background jobs, microservice calls).

```typescript
async function getServiceToken(params: {
  tokenEndpoint: string;
  clientId: string;
  clientSecret: string;
  scope: string;
}): Promise<TokenResponse> {
  const credentials = Buffer.from(
    `${params.clientId}:${params.clientSecret}`
  ).toString('base64');

  const response = await fetch(params.tokenEndpoint, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
      'Authorization': `Basic ${credentials}`,
    },
    body: new URLSearchParams({
      grant_type: 'client_credentials',
      scope: params.scope,
    }),
  });

  return response.json();
}
```

Cache service tokens until shortly before expiry. Do not request a new token on every API call.

## Token Storage Guidelines

| Client Type | Access Token | Refresh Token |
|------------|-------------|---------------|
| SPA | Memory only (never localStorage) | HttpOnly secure cookie or BFF pattern |
| Mobile | Secure enclave / Keychain | Secure enclave / Keychain |
| Server | Environment variable or vault | Environment variable or vault |
| CLI | OS keyring (keytar) | OS keyring (keytar) |

Why not localStorage for tokens: any XSS vulnerability exposes all tokens. Memory is cleared on page refresh, which limits the attack window. HttpOnly cookies are inaccessible to JavaScript entirely.

## Scope Design

Define scopes as `resource:action` pairs:

```
users:read        — Read user profiles
users:write       — Create and update users
orders:read       — Read orders
orders:write      — Create and update orders
admin:*           — Full administrative access
```

Request the minimum scopes needed. A billing page needs `orders:read`, not `admin:*`.

## Auth Server Endpoints

Implement these endpoints if building your own auth server:

```
GET  /oauth/authorize          — Authorization endpoint (user-facing)
POST /oauth/token              — Token endpoint (machine-facing)
POST /oauth/revoke             — Token revocation
GET  /oauth/.well-known/openid-configuration  — Discovery document
GET  /oauth/jwks               — JSON Web Key Set for token verification
POST /oauth/introspect         — Token introspection (RFC 7662)
```

For most applications, use an established auth provider (Auth0, Clerk, Keycloak, Supabase Auth) rather than building your own. Custom auth servers are a large ongoing security liability.
