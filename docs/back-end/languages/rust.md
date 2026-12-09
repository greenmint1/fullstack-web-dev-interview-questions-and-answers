# Rust Interview Questions and Answers

_Last updated: December 9, 2026_

150 Rust interview questions with answers and code examples: 50 easy, 50 moderate and 50 advanced.

The answers target Rust 1.100, the latest stable release at the time of writing, and the 2024 edition, which is the default for new Cargo projects. Async and web examples use Tokio and Axum 0.8. Run `rustup update stable` to make sure your toolchain is current.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Rust and what is it used for?](#1-what-is-rust-and-what-is-it-used-for)
- [2: Who created Rust and how did it reach 1.0?](#2-who-created-rust-and-how-did-it-reach-10)
- [3: How do you install Rust and keep it up to date?](#3-how-do-you-install-rust-and-keep-it-up-to-date)
- [4: What is Cargo and which commands do you use every day?](#4-what-is-cargo-and-which-commands-do-you-use-every-day)
- [5: What is the difference between a crate and a package?](#5-what-is-the-difference-between-a-crate-and-a-package)
- [6: What changed in the Rust 2024 edition?](#6-what-changed-in-the-rust-2024-edition)
- [7: Why are variables immutable by default, and how do you make one mutable?](#7-why-are-variables-immutable-by-default-and-how-do-you-make-one-mutable)
- [8: What is shadowing?](#8-what-is-shadowing)
- [9: Which scalar types does Rust have?](#9-which-scalar-types-does-rust-have)
- [10: How do tuples work, and how do you read their values?](#10-how-do-tuples-work-and-how-do-you-read-their-values)
- [11: What is an array, and how does it differ from a Vec?](#11-what-is-an-array-and-how-does-it-differ-from-a-vec)
- [12: What is a slice?](#12-what-is-a-slice)
- [13: What is the difference between String and &str?](#13-what-is-the-difference-between-string-and-str)
- [14: What is the difference between an expression and a statement?](#14-what-is-the-difference-between-an-expression-and-a-statement)
- [15: How do if and loop work as expressions?](#15-how-do-if-and-loop-work-as-expressions)
- [16: Which loops does Rust have, and when do you use each?](#16-which-loops-does-rust-have-and-when-do-you-use-each)
- [17: How do you define a function, and what does the return type look like?](#17-how-do-you-define-a-function-and-what-does-the-return-type-look-like)
- [18: What is Option<T>, and why use it instead of null?](#18-what-is-optiont-and-why-use-it-instead-of-null)
- [19: What is Result<T, E>?](#19-what-is-resultt-e)
- [20: What does the ? operator do?](#20-what-does-the--operator-do)
- [21: How does match work, and why must it be exhaustive?](#21-how-does-match-work-and-why-must-it-be-exhaustive)
- [22: What are the three ownership rules?](#22-what-are-the-three-ownership-rules)
- [23: What happens when you assign a String to another variable?](#23-what-happens-when-you-assign-a-string-to-another-variable)
- [24: What is the Copy trait, and which types implement it?](#24-what-is-the-copy-trait-and-which-types-implement-it)
- [25: How does clone differ from a move?](#25-how-does-clone-differ-from-a-move)
- [26: What are references, and what are the two kinds?](#26-what-are-references-and-what-are-the-two-kinds)
- [27: What are the borrowing rules?](#27-what-are-the-borrowing-rules)
- [28: What does a dangling reference mean, and how does Rust prevent one?](#28-what-does-a-dangling-reference-mean-and-how-does-rust-prevent-one)
- [29: How do you define a struct and add methods to it?](#29-how-do-you-define-a-struct-and-add-methods-to-it)
- [30: How do enums in Rust differ from enums in C or Java?](#30-how-do-enums-in-rust-differ-from-enums-in-c-or-java)
- [31: How do modules, pub, and use fit together?](#31-how-do-modules-pub-and-use-fit-together)
- [32: What does pub(crate) mean?](#32-what-does-pubcrate-mean)
- [33: What is a trait?](#33-what-is-a-trait)
- [34: How do you implement a trait for your own type?](#34-how-do-you-implement-a-trait-for-your-own-type)
- [35: What does #[derive] do, and which traits are commonly derived?](#35-what-does-derive-do-and-which-traits-are-commonly-derived)
- [36: How do you print values and debug output?](#36-how-do-you-print-values-and-debug-output)
- [37: What is the difference between a function and a macro?](#37-what-is-the-difference-between-a-function-and-a-macro)
- [38: What is Vec<T>, and how do you use it?](#38-what-is-vect-and-how-do-you-use-it)
- [39: How do you count words with HashMap and the entry API?](#39-how-do-you-count-words-with-hashmap-and-the-entry-api)
- [40: What is a closure?](#40-what-is-a-closure)
- [41: What is an iterator, and why are adapters like map and filter lazy?](#41-what-is-an-iterator-and-why-are-adapters-like-map-and-filter-lazy)
- [42: How does collect know which collection to build?](#42-how-does-collect-know-which-collection-to-build)
- [43: What are generics, and how do you write a generic function?](#43-what-are-generics-and-how-do-you-write-a-generic-function)
- [44: What is a lifetime annotation, and when do you need one?](#44-what-is-a-lifetime-annotation-and-when-do-you-need-one)
- [45: How do you read a line from standard input?](#45-how-do-you-read-a-line-from-standard-input)
- [46: How do you write and run unit tests?](#46-how-do-you-write-and-run-unit-tests)
- [47: What is the difference between panic! and returning an error?](#47-what-is-the-difference-between-panic-and-returning-an-error)
- [48: What is unwrap, and why be careful with it?](#48-what-is-unwrap-and-why-be-careful-with-it)
- [49: What is the difference between self, &self, and &mut self?](#49-what-is-the-difference-between-self-self-and-mut-self)
- [50: Which tools help keep Rust code clean and correct?](#50-which-tools-help-keep-rust-code-clean-and-correct)

### Moderate Questions (51-100)

- [51: How do you add a dependency, and what does a version requirement like "1.0" mean?](#51-how-do-you-add-a-dependency-and-what-does-a-version-requirement-like-10-mean)
- [52: What is Cargo.lock, and should you commit it?](#52-what-is-cargolock-and-should-you-commit-it)
- [53: What is a Cargo workspace?](#53-what-is-a-cargo-workspace)
- [54: What are Cargo features?](#54-what-are-cargo-features)
- [55: What is the difference between the dev and release profiles?](#55-what-is-the-difference-between-the-dev-and-release-profiles)
- [56: When would you use thiserror and when would you use anyhow?](#56-when-would-you-use-thiserror-and-when-would-you-use-anyhow)
- [57: How do you write a custom error type without a crate?](#57-how-do-you-write-a-custom-error-type-without-a-crate)
- [58: How does the ? operator convert between error types?](#58-how-does-the--operator-convert-between-error-types)
- [59: What is Box<dyn Error>, and when should you use it?](#59-what-is-boxdyn-error-and-when-should-you-use-it)
- [60: What is impl Trait in argument and return position?](#60-what-is-impl-trait-in-argument-and-return-position)
- [61: What is the difference between static and dynamic dispatch?](#61-what-is-the-difference-between-static-and-dynamic-dispatch)
- [62: What is object safety, and why does it matter for dyn Trait?](#62-what-is-object-safety-and-why-does-it-matter-for-dyn-trait)
- [63: What are associated types, and how do they differ from generic parameters?](#63-what-are-associated-types-and-how-do-they-differ-from-generic-parameters)
- [64: What is the orphan rule?](#64-what-is-the-orphan-rule)
- [65: What is Deref, and how does auto-deref work?](#65-what-is-deref-and-how-does-auto-deref-work)
- [66: What is Drop, and in what order are values dropped?](#66-what-is-drop-and-in-what-order-are-values-dropped)
- [67: What is RAII, and how does Rust use it?](#67-what-is-raii-and-how-does-rust-use-it)
- [68: What are Box, Rc, and Arc, and when do you use each?](#68-what-are-box-rc-and-arc-and-when-do-you-use-each)
- [69: What is RefCell, and what is interior mutability?](#69-what-is-refcell-and-what-is-interior-mutability)
- [70: When do you use Cell instead of RefCell?](#70-when-do-you-use-cell-instead-of-refcell)
- [71: How do reference cycles happen, and how does Weak help?](#71-how-do-reference-cycles-happen-and-how-does-weak-help)
- [72: What are Send and Sync?](#72-what-are-send-and-sync)
- [73: How do you start threads, and why does the closure need move?](#73-how-do-you-start-threads-and-why-does-the-closure-need-move)
- [74: How do you share mutable state between threads?](#74-how-do-you-share-mutable-state-between-threads)
- [75: How do channels work in Rust?](#75-how-do-channels-work-in-rust)
- [76: When is RwLock better than Mutex?](#76-when-is-rwlock-better-than-mutex)
- [77: What are atomic types, and what does Ordering do?](#77-what-are-atomic-types-and-what-does-ordering-do)
- [78: How do async and await work in Rust?](#78-how-do-async-and-await-work-in-rust)
- [79: What is a Future, and how is it polled?](#79-what-is-a-future-and-how-is-it-polled)
- [80: Why do you need Tokio, and how do you start it?](#80-why-do-you-need-tokio-and-how-do-you-start-it)
- [81: What is the difference between tokio::spawn and std::thread::spawn?](#81-what-is-the-difference-between-tokiospawn-and-stdthreadspawn)
- [82: What is the difference between tokio::join! and spawning tasks?](#82-what-is-the-difference-between-tokiojoin-and-spawning-tasks)
- [83: Why is holding a std Mutex lock across an await point a problem?](#83-why-is-holding-a-std-mutex-lock-across-an-await-point-a-problem)
- [84: How do you read and write JSON with serde?](#84-how-do-you-read-and-write-json-with-serde)
- [85: What is Cow, and when is it useful?](#85-what-is-cow-and-when-is-it-useful)
- [86: How do enumerate and zip help when you loop over collections?](#86-how-do-enumerate-and-zip-help-when-you-loop-over-collections)
- [87: How do you parse a value from a string with FromStr?](#87-how-do-you-parse-a-value-from-a-string-with-fromstr)
- [88: How do you write a function that accepts many string types?](#88-how-do-you-write-a-function-that-accepts-many-string-types)
- [89: What is let-else, and what are slice patterns?](#89-what-is-let-else-and-what-are-slice-patterns)
- [90: What is the difference between const and static?](#90-what-is-the-difference-between-const-and-static)
- [91: When do you need a where clause?](#91-when-do-you-need-a-where-clause)
- [92: What is the newtype pattern?](#92-what-is-the-newtype-pattern)
- [93: How do Default and the builder pattern work together?](#93-how-do-default-and-the-builder-pattern-work-together)
- [94: How do you test async code?](#94-how-do-you-test-async-code)
- [95: How do you test code that depends on a database or an HTTP service?](#95-how-do-you-test-code-that-depends-on-a-database-or-an-http-service)
- [96: What are documentation tests?](#96-what-are-documentation-tests)
- [97: How do you benchmark Rust code?](#97-how-do-you-benchmark-rust-code)
- [98: What is the difference between iter, iter_mut, and into_iter?](#98-what-is-the-difference-between-iter-iter_mut-and-into_iter)
- [99: How does Rust handle integer overflow?](#99-how-does-rust-handle-integer-overflow)
- [100: How do you turn bytes into text, and what does from_utf8_lossy do?](#100-how-do-you-turn-bytes-into-text-and-what-does-from_utf8_lossy-do)

### Advanced Questions (101-150)

- [101: How does the borrow checker decide how long a borrow lasts?](#101-how-does-the-borrow-checker-decide-how-long-a-borrow-lasts)
- [102: What is variance, and why does it matter for lifetimes?](#102-what-is-variance-and-why-does-it-matter-for-lifetimes)
- [103: What is Pin, and why do async futures need it?](#103-what-is-pin-and-why-do-async-futures-need-it)
- [104: What is Unpin, and when does it matter?](#104-what-is-unpin-and-when-does-it-matter)
- [105: How does an async function become a state machine?](#105-how-does-an-async-function-become-a-state-machine)
- [106: Why does tokio::spawn require Send, and how do you spawn a future that is not Send?](#106-why-does-tokiospawn-require-send-and-how-do-you-spawn-a-future-that-is-not-send)
- [107: How does Tokio's multi-thread scheduler distribute work?](#107-how-does-tokios-multi-thread-scheduler-distribute-work)
- [108: Why is blocking code inside an async task a problem, and what do you do instead?](#108-why-is-blocking-code-inside-an-async-task-a-problem-and-what-do-you-do-instead)
- [109: What is cancellation safety?](#109-what-is-cancellation-safety)
- [110: How does tokio::select! work?](#110-how-does-tokioselect-work)
- [111: How do async functions in traits work?](#111-how-do-async-functions-in-traits-work)
- [112: What are async closures, and what are the AsyncFn traits?](#112-what-are-async-closures-and-what-are-the-asyncfn-traits)
- [113: How does the Axum Router and handler model work?](#113-how-does-the-axum-router-and-handler-model-work)
- [114: How do extractors work, and why does the body extractor have to come last?](#114-how-do-extractors-work-and-why-does-the-body-extractor-have-to-come-last)
- [115: How do you share state in Axum?](#115-how-do-you-share-state-in-axum)
- [116: How do you write middleware in Axum?](#116-how-do-you-write-middleware-in-axum)
- [117: How do you turn application errors into HTTP responses?](#117-how-do-you-turn-application-errors-into-http-responses)
- [118: How do you add graceful shutdown to an Axum server?](#118-how-do-you-add-graceful-shutdown-to-an-axum-server)
- [119: What is tower::Service, and why does Rust web code build on it?](#119-what-is-towerservice-and-why-does-rust-web-code-build-on-it)
- [120: How do you talk to PostgreSQL from Rust with sqlx?](#120-how-do-you-talk-to-postgresql-from-rust-with-sqlx)
- [121: What does unsafe allow you to do?](#121-what-does-unsafe-allow-you-to-do)
- [122: What changed for unsafe functions in the 2024 edition?](#122-what-changed-for-unsafe-functions-in-the-2024-edition)
- [123: What is undefined behavior in Rust, and what are common causes?](#123-what-is-undefined-behavior-in-rust-and-what-are-common-causes)
- [124: What is Miri, and how do you use it?](#124-what-is-miri-and-how-do-you-use-it)
- [125: How do you call C code from Rust?](#125-how-do-you-call-c-code-from-rust)
- [126: What is a niche optimization, and why does Option<&T> take no extra space?](#126-what-is-a-niche-optimization-and-why-does-optiont-take-no-extra-space)
- [127: What does #[repr(C)] change, and when do you need it?](#127-what-does-reprc-change-and-when-do-you-need-it)
- [128: How do you reduce heap allocations in hot code?](#128-how-do-you-reduce-heap-allocations-in-hot-code)
- [129: How does monomorphization affect compile time and binary size?](#129-how-does-monomorphization-affect-compile-time-and-binary-size)
- [130: What does "zero cost abstraction" mean in Rust?](#130-what-does-zero-cost-abstraction-mean-in-rust)
- [131: How do you profile a Rust program?](#131-how-do-you-profile-a-rust-program)
- [132: How do you speed up Rust build times?](#132-how-do-you-speed-up-rust-build-times)
- [133: What release profile settings improve performance, and what do they cost?](#133-what-release-profile-settings-improve-performance-and-what-do-they-cost)
- [134: Why is the default HashMap hasher slow, and what can you use instead?](#134-why-is-the-default-hashmap-hasher-slow-and-what-can-you-use-instead)
- [135: How do you call Rust from Node.js through WebAssembly?](#135-how-do-you-call-rust-from-nodejs-through-webassembly)
- [136: What is the difference between wasm32-wasip1 and wasm32-unknown-unknown?](#136-what-is-the-difference-between-wasm32-wasip1-and-wasm32-unknown-unknown)
- [137: How does data move between JavaScript and WebAssembly?](#137-how-does-data-move-between-javascript-and-webassembly)
- [138: How do you write a Node.js native addon in Rust?](#138-how-do-you-write-a-nodejs-native-addon-in-rust)
- [139: When would you pick WebAssembly, a native addon, or a Node.js worker thread?](#139-when-would-you-pick-webassembly-a-native-addon-or-a-nodejs-worker-thread)
- [140: What happens when a panic reaches an extern "C" function?](#140-what-happens-when-a-panic-reaches-an-extern-c-function)
- [141: How would you design a retry with exponential backoff?](#141-how-would-you-design-a-retry-with-exponential-backoff)
- [142: How do you build a bounded work queue with backpressure?](#142-how-do-you-build-a-bounded-work-queue-with-backpressure)
- [143: How do you stream a large file in an Axum response without loading it into memory?](#143-how-do-you-stream-a-large-file-in-an-axum-response-without-loading-it-into-memory)
- [144: A service makes millions of small allocations and is slow. How do you investigate?](#144-a-service-makes-millions-of-small-allocations-and-is-slow-how-do-you-investigate)
- [145: When do you use Arc with RwLock, and when do you use an actor?](#145-when-do-you-use-arc-with-rwlock-and-when-do-you-use-an-actor)
- [146: How do you design a public crate API that can change safely over time?](#146-how-do-you-design-a-public-crate-api-that-can-change-safely-over-time)
- [147: How do you catch accidental breaking changes before a release?](#147-how-do-you-catch-accidental-breaking-changes-before-a-release)
- [148: What is a minimum supported Rust version (MSRV), and how do you declare one?](#148-what-is-a-minimum-supported-rust-version-msrv-and-how-do-you-declare-one)
- [149: How do you structure error handling across layers in a web service?](#149-how-do-you-structure-error-handling-across-layers-in-a-web-service)
- [150: A Tokio server panics while handling a request. How do you keep it running and find the cause?](#150-a-tokio-server-panics-while-handling-a-request-how-do-you-keep-it-running-and-find-the-cause)

---

# Easy Questions (1-50)

## 1: What is Rust and what is it used for?

Rust is a systems programming language that aims for memory safety and high performance without a garbage collector. It is used for command line tools, operating system components, browsers, embedded firmware, databases, and web backends. The compiler catches many memory bugs before the program runs, so code that compiles avoids whole groups of problems such as use after free and data races.

## 2: Who created Rust and how did it reach 1.0?

Graydon Hoare started Rust as a personal project, and Mozilla supported it in its early years. Rust 1.0 shipped in May 2015 with a promise of backward compatibility: code that compiles on 1.0 should still compile on newer stable releases. The project is now run by the Rust Project teams, and the Rust Foundation handles funding and infrastructure.

## 3: How do you install Rust and keep it up to date?

You install Rust with rustup, the official toolchain manager. It installs the compiler, Cargo, and the standard library, and it manages the stable, beta, and nightly channels.

```bash
# Install rustup and the stable toolchain (Linux and macOS)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Update to the newest stable release
rustup update stable

rustc --version
cargo --version
```

## 4: What is Cargo and which commands do you use every day?

Cargo is Rust's build system and package manager. It downloads dependencies from crates.io, compiles your code, runs tests, and builds documentation.

```bash
cargo new my-app        # create a binary project
cargo build             # compile in debug mode
cargo run               # build and run
cargo test              # run unit, integration, and doc tests
cargo doc --open        # build and open the API docs
```

## 5: What is the difference between a crate and a package?

A crate is a unit of compilation. It is either a library or a binary. A package is a folder with a `Cargo.toml` file that holds one or more crates. A package can have at most one library crate, plus any number of binary crates, which usually live in `src/bin/`.

## 6: What changed in the Rust 2024 edition?

An edition is a set of opt-in changes. Each crate picks its edition in `Cargo.toml`, so older code keeps working. `cargo new` sets `edition = "2024"` today. Notable changes in 2024 include:

- `unsafe extern` blocks are required, and items inside them can be marked `safe` or `unsafe`.
- The `unsafe_op_in_unsafe_fn` lint is on by default, so unsafe operations inside an unsafe fn need their own `unsafe` block.
- `std::env::set_var` and `std::env::remove_var` are `unsafe`, because changing the environment can race with other threads.
- `gen` is a reserved keyword.
- Temporaries in a block's final expression are dropped before the block's local variables.
- Let chains such as `if let Some(x) = a && x > 0` are available.

```rust
// Edition 2024: setting env vars is unsafe because other threads may read them
unsafe { std::env::set_var("APP_MODE", "production") };
```

## 7: Why are variables immutable by default, and how do you make one mutable?

Immutability by default makes code easier to reason about, because a value only changes where you can see `mut`. Add `mut` when you need to reassign or mutate the value.

```rust
let x = 5;
// x = 6; // error[E0384]: cannot assign twice to immutable variable
let mut y = 5;
y += 1;
```

## 8: What is shadowing?

Shadowing means declaring a new variable with the same name. The new binding hides the old one, and it can have a different type. Shadowing creates a new variable, while `mut` changes the existing one.

```rust
let spaces = "   ";
let spaces = spaces.len(); // now a usize
```

## 9: Which scalar types does Rust have?

Rust has signed integers (`i8` to `i128`, plus `isize`), unsigned integers (`u8` to `u128`, plus `usize`), floating point numbers (`f32` and `f64`), `bool`, and `char`. Integer literals default to `i32` and float literals default to `f64`. A `char` is a 4-byte Unicode scalar value, so it is not the same as a byte.

## 10: How do tuples work, and how do you read their values?

A tuple groups values of different types into one fixed-size value. You can read a field by its index or destructure the whole tuple with a pattern.

```rust
let point: (i32, f64, &str) = (3, 4.5, "label");
let (x, y, name) = point;
println!("{x} {y} {name}");
println!("{}", point.0);
```

## 11: What is an array, and how does it differ from a Vec?

An array has a length known at compile time, and a local array lives on the stack. A `Vec<T>` has a length that can change at runtime, and its elements live on the heap.

```rust
let days: [&str; 3] = ["Mon", "Tue", "Wed"];
let mut items: Vec<&str> = vec!["Mon", "Tue"];
items.push("Wed");
```

## 12: What is a slice?

A slice is a borrowed view into a contiguous run of elements. `&[T]` is a slice of elements, and `&str` is a slice of UTF-8 text. Functions that take slices work with arrays, vectors, and sub-ranges without copying data.

```rust
fn sum(values: &[i32]) -> i32 {
    values.iter().sum()
}

let v = vec![1, 2, 3, 4];
println!("{}", sum(&v[1..3])); // 2 + 3 = 5
```

## 13: What is the difference between String and &str?

`String` is an owned, growable, heap-allocated buffer of UTF-8 bytes. `&str` is a borrowed reference to UTF-8 text stored somewhere else, such as a string literal or part of a `String`. A function that only reads text should take `&str`, so callers can pass either type.

## 14: What is the difference between an expression and a statement?

A statement ends with a semicolon and produces no value. An expression produces a value. Rust code is mostly expressions, so the last expression in a block, written without a semicolon, becomes the block's value. A stray semicolon at the end of a function body is a common reason for a "expected i32, found ()" error.

```rust
fn plus_one(x: i32) -> i32 {
    x + 1 // no semicolon, so this is the return value
}
```

## 15: How do if and loop work as expressions?

`if` is an expression, so both branches must produce the same type. `loop` can return a value through `break`.

```rust
let n = 7;
let label = if n % 2 == 0 { "even" } else { "odd" };

let mut counter = 0;
let found = loop {
    counter += 1;
    if counter == 10 {
        break counter * 2;
    }
};
println!("{label} {found}"); // odd 20
```

## 16: Which loops does Rust have, and when do you use each?

`loop` runs until you call `break`. `while` runs while a condition is true. `for` iterates over anything that implements `IntoIterator`, such as ranges, vectors, and iterators. For collections and ranges, prefer `for`, because it avoids manual index math and out of bounds errors.

```rust
for i in 0..3 {
    print!("{i} "); // 0 1 2
}

for i in 0..=3 {
    print!("{i} "); // 0 1 2 3
}

let names = ["ana", "ben"];
for name in &names {
    println!("{name}");
}
```

## 17: How do you define a function, and what does the return type look like?

Function parameters need type annotations. The return type follows `->`. If there is no arrow, the function returns `()`, the unit type. Use `return` for an early exit.

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

## 18: What is Option<T>, and why use it instead of null?

`Option<T>` is an enum with two variants: `Some(T)` and `None`. It makes a missing value part of the type, so the compiler forces you to handle the `None` case before you use the value. Safe Rust has no null references.

```rust
fn first_word(text: &str) -> Option<&str> {
    text.split_whitespace().next()
}
```

## 19: What is Result<T, E>?

`Result<T, E>` is an enum with `Ok(T)` for success and `Err(E)` for failure. Functions that can fail return a `Result`, and the caller decides what to do with the error. Use it for expected failures such as bad input or a missing file. Keep `panic!` for bugs.

```rust
use std::fs;

fn read_config(path: &str) -> Result<String, std::io::Error> {
    fs::read_to_string(path)
}
```

## 20: What does the ? operator do?

The `?` operator returns early with the error when a `Result` is `Err`, or with `None` when an `Option` is `None`. Otherwise it unwraps the value. It can only be used in a function whose return type can carry that error or `None`.

```rust
use std::error::Error;
use std::fs;

fn read_port(path: &str) -> Result<u16, Box<dyn Error>> {
    let text = fs::read_to_string(path)?;
    let port = text.trim().parse::<u16>()?;
    Ok(port)
}
```

## 21: How does match work, and why must it be exhaustive?

`match` compares a value against a list of patterns. The compiler checks that every possible value is covered. When you add a new enum variant, every `match` that misses it becomes a compile error, which is useful during refactors. Use `_` as a catch-all only when you really do not care about the rest.

```rust
enum Shape {
    Circle(f64),
    Square(f64),
}

fn area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle(r) => std::f64::consts::PI * r * r,
        Shape::Square(s) => s * s,
    }
}
```

## 22: What are the three ownership rules?

Each value has exactly one owner at a time. When the owner goes out of scope, the value is dropped. Ownership can move from one variable to another, and after a move the old variable cannot be used. These rules let Rust free memory at a known point without a garbage collector.

## 23: What happens when you assign a String to another variable?

The value moves. The new variable owns the heap data, and the old variable is no longer valid, so the compiler rejects later uses. This stops two owners from freeing the same memory twice.

```rust
let a = String::from("hello");
let b = a;
// println!("{a}"); // error[E0382]: borrow of moved value: `a`
println!("{b}");
```

## 24: What is the Copy trait, and which types implement it?

Types that implement `Copy` are duplicated on assignment instead of moved. Integers, floats, `bool`, `char`, shared references (`&T`), and tuples or arrays made only of `Copy` types are all `Copy`. Types that own heap memory, such as `String` and `Vec<T>`, are never `Copy`, and a type that implements `Drop` cannot be `Copy`.

## 25: How does clone differ from a move?

`clone()` makes an explicit, independent copy of the owned data, which can be expensive for large values. A move transfers ownership without copying the heap data. Clone when you need two independent owners. Borrow when you only need to read the value.

## 26: What are references, and what are the two kinds?

A reference lets you use a value without taking ownership. `&T` is a shared, read-only reference, and `&mut T` is an exclusive, mutable reference. Passing `&value` to a function borrows it, and the owner gets the value back when the function returns.

```rust
fn len_of(text: &String) -> usize {
    text.len()
}

fn add_suffix(text: &mut String) {
    text.push_str("!");
}

let mut s = String::from("hi");
println!("{}", len_of(&s));
add_suffix(&mut s);
```

## 27: What are the borrowing rules?

At any time you can have either any number of shared references or exactly one mutable reference to a value, but not both. The rule removes data races inside a single thread, and it stops you from holding a pointer into a vector while the vector reallocates.

```rust
let mut v = vec![1, 2, 3];
let first = &v[0];
// v.push(4); // error: cannot borrow `v` as mutable because it is also borrowed as immutable
println!("{first}");
v.push(4); // fine here, because `first` is no longer used
```

## 28: What does a dangling reference mean, and how does Rust prevent one?

A dangling reference points to memory that has already been freed. Rust's borrow checker verifies that every reference lives no longer than the data it points to. If you try to return a reference to a local variable, the compiler stops you with an error about a value that does not live long enough.

```rust
// fn make() -> &String { let s = String::new(); &s }  // does not compile
fn make() -> String {
    let s = String::new();
    s // return the owned value instead
}
```

## 29: How do you define a struct and add methods to it?

A struct groups named fields. Methods go inside an `impl` block. The first parameter of a method is `self`, `&self`, or `&mut self`, which controls whether the method takes ownership, reads, or mutates the instance.

```rust
struct Counter {
    count: u32,
}

impl Counter {
    fn new() -> Self {
        Counter { count: 0 }
    }

    fn increment(&mut self) {
        self.count += 1;
    }

    fn value(&self) -> u32 {
        self.count
    }
}
```

## 30: How do enums in Rust differ from enums in C or Java?

Rust enum variants can hold data, and each variant can have a different shape. This makes enums a good way to model state, such as a message that is either a quit signal, a move with coordinates, or some text. Combined with `match`, the compiler checks that every case is handled.

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
}

fn describe(msg: &Message) -> String {
    match msg {
        Message::Quit => "quit".to_string(),
        Message::Move { x, y } => format!("move to {x},{y}"),
        Message::Write(text) => text.clone(),
    }
}
```

## 31: How do modules, pub, and use fit together?

Modules organize code inside a crate. Items are private by default, and `pub` makes them visible to code outside the module. `use` brings a path into scope so you do not have to write the full path each time. Paths can start with `crate::`, `self::`, or `super::`.

```rust
mod billing {
    pub mod invoice {
        pub fn total(cents: u64) -> u64 {
            cents + super::tax(cents)
        }
    }

    fn tax(cents: u64) -> u64 {
        cents / 10
    }
}

use billing::invoice::total;

fn main() {
    println!("{}", total(1000));
}
```

## 32: What does pub(crate) mean?

`pub(crate)` makes an item visible across the whole crate but hides it from other crates that depend on yours. It is useful for internal helpers that need to be shared between modules without becoming part of the public API.

## 33: What is a trait?

A trait describes behavior that types can implement, similar to an interface in other languages. A trait has method signatures, and it can provide default method bodies. Traits are how Rust does shared behavior, operator overloading, and most of the standard library's abstractions.

```rust
trait Speak {
    fn name(&self) -> String;

    fn greet(&self) -> String {
        format!("Hello, I am {}", self.name())
    }
}
```

## 34: How do you implement a trait for your own type?

Write an `impl Trait for Type` block with the required methods. You can then call the trait's methods on values of that type, and you can use the type wherever the trait is required. The example below implements the standard `Display` trait so `println!("{p}")` works.

```rust
use std::fmt;

struct Point {
    x: i32,
    y: i32,
}

impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}

let p = Point { x: 1, y: 2 };
println!("{p}"); // (1, 2)
```

## 35: What does #[derive] do, and which traits are commonly derived?

`#[derive]` generates trait implementations for you when the fields support them. The traits you see most are `Debug` for `{:?}` output, `Clone`, `Copy`, `PartialEq` and `Eq` for comparisons, `Hash` for use as a map key, and `Default` for a zero-like value.

```rust
#[derive(Debug, Clone, PartialEq, Default)]
struct Settings {
    retries: u32,
    verbose: bool,
}
```

## 36: How do you print values and debug output?

`println!` writes to standard output with a newline, and `print!` writes without one. `{}` uses the `Display` trait, while `{:?}` uses `Debug`. `{:#?}` prints a pretty, multi-line debug form. `dbg!` prints the file, line, and expression along with its value, and it returns the value, so you can drop it into an expression.

```rust
let items = vec![1, 2, 3];
println!("{items:?}");
println!("{:#?}", items);
let total: i32 = dbg!(items.iter().sum());
```

## 37: What is the difference between a function and a macro?

A function runs at runtime and has a fixed signature. A macro runs at compile time, expands into code before type checking, and can accept a variable number of arguments. `println!` and `vec!` are macros. You define simple ones with `macro_rules!`, and procedural macros can derive code or transform attributes.

```rust
macro_rules! square {
    ($x:expr) => {
        $x * $x
    };
}

println!("{}", square!(4)); // 16
```

## 38: What is Vec<T>, and how do you use it?

`Vec<T>` is a growable array on the heap. You create one with `Vec::new()`, `Vec::with_capacity(n)` when you know the size, or the `vec!` macro. Use `push` and `pop` to change the end, and iterate with `iter()` to read elements.

```rust
let mut scores: Vec<u32> = Vec::with_capacity(10);
scores.push(90);
scores.push(75);
let best = scores.iter().max();
```

## 39: How do you count words with HashMap and the entry API?

`HashMap<K, V>` stores key value pairs. The `entry` method finds a key and lets you insert a default only when it is missing, all in one lookup. This is the idiomatic way to count or group values.

```rust
use std::collections::HashMap;

let text = "a b a c a";
let mut counts: HashMap<&str, u32> = HashMap::new();
for word in text.split_whitespace() {
    *counts.entry(word).or_insert(0) += 1;
}
println!("{}", counts["a"]); // 3
```

## 40: What is a closure?

A closure is an anonymous function that can capture variables from the scope where it is defined. Closures are written with `|args| body`. They capture by reference, by mutable reference, or by value, depending on how the body uses the captured variables. Add `move` to force capture by value, which is common when passing closures to threads.

```rust
let factor = 3;
let scale = |x: i32| x * factor; // captures factor by reference
println!("{}", scale(5)); // 15
```

## 41: What is an iterator, and why are adapters like map and filter lazy?

An iterator produces a sequence of values one at a time through the `Iterator` trait and its `next` method. Adapters such as `map` and `filter` only describe the work. Nothing runs until a consumer, such as `collect`, `sum`, or a `for` loop, pulls values through the chain. Iterator chains usually compile to code as fast as a hand-written loop.

```rust
let evens: Vec<i32> = (1..=10)
    .filter(|n| n % 2 == 0)
    .map(|n| n * n)
    .collect();
// [4, 16, 36, 64, 100]
```

## 42: How does collect know which collection to build?

`collect` builds any type that implements `FromIterator`. The compiler infers the target from the type annotation on the variable or from a turbofish. When inference cannot decide, use `collect::<Vec<_>>()` or another explicit type.

```rust
let words = "one two three";
let lengths = words.split(' ').map(str::len).collect::<Vec<_>>();
let joined: String = vec!["a", "b"].concat();
```

## 43: What are generics, and how do you write a generic function?

Generics let one function or type work with many concrete types. You name a type parameter in angle brackets and add trait bounds for the operations you need. At compile time, Rust generates a specialized copy for each type used, which is called monomorphization.

```rust
fn largest<T: PartialOrd + Copy>(items: &[T]) -> T {
    let mut best = items[0];
    for &item in items {
        if item > best {
            best = item;
        }
    }
    best
}

println!("{}", largest(&[3, 9, 4])); // 9
```

## 44: What is a lifetime annotation, and when do you need one?

A lifetime annotation such as `'a` describes how long references are valid, so the compiler can check them. You need one when a function returns a reference and the compiler cannot tell which input it came from. The annotation does not make anything live longer. It only links the lifetimes.

```rust
fn longer<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() >= y.len() { x } else { y }
}
```

## 45: How do you read a line from standard input?

Use `std::io::stdin().read_line` with a mutable `String`. It appends the line, including the newline, to the string, so trim it before parsing. The call returns a `Result`, so handle the error with `?` or `expect`.

```rust
use std::io::{self, BufRead};

fn main() -> io::Result<()> {
    let mut line = String::new();
    io::stdin().read_line(&mut line)?;
    let n: i64 = line.trim().parse().expect("not a number");
    println!("{}", n * 2);
    Ok(())
}
```

## 46: How do you write and run unit tests?

Put unit tests in a `#[cfg(test)]` module next to the code. Mark each test with `#[test]`, and use `assert!`, `assert_eq!`, or `assert_ne!`. Run them with `cargo test`. The `cfg(test)` attribute keeps the test code out of release builds.

```rust
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn adds_two_numbers() {
        assert_eq!(add(2, 2), 4);
    }
}
```

## 47: What is the difference between panic! and returning an error?

`panic!` stops the current thread, unwinds its stack by default, and signals a bug in the program, such as an index that should never be out of range. Returning `Err` is for failures a caller can reasonably handle, such as a missing file or a network timeout. Libraries should return errors, and applications can decide where to panic.

## 48: What is unwrap, and why be careful with it?

`unwrap` returns the value inside `Some` or `Ok`, and panics on `None` or `Err`. It is fine in tests and quick prototypes. In production code, prefer `?`, a `match`, `unwrap_or`, or `expect`, which at least explains the failure in the panic message.

```rust
let port: u16 = std::env::var("PORT")
    .ok()
    .and_then(|v| v.parse().ok())
    .unwrap_or(3000);
```

## 49: What is the difference between self, &self, and &mut self?

`self` takes ownership of the value, so the caller cannot use it afterward. `&self` borrows the value for reading. `&mut self` borrows it for writing. Choose the weakest form that does the job, because it gives callers the most freedom.

## 50: Which tools help keep Rust code clean and correct?

`cargo fmt` formats code with rustfmt. `cargo clippy` runs a large set of lints that point out common mistakes and non-idiomatic code. `cargo check` type checks quickly without producing a binary, which makes it handy in editors. Run all three in CI, and treat warnings as errors when you want strictness.

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo check
```

# Moderate Questions (51-100)

## 51: How do you add a dependency, and what does a version requirement like "1.0" mean?

Use `cargo add` to add a dependency to `Cargo.toml` without editing it by hand. A bare version such as `"1.0"` is a caret requirement, which means `>=1.0.0, <2.0.0`. Cargo picks the newest compatible release and records the exact choice in `Cargo.lock`.

```bash
cargo add serde --features derive
cargo add tokio --features full
cargo add serde_json@1
```

## 52: What is Cargo.lock, and should you commit it?

`Cargo.lock` records the exact versions of every dependency that was resolved. Commit it for binaries and applications so builds are reproducible. Library crates have traditionally left it out of git, because consumers resolve versions for themselves, though many teams commit it anyway for CI consistency.

## 53: What is a Cargo workspace?

A workspace groups several packages that share one `Cargo.lock` and one output directory. You declare it in a root `Cargo.toml` with a `[workspace]` table and a list of members. Workspaces are a good fit for an API server, a shared library, and a CLI that all live in one repository.

```toml
[workspace]
members = ["api", "core", "cli"]
resolver = "3"
```

## 54: What are Cargo features?

Features are named switches that turn optional code or dependencies on or off. They are additive, so enabling a feature should never break code that does not use it. Library authors use them to keep compile times and dependency trees small.

```toml
[dependencies]
serde = { version = "1", optional = true }

[features]
json = ["dep:serde"]
```

Note: `dep:` syntax stable since 1.60. Fine.

## 55: What is the difference between the dev and release profiles?

The dev profile compiles quickly, keeps debug info, and has overflow checks on. The release profile turns on optimizations and produces faster code, which is what you ship. You can tune both in `Cargo.toml` under `[profile.dev]` and `[profile.release]`.

```toml
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
```

## 56: When would you use thiserror and when would you use anyhow?

`thiserror` is a derive macro for library error types. Callers can match on each variant. `anyhow` provides a single flexible error type for applications, where you add context and print a chain of causes, but callers rarely match on the details. Many projects use `thiserror` in library crates and `anyhow` at the top level of a binary.

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum StoreError {
    #[error("record {0} not found")]
    NotFound(u64),
    #[error("database error")]
    Db(#[from] sqlx::Error),
}
```

## 57: How do you write a custom error type without a crate?

Define an enum for the failure cases, implement `Display`, and implement `std::error::Error`. Add `From` implementations for the errors you want `?` to convert automatically. This is more code than `thiserror`, but it has no dependencies.

```rust
use std::fmt;

#[derive(Debug)]
enum ConfigError {
    Missing(String),
    Parse(std::num::ParseIntError),
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::Missing(key) => write!(f, "missing key {key}"),
            ConfigError::Parse(e) => write!(f, "parse error: {e}"),
        }
    }
}

impl std::error::Error for ConfigError {}

impl From<std::num::ParseIntError> for ConfigError {
    fn from(e: std::num::ParseIntError) -> Self {
        ConfigError::Parse(e)
    }
}
```

## 58: How does the ? operator convert between error types?

When `?` hits an `Err(e)`, it calls `From::from(e)` to turn `e` into the function's error type. That is why a `From` implementation lets `?` work across layers. If no `From` implementation exists, the code does not compile.

## 59: What is Box<dyn Error>, and when should you use it?

`Box<dyn Error>` is a heap-allocated trait object that can hold any error type implementing `Error`. It is convenient for `main` and quick scripts, because `?` converts many error types into it. It loses type information, so callers cannot match on specific variants. Use a concrete enum in libraries.

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let n: i32 = "42".parse()?;
    println!("{n}");
    Ok(())
}
```

## 60: What is impl Trait in argument and return position?

In argument position, `impl Trait` is shorthand for a generic parameter with that bound. In return position, it hides the concrete type behind a trait, so you can return an iterator or closure without naming its type. The caller can only use the methods of the trait.

```rust
fn evens(limit: u32) -> impl Iterator<Item = u32> {
    (0..limit).filter(|n| n % 2 == 0)
}

fn print_all(items: impl IntoIterator<Item = impl std::fmt::Display>) {
    for item in items {
        println!("{item}");
    }
}
```

## 61: What is the difference between static and dynamic dispatch?

Generics use static dispatch. The compiler generates one copy per type, and calls are direct, which allows inlining but can grow the binary. `dyn Trait` uses dynamic dispatch. A pointer carries a vtable, so each call is an indirect jump, and you can mix different types in one collection.

```rust
trait Draw {
    fn draw(&self);
}

fn render_static<T: Draw>(item: &T) {
    item.draw();
}

fn render_dynamic(items: &[Box<dyn Draw>]) {
    for item in items {
        item.draw();
    }
}
```

## 62: What is object safety, and why does it matter for dyn Trait?

A trait is object safe, also called dyn compatible, when the compiler can build a vtable for it. A method that returns `Self`, takes a generic type parameter, or has no receiver usually breaks this rule. Such methods can be made to work by adding a `where Self: Sized` bound on that method.

```rust
trait Shape {
    fn area(&self) -> f64;
    fn clone_box(&self) -> Self where Self: Sized;
}
```

## 63: What are associated types, and how do they differ from generic parameters?

An associated type is a placeholder that each implementation fills in once. `Iterator` has `type Item`, so each iterator has exactly one item type. A generic parameter can be implemented many times for one type, such as `From<u8>` and `From<u16>` for the same struct. Use an associated type when the choice is fixed by the implementation.

```rust
struct Countdown(u32);

impl Iterator for Countdown {
    type Item = u32;

    fn next(&mut self) -> Option<u32> {
        if self.0 == 0 {
            None
        } else {
            self.0 -= 1;
            Some(self.0 + 1)
        }
    }
}
```

## 64: What is the orphan rule?

You can implement a trait for a type only if your crate defines either the trait or the type. This stops two crates from providing conflicting implementations of the same foreign trait for the same foreign type. To work around it, wrap the foreign type in your own struct, which is the newtype pattern.

## 65: What is Deref, and how does auto-deref work?

`Deref` lets a smart pointer act like the value it points to. When you call a method, Rust tries the receiver type, then dereferences it repeatedly until a method matches. That is why a `&String` can call `str` methods and a `Box<T>` can call `T` methods. Only implement `Deref` for smart pointer types, not as a general inheritance mechanism.

```rust
let boxed: Box<String> = Box::new(String::from("hello"));
println!("{}", boxed.len()); // String::len through Deref
```

## 66: What is Drop, and in what order are values dropped?

`Drop` runs cleanup code when a value goes out of scope, such as closing a file or releasing a lock. Locals are dropped in reverse order of declaration, and the fields of a struct are dropped in declaration order. You cannot call `drop` on a value directly, but you can call `std::mem::drop(value)` to end its life early.

```rust
struct Guard(&'static str);

impl Drop for Guard {
    fn drop(&mut self) {
        println!("dropping {}", self.0);
    }
}

fn main() {
    let _a = Guard("a");
    let _b = Guard("b");
    // prints: dropping b, then dropping a
}
```

## 67: What is RAII, and how does Rust use it?

RAII stands for "resource acquisition is initialization". A resource such as a file, socket, or lock is tied to a value's lifetime, so it is released automatically when the value is dropped. Rust uses RAII everywhere, so you rarely need a manual `close` call. A `MutexGuard` that unlocks on drop is a common example.

## 68: What are Box, Rc, and Arc, and when do you use each?

`Box<T>` owns a value on the heap and is a single owner. `Rc<T>` is a reference counted pointer for shared ownership within one thread. `Arc<T>` does the same with atomic counts, so it can be shared across threads. Use `Box` for recursive types or large values, `Rc` for shared single-threaded data, and `Arc` for shared data across threads.

```rust
use std::rc::Rc;

let shared = Rc::new(vec![1, 2, 3]);
let other = Rc::clone(&shared);
println!("{}", Rc::strong_count(&shared)); // 2
```

## 69: What is RefCell, and what is interior mutability?

Interior mutability lets you mutate data behind a shared reference. `RefCell<T>` checks borrowing rules at runtime instead of compile time. Calling `borrow_mut` while another borrow is active panics. Use it when the compiler cannot prove a safe borrow pattern but you know the code is sound.

```rust
use std::cell::RefCell;

let cache = RefCell::new(Vec::new());
cache.borrow_mut().push(1);
println!("{}", cache.borrow().len()); // 1
```

## 70: When do you use Cell instead of RefCell?

`Cell<T>` gives interior mutability for `Copy` types by copying values in and out. It never hands out references, so it cannot panic from borrow conflicts. It is lighter than `RefCell` for simple counters and flags.

```rust
use std::cell::Cell;

let hits = Cell::new(0u32);
hits.set(hits.get() + 1);
```

## 71: How do reference cycles happen, and how does Weak help?

When two `Rc` values point at each other, their counts never reach zero, so memory leaks. A `Weak<T>` is a non-owning pointer created with `Rc::downgrade`. It does not keep the value alive, and `upgrade` returns `None` once the value is gone. Use `Weak` for back links such as a child pointing to its parent.

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

struct Node {
    parent: RefCell<Weak<Node>>,
}

let parent = Rc::new(Node { parent: RefCell::new(Weak::new()) });
let child = Rc::new(Node { parent: RefCell::new(Weak::new()) });
*child.parent.borrow_mut() = Rc::downgrade(&parent);
```

## 72: What are Send and Sync?

`Send` means a value can be moved to another thread. `Sync` means a shared reference to the value can be used from multiple threads. Both are auto traits, so the compiler derives them from the fields. `Rc` is neither, and `RefCell` is `Send` but not `Sync`, which is why `Arc<RefCell<T>>` is not thread safe.

## 73: How do you start threads, and why does the closure need move?

`std::thread::spawn` runs a closure on a new OS thread and returns a `JoinHandle`. The closure may outlive the current scope, so it has to own what it uses. `move` transfers ownership of captured values into the closure. Call `join` to wait for the thread and get its return value.

```rust
use std::thread;

let data = vec![1, 2, 3];
let handle = thread::spawn(move || data.iter().sum::<i32>());
let total = handle.join().expect("thread panicked");
println!("{total}"); // 6
```

## 74: How do you share mutable state between threads?

Wrap the data in `Arc<Mutex<T>>`. `Arc` shares ownership across threads, and `Mutex` gives exclusive access. Call `lock()`, which returns a guard that unlocks when dropped. If a thread panics while holding the lock, the mutex is poisoned, and `lock` returns an error that you can handle.

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = Vec::new();
for _ in 0..4 {
    let counter = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        *counter.lock().unwrap() += 1;
    }));
}
for h in handles {
    h.join().unwrap();
}
println!("{}", *counter.lock().unwrap()); // 4
```

## 75: How do channels work in Rust?

`std::sync::mpsc::channel` creates a sender and receiver pair. Multiple producers can clone the sender, and one consumer reads from the receiver. The channel closes when every sender is dropped, so `for msg in rx` ends on its own. For async code, use `tokio::sync::mpsc` instead.

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();
for id in 0..3 {
    let tx = tx.clone();
    thread::spawn(move || tx.send(id * 10).unwrap());
}
drop(tx); // close the channel so the loop below can finish

for value in rx {
    println!("{value}");
}
```

## 76: When is RwLock better than Mutex?

`RwLock<T>` allows many readers at once or one writer. It helps when reads far outnumber writes and the lock is held for a meaningful time. For short critical sections, a plain `Mutex` is often as fast and simpler, because `RwLock` has more bookkeeping.

```rust
use std::sync::RwLock;

let config = RwLock::new(String::from("v1"));
{
    let r = config.read().unwrap();
    println!("{r}");
}
*config.write().unwrap() = String::from("v2");
```

## 77: What are atomic types, and what does Ordering do?

Atomic types such as `AtomicUsize` and `AtomicBool` allow lock free updates to a single value from several threads. `Ordering` controls how operations are ordered relative to other memory accesses. `Relaxed` is enough for a plain counter. `Acquire`, `Release`, and `AcqRel` are used when one thread's write must be visible to another thread's read.

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

static REQUESTS: AtomicUsize = AtomicUsize::new(0);

fn record_request() {
    REQUESTS.fetch_add(1, Ordering::Relaxed);
}
```

## 78: How do async and await work in Rust?

An `async fn` returns a future, and nothing runs until the future is polled. `.await` yields control to the runtime while the future is pending, so other tasks can run on the same thread. Rust does not ship a runtime in the standard library, so you need one such as Tokio.

```rust
async fn fetch_len(url: &str) -> usize {
    // imagine an HTTP call here
    url.len()
}
```

## 79: What is a Future, and how is it polled?

A `Future` is a trait with one method, `poll`, which returns `Poll::Ready(value)` or `Poll::Pending`. When a future returns `Pending`, it registers a waker, and the runtime calls `poll` again once the waker fires. You rarely write `poll` by hand, because `async` blocks and functions generate the state machine for you.

## 80: Why do you need Tokio, and how do you start it?

Tokio is the most widely used async runtime. It provides a task scheduler, timers, TCP and UDP sockets, file I/O helpers, and channels. Mark `main` with `#[tokio::main]` to start a multi-thread runtime for the program.

```rust
#[tokio::main]
async fn main() {
    let result = tokio::spawn(async { 21 * 2 }).await.unwrap();
    println!("{result}"); // 42
}
```

## 81: What is the difference between tokio::spawn and std::thread::spawn?

`tokio::spawn` creates a lightweight task on the runtime, and many tasks share a small pool of worker threads. `std::thread::spawn` creates a new OS thread for each call. Use `tokio::spawn` for async I/O work, and use threads or `spawn_blocking` for CPU heavy or blocking work.

## 82: What is the difference between tokio::join! and spawning tasks?

`tokio::join!` runs several futures concurrently inside the current task and waits for all of them. `tokio::try_join!` stops on the first error. `tokio::spawn` moves each future into its own task, which can run in parallel on other worker threads. `join!` needs no `Send` bound and no extra allocation, so it suits a few related calls.

```rust
let (users, orders) = tokio::join!(load_users(), load_orders());
```

## 83: Why is holding a std Mutex lock across an await point a problem?

A `std::sync::MutexGuard` is not `Send`, so a future that holds one across `.await` cannot be spawned on a multi-thread runtime. Even when it compiles, a blocked thread may stall other tasks. Drop the guard before awaiting, or use `tokio::sync::Mutex`, whose guard can be held across `.await`.

```rust
async fn bump(counter: &std::sync::Mutex<u32>) {
    {
        let mut n = counter.lock().unwrap();
        *n += 1;
    } // guard dropped here, before any await
    tokio::task::yield_now().await;
}
```

## 84: How do you read and write JSON with serde?

Derive `Serialize` and `Deserialize` on your types, then call `serde_json::from_str` and `serde_json::to_string`. Serde works on any format that has a serde crate, so the same types can read TOML or YAML.

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct User {
    id: u64,
    name: String,
}

let user: User = serde_json::from_str(r#"{"id":1,"name":"Ada"}"#)?;
let text = serde_json::to_string(&user)?;
```

## 85: What is Cow, and when is it useful?

`Cow<'a, T>` is a clone on write smart pointer. It holds either a borrowed value or an owned one. A function can return the input unchanged when no work is needed and allocate only when it has to change something.

```rust
use std::borrow::Cow;

fn normalize(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', "_"))
    } else {
        Cow::Borrowed(input)
    }
}
```

## 86: How do enumerate and zip help when you loop over collections?

`enumerate` pairs each item with its index. `zip` walks two iterators side by side and stops at the shorter one. Both avoid manual index counters and reduce off by one bugs.

```rust
let names = ["ana", "ben"];
let ages = [31, 27];

for (i, name) in names.iter().enumerate() {
    println!("{i}: {name}");
}
for (name, age) in names.iter().zip(ages.iter()) {
    println!("{name} is {age}");
}
```

## 87: How do you parse a value from a string with FromStr?

Implement `FromStr` for your type, and then call `str::parse::<YourType>()`. The associated `Err` type describes why parsing failed. This keeps the parsing logic in one place and lets the rest of the code use `parse` like any other conversion.

```rust
use std::str::FromStr;

#[derive(Debug)]
struct Rgb(u8, u8, u8);

impl FromStr for Rgb {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let parts: Vec<&str> = s.split(',').collect();
        if parts.len() != 3 {
            return Err(format!("expected 3 parts, got {}", parts.len()));
        }
        let parse = |p: &str| p.trim().parse::<u8>().map_err(|e| e.to_string());
        Ok(Rgb(parse(parts[0])?, parse(parts[1])?, parse(parts[2])?))
    }
}

let color: Rgb = "255, 0, 128".parse().unwrap();
```

## 88: How do you write a function that accepts many string types?

Use `impl AsRef<str>` for read only parameters, so callers can pass `&str`, `String`, or `&String`. Use `impl Into<String>` when the function needs to own the text. These bounds keep the API flexible without forcing callers to allocate.

```rust
fn shout(text: impl AsRef<str>) -> String {
    text.as_ref().to_uppercase()
}

fn set_name(name: impl Into<String>) -> String {
    let owned: String = name.into();
    owned
}
```

## 89: What is let-else, and what are slice patterns?

`let ... else` binds a pattern and runs a diverging block when the pattern does not match, which avoids deep nesting. Slice patterns match arrays and slices by length and contents, using `[first, .., last]` or `[head, rest @ ..]`.

```rust
fn first_number(line: &str) -> Option<i32> {
    let Some(word) = line.split_whitespace().next() else {
        return None;
    };
    word.parse().ok()
}

fn describe(items: &[i32]) -> &'static str {
    match items {
        [] => "empty",
        [_] => "one item",
        [first, .., last] if first == last => "same ends",
        _ => "many items",
    }
}
```

## 90: What is the difference between const and static?

A `const` is inlined at each use and has no fixed memory address. A `static` has one fixed address for the whole program lifetime. Mutable statics require `unsafe` to read or write. For shared mutable state, prefer atomics or a `Mutex` inside a static.

```rust
const MAX_USERS: usize = 100;
static GREETING: &str = "hello";
```

## 91: When do you need a where clause?

Use `where` when bounds are long or refer to several types, so the function signature stays readable. It is the same as writing the bounds inline, but it is easier to scan.

```rust
use std::fmt::Debug;

fn print_pairs<K, V>(pairs: &[(K, V)])
where
    K: Debug,
    V: Debug,
{
    for (k, v) in pairs {
        println!("{k:?} = {v:?}");
    }
}
```

## 92: What is the newtype pattern?

A newtype is a tuple struct with one field, such as `struct UserId(u64);`. It gives a distinct type to a primitive value, so you cannot pass a `ProductId` where a `UserId` is expected. It also lets you implement foreign traits on the wrapper, which works around the orphan rule.

```rust
struct UserId(u64);
struct OrderId(u64);

fn load_user(id: UserId) { /* ... */ }

// load_user(OrderId(5)); // error: mismatched types
```

## 93: How do Default and the builder pattern work together?

`#[derive(Default)]` gives every field its default value, which is useful for configuration structs. The `..Default::default()` syntax fills in the fields you do not set. Builders are a good choice for types with many optional settings and validation.

```rust
#[derive(Debug, Default)]
struct ServerConfig {
    host: String,
    port: u16,
    workers: usize,
}

let config = ServerConfig {
    port: 8080,
    ..Default::default()
};
```

## 94: How do you test async code?

Use `#[tokio::test]` in place of `#[test]`. It starts a runtime for the test function. The default test runtime is single threaded, so use `flavor = "multi_thread"` when you need multiple worker threads. Use `tokio::time::pause` to test timeouts without waiting in real time.

```rust
#[cfg(test)]
mod tests {
    #[tokio::test]
    async fn returns_double() {
        let value = async { 21 }.await;
        assert_eq!(value * 2, 42);
    }
}
```

## 95: How do you test code that depends on a database or an HTTP service?

Put the dependency behind a trait, then pass a real implementation in production and a fake in tests. This is the most common approach in Rust. The `mockall` crate can generate mocks from a trait when you want to assert on calls. Keep the trait small, so fakes stay simple.

```rust
trait UserRepo {
    fn find_name(&self, id: u64) -> Option<String>;
}

struct FakeRepo;

impl UserRepo for FakeRepo {
    fn find_name(&self, id: u64) -> Option<String> {
        if id == 1 { Some("Ada".into()) } else { None }
    }
}
```

## 96: What are documentation tests?

Code blocks inside `///` doc comments are compiled and run by `cargo test`. This keeps examples in the docs from going stale. Mark a block with `no_run` if it should compile but not execute, or `ignore` to skip it.

````rust
/// Adds two numbers.
///
/// ```
/// assert_eq!(my_crate::add(2, 3), 5);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
````

## 97: How do you benchmark Rust code?

The built in `#[bench]` attribute needs nightly, so most teams use the `criterion` crate. It runs warm ups, repeats measurements, and reports statistical changes between runs. Use `cargo bench` with a `[[bench]]` entry that sets `harness = false`. For quick checks, `std::time::Instant` works, but it is noisy.

```rust
use std::time::Instant;

let start = Instant::now();
let total: u64 = (0..1_000_000u64).sum();
println!("{total} in {:?}", start.elapsed());
```

## 98: What is the difference between iter, iter_mut, and into_iter?

`iter()` yields shared references, so the collection stays usable. `iter_mut()` yields mutable references, so you can change elements in place. `into_iter()` consumes the collection and yields owned values. A `for` loop over `&vec` uses `iter()`, and a `for` loop over `vec` uses `into_iter()`.

```rust
let mut nums = vec![1, 2, 3];
for n in nums.iter_mut() {
    *n *= 10;
}
let owned: Vec<i32> = nums.into_iter().collect();
```

## 99: How does Rust handle integer overflow?

In debug builds, arithmetic overflow panics. In release builds, it wraps around by default. For explicit control, use `checked_add` which returns `None`, `wrapping_add` which wraps, or `saturating_add` which clamps at the limit. Pick one on purpose whenever input can be large or untrusted.

```rust
let x: u8 = 250;
assert_eq!(x.checked_add(10), None);
assert_eq!(x.wrapping_add(10), 4);
assert_eq!(x.saturating_add(10), 255);
```

## 100: How do you turn bytes into text, and what does from_utf8_lossy do?

`String::from_utf8` returns an error when the bytes are not valid UTF-8. `String::from_utf8_lossy` replaces invalid sequences with the replacement character, and it returns a `Cow<str>` so valid input costs no copy. Use the lossy version for logs and display, and the strict version when bad input must be rejected.

```rust
let bytes = b"hi \xFF there";
let text = String::from_utf8_lossy(bytes);
println!("{text}"); // hi � there
```

# Advanced Questions (101-150)

## 101: How does the borrow checker decide how long a borrow lasts?

The borrow checker uses non-lexical lifetimes (NLL). A borrow lasts from where it is created until its last use, not until the end of the scope. The Rust 2018 edition introduced this, and it applies to all editions now. The checker works on the control flow graph, so it accepts code that looks like it overlaps but does not, and it still rejects real conflicts across branches and loops.

```rust
let mut v = vec![1, 2, 3];
let first = &v[0];
println!("{first}");
v.push(4); // accepted: the shared borrow ended at the println
```

## 102: What is variance, and why does it matter for lifetimes?

Variance decides when a type with a lifetime can stand in for another. `&'a T` is covariant, so a longer lived reference can be used where a shorter one is expected. `&'a mut T` is covariant in `'a` but invariant in `T`, because writing a shorter lived value through it would break safety. `Cell<T>` and `UnsafeCell<T>` are invariant, which is why `Cell` cannot shorten the lifetimes it holds.

```rust
fn shorten<'a>(x: &'a mut &'static str) -> &'a mut &'a str {
    x // does not compile: &mut T is invariant in T
}
```

## 103: What is Pin, and why do async futures need it?

An `async` block can hold references to its own local variables across an `.await`. Moving such a future would leave those references pointing at the old location. `Pin<P>` is a wrapper that promises the pointed to value will not move again. The runtime pins futures before polling them, and you can use `Box::pin` or the `tokio::pin!` macro to pin one yourself.

```rust
use std::pin::Pin;

let fut = Box::pin(async { 1 + 1 });
let pinned: Pin<&mut _> = fut.as_mut();
```

## 104: What is Unpin, and when does it matter?

`Unpin` is an auto trait meaning a type can be moved even while pinned. Most types are `Unpin`, including all integers and `String`. Types that contain self references, such as many compiler generated futures, are `!Unpin`. For `Unpin` types, `Pin::get_mut` gives back a normal `&mut T`, so pinning costs nothing.

## 105: How does an async function become a state machine?

The compiler turns each `async fn` into an anonymous type that implements `Future`. Each `.await` point becomes a state, and the variables that live across that point are stored inside the state. The future is only as large as the largest state, so a big local array held across an `.await` makes the whole future large. Use `Box::pin` for large or recursive futures.

## 106: Why does tokio::spawn require Send, and how do you spawn a future that is not Send?

A spawned task can move between worker threads at any `.await`, so the future and everything it holds across an await must be `Send`. An `Rc` or a `std::sync::MutexGuard` held across an await breaks that rule. The fix is to drop non shared values before awaiting, or to use `tokio::task::LocalSet` with `spawn_local`, which keeps the task on one thread.

```rust
let local = tokio::task::LocalSet::new();
local
    .run_until(async {
        let rc = std::rc::Rc::new(5);
        tokio::task::spawn_local(async move { println!("{rc}") })
            .await
            .unwrap();
    })
    .await;
```

## 107: How does Tokio's multi-thread scheduler distribute work?

The multi-thread runtime runs one worker per CPU core by default. Each worker has a local run queue, and tasks spawned from a worker go there first. Idle workers steal tasks from other workers' queues, and tasks spawned from outside the runtime go to a shared global queue. Tasks yield back to the scheduler at each pending `.await`, and Tokio budgets each task's work per poll so one busy task cannot starve the others.

## 108: Why is blocking code inside an async task a problem, and what do you do instead?

A blocking call, such as `std::fs::read` or a long CPU loop, stops the worker thread, so every other task on that worker waits. Use `tokio::fs` or `tokio::task::spawn_blocking` to run blocking work on a separate thread pool. For CPU parallelism, a crate such as `rayon` is usually a better fit, and you can bridge it to async code with a oneshot channel.

```rust
let contents = tokio::task::spawn_blocking(|| std::fs::read_to_string("data.txt"))
    .await
    .expect("blocking task panicked")?;
```

## 109: What is cancellation safety?

Dropping a future cancels it at its current `.await` point, and any state it held is lost. A future is cancellation safe if dropping it at any await does not lose data or break invariants. `mpsc::Receiver::recv` is cancellation safe, because a message stays in the channel until it is returned. `AsyncReadExt::read_exact` is not, because bytes already read into the buffer can be lost when the future is dropped mid read.

## 110: How does tokio::select! work?

`select!` polls several futures at once and runs the branch of the first one that completes. The other futures are dropped, so the code in those branches must be cancellation safe. Use `biased;` when you want branches checked in order, which is useful for giving shutdown signals priority.

```rust
use tokio::sync::mpsc;
use tokio::time::{sleep, Duration};

async fn worker(mut rx: mpsc::Receiver<String>) {
    loop {
        tokio::select! {
            biased;
            _ = sleep(Duration::from_secs(30)) => println!("idle"),
            Some(msg) = rx.recv() => println!("got {msg}"),
            else => break,
        }
    }
}
```

## 111: How do async functions in traits work?

Since Rust 1.75, traits can contain `async fn` directly. The trait method returns an opaque future, so the trait is not `dyn` compatible. A public trait that needs `Send` futures can use the `trait_variant` crate to generate a `Send` variant. For `dyn` dispatch, return `Pin<Box<dyn Future<Output = T> + Send + '_>>` by hand or use a crate such as `async-trait`.

```rust
trait Store {
    async fn get(&self, key: &str) -> Option<String>;
}
```

## 112: What are async closures, and what are the AsyncFn traits?

Rust 1.85 stabilized async closures written as `async || { ... }`. They come with the `AsyncFn`, `AsyncFnMut`, and `AsyncFnOnce` traits, which are in the prelude for the 2024 edition. Before this, people wrote a closure that returned a future, which could not borrow from its own captures in the same way.

```rust
async fn call_twice<F>(f: F) -> u32
where
    F: AsyncFn(u32) -> u32,
{
    let a = f(1).await;
    f(a).await
}

let total = call_twice(async |x| x * 10).await; // 1 -> 10 -> 100
```

## 113: How does the Axum Router and handler model work?

In Axum, a handler is an async function. Its arguments are extractors that implement `FromRequestParts` or `FromRequest`, and its return value implements `IntoResponse`. The `Router` maps paths and methods to handlers. It is also a `tower::Service`, so it composes with middleware and works with Hyper.

```rust
use axum::{routing::get, Router};

async fn health() -> &'static str {
    "ok"
}

let app = Router::new().route("/health", get(health));
```

## 114: How do extractors work, and why does the body extractor have to come last?

Extractors pull typed data from the request, such as `Path`, `Query`, `State`, and `Json`. Parts extractors only read headers and the URI, so they can run in any order. The body is a stream that can be read only once, so a body extractor such as `Json` or `String` must be the last argument.

```rust
use axum::{extract::Path, Json};

async fn update(
    Path(id): Path<u64>,
    Json(body): Json<UpdateUser>,
) -> Json<UpdateUser> {
    // Path comes first, and the body extractor comes last
    Json(body)
}
```

## 115: How do you share state in Axum?

Create the state once, wrap shared resources such as a connection pool in cheap clone types, and attach it with `with_state`. Handlers read it through the `State` extractor. The state type must implement `Clone`, so store `Arc` pointers inside it instead of large values.

```rust
use axum::{extract::State, routing::get, Router};
use std::sync::Arc;

#[derive(Clone)]
struct AppState {
    greeting: Arc<String>,
}

async fn hello(State(state): State<AppState>) -> String {
    state.greeting.to_string()
}

let state = AppState { greeting: Arc::new("hi".into()) };
let app = Router::new().route("/", get(hello)).with_state(state);
```

## 116: How do you write middleware in Axum?

For simple cases, `axum::middleware::from_fn` takes an async function that receives the request and a `Next` value. For reusable layers, use `tower` layers. Layers added with `.layer` wrap the routes above them, so the last layer added is the outermost one and runs first on each request.

```rust
use axum::{extract::Request, middleware::{self, Next}, response::Response, Router, routing::get};

async fn log_request(req: Request, next: Next) -> Response {
    println!("{} {}", req.method(), req.uri());
    next.run(req).await
}

let app = Router::new()
    .route("/", get(|| async { "ok" }))
    .layer(middleware::from_fn(log_request));
```

## 117: How do you turn application errors into HTTP responses?

Define an error enum and implement `IntoResponse` for it. Each variant maps to a status code and a body. Handlers can then return `Result<T, AppError>` and use `?` on fallible calls. Keep internal details out of responses for server errors and log them instead.

```rust
use axum::{http::StatusCode, response::{IntoResponse, Response}};

pub enum AppError {
    NotFound,
    Internal(String),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        match self {
            AppError::NotFound => (StatusCode::NOT_FOUND, "not found").into_response(),
            AppError::Internal(err) => {
                eprintln!("internal error: {err}");
                (StatusCode::INTERNAL_SERVER_ERROR, "server error").into_response()
            }
        }
    }
}
```

## 118: How do you add graceful shutdown to an Axum server?

Pass a future to `with_graceful_shutdown`. When it completes, the server stops accepting connections and finishes in-flight requests. Listen for Ctrl+C with `tokio::signal::ctrl_c`, and on Unix also listen for SIGTERM, which container runtimes send.

```rust
use tokio::net::TcpListener;

async fn shutdown_signal() {
    tokio::signal::ctrl_c().await.expect("failed to listen for Ctrl+C");
}

#[tokio::main]
async fn main() {
    let app = axum::Router::new().route("/", axum::routing::get(|| async { "ok" }));
    let listener = TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app)
        .with_graceful_shutdown(shutdown_signal())
        .await
        .unwrap();
}
```

## 119: What is tower::Service, and why does Rust web code build on it?

`tower::Service` is a trait with `poll_ready` and `call`. A service takes a request and returns a future of a response. Middleware is a service that wraps another service, and `Layer` builds that wrapper. Axum, Hyper, and Tonic all use the same trait, so a timeout or rate limit written once works in all of them.

## 120: How do you talk to PostgreSQL from Rust with sqlx?

Create a `PgPool`, then run queries with `sqlx::query_as` to map rows to a struct that derives `FromRow`. The `query!` and `query_as!` macros check SQL against a live database at compile time. In CI, use the offline data that `cargo sqlx prepare` saves, so builds do not need a database.

```rust
use sqlx::{postgres::PgPoolOptions, FromRow};

#[derive(FromRow)]
struct User {
    id: i64,
    name: String,
}

let pool = PgPoolOptions::new()
    .max_connections(10)
    .connect(&std::env::var("DATABASE_URL").expect("DATABASE_URL is not set"))
    .await?;

let users = sqlx::query_as::<_, User>("SELECT id, name FROM users")
    .fetch_all(&pool)
    .await?;
```

## 121: What does unsafe allow you to do?

The `unsafe` keyword unlocks five operations: dereferencing a raw pointer, calling an `unsafe` function, accessing or modifying a `static mut`, implementing an `unsafe` trait, and reading a field of a union. It does not turn off the borrow checker or other checks. The programmer must uphold the rules the compiler cannot see, and the unsafe block should explain why they hold.

## 122: What changed for unsafe functions in the 2024 edition?

The body of an `unsafe fn` used to be one big unsafe context. In the 2024 edition, the `unsafe_op_in_unsafe_fn` lint warns by default, so each unsafe operation needs its own `unsafe` block. This makes it clear which lines carry the safety burden.

```rust
/// # Safety
/// `ptr` must be valid for reads of one `i32`.
pub unsafe fn read_value(ptr: *const i32) -> i32 {
    // An explicit block is required in the 2024 edition
    unsafe { *ptr }
}
```

## 123: What is undefined behavior in Rust, and what are common causes?

Undefined behavior (UB) means the program has no defined meaning, so the compiler may assume it never happens and produce anything. Common causes are creating two live `&mut` references to the same value, data races, reading uninitialized memory, dereferencing dangling or misaligned pointers, and creating invalid values, such as a `bool` holding the byte 2. Safe Rust cannot cause UB, so every case traces back to an unsafe block.

## 124: What is Miri, and how do you use it?

Miri is an interpreter for Rust's Mid level IR that detects many kinds of undefined behavior at runtime, such as out of bounds access, use after free, and some aliasing violations. It is slow, so run it on unit tests and small modules rather than whole programs. It needs the nightly toolchain.

```bash
rustup component add --toolchain nightly miri
cargo +nightly miri test
```

## 125: How do you call C code from Rust?

Declare the C functions in an `unsafe extern "C"` block, since the 2024 edition requires it. Items can be marked `safe` if they are known to be safe to call. Use the types in `std::ffi`, such as `c_int` and `CString`, and `#[repr(C)]` on shared structs. Functions exported to C need `#[unsafe(no_mangle)]` in the 2024 edition.

```rust
use std::ffi::c_int;

unsafe extern "C" {
    pub safe fn abs(x: c_int) -> c_int;
}

fn main() {
    println!("{}", abs(-7)); // 7
}
```

## 126: What is a niche optimization, and why does Option<&T> take no extra space?

A niche is a bit pattern the type can never hold, which an enum can use to store its discriminant. References can never be null, so `None` for `Option<&T>` is represented as the null pointer. The same applies to `Box<T>`, `NonNull<T>`, and the `NonZero` integer types. You can confirm it with `std::mem::size_of::<Option<&u8>>() == std::mem::size_of::<&u8>()`, which is `true`.

## 127: What does #[repr(C)] change, and when do you need it?

By default, `repr(Rust)` lets the compiler reorder struct fields to reduce padding, and it does not promise a layout. `#[repr(C)]` lays fields out in declaration order using C rules, which is required for FFI and for some memory mapped formats. `#[repr(transparent)]` guarantees a single field newtype has the same layout as that field.

## 128: How do you reduce heap allocations in hot code?

Reserve capacity up front with `Vec::with_capacity` or `String::with_capacity`. Reuse buffers by calling `clear()` and refilling them instead of allocating new ones inside a loop. Borrow with `&str` and slices instead of cloning. For small, usually short collections, crates such as `smallvec` keep items on the stack until they grow. Measure first with a profiler, because allocation is often not the bottleneck.

```rust
let mut buf = String::with_capacity(256);
for line in lines {
    buf.clear();
    buf.push_str(line);
    process(&buf);
}
```

## 129: How does monomorphization affect compile time and binary size?

Each generic function is compiled once per concrete type it is used with. A heavily generic library can produce many copies, which slows builds and grows the binary. A common fix is to keep the generic part thin and move the heavy logic into a non generic inner function that takes `&str`, `&[T]`, or `dyn Trait`. The standard library uses this pattern to share code between types.

## 130: What does "zero cost abstraction" mean in Rust?

It means high level features, such as iterators, closures, and generics, compile to the same machine code you would write by hand. Iterator chains usually become a single loop, and the optimizer can remove bounds checks it can prove unnecessary. You should still check the result, because not every abstraction is free, for example `dyn Trait` calls and boxed futures add indirection.

## 131: How do you profile a Rust program?

Use `cargo flamegraph` to record a CPU profile and render it as a flame graph, or use `perf` directly on Linux. Enable debug symbols in the release profile so stack traces show function names. For allocation profiling, use the `dhat` crate or a heap profiler. Benchmark specific functions with `criterion` so you can compare changes.

```toml
[profile.release]
debug = "line-tables-only"
```

## 132: How do you speed up Rust build times?

Use `cargo build --timings` to see which crates take longest. Keep dependencies lean and enable only the features you need. Use a faster linker such as `mold` or `lld`, and cache compiled artifacts with `sccache` in CI. Splitting a project into a workspace of smaller crates also helps, because unchanged crates are not rebuilt.

## 133: What release profile settings improve performance, and what do they cost?

`lto = "fat"` or `"thin"` lets the linker optimize across crate boundaries. `codegen-units = 1` gives the optimizer more context, at the cost of slower builds. `panic = "abort"` shrinks the binary and removes unwinding support, so `catch_unwind` no longer works. Each setting trades build time or flexibility for runtime speed, so measure the effect on your real workload.

## 134: Why is the default HashMap hasher slow, and what can you use instead?

The default hasher is SipHash, which resists hash flooding attacks but costs some speed on short keys. For trusted, internal keys you can switch to a faster hasher by passing a `BuildHasher` as the third generic parameter. Crates such as `rustc-hash` (which provides `FxHashMap`) and `ahash` are common choices. Do not switch hashers for untrusted input, because attackers can then force collisions.

```rust
use std::collections::HashMap;
use std::hash::BuildHasherDefault;
use std::collections::hash_map::DefaultHasher;

// Replace DefaultHasher with a faster hasher type from a crate for trusted keys
type FastMap<K, V> = HashMap<K, V, BuildHasherDefault<DefaultHasher>>;
```

## 135: How do you call Rust from Node.js through WebAssembly?

Compile the crate to WebAssembly with `wasm-bindgen`, and mark the functions you want to export with `#[wasm_bindgen]`. Build with `wasm-pack build --target nodejs`, which generates a JavaScript wrapper and a `.wasm` file. Your Rust crate needs `crate-type = ["cdylib"]` in `Cargo.toml`.

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn checksum(input: &str) -> u32 {
    input.bytes().fold(0u32, |acc, b| acc.wrapping_add(b as u32))
}
```

```js
// Node.js, after running: wasm-pack build --target nodejs
const { checksum } = require("./pkg/my_lib.js");
console.log(checksum("hello"));
```

## 136: What is the difference between wasm32-wasip1 and wasm32-unknown-unknown?

`wasm32-unknown-unknown` has no operating system interface, so it is the target for browsers and Node.js when you use `wasm-bindgen` for the JavaScript glue. `wasm32-wasip1` targets WASI, a standard system interface for files, clocks, and environment variables, so the module can run in WASI runtimes such as Wasmtime. The `wasip1` name is current as of Rust 1.78.

## 137: How does data move between JavaScript and WebAssembly?

WebAssembly has no direct access to JavaScript objects. Strings and most structured values are copied across the boundary, and `wasm-bindgen` generates the conversion code. For large binary data, you can share the module's linear memory and read it through a typed array view, which avoids copies. Crossing the boundary often costs more than the computation, so batch calls.

## 138: How do you write a Node.js native addon in Rust?

The `napi-rs` project provides the `napi` and `napi-derive` crates. Annotate functions with `#[napi]`, build the crate as a `cdylib`, and let the napi CLI generate the loader. Node loads the result as a native module, and the JavaScript side calls it like any other module. The addon runs in the Node process without an extra WebAssembly layer.

```rust
use napi_derive::napi;

#[napi]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

## 139: When would you pick WebAssembly, a native addon, or a Node.js worker thread?

A native addon gives the fastest calls into Rust and can use threads freely, but it needs a build for each platform. WebAssembly is portable and sandboxed, and it runs in browsers too, though data copies and a slower runtime add cost. A worker thread keeps everything in JavaScript and is the simplest option when the work is light or the code is already JavaScript. Choose by platform needs, data size, and how often you cross the boundary.

## 140: What happens when a panic reaches an extern "C" function?

Since Rust 1.81, a panic that tries to unwind out of an `extern "C"` function aborts the process. This prevents undefined behavior, because C code does not understand Rust unwinding. If you need unwinding across the boundary, declare the function as `extern "C-unwind"`, or catch the panic with `std::panic::catch_unwind` and convert it to an error code.

## 141: How would you design a retry with exponential backoff?

Retry only errors that can succeed later, such as timeouts or 503 responses, and cap both the number of attempts and the delay. Double the delay after each failure, add random jitter so many clients do not retry at once, and stop early when the caller cancels. The sketch below doubles the wait and caps it at five seconds. Jitter is left out for brevity, and a real version would add it.

```rust
use std::future::Future;
use std::time::Duration;

async fn retry<T, E, F, Fut>(mut op: F, max_attempts: u32) -> Result<T, E>
where
    F: FnMut() -> Fut,
    Fut: Future<Output = Result<T, E>>,
{
    let mut delay = Duration::from_millis(100);
    let mut attempt = 1;
    loop {
        match op().await {
            Ok(value) => return Ok(value),
            Err(err) if attempt >= max_attempts => return Err(err),
            Err(_) => {
                tokio::time::sleep(delay).await;
                delay = (delay * 2).min(Duration::from_secs(5));
                attempt += 1;
            }
        }
    }
}
```

## 142: How do you build a bounded work queue with backpressure?

A bounded `tokio::sync::mpsc` channel is the usual answer. When the buffer is full, `send().await` waits until a worker frees a slot, which slows the producer instead of letting memory grow. If you would rather drop work than wait, use `try_send` and return an error to the caller.

```rust
use tokio::sync::mpsc;

let (tx, mut rx) = mpsc::channel::<String>(100);

tokio::spawn(async move {
    while let Some(job) = rx.recv().await {
        println!("processing {job}");
    }
});

tx.send("resize image".to_string()).await.unwrap(); // waits while 100 jobs are queued
```

## 143: How do you stream a large file in an Axum response without loading it into memory?

Open the file with `tokio::fs::File`, wrap it in `tokio_util::io::ReaderStream`, and pass the stream to `Body::from_stream`. The server sends chunks as they are read, so memory use stays flat. Set the content type and any length headers explicitly.

```rust
use axum::{body::Body, http::{header, StatusCode}, response::Response};
use tokio_util::io::ReaderStream;

async fn download() -> Result<Response, StatusCode> {
    let file = tokio::fs::File::open("big.csv")
        .await
        .map_err(|_| StatusCode::NOT_FOUND)?;
    let stream = ReaderStream::new(file);

    Response::builder()
        .header(header::CONTENT_TYPE, "text/csv")
        .body(Body::from_stream(stream))
        .map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)
}
```

## 144: A service makes millions of small allocations and is slow. How do you investigate?

Start by measuring. Run a CPU profiler such as `cargo flamegraph` to see whether time goes to `malloc`, `free`, or cloning. Use a heap profiler such as `dhat` to find where allocations come from. Then fix the hot spots first: remove clones in loops, reuse buffers, pass slices, and pre allocate collections. Confirm each change with a benchmark, because a change that looks cheaper can make no difference.

## 145: When do you use Arc with RwLock, and when do you use an actor?

`Arc<RwLock<T>>` works well for read heavy shared state, such as a configuration or cache, because many tasks can read at once. An actor is a single task that owns the state and receives commands over an `mpsc` channel. The actor pattern avoids lock contention and makes state changes sequential, which suits long running logic with many writes. The trade-off is extra plumbing for request and response.

```rust
use tokio::sync::{mpsc, oneshot};

enum Command {
    Get { reply: oneshot::Sender<u64> },
    Increment,
}

async fn counter_actor(mut rx: mpsc::Receiver<Command>) {
    let mut count = 0u64;
    while let Some(cmd) = rx.recv().await {
        match cmd {
            Command::Get { reply } => {
                let _ = reply.send(count);
            }
            Command::Increment => count += 1,
        }
    }
}
```

## 146: How do you design a public crate API that can change safely over time?

Keep the public surface small, and hide helpers in private modules. Mark enums and structs that may gain fields or variants with `#[non_exhaustive]`, so adding them is not a breaking change. Seal traits that users should not implement by requiring a private supertrait. Avoid exposing types from dependencies in your public API, because a major version bump in that dependency then breaks your users.

```rust
#[non_exhaustive]
pub enum Error {
    Timeout,
    Closed,
}

mod private {
    pub trait Sealed {}
}

pub trait Codec: private::Sealed {
    fn encode(&self) -> Vec<u8>;
}
```

## 147: How do you catch accidental breaking changes before a release?

Run `cargo-semver-checks` in CI. It compares your new release with the last published version and reports changes that break compatibility, such as a removed public function or a new required trait method. It catches many mistakes that code review tends to miss. Use it together with a changelog and a clear policy for what counts as a breaking change.

## 148: What is a minimum supported Rust version (MSRV), and how do you declare one?

The MSRV is the oldest compiler a crate promises to support. Declare it with the `rust-version` field in `Cargo.toml`, which lets Cargo refuse to build with an older toolchain and gives a clear error message. With edition 2024, Cargo's resolver v3 is MSRV aware, so it picks dependency versions that support your declared version. Test the MSRV in CI with a pinned toolchain.

```toml
[package]
name = "my-crate"
edition = "2024"
rust-version = "1.85"
```

## 149: How do you structure error handling across layers in a web service?

Keep domain errors in the core layer as typed enums, usually with `thiserror`. Convert them to HTTP responses only at the edge, in one `IntoResponse` implementation, so database and HTTP details do not leak into the domain. Add context to errors as they move up the stack, for example with `anyhow::Context`, and log the full chain once at the boundary.

```rust
use anyhow::Context;

async fn load_profile(id: u64) -> anyhow::Result<String> {
    let raw = tokio::fs::read_to_string(format!("profiles/{id}.json"))
        .await
        .with_context(|| format!("loading profile {id}"))?;
    Ok(raw)
}
```

## 150: A Tokio server panics while handling a request. How do you keep it running and find the cause?

A panic inside a spawned task unwinds only that task, so the runtime and the rest of the server keep running. If you join the task, the panic appears as a `JoinError`. In an Axum service, add `tower_http::catch_panic::CatchPanicLayer` so a panic becomes a 500 response instead of a dropped connection. Set `RUST_BACKTRACE=1` or capture a backtrace in a panic hook, log it with `tracing`, and add a test that reproduces the input.

```rust
use axum::{routing::get, Router};
use tower_http::catch_panic::CatchPanicLayer;

let app = Router::new()
    .route("/", get(|| async { "ok" }))
    .layer(CatchPanicLayer::new());
```
