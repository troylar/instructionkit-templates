# Go Best Practices

## Purpose
Guide AI assistants to write idiomatic, efficient Go code following community standards. Apply to backend services, CLI tools, microservices, and system programming.

## Core Principles

### 1. Idiomatic Error Handling

**Always handle errors explicitly**:

```go
// Good: Explicit error handling
func fetchUser(id string) (*User, error) {
    user, err := db.GetUser(id)
    if err != nil {
        return nil, fmt.Errorf("failed to fetch user %s: %w", id, err)
    }
    return user, nil
}

// Good: Custom error types
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error on field %s: %s", e.Field, e.Message)
}

func validateUser(user *User) error {
    if user.Email == "" {
        return &ValidationError{
            Field:   "email",
            Message: "email is required",
        }
    }
    return nil
}

// Good: Error wrapping with context
func processOrder(orderID string) error {
    order, err := fetchOrder(orderID)
    if err != nil {
        return fmt.Errorf("process order failed: %w", err)
    }

    if err := validateOrder(order); err != nil {
        return fmt.Errorf("order validation failed: %w", err)
    }

    return nil
}

// Good: Error checking with errors.Is and errors.As
func handleError(err error) {
    if errors.Is(err, sql.ErrNoRows) {
        log.Println("No rows found")
        return
    }

    var validationErr *ValidationError
    if errors.As(err, &validationErr) {
        log.Printf("Validation failed on field: %s", validationErr.Field)
        return
    }
}
```

```go
// Bad: Ignoring errors
user, _ := db.GetUser(id)  // Never do this!

// Bad: Panic for expected errors
if err != nil {
    panic(err)  // Only use panic for unrecoverable situations
}
```

### 2. Goroutines and Concurrency

Use goroutines and channels properly:

```go
// Good: WaitGroup for managing goroutines
func processItems(items []Item) error {
    var wg sync.WaitGroup
    errChan := make(chan error, len(items))

    for _, item := range items {
        wg.Add(1)
        go func(item Item) {
            defer wg.Done()
            if err := processItem(item); err != nil {
                errChan <- fmt.Errorf("failed to process item %s: %w", item.ID, err)
            }
        }(item)
    }

    // Wait for all goroutines
    wg.Wait()
    close(errChan)

    // Collect errors
    for err := range errChan {
        if err != nil {
            return err
        }
    }

    return nil
}

// Good: Context for cancellation
func fetchWithTimeout(ctx context.Context, url string) ([]byte, error) {
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()

    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        return nil, fmt.Errorf("create request: %w", err)
    }

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return nil, fmt.Errorf("execute request: %w", err)
    }
    defer resp.Body.Close()

    return io.ReadAll(resp.Body)
}

// Good: Select for channel operations
func worker(ctx context.Context, jobs <-chan Job, results chan<- Result) {
    for {
        select {
        case <-ctx.Done():
            return
        case job, ok := <-jobs:
            if !ok {
                return
            }
            result := processJob(job)
            results <- result
        }
    }
}

// Good: Worker pool pattern
func workerPool(ctx context.Context, numWorkers int, jobs <-chan Job) []Result {
    var wg sync.WaitGroup
    results := make(chan Result, numWorkers)

    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            worker(ctx, jobs, results)
        }()
    }

    go func() {
        wg.Wait()
        close(results)
    }()

    var allResults []Result
    for result := range results {
        allResults = append(allResults, result)
    }

    return allResults
}
```

### 3. Interfaces

Define small, focused interfaces:

```go
// Good: Small, single-purpose interfaces
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

// Good: Interface composition
type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}

// Good: Accept interfaces, return structs
type UserRepository interface {
    GetByID(ctx context.Context, id string) (*User, error)
    Save(ctx context.Context, user *User) error
}

type PostgresUserRepository struct {
    db *sql.DB
}

func NewPostgresUserRepository(db *sql.DB) *PostgresUserRepository {
    return &PostgresUserRepository{db: db}
}

func (r *PostgresUserRepository) GetByID(ctx context.Context, id string) (*User, error) {
    // Implementation
    return nil, nil
}

// Good: Use dependency injection with interfaces
type UserService struct {
    repo UserRepository
}

func NewUserService(repo UserRepository) *UserService {
    return &UserService{repo: repo}
}

func (s *UserService) GetUser(ctx context.Context, id string) (*User, error) {
    return s.repo.GetByID(ctx, id)
}
```

### 4. Struct Design

Design structs with clarity and encapsulation:

```go
// Good: Exported struct with unexported fields
type User struct {
    id        string
    name      string
    email     string
    createdAt time.Time
}

// Good: Constructor function
func NewUser(name, email string) (*User, error) {
    if email == "" {
        return nil, errors.New("email is required")
    }

    return &User{
        id:        uuid.NewString(),
        name:      name,
        email:     email,
        createdAt: time.Now(),
    }, nil
}

// Good: Getter methods
func (u *User) ID() string {
    return u.id
}

func (u *User) Name() string {
    return u.name
}

// Good: Method with pointer receiver for mutations
func (u *User) UpdateEmail(email string) error {
    if email == "" {
        return errors.New("email cannot be empty")
    }
    u.email = email
    return nil
}

// Good: Method with value receiver for read-only operations
func (u User) IsValid() bool {
    return u.email != "" && u.name != ""
}

// Good: Functional options pattern
type ServerConfig struct {
    host    string
    port    int
    timeout time.Duration
}

type ServerOption func(*ServerConfig)

func WithHost(host string) ServerOption {
    return func(c *ServerConfig) {
        c.host = host
    }
}

func WithPort(port int) ServerOption {
    return func(c *ServerConfig) {
        c.port = port
    }
}

func NewServer(opts ...ServerOption) *Server {
    config := &ServerConfig{
        host:    "localhost",
        port:    8080,
        timeout: 30 * time.Second,
    }

    for _, opt := range opts {
        opt(config)
    }

    return &Server{config: config}
}
```

### 5. Package Organization

Structure packages clearly:

```go
// Good: Package structure
project/
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── user/
│   │   ├── user.go           // Domain model
│   │   ├── repository.go     // Interface
│   │   ├── service.go        // Business logic
│   │   └── handler.go        // HTTP handlers
│   ├── order/
│   └── common/
├── pkg/
│   └── logger/
├── go.mod
└── go.sum

// Good: Package declaration and imports
package user

import (
    "context"
    "database/sql"
    "fmt"
    "time"

    "github.com/google/uuid"

    "github.com/mycompany/project/pkg/logger"
)

// Good: Group related functionality
// user.go - Domain model
type User struct {
    ID        string
    Name      string
    Email     string
    CreatedAt time.Time
}

// repository.go - Data access interface
type Repository interface {
    GetByID(ctx context.Context, id string) (*User, error)
    Save(ctx context.Context, user *User) error
}

// service.go - Business logic
type Service struct {
    repo   Repository
    logger logger.Logger
}

func NewService(repo Repository, logger logger.Logger) *Service {
    return &Service{
        repo:   repo,
        logger: logger,
    }
}
```

### 6. Testing

Write comprehensive, table-driven tests:

```go
// Good: Table-driven tests
func TestValidateEmail(t *testing.T) {
    tests := []struct {
        name    string
        email   string
        wantErr bool
    }{
        {
            name:    "valid email",
            email:   "user@example.com",
            wantErr: false,
        },
        {
            name:    "empty email",
            email:   "",
            wantErr: true,
        },
        {
            name:    "invalid format",
            email:   "notanemail",
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := validateEmail(tt.email)
            if (err != nil) != tt.wantErr {
                t.Errorf("validateEmail() error = %v, wantErr %v", err, tt.wantErr)
            }
        })
    }
}

// Good: Test helpers
func assertNoError(t *testing.T, err error) {
    t.Helper()
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
}

func assertEqual(t *testing.T, got, want interface{}) {
    t.Helper()
    if got != want {
        t.Errorf("got %v, want %v", got, want)
    }
}

// Good: Mock with interface
type MockRepository struct {
    GetByIDFunc func(ctx context.Context, id string) (*User, error)
    SaveFunc    func(ctx context.Context, user *User) error
}

func (m *MockRepository) GetByID(ctx context.Context, id string) (*User, error) {
    if m.GetByIDFunc != nil {
        return m.GetByIDFunc(ctx, id)
    }
    return nil, nil
}

func (m *MockRepository) Save(ctx context.Context, user *User) error {
    if m.SaveFunc != nil {
        return m.SaveFunc(ctx, user)
    }
    return nil
}

func TestUserService_GetUser(t *testing.T) {
    ctx := context.Background()
    expectedUser := &User{ID: "123", Name: "Alice"}

    repo := &MockRepository{
        GetByIDFunc: func(ctx context.Context, id string) (*User, error) {
            return expectedUser, nil
        },
    }

    service := NewService(repo, logger.NewNoop())
    user, err := service.GetUser(ctx, "123")

    assertNoError(t, err)
    assertEqual(t, user.ID, expectedUser.ID)
}
```

