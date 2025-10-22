# Testing Practices

## Purpose
Guide AI assistants to write comprehensive, maintainable tests across all levels of the testing pyramid. Apply to unit, integration, end-to-end, and performance testing.

## Core Principles

### 1. Testing Pyramid

**Follow the testing pyramid strategy**:

```
         /\
        /  \  E2E Tests (Few)
       /____\
      /      \
     / Integ. \ Integration Tests (Some)
    /__________\
   /            \
  /    Unit      \ Unit Tests (Many)
 /________________\

# Good: Appropriate distribution
- Unit Tests: 70% (Fast, isolated, many)
- Integration Tests: 20% (Medium speed, component interaction)
- E2E Tests: 10% (Slow, full system, critical paths)
```

### 2. Unit Testing

**Test individual functions and methods in isolation**:

```python
# Good: Unit test with clear AAA pattern (Arrange, Act, Assert)
def test_calculate_discount():
    # Arrange
    price = 100.0
    discount_percent = 20

    # Act
    result = calculate_discount(price, discount_percent)

    # Assert
    assert result == 80.0

# Good: Test edge cases
def test_calculate_discount_edge_cases():
    assert calculate_discount(100, 0) == 100.0
    assert calculate_discount(100, 100) == 0.0
    assert calculate_discount(0, 50) == 0.0

# Good: Test error conditions
def test_calculate_discount_invalid_input():
    with pytest.raises(ValueError):
        calculate_discount(-100, 20)

    with pytest.raises(ValueError):
        calculate_discount(100, -20)

# Good: Use test fixtures for setup
@pytest.fixture
def user():
    return User(id="123", name="Alice", email="alice@example.com")

def test_user_validation(user):
    assert user.is_valid() == True

# Good: Parameterized tests for multiple cases
@pytest.mark.parametrize("price,discount,expected", [
    (100, 10, 90),
    (100, 20, 80),
    (50, 50, 25),
    (200, 15, 170),
])
def test_calculate_discount_parameterized(price, discount, expected):
    assert calculate_discount(price, discount) == expected
```

```javascript
// Good: Unit test in JavaScript
describe('calculateDiscount', () => {
  it('should calculate discount correctly', () => {
    const result = calculateDiscount(100, 20);
    expect(result).toBe(80);
  });

  it('should handle edge cases', () => {
    expect(calculateDiscount(100, 0)).toBe(100);
    expect(calculateDiscount(100, 100)).toBe(0);
  });

  it('should throw error for invalid input', () => {
    expect(() => calculateDiscount(-100, 20)).toThrow();
  });
});
```

### 3. Mocking and Stubbing

**Isolate code under test**:

```python
# Good: Mock external dependencies
from unittest.mock import Mock, patch

def test_fetch_user_data():
    # Arrange
    mock_db = Mock()
    mock_db.get_user.return_value = User(id="123", name="Alice")

    service = UserService(db=mock_db)

    # Act
    user = service.fetch_user("123")

    # Assert
    assert user.name == "Alice"
    mock_db.get_user.assert_called_once_with("123")

# Good: Patch external services
@patch('requests.get')
def test_fetch_api_data(mock_get):
    # Arrange
    mock_response = Mock()
    mock_response.json.return_value = {"name": "Alice"}
    mock_response.status_code = 200
    mock_get.return_value = mock_response

    # Act
    result = fetch_user_from_api("123")

    # Assert
    assert result["name"] == "Alice"
    mock_get.assert_called_once_with("https://api.example.com/users/123")

# Good: Spy on method calls
def test_user_service_logs_errors():
    mock_logger = Mock()
    service = UserService(logger=mock_logger)

    service.process_invalid_user()

    mock_logger.error.assert_called()
```

```typescript
// Good: Mocking in TypeScript with Vitest
import { vi } from 'vitest';

describe('UserService', () => {
  it('should fetch user from repository', async () => {
    const mockRepo = {
      getById: vi.fn().mockResolvedValue({ id: '123', name: 'Alice' }),
    };

    const service = new UserService(mockRepo);
    const user = await service.getUser('123');

    expect(user.name).toBe('Alice');
    expect(mockRepo.getById).toHaveBeenCalledWith('123');
  });
});
```

