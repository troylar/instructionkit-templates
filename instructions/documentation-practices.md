# Documentation Practices

## Purpose
Guide AI assistants to write clear, comprehensive documentation for code, APIs, and projects. Apply to README files, code comments, API docs, and technical guides.

## Core Principles

### 1. README Files

**Create comprehensive README files**:

```markdown
# Good: Complete README structure

# Project Name

Brief one-line description of what the project does.

[![Build Status](https://img.shields.io/github/workflow/status/user/repo/CI)](link)
[![Coverage](https://img.shields.io/codecov/c/github/user/repo)](link)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Overview

Detailed description of the project, what problem it solves, and why it exists.
Include key features and benefits.

## Features

- User authentication with JWT
- RESTful API with comprehensive documentation
- Real-time updates via WebSockets
- Comprehensive test coverage (>85%)
- Docker support for easy deployment

## Quick Start

\`\`\`bash
# Clone the repository
git clone https://github.com/user/repo.git
cd repo

# Install dependencies
npm install

# Set up environment
cp .env.example .env
# Edit .env with your configuration

# Run migrations
npm run migrate

# Start development server
npm run dev
\`\`\`

Visit `http://localhost:3000` to see the application.

## Installation

### Prerequisites

- Node.js >= 18.0.0
- PostgreSQL >= 14.0
- Redis >= 6.0 (optional, for caching)

### Using Docker

\`\`\`bash
docker-compose up -d
\`\`\`

### Manual Installation

Detailed step-by-step instructions...

## Configuration

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `DATABASE_URL` | PostgreSQL connection string | - | Yes |
| `JWT_SECRET` | Secret for JWT signing | - | Yes |
| `PORT` | Server port | 3000 | No |
| `REDIS_URL` | Redis connection string | - | No |

## Usage

### Basic Example

\`\`\`javascript
import { createUser } from './user-service';

const user = await createUser({
  name: 'Alice',
  email: 'alice@example.com',
});
\`\`\`

### Advanced Usage

More complex examples...

## API Documentation

See [API.md](docs/API.md) for complete API documentation.

Quick reference:

- `POST /api/auth/login` - User login
- `GET /api/users/:id` - Get user by ID
- `POST /api/posts` - Create new post

## Development

### Running Tests

\`\`\`bash
npm run test          # Run all tests
npm run test:unit     # Run unit tests
npm run test:integration  # Run integration tests
npm run test:coverage # Generate coverage report
\`\`\`

### Code Style

This project uses Prettier and ESLint. Run:

\`\`\`bash
npm run lint    # Check for issues
npm run format  # Format code
\`\`\`

### Project Structure

\`\`\`
src/
├── api/          # API endpoints
├── models/       # Data models
├── services/     # Business logic
├── utils/        # Utility functions
└── config/       # Configuration
\`\`\`

## Deployment

### Production Build

\`\`\`bash
npm run build
npm start
\`\`\`

### Docker Deployment

\`\`\`bash
docker build -t myapp .
docker run -p 3000:3000 myapp
\`\`\`

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## Support

- Documentation: https://docs.example.com
- Issues: https://github.com/user/repo/issues
- Discussions: https://github.com/user/repo/discussions
- Email: support@example.com

## Acknowledgments

- [Library Name](link) - Used for X
- [Contributor Name](link) - For Y contribution
```

### 2. Code Comments

**Write meaningful comments**:

```python
# Good: Explain WHY, not WHAT
def calculate_risk_score(user: User, transaction: Transaction) -> float:
    """
    Calculate risk score for fraud detection.

    Uses a weighted algorithm combining multiple factors:
    - Transaction amount relative to user history (40%)
    - Geographic location anomalies (30%)
    - Time-based patterns (20%)
    - Device fingerprint (10%)

    Args:
        user: User making the transaction
        transaction: Transaction details

    Returns:
        Risk score between 0.0 (safe) and 1.0 (high risk)

    Raises:
        ValueError: If transaction amount is negative
    """
    # Weight by 0.4 because amount deviation is strongest fraud indicator
    amount_score = calculate_amount_anomaly(user, transaction) * 0.4

    # Geographic check weighted lower due to VPN usage
    location_score = check_location_anomaly(user, transaction) * 0.3

    return amount_score + location_score

# Good: Document complex logic
# We use exponential backoff here because linear backoff caused
# thundering herd problems in production (incident #1234)
retry_delay = base_delay * (2 ** attempt_number)

# Good: Mark TODOs with context
# TODO(alice): Optimize this query - currently causes N+1 problem
# See issue #456 for details
users = [get_user(id) for id in user_ids]

# Good: Warn about important constraints
# IMPORTANT: Must be called within a transaction to prevent race conditions
def decrement_inventory(product_id: str, quantity: int) -> None:
    pass
```

