# 🦀 Complete Rust Guide — Zero to Master

> **The ultimate Rust sheet — none to advanced.**
> If you study only this, you'll go from "never touched Rust" to confidently building production systems.

---

## 📑 Table of Contents

**PART 1 — GETTING STARTED (1–8)**
1. Why Rust? Philosophy & Where It Shines
2. Installation — rustup, cargo, rustc
3. Your First Rust Program
4. Cargo — The Build Tool
5. Project Structure
6. The `cargo` Command — Daily Cheat Sheet
7. Formatting, Linting, Conventions
8. Useful Resources & Playground

**PART 2 — LANGUAGE BASICS (9–22)**
9. Variables, Mutability & Shadowing
10. Constants & Statics
11. Basic Types (Scalar & Compound)
12. Operators & Type Conversion
13. Control Flow — if, loop, while, for
14. Functions
15. Expressions vs Statements
16. Strings — `String`, `&str`, `&String`
17. Tuples & Arrays
18. Slices
19. Vectors (`Vec<T>`)
20. HashMap & HashSet
21. Comments & Documentation
22. Modules — Code Organization

**PART 3 — OWNERSHIP, BORROWING, LIFETIMES (23–32)**
23. The Ownership Model — Move Semantics
24. References & Borrowing
25. Mutable References (Exclusive Access)
26. The Borrow Checker
27. The Slice Type Revisited
28. Lifetimes — Why They Exist
29. Lifetime Annotations
30. Static Lifetime
31. Lifetime Elision Rules
32. Common Borrow Checker Patterns & Fixes

**PART 4 — TYPES, STRUCTS, ENUMS, TRAITS (33–46)**
33. Structs — Named, Tuple, Unit
34. Methods & Associated Functions (`impl`)
35. Enums — Algebraic Data Types
36. The `Option<T>` Type — No Nulls
37. The `Result<T, E>` Type — No Exceptions
38. `match` — Pattern Matching
39. `if let`, `while let`, `let else`
40. Traits — Rust's Interfaces
41. Default Implementations & Trait Bounds
42. Trait Objects (`dyn Trait`)
43. Generics
44. Common Standard Traits (`Debug`, `Display`, `Clone`, `Copy`, etc.)
45. Operator Overloading
46. Newtype Pattern

**PART 5 — ERROR HANDLING (47–52)**
47. Panicking vs Recoverable Errors
48. The `?` Operator
49. Custom Error Types
50. `Box<dyn Error>` for Flexible Errors
51. The `thiserror` & `anyhow` Crates
52. Error Handling Best Practices

**PART 6 — COLLECTIONS, ITERATORS, CLOSURES (53–62)**
53. Closures — Capture Rules
54. `FnOnce`, `FnMut`, `Fn`
55. Iterators — The Lazy Powerhouse
56. Iterator Adapters (`map`, `filter`, `fold`, etc.)
57. Consuming Iterators (`collect`, `sum`, `count`, etc.)
58. Custom Iterator Implementation
59. Standard Collections Deep Dive
60. `String` & `&str` Tricks
61. Working with Binary Data (`Vec<u8>`, `&[u8]`)
62. Sorting & Comparison

**PART 7 — SMART POINTERS & INTERIOR MUTABILITY (63–70)**
63. `Box<T>` — Heap Allocation
64. `Rc<T>` — Reference Counting
65. `Arc<T>` — Atomic Reference Counting
66. `RefCell<T>` & Interior Mutability
67. `Mutex<T>` & `RwLock<T>`
68. `Cell<T>` for Copy Types
69. Common Patterns: `Rc<RefCell<T>>`, `Arc<Mutex<T>>`
70. Drop Trait & RAII

**PART 8 — CONCURRENCY (71–80)**
71. Threads — `std::thread`
72. `move` Closures
73. Channels — `mpsc`
74. Shared State with `Arc<Mutex<T>>`
75. The `Send` and `Sync` Traits
76. Async/Await Fundamentals
77. Tokio Runtime
78. Async Channels (`tokio::sync`)
79. `select!` and Concurrent Futures
80. Async Best Practices

**PART 9 — STANDARD LIBRARY & ECOSYSTEM (81–92)**
81. File I/O & `std::fs`
82. Working with `Path` & `PathBuf`
83. Environment Variables & CLI Args
84. `std::process` — Running Subprocesses
85. JSON with `serde`
86. HTTP Client with `reqwest`
87. HTTP Server with `axum`
88. Logging with `tracing`
89. Database with `sqlx`
90. CLI Apps with `clap`
91. Testing — Unit, Integration, Property
92. Benchmarking & Profiling

**PART 10 — ADVANCED (93–100)**
93. Macros — `macro_rules!` & Procedural
94. `unsafe` Rust
95. FFI — Calling C from Rust
96. Build Scripts & `build.rs`
97. Features & Conditional Compilation
98. Cross-Compilation
99. Publishing to crates.io
100. Performance Optimization & Profiling

---

## ⚡ The Modern Rust Stack (2026)

| Layer | Pick |
|-------|------|
| **Rust version** | 1.78+ (always use latest stable) |
| **Edition** | 2021 (or 2024 when stabilized) |
| **Build tool** | Cargo (built-in) |
| **Async runtime** | Tokio |
| **Web framework** | Axum (or Actix Web, Rocket) |
| **ORM/DB** | SQLx (compile-time checked) or SeaORM / Diesel |
| **Validation** | `validator` crate |
| **Serialization** | `serde` + `serde_json` |
| **Logging** | `tracing` + `tracing-subscriber` |
| **Tests** | Built-in `cargo test` + `proptest` for property tests |
| **CLI** | `clap` v4 |
| **HTTP client** | `reqwest` |
| **Errors** | `thiserror` (libs) + `anyhow` (apps) |

---

## 🎯 What Makes Rust Different?

| Concept | Rust's Approach |
|---------|-----------------|
| **Memory safety** | Compile-time ownership (no GC, no segfaults) |
| **Nulls** | Doesn't exist! `Option<T>` instead |
| **Exceptions** | Doesn't exist! `Result<T, E>` instead |
| **Concurrency safety** | Compile-time data race prevention |
| **Performance** | Zero-cost abstractions, ~C++ speed |
| **Error handling** | Explicit, type-system enforced |

> **Rust trades a steeper learning curve for compile-time safety guarantees you can't get anywhere else.**

---

# 1️⃣ GETTING STARTED

---

## 1. Why Rust? Philosophy & Where It Shines

**Rust** = systems language by Mozilla (now Rust Foundation, 2010+). Designed for:
- **Memory safety without GC** — ownership + borrowing at compile time
- **Zero-cost abstractions** — high-level code, low-level speed
- **Fearless concurrency** — data races prevented by the compiler
- **Cargo** — best-in-class tooling out of the box

**Sweet spots:**
- Systems / OS / embedded (kernels, firmware, drivers)
- Game engines (Bevy)
- Browsers (Servo, Firefox components)
- WebAssembly
- Performance-critical services (Cloudflare workers, Discord backend)
- Crypto / blockchain (Solana, Polkadot)
- CLI tools (ripgrep, fd, bat, zoxide)

**Not great for:**
- Quick scripts (use Python)
- Heavy data science (use Python)
- Rapid prototyping with frequent type changes
- Beginners learning to program (steep curve)

**Rust vs other languages:**

| Feature | Rust | C++ | Go | Java |
|---------|------|-----|----|----- |
| Memory safety | Compile-time | Manual | GC | GC |
| Concurrency safety | ✅ Compile-time | ❌ | Partial | ❌ |
| Performance | C++ class | Best | Fast | Fast (after JIT) |
| Compile speed | Slow | Slow | Fast | Medium |
| Learning curve | Steep | Steep | Easy | Medium |
| GC | ❌ | ❌ | ✅ | ✅ |
| Null | ❌ | ✅ | ✅ | ✅ |
| Exceptions | ❌ | ✅ | ❌ | ✅ |
| Cargo | ✅ | ❌ | ✅ (go mod) | Maven/Gradle |

---

## 2. Installation — rustup, cargo, rustc

```bash
# Install rustup (manages toolchains)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Update
rustup update

# Toolchains
rustup install stable nightly
rustup default stable
rustup show

# Add target (for cross-compile / WASM)
rustup target add wasm32-unknown-unknown
rustup target add x86_64-unknown-linux-musl

# Components
rustup component add rustfmt clippy rust-analyzer

# Verify
rustc --version          # rustc 1.78.0
cargo --version
```

**Recommended IDE setup:**
- **VS Code** + **rust-analyzer** extension (best)
- **RustRover** (JetBrains, paid)
- **Neovim** + rust-analyzer LSP

---

## 3. Your First Rust Program

```bash
cargo new hello
cd hello
```

```rust
// src/main.rs (auto-generated)
fn main() {
    println!("Hello, world!");
}
```

```bash
cargo run                    # compile + run
cargo build                  # compile to target/debug/hello
cargo build --release        # optimized → target/release/hello
./target/release/hello
```

**Anatomy:**
- `fn main()` — entry point
- `println!` — macro (note the `!`)
- Semicolons end statements
- 4-space indent (no tabs by convention)

---

## 4. Cargo — The Build Tool

```toml
# Cargo.toml
[package]
name = "myapp"
version = "0.1.0"
edition = "2021"
authors = ["Your Name <you@example.com>"]
license = "MIT"
description = "My awesome app"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.36", features = ["full"] }
reqwest = "0.12"

[dev-dependencies]
mockall = "0.12"
proptest = "1.4"

[features]
default = ["postgres"]
postgres = []
sqlite = []

[profile.release]
opt-level = 3
lto = true                # link-time optimization
strip = true              # strip debug symbols
codegen-units = 1         # better perf, slower compile
panic = "abort"           # smaller binary
```

```bash
# Add a dependency
cargo add serde --features derive
cargo add tokio --features full
cargo add reqwest

# Remove
cargo remove serde

# Update
cargo update
cargo update -p serde

# Show dependency tree
cargo tree

# Check without building
cargo check                   # fast! type-checks only
```

**`Cargo.lock`** — pins exact versions. **Commit it for binaries**, but generally not for libraries (libraries should be flexible).

---

## 5. Project Structure

**Default binary crate:**
```
myapp/
├── Cargo.toml
├── Cargo.lock
├── src/
│   └── main.rs              # entry for binary
└── target/                  # build artifacts (gitignore)
```

**Library + binary:**
```
myapp/
├── Cargo.toml
├── src/
│   ├── lib.rs               # library root
│   ├── main.rs              # binary entry (can use lib)
│   ├── api/
│   │   ├── mod.rs
│   │   └── handlers.rs
│   ├── store/
│   │   └── mod.rs
│   └── models.rs
├── tests/                   # integration tests
│   └── api_test.rs
├── benches/                 # benchmarks
│   └── parser_bench.rs
├── examples/                # cargo run --example name
│   └── demo.rs
└── build.rs                 # optional build script
```

**Workspace** (multiple crates):
```toml
# Top-level Cargo.toml
[workspace]
members = ["app", "lib-core", "lib-db"]

[workspace.dependencies]
serde = "1.0"
```

---

## 6. The `cargo` Command — Daily Cheat Sheet

