# API Design Principles

## Purpose
Guide AI assistants to design robust, scalable, and maintainable APIs. Apply to REST, GraphQL, gRPC, and other API architectures.

## Core Principles

### 1. RESTful Resource Design

**Design resources around business entities**:

```
# Good: Resource-oriented URLs
GET    /users              # List users
GET    /users/{id}         # Get specific user
POST   /users              # Create user
PUT    /users/{id}         # Update user (full)
PATCH  /users/{id}         # Update user (partial)
DELETE /users/{id}         # Delete user

# Good: Nested resources
GET    /users/{id}/posts           # Get user's posts
POST   /users/{id}/posts           # Create post for user
GET    /users/{id}/posts/{postId}  # Get specific post

# Good: Collections and filtering
GET    /users?role=admin&status=active&page=2&limit=20

# Good: Actions as sub-resources
POST   /users/{id}/activate
POST   /users/{id}/deactivate
POST   /orders/{id}/cancel
POST   /orders/{id}/refund
```

```
# Bad: Verb-based URLs
POST   /createUser
GET    /getUser?id=123
POST   /deleteUser

# Bad: Unclear resource structure
GET    /user-posts-list
GET    /get_all_posts_for_user
```

### 2. HTTP Status Codes

**Use appropriate status codes**:

```
# Success Codes
200 OK                  # Successful GET, PUT, PATCH
201 Created             # Successful POST creating resource
204 No Content          # Successful DELETE or PUT with no response body

# Redirection Codes
301 Moved Permanently   # Resource moved permanently
302 Found               # Temporary redirect
304 Not Modified        # Cached version is still valid

# Client Error Codes
400 Bad Request         # Invalid request body/parameters
401 Unauthorized        # Authentication required
403 Forbidden           # User lacks permissions
404 Not Found           # Resource doesn't exist
405 Method Not Allowed  # HTTP method not supported
409 Conflict            # Conflict with current state (duplicate)
422 Unprocessable Entity # Validation failed
429 Too Many Requests   # Rate limit exceeded

# Server Error Codes
500 Internal Server Error # Unexpected server error
502 Bad Gateway          # Upstream service error
503 Service Unavailable  # Temporary unavailability
504 Gateway Timeout      # Upstream timeout
```

### 3. Request/Response Format

**Design consistent JSON structures**:

```json
// Good: Success response
{
  "data": {
    "id": "123",
    "name": "Alice",
    "email": "alice@example.com",
    "createdAt": "2024-01-15T10:30:00Z"
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z"
  }
}

// Good: List response with pagination
{
  "data": [
    {
      "id": "123",
      "name": "Alice"
    },
    {
      "id": "124",
      "name": "Bob"
    }
  ],
  "pagination": {
    "page": 2,
    "pageSize": 20,
    "totalPages": 10,
    "totalItems": 200
  },
  "links": {
    "self": "/users?page=2&limit=20",
    "first": "/users?page=1&limit=20",
    "prev": "/users?page=1&limit=20",
    "next": "/users?page=3&limit=20",
    "last": "/users?page=10&limit=20"
  }
}

// Good: Error response
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid user data",
    "details": [
      {
        "field": "email",
        "message": "Email format is invalid"
      },
      {
        "field": "age",
        "message": "Age must be at least 18"
      }
    ]
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req-abc-123"
  }
}
```

### 4. Versioning

**Version your API from the start**:

```
# Good: URL versioning (most common)
GET /api/v1/users
GET /api/v2/users

# Good: Header versioning
GET /api/users
Headers:
  Accept: application/vnd.myapi.v1+json

# Good: Query parameter versioning
GET /api/users?version=1

# Strategy: Maintain backward compatibility
# v1 response
{
  "name": "Alice",
  "email": "alice@example.com"
}

# v2 response (enhanced, not breaking)
{
  "fullName": "Alice Smith",
  "name": "Alice",  // Keep for backward compatibility
  "email": "alice@example.com",
  "profile": {
    "bio": "Developer"
  }
}
```

### 5. Authentication and Authorization

**Implement secure authentication**:

```
# Good: Bearer token authentication
GET /api/v1/users/me
Headers:
  Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Good: API key for service-to-service
GET /api/v1/data
Headers:
  X-API-Key: your-api-key-here

# Good: OAuth 2.0 flow
POST /oauth/token
{
  "grant_type": "authorization_code",
  "code": "auth-code-here",
  "client_id": "client-id",
  "client_secret": "client-secret"
}

Response:
{
  "access_token": "access-token-here",
  "refresh_token": "refresh-token-here",
  "expires_in": 3600,
  "token_type": "Bearer"
}

# Good: Permission-based authorization
GET /api/v1/admin/users
# Requires: 'admin:read' permission

POST /api/v1/users/{id}/roles
# Requires: 'users:manage' permission
```

### 6. Filtering, Sorting, and Pagination

**Provide flexible querying**:

```
# Good: Filtering
GET /api/v1/users?status=active&role=admin&createdAfter=2024-01-01

# Good: Searching
GET /api/v1/users?q=alice&searchFields=name,email

# Good: Sorting
GET /api/v1/users?sort=createdAt:desc,name:asc

# Good: Field selection (sparse fieldsets)
GET /api/v1/users?fields=id,name,email

# Good: Pagination (cursor-based for large datasets)
GET /api/v1/users?cursor=eyJpZCI6MTIzfQ&limit=20

Response:
{
  "data": [...],
  "pagination": {
    "nextCursor": "eyJpZCI6MTQzfQ",
    "hasMore": true
  }
}

# Good: Pagination (offset-based for smaller datasets)
GET /api/v1/users?page=2&limit=20
```

### 7. Rate Limiting

**Implement and communicate rate limits**:

```
# Good: Rate limit headers
Response Headers:
  X-RateLimit-Limit: 100        # Requests allowed per window
  X-RateLimit-Remaining: 87     # Requests remaining
  X-RateLimit-Reset: 1642251600 # Unix timestamp of reset

# Good: 429 response when limit exceeded
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Try again in 15 minutes.",
    "retryAfter": 900
  }
}

# Good: Different limits for different endpoints
GET  /api/v1/users          # 100 req/hour
POST /api/v1/users          # 20 req/hour
POST /api/v1/bulk-import    # 5 req/hour
```

### 8. Error Handling

**Provide informative error messages**:

```json
// Good: Detailed error response
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "User with ID '123' not found",
    "statusCode": 404,
    "details": {
      "resourceType": "User",
      "resourceId": "123"
    }
  },
  "meta": {
    "requestId": "req-abc-123",
    "timestamp": "2024-01-15T10:30:00Z",
    "documentation": "https://docs.api.com/errors/RESOURCE_NOT_FOUND"
  }
}

// Good: Validation error with field-level details
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "statusCode": 422,
    "details": [
      {
        "field": "email",
        "value": "invalid-email",
        "message": "Must be a valid email address",
        "code": "INVALID_FORMAT"
      },
      {
        "field": "password",
        "message": "Must be at least 8 characters",
        "code": "TOO_SHORT"
      }
    ]
  }
}
```

### 9. Idempotency

**Make operations idempotent where possible**:

```
# Good: Idempotency keys for POST requests
POST /api/v1/payments
Headers:
  Idempotency-Key: unique-key-123
{
  "amount": 100,
  "currency": "USD",
  "userId": "user-123"
}

# Multiple identical requests with same key = same result
# No duplicate payments created

# Good: Naturally idempotent operations
PUT    /api/v1/users/{id}    # Always results in same state
DELETE /api/v1/users/{id}    # Idempotent (same if called multiple times)
GET    /api/v1/users/{id}    # Always safe and idempotent
```

### 10. Documentation

**Provide comprehensive API documentation**:

```yaml
# Good: OpenAPI/Swagger specification
openapi: 3.0.0
info:
  title: User API
  version: 1.0.0
  description: API for managing users

paths:
  /users:
    get:
      summary: List all users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'

    post:
      summary: Create a new user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: User created successfully

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
        email:
          type: string
          format: email

  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

## GraphQL Best Practices

```graphql
# Good: Type definitions
type User {
  id: ID!
  name: String!
  email: String!
  posts(first: Int, after: String): PostConnection!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  createdAt: DateTime!
}

type PostConnection {
  edges: [PostEdge!]!
  pageInfo: PageInfo!
}

# Good: Queries with arguments
type Query {
  user(id: ID!): User
  users(
    first: Int = 10
    after: String
    filter: UserFilter
    sort: UserSort
  ): UserConnection!
}

# Good: Mutations
type Mutation {
  createUser(input: CreateUserInput!): CreateUserPayload!
  updateUser(id: ID!, input: UpdateUserInput!): UpdateUserPayload!
  deleteUser(id: ID!): DeleteUserPayload!
}

# Good: Input types
input CreateUserInput {
  name: String!
  email: String!
  password: String!
}

# Good: Payload types
type CreateUserPayload {
  user: User
  errors: [Error!]
}
```

## Key Points

- **Resource-oriented URLs** - Use nouns, not verbs
- **Proper HTTP methods** - GET, POST, PUT, PATCH, DELETE
- **Correct status codes** - Meaningful and consistent
- **Consistent response format** - Predictable structure
- **Version from day one** - Plan for evolution
- **Secure authentication** - Bearer tokens, OAuth 2.0
- **Comprehensive errors** - Helpful error messages
- **Rate limiting** - Protect your API
- **Idempotency** - Safe retry mechanisms
- **Pagination** - Handle large result sets
- **Documentation** - OpenAPI/Swagger specs
- **HATEOAS** - Include relevant links in responses

## When to Apply

Apply these practices to:
- RESTful APIs
- GraphQL APIs
- gRPC services
- Webhook designs
- Microservice communication
- Public and internal APIs