### 7. Context Usage

Use context properly:

```go
// Good: Pass context as first parameter
func ProcessRequest(ctx context.Context, req *Request) (*Response, error) {
    // Check for cancellation
    if err := ctx.Err(); err != nil {
        return nil, err
    }

    // Pass context to downstream calls
    user, err := fetchUser(ctx, req.UserID)
    if err != nil {
        return nil, err
    }

    return &Response{User: user}, nil
}

// Good: Add timeout to context
func WithTimeout(ctx context.Context, duration time.Duration) (context.Context, context.CancelFunc) {
    return context.WithTimeout(ctx, duration)
}

// Good: Add values to context (use sparingly)
type contextKey string

const userIDKey contextKey = "userID"

func WithUserID(ctx context.Context, userID string) context.Context {
    return context.WithValue(ctx, userIDKey, userID)
}

func GetUserID(ctx context.Context) (string, bool) {
    userID, ok := ctx.Value(userIDKey).(string)
    return userID, ok
}
```

### 8. Defer, Panic, Recover

Use defer properly and avoid panic:

```go
// Good: Defer for cleanup
func processFile(path string) error {
    file, err := os.Open(path)
    if err != nil {
        return fmt.Errorf("open file: %w", err)
    }
    defer file.Close()

    // Process file
    return nil
}

// Good: Multiple defers (executed in LIFO order)
func transaction(db *sql.DB) error {
    tx, err := db.Begin()
    if err != nil {
        return err
    }
    defer tx.Rollback() // Safe to call even after commit

    if err := doWork(tx); err != nil {
        return err
    }

    return tx.Commit()
}

// Good: Recover from panic in goroutine
func worker() {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("Worker recovered from panic: %v", r)
        }
    }()

    // Work that might panic
}
```

### 9. Slices and Maps

Handle slices and maps efficiently:

```go
// Good: Pre-allocate slices when size is known
func processItems(count int) []Result {
    results := make([]Result, 0, count)
    for i := 0; i < count; i++ {
        results = append(results, process(i))
    }
    return results
}

// Good: Check map existence
func getValue(m map[string]int, key string) (int, bool) {
    val, ok := m[key]
    return val, ok
}

// Good: Concurrent map access with mutex
type SafeMap struct {
    mu sync.RWMutex
    m  map[string]interface{}
}

func (s *SafeMap) Set(key string, value interface{}) {
    s.mu.Lock()
    defer s.mu.Unlock()
    s.m[key] = value
}

func (s *SafeMap) Get(key string) (interface{}, bool) {
    s.mu.RLock()
    defer s.mu.RUnlock()
    val, ok := s.m[key]
    return val, ok
}

// Good: Use sync.Map for concurrent access
var cache sync.Map

func cacheValue(key string, value interface{}) {
    cache.Store(key, value)
}

func getCachedValue(key string) (interface{}, bool) {
    return cache.Load(key)
}
```

### 10. Code Organization

Follow Go conventions:

```go
// Good: Comments for exported items
// User represents a user in the system.
type User struct {
    ID    string
    Name  string
    Email string
}

// NewUser creates a new user with the given name and email.
func NewUser(name, email string) (*User, error) {
    if email == "" {
        return nil, errors.New("email is required")
    }
    return &User{
        ID:    uuid.NewString(),
        Name:  name,
        Email: email,
    }, nil
}

// Good: Constants grouped
const (
    StatusPending  = "pending"
    StatusApproved = "approved"
    StatusRejected = "rejected"
)

// Good: Enums with iota
type Status int

const (
    StatusUnknown Status = iota
    StatusActive
    StatusInactive
    StatusDeleted
)
```

## Key Points

- **Explicit error handling** - Never ignore errors, wrap with context
- **Goroutines with WaitGroup** - Always wait for goroutines to finish
- **Context everywhere** - Pass context for cancellation and timeouts
- **Small interfaces** - Accept interfaces, return concrete types
- **Pointer vs value receivers** - Pointer for mutations, value for read-only
- **Table-driven tests** - Comprehensive test coverage
- **Defer for cleanup** - Ensure resources are released
- **Pre-allocate slices** - Better performance when size is known
- **Mutex for concurrent access** - Protect shared state
- **Package organization** - Clear separation of concerns

## When to Apply

Apply these practices to:
- Backend HTTP services
- gRPC microservices
- CLI tools
- System utilities
- Database applications
- Concurrent processing systems