```bash
cargo new myapp                 # binary crate
cargo new mylib --lib           # library crate
cargo init                      # in existing directory

cargo run                       # build + run
cargo run --release             # optimized
cargo run -- arg1 arg2          # pass args
cargo run --example demo        # run an example

cargo build                     # build
cargo build --release
cargo check                     # type-check only (FAST, use often!)

cargo test                      # run all tests
cargo test foo                  # tests matching "foo"
cargo test -- --nocapture       # show stdout
cargo test --release            # test release build

cargo bench                     # run benchmarks (nightly or criterion)

cargo doc --open                # build + open docs
cargo clean                     # remove target/

cargo fmt                       # format
cargo fmt -- --check            # check formatting
cargo clippy                    # lint
cargo clippy -- -W clippy::all  # stricter
cargo clippy --fix              # auto-fix
```

**Useful subcommands (install separately):**

```bash
cargo install cargo-watch       # cargo watch -x run
cargo install cargo-edit        # cargo add / cargo remove
cargo install cargo-expand      # see macro-expanded code
cargo install cargo-audit       # security audit
cargo install cargo-outdated    # find outdated deps
cargo install cargo-deny        # license/security checks
cargo install cargo-flamegraph  # profiling
cargo install bacon             # background continuous check/test
```

---

## 7. Formatting, Linting, Conventions

```bash
cargo fmt                       # rustfmt — official formatter
cargo clippy                    # advanced lints
cargo clippy --all-targets --all-features -- -D warnings   # CI gate
```

**Naming conventions:**
- `snake_case` for: variables, functions, modules, files
- `CamelCase` for: types, traits, enum variants
- `SCREAMING_SNAKE_CASE` for: constants, statics
- Avoid `get_` prefix for getters → `fn name(&self) -> &str`, not `fn get_name`
- Iterators end in: `.iter()`, `.into_iter()`, `.iter_mut()`

**Rust style:**
- 4-space indent
- No trailing whitespace
- Lines ≤ 100 chars
- Trailing commas in multiline lists

---

## 8. Useful Resources & Playground

- **https://play.rust-lang.org** — playground
- **https://doc.rust-lang.org/book/** — The Rust Book (read it!)
- **https://doc.rust-lang.org/std/** — stdlib docs
- **https://docs.rs/** — crate docs
- **https://rust-lang.github.io/api-guidelines/** — API design
- **https://rustlings.cool** — interactive exercises
- **https://github.com/rust-unofficial/awesome-rust** — curated list

---

# 2️⃣ LANGUAGE BASICS

---

## 9. Variables, Mutability & Shadowing

```rust
let x = 5;              // immutable by default!
// x = 6;               // COMPILE ERROR

let mut y = 5;          // mutable
y = 6;                  // OK

// Shadowing — re-declare with let
let z = 5;
let z = z + 1;          // new variable; old z still 5 (but inaccessible)
let z = z * 2;          // = 12

// Shadowing CAN change type
let spaces = "   ";
let spaces = spaces.len();   // now an integer

// Type annotation
let x: i32 = 42;
let s: String = String::from("hello");
let v: Vec<i32> = Vec::new();
```

> **Immutability by default** = Rust's safety philosophy. Mutate only when explicitly needed.

---

## 10. Constants & Statics

```rust
const MAX_USERS: u32 = 100_000;            // compile-time, must be typed
const PI: f64 = 3.14159;

static APP_NAME: &str = "MyApp";           // 'static lifetime, fixed memory
static mut COUNTER: u32 = 0;               // mutable static — UNSAFE to access!

// Underscores in numeric literals for readability
const ONE_MILLION: u64 = 1_000_000;
```

> **Convention:** prefer `const` over `static` unless you specifically need a fixed memory address (rare).

---

## 11. Basic Types (Scalar & Compound)

```rust
// Integers
let a: i8  = -128;        // -128 to 127
let b: i16 = ...; i32; i64; i128;
let c: u8  = 255;         // 0 to 255 — also called byte
let d: u16, u32, u64, u128;
let e: isize, usize;      // pointer-sized (32 or 64 bit)

// Default: i32, f64
let n = 42;               // i32
let f = 3.14;             // f64

// Numeric literals
let dec = 98_222;
let hex = 0xff;
let oct = 0o77;
let bin = 0b1111_0000;
let byte = b'A';          // u8 = 65

// Type suffixes
let x = 42u64;
let y = 3.14f32;

// Floats
let f: f32 = 3.14;
let f: f64 = 3.14;        // default

// Booleans
let t: bool = true;

// Characters — 4 bytes, full Unicode
let c: char = 'A';
let heart: char = '❤';
let chinese: char = '中';
// NOT '\0'-terminated; not the same as C char (u8)
```

---

## 12. Operators & Type Conversion

```rust
// Arithmetic
+ - * / %                       // % integer modulo (use .rem_euclid() for non-negative)

// Comparison
== != < <= > >=

// Logical
&& || !                         // short-circuit

// Bitwise
& | ^ << >> !

// No ++/-- — use += 1, -= 1

// Type conversion — EXPLICIT, with `as`
let i: i32 = 10;
let f: f64 = i as f64;
let u: u8 = i as u8;            // can truncate / wrap silently — be careful

// Safer conversions
let i: i64 = 1_000_000;
let n: i32 = i.try_into().unwrap();   // returns Result

// From / Into
let s: String = String::from("hi");
let s: String = "hi".to_string();
let s: String = "hi".into();    // type inferred
```

> **Rust is strict about conversions.** Even `i32 → i64` requires `as` or `From::from`. No implicit widening.

---

## 13. Control Flow — `if`, `loop`, `while`, `for`

### `if` — an EXPRESSION, returns a value

```rust
let x = 5;
if x > 0 { println!("positive"); }
else if x < 0 { println!("negative"); }
else { println!("zero"); }

// As expression
let parity = if x % 2 == 0 { "even" } else { "odd" };
// Both arms must return same type!
```

### `loop` — infinite, can return a value with `break`

```rust
let result = loop {
    let x = something();
    if x.is_done() { break x; }   // returns x from loop
};

// Labels for nested loops
'outer: for i in 0..10 {
    for j in 0..10 {
        if i * j > 50 { break 'outer; }
    }
}
```

### `while` & `for`

```rust
while x > 0 { x -= 1; }

// For — iterates over anything that implements IntoIterator
for i in 0..10 { ... }              // 0, 1, ..., 9
for i in 0..=10 { ... }             // 0, 1, ..., 10 (inclusive)
for x in vec.iter() { ... }
for x in &vec { ... }               // sugar for vec.iter()
for x in vec.iter_mut() { ... }     // mutable refs
for x in vec.into_iter() { ... }    // takes ownership

// With index
for (i, x) in vec.iter().enumerate() { ... }
```

### `match` — discussed in #38 (huge topic)

---

## 14. Functions

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b                          // NO semicolon = return expression
}

fn greet(name: &str) {            // no return type = returns ()
    println!("Hi, {}", name);
}

fn divmod(a: i32, b: i32) -> (i32, i32) {    // return tuple
    (a / b, a % b)
}

let (q, r) = divmod(17, 5);

// Functions are first-class values
fn apply(f: fn(i32) -> i32, x: i32) -> i32 { f(x) }
let double = |x| x * 2;
apply(double, 5);

// `return` keyword (rarely needed except early returns)
fn check(x: i32) -> bool {
    if x < 0 { return false; }
    x % 2 == 0
}
```

---

## 15. Expressions vs Statements

**Rust is expression-oriented.** Most things produce a value.

```rust
// Statement — does NOT return a value, ends with ;
let x = 5;

// Expression — returns a value, NO trailing ;
let y = {
    let a = 3;
    let b = 4;
    a + b               // ← no ;
};                      // y = 7

// Adding ; turns expression into statement (returns ())
let z = { 5; };         // z = () — surprise!

// Common gotcha
fn f() -> i32 {
    5;                  // ERROR — `;` makes it a statement, returns ()
}
fn f() -> i32 {
    5                   // OK
}
```

---

## 16. Strings — `String`, `&str`, `&String`

**The most confusing thing for beginners.**

```rust
// &str — string slice, immutable, often a borrow
let s: &str = "hello";              // a string LITERAL is &'static str
let s2: &str = &string_var;         // borrow of String

// String — owned, mutable, heap-allocated, growable
let mut s: String = String::new();
let s: String = String::from("hello");
let s: String = "hello".to_string();
let s: String = "hello".to_owned();
let s: String = format!("{}-{}", a, b);

// Modify
s.push_str(" world");
s.push('!');
s += "...";                          // also works
let combined = s1 + &s2;             // s1 moved!

// Convert
let s: &str = &my_string;            // String → &str (cheap deref)
let s: String = my_str.to_string();  // &str → String (heap alloc)

// Indexing — NOT allowed by integer (UTF-8!)
// let c = s[0];                     // ERROR
let c = s.chars().nth(0);            // Option<char>
let b = s.as_bytes()[0];             // u8

// Iterate
for c in s.chars()  { println!("{}", c); }       // chars (Unicode)
for b in s.bytes()  { println!("{}", b); }       // bytes (u8)
for (i, c) in s.char_indices() { ... }           // byte index + char

// Slicing — BY BYTES, must be on char boundary
let hello = &s[0..5];                // dangerous if not boundary
```

> **Rule of thumb:** function PARAMETERS take `&str` (most flexible). Return `String` when you OWN the data.

---

## 17. Tuples & Arrays

```rust
// Tuple — fixed-size, mixed types
let t: (i32, f64, &str) = (1, 3.14, "hi");
let (x, y, z) = t;          // destructure
let first = t.0;            // .index access

// Unit type — empty tuple, like void
let u: () = ();

// Array — fixed-size, all SAME type, stack-allocated
let arr: [i32; 5] = [1, 2, 3, 4, 5];
let zeros: [i32; 100] = [0; 100];       // 100 zeros
let len = arr.len();
let first = arr[0];

for x in arr.iter() { ... }
arr.contains(&3);
```

> **Arrays are fixed size, on the stack. For dynamic size, use `Vec<T>`.**

---

## 18. Slices

**A slice = view into contiguous data (no ownership).**

```rust
let arr = [1, 2, 3, 4, 5];
let s: &[i32] = &arr[1..4];     // [2, 3, 4]

let v = vec![1, 2, 3, 4, 5];
let s: &[i32] = &v[0..3];

// String slices
let s = String::from("hello world");
let hello: &str = &s[0..5];
let world: &str = &s[6..11];

// Common idiom — accept slices in functions for flexibility
fn sum(nums: &[i32]) -> i32 { nums.iter().sum() }
sum(&arr);
sum(&v);
sum(&v[2..]);
```

---

## 19. Vectors (`Vec<T>`)

```rust
let mut v: Vec<i32> = Vec::new();
let mut v = vec![1, 2, 3];          // macro literal
let v = Vec::from([1, 2, 3]);

v.push(4);
v.pop();                             // returns Option<T>
v.insert(0, 99);
v.remove(0);
v.len();
v.is_empty();
v.clear();

// Access
let x: i32 = v[0];                   // panics if out of bounds
let x: Option<&i32> = v.get(0);      // safe
let x: i32 = *v.get(0).unwrap_or(&0);

// Iterate
for x in &v { println!("{}", x); }
for x in &mut v { *x *= 2; }
for x in v { ... }                   // consumes vector

