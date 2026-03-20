# OpenAPI 3.1 Specification Patterns

## Full Example: Orders API

```yaml
openapi: '3.1.0'
info:
  title: Orders API
  version: '1.0.0'
paths:
  /v1/orders:
    get:
      operationId: listOrders
      summary: List orders with cursor pagination
      parameters:
        - name: cursor
          in: query
          schema:
            type: string
        - name: limit
          in: query
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 25
        - name: status
          in: query
          schema:
            $ref: '#/components/schemas/OrderStatus'
      responses:
        '200':
          description: Paginated list of orders
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderListResponse'
        '400':
          description: Invalid query parameters
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
    post:
      operationId: createOrder
      summary: Create a new order
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrderInput'
      responses:
        '201':
          description: Order created
          headers:
            Location:
              schema:
                type: string
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderResponse'
  /v1/orders/{orderId}:
    get:
      operationId: getOrder
      summary: Get order by ID
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: string
            pattern: '^ord_[a-zA-Z0-9]{20}$'
      responses:
        '200':
          description: Order details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderResponse'
        '404':
          description: Order not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
    apiKey:
      type: apiKey
      in: header
      name: Authorization
  schemas:
    OrderStatus:
      type: string
      enum: [pending, confirmed, shipped, delivered, cancelled]
    Order:
      type: object
      required: [id, status, total, created_at]
      properties:
        id:
          type: string
          pattern: '^ord_[a-zA-Z0-9]{20}$'
        status:
          $ref: '#/components/schemas/OrderStatus'
        total:
          type: number
          format: double
          minimum: 0
        created_at:
          type: string
          format: date-time
        links:
          type: object
          properties:
            self:
              type: string
            cancel:
              type: string
            payment:
              type: string
    CreateOrderInput:
      type: object
      required: [items]
      properties:
        items:
          type: array
          minItems: 1
          items:
            type: object
            required: [product_id, quantity]
            properties:
              product_id:
                type: string
              quantity:
                type: integer
                minimum: 1
        notes:
          type: string
          maxLength: 500
    OrderResponse:
      type: object
      required: [data]
      properties:
        data:
          $ref: '#/components/schemas/Order'
    OrderListResponse:
      type: object
      required: [data, pagination]
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/Order'
        pagination:
          $ref: '#/components/schemas/CursorPagination'
    CursorPagination:
      type: object
      required: [has_more, limit]
      properties:
        next_cursor:
          type: string
          nullable: true
        has_more:
          type: boolean
        limit:
          type: integer
    ErrorResponse:
      type: object
      required: [error]
      properties:
        error:
          type: object
          required: [code, message]
          properties:
            code:
              type: string
            message:
              type: string
            details:
              type: array
              items:
                type: object
                properties:
                  field:
                    type: string
                  code:
                    type: string
                  message:
                    type: string
            request_id:
              type: string
            docs_url:
              type: string
              format: uri
security:
  - bearerAuth: []
```

## Spec-to-Code Sync

Derive Zod schemas from OpenAPI specs at build time to keep validation and documentation in sync:

```bash
# Generate TypeScript types from spec
npx openapi-typescript openapi.json -o src/api-types.ts

# Use @asteasolutions/zod-to-openapi for bidirectional sync
```

## Embedding cURL Examples

Add `x-codeSamples` to operations for developer experience:

```yaml
x-codeSamples:
  - lang: curl
    label: cURL
    source: |
      curl -X POST https://api.example.com/v1/orders \
        -H "Authorization: Bearer sk_live_..." \
        -H "Content-Type: application/json" \
        -d '{"items": [{"product_id": "prod_abc", "quantity": 2}]}'
  - lang: javascript
    label: JavaScript
    source: |
      const response = await fetch('https://api.example.com/v1/orders', {
        method: 'POST',
        headers: {
          'Authorization': 'Bearer sk_live_...',
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ items: [{ product_id: 'prod_abc', quantity: 2 }] }),
      });
```
