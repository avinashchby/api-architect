# GraphQL Design Patterns

## Schema Structure

```graphql
type Query {
  user(id: ID!): User
  users(first: Int = 25, after: String, filter: UserFilter): UserConnection!
}

type Mutation {
  createUser(input: CreateUserInput!): CreateUserPayload!
  updateUser(id: ID!, input: UpdateUserInput!): UpdateUserPayload!
  deleteUser(id: ID!): DeleteUserPayload!
}

type Subscription {
  orderStatusChanged(orderId: ID!): Order!
}

# Relay-style connection for pagination
type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type UserEdge {
  node: User!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}

# Input types separate from output types
input CreateUserInput {
  email: String!
  name: String!
  role: UserRole = MEMBER
}

input UpdateUserInput {
  email: String
  name: String
  role: UserRole
}

input UserFilter {
  role: UserRole
  status: UserStatus
  search: String
}

# Mutation payloads include the result and possible errors
type CreateUserPayload {
  user: User
  errors: [UserError!]!
}

type UserError {
  field: String!
  code: String!
  message: String!
}
```

## Design Rules

**Relay-style connections** standardize pagination across all list endpoints, support bidirectional paging, and are understood by Relay, Apollo, and urql clients.

**Mutation payloads over throwing**: GraphQL errors are transport-level. Business errors (duplicate email, invalid input) belong in the response payload so clients handle them in data flow, not error handlers.

**Input types separate from output types**: output types may have computed fields, relationships, and metadata that make no sense as input. Keeping them separate avoids confusion and accidental field exposure.

## DataLoader Pattern

Solve the N+1 query problem. Without DataLoader, fetching 25 orders with their users makes 26 queries. With DataLoader, it makes 2.

```typescript
import DataLoader from 'dataloader';

function createLoaders() {
  return {
    user: new DataLoader<string, User>(async (ids) => {
      // Single batched query: SELECT * FROM users WHERE id IN (...)
      const users = await db.query(
        'SELECT * FROM users WHERE id = ANY($1)',
        [ids]
      );
      // DataLoader requires results in the same order as input ids
      const userMap = new Map(users.map((u) => [u.id, u]));
      return ids.map((id) => userMap.get(id) ?? new Error(`User ${id} not found`));
    }),
  };
}

// Create fresh loaders per request to avoid stale cache across requests
app.use((req, _res, next) => {
  req.loaders = createLoaders();
  next();
});

// Resolver
const resolvers = {
  Order: {
    customer: (order, _args, ctx) => ctx.loaders.user.load(order.customerId),
  },
};
```

Create new DataLoader instances per request. DataLoader caches within a single request lifecycle, which prevents stale reads across different users.

## Query Depth and Complexity Limiting

Prevent abuse by limiting query depth and complexity:

```typescript
import depthLimit from 'graphql-depth-limit';
import { createComplexityLimitRule } from 'graphql-validation-complexity';

const server = new ApolloServer({
  validationRules: [
    depthLimit(5),
    createComplexityLimitRule(1000),
  ],
});
```

Why depth limiting: without it, a malicious client can send `{ user { orders { items { product { reviews { author { orders ... } } } } } } }` and exhaust server resources.

## Subscription Implementation

Use WebSocket (graphql-ws) for subscriptions:

```typescript
import { createServer } from 'http';
import { WebSocketServer } from 'ws';
import { useServer } from 'graphql-ws/lib/use/ws';

const httpServer = createServer(app);
const wsServer = new WebSocketServer({ server: httpServer, path: '/graphql' });

useServer(
  {
    schema,
    context: async (ctx) => {
      // Authenticate WebSocket connections via connection params
      const token = ctx.connectionParams?.authorization;
      const user = await verifyToken(token);
      return { user, loaders: createLoaders() };
    },
  },
  wsServer,
);
```

## Error Handling in Resolvers

```typescript
const resolvers = {
  Mutation: {
    createUser: async (_parent, { input }, ctx) => {
      // Validate
      const validation = CreateUserSchema.safeParse(input);
      if (!validation.success) {
        return {
          user: null,
          errors: validation.error.issues.map((issue) => ({
            field: issue.path.join('.'),
            code: issue.code.toUpperCase(),
            message: issue.message,
          })),
        };
      }

      // Check uniqueness
      const existing = await ctx.db.query(
        'SELECT id FROM users WHERE email = $1',
        [input.email],
      );
      if (existing.length > 0) {
        return {
          user: null,
          errors: [{ field: 'email', code: 'DUPLICATE', message: 'Email already registered.' }],
        };
      }

      // Create
      const user = await ctx.db.query(
        'INSERT INTO users (email, name, role) VALUES ($1, $2, $3) RETURNING *',
        [input.email, input.name, input.role],
      );

      return { user: user[0], errors: [] };
    },
  },
};
```
