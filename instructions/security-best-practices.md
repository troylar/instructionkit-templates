# Security Best Practices

## Purpose
Guide AI assistants to write secure code and implement security controls. Apply to authentication, authorization, data protection, and vulnerability prevention.

## Core Principles

### 1. Authentication

**Implement secure authentication mechanisms**:

```python
# Good: Password hashing with bcrypt
import bcrypt

def hash_password(password: str) -> str:
    """Hash password with bcrypt and random salt."""
    # Generate salt and hash password
    salt = bcrypt.gensalt(rounds=12)  # Cost factor of 12
    hashed = bcrypt.hashpw(password.encode('utf-8'), salt)
    return hashed.decode('utf-8')

def verify_password(password: str, hashed: str) -> bool:
    """Verify password against hash."""
    return bcrypt.checkpw(
        password.encode('utf-8'),
        hashed.encode('utf-8')
    )

# Good: JWT tokens with expiration
import jwt
from datetime import datetime, timedelta

def create_access_token(user_id: str, secret: str) -> str:
    """Create JWT token with 1-hour expiration."""
    payload = {
        'user_id': user_id,
        'exp': datetime.utcnow() + timedelta(hours=1),
        'iat': datetime.utcnow(),
        'type': 'access'
    }
    return jwt.encode(payload, secret, algorithm='HS256')

def verify_token(token: str, secret: str) -> dict:
    """Verify and decode JWT token."""
    try:
        payload = jwt.decode(token, secret, algorithms=['HS256'])
        return payload
    except jwt.ExpiredSignatureError:
        raise AuthenticationError('Token has expired')
    except jwt.InvalidTokenError:
        raise AuthenticationError('Invalid token')
```

```python
# Bad: Plain text passwords
def check_password(password: str, stored_password: str) -> bool:
    return password == stored_password  # Never do this!

# Bad: Weak hashing
import hashlib
password_hash = hashlib.md5(password.encode()).hexdigest()  # Too weak!
```

### 2. Authorization

**Implement proper access controls**:

```python
# Good: Role-based access control (RBAC)
from enum import Enum
from functools import wraps

class Role(Enum):
    USER = "user"
    ADMIN = "admin"
    MODERATOR = "moderator"

class Permission(Enum):
    READ_POST = "read:post"
    CREATE_POST = "create:post"
    DELETE_POST = "delete:post"
    MANAGE_USERS = "manage:users"

ROLE_PERMISSIONS = {
    Role.USER: [Permission.READ_POST, Permission.CREATE_POST],
    Role.MODERATOR: [Permission.READ_POST, Permission.CREATE_POST, Permission.DELETE_POST],
    Role.ADMIN: [p for p in Permission],  # All permissions
}

def require_permission(permission: Permission):
    """Decorator to check user permission."""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            user = get_current_user()
            if not user:
                raise AuthenticationError("Not authenticated")

            user_permissions = ROLE_PERMISSIONS.get(user.role, [])
            if permission not in user_permissions:
                raise AuthorizationError(f"Missing permission: {permission.value}")

            return func(*args, **kwargs)
        return wrapper
    return decorator

@require_permission(Permission.DELETE_POST)
def delete_post(post_id: str) -> None:
    """Delete a post (requires delete:post permission)."""
    pass

# Good: Resource-based access control
def can_edit_post(user: User, post: Post) -> bool:
    """Check if user can edit a specific post."""
    # Owner can edit their own posts
    if post.author_id == user.id:
        return True

    # Admins can edit any post
    if user.role == Role.ADMIN:
        return True

    return False
```

### 3. Input Validation

**Validate and sanitize all inputs**:

```python
# Good: Comprehensive input validation
from pydantic import BaseModel, EmailStr, Field, validator
import re

class CreateUserInput(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    email: EmailStr
    password: str = Field(..., min_length=8, max_length=128)
    age: int = Field(..., ge=0, le=150)

    @validator('name')
    def validate_name(cls, v: str) -> str:
        # Remove leading/trailing whitespace
        v = v.strip()

        # Check for valid characters (letters, spaces, hyphens)
        if not re.match(r'^[a-zA-Z\s-]+$', v):
            raise ValueError('Name contains invalid characters')

        return v

    @validator('password')
    def validate_password(cls, v: str) -> str:
        # Check password complexity
        if not re.search(r'[A-Z]', v):
            raise ValueError('Password must contain uppercase letter')
        if not re.search(r'[a-z]', v):
            raise ValueError('Password must contain lowercase letter')
        if not re.search(r'\d', v):
            raise ValueError('Password must contain digit')
        if not re.search(r'[!@#$%^&*]', v):
            raise ValueError('Password must contain special character')

        return v

# Good: SQL injection prevention with parameterized queries
def get_user_by_email(email: str) -> Optional[User]:
    """Get user by email - safe from SQL injection."""
    # Good: Parameterized query
    query = "SELECT * FROM users WHERE email = %s"
    result = db.execute(query, (email,))
    return result.fetchone()
```

```python
# Bad: String concatenation in SQL queries
def get_user_by_email_bad(email: str):
    # NEVER DO THIS! Vulnerable to SQL injection
    query = f"SELECT * FROM users WHERE email = '{email}'"
    return db.execute(query)
```

```typescript
// Good: XSS prevention in TypeScript/React
import DOMPurify from 'dompurify';

function DisplayUserInput({ userContent }: { userContent: string }) {
  // Sanitize HTML to prevent XSS
  const sanitized = DOMPurify.sanitize(userContent);

  return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
}

// Good: Use React's default escaping
function SafeDisplay({ text }: { text: string }) {
  // React automatically escapes this - no XSS risk
  return <div>{text}</div>;
}
```

### 4. Secrets Management

**Never hardcode secrets**:

```python
# Good: Use environment variables
import os
from typing import Optional

def get_secret(key: str, required: bool = True) -> Optional[str]:
    """Get secret from environment with validation."""
    value = os.getenv(key)

    if required and not value:
        raise ValueError(f"Required secret {key} not found")

    return value

# Configuration
DATABASE_URL = get_secret('DATABASE_URL')
JWT_SECRET = get_secret('JWT_SECRET')
API_KEY = get_secret('API_KEY')

# Good: Use secrets management service
import boto3
from botocore.exceptions import ClientError

def get_secret_from_aws(secret_name: str) -> str:
    """Retrieve secret from AWS Secrets Manager."""
    client = boto3.client('secretsmanager')

    try:
        response = client.get_secret_value(SecretId=secret_name)
        return response['SecretString']
    except ClientError as e:
        raise ValueError(f"Failed to retrieve secret: {e}")
```

```python
# Bad: Hardcoded secrets
DATABASE_URL = "postgresql://user:password@localhost/db"  # Never do this!
API_KEY = "sk-1234567890abcdef"  # Never commit secrets!
JWT_SECRET = "my-secret-key"  # Never hardcode!
```

```bash
# Good: .env file (add to .gitignore!)
DATABASE_URL=postgresql://user:password@localhost/db
JWT_SECRET=your-secret-key-here
API_KEY=your-api-key-here

# Good: .env.example (commit this)
DATABASE_URL=postgresql://user:password@localhost/dbname
JWT_SECRET=generate-random-secret-here
API_KEY=your-api-key-here
```

### 5. HTTPS and TLS

**Enforce encrypted communication**:

```python
# Good: Force HTTPS in production
from flask import Flask, request, redirect

app = Flask(__name__)

@app.before_request
def force_https():
    """Redirect HTTP to HTTPS in production."""
    if not request.is_secure and app.config.get('ENV') == 'production':
        url = request.url.replace('http://', 'https://', 1)
        return redirect(url, code=301)

# Good: Set security headers
@app.after_request
def set_security_headers(response):
    """Set security headers on all responses."""
    response.headers['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains'
    response.headers['X-Content-Type-Options'] = 'nosniff'
    response.headers['X-Frame-Options'] = 'DENY'
    response.headers['X-XSS-Protection'] = '1; mode=block'
    response.headers['Content-Security-Policy'] = "default-src 'self'"
    return response
```

