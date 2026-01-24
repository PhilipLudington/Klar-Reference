# Klar Language Reference

> Complete reference for the Klar programming language.
> Run `klar --version` for current compiler version.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Syntax Fundamentals](#2-syntax-fundamentals)
3. [Types](#3-types)
4. [Variables and Constants](#4-variables-and-constants)
5. [Functions](#5-functions)
6. [Control Flow](#6-control-flow)
7. [Ownership and Borrowing](#7-ownership-and-borrowing)
8. [Error Handling](#8-error-handling)
9. [Generics](#9-generics)
10. [Traits](#10-traits)
11. [Modules](#11-modules)
12. [Concurrency](#12-concurrency)
13. [Compile-Time Programming](#13-compile-time-programming)
14. [Standard Library](#14-standard-library)
15. [Common Patterns](#15-common-patterns)
16. [Security Guidelines](#16-security-guidelines)

---

## 1. Overview

Klar is a systems programming language designed for memory safety and clarity.

### Design Principles

1. **Unambiguous syntax** - No context needed to parse code
2. **Explicit over implicit** - No type inference; explicit return statements
3. **Memory safe by default** - Ownership system prevents common bugs
4. **No undefined behavior** - Every operation has defined semantics
5. **One obvious way** - Single syntax form for each construct

### Execution Backends

- Interpreter (development)
- Bytecode VM (portable)
- Native LLVM compilation (production)

---

## 2. Syntax Fundamentals

### Comments

```klar
// Single-line comment

/*
   Multi-line comment
*/

/// Documentation comment for the following item
```

### Identifiers

```klar
// Types: PascalCase
struct PlayerState { ... }
enum HttpError { ... }
trait Printable { ... }

// Functions and variables: snake_case
fn create_player(player_name: string) -> Player { ... }
let player_count: i32 = 0

// Constants: UPPER_SNAKE_CASE
const MAX_PLAYERS: i32 = 100
const DEFAULT_PORT: u16 = 8080

// Type parameters: single uppercase or PascalCase
fn max[T](a: T, b: T) -> T { ... }
struct Pair[Key, Value] { ... }
```

### Operators

```klar
// Arithmetic
+  -  *  /  %           // Standard (trap on overflow)
+% -% *%                // Wrapping (overflow wraps)
+| -| *|                // Saturating (clamp to min/max)

// Comparison
==  !=  <  >  <=  >=

// Logical
and  or  not

// Bitwise
&  |  ^  ~  <<  >>

// Assignment
=  +=  -=  *=  /=

// Reference
&     // Immutable borrow
&mut  // Mutable borrow

// Error handling
?     // Propagate error
??    // Default on None/Err
```

---

## 3. Types

### Primitive Types

| Type | Description | Range/Size |
|------|-------------|------------|
| `bool` | Boolean | `true`, `false` |
| `i8`, `i16`, `i32`, `i64`, `i128` | Signed integers | Two's complement |
| `u8`, `u16`, `u32`, `u64`, `u128` | Unsigned integers | 0 to 2^n-1 |
| `isize`, `usize` | Pointer-sized integers | Platform dependent |
| `f32`, `f64` | Floating point | IEEE 754 |
| `char` | Unicode scalar value | 4 bytes |
| `string` | UTF-8 string | Owned, growable |

### Composite Types

```klar
// Tuple
let point: (i32, i32) = (10, 20)
let x: i32 = point.0
let y: i32 = point.1

// Array (fixed size)
let numbers: [i32; 5] = [1, 2, 3, 4, 5]
let first: i32 = numbers[0]

// Slice (view into array)
let slice: &[i32] = &numbers[1..4]

// Struct
struct Player {
    name: string
    health: i32
    position: (f32, f32)
}

// Enum
enum Direction {
    North
    South
    East
    West
}

// Enum with data
enum Message {
    Quit
    Move { x: i32, y: i32 }
    Write(string)
    Color(u8, u8, u8)
}
```

### Reference Types

```klar
T        // Owned value
&T       // Immutable reference (borrow)
&mut T   // Mutable reference (exclusive borrow)
?T       // Optional value (Option[T])
```

### Smart Pointers

```klar
Rc[T]       // Reference counted (single-threaded)
Arc[T]      // Atomic reference counted (thread-safe)
Cell[T]     // Interior mutability (copy types)
RefCell[T]  // Interior mutability (runtime checked)
```

---

## 4. Variables and Constants

### Variable Declaration

```klar
// Immutable variable (default)
let name: string = "Alice"
let count: i32 = 42

// Mutable variable
var score: i32 = 0
score = 100  // OK

// Type is REQUIRED - no inference
let x: i32 = 10       // Correct
let y = 10            // ERROR: missing type
```

### Constants

```klar
// Compile-time constant
const MAX_SIZE: usize = 1024
const PI: f64 = 3.14159265359

// Constants must have literal or comptime values
const TABLE: [i32; 3] = [1, 2, 3]
```

---

## 5. Functions

### Function Declaration

```klar
// Basic function
fn greet(name: string) -> string {
    return "Hello, " + name
}

// Multiple parameters
fn add(a: i32, b: i32) -> i32 {
    return a + b
}

// No return value
fn log_message(msg: string) {
    println(msg)
}

// Explicit return is REQUIRED
fn double(x: i32) -> i32 {
    return x * 2      // Correct
    // x * 2          // ERROR: implicit return not allowed
}
```

### Entry Point (main)

```klar
// Simple entry point
fn main() -> i32 {
    println("Hello, world!")
    return 0
}

// Entry point with command-line arguments
fn main(args: [String]) -> i32 {
    // args[0] is the source file path
    // args[1..] are user-provided arguments
    let count: i32 = args.len()
    println(count.to_string())
    return 0
}

// void return type also allowed
fn main() {
    println("No return needed")
}
```

**Running with arguments:**
```bash
klar run program.kl arg1 arg2        # args = [program.kl, arg1, arg2]
klar run program.kl -- --flag        # -- passes flags as args
```

### Methods (impl blocks)

```klar
struct Player {
    name: string
    health: i32
}

impl Player {
    // Constructor (convention: new or create)
    fn new(name: string) -> Player {
        return Player { name: name, health: 100 }
    }

    // Immutable method
    fn get_name(self: &Player) -> &string {
        return &self.name
    }

    // Mutable method
    fn take_damage(self: &mut Player, amount: i32) {
        self.health = max(0, self.health - amount)
    }

    // Consuming method (takes ownership)
    fn destroy(self: Player) {
        println("Player {self.name} destroyed")
        // self is dropped here
    }
}
```

### Closures

```klar
// Closures require explicit types
let double: fn(i32) -> i32 = |x: i32| -> i32 { return x * 2 }

// Multi-parameter closure
let add: fn(i32, i32) -> i32 = |a: i32, b: i32| -> i32 { return a + b }

// Capturing closure
let multiplier: i32 = 3
let times_n: fn(i32) -> i32 = |x: i32| -> i32 { return x * multiplier }
```

---

## 6. Control Flow

### Conditionals

```klar
// if-else (statement-based, not expression)
var result: string
if score >= 90 {
    result = "A"
} else if score >= 80 {
    result = "B"
} else {
    result = "C"
}
```

### Match

```klar
// Match on enum
let direction: Direction = Direction.North
match direction {
    North => { move_up() }
    South => { move_down() }
    East => { move_right() }
    West => { move_left() }
}

// Match with data extraction
let msg: Message = get_message()
match msg {
    Quit => { shutdown() }
    Move { x, y } => { move_to(x, y) }
    Write(text) => { println(text) }
    Color(r, g, b) => { set_color(r, g, b) }
}

// Match is statement-based - assign inside arms
var output: i32
match value {
    Some(n) => { output = n }
    None => { output = 0 }
}
```

### Loops

```klar
// Infinite loop
loop {
    if should_stop() {
        break
    }
}

// While loop
while count > 0 {
    process()
    count = count - 1
}

// For loop (iterator)
for item in items {
    process(item)
}

// For loop with index
for i in 0..10 {
    println("Index: {i}")
}

// Loop control
loop {
    if skip_condition {
        continue
    }
    if exit_condition {
        break
    }
}
```

---

## 7. Ownership and Borrowing

### Ownership Rules

1. Every value has exactly one owner
2. When the owner goes out of scope, the value is dropped
3. Ownership can be transferred (moved) to another binding

```klar
fn example() {
    let data: string = create_data()  // data owns the value
    process(data)                      // ownership transferred to process()
    // data is no longer valid here - compile error if used
}
```

### Borrowing Rules

1. You can have EITHER one mutable reference OR any number of immutable references
2. References must not outlive the referenced value

```klar
let data: Data = create_data()

// Multiple immutable borrows - OK
let a: &Data = &data
let b: &Data = &data
read(a)
read(b)

// Mutable borrow - exclusive
let c: &mut Data = &mut data
c.modify()
// Cannot use &data while &mut data exists
```

### Move vs Copy

**Copy types** (implicitly copied):
- Primitives: `i32`, `u64`, `f32`, `bool`, `char`
- Fixed arrays of copy types: `[i32; 4]`
- Tuples of copy types: `(i32, bool)`

**Move types** (ownership transferred):
- `string`
- Collections: `List[T]`, `Map[K,V]`, `Set[T]`
- User structs (unless implementing Copy)
- `Rc[T]`, `Arc[T]`

```klar
// Copy type - original still valid
let a: i32 = 42
let b: i32 = a
println("{a} {b}")  // Both valid

// Move type - original invalidated
let s1: string = "hello"
let s2: string = s1
// println(s1)  // ERROR: s1 was moved
println(s2)     // OK
```

### No Stored References

Klar does not allow storing references in structs:

```klar
// NOT ALLOWED
struct Parser {
    input: &string  // ERROR: cannot store reference
}

// INSTEAD: Own the data
struct Parser {
    input: string
}

// OR: Use indices
struct Selection {
    buffer_id: usize
    start: usize
    end: usize
}
```

---

## 8. Error Handling

### Result Type

```klar
enum Result[T, E] {
    Ok(T)
    Err(E)
}

fn read_file(path: string) -> Result[string, IoError] {
    if not file_exists(path) {
        return Err(IoError.NotFound(path))
    }
    let contents: string = do_read(path)
    return Ok(contents)
}
```

### Error Propagation with ?

```klar
fn load_config(path: string) -> Result[Config, ConfigError] {
    let contents: string = read_file(path)?     // Propagates error
    let parsed: Toml = parse_toml(contents)?    // Propagates error
    let config: Config = Config.from_toml(parsed)?
    return Ok(config)
}
```

### Option Type

```klar
enum Option[T] {
    Some(T)
    None
}

// Shorthand syntax
?T  // Equivalent to Option[T]

fn find_user(id: i64) -> ?User {
    return users.get(id)  // Returns None if not found
}

// Usage
let user: ?User = find_user(42)
match user {
    Some(u) => { greet(u) }
    None => { println("Not found") }
}
```

### Default Values

```klar
// Default on None
let name: string = get_name() ?? "Anonymous"

// Default on Err
let config: Config = load_config() ?? Config.default()
```

### Custom Error Types

```klar
enum ConfigError {
    NotFound(string)
    ParseError { line: i32, message: string }
    ValidationError(string)
    IoError(IoError)
}

impl ConfigError {
    fn message(self: &ConfigError) -> string {
        return match self {
            NotFound(path) => { "Config not found: {path}" }
            ParseError { line, message } => { "Line {line}: {message}" }
            ValidationError(msg) => { "Validation failed: {msg}" }
            IoError(e) => { "IO error: {e}" }
        }
    }
}
```

---

## 9. Generics

### Generic Functions

```klar
fn max[T: Ordered](a: T, b: T) -> T {
    if a > b {
        return a
    }
    return b
}

// Multiple type parameters
fn swap[A, B](pair: (A, B)) -> (B, A) {
    return (pair.1, pair.0)
}

// Multiple trait bounds
fn print_sorted[T: Ordered + Printable](items: &[T]) {
    let sorted: List[T] = sort(items)
    for item in sorted {
        println("{item}")
    }
}
```

### Generic Structs

```klar
struct Pair[A, B] {
    first: A
    second: B
}

let pair: Pair[i32, string] = Pair { first: 42, second: "hello" }
```

### Generic Enums

```klar
enum Result[T, E] {
    Ok(T)
    Err(E)
}

enum Option[T] {
    Some(T)
    None
}
```

### Where Clauses

```klar
fn merge[K, V](a: Map[K, V], b: Map[K, V]) -> Map[K, V]
where
    K: Hashable + Eq
    V: Clone
{
    // ...
}
```

---

## 10. Traits

### Trait Definition

```klar
trait Printable {
    fn to_string(self: &Self) -> string

    // Default implementation
    fn print(self: &Self) {
        println(self.to_string())
    }
}
```

### Trait Implementation

```klar
impl Player: Printable {
    fn to_string(self: &Player) -> string {
        return "Player({self.name}, health={self.health})"
    }
}
```

### Builtin Traits

| Trait | Purpose | Methods |
|-------|---------|---------|
| `Eq` | Equality | `==`, `!=` |
| `Ordered` | Ordering | `<`, `>`, `<=`, `>=`, `compare()` |
| `Clone` | Explicit copy | `clone()` |
| `Drop` | Cleanup | `drop()` (called automatically) |

```klar
// Using builtin traits
fn equals[T: Eq](a: T, b: T) -> bool {
    return a == b
}

// Custom Drop implementation
struct FileHandle {
    fd: i32
}

impl FileHandle: Drop {
    fn drop(self: &mut FileHandle) {
        close_fd(self.fd)
    }
}
```

### Trait Bounds

```klar
// Single bound
fn sort[T: Ordered](items: &mut [T]) { ... }

// Multiple bounds
fn process[T: Clone + Printable](item: T) { ... }

// Bounds on impl
impl[T: Eq] List[T] {
    fn contains(self: &List[T], item: &T) -> bool { ... }
}
```

---

## 11. Modules

### Module Declaration

```klar
// In file: http_client.kl
module http_client

pub struct Client { ... }
pub fn create() -> Client { ... }

// Private (default)
struct ConnectionPool { ... }
fn manage_pool(pool: &mut ConnectionPool) { ... }
```

### Imports

```klar
// Import specific items
import std.collections.{List, Map}
import std.io.{read_file, write_file}

// Import all public items
import http_client.*

// Aliased import
import std.collections.HashMap as Map
```

### Visibility

```klar
pub struct PublicStruct { ... }     // Visible outside module
struct PrivateStruct { ... }        // Only in this module

pub fn public_function() { ... }    // Callable from outside
fn private_function() { ... }       // Only in this module

pub struct Config {
    pub name: string       // Public field
    secret: string         // Private field
}
```

---

## 12. Concurrency

### Threads

```klar
// Spawn a thread
spawn process_data(data)

// Spawn and await result
let task: Task[Result] = spawn compute(input)
let result: Result = task.await
```

### Channels

```klar
// Create channel
let pair: (Sender[Message], Receiver[Message]) = channel[Message]()
let tx: Sender[Message] = pair.0
let rx: Receiver[Message] = pair.1

// Send and receive
tx.send(Message.Data(payload))
let msg: Message = rx.recv()
```

### Async/Await

```klar
async fn fetch_data(url: string) -> Result[Data, HttpError] {
    let response: Response = http.get(url).await?
    let body: string = response.read_body().await?
    return Ok(parse(body))
}

async fn main() {
    let data: Data = fetch_data("https://api.example.com").await?
    process(data)
}
```

### Synchronization

```klar
// Mutex for exclusive access
let data: Mutex[HashMap] = Mutex.new(HashMap.new())
{
    var guard: MutexGuard[HashMap] = data.lock()
    guard.insert("key", value)
}  // Lock released

// RwLock for read-heavy workloads
let cache: RwLock[Data] = RwLock.new(data)
{
    let read: ReadGuard[Data] = cache.read()   // Many readers
}
{
    var write: WriteGuard[Data] = cache.write() // Exclusive writer
}

// Atomic types for lock-free operations
let counter: AtomicI32 = AtomicI32.new(0)
counter.fetch_add(1)
```

---

## 13. Compile-Time Programming

### Comptime Blocks

```klar
const TABLE_SIZE: usize = comptime {
    calculate_optimal_size(1000)
}

const LOOKUP: [u8; 256] = comptime {
    generate_lookup_table()
}
```

### Comptime Functions

```klar
comptime fn factorial(n: u64) -> u64 {
    if n <= 1 {
        return 1
    }
    return n * factorial(n - 1)
}

const FACT_10: u64 = factorial(10)  // Computed at compile time
```

### Conditional Compilation

```klar
const DEBUG: bool = comptime { env("DEBUG") == "1" }

fn log(msg: string) {
    if DEBUG {
        println("[DEBUG] {msg}")
    }
}

// Platform-specific code
comptime {
    if TARGET_OS == "windows" {
        pub use platform.windows.*
    } else {
        pub use platform.unix.*
    }
}
```

---

## 14. Standard Library

### Collections

```klar
// List (dynamic array)
let list: List[i32] = List.new()
list.push(1)
list.push(2)
let first: ?i32 = list.get(0)
let len: usize = list.len()

// Map (hash map)
let map: Map[string, i32] = Map.new()
map.insert("key", 42)
let value: ?i32 = map.get("key")

// Set
let set: Set[string] = Set.new()
set.insert("item")
let exists: bool = set.contains("item")
```

### I/O

```klar
// File operations
let contents: Result[string, IoError] = read_file("path.txt")
let result: Result[(), IoError] = write_file("path.txt", data)

// Console
println("Hello, world!")
let input: string = readline()
```

### String Operations

```klar
let s: string = "Hello, World!"
let len: usize = s.len()
let upper: string = s.to_uppercase()
let contains: bool = s.contains("World")
let parts: List[string] = s.split(", ")
let trimmed: string = s.trim()
```

---

## 15. Common Patterns

### Builder Pattern

```klar
struct RequestBuilder {
    method: string
    url: string
    headers: Map[string, string]
}

impl RequestBuilder {
    fn new() -> RequestBuilder {
        return RequestBuilder {
            method: "GET",
            url: "",
            headers: Map.new()
        }
    }

    fn method(self: RequestBuilder, m: string) -> RequestBuilder {
        return RequestBuilder { method: m, ..self }
    }

    fn url(self: RequestBuilder, u: string) -> RequestBuilder {
        return RequestBuilder { url: u, ..self }
    }

    fn build(self: RequestBuilder) -> Request {
        return Request {
            method: self.method,
            url: self.url,
            headers: self.headers
        }
    }
}

// Usage
let request: Request = RequestBuilder.new()
    .method("POST")
    .url("https://api.example.com")
    .build()
```

### RAII / Resource Management

```klar
struct FileHandle {
    fd: i32
}

impl FileHandle {
    fn open(path: string) -> Result[FileHandle, IoError] {
        let fd: i32 = sys_open(path)?
        return Ok(FileHandle { fd: fd })
    }
}

impl FileHandle: Drop {
    fn drop(self: &mut FileHandle) {
        sys_close(self.fd)
    }
}

// File automatically closed when handle goes out of scope
fn process_file(path: string) -> Result[(), IoError] {
    let file: FileHandle = FileHandle.open(path)?
    // ... use file ...
    return Ok(())
}  // file.drop() called here
```

### Error Context

```klar
fn load_user_config(user_id: i64) -> Result[Config, AppError] {
    let path: string = get_config_path(user_id)

    let config: Config = load_config(path)
        .map_err(|e: ConfigError| -> AppError {
            return AppError.UserConfigFailed {
                user_id: user_id,
                cause: e.message()
            }
        })?

    return Ok(config)
}
```

### Fallback Chain

```klar
fn get_config() -> Config {
    return load_user_config()
        ?? load_system_config()
        ?? Config.default()
}
```

---

## 16. Security Guidelines

### Input Validation

Always validate external input:

```klar
fn process_input(input: string) -> Result[Command, InputError] {
    // Check length
    if input.len() > MAX_INPUT_LENGTH {
        return Err(InputError.TooLong)
    }

    // Check format
    if not is_valid_format(input) {
        return Err(InputError.InvalidFormat)
    }

    return parse_command(input)
}
```

### Integer Safety

```klar
// Standard operators trap on overflow (safe default)
let result: i32 = a + b  // Traps if overflow

// Explicit overflow handling for untrusted input
let result: i32 = a +| b           // Saturating
let result: i32 = a +% b           // Wrapping
let result: ?i32 = a.checked_add(b) // Returns None on overflow
```

### Bounds Checking

```klar
// Automatic bounds checking (safe default)
let x: i32 = array[index]  // Traps if out of bounds

// Unchecked access (only when bounds pre-validated)
// SAFETY: index validated above
unsafe {
    let x: i32 = array.get_unchecked(index)
}
```

### Path Traversal Prevention

```klar
fn safe_read(base_dir: string, user_path: string) -> Result[string, PathError] {
    if user_path.contains("..") {
        return Err(PathError.TraversalAttempt)
    }

    let full: string = join_path(base_dir, user_path)
    let canonical: string = canonicalize(full)?

    if not canonical.starts_with(base_dir) {
        return Err(PathError.OutsideBaseDir)
    }

    return read_file(canonical)
}
```

### Unsafe Blocks

```klar
// Unsafe code must document safety invariants
// SAFETY: We verified index < len on line 42
unsafe {
    array.get_unchecked(index)
}

// Never use unsafe to bypass ownership
// (Fix your design instead)
```

---

## Quick Reference

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Types | PascalCase | `PlayerState` |
| Functions | snake_case | `create_player` |
| Variables | snake_case | `player_count` |
| Constants | UPPER_SNAKE | `MAX_SIZE` |

### Function Naming Patterns

| Prefix | Meaning |
|--------|---------|
| `new`, `create` | Constructor |
| `from_*` | Conversion from |
| `to_*` | Conversion to |
| `get_*`, `set_*` | Accessor/mutator |
| `is_*`, `has_*` | Boolean query |
| `try_*` | Fallible (returns Result) |

### Self Parameter

| Syntax | Meaning |
|--------|---------|
| `self: Type` | Takes ownership |
| `self: &Type` | Borrows immutably |
| `self: &mut Type` | Borrows mutably |

---

*Klar Language Reference — See `klar --version` for compiler version*