// Useful
v.contains(&5);
v.sort();
v.sort_by(|a, b| b.cmp(a));          // descending
v.dedup();
v.reverse();
v.iter().sum::<i32>();
v.iter().max();
v.iter().min();

// Preallocate (perf)
let mut v = Vec::with_capacity(1000);
```

---

## 20. HashMap & HashSet

```rust
use std::collections::{HashMap, HashSet};

let mut map: HashMap<String, i32> = HashMap::new();
map.insert("a".to_string(), 1);
map.insert("b".to_string(), 2);

// Access
let v: Option<&i32> = map.get("a");
let v: i32 = *map.get("a").unwrap_or(&0);
map.contains_key("a");

// Or insert if missing
let count = map.entry("c".to_string()).or_insert(0);
*count += 1;                         // common counter pattern!

// Iterate
for (k, v) in &map { println!("{}: {}", k, v); }

// Remove
map.remove("a");

// Initialize from pairs
let map: HashMap<_, _> = [("a", 1), ("b", 2)].iter().cloned().collect();

// HashSet
let mut set = HashSet::new();
set.insert("a");
set.contains("a");
set.remove("a");

// BTreeMap / BTreeSet — sorted versions, slower but ordered iteration
```

---

## 21. Comments & Documentation

```rust
// Line comment
/* Block comment */

/// Documentation comment for the NEXT item
/// Markdown supported!
///
/// # Examples
/// ```
/// let x = my_function(5);
/// assert_eq!(x, 10);
/// ```
fn my_function(x: i32) -> i32 { x * 2 }

//! Inner doc comment — describes the ENCLOSING item
//! Usually at the top of lib.rs or mod.rs
```

```bash
cargo doc --open                    # build & view your docs
cargo test --doc                    # run examples in docs as tests!
```

---

## 22. Modules — Code Organization

```rust
// src/lib.rs (or main.rs)
mod math;                            // looks for src/math.rs OR src/math/mod.rs

pub mod api;                         // public module
mod internal;                        // private to crate

use math::add;                       // bring item into scope
use std::collections::HashMap;
use std::io::{self, Read, Write};    // grouped imports
use std::*;                          // glob import (avoid in production)

pub use api::handlers::*;            // re-export
```

```rust
// src/math.rs
pub fn add(a: i32, b: i32) -> i32 { a + b }    // exported
fn helper() { ... }                              // private to module

pub mod advanced {
    pub fn integrate() { ... }
}
```

```rust
// Nested module
pub mod api {
    pub mod handlers {
        pub fn list_users() { ... }
    }
}

// Usage from outside
crate::api::handlers::list_users();
super::something();                  // parent module
self::something();                   // current module
```

**Visibility:**
- `pub` — visible everywhere
- `pub(crate)` — visible inside this crate only
- `pub(super)` — visible to parent module
- (none) — private to current module

---

# 3️⃣ OWNERSHIP, BORROWING, LIFETIMES — Rust's Soul

---

## 23. The Ownership Model — Move Semantics

**Rust's killer feature. Pay attention here.**

**Rules:**
1. Every value has a single **owner**.
2. When the owner goes out of scope, the value is **dropped** (freed).
3. There can be at most ONE owner at a time.

```rust
{
    let s = String::from("hello");   // s owns the String
    // use s...
}                                    // s goes out of scope; String is dropped
```

### Move

```rust
let s1 = String::from("hello");
let s2 = s1;                         // OWNERSHIP MOVES to s2
// println!("{}", s1);               // ERROR — s1 no longer valid

// To make a deep copy:
let s2 = s1.clone();                 // both valid; cost is duplication
```

### Move in functions

```rust
fn takes(s: String) { /* uses s */ }   // s moved in
fn gives() -> String { String::from("hi") }   // returns ownership

let s = String::from("hello");
takes(s);
// println!("{}", s);                // ERROR — s was moved into takes()
```

### Copy types

**Primitive types implement `Copy` — copied on assignment, no move.**

```rust
let x = 5;
let y = x;                           // x is COPIED
println!("{}, {}", x, y);            // both valid

// Copy types: i32, u32, f64, bool, char, &T, fixed-size tuples of Copy types
// NOT Copy: String, Vec<T>, HashMap, anything heap-allocated
```

---

## 24. References & Borrowing

**A reference (`&T`) is a pointer that borrows without taking ownership.**

```rust
fn len(s: &String) -> usize { s.len() }    // borrow, don't take

let s = String::from("hello");
let n = len(&s);                            // pass reference
println!("{}, {}", s, n);                   // s still valid!

// Reference syntax
let s = String::from("hello");
let r: &String = &s;                        // immutable reference
println!("{}", r);
```

**Multiple immutable references allowed:**

```rust
let s = String::from("hi");
let r1 = &s;
let r2 = &s;
let r3 = &s;
println!("{} {} {}", r1, r2, r3);           // all fine
```

---

## 25. Mutable References (Exclusive Access)

```rust
fn append(s: &mut String) { s.push_str(" world"); }

let mut s = String::from("hello");
append(&mut s);
println!("{}", s);                          // "hello world"
```

**THE BORROW RULE:**

> At any moment, you can have EITHER:
> - **Many immutable references** (`&T`), OR
> - **Exactly one mutable reference** (`&mut T`).

```rust
let mut s = String::from("hi");
let r1 = &s;
let r2 = &s;
let r3 = &mut s;                            // ERROR — can't have & while &mut needed
                                            // (and vice versa)
println!("{} {} {}", r1, r2, r3);
```

**The compiler enforces this at compile time. Prevents data races.**

```rust
// Fine — scope of r1 ends before r2 is created
let mut s = String::from("hi");
let r1 = &s;
println!("{}", r1);                         // r1 last used here
let r2 = &mut s;                            // OK now (NLL — Non-Lexical Lifetimes)
r2.push_str("!");
```

---

## 26. The Borrow Checker

**The "feature" beginners love to hate — but it's protecting you.**

Common errors and what they mean:

```rust
// "cannot borrow `x` as mutable, as it is also borrowed as immutable"
let mut v = vec![1, 2, 3];
let first = &v[0];
v.push(4);                                  // ERROR — would invalidate `first` if vec reallocates
println!("{}", first);

// Fix: scope them
let mut v = vec![1, 2, 3];
{
    let first = &v[0];
    println!("{}", first);
}
v.push(4);                                  // OK
```

```rust
// "borrow of moved value"
let s = String::from("hi");
let t = s;
println!("{}", s);                          // ERROR — s was moved to t

// Fix: clone, borrow, or use Copy types
```

```rust
// "returns a reference to data owned by the current function"
fn dangle() -> &String {                    // ERROR
    let s = String::from("hi");
    &s
}                                            // s dropped, reference dangles

// Fix: return owned value
fn no_dangle() -> String {
    String::from("hi")
}
```

> **The borrow checker is a teacher.** Read its messages carefully — they often suggest fixes.

---

## 27. The Slice Type Revisited

```rust
let s = String::from("hello world");

// String slice — reference to part of String
let hello: &str = &s[0..5];
let world: &str = &s[6..11];

// String literals ARE &str slices into the binary's data segment
let lit: &'static str = "hello";

// Slices keep the original alive — no dangling
```

---

## 28. Lifetimes — Why They Exist

**Lifetimes ensure references are always valid.** Most are inferred; sometimes you must annotate.

```rust
// COMPILE ERROR
fn longest(x: &str, y: &str) -> &str {     // which input's lifetime applies?
    if x.len() > y.len() { x } else { y }
}

// FIX — explicit lifetime
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

> Lifetimes don't change runtime behavior. They're a contract the borrow checker verifies.

---

## 29. Lifetime Annotations

```rust
// Syntax
&i32                // reference
&'a i32             // reference with lifetime 'a
&'a mut i32         // mutable reference with lifetime 'a

// In structs
struct Important<'a> {
    part: &'a str,                          // struct can't outlive `part`
}

impl<'a> Important<'a> {
    fn announce(&self) -> &str { self.part }
}

let novel = String::from("Call me Ishmael...");
let first = novel.split('.').next().unwrap();
let i = Important { part: first };
```

---

## 30. Static Lifetime

```rust
let s: &'static str = "I live forever";    // string literals
// or, anything baked into the binary

// 'static can be required as a trait bound
fn requires_static<T: 'static>(x: T) { ... }
```

> Not all `'static` data is hardcoded — `Box::leak` produces `'static` from heap data.

---

## 31. Lifetime Elision Rules

The compiler infers lifetimes when possible. **Three rules:**

1. Each parameter that's a reference gets its own lifetime.
2. If there's exactly ONE input lifetime, it's assigned to all outputs.
3. If `&self` or `&mut self`, its lifetime is assigned to outputs.

```rust
fn first_word(s: &str) -> &str { ... }     // compiler infers <'a>(&'a str) -> &'a str

fn method(&self) -> &str { ... }            // infers self's lifetime

// Two refs needed annotation (rule 1 alone insufficient)
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str { ... }
```

---

## 32. Common Borrow Checker Patterns & Fixes

```rust
// PROBLEM: mutating while iterating
let mut v = vec![1, 2, 3];
for x in &v {                               // immutable borrow
    v.push(*x);                              // ERROR — mutable use
}
// FIX: collect then push
let to_push: Vec<i32> = v.iter().cloned().collect();
v.extend(to_push);

// PROBLEM: returning a reference to local
fn build() -> &str { &String::from("hi") }  // ERROR
// FIX: return owned
fn build() -> String { String::from("hi") }

// PROBLEM: storing references in structs
struct Foo<'a> { name: &'a str }            // works, but limits flexibility
// ALTERNATIVE: store owned
struct Foo { name: String }

// PROBLEM: two mutable refs needed
let mut v = vec![1, 2, 3];
let a = &mut v[0];
let b = &mut v[1];                          // ERROR — overlapping &mut
// FIX: split_at_mut
let (left, right) = v.split_at_mut(1);
let a = &mut left[0];
let b = &mut right[0];

// PROBLEM: closure captures &mut, but then we want to use the original
let mut x = 5;
let mut inc = || x += 1;
inc();
// println!("{}", x);                       // ERROR — inc still holds &mut x
// FIX: scope the closure
{
    let mut inc = || x += 1;
    inc();
}
println!("{}", x);                          // OK
```

---

# 4️⃣ TYPES, STRUCTS, ENUMS, TRAITS

---

## 33. Structs — Named, Tuple, Unit

```rust
// Named-field struct
struct User {
    id: u32,
    name: String,
    email: String,
    active: bool,
}

let u = User {
    id: 1,
    name: String::from("Alice"),
    email: String::from("a@b.com"),
    active: true,
};

println!("{}", u.name);

// Update syntax
let u2 = User { email: String::from("new@x.com"), ..u };   // copy rest from u
// (u may be partly moved — name field moved out!)

// Tuple struct
struct Color(u8, u8, u8);
let red = Color(255, 0, 0);
let r = red.0;

// Unit struct (no fields)
struct AlwaysEqual;
```

---

## 34. Methods & Associated Functions (`impl`)