### 6. Rate Limiting

**Prevent abuse with rate limiting**:

```python
# Good: Rate limiting implementation
from datetime import datetime, timedelta
from collections import defaultdict

class RateLimiter:
    """Simple in-memory rate limiter."""

    def __init__(self, max_requests: int, window_seconds: int):
        self.max_requests = max_requests
        self.window = timedelta(seconds=window_seconds)
        self.requests = defaultdict(list)

    def is_allowed(self, identifier: str) -> bool:
        """Check if request is allowed for identifier."""
        now = datetime.utcnow()
        cutoff = now - self.window

        # Remove old requests
        self.requests[identifier] = [
            ts for ts in self.requests[identifier]
            if ts > cutoff
        ]

        # Check if under limit
        if len(self.requests[identifier]) >= self.max_requests:
            return False

        # Add current request
        self.requests[identifier].append(now)
        return True

# Usage
login_limiter = RateLimiter(max_requests=5, window_seconds=300)  # 5 per 5 minutes

@app.route('/login', methods=['POST'])
def login():
    ip = request.remote_addr

    if not login_limiter.is_allowed(ip):
        return {'error': 'Too many login attempts'}, 429

    # Process login...
```

### 7. CORS Configuration

**Configure CORS securely**:

```python
# Good: Restrictive CORS configuration
from flask_cors import CORS

# Allow specific origins
CORS(app, origins=[
    'https://example.com',
    'https://app.example.com'
])

# Good: With credentials
CORS(app,
    origins=['https://example.com'],
    supports_credentials=True,
    allow_headers=['Content-Type', 'Authorization'],
    methods=['GET', 'POST', 'PUT', 'DELETE']
)
```

```python
# Bad: Overly permissive CORS
CORS(app, origins='*')  # Allows any origin - security risk!
```

### 8. Data Encryption

**Encrypt sensitive data**:

```python
# Good: Encrypt sensitive data at rest
from cryptography.fernet import Fernet
import base64

class DataEncryption:
    """Encrypt and decrypt sensitive data."""

    def __init__(self, key: bytes):
        self.cipher = Fernet(key)

    def encrypt(self, data: str) -> str:
        """Encrypt string data."""
        encrypted = self.cipher.encrypt(data.encode('utf-8'))
        return base64.urlsafe_b64encode(encrypted).decode('utf-8')

    def decrypt(self, encrypted_data: str) -> str:
        """Decrypt string data."""
        decoded = base64.urlsafe_b64decode(encrypted_data)
        decrypted = self.cipher.decrypt(decoded)
        return decrypted.decode('utf-8')

# Generate key once and store securely
# key = Fernet.generate_key()

# Usage
encryption_key = get_secret('ENCRYPTION_KEY').encode()
encryptor = DataEncryption(encryption_key)

# Encrypt before storing
encrypted_ssn = encryptor.encrypt(user.ssn)
db.save(user_id=user.id, ssn=encrypted_ssn)

# Decrypt when needed
decrypted_ssn = encryptor.decrypt(encrypted_ssn)
```

### 9. Logging and Monitoring

**Log security events without exposing sensitive data**:

```python
# Good: Security logging
import logging

logger = logging.getLogger(__name__)

def login_user(email: str, password: str) -> User:
    """Login user with security logging."""
    try:
        user = authenticate(email, password)

        # Good: Log successful login
        logger.info(
            "User login successful",
            extra={
                'user_id': user.id,
                'email': email,
                'ip': request.remote_addr,
                'user_agent': request.headers.get('User-Agent')
            }
        )
        return user

    except AuthenticationError as e:
        # Good: Log failed login attempt
        logger.warning(
            "Failed login attempt",
            extra={
                'email': email,
                'ip': request.remote_addr,
                'reason': str(e)
            }
        )
        raise
```

```python
# Bad: Logging sensitive data
logger.info(f"Login attempt with password: {password}")  # Never log passwords!
logger.info(f"Credit card: {credit_card}")  # Never log sensitive data!
```

### 10. Dependency Security

