# TypeScript Best Practices

## Purpose
Guide AI assistants to write type-safe, maintainable TypeScript code following modern best practices. Apply to frontend, backend, and full-stack TypeScript development.

## Core Principles

### 1. Strict Type Configuration

**Always enable strict mode** and configure TypeScript properly:

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "allowUnusedLabels": false,
    "allowUnreachableCode": false
  }
}
```

### 2. Type Over Interface (Modern Approach)

**Prefer type aliases** for most use cases:

```typescript
// Good: Type aliases are more flexible
type User = {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
};

type UserWithRole = User & {
  role: 'admin' | 'user' | 'guest';
};

type ApiResponse<T> = {
  data: T;
  status: number;
  message: string;
};

// Good: Use interface for extending classes or declaration merging
interface Repository<T> {
  findById(id: string): Promise<T | null>;
  save(entity: T): Promise<T>;
}
```

### 3. Discriminated Unions for State

Use discriminated unions for type-safe state management:

```typescript
// Good: Discriminated unions make impossible states impossible
type AsyncData<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

function renderUserData(state: AsyncData<User>) {
  switch (state.status) {
    case 'idle':
      return 'Click to load';
    case 'loading':
      return 'Loading...';
    case 'success':
      return `User: ${state.data.name}`; // TypeScript knows data exists
    case 'error':
      return `Error: ${state.error.message}`; // TypeScript knows error exists
  }
}
```

```typescript
// Bad: Boolean flags create impossible states
type BadAsyncData<T> = {
  loading: boolean;
  error?: Error;
  data?: T;
}; // Can be loading=true AND have data, which makes no sense
```

### 4. Utility Types and Advanced Types

Master TypeScript's utility types:

```typescript
// Good: Use built-in utility types
type User = {
  id: string;
  name: string;
  email: string;
  password: string;
};

type UserDTO = Omit<User, 'password'>; // Public user data
type CreateUserInput = Omit<User, 'id'>; // Input for creating
type UpdateUserInput = Partial<UserDTO>; // All fields optional
type UserKeys = keyof User; // 'id' | 'name' | 'email' | 'password'

// Good: Create custom utility types
type NonNullableFields<T> = {
  [P in keyof T]: NonNullable<T[P]>;
};

type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object ? DeepReadonly<T[P]> : T[P];
};

// Good: Conditional types
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;
type Result = UnwrapPromise<Promise<string>>; // string
```

### 5. Generic Constraints

Use generic constraints for reusable, type-safe functions:

```typescript
// Good: Generic with constraints
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: 'Alice' };
const name = getProperty(user, 'name'); // Type: string
// getProperty(user, 'invalid'); // Error: Argument not assignable

// Good: Multiple type parameters with constraints
function merge<T extends object, U extends object>(obj1: T, obj2: U): T & U {
  return { ...obj1, ...obj2 };
}

// Good: Generic class with constraints
class Repository<T extends { id: string }> {
  private items = new Map<string, T>();

  save(item: T): void {
    this.items.set(item.id, item);
  }

  findById(id: string): T | undefined {
    return this.items.get(id);
  }
}
```

### 6. Type Guards and Narrowing

Write custom type guards for runtime type safety:

```typescript
// Good: Custom type guard
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value &&
    'email' in value
  );
}

function processData(data: unknown) {
  if (isUser(data)) {
    console.log(data.name); // TypeScript knows it's a User
  }
}

// Good: Assertion function
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${value}`);
}

function handleAction(action: Action) {
  switch (action.type) {
    case 'CREATE':
      return create(action.payload);
    case 'UPDATE':
      return update(action.payload);
    case 'DELETE':
      return delete(action.id);
    default:
      return assertNever(action); // Ensures all cases handled
  }
}
```

### 7. Async/Await and Promises

Properly type asynchronous operations:

```typescript
// Good: Type async functions explicitly
async function fetchUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) {
    throw new Error(`Failed to fetch user: ${response.statusText}`);
  }
  const data: unknown = await response.json();
  if (!isUser(data)) {
    throw new Error('Invalid user data');
  }
  return data;
}

// Good: Handle errors with Result type
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

async function safeFetchUser(id: string): Promise<Result<User>> {
  try {
    const user = await fetchUser(id);
    return { success: true, data: user };
  } catch (error) {
    return {
      success: false,
      error: error instanceof Error ? error : new Error('Unknown error'),
    };
  }
}
```

### 8. Proper Null Handling

Handle null and undefined explicitly:

```typescript
// Good: Use optional chaining and nullish coalescing
type Config = {
  api?: {
    url?: string;
    timeout?: number;
  };
};

function getApiUrl(config: Config): string {
  return config.api?.url ?? 'https://api.default.com';
}

// Good: Use NonNullable utility
function requireValue<T>(value: T | null | undefined, message: string): NonNullable<T> {
  if (value == null) {
    throw new Error(message);
  }
  return value;
}

// Good: Array filtering with type guards
const items: (number | null)[] = [1, null, 2, null, 3];
const numbers: number[] = items.filter((item): item is number => item !== null);
```

### 9. Immutability

Use readonly and const assertions:

```typescript
// Good: Readonly types
type User = {
  readonly id: string;
  readonly name: string;
  email: string; // Can be updated
};

// Good: Const assertions for literal types
const ROLES = ['admin', 'user', 'guest'] as const;
type Role = (typeof ROLES)[number]; // 'admin' | 'user' | 'guest'

const CONFIG = {
  api: {
    url: 'https://api.example.com',
    timeout: 5000,
  },
} as const;

// Good: Readonly arrays and collections
function processItems(items: readonly string[]): void {
  // items.push('new'); // Error: Property 'push' does not exist
  console.log(items.length); // OK
}
```

### 10. Function Overloading

Use function overloads for complex signatures:

```typescript
// Good: Function overloads for different input/output types
function createElement(tag: 'div'): HTMLDivElement;
function createElement(tag: 'span'): HTMLSpanElement;
function createElement(tag: 'canvas'): HTMLCanvasElement;
function createElement(tag: string): HTMLElement {
  return document.createElement(tag);
}

const div = createElement('div'); // Type: HTMLDivElement

// Good: Overloads for different parameter combinations
function makeRequest(url: string): Promise<string>;
function makeRequest(url: string, method: 'GET' | 'POST'): Promise<string>;
function makeRequest(url: string, method: 'POST', body: unknown): Promise<string>;
function makeRequest(url: string, method?: string, body?: unknown): Promise<string> {
  return fetch(url, { method: method ?? 'GET', body: JSON.stringify(body) }).then((r) =>
    r.text(),
  );
}
```

## Project Structure

Organize TypeScript projects clearly:

```
project/
├── src/
│   ├── types/           # Shared type definitions
│   ├── utils/           # Utility functions
│   ├── services/        # Business logic
│   ├── models/          # Data models
│   └── index.ts
├── tests/
│   └── *.test.ts
├── tsconfig.json
├── package.json
└── README.md
```

## Configuration Best Practices

```json
// package.json
{
  "type": "module",
  "scripts": {
    "build": "tsc",
    "dev": "tsx watch src/index.ts",
    "test": "vitest",
    "type-check": "tsc --noEmit",
    "lint": "eslint . --ext .ts,.tsx"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "typescript": "^5.3.0",
    "tsx": "^4.0.0",
    "vitest": "^1.0.0"
  }
}
```

## ESLint Configuration

```javascript
// eslint.config.js
import tseslint from '@typescript-eslint/eslint-plugin';
import parser from '@typescript-eslint/parser';

export default [
  {
    files: ['**/*.ts', '**/*.tsx'],
    languageOptions: {
      parser,
      parserOptions: {
        project: './tsconfig.json',
      },
    },
    plugins: {
      '@typescript-eslint': tseslint,
    },
    rules: {
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-unused-vars': 'error',
      '@typescript-eslint/explicit-function-return-type': 'warn',
      '@typescript-eslint/no-non-null-assertion': 'warn',
    },
  },
];
```

## Key Points

- **Enable strict mode always** - Catch errors at compile time
- **Prefer type over interface** - More flexible for modern TypeScript
- **Use discriminated unions** - Make impossible states unrepresentable
- **Leverage utility types** - Don't reinvent the wheel
- **Write type guards** - Bridge runtime and compile-time safety
- **Generic constraints** - Make reusable type-safe functions
- **Explicit async types** - Always type Promise return values
- **Handle null explicitly** - Use optional chaining and nullish coalescing
- **Use readonly liberally** - Prevent unintended mutations
- **Const assertions** - Create precise literal types
- **No any or unknown without guards** - Validate unknown data
- **Function overloads** - Document multiple call signatures

## When to Apply

Apply these practices to:
- All new TypeScript projects
- React, Vue, Angular applications
- Node.js backend services
- Library and package development
- When migrating from JavaScript
- API clients and SDKs
