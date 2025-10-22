# JavaScript Best Practices

## Purpose
Guide AI assistants to write modern, performant JavaScript code using ES6+ features. Apply to frontend development, Node.js backend, and full-stack JavaScript applications.

## Core Principles

### 1. Modern ES6+ Syntax

**Always use modern JavaScript features**:

```javascript
// Good: Modern const/let, arrow functions, destructuring
const getUserInfo = ({ name, email, age }) => {
  const greeting = `Hello, ${name}!`;
  const canVote = age >= 18;
  return { greeting, email, canVote };
};

// Good: Array and object destructuring
const [first, second, ...rest] = numbers;
const { name, email, ...otherProps } = user;

// Good: Template literals
const message = `User ${user.name} has ${user.posts.length} posts`;

// Good: Optional chaining and nullish coalescing
const userName = user?.profile?.name ?? 'Anonymous';
const port = process.env.PORT ?? 3000;
```

```javascript
// Bad: Old var syntax, string concatenation
var message = 'Hello, ' + user.name;
var email = user && user.email ? user.email : 'none';
```

### 2. Async/Await Over Promises

Use async/await for cleaner asynchronous code:

```javascript
// Good: Async/await with proper error handling
async function fetchUserData(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const user = await response.json();
    return user;
  } catch (error) {
    console.error('Failed to fetch user:', error);
    throw error;
  }
}

// Good: Parallel async operations
async function fetchAllData() {
  try {
    const [users, posts, comments] = await Promise.all([
      fetchUsers(),
      fetchPosts(),
      fetchComments(),
    ]);

    return { users, posts, comments };
  } catch (error) {
    console.error('Failed to fetch data:', error);
    throw error;
  }
}

// Good: Promise.allSettled for handling partial failures
async function fetchMultipleResources(urls) {
  const results = await Promise.allSettled(urls.map((url) => fetch(url)));

  const successful = results
    .filter((result) => result.status === 'fulfilled')
    .map((result) => result.value);

  const failed = results
    .filter((result) => result.status === 'rejected')
    .map((result) => result.reason);

  return { successful, failed };
}
```

```javascript
// Bad: Promise chains (harder to read)
function fetchUserData(userId) {
  return fetch(`/api/users/${userId}`)
    .then((response) => response.json())
    .then((user) => {
      return fetch(`/api/users/${user.id}/posts`);
    })
    .then((response) => response.json())
    .catch((error) => console.error(error));
}
```

### 3. Array Methods

Master modern array methods:

```javascript
// Good: Functional array operations
const activeUsers = users.filter((user) => user.isActive);

const userNames = users.map((user) => user.name);

const totalAge = users.reduce((sum, user) => sum + user.age, 0);

const hasAdmin = users.some((user) => user.role === 'admin');

const allActive = users.every((user) => user.isActive);

const admin = users.find((user) => user.role === 'admin');

const adminIndex = users.findIndex((user) => user.role === 'admin');

// Good: Method chaining
const activeAdminNames = users
  .filter((user) => user.isActive)
  .filter((user) => user.role === 'admin')
  .map((user) => user.name)
  .sort();

// Good: Array.from with mapping
const squares = Array.from({ length: 10 }, (_, i) => i * i);

// Good: flatMap for flattening while mapping
const allTags = posts.flatMap((post) => post.tags);
```

```javascript
// Bad: Manual loops
const activeUsers = [];
for (let i = 0; i < users.length; i++) {
  if (users[i].isActive) {
    activeUsers.push(users[i]);
  }
}
```

### 4. Object Methods and Spread

Use modern object manipulation:

```javascript
// Good: Object spread for copying and merging
const defaultConfig = { timeout: 5000, retries: 3 };
const userConfig = { timeout: 10000 };
const config = { ...defaultConfig, ...userConfig };

// Good: Object.entries, Object.keys, Object.values
const entries = Object.entries(user); // [['name', 'Alice'], ['age', 30]]
const keys = Object.keys(user); // ['name', 'age']
const values = Object.values(user); // ['Alice', 30]

// Good: Object.fromEntries
const userMap = Object.fromEntries(
  users.map((user) => [user.id, user])
);

// Good: Computed property names
const propName = 'dynamicKey';
const obj = {
  [propName]: 'value',
  [`${propName}2`]: 'value2',
};

// Good: Object shorthand
const name = 'Alice';
const age = 30;
const user = { name, age }; // { name: 'Alice', age: 30 }
```

### 5. Default Parameters and Rest

Use default parameters and rest syntax:

```javascript
// Good: Default parameters
function createUser(name, role = 'user', isActive = true) {
  return { name, role, isActive };
}

// Good: Rest parameters
function sum(...numbers) {
  return numbers.reduce((total, n) => total + n, 0);
}

function logWithTimestamp(level, ...messages) {
  console.log(`[${new Date().toISOString()}] [${level}]`, ...messages);
}

// Good: Destructuring with defaults
function processUser({ name, age = 18, role = 'user' } = {}) {
  return { name, age, role };
}
```

### 6. Modules (Import/Export)

Use ES modules properly:

```javascript
// Good: Named exports (utils.js)
export const formatDate = (date) => {
  return new Intl.DateTimeFormat('en-US').format(date);
};

export const capitalize = (str) => {
  return str.charAt(0).toUpperCase() + str.slice(1);
};

export class UserService {
  // ...
}

// Good: Default export (main component)
export default function App() {
  // ...
}

// Good: Imports
import App from './App.js';
import { formatDate, capitalize, UserService } from './utils.js';
import * as utils from './utils.js';

// Good: Re-exports
export { formatDate, capitalize } from './utils.js';
export * from './constants.js';
```