**Keep dependencies secure and updated**:

```bash
# Good: Regular security audits
npm audit
npm audit fix

# Python
pip-audit
safety check

# Good: Use lock files
package-lock.json  # Node.js
Pipfile.lock       # Python
Cargo.lock         # Rust

# Good: Automated dependency updates
# Use Dependabot, Renovate, or similar
```

```yaml
# Good: GitHub Actions security scan
name: Security Scan

on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Run security scan
        run: |
          npm install
          npm audit

      - name: Check for vulnerabilities
        run: |
          npx snyk test
```

## OWASP Top 10 Prevention

```python
# 1. Injection - Use parameterized queries
query = "SELECT * FROM users WHERE id = %s"
db.execute(query, (user_id,))

# 2. Broken Authentication - Use secure password hashing
hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt(12))

# 3. Sensitive Data Exposure - Encrypt sensitive data
encrypted = encryptor.encrypt(sensitive_data)

# 4. XML External Entities - Disable external entities
parser = etree.XMLParser(resolve_entities=False)

# 5. Broken Access Control - Check permissions
if not can_access_resource(user, resource):
    raise AuthorizationError()

# 6. Security Misconfiguration - Use secure defaults
app.config['SESSION_COOKIE_SECURE'] = True
app.config['SESSION_COOKIE_HTTPONLY'] = True
app.config['SESSION_COOKIE_SAMESITE'] = 'Strict'

# 7. XSS - Sanitize output
sanitized = bleach.clean(user_input)

# 8. Insecure Deserialization - Validate data
data = json.loads(payload)  # Use safe parsers

# 9. Using Components with Known Vulnerabilities - Update regularly
# Run: npm audit, pip-audit regularly

# 10. Insufficient Logging - Log security events
logger.warning("Unauthorized access attempt", extra={'user_id': user_id})
```

## Security Checklist

```markdown
# Security Implementation Checklist

## Authentication
- [ ] Passwords hashed with bcrypt (cost factor >= 12)
- [ ] JWT tokens with expiration (<= 1 hour for access tokens)
- [ ] Refresh tokens implemented with rotation
- [ ] Multi-factor authentication available for sensitive operations
- [ ] Account lockout after failed login attempts

## Authorization
- [ ] Role-based access control implemented
- [ ] Resource-level permissions checked
- [ ] Principle of least privilege applied
- [ ] Authorization checked on every request

## Input Validation
- [ ] All inputs validated against schema
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (output encoding)
- [ ] File upload restrictions (type, size)
- [ ] Path traversal prevention

## Data Protection
- [ ] Sensitive data encrypted at rest
- [ ] All communication over HTTPS/TLS
- [ ] Secrets in environment variables or secret manager
- [ ] No secrets in code or version control
- [ ] PII handling complies with regulations

## API Security
- [ ] Rate limiting implemented
- [ ] CORS configured restrictively
- [ ] Security headers set
- [ ] API authentication required
- [ ] Input size limits enforced

## Monitoring
- [ ] Security events logged
- [ ] Failed authentication tracked
- [ ] Sensitive operations audited
- [ ] No sensitive data in logs
- [ ] Alerts configured for suspicious activity

## Dependencies
- [ ] Dependencies regularly updated
- [ ] Security advisories monitored
- [ ] Automated vulnerability scanning
- [ ] Lock files committed
```

## Key Points

- **Never trust user input** - Validate and sanitize everything
- **Hash passwords** - Use bcrypt with adequate cost factor
- **Parameterized queries** - Prevent SQL injection
- **HTTPS everywhere** - Encrypt all communication
- **Principle of least privilege** - Minimal necessary permissions
- **Defense in depth** - Multiple security layers
- **Secure by default** - Safe defaults in configuration
- **Keep dependencies updated** - Regular security audits
- **Log security events** - But not sensitive data
- **Encrypt sensitive data** - At rest and in transit

## When to Apply

Apply these practices to:
- All web applications
- API services
- Authentication systems
- Data storage and handling
- Third-party integrations
- Public-facing services
- Internal tools and admin panels