```rust
struct Circle { radius: f64 }

impl Circle {
    // Associated function (no self) — like static method
    fn new(radius: f64) -> Self {        // Self = Circle
        Circle { radius }
    }

    // Method — borrows self immutably
    fn area(&self) -> f64 {
        std::f64::consts::PI * self.radius * self.radius
    }

    // Method — borrows self mutably
    fn scale(&mut self, factor: f64) {
        self.radius *= factor;
    }

    // Method — takes ownership of self
    fn into_inner(self) -> f64 {
        self.radius
    }
}

let mut c = Circle::new(5.0);
c.area();                                 // automatic ref/deref
c.scale(2.0);
let r = c.into_inner();                   // c consumed
```

**Self forms:**
- `&self` — read-only borrow (most common)
- `&mut self` — mutable borrow
- `self` — takes ownership (rare — for consuming methods)

---

## 35. Enums — Algebraic Data Types

**Rust's enums are SUM TYPES — each variant can hold data.**

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

let home = IpAddr::V4(127, 0, 0, 1);
let loopback = IpAddr::V6(String::from("::1"));

// Enum with struct-like variants
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

// Methods on enums
impl Message {
    fn call(&self) {
        match self {
            Message::Quit => println!("quit"),
            Message::Move { x, y } => println!("move to {},{}", x, y),
            Message::Write(s) => println!("{}", s),
            Message::ChangeColor(r,g,b) => println!("rgb({},{},{})", r, g, b),
        }
    }
}
```

---

## 36. The `Option<T>` Type — No Nulls

**Rust has no null. Use `Option<T>` to express "may or may not have a value".**

```rust
enum Option<T> {
    Some(T),
    None,
}

let x: Option<i32> = Some(5);
let y: Option<i32> = None;

// Use match
match x {
    Some(n) => println!("got {}", n),
    None    => println!("nothing"),
}

// Combinators
let plus_one = x.map(|n| n + 1);                // Some(6)
let val = x.unwrap();                            // 5, but PANICS on None
let val = x.unwrap_or(0);                        // 0 if None
let val = x.unwrap_or_else(|| compute_default());
let val = x.expect("x must be set!");           // panics with message

// Check
if x.is_some() { ... }
if x.is_none() { ... }

// if let — concise match for one case
if let Some(n) = x {
    println!("got {}", n);
}
```

---

## 37. The `Result<T, E>` Type — No Exceptions

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}

fn parse(s: &str) -> Result<i32, std::num::ParseIntError> {
    s.parse::<i32>()
}

match parse("42") {
    Ok(n)  => println!("{}", n),
    Err(e) => println!("error: {}", e),
}

// Combinators
let n = parse("42").unwrap();                    // panics on Err
let n = parse("42").unwrap_or(0);
let n = parse("42").expect("should parse");
let mapped = parse("42").map(|n| n * 2);         // Ok(84)
let or_else = parse("bad").or_else(|_| Ok::<i32, _>(0));   // Ok(0)
let chained = parse("42").and_then(|n| parse_more(n));

// ? operator — see #48
```

---

## 38. `match` — Pattern Matching

**One of Rust's best features. EXHAUSTIVE matching.**

```rust
let x = 5;
match x {
    1 => println!("one"),
    2 | 3 => println!("two or three"),     // multiple
    4..=10 => println!("4 through 10"),    // range
    n if n < 0 => println!("negative {}", n),   // guard
    _ => println!("other"),                 // catch-all
}

// Destructuring
let pair = (1, 2);
match pair {
    (0, 0) => println!("origin"),
    (x, 0) => println!("x-axis at {}", x),
    (0, y) => println!("y-axis at {}", y),
    (x, y) => println!("({}, {})", x, y),
}

// Enums
match msg {
    Message::Quit => ...,
    Message::Move { x, y } => ...,
    Message::Write(text) => ...,
    Message::ChangeColor(r, g, b) => ...,
}

// Bindings with @
match num {
    n @ 1..=10 => println!("small {}", n),
    n @ 11..=99 => println!("medium {}", n),
    n => println!("big {}", n),
}

// Match as expression
let category = match age {
    0..=12 => "child",
    13..=19 => "teen",
    20..=64 => "adult",
    _ => "senior",
};
```

> Compiler ERRORS if you forget a case. No silent fallthrough.

---

## 39. `if let`, `while let`, `let else`

```rust
// Concise match when you only care about one variant
if let Some(n) = some_value {
    println!("got {}", n);
}

if let Some(n) = some_value { ... } else { ... }

// Loop while match succeeds
let mut stack = vec![1, 2, 3];
while let Some(top) = stack.pop() {
    println!("{}", top);
}

// let else — early return on None/Err (Rust 1.65+)
let Some(value) = some_optional else {
    return;                              // or panic, continue, break...
};
// `value` is bound for the rest of the function
```

---

## 40. Traits — Rust's Interfaces

```rust
trait Animal {
    fn name(&self) -> String;
    fn sound(&self) -> String;

    // Default implementation
    fn describe(&self) -> String {
        format!("{} says {}", self.name(), self.sound())
    }
}

struct Dog { name: String }
struct Cat { name: String }

impl Animal for Dog {
    fn name(&self) -> String { self.name.clone() }
    fn sound(&self) -> String { "Woof".to_string() }
}

impl Animal for Cat {
    fn name(&self) -> String { self.name.clone() }
    fn sound(&self) -> String { "Meow".to_string() }
    // describe uses default
}
```

---

## 41. Default Implementations & Trait Bounds

```rust
// Bound: T must implement Display
use std::fmt::Display;

fn print_it<T: Display>(x: T) {
    println!("{}", x);
}

// where clause (cleaner for multiple bounds)
fn process<T, U>(x: T, y: U) -> String
where
    T: Display + Clone,
    U: Debug,
{
    format!("{} {:?}", x, y)
}

// Multiple bounds
fn f<T: Clone + Debug>(x: T) { ... }
```

---

## 42. Trait Objects (`dyn Trait`)

**For runtime polymorphism — store different types behind same trait.**

```rust
trait Animal { fn sound(&self) -> String; }
struct Dog;  impl Animal for Dog { fn sound(&self) -> String { "Woof".into() } }
struct Cat;  impl Animal for Cat { fn sound(&self) -> String { "Meow".into() } }

// Vector of trait objects
let animals: Vec<Box<dyn Animal>> = vec![
    Box::new(Dog),
    Box::new(Cat),
];
for a in &animals { println!("{}", a.sound()); }

// Function with trait object parameter
fn describe(a: &dyn Animal) -> String { a.sound() }

// Static dispatch (generics) vs dynamic dispatch (dyn)
fn static_describe<T: Animal>(a: &T) -> String { a.sound() }   // monomorphized
fn dynamic_describe(a: &dyn Animal) -> String { a.sound() }     // vtable lookup
```

> Use generics (`<T: Trait>`) by default. Use `dyn Trait` when you need heterogeneous collections or smaller binary size.

---

## 43. Generics

```rust
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for x in list {
        if x > largest { largest = x; }
    }
    largest
}

// Generic struct
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn new(x: T, y: T) -> Self { Point { x, y } }
}

// Generic methods can have their own bounds
impl<T: std::ops::Add<Output = T> + Copy> Point<T> {
    fn sum_coords(&self) -> T { self.x + self.y }
}

// Multiple type params
struct KV<K, V> { key: K, val: V }
```

---

## 44. Common Standard Traits

```rust
// Auto-derive common traits
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
struct User {
    id: u32,
    name: String,
}

// Debug    → println!("{:?}", x) and dbg!(x)
// Display  → println!("{}", x)   (manual impl)
// Clone    → x.clone() — deep copy
// Copy     → bitwise copy (for simple types)
// PartialEq, Eq → == !=
// PartialOrd, Ord → < > <= >=
// Hash     → use as HashMap key
// Default  → Type::default()

// Manual Display
use std::fmt;
impl fmt::Display for User {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "User({}, {})", self.id, self.name)
    }
}
```

**Important standard traits:**

| Trait | Purpose |
|-------|---------|
| `Debug`     | Programmer-facing display (`{:?}`) |
| `Display`   | User-facing display (`{}`) |
| `Clone`     | Explicit deep copy |
| `Copy`      | Implicit bitwise copy (must also impl Clone) |
| `Default`   | `T::default()` |
| `PartialEq` | `==`, `!=` |
| `Eq`        | Reflexive equality (for HashMap keys) |
| `PartialOrd`| `<`, `>` (handles NaN) |
| `Ord`       | Total ordering |
| `Hash`      | Use as HashMap key |
| `From`/`Into` | Type conversions |
| `Drop`      | Cleanup logic on destruction |
| `Iterator`  | Define iteration |
| `Send`/`Sync` | Thread safety markers |

---

## 45. Operator Overloading

```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy)]
struct Point { x: f64, y: f64 }

impl Add for Point {
    type Output = Point;
    fn add(self, other: Point) -> Point {
        Point { x: self.x + other.x, y: self.y + other.y }
    }
}

let a = Point { x: 1.0, y: 2.0 };
let b = Point { x: 3.0, y: 4.0 };
let c = a + b;                              // calls Point::add

// Other traits: Sub, Mul, Div, Rem, Neg, BitAnd, BitOr, ...
//              AddAssign, SubAssign, ...
//              Index, IndexMut, Deref, DerefMut
```

---

## 46. Newtype Pattern

**Wrap an existing type to add type safety / new trait impls.**

```rust
struct Meters(f64);
struct Seconds(f64);

fn travel(distance: Meters, time: Seconds) -> f64 {
    distance.0 / time.0
}

// travel(5.0, 2.0);                       // ERROR — must use Meters/Seconds
travel(Meters(100.0), Seconds(10.0));      // OK

// Common pattern: implement traits on a type from another crate
struct MyVec(Vec<i32>);
impl fmt::Display for MyVec { ... }
```

---

# 5️⃣ ERROR HANDLING

---

## 47. Panicking vs Recoverable Errors

```rust
// Panic — unrecoverable, aborts the thread
panic!("disaster");
let v = vec![1, 2, 3];
let _ = v[99];                              // panics — index out of bounds

unreachable!()                              // assertion of impossibility
todo!()                                     // placeholder for unimplemented code
unimplemented!()

// Recoverable — Result<T, E>
let f = std::fs::File::open("foo.txt");
match f {
    Ok(file) => { /* use file */ }
    Err(e)   => { eprintln!("error: {}", e); }
}
```

> **Default to `Result`. Use `panic!` only for impossible states / programmer bugs.**

---

## 48. The `?` Operator

**Concise error propagation.** If `Result::Err`, return early.

```rust
use std::fs::File;
use std::io::Read;

fn read_file(path: &str) -> Result<String, std::io::Error> {
    let mut f = File::open(path)?;              // returns Err if fails
    let mut content = String::new();
    f.read_to_string(&mut content)?;
    Ok(content)
}

// Equivalent to:
fn verbose(path: &str) -> Result<String, std::io::Error> {
    let mut f = match File::open(path) {
        Ok(f) => f,
        Err(e) => return Err(e),
    };
    let mut content = String::new();
    match f.read_to_string(&mut content) {
        Ok(_) => Ok(content),
        Err(e) => Err(e),
    }
}

// ? also works on Option<T>
fn first_letter(s: &str) -> Option<char> {
    s.chars().next()?.to_uppercase().next()
}

// ? auto-converts errors via the From trait
fn read_num(path: &str) -> Result<i32, Box<dyn std::error::Error>> {
    let s = std::fs::read_to_string(path)?;    // io::Error → Box<dyn Error>
    let n = s.trim().parse::<i32>()?;          // ParseIntError → Box<dyn Error>
    Ok(n)
}
```