```javascript
// Bad: CommonJS (use only when necessary for Node.js compatibility)
const utils = require('./utils');
module.exports = { formatDate };
```

### 7. Error Handling

Implement comprehensive error handling:

```javascript
// Good: Custom error classes
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}

class ApiError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.name = 'ApiError';
    this.statusCode = statusCode;
  }
}

// Good: Error handling with context
async function updateUser(userId, data) {
  try {
    if (!data.email) {
      throw new ValidationError('Email is required', 'email');
    }

    const response = await fetch(`/api/users/${userId}`, {
      method: 'PATCH',
      body: JSON.stringify(data),
    });

    if (!response.ok) {
      throw new ApiError('Failed to update user', response.status);
    }

    return await response.json();
  } catch (error) {
    if (error instanceof ValidationError) {
      console.error(`Validation failed for field: ${error.field}`);
    } else if (error instanceof ApiError) {
      console.error(`API error with status: ${error.statusCode}`);
    }
    throw error;
  }
}
```

### 8. Immutability

Prefer immutable data operations:

```javascript
// Good: Immutable array operations
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map((n) => n * 2); // Don't mutate original
const withSix = [...numbers, 6]; // Add item
const withoutFirst = numbers.slice(1); // Remove item
const sorted = [...numbers].sort(); // Sort copy

// Good: Immutable object operations
const user = { name: 'Alice', age: 30 };

const updated = { ...user, age: 31 }; // Update property
const withEmail = { ...user, email: 'alice@example.com' }; // Add property
const { age, ...withoutAge } = user; // Remove property

// Good: Nested immutable updates
const state = {
  user: { name: 'Alice', profile: { bio: 'Developer' } },
};

const newState = {
  ...state,
  user: {
    ...state.user,
    profile: {
      ...state.user.profile,
      bio: 'Senior Developer',
    },
  },
};
```

```javascript
// Bad: Mutating operations
numbers.push(6); // Mutates original
user.age = 31; // Mutates original
numbers.sort(); // Mutates original
```

### 9. Functional Programming Patterns

Apply functional programming concepts:

```javascript
// Good: Pure functions
const add = (a, b) => a + b;
const multiply = (a, b) => a * b;

// Good: Higher-order functions
const withLogging = (fn) => {
  return (...args) => {
    console.log(`Calling with args:`, args);
    const result = fn(...args);
    console.log(`Result:`, result);
    return result;
  };
};

const loggedAdd = withLogging(add);

// Good: Function composition
const compose = (...fns) => (x) => fns.reduceRight((v, f) => f(v), x);

const addOne = (x) => x + 1;
const double = (x) => x * 2;
const square = (x) => x * x;

const transform = compose(square, double, addOne);
console.log(transform(2)); // ((2 + 1) * 2)² = 36

// Good: Currying
const multiply = (a) => (b) => a * b;
const double = multiply(2);
const triple = multiply(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15
```

### 10. Performance Optimization

Write performant JavaScript:

```javascript
// Good: Debounce for expensive operations
function debounce(fn, delay) {
  let timeoutId;
  return (...args) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn(...args), delay);
  };
}

const searchUsers = debounce(async (query) => {
  const results = await fetch(`/api/search?q=${query}`);
  return results.json();
}, 300);

// Good: Throttle for frequent events
function throttle(fn, limit) {
  let inThrottle;
  return (...args) => {
    if (!inThrottle) {
      fn(...args);
      inThrottle = true;
      setTimeout(() => (inThrottle = false), limit);
    }
  };
}

const onScroll = throttle(() => {
  console.log('Scrolled!');
}, 100);

// Good: Memoization
function memoize(fn) {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      return cache.get(key);
    }
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}

const expensiveCalculation = memoize((n) => {
  // Complex calculation
  return n * n;
});
```

## Package.json Best Practices

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "type": "module",
  "engines": {
    "node": ">=18.0.0"
  },
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest",
    "lint": "eslint .",
    "format": "prettier --write ."
  },
  "dependencies": {
    "express": "^4.18.0"
  },
  "devDependencies": {
    "eslint": "^8.0.0",
    "prettier": "^3.0.0",
    "vitest": "^1.0.0"
  }
}
```

## ESLint Configuration

```javascript
// eslint.config.js
export default [
  {
    rules: {
      'no-var': 'error',
      'prefer-const': 'error',
      'prefer-arrow-callback': 'error',
      'no-console': 'warn',
      'eqeqeq': ['error', 'always'],
      'no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    },
  },
];
```

## Key Points

- **Use const/let, never var** - Block scoping prevents bugs
- **Async/await over promises** - More readable asynchronous code
- **Array methods over loops** - map, filter, reduce are clearer
- **Spread operator** - For copying and merging objects/arrays
- **Destructuring** - Extract values cleanly
- **Template literals** - Better string interpolation
- **Optional chaining (?.)** - Safe property access
- **Nullish coalescing (??)** - Better default values
- **ES modules** - Use import/export
- **Immutability** - Don't mutate data, create new copies
- **Pure functions** - No side effects, predictable outputs
- **Error handling** - Custom errors with context
- **Performance** - Debounce, throttle, memoize where needed

## When to Apply

Apply these practices to:
- All modern JavaScript development
- Frontend applications (React, Vue, Svelte)
- Node.js backend services
- Build tools and scripts
- Browser extensions
- Mobile apps (React Native)
