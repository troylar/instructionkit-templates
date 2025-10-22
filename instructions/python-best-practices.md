# Python Best Practices

## Purpose
Guide AI assistants to write clean, modern, idiomatic Python code following industry best practices. Use this instruction for any Python development including scripts, web applications, data processing, and automation.

## Core Principles

### 1. Type Hints and Static Typing

**Always use type hints** for function signatures, class attributes, and complex variables.

```python
# Good: Clear types make code self-documenting
from typing import List, Dict, Optional, Union
from dataclasses import dataclass

def process_users(users: List[Dict[str, str]], max_count: Optional[int] = None) -> List[str]:
    """Process user data and return usernames."""
    return [user["name"] for user in users[:max_count]]

@dataclass
class User:
    id: int
    name: str
    email: str
    is_active: bool = True
```

```python
# Bad: No type information
def process_users(users, max_count=None):
    return [user["name"] for user in users[:max_count]]
```

### 2. Modern Python Features (3.8+)

Use modern Python syntax and features:

```python
# Good: Modern f-strings and walrus operator
if (user_count := len(users)) > 100:
    logger.warning(f"High user count: {user_count}")

# Good: Dataclasses instead of manual __init__
from dataclasses import dataclass, field

@dataclass
class Config:
    host: str
    port: int = 8000
    tags: list[str] = field(default_factory=list)

# Good: Type union with | operator (Python 3.10+)
def get_value() -> str | None:
    return None
```

### 3. Error Handling

Be specific with exceptions and always include context:

```python
# Good: Specific exceptions with context
class ValidationError(Exception):
    """Raised when data validation fails."""
    pass

def validate_email(email: str) -> str:
    if "@" not in email:
        raise ValidationError(f"Invalid email format: {email}")
    return email.lower()

# Good: Proper exception handling
try:
    result = risky_operation()
except FileNotFoundError as e:
    logger.error(f"Configuration file not found: {e}")
    raise
except ValueError as e:
    logger.warning(f"Invalid value encountered: {e}")
    return default_value
```

```python
# Bad: Bare except and generic exceptions
try:
    result = risky_operation()
except:
    pass  # Never do this!
```

### 4. Async/Await for I/O Operations

Use async/await for I/O-bound operations:

```python
# Good: Async for I/O operations
import asyncio
import aiohttp
from typing import List

async def fetch_url(session: aiohttp.ClientSession, url: str) -> str:
    async with session.get(url) as response:
        return await response.text()

async def fetch_all(urls: List[str]) -> List[str]:
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_url(session, url) for url in urls]
        return await asyncio.gather(*tasks)

# Run async code
results = asyncio.run(fetch_all(urls))
```

### 5. Context Managers

Always use context managers for resource management:

```python
# Good: Context managers ensure cleanup
from contextlib import contextmanager
from pathlib import Path

def read_config(file_path: Path) -> dict:
    with open(file_path) as f:
        return json.load(f)

@contextmanager
def temporary_setting(config: dict, key: str, value: Any):
    """Temporarily change a config setting."""
    old_value = config.get(key)
    config[key] = value
    try:
        yield config
    finally:
        config[key] = old_value
```

### 6. List Comprehensions and Generators

Use comprehensions and generators for efficiency:

```python
# Good: List comprehension for simple transforms
active_users = [user for user in users if user.is_active]

# Good: Generator for large datasets
def process_large_file(file_path: Path):
    with open(file_path) as f:
        for line in f:
            if line.strip():
                yield process_line(line)

# Good: Dictionary comprehension
user_map = {user.id: user.name for user in users}
```

```python
# Bad: Manual list building
active_users = []
for user in users:
    if user.is_active:
        active_users.append(user)
```

### 7. Proper Use of Dataclasses and Pydantic

Use dataclasses for simple data containers, Pydantic for validation:

```python
# Good: Dataclass for internal data
from dataclasses import dataclass, field
from typing import List

@dataclass
class User:
    id: int
    name: str
    tags: List[str] = field(default_factory=list)

    def add_tag(self, tag: str) -> None:
        self.tags.append(tag)

# Good: Pydantic for API models and validation
from pydantic import BaseModel, EmailStr, Field, validator

class UserCreate(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    email: EmailStr
    age: int = Field(..., ge=0, le=150)

    @validator('name')
    def name_must_not_be_empty(cls, v: str) -> str:
        if not v.strip():
            raise ValueError('Name cannot be empty')
        return v.strip()
```

### 8. Logging Over Print

Use proper logging instead of print statements:

```python
# Good: Structured logging
import logging

logger = logging.getLogger(__name__)

def process_order(order_id: str) -> None:
    logger.info(f"Processing order", extra={"order_id": order_id})
    try:
        result = process(order_id)
        logger.info(f"Order processed successfully", extra={"order_id": order_id})
    except Exception as e:
        logger.error(f"Order processing failed", extra={"order_id": order_id, "error": str(e)})
        raise
```

### 9. Pathlib Over os.path

Use pathlib for file system operations:

```python
# Good: Modern pathlib
from pathlib import Path

def read_config(config_dir: Path) -> dict:
    config_file = config_dir / "settings.json"
    if not config_file.exists():
        raise FileNotFoundError(f"Config not found: {config_file}")
    return json.loads(config_file.read_text())

# Good: Path operations
project_root = Path(__file__).parent.parent
data_files = list(project_root.glob("data/**/*.json"))
```

```python
# Bad: Old os.path approach
import os
config_file = os.path.join(config_dir, "settings.json")
if not os.path.exists(config_file):
    raise FileNotFoundError(f"Config not found: {config_file}")
```

### 10. Testing Practices

Write testable code with dependency injection:

```python
# Good: Testable with dependency injection
from typing import Protocol

class UserRepository(Protocol):
    def get_user(self, user_id: int) -> User: ...

class UserService:
    def __init__(self, repo: UserRepository):
        self.repo = repo

    def activate_user(self, user_id: int) -> User:
        user = self.repo.get_user(user_id)
        user.is_active = True
        return user

# Good: Test with mock
def test_activate_user():
    mock_repo = Mock(spec=UserRepository)
    mock_repo.get_user.return_value = User(id=1, name="Test", is_active=False)

    service = UserService(mock_repo)
    result = service.activate_user(1)

    assert result.is_active
    mock_repo.get_user.assert_called_once_with(1)
```

## Project Structure

Organize Python projects consistently:

```
project/
├── src/
│   └── project_name/
│       ├── __init__.py
│       ├── main.py
│       ├── models/
│       ├── services/
│       └── utils/
├── tests/
│   ├── __init__.py
│   ├── test_models.py
│   └── test_services.py
├── pyproject.toml
├── README.md
└── .gitignore
```

## Dependencies and Environment

Use modern dependency management:

```toml
# pyproject.toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "my-project"
version = "0.1.0"
dependencies = [
    "fastapi>=0.100.0",
    "pydantic>=2.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "ruff>=0.1.0",
    "mypy>=1.0.0",
]
```

## Code Quality Tools

Always configure and use these tools:

```toml
# pyproject.toml
[tool.ruff]
line-length = 100
target-version = "py38"

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP"]

[tool.mypy]
python_version = "3.8"
strict = true
warn_return_any = true
warn_unused_configs = true

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
```

## Key Points

- **Type hints are mandatory** - Use them for all function signatures and complex variables
- **Prefer modern Python 3.8+ features** - Use dataclasses, f-strings, walrus operator, type unions
- **Use async/await for I/O** - Don't block on network or file operations
- **Context managers for resources** - Always ensure proper cleanup
- **Logging over print** - Use structured logging with appropriate levels
- **Pathlib over os.path** - More readable and composable path operations
- **Specific error handling** - Catch specific exceptions and add context
- **Write testable code** - Use dependency injection and protocols
- **Configure quality tools** - Use ruff, mypy, pytest from the start
- **Generators for large data** - Don't load everything into memory

## When to Apply

Apply these practices to:
- All new Python code
- When refactoring existing code
- Library and framework development
- Scripts and automation tools
- Web applications and APIs
- Data processing pipelines
