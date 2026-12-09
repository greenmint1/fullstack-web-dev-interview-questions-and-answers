# Go Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Go: 50 easy, 50 moderate and 50 advanced. The answers target Go 1.27, the latest stable release as of December 2026 (go1.27.5), and they call out where Go 1.26 or older releases behave differently. Code examples use the standard library and avoid third-party packages unless the question is about one.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Go?](#1-what-is-go)
- [2: Who created Go and when was it released?](#2-who-created-go-and-when-was-it-released)
- [3: How do you run and build a Go program?](#3-how-do-you-run-and-build-a-go-program)
- [4: What does a minimal Go program look like?](#4-what-does-a-minimal-go-program-look-like)
- [5: What is a Go module?](#5-what-is-a-go-module)
- [6: What is a package in Go and how does visibility work?](#6-what-is-a-package-in-go-and-how-does-visibility-work)
- [7: What is the difference between var and the short declaration operator?](#7-what-is-the-difference-between-var-and-the-short-declaration-operator)
- [8: What are zero values in Go?](#8-what-are-zero-values-in-go)
- [9: What are the basic types in Go?](#9-what-are-the-basic-types-in-go)
- [10: How do constants and iota work?](#10-how-do-constants-and-iota-work)
- [11: What is the difference between an array and a slice?](#11-what-is-the-difference-between-an-array-and-a-slice)
- [12: How does append work on a slice?](#12-how-does-append-work-on-a-slice)
- [13: How do maps work in Go, and what happens when you write to a nil map?](#13-how-do-maps-work-in-go-and-what-happens-when-you-write-to-a-nil-map)
- [14: Which loop forms does Go have?](#14-which-loop-forms-does-go-have)
- [15: Can an if statement have a short statement before the condition?](#15-can-an-if-statement-have-a-short-statement-before-the-condition)
- [16: Does a switch statement fall through to the next case?](#16-does-a-switch-statement-fall-through-to-the-next-case)
- [17: What does defer do?](#17-what-does-defer-do)
- [18: How do functions return multiple values?](#18-how-do-functions-return-multiple-values)
- [19: What is the error type and how should you handle errors?](#19-what-is-the-error-type-and-how-should-you-handle-errors)
- [20: What are panic and recover?](#20-what-are-panic-and-recover)
- [21: How do you define methods on a struct?](#21-how-do-you-define-methods-on-a-struct)
- [22: How do interfaces work in Go?](#22-how-do-interfaces-work-in-go)
- [23: What is the any type?](#23-what-is-the-any-type)
- [24: What is a type assertion and a type switch?](#24-what-is-a-type-assertion-and-a-type-switch)
- [25: Does Go have pointers, and can you do pointer arithmetic?](#25-does-go-have-pointers-and-can-you-do-pointer-arithmetic)
- [26: What is a goroutine?](#26-what-is-a-goroutine)
- [27: What are channels, and what is the difference between buffered and unbuffered ones?](#27-what-are-channels-and-what-is-the-difference-between-buffered-and-unbuffered-ones)
- [28: What does the select statement do?](#28-what-does-the-select-statement-do)
- [29: How do you close a channel and what happens after?](#29-how-do-you-close-a-channel-and-what-happens-after)
- [30: How do you loop over a channel?](#30-how-do-you-loop-over-a-channel)
- [31: What is sync.WaitGroup used for?](#31-what-is-syncwaitgroup-used-for)
- [32: What is sync.Mutex used for?](#32-what-is-syncmutex-used-for)
- [33: What is the init function?](#33-what-is-the-init-function)
- [34: Which built in tools help you keep code clean?](#34-which-built-in-tools-help-you-keep-code-clean)
- [35: How do you write a test in Go?](#35-how-do-you-write-a-test-in-go)
- [36: What is a table driven test?](#36-what-is-a-table-driven-test)
- [37: Are Go strings the same as characters?](#37-are-go-strings-the-same-as-characters)
- [38: What is the blank identifier?](#38-what-is-the-blank-identifier)
- [39: What is a closure?](#39-what-is-a-closure)
- [40: What is a variadic function?](#40-what-is-a-variadic-function)
- [41: Which fmt verbs are used most often?](#41-which-fmt-verbs-are-used-most-often)
- [42: What is struct embedding?](#42-what-is-struct-embedding)
- [43: How do you read environment variables and command line arguments?](#43-how-do-you-read-environment-variables-and-command-line-arguments)
- [44: How does garbage collection work in Go?](#44-how-does-garbage-collection-work-in-go)
- [45: What is the difference between go get and go install?](#45-what-is-the-difference-between-go-get-and-go-install)
- [46: What is variable shadowing?](#46-what-is-variable-shadowing)
- [47: What is the difference between new and make?](#47-what-is-the-difference-between-new-and-make)
- [48: How do you read a whole file in Go?](#48-how-do-you-read-a-whole-file-in-go)
- [49: What does "share memory by communicating" mean?](#49-what-does-share-memory-by-communicating-mean)
- [50: How is a goroutine different from an operating system thread?](#50-how-is-a-goroutine-different-from-an-operating-system-thread)

### Moderate Questions (51-100)

- [51: What is context.Context and why do Go services use it?](#51-what-is-contextcontext-and-why-do-go-services-use-it)
- [52: How do you write a basic HTTP server with net/http?](#52-how-do-you-write-a-basic-http-server-with-nethttp)
- [53: How does routing with method and wildcard patterns work in net/http?](#53-how-does-routing-with-method-and-wildcard-patterns-work-in-nethttp)
- [54: Why should you set timeouts on http.Client and http.Server?](#54-why-should-you-set-timeouts-on-httpclient-and-httpserver)
- [55: How does encoding/json turn structs into JSON?](#55-how-does-encodingjson-turn-structs-into-json)
- [56: How do you decode a JSON request body safely in a handler?](#56-how-do-you-decode-a-json-request-body-safely-in-a-handler)
- [57: How do you write structured logs with log/slog?](#57-how-do-you-write-structured-logs-with-logslog)
- [58: How do you shut down an HTTP server gracefully?](#58-how-do-you-shut-down-an-http-server-gracefully)
- [59: What are generics in Go and how do you write a generic function?](#59-what-are-generics-in-go-and-how-do-you-write-a-generic-function)
- [60: What do cmp.Ordered, slices, and maps give you?](#60-what-do-cmpordered-slices-and-maps-give-you)
- [61: What are iterators and range over func?](#61-what-are-iterators-and-range-over-func)
- [62: How does range over an integer work?](#62-how-does-range-over-an-integer-work)
- [63: What changed for loop variables in Go 1.22?](#63-what-changed-for-loop-variables-in-go-122)
- [64: How do errors.Is and errors.As work with wrapped errors?](#64-how-do-errorsis-and-errorsas-work-with-wrapped-errors)
- [65: What does errors.Join do?](#65-what-does-errorsjoin-do)
- [66: How do you create a custom error type?](#66-how-do-you-create-a-custom-error-type)
- [67: What are sentinel errors and are they still a good idea?](#67-what-are-sentinel-errors-and-are-they-still-a-good-idea)
- [68: How do subtests with t.Run help?](#68-how-do-subtests-with-trun-help)
- [69: What are t.Context, t.Cleanup and t.TempDir?](#69-what-are-tcontext-tcleanup-and-ttempdir)
- [70: How do you write a benchmark with b.Loop?](#70-how-do-you-write-a-benchmark-with-bloop)
- [71: What is fuzz testing in Go?](#71-what-is-fuzz-testing-in-go)
- [72: What does the race detector do and how do you use it?](#72-what-does-the-race-detector-do-and-how-do-you-use-it)
- [73: How do go.mod and go.sum work together?](#73-how-do-gomod-and-gosum-work-together)
- [74: What is a Go workspace (go.work)?](#74-what-is-a-go-workspace-gowork)
- [75: What is the tool directive in go.mod?](#75-what-is-the-tool-directive-in-gomod)
- [76: What is the difference between a Go module and a Go package?](#76-what-is-the-difference-between-a-go-module-and-a-go-package)
- [77: How do build constraints work?](#77-how-do-build-constraints-work)
- [78: What does go:embed do?](#78-what-does-goembed-do)
- [79: When should you use sync.RWMutex instead of sync.Mutex?](#79-when-should-you-use-syncrwmutex-instead-of-syncmutex)
- [80: What are sync.Once, OnceFunc and OnceValue?](#80-what-are-synconce-oncefunc-and-oncevalue)
- [81: When should you use sync.Map?](#81-when-should-you-use-syncmap)
- [82: What do the sync/atomic typed values do?](#82-what-do-the-syncatomic-typed-values-do)
- [83: How do you build a worker pool?](#83-how-do-you-build-a-worker-pool)
- [84: What is a pipeline in Go concurrency?](#84-what-is-a-pipeline-in-go-concurrency)
- [85: What is fan out and fan in?](#85-what-is-fan-out-and-fan-in)
- [86: How should a goroutine stop when its work is cancelled?](#86-how-should-a-goroutine-stop-when-its-work-is-cancelled)
- [87: What is errgroup and when do you use it?](#87-what-is-errgroup-and-when-do-you-use-it)
- [88: What causes the "all goroutines are asleep - deadlock!" error?](#88-what-causes-the-all-goroutines-are-asleep---deadlock-error)
- [89: What is a goroutine leak?](#89-what-is-a-goroutine-leak)
- [90: How does promotion of methods work with embedded types and pointers?](#90-how-does-promotion-of-methods-work-with-embedded-types-and-pointers)
- [91: What is the functional options pattern?](#91-what-is-the-functional-options-pattern)
- [92: What does "accept interfaces, return structs" mean?](#92-what-does-accept-interfaces-return-structs-mean)
- [93: How do you use database/sql safely?](#93-how-do-you-use-databasesql-safely)
- [94: Should you store values in context.Context?](#94-should-you-store-values-in-contextcontext)
- [95: How do you write HTTP middleware in net/http?](#95-how-do-you-write-http-middleware-in-nethttp)
- [96: How do you limit the size of an incoming request body?](#96-how-do-you-limit-the-size-of-an-incoming-request-body)
- [97: Which timeouts on http.Server protect against slow clients?](#97-which-timeouts-on-httpserver-protect-against-slow-clients)
- [98: How do you profile a running Go service?](#98-how-do-you-profile-a-running-go-service)
- [99: Why is strings.Builder better than repeated string concatenation?](#99-why-is-stringsbuilder-better-than-repeated-string-concatenation)
- [100: How do you read a file line by line with bufio.Scanner?](#100-how-do-you-read-a-file-line-by-line-with-bufioscanner)

### Advanced Questions (101-150)

- [101: How does the Go scheduler run goroutines?](#101-how-does-the-go-scheduler-run-goroutines)
- [102: How do goroutine stacks grow?](#102-how-do-goroutine-stacks-grow)
- [103: What is escape analysis and how do you inspect it?](#103-what-is-escape-analysis-and-how-do-you-inspect-it)
- [104: How does the garbage collector work in Go?](#104-how-does-the-garbage-collector-work-in-go)
- [105: How do GOGC and GOMEMLIMIT interact?](#105-how-do-gogc-and-gomemlimit-interact)
- [106: How does Go decide between heap and stack allocation, and what are size classes?](#106-how-does-go-decide-between-heap-and-stack-allocation-and-what-are-size-classes)
- [107: What is the internal layout of an interface value?](#107-what-is-the-internal-layout-of-an-interface-value)
- [108: What are the slice aliasing pitfalls?](#108-what-are-the-slice-aliasing-pitfalls)
- [109: How are maps implemented, and are they safe for concurrent use?](#109-how-are-maps-implemented-and-are-they-safe-for-concurrent-use)
- [110: What does a channel look like inside the runtime?](#110-what-does-a-channel-look-like-inside-the-runtime)
- [111: What is the Go memory model and what does happens before mean?](#111-what-is-the-go-memory-model-and-what-does-happens-before-mean)
- [112: What is false sharing and how do you avoid it?](#112-what-is-false-sharing-and-how-do-you-avoid-it)
- [113: How does preemption work in Go?](#113-how-does-preemption-work-in-go)
- [114: How does GOMAXPROCS work in containers?](#114-how-does-gomaxprocs-work-in-containers)
- [115: What is the goroutine leak profile?](#115-what-is-the-goroutine-leak-profile)
- [116: What is the cost of the race detector?](#116-what-is-the-cost-of-the-race-detector)
- [117: What is the cost of cgo?](#117-what-is-the-cost-of-cgo)
- [118: What are the rules for unsafe.Pointer?](#118-what-are-the-rules-for-unsafepointer)
- [119: Why is reflection slow and what should you use instead?](#119-why-is-reflection-slow-and-what-should-you-use-instead)
- [120: How are generics implemented in Go?](#120-how-are-generics-implemented-in-go)
- [121: How do you design an HTTP server for high throughput?](#121-how-do-you-design-an-http-server-for-high-throughput)
- [122: How do you configure TLS for a Go server?](#122-how-do-you-configure-tls-for-a-go-server)
- [123: Why does html/template matter for security?](#123-why-does-htmltemplate-matter-for-security)
- [124: How do you prevent SQL injection in Go?](#124-how-do-you-prevent-sql-injection-in-go)
- [125: What does os.Root do and why was it added?](#125-what-does-osroot-do-and-why-was-it-added)
- [126: Should you use math/rand/v2 or crypto/rand for random values?](#126-should-you-use-mathrandv2-or-cryptorand-for-random-values)
- [127: What do context.AfterFunc and context.WithoutCancel do?](#127-what-do-contextafterfunc-and-contextwithoutcancel-do)
- [128: How do you avoid goroutine and context misuse in a request handler?](#128-how-do-you-avoid-goroutine-and-context-misuse-in-a-request-handler)
- [129: What is structured concurrency in Go?](#129-what-is-structured-concurrency-in-go)
- [130: How do you apply backpressure in a Go pipeline?](#130-how-do-you-apply-backpressure-in-a-go-pipeline)
- [131: How do you rate limit requests in a Go service?](#131-how-do-you-rate-limit-requests-in-a-go-service)
- [132: How would you implement a circuit breaker in Go?](#132-how-would-you-implement-a-circuit-breaker-in-go)
- [133: How do you deploy a Go service with zero downtime?](#133-how-do-you-deploy-a-go-service-with-zero-downtime)
- [134: How do you test time dependent code in Go?](#134-how-do-you-test-time-dependent-code-in-go)
- [135: How do you test HTTP handlers without starting a server?](#135-how-do-you-test-http-handlers-without-starting-a-server)
- [136: How do you mock dependencies in Go tests?](#136-how-do-you-mock-dependencies-in-go-tests)
- [137: How does Go handle major versions of a module?](#137-how-does-go-handle-major-versions-of-a-module)
- [138: How does minimal version selection (MVS) pick dependency versions?](#138-how-does-minimal-version-selection-mvs-pick-dependency-versions)
- [139: How do you secure the supply chain of Go dependencies?](#139-how-do-you-secure-the-supply-chain-of-go-dependencies)
- [140: What is profile guided optimization (PGO) in Go?](#140-what-is-profile-guided-optimization-pgo-in-go)
- [141: How does the compiler inline functions, and when should you stop it?](#141-how-does-the-compiler-inline-functions-and-when-should-you-stop-it)
- [142: What problems come from package level state and init order?](#142-what-problems-come-from-package-level-state-and-init-order)
- [143: When should you use channels and when should you use mutexes?](#143-when-should-you-use-channels-and-when-should-you-use-mutexes)
- [144: How do you design a context aware library API?](#144-how-do-you-design-a-context-aware-library-api)
- [145: A service's memory keeps growing. How do you find the cause?](#145-a-services-memory-keeps-growing-how-do-you-find-the-cause)
- [146: How do you reduce garbage collector pressure in a hot path?](#146-how-do-you-reduce-garbage-collector-pressure-in-a-hot-path)
- [147: How would you approach JSON performance in a high traffic Go service?](#147-how-would-you-approach-json-performance-in-a-high-traffic-go-service)
- [148: How do you handle partial failure when calling several services in parallel?](#148-how-do-you-handle-partial-failure-when-calling-several-services-in-parallel)
- [149: How do you keep a public Go library compatible across releases?](#149-how-do-you-keep-a-public-go-library-compatible-across-releases)
- [150: How would you ship a Go service in a small, secure container?](#150-how-would-you-ship-a-go-service-in-a-small-secure-container)

---

# Easy Questions (1-50)

## 1: What is Go?

Go, often called Golang, is a statically typed, compiled language made at Google. It is designed for simple code, fast builds and easy concurrency. Go compiles to a single native binary, so you can deploy a server by copying one file. The language is used a lot for network services, command line tools and infrastructure software such as Docker and Kubernetes.

## 2: Who created Go and when was it released?

Robert Griesemer, Rob Pike and Ken Thompson started Go at Google in 2007. The first public release came in 2009. Go 1.0 arrived in 2012, and the Go 1 compatibility promise says that code written for Go 1 should keep compiling with later releases.

## 3: How do you run and build a Go program?

Use `go run` to compile and run a program in one step during development. Use `go build` to create a binary in the current folder.

```bash
go run .          # compile and run the package in the current folder
go build -o app   # produce an executable named app
./app
```

## 4: What does a minimal Go program look like?

Every executable program has a `package main` declaration and a `main` function. The `fmt` package is in the standard library and gives you printing functions.

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, world")
}
```

## 5: What is a Go module?

A module is a collection of Go packages that share one version. It is defined by a `go.mod` file at its root, which holds the module path, the Go version and the required dependencies. Run `go mod init example.com/shop` to create one. The module path is also the import prefix for your own packages.

## 6: What is a package in Go and how does visibility work?

A package is a folder of `.go` files that all start with the same `package` name. Names that start with an uppercase letter are exported, so other packages can use them. Names that start with a lowercase letter are visible only inside their own package.

```go
package money

// Total is exported because it starts with a capital letter.
func Total(prices []int) int {
	return sum(prices)
}

// sum is private to the money package.
func sum(prices []int) int {
	t := 0
	for _, p := range prices {
		t += p
	}
	return t
}
```

## 7: What is the difference between var and the short declaration operator?

`var` works both inside and outside functions and can declare a variable without a value. The short declaration `:=` works only inside functions, and it infers the type from the value on the right. It also declares the variable in the same step.

```go
var name string        // zero value is ""
var count = 3          // type inferred as int
age := 30              // short form, only inside a function
```

## 8: What are zero values in Go?

When you declare a variable without giving it a value, Go sets it to the zero value of its type. Numbers become `0`, strings become `""`, booleans become `false`, and pointers, slices, maps, channels, functions and interfaces become `nil`. This means you rarely need an explicit "initialize to empty" step, and a struct is usable right after you declare it.

## 9: What are the basic types in Go?

Go has booleans (`bool`), strings (`string`), signed integers (`int`, `int8`, `int16`, `int32`, `int64`), unsigned integers (`uint`, `uint8`, and so on), floating point numbers (`float32`, `float64`), complex numbers, and the aliases `byte` (for `uint8`) and `rune` (for `int32`). The `int` type has the size of the platform word, so it is 64 bits on 64-bit systems.

## 10: How do constants and iota work?

A `const` value is fixed at compile time. Inside a `const` block, `iota` starts at 0 and increases by one for each line, which makes it handy for enumerations.

```go
type Status int

const (
	Pending Status = iota // 0
	Active                // 1
	Closed                // 2
)
```

## 11: What is the difference between an array and a slice?

An array has a fixed length that is part of its type, so `[3]int` and `[4]int` are different types. A slice is a view on an underlying array and has a length and a capacity. Most Go code uses slices because they can grow and can be passed to functions cheaply.

```go
arr := [3]int{1, 2, 3}  // array, length is fixed
nums := []int{1, 2, 3}  // slice, no length in the type
```

## 12: How does append work on a slice?

`append` adds elements to a slice and returns the new slice. If the slice has spare capacity, the new elements go into the existing array. If it does not, Go allocates a bigger array, copies the data and returns a slice that points to the new array. You must always keep the returned value.

```go
s := make([]int, 0, 2)
s = append(s, 1, 2) // fits in capacity
s = append(s, 3)    // allocates a bigger backing array
```

## 13: How do maps work in Go, and what happens when you write to a nil map?

A map is a hash table with keys and values. Reading a missing key returns the zero value. Use the two value form to tell a missing key from a stored zero value. Writing to a nil map causes a panic, so create the map with `make` or a literal first.

```go
ages := map[string]int{"Ana": 31}

age, ok := ages["Bob"]
if !ok {
	fmt.Println("Bob is not in the map")
}

var broken map[string]int
// broken["x"] = 1 // panic: assignment to entry in nil map
```

## 14: Which loop forms does Go have?

Go has only one loop keyword, `for`. It can act as a classic three part loop, a condition-only loop (like `while`), an infinite loop, or a `range` loop over slices, arrays, maps, strings, channels, integers and iterator functions.

```go
for i := 0; i < 3; i++ {
	fmt.Println(i)
}

for i := range 3 { // Go 1.22+, prints 0, 1, 2
	fmt.Println(i)
}
```

## 15: Can an if statement have a short statement before the condition?

Yes. An `if` can start with a simple statement, which is separated from the condition by a semicolon. Variables declared there only live inside the `if` and its `else` branches. This pattern is common for error checks.

```go
if n, err := strconv.Atoi("42"); err == nil {
	fmt.Println("number", n)
}
```

## 16: Does a switch statement fall through to the next case?

No. Each `case` stops automatically when its body finishes. If you really want the next case to run, add the `fallthrough` keyword, but it is rarely needed. A `switch` with no value works like a chain of `if` statements.

```go
switch hour := time.Now().Hour(); {
case hour < 12:
	fmt.Println("morning")
case hour < 18:
	fmt.Println("afternoon")
default:
	fmt.Println("evening")
}
```

## 17: What does defer do?

`defer` schedules a function call to run when the surrounding function returns. Deferred calls run in last in, first out order. It is the standard way to close files, unlock mutexes and release resources, because the cleanup stays next to the code that acquired the resource.

```go
f, err := os.Open("notes.txt")
if err != nil {
	return err
}
defer f.Close()
```

## 18: How do functions return multiple values?

A Go function can return several values, and the idiomatic pattern is to return a result plus an `error` as the last value. The caller checks the error right away.

```go
func divide(a, b float64) (float64, error) {
	if b == 0 {
		return 0, errors.New("division by zero")
	}
	return a / b, nil
}
```

## 19: What is the error type and how should you handle errors?

`error` is a built-in interface with one method, `Error() string`. Functions return an error value instead of throwing exceptions. The usual style is to check `if err != nil` and either handle the problem or return the error with more context added. Go does not have try and catch blocks.

## 20: What are panic and recover?

`panic` stops the normal flow of a function and starts unwinding the stack, running deferred calls on the way. If nothing recovers, the program crashes. `recover` can stop a panic, but only when it is called inside a deferred function. Use panic for programmer mistakes and truly unrecoverable states, and return errors for normal failures such as a missing file or a bad request.

## 21: How do you define methods on a struct?

A method is a function with a receiver, which is written between `func` and the method name. A value receiver gets a copy of the struct. A pointer receiver gets the address, so it can change the struct. Most types that change state use pointer receivers.

```go
type Counter struct {
	n int
}

func (c *Counter) Inc() {
	c.n++
}

func (c Counter) Value() int {
	return c.n
}
```

## 22: How do interfaces work in Go?

An interface lists method signatures. A type satisfies an interface when it has those methods, and you never declare that with a keyword. This is called implicit implementation. Small interfaces such as `io.Reader` with one method are preferred in Go.

```go
type Greeter interface {
	Greet() string
}

type English struct{}

func (English) Greet() string { return "hello" }

var g Greeter = English{} // works without any "implements" keyword
```

## 23: What is the any type?

`any` is an alias for `interface{}`, the interface with no methods. Every type satisfies it, so it can hold any value. Use it sparingly, because you lose compile time type checks and need type assertions to get the value back. Generics are usually a better choice when you need flexible types.

## 24: What is a type assertion and a type switch?

A type assertion reads the concrete value stored in an interface. The two value form returns a boolean instead of panicking when the type does not match. A type switch checks several possible types in one block.

```go
var v any = "hello"

s, ok := v.(string)
if ok {
	fmt.Println("string:", s)
}

switch x := v.(type) {
case int:
	fmt.Println("int", x)
case string:
	fmt.Println("string", x)
default:
	fmt.Println("other")
}
```

## 25: Does Go have pointers, and can you do pointer arithmetic?

Go has pointers. The `&` operator takes an address and `*` reads or writes through a pointer. Go does not allow pointer arithmetic, which keeps memory access safer. Pointers are used to share a value between functions and to avoid copying large structs.

```go
x := 10
p := &x
*p = 20
fmt.Println(x) // 20
```

## 26: What is a goroutine?

A goroutine is a function running concurrently with other goroutines. You start one with the `go` keyword. Goroutines are much cheaper than operating system threads, because they start with a small stack that grows when needed, and the Go runtime schedules them onto a smaller set of threads.

```go
go func() {
	fmt.Println("running in a goroutine")
}()
```

## 27: What are channels, and what is the difference between buffered and unbuffered ones?

A channel passes values between goroutines. An unbuffered channel has no room, so a send waits until another goroutine receives. A buffered channel holds a fixed number of values, so a send waits only when the buffer is full.

```go
ch := make(chan int)    // unbuffered
buf := make(chan int, 2) // buffer holds 2 values

go func() { ch <- 42 }()
fmt.Println(<-ch)
```

## 28: What does the select statement do?

`select` waits on several channel operations and runs the one that is ready first. If several are ready, Go picks one at random. Add a `default` case to make it non blocking, or use `time.After` or `ctx.Done()` to add a timeout or cancellation.

```go
select {
case msg := <-messages:
	fmt.Println("got", msg)
case <-time.After(2 * time.Second):
	fmt.Println("timed out")
}
```

## 29: How do you close a channel and what happens after?

`close(ch)` tells receivers that no more values will be sent. Receivers still get the values already in the buffer, then they get the zero value along with `ok == false`. Only the sender should close a channel. Sending to a closed channel panics, and closing a channel twice also panics.

## 30: How do you loop over a channel?

Use `for range` on the channel. The loop keeps receiving until the channel is closed. This pattern is common for worker goroutines that process a stream of jobs.

```go
jobs := make(chan int)

go func() {
	for i := 1; i <= 3; i++ {
		jobs <- i
	}
	close(jobs)
}()

for job := range jobs {
	fmt.Println("job", job)
}
```

## 31: What is sync.WaitGroup used for?

A `sync.WaitGroup` waits for a group of goroutines to finish. You call `Add` before starting each goroutine, `Done` when it finishes, and `Wait` to block until the counter reaches zero. Since Go 1.25, `wg.Go(f)` does the `Add` and `go` step for you.

```go
var wg sync.WaitGroup
for i := range 3 {
	wg.Go(func() {
		fmt.Println("worker", i)
	})
}
wg.Wait()
```

## 32: What is sync.Mutex used for?

A `sync.Mutex` makes sure only one goroutine at a time runs the code between `Lock` and `Unlock`. Use it to protect shared data such as a map or a counter. Always unlock with `defer` right after locking, so an early return or panic does not leave the lock held.

```go
type SafeCounter struct {
	mu sync.Mutex
	n  int
}

func (c *SafeCounter) Inc() {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.n++
}
```

## 33: What is the init function?

Every package can have one or more `init` functions. They run automatically after the package variables are set up and before `main` starts. `init` is handy for simple setup, but avoid doing heavy work or network calls there, because it makes programs harder to test and reason about.

## 34: Which built in tools help you keep code clean?

`gofmt` formats code into the standard Go style, and `go fmt` runs it for a package. `go vet` finds suspicious code, such as wrong printf arguments or unreachable code. Most teams run `gofmt` on save and `go vet` in CI.

```bash
gofmt -w .
go vet ./...
```

## 35: How do you write a test in Go?

Put tests in a file that ends in `_test.go`, in the same folder as the code. A test is a function named `TestXxx` that takes a `*testing.T`. Run them with `go test`. Tests use the standard `testing` package, so no test framework is needed.

```go
// math_test.go
package mathx

import "testing"

func TestAdd(t *testing.T) {
	got := Add(2, 3)
	if got != 5 {
		t.Errorf("Add(2, 3) = %d, want 5", got)
	}
}
```

## 36: What is a table driven test?

A table driven test lists inputs and expected outputs in a slice of structs, then loops over them. It is the usual way to cover many cases without repeating code. Wrap each case in `t.Run` so failures show the case name.

```go
func TestAbs(t *testing.T) {
	tests := []struct {
		name string
		in   int
		want int
	}{
		{"positive", 3, 3},
		{"negative", -3, 3},
		{"zero", 0, 0},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			if got := Abs(tc.in); got != tc.want {
				t.Errorf("Abs(%d) = %d, want %d", tc.in, got, tc.want)
			}
		})
	}
}
```

## 37: Are Go strings the same as characters?

No. A `string` is a read only sequence of bytes, usually UTF-8 text. Indexing a string gives a byte, not a character. A `rune` is one Unicode code point. Use `range` over a string to step through runes, and use `[]rune` when you need random access by character.

```go
for i, r := range "héllo" {
	fmt.Println(i, string(r)) // i is the byte index
}
```

## 38: What is the blank identifier?

The underscore `_` discards a value you do not need. You can use it in assignments, in `range` loops and in imports. It is also used to import a package only for its side effects, like registering a database driver.

```go
_, err := strconv.Atoi("12")

for _, v := range []string{"a", "b"} {
	fmt.Println(v)
}
```

## 39: What is a closure?

A closure is a function value that uses variables from the scope where it was created. The function keeps a reference to those variables, so it can read and change them after the outer function returns.

```go
func counter() func() int {
	n := 0
	return func() int {
		n++
		return n
	}
}

next := counter()
fmt.Println(next(), next()) // 1 2
```

## 40: What is a variadic function?

A variadic function accepts zero or more values for its last parameter. Inside the function, that parameter is a slice. Use `slice...` to pass an existing slice as the arguments.

```go
func sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

fmt.Println(sum(1, 2, 3))
values := []int{4, 5}
fmt.Println(sum(values...))
```

## 41: Which fmt verbs are used most often?

`%v` prints a value in its default format, `%+v` adds field names for structs, `%#v` prints Go syntax, and `%T` prints the type. `%d` is for integers, `%s` for strings, `%q` for quoted strings and `%w` is used inside `fmt.Errorf` to wrap an error.

```go
type User struct {
	Name string
	Age  int
}

u := User{"Ana", 31}
fmt.Printf("%v\n", u)  // {Ana 31}
fmt.Printf("%+v\n", u) // {Name:Ana Age:31}
fmt.Printf("%T\n", u)  // main.User
```

## 42: What is struct embedding?

Embedding puts one type inside a struct without a field name. The outer struct gets the embedded type's fields and methods, which is called promotion. It is a way to reuse behavior, not a classic inheritance model, because the outer type does not become a subtype of the embedded one.

```go
type Animal struct{ Name string }

func (a Animal) Speak() string { return a.Name + " makes a sound" }

type Dog struct {
	Animal
	Breed string
}

d := Dog{Animal{"Rex"}, "Beagle"}
fmt.Println(d.Speak()) // promoted method
```

## 43: How do you read environment variables and command line arguments?

Use `os.Getenv` for a single variable, or `os.LookupEnv` when you need to know whether it is set. Command line arguments are in `os.Args`, where index 0 is the program name. For real flag parsing, use the `flag` package.

```go
port := os.Getenv("PORT")
if port == "" {
	port = "8080"
}
```

## 44: How does garbage collection work in Go?

Go has an automatic garbage collector, so you do not free memory by hand. The collector runs concurrently with your program and tries to keep pauses short. You can tune it with the `GOGC` environment variable and set a soft memory limit with `GOMEMLIMIT`. Go 1.26 made the Green Tea collector the default.

## 45: What is the difference between go get and go install?

Inside a module, `go get` adds or updates a dependency listed in `go.mod`. `go install pkg@version` builds a command and puts the binary in your Go bin folder, without changing the current module. Use `go install` for tools, and `go get` for libraries your code imports.

```bash
go get github.com/google/uuid@latest
go install golang.org/x/tools/cmd/goimports@latest
```

## 46: What is variable shadowing?

Shadowing happens when an inner scope declares a variable with the same name as one in an outer scope. The inner variable hides the outer one until the block ends. The compiler does not warn about this by default, so it can cause bugs, especially with `err` inside `if` blocks.

```go
err := errors.New("outer")
if true {
	err := errors.New("inner") // new variable, hides the outer err
	_ = err
}
fmt.Println(err) // outer
```

## 47: What is the difference between new and make?

`new(T)` allocates zeroed memory for a type and returns a pointer to it. `make` creates and initializes slices, maps and channels, and returns the value itself, not a pointer. Since Go 1.26, `new` also accepts an expression, so `new(42)` returns a pointer to an int with the value 42.

```go
p := new(int)        // *int pointing to 0
s := make([]int, 3)  // slice with length 3
m := make(map[string]int)
```

## 48: How do you read a whole file in Go?

Use `os.ReadFile` to read a file into a byte slice in one call. Use `os.WriteFile` to write one. Both handle opening and closing the file for you. For large files, read in chunks with `bufio` so you do not load everything into memory.

```go
data, err := os.ReadFile("config.json")
if err != nil {
	return fmt.Errorf("read config: %w", err)
}
fmt.Println(len(data), "bytes")
```

## 49: What does "share memory by communicating" mean?

It is a Go proverb that comes from the language's concurrency design. Instead of many goroutines touching the same variable and guarding it with locks, you can pass ownership of data through channels, so only one goroutine uses it at a time. Mutexes are still fine when they make the code simpler, so the proverb is a guide, not a rule.

## 50: How is a goroutine different from an operating system thread?

An operating system thread is managed by the kernel and usually reserves a large fixed stack. A goroutine is managed by the Go runtime, starts with a stack of a few kilobytes, and can grow or shrink as needed. A program can run hundreds of thousands of goroutines, but the runtime maps them onto a small number of threads controlled by `GOMAXPROCS`.

# Moderate Questions (51-100)

## 51: What is context.Context and why do Go services use it?

`context.Context` carries a deadline, a cancellation signal and request scoped values across function and goroutine boundaries. You pass it as the first argument of functions that do I/O or long work. When the caller gives up, the context is cancelled, and every function that listens to `ctx.Done()` can stop early.

```go
func fetchUser(ctx context.Context, id string) (*User, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, "https://api.example.com/users/"+id, nil)
	if err != nil {
		return nil, err
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	// decode the body into a User here
	return &User{}, nil
}
```

## 52: How do you write a basic HTTP server with net/http?

Implement a handler, which is any value with a `ServeHTTP` method, or use a function with the signature `func(http.ResponseWriter, *http.Request)`. Register it on a `ServeMux` and pass the mux to `http.Server`. The standard library is enough for most small and medium services.

```go
func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
		io.WriteString(w, "ok")
	})

	srv := &http.Server{Addr: ":8080", Handler: mux}
	log.Fatal(srv.ListenAndServe())
}
```

## 53: How does routing with method and wildcard patterns work in net/http?

Since Go 1.22, `ServeMux` accepts patterns with an HTTP method and wildcards in braces, like `GET /users/{id}`. Read a wildcard value with `r.PathValue`. A `{name...}` wildcard matches the rest of the path. The mux also answers `405 Method Not Allowed` when the path exists but the method does not match, so many apps no longer need a third party router.

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /users/{id}", func(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")
	fmt.Fprintf(w, "user %s\n", id)
})
mux.HandleFunc("POST /users", createUser)
```

## 54: Why should you set timeouts on http.Client and http.Server?

The default client has no timeout, so one slow remote call can hang a goroutine forever. Set `Timeout` on the client, and use a context with a deadline per request for finer control. On the server, `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout` and `IdleTimeout` protect against slow or idle clients that tie up connections.

```go
client := &http.Client{Timeout: 5 * time.Second}

srv := &http.Server{
	Addr:              ":8080",
	Handler:           mux,
	ReadHeaderTimeout: 5 * time.Second,
	WriteTimeout:      10 * time.Second,
	IdleTimeout:       60 * time.Second,
}
```

## 55: How does encoding/json turn structs into JSON?

`json.Marshal` converts a Go value to JSON bytes, and `json.Unmarshal` does the reverse. Only exported struct fields are encoded. Use struct tags to rename fields, skip empty values or hide a field.

```go
type Product struct {
	ID       int      `json:"id"`
	Name     string   `json:"name"`
	Price    float64  `json:"price,omitempty"`
	Internal string   `json:"-"`
	Tags     []string `json:"tags,omitempty"`
}

b, err := json.Marshal(Product{ID: 1, Name: "Mug", Price: 9.5})
// {"id":1,"name":"Mug","price":9.5}
```

## 56: How do you decode a JSON request body safely in a handler?

Use `json.NewDecoder(r.Body)`, which reads the body as a stream. Limit the size with `http.MaxBytesReader` so a client cannot send a huge body. Call `DisallowUnknownFields` if unexpected fields should be rejected. Always check the error and return a 400 response when decoding fails.

```go
func createUser(w http.ResponseWriter, r *http.Request) {
	r.Body = http.MaxBytesReader(w, r.Body, 1<<20) // 1 MB
	dec := json.NewDecoder(r.Body)
	dec.DisallowUnknownFields()

	var in struct {
		Name string `json:"name"`
	}
	if err := dec.Decode(&in); err != nil {
		http.Error(w, "invalid JSON", http.StatusBadRequest)
		return
	}
	w.WriteHeader(http.StatusCreated)
}
```

## 57: How do you write structured logs with log/slog?

`log/slog` was added in Go 1.21. It writes key and value pairs, and it has text and JSON handlers. Create a logger once at startup, then use it everywhere. Pass a `context.Context` to the `*Context` methods when you want to attach request data from the context.

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))

logger.Info("order created", "order_id", 1234, "total", 19.99)
logger.Error("payment failed", "err", err, "retry", true)
```

## 58: How do you shut down an HTTP server gracefully?

Use `signal.NotifyContext` to get a context that is cancelled on `SIGINT` or `SIGTERM`. Start the server in a goroutine, wait for the context, then call `srv.Shutdown` with a new timeout context. `Shutdown` stops accepting connections and waits for active requests to finish.

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

go func() {
	if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Fatal(err)
	}
}()

<-ctx.Done()
shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err := srv.Shutdown(shutdownCtx); err != nil {
	log.Println("forced shutdown:", err)
}
```

## 59: What are generics in Go and how do you write a generic function?

Generics let you write functions and types that work with several types while keeping compile time checks. Type parameters go in square brackets before the parameters, and a constraint describes what operations the type must support. Use `any` for no constraint, and `comparable` for types that support `==`.

```go
func Map[T, U any](items []T, f func(T) U) []U {
	out := make([]U, 0, len(items))
	for _, item := range items {
		out = append(out, f(item))
	}
	return out
}

lengths := Map([]string{"go", "web"}, func(s string) int { return len(s) })
```

## 60: What do cmp.Ordered, slices, and maps give you?

`cmp.Ordered` is a constraint for types that support `<`, `<=`, `>` and `>=`, such as integers, floats and strings. The `slices` and `maps` packages, both added in Go 1.21, provide generic helpers like `slices.Sort`, `slices.Index`, `slices.Contains` and `maps.Clone`. They replace many hand written loops.

```go
import (
	"cmp"
	"slices"
)

func Largest[T cmp.Ordered](xs []T) T {
	return slices.Max(xs)
}

nums := []int{4, 9, 2}
slices.Sort(nums) // [2 4 9]
```

## 61: What are iterators and range over func?

Since Go 1.23, a function with the signature `func(yield func(V) bool)` can be used directly in a `range` loop. The `iter` package defines `iter.Seq[V]` and `iter.Seq2[K, V]` for this shape. The loop body is the `yield` callback, and a `break` makes `yield` return false. Many standard functions such as `maps.Keys` and `strings.SplitSeq` now return iterators.

```go
func Countdown(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := n; i >= 0; i-- {
			if !yield(i) {
				return
			}
		}
	}
}

for v := range Countdown(3) {
	fmt.Println(v) // 3 2 1 0
}
```

## 62: How does range over an integer work?

Since Go 1.22, `range` accepts an integer `n` and loops from 0 to `n-1`. It replaces the older `for i := 0; i < n; i++` style in many places. The loop variable has the same type as the number you pass in.

```go
for i := range 5 {
	fmt.Print(i, " ") // 0 1 2 3 4
}
```

## 63: What changed for loop variables in Go 1.22?

Before Go 1.22, one loop variable was shared by every iteration, so goroutines started in a loop often saw the same final value. Since Go 1.22, each iteration gets its own copy. Code that used to copy the variable to avoid this bug can now drop the copy, but the change only applies to modules that declare `go 1.22` or later in `go.mod`.

```go
for _, name := range []string{"a", "b", "c"} {
	go func() {
		fmt.Println(name) // each goroutine sees its own name
	}()
}
```

## 64: How do errors.Is and errors.As work with wrapped errors?

Wrap an error with `fmt.Errorf` and the `%w` verb. `errors.Is` checks whether an error in the chain equals a target value, and `errors.As` looks for an error of a given type in the chain. Both follow the `Unwrap` method, so the caller can inspect the original error even after several layers of wrapping.

```go
var ErrNotFound = errors.New("not found")

func loadUser(id string) error {
	return fmt.Errorf("load user %s: %w", id, ErrNotFound)
}

err := loadUser("42")
if errors.Is(err, ErrNotFound) {
	fmt.Println("user missing:", err)
}
```

## 65: What does errors.Join do?

`errors.Join` combines several errors into one error value. It is useful when you run a set of independent steps, such as validating every field, and want to report all failures instead of stopping at the first one. `errors.Is` and `errors.As` work on the combined error.

```go
func validate(u User) error {
	var errs []error
	if u.Name == "" {
		errs = append(errs, errors.New("name is required"))
	}
	if u.Age < 0 {
		errs = append(errs, errors.New("age must be positive"))
	}
	return errors.Join(errs...)
}
```

## 66: How do you create a custom error type?

Define a struct that implements `Error() string`. Return it as a pointer or value, and let callers pull out extra fields with `errors.As`. Custom types are good when the caller needs data such as a status code or a field name, not just a message.

```go
type ValidationError struct {
	Field string
}

func (e *ValidationError) Error() string {
	return "invalid field: " + e.Field
}

var ve *ValidationError
if errors.As(err, &ve) {
	fmt.Println("bad field:", ve.Field)
}
```

## 67: What are sentinel errors and are they still a good idea?

A sentinel error is a package level variable such as `io.EOF` or `sql.ErrNoRows` that callers compare against with `errors.Is`. They are simple and work well for conditions that have no extra data. Export them only when callers really need to branch on them, because each one becomes part of your public API.

## 68: How do subtests with t.Run help?

`t.Run` creates a named subtest. Failures show the subtest name, and you can run one case with `go test -run 'TestAbs/negative'`. Subtests can also call `t.Parallel()` to run in parallel, though each captured loop variable must be handled carefully on Go versions before 1.22.

```go
func TestParse(t *testing.T) {
	cases := map[string]string{"empty": "", "word": "go"}
	for name, input := range cases {
		t.Run(name, func(t *testing.T) {
			t.Parallel()
			_ = Parse(input)
		})
	}
}
```

## 69: What are t.Context, t.Cleanup and t.TempDir?

`t.Context()` returns a context that is cancelled just before the test's cleanup functions run, which is handy for passing to code under test. `t.Cleanup` registers a function to run when the test ends, even after a failure. `t.TempDir` creates a temporary folder that is removed automatically. `t.Context` arrived in Go 1.24, while the other two have been around since Go 1.14 and 1.15. Together they replace manual setup and teardown code.

```go
func TestSave(t *testing.T) {
	dir := t.TempDir()
	ctx := t.Context()
	srv := startServer(t)
	t.Cleanup(func() { srv.Close() })

	err := save(ctx, dir+"/out.txt")
	if err != nil {
		t.Fatal(err)
	}
}
```

## 70: How do you write a benchmark with b.Loop?

A benchmark function is named `BenchmarkXxx` and takes a `*testing.B`. Since Go 1.24, `for b.Loop()` is the preferred loop. It runs the body the right number of times and avoids the older pattern of a `b.N` loop that needed extra setup care. Run benchmarks with `go test -bench . -benchmem`.

```go
func BenchmarkJoin(b *testing.B) {
	parts := []string{"a", "b", "c"}
	for b.Loop() {
		_ = strings.Join(parts, ",")
	}
}
```

## 71: What is fuzz testing in Go?

Go has built in fuzzing through `testing.F`. You give a seed corpus, and the fuzzer generates random inputs to find crashes or failing properties. Save the failing input as a regression test. Run it with `go test -fuzz=FuzzParse`.

```go
func FuzzParse(f *testing.F) {
	f.Add("hello")
	f.Fuzz(func(t *testing.T, s string) {
		_, _ = Parse(s) // must not panic
	})
}
```

## 72: What does the race detector do and how do you use it?

The race detector finds data races at run time, where two goroutines access the same memory and at least one write is not synchronized. Enable it with the `-race` flag on `go test` or `go run`. It slows the program down and uses more memory, so use it in tests and CI rather than in production builds.

```bash
go test -race ./...
```

## 73: How do go.mod and go.sum work together?

`go.mod` lists the module path, the minimum Go version and the direct and indirect dependencies with their versions. `go.sum` stores hashes of each dependency so later builds can check that the downloaded code has not changed. Run `go mod tidy` to add missing requirements and remove unused ones. Commit both files.

## 74: What is a Go workspace (go.work)?

A `go.work` file lets you build several modules together as one workspace, without editing each module's `go.mod`. It is useful when you change a library and an app that uses it at the same time. Create one with `go work init` and add folders with `go work use`. Do not commit a workspace file that only you need unless the team wants it.

```bash
go work init ./api ./shared
go work use ./worker
```

## 75: What is the tool directive in go.mod?

Since Go 1.24, `go.mod` can record developer tools with a `tool` directive. Add one with `go get -tool`, then run it with `go tool <name>`. The tool version is pinned with the rest of the module, so everyone on the team uses the same generator or linter.

```bash
go get -tool golang.org/x/tools/cmd/stringer
go tool stringer -type=Status
```

## 76: What is the difference between a Go module and a Go package?

A package is the unit of code organization and import, made of the `.go` files in one folder. A module is the unit of versioning and dependency management, made of one or more packages with a `go.mod` file at its root. One module can contain many packages, and every import path starts with the module path.

## 77: How do build constraints work?

A build constraint is a line such as `//go:build linux || darwin` at the top of a file, before the `package` line. The file is compiled only when the condition matches. The `_test.go` suffix and file names ending in an operating system or architecture also act as implicit constraints. Use build tags for platform code or to keep integration tests out of the default build.

```go
//go:build integration

package store

import "testing"

func TestAgainstRealDB(t *testing.T) {
	// runs only with: go test -tags integration ./...
}
```

## 78: What does go:embed do?

`go:embed` includes files or folders in the compiled binary. Put the directive above a `string`, `[]byte` or `embed.FS` variable and import the `embed` package. It is useful for templates, static assets and default config files, because the binary then runs without extra files on disk.

```go
import (
	"embed"
	"io/fs"
	"log"
	"net/http"
)

//go:embed static
var staticFiles embed.FS

func main() {
	// fs.Sub drops the "static" folder from the paths inside the FS.
	sub, err := fs.Sub(staticFiles, "static")
	if err != nil {
		log.Fatal(err)
	}
	http.Handle("GET /static/", http.StripPrefix("/static/", http.FileServerFS(sub)))
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

## 79: When should you use sync.RWMutex instead of sync.Mutex?

`sync.RWMutex` allows many readers at once, but only one writer, and no readers while a writer holds the lock. It helps when reads are far more common than writes and the read section does real work. For short critical sections, a plain `sync.Mutex` is often faster because the extra bookkeeping of a read write lock costs something.

```go
type Cache struct {
	mu   sync.RWMutex
	data map[string]string
}

func (c *Cache) Get(k string) (string, bool) {
	c.mu.RLock()
	defer c.mu.RUnlock()
	v, ok := c.data[k]
	return v, ok
}
```

## 80: What are sync.Once, OnceFunc and OnceValue?

`sync.Once` runs a function exactly once, even when many goroutines call it at the same time. `sync.OnceFunc` wraps a function so it runs once and then returns the same result, and `sync.OnceValue` does the same for a function that returns a value. They are good for lazy setup such as loading a config or opening a connection pool.

```go
var loadConfig = sync.OnceValue(func() *Config {
	cfg, err := readConfigFile("app.json")
	if err != nil {
		panic(err)
	}
	return cfg
})

cfg := loadConfig() // reads the file the first time only
```

## 81: When should you use sync.Map?

`sync.Map` is a concurrent map that is safe to use from many goroutines without your own lock. It is tuned for two cases: keys that are written once and read many times, and goroutines that touch mostly disjoint sets of keys. For most other cases, a regular map with a `sync.RWMutex` is simpler and often faster.

```go
var sessions sync.Map

sessions.Store("abc", "user-7")
if v, ok := sessions.Load("abc"); ok {
	fmt.Println(v.(string))
}
```

## 82: What do the sync/atomic typed values do?

Since Go 1.19, `sync/atomic` has types such as `atomic.Int64`, `atomic.Bool` and `atomic.Pointer[T]`. They wrap the low level atomic functions with methods like `Add`, `Load` and `Store`. Atomics are good for a single counter or flag. Use a mutex when several fields must change together.

```go
var requests atomic.Int64

func handle(w http.ResponseWriter, r *http.Request) {
	requests.Add(1)
	fmt.Fprintf(w, "requests so far: %d\n", requests.Load())
}
```

## 83: How do you build a worker pool?

A worker pool starts a fixed number of goroutines that read jobs from a shared channel. Results go to another channel, and a `WaitGroup` closes the results channel after all workers finish. The pool limits concurrency, so you do not start one goroutine per item for a huge input.

```go
func runPool(jobs []int, workers int) []int {
	in := make(chan int)
	out := make(chan int, len(jobs))

	var wg sync.WaitGroup
	for range workers {
		wg.Go(func() {
			for j := range in {
				out <- j * j
			}
		})
	}

	go func() {
		for _, j := range jobs {
			in <- j
		}
		close(in)
	}()

	go func() {
		wg.Wait()
		close(out)
	}()

	var results []int
	for r := range out {
		results = append(results, r)
	}
	return results
}
```

## 84: What is a pipeline in Go concurrency?

A pipeline is a chain of stages connected by channels. Each stage reads from an input channel, does one job, and sends to an output channel. The stage closes its output when its input is done. Pipelines keep memory use low, because each value moves through the stages one at a time.

```go
func gen(nums ...int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for _, n := range nums {
			out <- n
		}
	}()
	return out
}

func square(in <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for n := range in {
			out <- n * n
		}
	}()
	return out
}

for v := range square(gen(1, 2, 3)) {
	fmt.Println(v)
}
```

## 85: What is fan out and fan in?

Fan out starts several goroutines that read from the same input channel, so the work runs in parallel. Fan in merges several output channels into one. Together they speed up a CPU or I/O heavy stage while keeping the rest of the pipeline the same. Always make sure the merged channel closes only after every input has finished.

## 86: How should a goroutine stop when its work is cancelled?

Pass a context into the goroutine and check `ctx.Done()` inside a `select` wherever the goroutine blocks. When the context is cancelled, return. Without this check, the goroutine can wait forever on a channel nobody will write to, which leaks memory.

```go
func poll(ctx context.Context, out chan<- int) {
	ticker := time.NewTicker(time.Second)
	defer ticker.Stop()
	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			out <- 1
		}
	}
}
```

## 87: What is errgroup and when do you use it?

`errgroup.Group` comes from `golang.org/x/sync/errgroup`, not the standard library. It runs goroutines, returns the first non-nil error from `Wait`, and with `errgroup.WithContext` it cancels a shared context when one task fails. Use it when a set of parallel calls should succeed together or stop together.

```go
g, ctx := errgroup.WithContext(ctx)
for _, url := range urls {
	g.Go(func() error {
		req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
		if err != nil {
			return err
		}
		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			return err
		}
		return resp.Body.Close()
	})
}
if err := g.Wait(); err != nil {
	return err
}
```

## 88: What causes the "all goroutines are asleep - deadlock!" error?

The Go runtime reports this when every goroutine is blocked and none can make progress, such as a receive on a channel that nobody sends to, or a `Lock` that is never unlocked. The runtime only detects it when all goroutines are stuck, so a program can still hang silently when one goroutine waits on a network call. Fix it by closing channels at the right time, unlocking with `defer`, and adding timeouts.

## 89: What is a goroutine leak?

A goroutine leak happens when a goroutine never exits, usually because it waits on a channel, lock or network read that never completes. Each leaked goroutine keeps its stack and anything it references, so memory grows over time. Prevent leaks by passing a context, closing channels, using buffered channels for one shot results, and checking for leaks in tests with a package such as `goleak`.

## 90: How does promotion of methods work with embedded types and pointers?

When you embed a type, its methods are promoted to the outer type. If you embed `*T`, the outer struct shares the same instance, and the promoted methods can change the original. If you embed `T` and the outer value is a pointer, the methods still work because Go takes the address automatically. A conflict between two embedded types with the same method name makes the outer type not have that method unless you define its own.

## 91: What is the functional options pattern?

Functional options let a constructor accept optional settings without a long list of parameters or a config struct with many zero values. Each option is a function that changes a private config struct. Callers pass only the options they need, and you can add a new option later without breaking existing calls.

```go
type Server struct {
	addr    string
	timeout time.Duration
}

type Option func(*Server)

func WithTimeout(d time.Duration) Option {
	return func(s *Server) { s.timeout = d }
}

func NewServer(addr string, opts ...Option) *Server {
	s := &Server{addr: addr, timeout: 5 * time.Second}
	for _, opt := range opts {
		opt(s)
	}
	return s
}

srv := NewServer(":8080", WithTimeout(10*time.Second))
```

## 92: What does "accept interfaces, return structs" mean?

Functions should take the smallest interface they need as a parameter, so callers can pass many types, including test fakes. They should return concrete types so the caller gets full access to the value and its methods. Interfaces are usually defined by the consumer package, not the package that implements the behavior.

```go
// The function only needs to read, so it takes io.Reader.
func countLines(r io.Reader) (int, error) {
	sc := bufio.NewScanner(r)
	n := 0
	for sc.Scan() {
		n++
	}
	return n, sc.Err()
}
```

## 93: How do you use database/sql safely?

Open one `*sql.DB` per database and share it across the app, because it manages a connection pool. Use placeholders for values, which the driver sends separately from the SQL text. The placeholder style depends on the driver, for example `$1` for PostgreSQL and `?` for MySQL and SQLite. Set pool limits and always pass a context to query methods.

```go
db.SetMaxOpenConns(20)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(30 * time.Minute)

row := db.QueryRowContext(ctx, "SELECT name FROM users WHERE id = $1", id)
var name string
if err := row.Scan(&name); err != nil {
	return "", err
}
```

## 94: Should you store values in context.Context?

Only store request scoped data that crosses API boundaries, such as a request ID or an authenticated user, and use your own unexported key type to avoid collisions. Do not use the context to pass optional function arguments or configuration, because the values are hidden and hard to check at compile time. A typed key looks like this:

```go
type ctxKey string

const requestIDKey ctxKey = "request-id"

func WithRequestID(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, requestIDKey, id)
}

func RequestID(ctx context.Context) (string, bool) {
	id, ok := ctx.Value(requestIDKey).(string)
	return id, ok
}
```

## 95: How do you write HTTP middleware in net/http?

Middleware is a function that takes an `http.Handler` and returns a new handler. It runs code before and after calling the next handler. Wrap the mux once at startup, so every route gets the same behavior, such as logging or auth checks.

```go
func logging(logger *slog.Logger, next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		next.ServeHTTP(w, r)
		logger.Info("request", "method", r.Method, "path", r.URL.Path, "took", time.Since(start))
	})
}

handler := logging(logger, mux)
```

## 96: How do you limit the size of an incoming request body?

Wrap `r.Body` with `http.MaxBytesReader`. When the client sends more bytes than the limit, reads fail with an error, and the server closes the connection. This protects the server from memory exhaustion by a single large upload. Pair it with a sensible `MaxHeaderBytes` on the `http.Server`.

```go
r.Body = http.MaxBytesReader(w, r.Body, 5<<20) // 5 MB
data, err := io.ReadAll(r.Body)
if err != nil {
	http.Error(w, "body too large", http.StatusRequestEntityTooLarge)
	return
}
```

## 97: Which timeouts on http.Server protect against slow clients?

`ReadHeaderTimeout` limits how long a client can take to send the request headers, which blocks slowloris style attacks. `ReadTimeout` covers the whole request including the body. `WriteTimeout` limits how long the response can take to be written, and `IdleTimeout` closes keep alive connections that stay unused. Set `ReadHeaderTimeout` in every public server, because the zero value means no limit.

## 98: How do you profile a running Go service?

Import `net/http/pprof` with a blank import, which registers profiling endpoints under `/debug/pprof/`. Then use `go tool pprof` to capture CPU, heap or goroutine profiles. Expose these endpoints only on an internal port or behind auth, because they reveal details about your process.

```go
import _ "net/http/pprof"

// In a separate internal server:
// go http.ListenAndServe("localhost:6060", nil)
```

```bash
go tool pprof http://localhost:6060/debug/pprof/heap
go tool pprof -http=:8081 "http://localhost:6060/debug/pprof/profile?seconds=30"
```

## 99: Why is strings.Builder better than repeated string concatenation?

Strings are immutable, so `s += x` in a loop creates a new string each time and copies all the old text. `strings.Builder` keeps one growing byte buffer and turns it into a string at the end. Use it when you build a string in a loop or from many pieces. Call `Grow` first if you know roughly how big the result will be.

```go
var sb strings.Builder
sb.Grow(64)
for i := range 3 {
	fmt.Fprintf(&sb, "item %d;", i)
}
result := sb.String()
```

## 100: How do you read a file line by line with bufio.Scanner?

`bufio.Scanner` reads a stream in tokens, and the default token is a line. Call `Scan` in a loop, read the text with `Text`, and check `Err` after the loop. Lines longer than 64 KB make `Scan` fail, so call `Buffer` to raise the limit when the input may contain very long lines.

```go
f, err := os.Open("access.log")
if err != nil {
	return err
}
defer f.Close()

sc := bufio.NewScanner(f)
sc.Buffer(make([]byte, 0, 64*1024), 1024*1024)
for sc.Scan() {
	fmt.Println(sc.Text())
}
if err := sc.Err(); err != nil {
	return err
}
```

# Advanced Questions (101-150)

## 101: How does the Go scheduler run goroutines?

The runtime uses an M:N model with three kinds of objects. A G is a goroutine, an M is an operating system thread, and a P is a processor context that holds a run queue and the resources needed to run Go code. The number of Ps equals `GOMAXPROCS`. An M must hold a P to run Go code, so at most `GOMAXPROCS` goroutines execute Go code at the same time. When a goroutine blocks on a channel or a network call, its M can pick up another runnable G, and idle Ps steal work from busy ones.

## 102: How do goroutine stacks grow?

A new goroutine starts with a small stack of a few kilobytes. Each function call checks whether there is enough room, and if not, the runtime allocates a larger stack, copies the old frames over and adjusts pointers that point into the stack. Because stacks move, Go code cannot keep raw pointers into the stack from outside the runtime. Stacks also shrink during garbage collection when a goroutine uses much less than it reserved.

## 103: What is escape analysis and how do you inspect it?

Escape analysis is the compiler pass that decides whether a value can live on the goroutine stack or must go on the heap. A value escapes when its address outlives the function, for example when you return a pointer to a local or store it in an interface. Stack allocation is cheaper because it needs no garbage collection. You can see the decisions with `go build -gcflags=-m`.

```bash
go build -gcflags=-m ./...
# ./point.go:12:6: moved to heap: p
```

## 104: How does the garbage collector work in Go?

Go uses a concurrent, non-generational, mark and sweep collector based on the tri-color method. It marks reachable objects while your goroutines keep running, using write barriers so the marker does not miss pointers that change during the mark phase. Stop the world pauses are kept short, so latency sensitive services can rely on them. Go 1.25 added an experimental Green Tea collector that organizes marking by memory span, and Go 1.26 turned it on by default, which improves marking throughput for many workloads.

## 105: How do GOGC and GOMEMLIMIT interact?

`GOGC` sets how much the heap may grow before the next collection, as a percentage of the live heap after the last collection. The default is 100, which means the heap can double. `GOMEMLIMIT` is a soft limit on total memory used by the Go runtime, added in Go 1.19. When the program nears the limit, the collector runs more often. Setting `GOGC=off` with a memory limit makes the program collect only when it approaches the limit, which suits containers with fixed memory.

```bash
GOMEMLIMIT=900MiB GOGC=off ./server
```

## 106: How does Go decide between heap and stack allocation, and what are size classes?

The stack is used for values the compiler proves do not escape, and everything else goes to the heap. The heap allocator groups small objects into size classes, so each span holds objects of one size. This keeps allocation fast and reduces fragmentation. Large allocations get their own spans. Reducing allocations in hot paths, for example by reusing buffers or avoiding interface conversions, often gives the biggest gain in profiles.

## 107: What is the internal layout of an interface value?

An interface value is a two word pair. The empty interface `any` holds a pointer to the type and a pointer to the data, while a non-empty interface holds a pointer to an itab. The itab contains the concrete type and a table of function pointers for the interface's methods, so a method call is an indirect call through that table. Converting a value to an interface with methods may need an itab lookup, which is cached after the first time.

## 108: What are the slice aliasing pitfalls?

Slicing does not copy data. Two slices can share one backing array, so a write through one slice shows up in the other. Also, `append` on a subslice may overwrite elements that belong to the parent slice when capacity remains. A full slice expression `s[low:high:max]` sets the capacity, so `append` on the result must allocate a new array.

```go
base := []int{1, 2, 3, 4}
a := base[:2]
a = append(a, 99) // overwrites base[2]: base is now [1 2 99 4]

b := base[:2:2]
b = append(b, 77) // capacity is 2, so b gets a new array
```

## 109: How are maps implemented, and are they safe for concurrent use?

Maps are hash tables. Go 1.24 changed the implementation to a Swiss table design, which uses groups of control bytes to find entries quickly. Maps are not safe for concurrent use. When the runtime sees a concurrent write, it stops the program with `fatal error: concurrent map writes`. Protect the map with a mutex, or use `sync.Map` for the specific workloads it is tuned for. Iteration order is random on purpose, so never rely on it.

## 110: What does a channel look like inside the runtime?

A channel is an `hchan` struct that holds a circular buffer, a lock, the element size and two wait queues, one for senders and one for receivers. A goroutine that blocks on a channel is parked and put into a wait queue as a `sudog`. When a matching operation arrives, the runtime copies the value directly to the waiting goroutine when possible and wakes it. This is why unbuffered channels hand values over without a buffer copy.

## 111: What is the Go memory model and what does happens before mean?

The Go memory model defines when a write in one goroutine is guaranteed to be seen by a read in another. The key rule is "happens before": a send on a channel happens before the matching receive completes, the close of a channel happens before a receive that returns because it is closed, and `Unlock` happens before the next `Lock` that returns. Without one of these links, the compiler and CPU may reorder the accesses, so a data race can show old or partial values.

## 112: What is false sharing and how do you avoid it?

False sharing happens when two goroutines on different CPU cores write to different variables that sit on the same cache line. The cache line bounces between cores, which slows both. Avoid it by padding hot per-goroutine structs so each one fills a cache line, or by keeping per-worker counters in separate slices and combining them at the end. Measure first, because padding wastes memory.

```go
type paddedCounter struct {
	n atomic.Int64
	_ [56]byte // pad to 64 bytes on common CPUs
}

counters := make([]paddedCounter, runtime.GOMAXPROCS(0))
```

## 113: How does preemption work in Go?

Since Go 1.14, the runtime can preempt a goroutine asynchronously. The runtime sends a signal to the thread that runs a long loop, and the goroutine yields at a safe point. Before 1.14, a tight loop with no function calls could block other goroutines on the same P. You rarely need `runtime.Gosched` now, but it is still available to yield manually in special cases.

## 114: How does GOMAXPROCS work in containers?

`GOMAXPROCS` sets how many Ps run Go code at once, and it defaults to the number of CPUs the process can see. Inside a container with a CPU quota, that number can be far larger than the quota, which causes throttling. Since Go 1.25, the default follows the cgroup CPU limit on Linux. For older versions, set `GOMAXPROCS` manually or use a library such as `uber-go/automaxprocs`.

## 115: What is the goroutine leak profile?

Go 1.26 added a goroutine leak profile as an experiment. It finds goroutines that are blocked on a channel or lock that no live goroutine can reach, so they can never run again. It is switched on through a `GOEXPERIMENT` setting listed in the Go 1.26 release notes, and once enabled it is served from `/debug/pprof/goroutineleak`. It complements the normal goroutine profile, which shows where goroutines are, but not whether they are stuck forever.

## 116: What is the cost of the race detector?

The race detector instruments memory accesses and tracks happens before relationships at run time. It usually makes programs several times slower and uses several times more memory. It only reports races that actually happen during the run, so test with realistic concurrency and run it in CI for each package. Do not ship a binary built with `-race` unless you have measured the cost and accept it.

## 117: What is the cost of cgo?

Each call from Go into C has a noticeable overhead, because the goroutine must switch to a system stack and the runtime must track the call. Calls also block an OS thread while C runs. cgo builds need a C toolchain and often make static cross compilation harder. Set `CGO_ENABLED=0` when you do not need C, which gives simple static binaries. Keep the number of C calls low by passing batches of data instead of single values.

## 118: What are the rules for unsafe.Pointer?

`unsafe.Pointer` lets you bypass the type system. The official rules allow only a few conversion patterns, such as converting a pointer to a struct to a pointer to its first field, and converting between `unsafe.Pointer` and `uintptr` in a single expression for system calls. Since Go 1.20, `unsafe.String`, `unsafe.StringData`, `unsafe.Slice` and `unsafe.SliceData` offer safer ways to convert between strings, slices and pointers. Prefer normal Go code unless profiling shows a clear need, because the garbage collector and the compiler rely on these rules.

## 119: Why is reflection slow and what should you use instead?

Reflection checks types at run time and allocates to hold values, so it is much slower than direct code, and the compiler cannot inline or optimize it. Encoders such as `encoding/json` use reflection for convenience, and that cost is part of the library. For hot paths, use generics, code generation, or a hand written method. Reflection is still the right tool for generic tools like validators and ORMs, where flexibility matters more than speed.

## 120: How are generics implemented in Go?

Go uses GC shape stenciling. The compiler groups types that have the same underlying memory layout and pointer shape into one "shape", and it generates one copy of the function for each shape. Type specific operations are passed through a runtime dictionary. This keeps the binary size reasonable while still allowing fast code for common types. Because of this design, most generic code runs close to hand written code, with some cost for calls that go through the dictionary.

## 121: How do you design an HTTP server for high throughput?

Limit concurrency so one overload does not exhaust memory or file descriptors, set every timeout on `http.Server`, and reuse connections with keep alive on the client side. Reuse `http.Client` and its transport, because each new transport opens new connections. Avoid per request allocations in hot handlers, for example with `sync.Pool` for buffers, and measure with a load test and pprof before tuning. Put a reverse proxy or load balancer in front for TLS termination and connection handling when needed.

```go
var client = &http.Client{
	Timeout: 3 * time.Second,
	Transport: &http.Transport{
		MaxIdleConnsPerHost: 32,
		IdleConnTimeout:     90 * time.Second,
	},
}
```

## 122: How do you configure TLS for a Go server?

Use `tls.Config` with a `MinVersion` of `tls.VersionTLS12` or higher, and use `ListenAndServeTLS` or the `TLSConfig` field of `http.Server`. HTTP/2 turns on automatically for TLS servers when you use the standard library. Let the standard library pick cipher suites, because the defaults are reviewed for security. Do not disable certificate checks in `InsecureSkipVerify` outside of tests.

```go
srv := &http.Server{
	Addr:    ":8443",
	Handler: mux,
	TLSConfig: &tls.Config{
		MinVersion: tls.VersionTLS12,
	},
}
log.Fatal(srv.ListenAndServeTLS("cert.pem", "key.pem"))
```

## 123: Why does html/template matter for security?

`html/template` escapes values based on where they appear in the HTML, such as text, attribute, URL or script context, so user input cannot easily break out and create cross site scripting. `text/template` does no escaping and is meant for plain text output. Using `text/template` for web pages is a real vulnerability, so always use `html/template` for HTML responses.

## 124: How do you prevent SQL injection in Go?

Never build SQL by joining strings with user input. Send values through placeholders, which the driver passes separately from the SQL text. Placeholders cannot replace table or column names, so validate those against an allow list. Use a context with a timeout for each query so a slow query cannot hold resources forever.

```go
// Unsafe: fmt.Sprintf("SELECT * FROM users WHERE name = '%s'", name)

// Safe: the value is a separate argument.
rows, err := db.QueryContext(ctx, "SELECT id FROM users WHERE name = $1", name)
```

## 125: What does os.Root do and why was it added?

`os.Root`, added in Go 1.24, is a handle to a directory that limits file operations to that directory. Create one with `os.OpenRoot`, then open files with paths relative to it. Paths that use `..` or symbolic links to escape the directory are rejected. It is the built in safer choice for serving or extracting files from untrusted input, where a simple `filepath.Join` check can be bypassed.

```go
root, err := os.OpenRoot("/srv/uploads")
if err != nil {
	return err
}
defer root.Close()

f, err := root.Open("avatars/ana.png") // "../" paths fail
if err != nil {
	return err
}
defer f.Close()
```

## 126: Should you use math/rand/v2 or crypto/rand for random values?

Use `crypto/rand` for anything security related, such as tokens, passwords, salts and session IDs. It reads from the operating system's secure source. Use `math/rand/v2` for simulations, shuffles and sampling, where speed and reproducibility matter but unpredictability does not. The older `math/rand` package is still there, but new code should use `math/rand/v2`.

```go
import (
	"crypto/rand"
	"encoding/base64"
)

func newToken() (string, error) {
	b := make([]byte, 32)
	if _, err := rand.Read(b); err != nil {
		return "", err
	}
	return base64.RawURLEncoding.EncodeToString(b), nil
}
```

## 127: What do context.AfterFunc and context.WithoutCancel do?

`context.AfterFunc(ctx, f)` runs `f` in its own goroutine after `ctx` is done, and returns a `stop` function that cancels that registration. It lets you react to cancellation without a dedicated goroutine that waits on `ctx.Done()`. `context.WithoutCancel(ctx)` returns a context with the same values as `ctx` but without its deadline or cancellation. Use it for background work that must finish even when the request that started it has ended, such as writing an audit record.

```go
stop := context.AfterFunc(ctx, func() {
	log.Println("request context finished")
})
defer stop()

bg := context.WithoutCancel(ctx) // keeps values, drops cancellation
go writeAudit(bg, event)
```

## 128: How do you avoid goroutine and context misuse in a request handler?

A handler should not start goroutines that outlive the request unless it gives them their own lifetime. Use a context derived from the server's base context, not the request's, when the work must survive the response. Pass the request context into database and HTTP calls so they stop when the client disconnects. Use `WithoutCancel` for the few tasks that must finish anyway, and set a deadline on them.

## 129: What is structured concurrency in Go?

Structured concurrency means every goroutine has a clear owner, and the owner waits for it to finish before it returns. In Go this usually means a `WaitGroup`, `sync.WaitGroup.Go` or an `errgroup` created in a function that also waits for it. Helpers that return while goroutines are still running make errors and cancellation hard to follow. Keep goroutines inside the function that starts them whenever you can.

## 130: How do you apply backpressure in a Go pipeline?

Backpressure means a slow consumer slows the producer, instead of letting work pile up in memory. Use unbuffered channels or small buffers, so a send blocks when the receiver is busy. Reject new work with an error when a queue is full, using a non-blocking `select` with a `default` case. Unbounded goroutines or queues move the problem into memory and eventually crash the process.

```go
func submit(queue chan<- Job, j Job) error {
	select {
	case queue <- j:
		return nil
	default:
		return errors.New("queue full, try again later")
	}
}
```

## 131: How do you rate limit requests in a Go service?

The `golang.org/x/time/rate` package implements a token bucket limiter. Create one `rate.Limiter` per client or per route, call `Allow` to reject extra requests right away, or `Wait` to delay them within a context deadline. Keep the limiters in a map guarded by a mutex or in a cache with eviction, so memory does not grow forever with unique client IDs.

```go
limiter := rate.NewLimiter(rate.Limit(10), 20) // 10 per second, bursts of 20

if !limiter.Allow() {
	http.Error(w, "too many requests", http.StatusTooManyRequests)
	return
}
```

## 132: How would you implement a circuit breaker in Go?

A circuit breaker counts recent failures for a dependency. After too many failures it opens, and calls fail fast without touching the dependency. After a cool down period, it lets a few trial calls through in a half open state, and closes again if they succeed. You can write a small version with a mutex, a counter, a state value and a timestamp, and test it with a fake clock. Several libraries exist, but the idea is simple enough to own in a small service.

## 133: How do you deploy a Go service with zero downtime?

Combine graceful shutdown with health checks. When the process gets `SIGTERM`, the readiness endpoint starts returning `503`, so the load balancer stops sending new traffic. Then the server calls `Shutdown` and waits for in flight requests to finish within a timeout. Use a rolling update so at least one old and one new instance run during the change, and keep the database schema compatible with both versions during the rollout.

## 134: How do you test time dependent code in Go?

Avoid calling `time.Now` and `time.Sleep` directly in code you want to test. Pass in a clock interface, or use `testing/synctest`, which runs the test in a bubble with a fake clock. Inside the bubble, `time.Sleep` advances the fake time once every goroutine is blocked, so long timeouts run instantly. Call `synctest.Wait` to let the goroutines settle before you check results.

```go
func TestCacheExpires(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		c := NewCache(time.Minute)
		c.Set("token", "abc")

		time.Sleep(time.Minute + time.Second)
		synctest.Wait()

		if _, ok := c.Get("token"); ok {
			t.Error("expected the token to expire")
		}
	})
}
```

## 135: How do you test HTTP handlers without starting a server?

Use `httptest.NewRecorder` with `httptest.NewRequest` to call a handler directly and inspect the status and body. For a full round trip with a real listener, use `httptest.NewServer` and call it with a normal client. Both are in the standard library and need no network setup beyond localhost.

```go
func TestHealth(t *testing.T) {
	req := httptest.NewRequest(http.MethodGet, "/health", nil)
	rec := httptest.NewRecorder()

	healthHandler(rec, req)

	if rec.Code != http.StatusOK {
		t.Fatalf("status = %d, want 200", rec.Code)
	}
}
```

## 136: How do you mock dependencies in Go tests?

Define a small interface in the package that uses the dependency, then pass a fake implementation in tests. Go does not need a mocking framework for this, because implementing an interface is implicit. Keep interfaces small so fakes stay short. For complex behavior, hand written fakes that store calls are usually easier to read than generated mocks.

```go
type UserStore interface {
	FindByID(ctx context.Context, id string) (User, error)
}

type fakeStore struct{ user User }

func (f fakeStore) FindByID(ctx context.Context, id string) (User, error) {
	return f.user, nil
}
```

## 137: How does Go handle major versions of a module?

When a module releases a breaking change at version 2 or higher, its module path must end with the major version, for example `example.com/shop/v2`. Imports then include the suffix too. This lets version 1 and version 2 live in one build without conflict. Major versions 0 and 1 do not use a suffix.

```go
// go.mod in the new major version
module example.com/shop/v2

go 1.27
```

## 138: How does minimal version selection (MVS) pick dependency versions?

Go does not pick the newest version of each dependency. MVS selects the lowest version that satisfies every requirement in the build list, which is the highest of the minimum versions named in all the `go.mod` files. This makes builds reproducible, because the result depends only on the listed requirements, not on what is newest on the network. To upgrade, you ask for a newer version explicitly with `go get`.

## 139: How do you secure the supply chain of Go dependencies?

Keep `go.sum` committed so hashes are checked. The default module proxy and checksum database (`GOPROXY` and `GOSUMDB`) verify downloads against published hashes. Run `govulncheck ./...` in CI to find known vulnerabilities that your code actually calls, which is more precise than a plain list of vulnerable versions. Review new dependencies before adding them, since every module runs with the rights of your process.

```bash
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...
```

## 140: What is profile guided optimization (PGO) in Go?

PGO uses a CPU profile from real or realistic traffic to guide compiler decisions, such as inlining hot functions more aggressively. Save the profile as `default.pgo` in the main package folder, and `go build` picks it up automatically since Go 1.21. The gains are often a few percent up to double digits in some services, and the build cost is small. Keep profiles fresh, because a stale profile helps less.

```bash
curl -o cpu.pprof "http://localhost:6060/debug/pprof/profile?seconds=60"
cp cpu.pprof ./cmd/server/default.pgo
go build -o server ./cmd/server
```

## 141: How does the compiler inline functions, and when should you stop it?

The compiler copies small functions into their callers when it judges the saving is worth it, which removes call overhead and lets later optimizations work across the call. Inlining is decided by a cost budget, so large or complex functions are not inlined. You can see decisions with `go build -gcflags=-m=2`. Use `//go:noinline` only in benchmarks or tests that must measure a call, because it prevents the optimization.

## 142: What problems come from package level state and init order?

Package level variables are initialized in dependency order, and `init` functions run after that, in the order files are given to the compiler. Global state makes code hard to test, because tests share it and run order matters. Heavy work in `init`, such as opening a database, makes importing a package slow and can break tools. Prefer passing dependencies in through constructors and creating them in `main`.

## 143: When should you use channels and when should you use mutexes?

Use a mutex to protect shared data that several goroutines read and write, such as a cache or a counter. Use channels when goroutines hand off work or results, or when you want to signal events. A channel that only acts as a lock is usually harder to read than a `sync.Mutex`. Choose the tool that makes the ownership of the data clear.

## 144: How do you design a context aware library API?

Make blocking or slow functions take `ctx context.Context` as the first argument, and return early when it is cancelled. Document what happens on cancellation, such as whether partial results are returned. Do not store the context in a struct field, because it ties the struct's lifetime to one request. Check `ctx.Err()` before expensive steps inside long loops.

```go
func (c *Client) Fetch(ctx context.Context, id string) (Item, error) {
	if err := ctx.Err(); err != nil {
		return Item{}, err
	}
	// build and send the request with ctx
	return Item{}, nil
}
```

## 145: A service's memory keeps growing. How do you find the cause?

Start with the heap and goroutine profiles from `/debug/pprof`. A growing goroutine count points to leaked goroutines, which you can inspect with `/debug/pprof/goroutine?debug=2`. A growing heap with a stable goroutine count points to something holding references, such as a global map or a cache with no eviction. Compare two heap profiles taken some minutes apart with `go tool pprof -base`, and check whether allocations come from one code path.

```bash
go tool pprof -base heap1.pprof heap2.pprof
```

## 146: How do you reduce garbage collector pressure in a hot path?

Count allocations first with `go test -bench . -benchmem` and the allocation profile. Then reuse buffers with `sync.Pool`, preallocate slices and maps with a known size, and avoid converting values to interfaces in tight loops. `sync.Pool` is a cache that the runtime may empty during garbage collection, so it must never hold values you need to keep.

```go
var bufPool = sync.Pool{
	New: func() any { return new(bytes.Buffer) },
}

func render(data string) string {
	buf := bufPool.Get().(*bytes.Buffer)
	defer func() {
		buf.Reset()
		bufPool.Put(buf)
	}()
	buf.WriteString(data)
	return buf.String()
}
```

## 147: How would you approach JSON performance in a high traffic Go service?

First measure, because encoding is often not the bottleneck. The standard `encoding/json` package is reflection based, so large payloads and high request rates can show it in profiles. Go 1.27 adds `encoding/json/v2` as a new package with the `jsontext` package for lower level work, and `encoding/json` is now built on it. Options include reusing encoders with `json.NewEncoder`, avoiding `map[string]any` on hot paths, and using generated code for fixed shapes.

## 148: How do you handle partial failure when calling several services in parallel?

Decide the policy first. If every call is required, use `errgroup` with a shared context, so one failure cancels the rest. If some calls are optional, collect each result and error separately, return what succeeded, and mark the missing parts in the response. Give each call its own timeout, so one slow dependency does not hold the whole request.

```go
type result struct {
	name string
	err  error
}

results := make(chan result, len(calls))
for _, c := range calls {
	go func() {
		ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
		defer cancel()
		results <- result{name: c.name, err: c.run(ctx)}
	}()
}
```

## 149: How do you keep a public Go library compatible across releases?

Once a module is published, changes to exported names, function signatures and struct fields can break callers. Add new behavior through new functions, options or methods, and avoid changing existing signatures. Mark old functions with a `Deprecated:` paragraph in their doc comment, which tools show to users. Use a new major version path when a break is unavoidable, and check changes with a compatibility tool before each release.

## 150: How would you ship a Go service in a small, secure container?

Use a multi-stage build. Compile in a full Go image, then copy only the binary into a minimal base image. Build with `CGO_ENABLED=0` so the binary has no C library dependency, and add `-trimpath` to remove local paths from the binary. Run as a non-root user, set resource limits, expose the health endpoint, and scan the image in CI.

```dockerfile
FROM golang:1.27 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian12
COPY --from=build /out/server /server
USER nonroot:nonroot
ENTRYPOINT ["/server"]
```