### 4. Integration Testing

**Test component interactions**:

```python
# Good: Integration test with real database (test database)
def test_user_repository_integration(test_db):
    # Arrange
    repo = UserRepository(test_db)
    user = User(id="123", name="Alice", email="alice@example.com")

    # Act
    repo.save(user)
    retrieved = repo.get_by_id("123")

    # Assert
    assert retrieved.name == "Alice"
    assert retrieved.email == "alice@example.com"

# Good: API integration test
def test_create_user_endpoint(client):
    # Arrange
    payload = {
        "name": "Alice",
        "email": "alice@example.com"
    }

    # Act
    response = client.post("/api/users", json=payload)

    # Assert
    assert response.status_code == 201
    assert response.json()["name"] == "Alice"

    # Verify in database
    user = db.get_user(response.json()["id"])
    assert user is not None
```

```javascript
// Good: Integration test with supertest
import request from 'supertest';
import { app } from '../src/app';

describe('POST /api/users', () => {
  it('should create a new user', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({ name: 'Alice', email: 'alice@example.com' })
      .expect(201);

    expect(response.body.name).toBe('Alice');

    // Verify in database
    const user = await db.users.findById(response.body.id);
    expect(user).toBeDefined();
  });
});
```

### 5. End-to-End Testing

**Test complete user flows**:

```javascript
// Good: E2E test with Playwright
import { test, expect } from '@playwright/test';

test('user can sign up and create a post', async ({ page }) => {
  // Navigate to signup
  await page.goto('https://app.example.com/signup');

  // Fill signup form
  await page.fill('[name="name"]', 'Alice');
  await page.fill('[name="email"]', 'alice@example.com');
  await page.fill('[name="password"]', 'SecurePassword123!');
  await page.click('button[type="submit"]');

  // Verify redirect to dashboard
  await expect(page).toHaveURL(/.*dashboard/);
  await expect(page.locator('h1')).toContainText('Welcome, Alice');

  // Create a post
  await page.click('text=New Post');
  await page.fill('[name="title"]', 'My First Post');
  await page.fill('[name="content"]', 'Hello, world!');
  await page.click('button:has-text("Publish")');

  // Verify post created
  await expect(page.locator('.post-title')).toContainText('My First Post');
});

// Good: Test error handling
test('shows error for invalid email', async ({ page }) => {
  await page.goto('https://app.example.com/signup');
  await page.fill('[name="email"]', 'invalid-email');
  await page.click('button[type="submit"]');

  await expect(page.locator('.error')).toContainText('Invalid email format');
});
```

### 6. Test Organization

**Structure tests clearly**:

```
# Good: Test directory structure
project/
├── src/
│   ├── user/
│   │   ├── user.py
│   │   ├── repository.py
│   │   └── service.py
├── tests/
│   ├── unit/
│   │   ├── user/
│   │   │   ├── test_user.py
│   │   │   ├── test_repository.py
│   │   │   └── test_service.py
│   ├── integration/
│   │   ├── test_user_api.py
│   │   └── test_database.py
│   ├── e2e/
│   │   ├── test_user_signup_flow.py
│   │   └── test_checkout_flow.py
│   ├── fixtures/
│   │   └── conftest.py
│   └── helpers/
│       └── test_helpers.py
```

### 7. Test Data Management

**Manage test data effectively**:

```python
# Good: Fixtures for reusable test data
@pytest.fixture
def sample_user():
    return {
        "id": "123",
        "name": "Alice",
        "email": "alice@example.com"
    }

# Good: Factory pattern for test data
class UserFactory:
    @staticmethod
    def create(name="Alice", email="alice@example.com", **kwargs):
        return User(
            id=kwargs.get("id", str(uuid.uuid4())),
            name=name,
            email=email,
            **kwargs
        )

def test_with_factory():
    user1 = UserFactory.create()
    user2 = UserFactory.create(name="Bob", email="bob@example.com")

# Good: Test database setup and teardown
@pytest.fixture
def test_db():
    # Setup
    db = create_test_database()
    db.migrate()

    yield db

    # Teardown
    db.drop_all()
    db.close()
```