---

## 49. Custom Error Types

```rust
use std::fmt;

#[derive(Debug)]
enum MyError {
    NotFound,
    InvalidInput(String),
    IoError(std::io::Error),
}

impl fmt::Display for MyError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            MyError::NotFound        => write!(f, "not found"),
            MyError::InvalidInput(s) => write!(f, "invalid input: {}", s),
            MyError::IoError(e)      => write!(f, "io: {}", e),
        }
    }
}

impl std::error::Error for MyError {}

// Allow ? to convert io::Error → MyError
impl From<std::io::Error> for MyError {
    fn from(e: std::io::Error) -> Self { MyError::IoError(e) }
}

fn load(path: &str) -> Result<String, MyError> {
    let s = std::fs::read_to_string(path)?;     // works thanks to From impl
    if s.is_empty() { return Err(MyError::NotFound); }
    Ok(s)
}
```

---

## 50. `Box<dyn Error>` for Flexible Errors

```rust
use std::error::Error;

fn main() -> Result<(), Box<dyn Error>> {
    let s = std::fs::read_to_string("file.txt")?;
    let n: i32 = s.trim().parse()?;
    println!("{}", n);
    Ok(())
}
```

> Useful for `main()` and small apps; loses specific error type info.

---

## 51. The `thiserror` & `anyhow` Crates

**Libraries** → `thiserror` (define typed errors).
**Apps** → `anyhow` (catch-all errors).

```toml
[dependencies]
thiserror = "1.0"
anyhow = "1.0"
```

```rust
// Library — define specific error types
use thiserror::Error;

#[derive(Error, Debug)]
pub enum DataError {
    #[error("user not found: {0}")]
    NotFound(u32),
    #[error("database error")]
    Database(#[from] sqlx::Error),
    #[error("invalid input: {message}")]
    Invalid { message: String },
    #[error("io error")]
    Io(#[from] std::io::Error),
}

pub fn get_user(id: u32) -> Result<User, DataError> { ... }

// App — use anyhow for flexible errors
use anyhow::{Context, Result, bail};

fn main() -> Result<()> {
    let config = load_config().context("loading config")?;
    if config.port == 0 { bail!("port cannot be zero"); }
    run(config).context("server failed")?;
    Ok(())
}
```

---

## 52. Error Handling Best Practices

✅ Use `Result<T, E>` for expected errors.
✅ Use `panic!` only for unrecoverable / impossible states.
✅ In libraries, define specific error types with `thiserror`.
✅ In apps, use `anyhow` for ergonomics.
✅ Use `?` for propagation; avoid `.unwrap()` in production paths.
✅ Add context with `.context("doing X")` or `format!`.
✅ Never `.unwrap()` on untrusted input.
✅ Use `expect("clear reason")` over `.unwrap()` for documentation.

---

# 6️⃣ COLLECTIONS, ITERATORS, CLOSURES

---

## 53. Closures — Capture Rules

```rust
let x = 5;
let add_x = |n| n + x;                  // captures x by reference
add_x(10);                               // 15

// Explicit types
let add: fn(i32, i32) -> i32 = |a, b| a + b;
let multi_line = |x: i32| -> i32 {
    let y = x * 2;
    y + 1
};

// Captures
let s = String::from("hi");
let print = || println!("{}", s);       // borrows s immutably
print(); print();
println!("{}", s);                       // s still usable

// Mutable capture
let mut count = 0;
let mut inc = || count += 1;
inc(); inc();
println!("{}", count);                   // 2

// Move ownership (often for threads)
let s = String::from("hi");
let owns = move || println!("{}", s);   // s moved into closure
owns();
// println!("{}", s);                    // ERROR — s was moved
```

---

## 54. `FnOnce`, `FnMut`, `Fn`

**Three traits — which one your closure implements depends on what it captures.**

```rust
// Fn      — borrows captured values immutably; can call many times
// FnMut   — borrows mutably; can call many times
// FnOnce  — consumes captured values; can call only ONCE

fn call_three_times<F: Fn()>(f: F) { f(); f(); f(); }

let s = "hi".to_string();
call_three_times(|| println!("{}", s));         // Fn — immutable borrow

fn call_mutating<F: FnMut()>(mut f: F) { f(); f(); }
let mut count = 0;
call_mutating(|| count += 1);                   // FnMut

fn call_once<F: FnOnce()>(f: F) { f(); }
let v = vec![1,2,3];
call_once(move || { drop(v); });                // FnOnce
```

---

## 55. Iterators — The Lazy Powerhouse

```rust
let v = vec![1, 2, 3, 4, 5];

// iter() — &T
for x in v.iter() { println!("{}", x); }

// iter_mut() — &mut T
let mut v = vec![1, 2, 3];
for x in v.iter_mut() { *x *= 2; }

// into_iter() — T (consumes)
for x in v.into_iter() { println!("{}", x); }
// v is now moved

// Sugar: `for x in &v` == `v.iter()`
//        `for x in &mut v` == `v.iter_mut()`
//        `for x in v` == `v.into_iter()`
```

**Iterators are LAZY** — nothing happens until you call a "consuming" method.

```rust
let v: Vec<i32> = (1..=5).map(|x| x * 2).collect();   // [2,4,6,8,10]
let sum: i32 = (1..=100).sum();                        // 5050
```

---

## 56. Iterator Adapters (Chainable)

```rust
let v = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// map, filter, take, skip, chain, zip, enumerate, rev, step_by, ...
let result: Vec<i32> = v.iter()
    .filter(|&&x| x % 2 == 0)
    .map(|&x| x * 10)
    .collect();                                 // [20, 40, 60, 80, 100]

// More
v.iter().take(3);                                // first 3
v.iter().skip(3);                                // skip first 3
v.iter().enumerate();                            // (idx, val)
v.iter().rev();                                  // reverse
v.iter().step_by(2);                             // every other
v.iter().chain(other.iter());                    // concat
v.iter().zip(other.iter());                      // pair up
v.iter().peekable();                             // can .peek()
v.iter().flat_map(|x| vec![x, x*2]);             // flatten
v.iter().take_while(|&&x| x < 5);
v.iter().skip_while(|&&x| x < 5);
v.iter().inspect(|x| println!("seeing {:?}", x)); // debug
v.windows(3);                                     // sliding windows
v.chunks(3);                                      // non-overlapping
```

---

## 57. Consuming Iterators

```rust
let v = vec![1, 2, 3, 4, 5];

// collect into various types
let v2: Vec<i32> = v.iter().copied().collect();
let s: String = vec!['h', 'i'].iter().collect();
let m: HashMap<i32, i32> = v.iter().map(|&x| (x, x*2)).collect();
let set: HashSet<i32> = v.iter().copied().collect();

// Aggregations
v.iter().sum::<i32>();
v.iter().product::<i32>();
v.iter().count();
v.iter().max();                              // Option<&i32>
v.iter().min();
v.iter().last();                              // Option<&i32>

// Reductions
let sum = v.iter().fold(0, |acc, x| acc + x);
let result = v.iter().reduce(|a, b| if a > b { a } else { b });

// Checks
v.iter().any(|&x| x > 3);
v.iter().all(|&x| x > 0);
v.iter().find(|&&x| x > 3);                  // first match
v.iter().position(|&x| x > 3);               // index of first match

// Iterate for side effects
v.iter().for_each(|x| println!("{}", x));
```

---

## 58. Custom Iterator Implementation

```rust
struct Counter { count: u32 }

impl Iterator for Counter {
    type Item = u32;
    fn next(&mut self) -> Option<u32> {
        if self.count < 5 {
            self.count += 1;
            Some(self.count)
        } else { None }
    }
}

let c = Counter { count: 0 };
for x in c { println!("{}", x); }            // 1 2 3 4 5

// Once you implement Iterator, you get ALL adapter methods free!
let sum: u32 = Counter { count: 0 }
    .zip(Counter { count: 1 })
    .map(|(a, b)| a * b)
    .filter(|x| x % 3 == 0)
    .sum();
```

---

## 59. Standard Collections Deep Dive

```rust
use std::collections::*;

// Vec<T>        — growable array (most used)
// VecDeque<T>   — double-ended queue
// LinkedList<T> — doubly-linked list (rarely needed)
// HashMap<K,V>  — hash table
// BTreeMap<K,V> — sorted map (B-tree)
// HashSet<T>    — hash set
// BTreeSet<T>   — sorted set
// BinaryHeap<T> — max-heap (priority queue)

// BinaryHeap
let mut heap = BinaryHeap::new();
heap.push(3); heap.push(1); heap.push(5);
heap.peek();                                    // Some(&5)
heap.pop();                                     // Some(5)

// VecDeque
let mut dq: VecDeque<i32> = VecDeque::new();
dq.push_back(1); dq.push_front(0);
dq.pop_front();
```

---

## 60. `String` & `&str` Tricks

```rust
let s = "hello world";

// Iterators
s.chars().count();
s.split_whitespace().collect::<Vec<&str>>();
s.lines().count();

// Searching
s.contains("world");
s.starts_with("hello");
s.ends_with("ld");
s.find("o");                                    // Option<usize>
s.rfind("o");

// Modify
s.replace("o", "0");
s.to_uppercase();
s.to_lowercase();
s.trim();
s.trim_start();
s.trim_end();

// Split
let parts: Vec<&str> = "a,b,c".split(',').collect();
let pair = "key=value".split_once('=');         // Option<(&str, &str)>

// Joining
["a", "b", "c"].join("-");                      // "a-b-c"
vec!["a", "b"].concat();                        // "ab"

// Builder pattern
let mut s = String::with_capacity(100);
for i in 0..10 { s.push_str(&format!("{} ", i)); }
```

---

## 61. Working with Binary Data

```rust
let bytes: Vec<u8> = vec![0xff, 0x00, 0x01];
let slice: &[u8] = &bytes;

// String ↔ bytes
let s = "hello";
let b: &[u8] = s.as_bytes();
let s2: &str = std::str::from_utf8(b).unwrap();
let owned: String = String::from_utf8(b.to_vec()).unwrap();

// Hex / base64 — use external crates
// hex = "0.4"  → hex::encode(&bytes), hex::decode("ff00")
// base64 = "0.22" → base64::engine::general_purpose::STANDARD.encode(&bytes)
```

---

## 62. Sorting & Comparison

```rust
let mut v = vec![3, 1, 4, 1, 5, 9, 2, 6];

v.sort();                                       // in-place, stable
v.sort_unstable();                              // faster, not stable
v.sort_by(|a, b| b.cmp(a));                     // descending
v.sort_by_key(|x| -x);                          // by transformed key
v.sort_by_cached_key(|x| expensive_key(*x));    // cached key (avoid recompute)

// On structs
#[derive(Debug)]
struct Person { name: String, age: u32 }
let mut people = vec![...];
people.sort_by(|a, b| a.age.cmp(&b.age));
people.sort_by_key(|p| p.age);
```

---

# 7️⃣ SMART POINTERS & INTERIOR MUTABILITY

---

## 63. `Box<T>` — Heap Allocation

