# Rust Best Practices

## Purpose
Guide AI assistants to write safe, efficient, idiomatic Rust code. Apply to systems programming, CLI tools, web services, and performance-critical applications.

## Core Principles

### 1. Ownership and Borrowing

**Master Rust's ownership system**:

```rust
// Good: Clear ownership
fn process_string(s: String) -> String {
    format!("Processed: {}", s)
}

// Good: Borrowing for read-only access
fn print_string(s: &str) {
    println!("{}", s);
}

// Good: Mutable borrowing
fn modify_string(s: &mut String) {
    s.push_str(" - modified");
}

// Good: Proper usage
fn main() {
    let mut text = String::from("Hello");

    // Borrow immutably
    print_string(&text);

    // Borrow mutably
    modify_string(&mut text);

    // Take ownership
    let processed = process_string(text);
    // text is no longer valid here

    println!("{}", processed);
}

// Good: Clone when needed (explicit cost)
fn keep_both(s: String) -> (String, String) {
    let cloned = s.clone();
    (s, cloned)
}
```

```rust
// Bad: Unnecessary cloning
fn process(s: String) {
    let copy = s.clone(); // Only clone if you need both
    println!("{}", copy);
}
```

### 2. Error Handling with Result

**Use Result for recoverable errors**:

```rust
use std::fs::File;
use std::io::{self, Read};
use thiserror::Error;

// Good: Custom error types with thiserror
#[derive(Error, Debug)]
pub enum UserError {
    #[error("User not found: {0}")]
    NotFound(String),

    #[error("Invalid email format: {0}")]
    InvalidEmail(String),

    #[error("Database error: {0}")]
    DatabaseError(#[from] sqlx::Error),

    #[error("IO error: {0}")]
    IoError(#[from] io::Error),
}

// Good: Return Result from fallible functions
fn read_config(path: &str) -> Result<String, UserError> {
    let mut file = File::open(path)?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// Good: Match on Result
fn process_config(path: &str) {
    match read_config(path) {
        Ok(config) => println!("Config: {}", config),
        Err(e) => eprintln!("Error: {}", e),
    }
}

// Good: Use ? operator for propagation
fn load_user(id: &str) -> Result<User, UserError> {
    let user = fetch_from_db(id)?;
    validate_user(&user)?;
    Ok(user)
}

// Good: Combine Results
fn load_all_data() -> Result<(Users, Orders), UserError> {
    let users = load_users()?;
    let orders = load_orders()?;
    Ok((users, orders))
}
```

### 3. Option for Nullable Values

**Use Option instead of null**:

```rust
// Good: Option for optional values
fn find_user(id: u64, users: &[User]) -> Option<&User> {
    users.iter().find(|u| u.id == id)
}

// Good: Combinators on Option
fn get_user_email(id: u64, users: &[User]) -> Option<String> {
    find_user(id, users)
        .map(|user| user.email.clone())
        .filter(|email| !email.is_empty())
}

// Good: Unwrap with default
fn get_name_or_default(user: Option<&User>) -> String {
    user.map(|u| u.name.clone())
        .unwrap_or_else(|| "Anonymous".to_string())
}

// Good: Match on Option
fn process_user(user: Option<User>) {
    match user {
        Some(u) => println!("User: {}", u.name),
        None => println!("No user found"),
    }
}

// Good: if let for single variant
if let Some(user) = find_user(123, &users) {
    println!("Found: {}", user.name);
}
```

### 4. Pattern Matching

**Leverage Rust's powerful pattern matching**:

```rust
// Good: Enum with associated data
#[derive(Debug)]
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(u8, u8, u8),
}

// Good: Exhaustive pattern matching
fn handle_message(msg: Message) {
    match msg {
        Message::Quit => println!("Quit"),
        Message::Move { x, y } => println!("Move to ({}, {})", x, y),
        Message::Write(text) => println!("Write: {}", text),
        Message::ChangeColor(r, g, b) => println!("Color: ({}, {}, {})", r, g, b),
    }
}

// Good: Match guards
fn categorize_number(n: i32) -> &'static str {
    match n {
        n if n < 0 => "negative",
        0 => "zero",
        n if n < 10 => "small positive",
        n if n < 100 => "medium positive",
        _ => "large positive",
    }
}

// Good: Destructuring in patterns
struct Point {
    x: i32,
    y: i32,
}

fn process_point(point: &Point) {
    match point {
        Point { x: 0, y: 0 } => println!("Origin"),
        Point { x: 0, y } => println!("On Y axis at {}", y),
        Point { x, y: 0 } => println!("On X axis at {}", x),
        Point { x, y } => println!("At ({}, {})", x, y),
    }
}
```

### 5. Traits and Generics

**Write reusable code with traits**:

```rust
// Good: Define traits for shared behavior
pub trait Summary {
    fn summarize(&self) -> String;

    // Default implementation
    fn summarize_author(&self) -> String {
        String::from("Unknown")
    }
}

// Good: Implement trait for types
struct Article {
    title: String,
    content: String,
    author: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{} by {}", self.title, self.author)
    }

    fn summarize_author(&self) -> String {
        self.author.clone()
    }
}

// Good: Generic functions with trait bounds
fn print_summary<T: Summary>(item: &T) {
    println!("{}", item.summarize());
}

// Good: Multiple trait bounds
fn notify<T: Summary + Display>(item: &T) {
    println!("{}", item);
}

// Good: Where clause for complex bounds
fn complex_function<T, U>(t: &T, u: &U) -> String
where
    T: Summary + Clone,
    U: Clone + Debug,
{
    format!("{:?}", u)
}

// Good: Associated types
pub trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}

// Good: Derive common traits
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
struct User {
    id: u64,
    name: String,
}
```

### 6. Lifetimes

**Use lifetimes to specify borrow relationships**:

```rust
// Good: Explicit lifetime annotations
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

// Good: Struct with lifetime
struct Excerpt<'a> {
    text: &'a str,
}

impl<'a> Excerpt<'a> {
    fn new(text: &'a str) -> Self {
        Excerpt { text }
    }

    fn get_text(&self) -> &str {
        self.text
    }
}

// Good: Multiple lifetimes
fn compare<'a, 'b>(x: &'a str, y: &'b str) -> &'a str
where
    'b: 'a,  // 'b must outlive 'a
{
    if x.len() > y.len() {
        x
    } else {
        x  // Can only return 'a
    }
}
```

### 7. Iterators

**Use iterators for functional-style operations**:

```rust
// Good: Iterator chains
let result: Vec<_> = numbers
    .iter()
    .filter(|&n| n % 2 == 0)
    .map(|n| n * 2)
    .collect();

// Good: Custom iterator
struct Counter {
    count: u32,
}

impl Counter {
    fn new() -> Counter {
        Counter { count: 0 }
    }
}

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        if self.count < 5 {
            self.count += 1;
            Some(self.count)
        } else {
            None
        }
    }
}

// Good: Consuming adaptors
let sum: u32 = numbers.iter().sum();
let product: u32 = numbers.iter().product();
let any_even = numbers.iter().any(|&n| n % 2 == 0);
let all_positive = numbers.iter().all(|&n| n > 0);

// Good: for_each vs for loop (use for_each for side effects)
numbers.iter().for_each(|n| println!("{}", n));
```

### 8. Smart Pointers

**Use appropriate smart pointers**:

```rust
use std::rc::Rc;
use std::sync::Arc;
use std::cell::RefCell;
use std::sync::Mutex;

// Good: Box for heap allocation
struct Node {
    value: i32,
    next: Option<Box<Node>>,
}

// Good: Rc for shared ownership (single-threaded)
let data = Rc::new(vec![1, 2, 3]);
let data_clone = Rc::clone(&data);

// Good: Arc for shared ownership (thread-safe)
use std::thread;

let data = Arc::new(vec![1, 2, 3]);
let data_clone = Arc::clone(&data);

thread::spawn(move || {
    println!("{:?}", data_clone);
});

// Good: RefCell for interior mutability (single-threaded)
let value = RefCell::new(5);
*value.borrow_mut() += 1;

// Good: Mutex for interior mutability (thread-safe)
let counter = Arc::new(Mutex::new(0));
let counter_clone = Arc::clone(&counter);

thread::spawn(move || {
    let mut num = counter_clone.lock().unwrap();
    *num += 1;
});
```