### 8. Assertions

**Write clear, descriptive assertions**:

```python
# Good: Specific assertions with messages
assert user.age >= 18, f"User age {user.age} is below minimum"
assert len(results) == 5, f"Expected 5 results, got {len(results)}"

# Good: Custom assertion helpers
def assert_user_valid(user):
    assert user.id is not None, "User ID is required"
    assert user.email, "User email is required"
    assert "@" in user.email, f"Invalid email format: {user.email}"

# Good: Multiple assertions for complex objects
def test_user_creation():
    user = create_user("Alice", "alice@example.com")

    assert user.id is not None
    assert user.name == "Alice"
    assert user.email == "alice@example.com"
    assert user.created_at <= datetime.now()
    assert user.is_active == True
```

```javascript
// Good: Descriptive expectations
expect(user.age).toBeGreaterThanOrEqual(18);
expect(results).toHaveLength(5);

// Good: Object matching
expect(user).toMatchObject({
  name: 'Alice',
  email: 'alice@example.com',
});

// Good: Snapshot testing for complex outputs
expect(renderComponent()).toMatchSnapshot();
```

### 9. Test Coverage

**Aim for meaningful coverage**:

```bash
# Good: Run tests with coverage
pytest --cov=src --cov-report=html --cov-report=term

# Good: Coverage thresholds in config
# pytest.ini
[tool:pytest]
addopts = --cov=src --cov-fail-under=80

# Good: Focus on critical paths
# - Core business logic: 90%+ coverage
# - API endpoints: 85%+ coverage
# - Utility functions: 80%+ coverage
# - UI components: 70%+ coverage
```

### 10. Test Performance

**Keep tests fast and reliable**:

```python
# Good: Fast unit tests (< 10ms each)
def test_fast_calculation():
    result = calculate(10, 20)
    assert result == 30

# Good: Use in-memory database for faster tests
@pytest.fixture
def fast_db():
    return InMemoryDatabase()

# Good: Parallel test execution
# pytest -n auto  # Use all CPU cores

# Good: Skip slow tests by default
@pytest.mark.slow
def test_slow_operation():
    # This takes 5 seconds
    result = slow_operation()
    assert result

# Run with: pytest -m "not slow"
```

## Test-Driven Development (TDD)

```python
# Good: TDD Cycle (Red, Green, Refactor)

# 1. RED - Write failing test first
def test_user_validation():
    user = User(name="", email="invalid")
    assert user.is_valid() == False  # Test fails - method doesn't exist

# 2. GREEN - Write minimal code to pass
class User:
    def is_valid(self):
        return False  # Simplest implementation

# 3. REFACTOR - Improve implementation
class User:
    def is_valid(self):
        if not self.name or not self.email:
            return False
        if "@" not in self.email:
            return False
        return True
```

## Key Points

- **Test pyramid** - Many unit, some integration, few E2E
- **AAA pattern** - Arrange, Act, Assert
- **Mock external dependencies** - Isolate code under test
- **Test edge cases** - Empty inputs, boundaries, errors
- **Clear test names** - Describe what is being tested
- **Fast tests** - Unit tests should be < 10ms
- **Reliable tests** - No flaky tests, deterministic results
- **One assertion concept per test** - Test one thing at a time
- **Test behavior, not implementation** - Focus on outcomes
- **Meaningful coverage** - 80%+ coverage of critical code
- **Clean test code** - Tests are code too, keep them maintainable

## When to Apply

Apply these practices to:
- All new feature development
- Bug fixes (write test first to reproduce)
- API development
- Frontend components
- Database operations
- Business logic
- CI/CD pipelines