```rust
let b = Box::new(5);                            // 5 lives on heap
println!("{}", *b);                              // deref to read

// Recursive types — need Box for known size
enum List {
    Cons(i32, Box<List>),
    Nil,
}

// Trait objects need Box (or other pointer)
let animals: Vec<Box<dyn Animal>> = vec![...];

// Take ownership across functions cheaply (just moves a pointer)
fn process(data: Box<HugeStruct>) { ... }
```

---

## 64. `Rc<T>` — Reference Counting (Single-Threaded)

**Multiple owners of the same data — ref count tracks who's alive.**

```rust
use std::rc::Rc;

let a = Rc::new(String::from("hello"));
let b = Rc::clone(&a);                          // cheap — increments count, no deep copy
let c = a.clone();                              // same thing

println!("{}", Rc::strong_count(&a));           // 3

// Useful for graph-like structures
// NOT thread-safe — use Arc<T> across threads
```

---

## 65. `Arc<T>` — Atomic Reference Counting (Multi-Threaded)

```rust
use std::sync::Arc;
use std::thread;

let data = Arc::new(vec![1, 2, 3]);
let mut handles = vec![];
for i in 0..3 {
    let data = Arc::clone(&data);
    let h = thread::spawn(move || {
        println!("{}: {:?}", i, data);
    });
    handles.push(h);
}
for h in handles { h.join().unwrap(); }
```

> `Arc<T>` is `Rc<T>` with atomic counters → safe across threads, slightly slower.

---

## 66. `RefCell<T>` & Interior Mutability

**Mutate data through an immutable reference. Borrow rules checked at RUNTIME (panics if violated).**

```rust
use std::cell::RefCell;

let cell = RefCell::new(5);

let r1 = cell.borrow();                         // immutable borrow
let r2 = cell.borrow();                         // many allowed
println!("{} {}", r1, r2);
drop(r1); drop(r2);

let mut r3 = cell.borrow_mut();                 // mutable borrow
*r3 = 10;
// Multiple mutable, or mixing & and &mut at runtime = PANIC
```

> Useful when compile-time borrow checker is too conservative. Use sparingly.

---

## 67. `Mutex<T>` & `RwLock<T>`

```rust
use std::sync::{Mutex, RwLock, Arc};
use std::thread;

let data = Arc::new(Mutex::new(0));
let mut handles = vec![];
for _ in 0..10 {
    let data = Arc::clone(&data);
    handles.push(thread::spawn(move || {
        let mut n = data.lock().unwrap();
        *n += 1;
    }));
}
for h in handles { h.join().unwrap(); }
println!("{}", *data.lock().unwrap());           // 10

// RwLock — multiple readers OR one writer
let data = Arc::new(RwLock::new(0));
let r = data.read().unwrap();                    // multiple .read() OK
drop(r);
let mut w = data.write().unwrap();              // exclusive
*w = 100;
```

> **Lock poisoning:** if a thread panics while holding a lock, the lock is "poisoned". `.lock()` returns `Result`; handle or `unwrap()`.

---

## 68. `Cell<T>` for Copy Types

```rust
use std::cell::Cell;
let c = Cell::new(5);
c.set(10);
let x = c.get();                                 // works on Copy types only
```

Lighter than RefCell — no borrow tracking.

---

## 69. Common Patterns

```rust
// Rc<RefCell<T>> — shared mutable state, single-threaded
type SharedList = Rc<RefCell<Vec<i32>>>;
let list: SharedList = Rc::new(RefCell::new(vec![]));
list.borrow_mut().push(1);
let copy = Rc::clone(&list);
copy.borrow_mut().push(2);
println!("{:?}", list.borrow());                 // [1, 2]

// Arc<Mutex<T>> — shared mutable state, multi-threaded
let counter = Arc::new(Mutex::new(0));
// (see #67)
```

---

## 70. Drop Trait & RAII

```rust
struct Connection { name: String }

impl Drop for Connection {
    fn drop(&mut self) {
        println!("closing connection: {}", self.name);
    }
}

{
    let c = Connection { name: "db".into() };
    // ... use c ...
}                                                // c.drop() called here automatically

// Force early drop
let c = Connection { name: "foo".into() };
drop(c);                                          // explicit
// c.drop();                                     // ❌ can't call manually
```

> **RAII** — Resource Acquisition Is Initialization. Resources tied to scope. No manual cleanup needed.

---

# 8️⃣ CONCURRENCY

---

## 71. Threads — `std::thread`

```rust
use std::thread;
use std::time::Duration;

let h = thread::spawn(|| {
    for i in 1..5 {
        println!("from thread: {}", i);
        thread::sleep(Duration::from_millis(10));
    }
});

for i in 1..5 {
    println!("from main: {}", i);
    thread::sleep(Duration::from_millis(10));
}

h.join().unwrap();                              // wait for thread to finish
```

---

## 72. `move` Closures

```rust
let v = vec![1, 2, 3];

let h = thread::spawn(move || {                 // moves v into the thread
    println!("{:?}", v);
});
// println!("{:?}", v);                         // ERROR — v was moved

h.join().unwrap();
```

> `move` forces capturing ALL referenced variables by ownership. Required for `thread::spawn` since the thread may outlive the current scope.

---

## 73. Channels — `mpsc`

**Multi-producer, single-consumer.**

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();

thread::spawn(move || {
    tx.send("hello").unwrap();
});

let msg = rx.recv().unwrap();
println!("{}", msg);

// Multiple senders
let (tx, rx) = mpsc::channel();
for i in 0..5 {
    let tx = tx.clone();
    thread::spawn(move || tx.send(i).unwrap());
}
drop(tx);                                        // close original sender
for msg in rx { println!("{}", msg); }           // iterates until all sender drop
```

---

## 74. Shared State with `Arc<Mutex<T>>`

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];
for _ in 0..10 {
    let c = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        let mut n = c.lock().unwrap();
        *n += 1;
    }));
}
for h in handles { h.join().unwrap(); }
println!("{}", *counter.lock().unwrap());        // 10
```

---

## 75. The `Send` and `Sync` Traits

**Auto-traits enforced by the compiler:**
- **`Send`** — safe to MOVE to another thread (own it). Most types are.
- **`Sync`** — safe to SHARE references across threads (`&T: Send`).

```rust
// Most types: Send + Sync
// NOT Send: Rc<T>, raw pointers
// NOT Sync: RefCell<T>, Cell<T>

// thread::spawn requires the closure (and its captures) to be Send.
// Arc<T> requires T: Send + Sync.
```

> **You don't usually think about these directly — the compiler complains when violated.**

---

## 76. Async/Await Fundamentals

```rust
async fn fetch_data(url: &str) -> Result<String, reqwest::Error> {
    let body = reqwest::get(url).await?.text().await?;
    Ok(body)
}

// async fn returns a Future — doesn't run until awaited / polled by an executor
// You need a runtime (Tokio, async-std, smol) to drive futures.
```

---

## 77. Tokio Runtime

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

```rust
#[tokio::main]
async fn main() {
    let body = reqwest::get("https://httpbin.org/get")
        .await.unwrap()
        .text().await.unwrap();
    println!("{}", body);
}

// Explicit runtime
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        let res = fetch_data().await;
        println!("{:?}", res);
    });
}

// Spawn concurrent tasks
let h = tokio::spawn(async {
    do_work().await
});
let result = h.await.unwrap();
```

---

## 78. Async Channels (`tokio::sync`)

```rust
use tokio::sync::{mpsc, oneshot};

let (tx, mut rx) = mpsc::channel::<i32>(100);

tokio::spawn(async move {
    for i in 0..10 { tx.send(i).await.unwrap(); }
});

while let Some(msg) = rx.recv().await {
    println!("{}", msg);
}

// Oneshot — single value
let (tx, rx) = oneshot::channel::<String>();
tokio::spawn(async move {
    tx.send("hi".to_string()).unwrap();
});
let v = rx.await.unwrap();
```

---

## 79. `select!` and Concurrent Futures

```rust
use tokio::time::{sleep, Duration};

tokio::select! {
    res = fetch_a() => println!("a: {:?}", res),
    res = fetch_b() => println!("b: {:?}", res),
    _ = sleep(Duration::from_secs(5)) => println!("timeout"),
}

// Concurrent — wait for both
let (a, b) = tokio::join!(fetch_a(), fetch_b());

// Result-aware join
let (a, b) = tokio::try_join!(fetch_a(), fetch_b())?;
```

---

## 80. Async Best Practices

✅ Don't block the async runtime — use `tokio::task::spawn_blocking` for CPU work
✅ Use `tokio::time::sleep`, NOT `std::thread::sleep`
✅ Prefer `&str` and references in async functions where possible (lifetime considerations though!)
✅ Use `Arc` for sharing state across tasks
✅ Handle cancellation — tasks can be dropped mid-await
✅ Use `tokio::select!` for timeout patterns
✅ Don't `.await` inside a hot loop — batch where possible
✅ For CPU-bound parallelism, use Rayon, not async

---

# 9️⃣ STANDARD LIBRARY & ECOSYSTEM

---

## 81. File I/O & `std::fs`

```rust
use std::fs;
use std::io::{Read, Write, BufReader, BufRead, BufWriter};

// Read whole file
let contents: String = fs::read_to_string("file.txt")?;
let bytes: Vec<u8> = fs::read("file.bin")?;

// Write
fs::write("out.txt", "hello")?;
fs::write("out.bin", &[0u8, 1, 2])?;

// Open for streaming
let f = fs::File::open("big.log")?;
let reader = BufReader::new(f);
for line in reader.lines() {
    let line = line?;
    println!("{}", line);
}

// Write streaming
let f = fs::File::create("out.txt")?;
let mut w = BufWriter::new(f);
writeln!(w, "hello")?;
writeln!(w, "world")?;
w.flush()?;

// File operations
fs::create_dir("new_dir")?;
fs::create_dir_all("a/b/c")?;
fs::remove_file("out.txt")?;
fs::remove_dir_all("old_dir")?;
fs::rename("a.txt", "b.txt")?;
fs::copy("src.txt", "dst.txt")?;

// Walk directory
for entry in fs::read_dir(".")? {
    let entry = entry?;
    println!("{:?}", entry.path());
}
```

---

## 82. `Path` & `PathBuf`

```rust
use std::path::{Path, PathBuf};

let p = Path::new("/var/log/app.log");
p.exists();
p.is_file();
p.is_dir();
p.file_name();                                   // Some("app.log")
p.extension();                                   // Some("log")
p.parent();                                      // Some("/var/log")

let p = PathBuf::from("/var/log");
p.join("app.log");
p.with_extension("bak");

// Cross-platform — use these instead of strings
```

---

## 83. Environment Variables & CLI Args

```rust
use std::env;

// CLI args
let args: Vec<String> = env::args().collect();
println!("program: {}", args[0]);
for a in &args[1..] { println!("{}", a); }

// Env vars
let home = env::var("HOME").unwrap_or_default();
let port: u16 = env::var("PORT").unwrap_or("8080".into()).parse().unwrap();
env::set_var("KEY", "value");

// dotenv crate
// [dependencies] dotenvy = "0.15"
dotenvy::dotenv().ok();
```