### 9. Modules and Crates

**Organize code with modules**:

```rust
// Good: Module structure
// src/lib.rs
pub mod user {
    pub struct User {
        pub id: u64,
        pub name: String,
    }

    impl User {
        pub fn new(id: u64, name: String) -> Self {
            User { id, name }
        }
    }
}

pub mod order {
    use crate::user::User;

    pub struct Order {
        user: User,
        items: Vec<String>,
    }
}

// Good: Re-exports for convenience
pub use user::User;
pub use order::Order;

// Good: Cargo.toml
[package]
name = "myapp"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.0", features = ["full"] }
anyhow = "1.0"
thiserror = "1.0"

[dev-dependencies]
mockall = "0.11"
```

### 10. Async/Await

**Write asynchronous code with async/await**:

```rust
use tokio;

// Good: Async function
async fn fetch_user(id: u64) -> Result<User, Error> {
    let response = reqwest::get(&format!("https://api.example.com/users/{}", id))
        .await?;

    let user = response.json::<User>().await?;
    Ok(user)
}

// Good: Concurrent async operations
async fn fetch_all_data() -> Result<(Users, Orders), Error> {
    let (users, orders) = tokio::join!(
        fetch_users(),
        fetch_orders(),
    );

    Ok((users?, orders?))
}

// Good: Async trait (using async-trait crate)
use async_trait::async_trait;

#[async_trait]
pub trait Repository {
    async fn get(&self, id: u64) -> Result<User, Error>;
    async fn save(&self, user: User) -> Result<(), Error>;
}

// Good: Spawn tasks
#[tokio::main]
async fn main() {
    let handle = tokio::spawn(async {
        fetch_user(1).await
    });

    match handle.await {
        Ok(Ok(user)) => println!("User: {:?}", user),
        Ok(Err(e)) => eprintln!("Error: {}", e),
        Err(e) => eprintln!("Task failed: {}", e),
    }
}
```

## Testing

```rust
// Good: Unit tests
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_user_creation() {
        let user = User::new(1, "Alice".to_string());
        assert_eq!(user.id, 1);
        assert_eq!(user.name, "Alice");
    }

    #[test]
    fn test_validation() {
        let result = validate_email("invalid");
        assert!(result.is_err());
    }

    #[test]
    #[should_panic(expected = "Invalid ID")]
    fn test_panic() {
        panic!("Invalid ID");
    }
}

// Good: Integration tests (tests/integration_test.rs)
use myapp::User;

#[test]
fn test_user_workflow() {
    let user = User::new(1, "Alice".to_string());
    assert!(user.is_valid());
}

// Good: Doc tests
/// Adds two numbers together.
///
/// # Examples
///
/// ```
/// let result = myapp::add(2, 3);
/// assert_eq!(result, 5);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

## Key Points

- **Ownership system** - Prevents data races and memory errors
- **Borrowing rules** - One mutable or many immutable references
- **Result for errors** - Explicit error handling
- **Option for null** - No null pointer exceptions
- **Pattern matching** - Exhaustive and powerful
- **Traits over inheritance** - Composition over inheritance
- **Lifetimes** - Explicit borrow relationships
- **Iterators** - Zero-cost abstractions
- **Smart pointers** - Box, Rc, Arc, RefCell, Mutex
- **No unsafe** - Avoid unsafe blocks unless absolutely necessary
- **Cargo** - Use Cargo for all builds and dependencies
- **Documentation** - Write doc comments for public APIs

## When to Apply

Apply these practices to:
- Systems programming
- CLI applications
- Web servers and APIs
- Embedded systems
- Performance-critical code
- WebAssembly applications
- Concurrent and parallel processing