```python
# Bad: State the obvious
# Set x to 5
x = 5

# Loop through users
for user in users:
    # Print the user name
    print(user.name)
```

```typescript
// Good: JSDoc for TypeScript
/**
 * Fetches user data from the API with retry logic.
 *
 * @param userId - The unique identifier of the user
 * @param options - Optional configuration for the request
 * @param options.retries - Maximum number of retry attempts (default: 3)
 * @param options.timeout - Request timeout in milliseconds (default: 5000)
 * @returns Promise resolving to user data
 * @throws {NotFoundError} When user doesn't exist
 * @throws {NetworkError} When network request fails after retries
 *
 * @example
 * ```ts
 * const user = await fetchUser('123', { retries: 5 });
 * console.log(user.name);
 * ```
 */
async function fetchUser(
  userId: string,
  options?: { retries?: number; timeout?: number }
): Promise<User> {
  // Implementation
}
```

### 3. API Documentation

**Document APIs comprehensively**:

```markdown
# Good: API endpoint documentation

## POST /api/users

Create a new user account.

### Authentication

Requires admin authentication.

### Request

**Headers:**
- `Content-Type: application/json`
- `Authorization: Bearer {token}`

**Body:**
\`\`\`json
{
  "name": "Alice Smith",
  "email": "alice@example.com",
  "role": "user"
}
\`\`\`

**Fields:**
- `name` (string, required): Full name, 1-100 characters
- `email` (string, required): Valid email address
- `role` (string, optional): User role, one of: "user", "admin". Default: "user"

### Response

**Success (201 Created):**
\`\`\`json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Alice Smith",
    "email": "alice@example.com",
    "role": "user",
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
\`\`\`

**Error Responses:**

**400 Bad Request** - Invalid input data
\`\`\`json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid user data",
    "details": [
      {
        "field": "email",
        "message": "Email format is invalid"
      }
    ]
  }
}
\`\`\`

**409 Conflict** - Email already exists
\`\`\`json
{
  "error": {
    "code": "EMAIL_EXISTS",
    "message": "User with this email already exists"
  }
}
\`\`\`

### Example

\`\`\`bash
curl -X POST https://api.example.com/api/users \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "name": "Alice Smith",
    "email": "alice@example.com"
  }'
\`\`\`

### Rate Limits

- 20 requests per hour per API key
- Headers included in response:
  - `X-RateLimit-Limit: 20`
  - `X-RateLimit-Remaining: 19`
  - `X-RateLimit-Reset: 1642251600`
```

### 4. Architecture Documentation

**Document system architecture**:

```markdown
# Good: Architecture documentation

## System Architecture

### High-Level Overview

\`\`\`
┌─────────┐      ┌─────────┐      ┌──────────┐
│ Client  │─────▶│  API    │─────▶│ Database │
│ (React) │      │ (Node)  │      │ (Postgres)│
└─────────┘      └─────────┘      └──────────┘
                      │
                      ▼
                 ┌─────────┐
                 │  Redis  │
                 │ (Cache) │
                 └─────────┘
\`\`\`

### Components

#### API Server
- **Technology**: Node.js with Express
- **Responsibility**: Handle HTTP requests, business logic, authentication
- **Scaling**: Horizontally scalable, stateless
- **Port**: 3000

#### Database
- **Technology**: PostgreSQL 14
- **Responsibility**: Persistent data storage
- **Scaling**: Read replicas for read-heavy workloads
- **Connection Pool**: Max 20 connections

#### Cache
- **Technology**: Redis 6
- **Responsibility**: Session storage, rate limiting, caching
- **TTL**: 1 hour for session data, 5 minutes for API responses

### Data Flow

1. Client sends request to API server
2. API validates JWT token
3. Check Redis cache for data
4. If cache miss, query PostgreSQL
5. Store result in Redis (5-minute TTL)
6. Return response to client

### Security

- All communication over HTTPS
- JWT tokens with 1-hour expiration
- Rate limiting: 100 requests/hour per user
- SQL injection prevention via parameterized queries
- XSS protection via sanitization
```

### 5. Inline Documentation

**Use doc comments for functions and classes**:

```python
# Good: Comprehensive docstring
class UserRepository:
    """
    Repository for user data access operations.

    This class provides an abstraction layer over the database for user-related
    operations. All methods use connection pooling and prepared statements to
    prevent SQL injection.

    Attributes:
        db: Database connection pool
        cache: Redis client for caching

    Example:
        >>> repo = UserRepository(db_pool, redis_client)
        >>> user = await repo.get_by_id("123")
        >>> print(user.name)
        'Alice'
    """

    def __init__(self, db: DatabasePool, cache: Redis) -> None:
        """
        Initialize the repository.

        Args:
            db: Database connection pool
            cache: Redis client for caching
        """
        self.db = db
        self.cache = cache

    async def get_by_id(self, user_id: str) -> Optional[User]:
        """
        Retrieve a user by their unique identifier.

        This method first checks the cache, then falls back to the database
        if not found. Results are cached for 5 minutes.

        Args:
            user_id: The unique identifier of the user

        Returns:
            User object if found, None otherwise

        Raises:
            DatabaseError: If database query fails
            ValidationError: If user_id format is invalid

        Example:
            >>> user = await repo.get_by_id("550e8400-e29b-41d4-a716-446655440000")
            >>> if user:
            ...     print(f"Found user: {user.name}")
        """
        pass
```

### 6. CHANGELOG

**Maintain a detailed changelog**:

```markdown
# Good: CHANGELOG.md

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- User profile picture upload functionality

### Changed
- Improved error messages for validation failures

## [1.2.0] - 2024-01-15

### Added
- JWT-based authentication system
- Password reset via email
- Rate limiting on authentication endpoints
- User role management (admin, user, guest)

### Changed
- Updated Node.js to version 18
- Migrated from Express to Fastify for better performance
- Improved API response times by 40% with Redis caching

### Fixed
- Memory leak in WebSocket connections
- Race condition in user registration
- Incorrect timezone handling in timestamps

### Security
- Fixed SQL injection vulnerability in search endpoint (CVE-2024-1234)
- Updated all dependencies to latest secure versions

### Deprecated
- `POST /api/v1/login` endpoint (use `/api/v2/auth/login` instead)

## [1.1.0] - 2024-01-01

### Added
- GraphQL API support
- Comprehensive API documentation with Swagger

### Fixed
- 404 error on user profile page

## [1.0.0] - 2023-12-15

### Added
- Initial release
- User authentication
- CRUD operations for users and posts
- REST API with versioning
```

### 7. Decision Records

**Document important decisions**:

```markdown
# Good: Architecture Decision Record (ADR)

# ADR-001: Use PostgreSQL for Primary Database

## Status
Accepted

## Context
We need to choose a database for our application that will store user data,
posts, and relationships. Requirements:
- ACID compliance for financial transactions
- Support for complex queries and joins
- Mature ecosystem with good tooling
- Horizontal scalability
- Cost-effective at our scale (< 100k users initially)

## Decision
We will use PostgreSQL as our primary database.

## Consequences

### Positive
- Strong ACID guarantees for transaction integrity
- Excellent support for complex queries with JSON fields
- Mature ecosystem with great tools (pgAdmin, Postico)
- Free and open source
- Good documentation and community support
- Read replicas available for scaling reads

### Negative
- Vertical scaling limits (though sufficient for our needs)
- More complex to operate than managed services like Firebase
- Requires database expertise on the team

### Alternatives Considered
- **MySQL**: Less feature-rich JSON support, weaker for complex queries
- **MongoDB**: No ACID guarantees, not suitable for financial data
- **DynamoDB**: Vendor lock-in, limited query capabilities

## References
- [PostgreSQL vs MySQL Comparison](link)
- Team discussion in issue #123
```

## Documentation Checklist

```markdown
# Good: Documentation checklist for new features

## Feature Documentation Checklist

- [ ] README updated with new feature description
- [ ] API documentation generated/updated
- [ ] Code comments added for complex logic
- [ ] Architecture diagram updated if applicable
- [ ] ADR created for major technical decisions
- [ ] CHANGELOG.md updated
- [ ] Migration guide written (if breaking changes)
- [ ] Example code/usage provided
- [ ] Error scenarios documented
- [ ] Configuration options documented
- [ ] Performance characteristics noted
- [ ] Security considerations documented
- [ ] Monitoring and troubleshooting guide added
```

## Key Points

- **README first** - Start with comprehensive README
- **Explain WHY** - Comments should explain reasoning, not what
- **API documentation** - Complete with examples and errors
- **Keep updated** - Documentation should match code
- **Architecture docs** - Explain system design and data flow
- **CHANGELOG** - Track all notable changes
- **Decision records** - Document important choices
- **Examples** - Provide working code examples
- **Diagrams** - Visual aids for complex systems
- **User-focused** - Write for your audience
- **Searchable** - Use clear headings and structure

## When to Apply

Apply these practices to:
- All new projects
- Feature additions
- API changes
- Architecture decisions
- Library/package releases
- Team onboarding materials
- Public-facing documentation