For real CLIs, use **clap** (#90).

---

## 84. `std::process` — Running Subprocesses

```rust
use std::process::Command;

let output = Command::new("ls")
    .arg("-la")
    .arg("/tmp")
    .output()?;

println!("stdout: {}", String::from_utf8_lossy(&output.stdout));
println!("stderr: {}", String::from_utf8_lossy(&output.stderr));
println!("status: {}", output.status);

// Streaming
let mut child = Command::new("python3")
    .arg("script.py")
    .spawn()?;
let exit = child.wait()?;
```

---

## 85. JSON with `serde`

```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct User {
    id: u32,
    name: String,
    #[serde(default)]
    age: u32,
    #[serde(rename = "email_address")]
    email: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    nickname: Option<String>,
}

let u = User { id: 1, name: "Alice".into(), age: 30, email: "a@b.com".into(), nickname: None };

// Serialize
let json = serde_json::to_string(&u)?;
let pretty = serde_json::to_string_pretty(&u)?;

// Deserialize
let s = r#"{"id":1,"name":"Bob","age":25,"email_address":"b@c.com"}"#;
let u: User = serde_json::from_str(s)?;

// Generic JSON
let v: serde_json::Value = serde_json::from_str(s)?;
println!("{}", v["name"]);                       // "Bob"
```

---

## 86. HTTP Client with `reqwest`

```toml
[dependencies]
reqwest = { version = "0.12", features = ["json"] }
tokio = { version = "1", features = ["full"] }
```

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Simple GET
    let body = reqwest::get("https://httpbin.org/get").await?.text().await?;
    println!("{}", body);

    // JSON
    let resp: serde_json::Value = reqwest::get("https://api.github.com/users/torvalds")
        .await?.json().await?;
    println!("{}", resp["name"]);

    // Client with config
    let client = reqwest::Client::builder()
        .timeout(std::time::Duration::from_secs(10))
        .build()?;

    let resp = client
        .post("https://httpbin.org/post")
        .header("Authorization", "Bearer xyz")
        .json(&serde_json::json!({"name": "Alice"}))
        .send().await?;

    let status = resp.status();
    let body: serde_json::Value = resp.json().await?;
    Ok(())
}
```

---

## 87. HTTP Server with `axum`

```toml
[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

```rust
use axum::{Router, routing::{get, post}, Json, extract::{Path, State}, http::StatusCode};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use tokio::sync::Mutex;

#[derive(Serialize, Deserialize, Clone)]
struct User { id: u32, name: String }

#[derive(Deserialize)]
struct CreateUser { name: String }

type AppState = Arc<Mutex<Vec<User>>>;

async fn list_users(State(state): State<AppState>) -> Json<Vec<User>> {
    Json(state.lock().await.clone())
}

async fn get_user(State(state): State<AppState>, Path(id): Path<u32>)
    -> Result<Json<User>, StatusCode>
{
    state.lock().await.iter()
        .find(|u| u.id == id)
        .cloned()
        .map(Json)
        .ok_or(StatusCode::NOT_FOUND)
}

async fn create_user(State(state): State<AppState>, Json(req): Json<CreateUser>)
    -> (StatusCode, Json<User>)
{
    let mut users = state.lock().await;
    let u = User { id: users.len() as u32 + 1, name: req.name };
    users.push(u.clone());
    (StatusCode::CREATED, Json(u))
}

#[tokio::main]
async fn main() {
    let state: AppState = Arc::new(Mutex::new(vec![]));
    let app = Router::new()
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user))
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("0.0.0.0:8080").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

---

## 88. Logging with `tracing`

```toml
[dependencies]
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
```

```rust
use tracing::{info, warn, error, debug, instrument};
use tracing_subscriber::EnvFilter;

fn main() {
    tracing_subscriber::fmt()
        .with_env_filter(EnvFilter::from_default_env())  // RUST_LOG=info
        .json()                                            // or .pretty()
        .init();

    info!("server starting");
    warn!(user_id = 42, "deprecated endpoint");
    error!(err = ?some_error, "request failed");
}

#[instrument]                                              // auto-trace function entry/exit
fn process(id: u32) -> Result<(), String> {
    info!("processing");
    Ok(())
}
```

---

## 89. Database with `sqlx`

```toml
[dependencies]
sqlx = { version = "0.7", features = ["runtime-tokio-rustls", "postgres", "macros", "chrono"] }
```

```rust
use sqlx::postgres::PgPoolOptions;

#[tokio::main]
async fn main() -> Result<(), sqlx::Error> {
    let pool = PgPoolOptions::new()
        .max_connections(10)
        .connect("postgres://user:pass@localhost/mydb").await?;

    // Compile-time checked SQL (with DATABASE_URL set)
    let row = sqlx::query!("SELECT id, name FROM users WHERE id = $1", 1)
        .fetch_one(&pool).await?;
    println!("{} {}", row.id, row.name);

    // Or with struct mapping
    #[derive(sqlx::FromRow)]
    struct User { id: i32, name: String, email: String }

    let users: Vec<User> = sqlx::query_as("SELECT id, name, email FROM users")
        .fetch_all(&pool).await?;

    // Insert
    sqlx::query("INSERT INTO users (name, email) VALUES ($1, $2)")
        .bind("Alice").bind("a@b.com")
        .execute(&pool).await?;
    Ok(())
}
```

---

## 90. CLI Apps with `clap`

```toml
[dependencies]
clap = { version = "4", features = ["derive"] }
```

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "myapp", version, about = "A great app")]
struct Cli {
    #[arg(short, long, default_value = "info")]
    log_level: String,

    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Serve {
        #[arg(short, long, default_value_t = 8080)]
        port: u16,
    },
    Migrate {
        #[arg(short, long)]
        rollback: bool,
    },
}

fn main() {
    let cli = Cli::parse();
    match cli.command {
        Commands::Serve { port } => println!("serving on {}", port),
        Commands::Migrate { rollback } => println!("migrate rollback={}", rollback),
    }
}

// CLI generated with: --help, --version, validation, etc.
```

---

## 91. Testing — Unit, Integration, Property

```rust
// src/lib.rs
pub fn add(a: i32, b: i32) -> i32 { a + b }

// Unit tests in same file
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        assert_eq!(add(2, 3), 5);
    }

    #[test]
    #[should_panic(expected = "divide by zero")]
    fn divide_panics() {
        let _ = 1 / 0;
    }

    #[test]
    #[ignore]                              // skipped unless --ignored
    fn slow_test() { /* ... */ }
}

// Integration tests — separate files in tests/
// tests/api_test.rs
use mycrate::add;

#[test]
fn test_add_integration() {
    assert_eq!(add(1, 1), 2);
}
```

```rust
// Async test
#[tokio::test]
async fn test_async() {
    let res = fetch().await;
    assert!(res.is_ok());
}
```

```rust
// Property-based testing with proptest
use proptest::prelude::*;
proptest! {
    #[test]
    fn add_is_commutative(a in 0..1000i32, b in 0..1000i32) {
        prop_assert_eq!(add(a, b), add(b, a));
    }
}
```

```bash
cargo test
cargo test test_add
cargo test -- --nocapture       # show prints
cargo test -- --test-threads=1  # serial
cargo test --release
```

---

## 92. Benchmarking & Profiling

```rust
// With criterion (stable Rust)
// [dev-dependencies] criterion = "0.5"
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn bench_add(c: &mut Criterion) {
    c.bench_function("add 2+3", |b| b.iter(|| add(black_box(2), black_box(3))));
}

criterion_group!(benches, bench_add);
criterion_main!(benches);
```

```bash
cargo bench

# Flamegraph
cargo install flamegraph
cargo flamegraph --bench my_bench

# perf (Linux)
cargo build --release
perf record --call-graph dwarf ./target/release/myapp
perf report
```

---

# 🔬 ADVANCED

---

## 93. Macros — `macro_rules!` & Procedural

```rust
// Declarative macro
macro_rules! say_hello {
    () => { println!("Hello!") };
    ($name:expr) => { println!("Hello, {}!", $name) };
}

say_hello!();
say_hello!("Alice");

// With patterns
macro_rules! vec_of_doubled {
    ($($x:expr),*) => {{
        let mut v = Vec::new();
        $( v.push($x * 2); )*
        v
    }};
}
let v = vec_of_doubled![1, 2, 3];               // [2, 4, 6]

// Common built-in macros
println!  print!  eprintln!  format!  write!  writeln!
vec!  hashmap! (with macro crate)
assert!  assert_eq!  assert_ne!
panic!  unreachable!  todo!  unimplemented!
dbg!  // prints + returns value
include_str!  include_bytes!
env!  option_env!
```

**Procedural macros** — custom `#[derive]`, attribute, function-like. Defined in separate crate with `proc-macro = true`. Used by `serde`, `tokio`, etc.

---

## 94. `unsafe` Rust

```rust
unsafe {
    // Five superpowers:
    // 1. Dereference raw pointers
    let r: *const i32 = &5;
    println!("{}", *r);

    // 2. Call unsafe functions
    unsafe_func();

    // 3. Access/modify mutable static
    COUNTER += 1;

    // 4. Implement unsafe trait
    // (impl unsafe Trait for Type)

    // 5. Access union fields
}
```

> **Use sparingly.** The compiler stops protecting you. Common uses: FFI, low-level perf, working with hardware.

---

## 95. FFI — Calling C from Rust

```rust
// link to libc
extern "C" {
    fn abs(input: i32) -> i32;
}

fn main() {
    unsafe { println!("{}", abs(-3)); }
}

// Define Rust function callable from C
#[no_mangle]
pub extern "C" fn rust_function(x: i32) -> i32 { x * 2 }
```

```toml
# build C library
[build-dependencies]
cc = "1.0"
```

---

## 96. Build Scripts & `build.rs`

```rust
// build.rs (at project root)
fn main() {
    println!("cargo:rerun-if-changed=build.rs");
    println!("cargo:rustc-env=BUILD_TIME={}", chrono::Local::now());
    // or compile C code, generate Rust source, etc.
}

// Access from main code
fn main() {
    println!("Built at: {}", env!("BUILD_TIME"));
}
```

---

## 97. Features & Conditional Compilation

```toml
[features]
default = ["postgres"]
postgres = ["sqlx/postgres"]
sqlite = ["sqlx/sqlite"]
gpu = []
```

```rust
#[cfg(feature = "postgres")]
mod postgres;

#[cfg(target_os = "linux")]
fn platform_specific() { ... }

#[cfg(test)]
mod tests { ... }

#[cfg(debug_assertions)]
println!("in debug mode");
```

```bash
cargo build --features postgres
cargo build --no-default-features --features sqlite
```

---

## 98. Cross-Compilation

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
# → fully static binary

rustup target add wasm32-unknown-unknown
cargo build --target wasm32-unknown-unknown

# For complex cross-compile (e.g., from macOS to Linux):
cargo install cross
cross build --release --target x86_64-unknown-linux-gnu
```

---

## 99. Publishing to crates.io

```bash
cargo login                              # one-time, paste token from crates.io
cargo publish --dry-run                  # validate
cargo publish

# Yank a broken version
cargo yank --version 0.1.0
```

**`Cargo.toml` for publishing:**

```toml
[package]
name = "myawesome-crate"
version = "0.1.0"
edition = "2021"
description = "Does cool things"
license = "MIT OR Apache-2.0"
repository = "https://github.com/you/myawesome-crate"
keywords = ["cli", "tool"]
categories = ["command-line-utilities"]
readme = "README.md"
```

---

## 100. Performance Optimization & Profiling

✅ **Profile first** — don't guess. Use `cargo flamegraph`, `perf`, `cargo bench`.
✅ **Release builds!** Debug builds are 10–100x slower.
✅ Preallocate (`Vec::with_capacity`, `String::with_capacity`).
✅ Avoid `clone()` in hot loops — use references.
✅ Use `&str` over `String` where possible.
✅ Use iterators — they're zero-cost.
✅ Inline small hot functions: `#[inline]` or `#[inline(always)]`.
✅ Use `Box<[T]>` instead of `Vec<T>` when size is fixed.
✅ Use `Cow<str>` for sometimes-borrowed, sometimes-owned strings.
✅ Try `rayon` for data parallelism (`v.par_iter()`).
✅ Use SIMD via `std::simd` or `packed_simd`.
✅ LTO + single codegen unit in release:

```toml
[profile.release]
lto = true
codegen-units = 1
opt-level = 3
strip = true
panic = "abort"
```

---

# 🎯 Bonus — Quick Reference

## ⭐ Top 15 Rust Idioms

1. **Return `Result` for fallible ops**, use `?` to propagate.
2. **Prefer `&str` over `String` for parameters.**
3. **Use iterators** — `for x in &v` over indexing.
4. **`match` exhaustively** — let the compiler check.
5. **Newtype pattern** for type safety (`struct Meters(f64)`).
6. **Implement `Display` for user-facing**, `Debug` for dev.
7. **Use `#[derive]`** liberally for standard traits.
8. **Accept slices**: `fn f(s: &[T])` not `fn f(v: &Vec<T>)`.
9. **Lifetimes default to inference** — annotate only when needed.
10. **`thiserror` for libraries**, `anyhow` for apps.
11. **`Arc<Mutex<T>>` for shared mutable state across threads.**
12. **Channels for goroutine-style** message passing.
13. **`Box<dyn Trait>`** for heterogeneous collections.
14. **`#[non_exhaustive]`** on public enums for forward compat.
15. **Write tests** — `cargo test` is built-in.

---

## ⭐ Common Interview Questions

> **Q: What is ownership?**
> A: Every value has exactly one owner. When the owner goes out of scope, the value is freed. Prevents memory leaks and double-frees at compile time, without a GC.

> **Q: How does borrowing work?**
> A: You can have either many immutable references (`&T`) OR one mutable reference (`&mut T`) at any time. The compiler enforces this — prevents data races.

> **Q: What's the difference between `String` and `&str`?**
> A: `String` is heap-allocated, owned, growable. `&str` is a borrowed slice — a view into a string. Function params usually take `&str`; return `String` when you own data.

> **Q: What's a lifetime?**
> A: A compile-time scope a reference is valid for. Used to prevent dangling references. Most are inferred; annotate when the compiler can't figure out the relationship.

> **Q: Move vs Clone vs Copy?**
> A: Move = transfer ownership (default for heap types). Clone = explicit deep copy (`x.clone()`). Copy = implicit bitwise copy (for primitives).

> **Q: What's the difference between `Box`, `Rc`, `Arc`?**
> A: `Box<T>` = single owner on heap. `Rc<T>` = multiple owners, single-threaded ref-counting. `Arc<T>` = multiple owners, thread-safe ref-counting (atomic).

> **Q: Mutex vs RwLock?**
> A: Mutex = exclusive access. RwLock = multiple readers OR one writer. RwLock is slower but better when reads dominate.

> **Q: What's `unsafe` Rust?**
> A: Block where compiler safety checks are relaxed. Allows raw pointer deref, FFI calls, mutable statics, etc. You promise to uphold invariants. Use sparingly.

> **Q: Difference between `&self`, `&mut self`, `self`?**
> A: `&self` = read-only borrow. `&mut self` = mutable borrow. `self` = takes ownership (consumes the value).

> **Q: What are traits?**
> A: Like interfaces in other languages. Define behavior. Implemented for types. Used for polymorphism (static via generics, dynamic via `dyn Trait`).

> **Q: Static vs dynamic dispatch?**
> A: Static (generics `<T: Trait>`) — monomorphized per type at compile, fast, larger binary. Dynamic (`dyn Trait`) — vtable lookup at runtime, smaller binary, slightly slower.

> **Q: What is `Send` and `Sync`?**
> A: Auto-traits. `Send` = safe to move to another thread. `Sync` = safe to share across threads (`&T: Send`). Compiler-enforced — prevents data races.

> **Q: How is async different from threads?**
> A: Threads = OS-level, expensive (~1MB stack). Async tasks = user-space, cheap (~KB). Async is single-threaded by default; uses cooperative scheduling. Use threads for CPU-bound, async for I/O-bound concurrency.

> **Q: What's `?` operator?**
> A: Early-return on error. `expr?` is sugar for `match expr { Ok(v) => v, Err(e) => return Err(e.into()) }`. Auto-converts via `From` trait.

> **Q: Why use `Option<T>` instead of nulls?**
> A: Compiler forces you to handle the "missing" case explicitly via match/if-let. No null pointer exceptions possible.

> **Q: When do you need lifetime annotations?**
> A: When the compiler can't infer how reference lifetimes relate. Common: functions returning a reference derived from multiple input references, or structs holding references.

---

## ⭐ Common Pitfalls

✅ **`String` vs `&str` confusion** — start with `&str`, convert to `String` when you need ownership.
✅ **Forgetting `mut`** — `let x = vec![]; x.push(1);` won't compile.
✅ **Moving into a closure unintentionally** — use `move` only when needed.
✅ **`.unwrap()` everywhere** — never in production; use `?` or proper handling.
✅ **Returning references to locals** — compile error, always; return owned types.
✅ **Iterating and mutating** — borrow checker forbids; collect first.
✅ **Forgetting to `await`** — Futures don't run until polled.
✅ **`std::thread::sleep` in async** — blocks the executor; use `tokio::time::sleep`.
✅ **Indexing `String[0]`** — UTF-8, use `.chars().nth(0)`.
✅ **Comparing floats with `==`** — use epsilon or `f64::total_cmp`.
✅ **Forgetting `#[derive]`** for `Debug` — printing fails compilation.
✅ **`clone()` everywhere to silence borrow checker** — usually there's a better way.
✅ **Naked statics with `unsafe`** — race conditions; use `Mutex` or `OnceCell`.

---

## ⭐ Decision Trees

```
Need owned data?
├─ Single owner → T or Box<T>
├─ Multiple owners, single thread → Rc<T>
└─ Multiple owners, multiple threads → Arc<T>

Need shared mutation?
├─ Single thread → RefCell<T> (or Cell<T> for Copy types)
└─ Multiple threads → Mutex<T> (or RwLock<T> for read-heavy)

Need polymorphism?
├─ Compile-time, single concrete type → generics <T: Trait>
└─ Runtime, heterogeneous types → Box<dyn Trait>

String or &str?
├─ Owning → String
├─ Reading from one source → &str
└─ Sometimes owning, sometimes borrowing → Cow<'a, str>

Concurrent work?
├─ CPU-bound → threads (or rayon for parallelism)
├─ I/O-bound → async + Tokio
└─ Many tasks, lots of waiting → async tasks

Error handling?
├─ Expected failure → Result<T, E>
├─ Programmer bug → panic!
├─ Library → thiserror (specific types)
└─ Application → anyhow (flexible)
```

---

## ⭐ Cheat Sheet — One-Liners

```rust
// String → number
let n: i32 = "42".parse().unwrap();

// Number → string
let s = 42.to_string();
let s = format!("{}", 42);

// Iterate with index
for (i, x) in v.iter().enumerate() { ... }

// Reverse a string
let r: String = s.chars().rev().collect();

// Sort and dedupe a vec
v.sort(); v.dedup();

// Sum of vec
let total: i32 = v.iter().sum();

// Find max
let max = v.iter().max();

// Read file
let s = std::fs::read_to_string("file.txt")?;

// Read stdin
let mut input = String::new();
std::io::stdin().read_line(&mut input)?;

// HashMap counter
let mut counts = HashMap::new();
for x in &v { *counts.entry(x).or_insert(0) += 1; }

// Concat strings
let s = ["a", "b", "c"].concat();
let s = ["a", "b", "c"].join("-");

// Run shell command
let out = std::process::Command::new("ls").output()?;

// Get env var
let val = std::env::var("KEY").unwrap_or_default();

// Time block
let start = std::time::Instant::now();
// ... code ...
println!("took: {:?}", start.elapsed());

// Random (with rand crate)
use rand::Rng;
let n: u32 = rand::thread_rng().gen_range(1..=100);
```

---

## ⭐ Roadmap to Master

| Week | Goal |
|------|------|
| 1 | Read Ch 1-6 of The Book + Rustlings |
| 2 | Ownership chapter; write FizzBuzz, calc, basic CLI |
| 3 | Structs, enums, error handling; build a todo CLI |
| 4 | Iterators, closures, collections; problems on Exercism |
| 5 | Build a small CLI tool (file processor, log analyzer) |
| 6 | Lifetimes deep dive; build a simple parser |
| 7 | Traits + generics; design a small library |
| 8 | Async + Tokio + reqwest; build a CLI HTTP tool |
| 9 | Build a REST API with axum + sqlx + Postgres |
| 10 | Add auth, validation, tests, Docker, deploy |
| 11 | Macros, unsafe, FFI — write one of each |
| 12 | Contribute to an open-source Rust project |

---

## ⭐ Real Projects to Build

| Project | Stack |
|---------|-------|
| **CLI tool** (e.g., file searcher) | clap + walkdir + ignore |
| **REST API** | axum + sqlx + Postgres + tracing |
| **WebSocket chat** | axum + tokio + tokio-tungstenite |
| **gRPC service** | tonic + prost |
| **Web scraper** | reqwest + scraper + tokio |
| **TUI app** | ratatui + crossterm |
| **WebAssembly module** | wasm-bindgen + web-sys |
| **Discord bot** | serenity |
| **Embedded firmware** | embassy or RTIC |
| **Compiler / interpreter** | logos + chumsky |
| **Game** | bevy |

---

# 💪 RUST MASTER MINDSET

> **Final advice for going from zero to mastery:**
>
> 1. **The borrow checker is a teacher**, not an enemy. Read its errors carefully.
> 2. **Compile-time is your friend** — Rust catches what other languages catch at 3am in production.
> 3. **Don't fight the language** — when you struggle, you're probably misunderstanding ownership.
> 4. **Write small programs first.** Rust punishes premature abstraction.
> 5. **Use the standard library** — it's gorgeous and well-designed.
> 6. **`cargo clippy --fix`** is your friend — learn from its suggestions.
> 7. **Read existing crates** — ripgrep, fd, tokio, axum source code is high-quality.
> 8. **Don't reach for `unsafe` to silence the compiler.** Almost always wrong.
> 9. **Use `?` and `Result` everywhere.** Stop calling `.unwrap()` in real code.
> 10. **Build projects, not exercises.** Real apps teach you ownership viscerally.
> 11. **Read "Effective Rust" and the Rust API Guidelines.**
> 12. **The first 3 weeks are the hardest. After that, it clicks.**
>
> **Rust pays you back 10x in correctness, performance, and confidence.**
> **Now go build.** 🦀🚀
