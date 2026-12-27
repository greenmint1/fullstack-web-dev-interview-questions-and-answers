# Python Performance Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Python 3.14 and its 3.14.x patch releases. Where a feature only exists in a newer or older release, the answer says so. Code examples use Python 3.14 syntax unless noted.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What usually makes a Python program slow?](#1-what-usually-makes-a-python-program-slow)
- [2: Why should you measure before you optimize?](#2-why-should-you-measure-before-you-optimize)
- [3: How does the timeit module help you measure a small snippet?](#3-how-does-the-timeit-module-help-you-measure-a-small-snippet)
- [4: How do you time a block of code with perf_counter?](#4-how-do-you-time-a-block-of-code-with-perf_counter)
- [5: What does cProfile report?](#5-what-does-cprofile-report)
- [6: How do you run cProfile on a script from the command line?](#6-how-do-you-run-cprofile-on-a-script-from-the-command-line)
- [7: What is the difference between tottime and cumtime?](#7-what-is-the-difference-between-tottime-and-cumtime)
- [8: Why are list comprehensions usually faster than a for loop with append?](#8-why-are-list-comprehensions-usually-faster-than-a-for-loop-with-append)
- [9: Why is a membership test on a set faster than on a list?](#9-why-is-a-membership-test-on-a-set-faster-than-on-a-list)
- [10: What is the time complexity of list append and insert at the front?](#10-what-is-the-time-complexity-of-list-append-and-insert-at-the-front)
- [11: Why use collections.deque for a queue?](#11-why-use-collectionsdeque-for-a-queue)
- [12: How should you build a long string in a loop?](#12-how-should-you-build-a-long-string-in-a-loop)
- [13: Why does moving attribute and global lookups out of a loop help?](#13-why-does-moving-attribute-and-global-lookups-out-of-a-loop-help)
- [14: How does a list differ from a generator in memory use?](#14-how-does-a-list-differ-from-a-generator-in-memory-use)
- [15: What does the yield keyword do?](#15-what-does-the-yield-keyword-do)
- [16: What is a generator expression?](#16-what-is-a-generator-expression)
- [17: What does sys.getsizeof report, and what does it miss?](#17-what-does-sysgetsizeof-report-and-what-does-it-miss)
- [18: How do a tuple and a list differ in speed and memory?](#18-how-do-a-tuple-and-a-list-differ-in-speed-and-memory)
- [19: Why is a dict lookup so fast?](#19-why-is-a-dict-lookup-so-fast)
- [20: What does functools.lru_cache do?](#20-what-does-functoolslru_cache-do)
- [21: What is memoization?](#21-what-is-memoization)
- [22: What does the bisect module do?](#22-what-does-the-bisect-module-do)
- [23: What is the heapq module used for?](#23-what-is-the-heapq-module-used-for)
- [24: Why does sorted with a key function run faster than a comparison function?](#24-why-does-sorted-with-a-key-function-run-faster-than-a-comparison-function)
- [25: What is Timsort?](#25-what-is-timsort)
- [26: What is the GIL?](#26-what-is-the-gil)
- [27: Do threads speed up CPU-bound Python code?](#27-do-threads-speed-up-cpu-bound-python-code)
- [28: Do threads help with I/O-bound code?](#28-do-threads-help-with-io-bound-code)
- [29: When should you use multiprocessing?](#29-when-should-you-use-multiprocessing)
- [30: What is asyncio, and what problem does it solve?](#30-what-is-asyncio-and-what-problem-does-it-solve)
- [31: What is the difference between concurrency and parallelism?](#31-what-is-the-difference-between-concurrency-and-parallelism)
- [32: What is bytecode caching in Python?](#32-what-is-bytecode-caching-in-python)
- [33: What does the dis module do?](#33-what-does-the-dis-module-do)
- [34: How does the cost of imports affect performance?](#34-how-does-the-cost-of-imports-affect-performance)
- [35: Is an f-string faster than str.format or the percent operator?](#35-is-an-f-string-faster-than-strformat-or-the-percent-operator)
- [36: Why are built-in functions like sum, min and max faster than a manual loop?](#36-why-are-built-in-functions-like-sum-min-and-max-faster-than-a-manual-loop)
- [37: What is vectorization with NumPy?](#37-what-is-vectorization-with-numpy)
- [38: What is a ufunc in NumPy?](#38-what-is-a-ufunc-in-numpy)
- [39: What is the buffer protocol and what is memoryview?](#39-what-is-the-buffer-protocol-and-what-is-memoryview)
- [40: When would you use the array module?](#40-when-would-you-use-the-array-module)
- [41: Why did Python 3.11 get faster than 3.10?](#41-why-did-python-311-get-faster-than-310)
- [42: What is the specializing adaptive interpreter?](#42-what-is-the-specializing-adaptive-interpreter)
- [43: What is the cost of a shallow copy compared to a deep copy?](#43-what-is-the-cost-of-a-shallow-copy-compared-to-a-deep-copy)
- [44: Why are local variables faster than global variables?](#44-why-are-local-variables-faster-than-global-variables)
- [45: What does the slots attribute do in a class?](#45-what-does-the-slots-attribute-do-in-a-class)
- [46: What is the difference between is and ==, and does it affect speed?](#46-what-is-the-difference-between-is-and--and-does-it-affect-speed)
- [47: What is the difference between an iterator and a generator?](#47-what-is-the-difference-between-an-iterator-and-a-generator)
- [48: Is enumerate slower than range(len(...))?](#48-is-enumerate-slower-than-rangelen)
- [49: Is map with a lambda faster than a list comprehension?](#49-is-map-with-a-lambda-faster-than-a-list-comprehension)
- [50: How do you get reliable benchmark numbers?](#50-how-do-you-get-reliable-benchmark-numbers)

### Moderate Questions (51-100)

- [51: How do you profile only one block of code with cProfile?](#51-how-do-you-profile-only-one-block-of-code-with-cprofile)
- [52: What is py-spy and when is it better than cProfile?](#52-what-is-py-spy-and-when-is-it-better-than-cprofile)
- [53: How do you read a flame graph?](#53-how-do-you-read-a-flame-graph)
- [54: What does scalene add that cProfile does not?](#54-what-does-scalene-add-that-cprofile-does-not)
- [55: How do you find a memory leak or growth with tracemalloc?](#55-how-do-you-find-a-memory-leak-or-growth-with-tracemalloc)
- [56: What is the difference between a sampling profiler and a tracing profiler?](#56-what-is-the-difference-between-a-sampling-profiler-and-a-tracing-profiler)
- [57: How do you profile an asyncio application?](#57-how-do-you-profile-an-asyncio-application)
- [58: How does functools.cache differ from lru_cache with a maxsize?](#58-how-does-functoolscache-differ-from-lru_cache-with-a-maxsize)
- [59: What are the risks of caching function results?](#59-what-are-the-risks-of-caching-function-results)
- [60: Why does the chunksize argument matter for multiprocessing pools?](#60-why-does-the-chunksize-argument-matter-for-multiprocessing-pools)
- [61: How do you share a large array between processes without copying it?](#61-how-do-you-share-a-large-array-between-processes-without-copying-it)
- [62: When is ThreadPoolExecutor the right choice?](#62-when-is-threadpoolexecutor-the-right-choice)
- [63: What is the difference between asyncio.gather and TaskGroup?](#63-what-is-the-difference-between-asynciogather-and-taskgroup)
- [64: How do you call blocking code from asyncio without blocking the loop?](#64-how-do-you-call-blocking-code-from-asyncio-without-blocking-the-loop)
- [65: What does uvloop change, and how do you enable it?](#65-what-does-uvloop-change-and-how-do-you-enable-it)
- [66: Why should you reuse an HTTP client instead of creating one per request?](#66-why-should-you-reuse-an-http-client-instead-of-creating-one-per-request)
- [67: How does a database connection pool improve performance?](#67-how-does-a-database-connection-pool-improve-performance)
- [68: What is the N+1 query problem?](#68-what-is-the-n1-query-problem)
- [69: How do select_related and prefetch_related differ in Django?](#69-how-do-select_related-and-prefetch_related-differ-in-django)
- [70: How do only and defer reduce Django query cost?](#70-how-do-only-and-defer-reduce-django-query-cost)
- [71: How does iterator help with large Django querysets?](#71-how-does-iterator-help-with-large-django-querysets)
- [72: Why use bulk_create and bulk_update in Django?](#72-why-use-bulk_create-and-bulk_update-in-django)
- [73: What does Django's cache framework give you for performance?](#73-what-does-djangos-cache-framework-give-you-for-performance)
- [74: How does FastAPI run def endpoints compared with async def endpoints?](#74-how-does-fastapi-run-def-endpoints-compared-with-async-def-endpoints)
- [75: How do server workers affect throughput?](#75-how-do-server-workers-affect-throughput)
- [76: What does gc.freeze do for long-running servers?](#76-what-does-gcfreeze-do-for-long-running-servers)
- [77: How do the garbage collector thresholds affect speed?](#77-how-do-the-garbage-collector-thresholds-affect-speed)
- [78: How do orjson and msgspec compare with the json module?](#78-how-do-orjson-and-msgspec-compare-with-the-json-module)
- [79: Why should you compile regular expressions once?](#79-why-should-you-compile-regular-expressions-once)
- [80: How do you process a huge JSON or CSV file without loading it all?](#80-how-do-you-process-a-huge-json-or-csv-file-without-loading-it-all)
- [81: What is a generator pipeline and why is it useful?](#81-what-is-a-generator-pipeline-and-why-is-it-useful)
- [82: How does buffering affect file I/O speed?](#82-how-does-buffering-affect-file-io-speed)
- [83: How do you keep logging from slowing down hot code?](#83-how-do-you-keep-logging-from-slowing-down-hot-code)
- [84: What does dataclass with slots=True change?](#84-what-does-dataclass-with-slotstrue-change)
- [85: What does itertools.batched do?](#85-what-does-itertoolsbatched-do)
- [86: Why is iterrows slow in pandas, and what should you use instead?](#86-why-is-iterrows-slow-in-pandas-and-what-should-you-use-instead)
- [87: What is broadcasting in NumPy?](#87-what-is-broadcasting-in-numpy)
- [88: How do NumPy views and copies affect performance?](#88-how-do-numpy-views-and-copies-affect-performance)
- [89: Why does memory layout matter for NumPy speed?](#89-why-does-memory-layout-matter-for-numpy-speed)
- [90: When would you reach for Numba?](#90-when-would-you-reach-for-numba)
- [91: How do set operations compare with loops over lists?](#91-how-do-set-operations-compare-with-loops-over-lists)
- [92: Are string methods faster than regular expressions for simple tasks?](#92-are-string-methods-faster-than-regular-expressions-for-simple-tasks)
- [93: Is it faster to use exceptions or checks in a loop?](#93-is-it-faster-to-use-exceptions-or-checks-in-a-loop)
- [94: How much does a property cost compared with a plain attribute?](#94-how-much-does-a-property-cost-compared-with-a-plain-attribute)
- [95: What does sys.setswitchinterval control, and when does it matter?](#95-what-does-syssetswitchinterval-control-and-when-does-it-matter)
- [96: How do you find slow SQL queries from a Python app?](#96-how-do-you-find-slow-sql-queries-from-a-python-app)
- [97: When should you choose a dict over a dataclass in a hot path?](#97-when-should-you-choose-a-dict-over-a-dataclass-in-a-hot-path)
- [98: How do HTTP caching headers reduce load on a Python web app?](#98-how-do-http-caching-headers-reduce-load-on-a-python-web-app)
- [99: Why is printing inside a loop slow?](#99-why-is-printing-inside-a-loop-slow)
- [100: How do you load test a Python web service?](#100-how-do-you-load-test-a-python-web-service)

### Advanced Questions (101-150)

- [101: What is the free-threaded build, and how do you check which build is running?](#101-what-is-the-free-threaded-build-and-how-do-you-check-which-build-is-running)
- [102: How do you turn the GIL on or off in the free-threaded build?](#102-how-do-you-turn-the-gil-on-or-off-in-the-free-threaded-build)
- [103: Why is the free-threaded build slower on single-threaded code?](#103-why-is-the-free-threaded-build-slower-on-single-threaded-code)
- [104: What is biased reference counting?](#104-what-is-biased-reference-counting)
- [105: What does the immortal object change (PEP 683) add?](#105-what-does-the-immortal-object-change-pep-683-add)
- [106: How does the specializing interpreter use inline caches?](#106-how-does-the-specializing-interpreter-use-inline-caches)
- [107: What is the copy-and-patch JIT (PEP 744), and what is its status in Python 3.14?](#107-what-is-the-copy-and-patch-jit-pep-744-and-what-is-its-status-in-python-314)
- [108: How do you build CPython with the JIT, and what does it give you today?](#108-how-do-you-build-cpython-with-the-jit-and-what-does-it-give-you-today)
- [109: What does PEP 836 propose for the JIT?](#109-what-does-pep-836-propose-for-the-jit)
- [110: What is the tail-calling interpreter, and how do you enable it?](#110-what-is-the-tail-calling-interpreter-and-how-do-you-enable-it)
- [111: What happened to the incremental garbage collector in Python 3.14?](#111-what-happened-to-the-incremental-garbage-collector-in-python-314)
- [112: How does PyPy's tracing JIT differ from CPython's approach?](#112-how-does-pypys-tracing-jit-differ-from-cpythons-approach)
- [113: When does PyPy help, and when does it hurt?](#113-when-does-pypy-help-and-when-does-it-hurt)
- [114: What does Cython add, and how do typed declarations speed up code?](#114-what-does-cython-add-and-how-do-typed-declarations-speed-up-code)
- [115: How do ctypes and cffi compare with writing a C extension?](#115-how-do-ctypes-and-cffi-compare-with-writing-a-c-extension)
- [116: What is PyO3, and why would you write an extension in Rust?](#116-what-is-pyo3-and-why-would-you-write-an-extension-in-rust)
- [117: Why does releasing the GIL in a C extension matter?](#117-why-does-releasing-the-gil-in-a-c-extension-matter)
- [118: What is the stable ABI, and does using it cost performance?](#118-what-is-the-stable-abi-and-does-using-it-cost-performance)
- [119: How do subinterpreters differ from threads?](#119-how-do-subinterpreters-differ-from-threads)
- [120: What does concurrent.interpreters provide in Python 3.14?](#120-what-does-concurrentinterpreters-provide-in-python-314)
- [121: How does InterpreterPoolExecutor compare with ProcessPoolExecutor?](#121-how-does-interpreterpoolexecutor-compare-with-processpoolexecutor)
- [122: How much memory does a Python object use, and how do you cut it?](#122-how-much-memory-does-a-python-object-use-and-how-do-you-cut-it)
- [123: What does the key-sharing dictionary optimization do?](#123-what-does-the-key-sharing-dictionary-optimization-do)
- [124: How does the pymalloc allocator affect memory use?](#124-how-does-the-pymalloc-allocator-affect-memory-use)
- [125: How do small integer caching and string interning affect memory?](#125-how-do-small-integer-caching-and-string-interning-affect-memory)
- [126: What does PEP 768 add for profiling a running process in Python 3.14?](#126-what-does-pep-768-add-for-profiling-a-running-process-in-python-314)
- [127: How does sys.monitoring help build low-overhead tools?](#127-how-does-sysmonitoring-help-build-low-overhead-tools)
- [128: How do you profile Python code with perf on Linux?](#128-how-do-you-profile-python-code-with-perf-on-linux)
- [129: What does the eager task factory do?](#129-what-does-the-eager-task-factory-do)
- [130: How does the asyncio event loop run callbacks, and why does blocking code hurt latency?](#130-how-does-the-asyncio-event-loop-run-callbacks-and-why-does-blocking-code-hurt-latency)
- [131: How do you keep asyncio from overloading a downstream service?](#131-how-do-you-keep-asyncio-from-overloading-a-downstream-service)
- [132: How does pickle protocol 5 reduce copying for large data?](#132-how-does-pickle-protocol-5-reduce-copying-for-large-data)
- [133: How do object dictionaries interact with slots in memory-heavy classes?](#133-how-do-object-dictionaries-interact-with-slots-in-memory-heavy-classes)
- [134: What does a Django async view cost compared with a sync view?](#134-what-does-a-django-async-view-cost-compared-with-a-sync-view)
- [135: How do you batch database or API calls in async GraphQL resolvers?](#135-how-do-you-batch-database-or-api-calls-in-async-graphql-resolvers)
- [136: Why is pyperf better than timeit for benchmarks?](#136-why-is-pyperf-better-than-timeit-for-benchmarks)
- [137: How does Python integer arithmetic affect performance?](#137-how-does-python-integer-arithmetic-affect-performance)
- [138: What is hash randomization, and why does it matter for dict performance?](#138-what-is-hash-randomization-and-why-does-it-matter-for-dict-performance)
- [139: How does the recursion limit affect performance?](#139-how-does-the-recursion-limit-affect-performance)
- [140: What is CPU affinity and why does it matter for Python workers?](#140-what-is-cpu-affinity-and-why-does-it-matter-for-python-workers)
- [141: How do you choose between threads, processes and asyncio for a mixed pipeline?](#141-how-do-you-choose-between-threads-processes-and-asyncio-for-a-mixed-pipeline)
- [142: How does the free-threaded build change thread safety for shared containers?](#142-how-does-the-free-threaded-build-change-thread-safety-for-shared-containers)
- [143: How do you diagnose a latency spike caused by garbage collection?](#143-how-do-you-diagnose-a-latency-spike-caused-by-garbage-collection)
- [144: How do you detect a slow memory leak in a long-running service?](#144-how-do-you-detect-a-slow-memory-leak-in-a-long-running-service)
- [145: A CPU-bound image resize endpoint in FastAPI is slow under load. How do you fix it?](#145-a-cpu-bound-image-resize-endpoint-in-fastapi-is-slow-under-load-how-do-you-fix-it)
- [146: You need to make 1,000 HTTP calls and parse each response on a 4-core machine. Which design do you choose?](#146-you-need-to-make-1000-http-calls-and-parse-each-response-on-a-4-core-machine-which-design-do-you-choose)
- [147: A NumPy function is slower on the free-threaded build. How do you diagnose it?](#147-a-numpy-function-is-slower-on-the-free-threaded-build-how-do-you-diagnose-it)
- [148: A pandas aggregation over 50 million rows runs out of memory. What options do you have?](#148-a-pandas-aggregation-over-50-million-rows-runs-out-of-memory-what-options-do-you-have)
- [149: How do you set a performance plan and SLO for an API migration to Python 3.14?](#149-how-do-you-set-a-performance-plan-and-slo-for-an-api-migration-to-python-314)
- [150: When would you choose PyPy, Cython or a Rust extension over optimizing the Python code first?](#150-when-would-you-choose-pypy-cython-or-a-rust-extension-over-optimizing-the-python-code-first)

---

# Easy Questions (1-50)

## 1: What usually makes a Python program slow?

Most slow Python code is slow for a few reasons: the interpreter does work for every bytecode instruction, values are dynamically typed so each operation checks types at runtime, and objects are allocated on the heap all the time. Loops in pure Python are the most common culprit. Moving the hot loop into a built-in function, a NumPy operation or a C extension often gives the biggest win.

## 2: Why should you measure before you optimize?

Intuition about slow code is often wrong. A function that looks expensive may take 1% of the run time, while a small helper called a million times may take 80%. Profiling first tells you where the time goes, so you spend effort on the code that matters and you can prove that a change helped.

## 3: How does the timeit module help you measure a small snippet?

The timeit module runs a short statement many times and reports the total time, so the result is less affected by noise. You can call it from the command line or from code.

```python
import timeit

setup = "data = list(range(1000))"
print(timeit.timeit("sum(data)", setup=setup, number=10_000))
```

Use `timeit.repeat` and take the minimum, because the fastest run is the one with the least interference from other processes.

## 4: How do you time a block of code with perf_counter?

The time.perf_counter function returns a high-resolution clock value that only moves forward, which makes it the right choice for measuring durations. Subtract two readings to get the elapsed time. Avoid time.time for this, because the system clock can jump when it is adjusted.

```python
import time

start = time.perf_counter()
result = sorted(range(100_000), reverse=True)
elapsed = time.perf_counter() - start
print(f"took {elapsed:.4f} seconds")
```

## 5: What does cProfile report?

The cProfile module is a deterministic profiler built into the standard library. For each function it reports how many times the function was called, the time spent inside the function itself (tottime) and the time spent there including the functions it calls (cumtime). It adds overhead, so use it to find hot spots, not to get exact absolute timings.

## 6: How do you run cProfile on a script from the command line?

Pass the module to cProfile with `-m`, and sort the output by a column such as cumulative time.

```bash
python3 -m cProfile -s cumtime app.py
```

To save the raw data to a file for later analysis, add `-o profile.out`, then open it with the pstats module.

## 7: What is the difference between tottime and cumtime?

The tottime column counts only the time spent in the function's own code. The cumtime column includes the time spent in every function the function calls. A function with a high cumtime but a low tottime is a coordinator, and the real cost sits in what it calls. A function with a high tottime is doing the expensive work itself.

## 8: Why are list comprehensions usually faster than a for loop with append?

A list comprehension runs in a single expression, so the interpreter avoids the repeated lookup of the append method and the separate method call on each iteration. The result is often 10 to 30 percent faster for simple transforms. The gain is small, though, so use a comprehension for readability first and reach for other tools only when profiling shows the loop matters.

```python
squares = [n * n for n in range(10)]
```

## 9: Why is a membership test on a set faster than on a list?

A set uses a hash table, so checking whether an item exists takes about constant time on average. A list has to compare the item with each element in turn, so the cost grows with the length of the list. For repeated lookups on a large collection, convert the list to a set once.

```python
allowed = {"admin", "editor", "viewer"}
if role in allowed:
    print("access granted")
```

## 10: What is the time complexity of list append and insert at the front?

Appending to the end of a list is amortized O(1), because the list keeps spare capacity and grows in chunks. Inserting at index 0 is O(n), because every existing element has to move one slot to the right. If you need to add and remove at the front often, use collections.deque instead.

## 11: Why use collections.deque for a queue?

A deque is a double-ended queue built from linked blocks, so appendleft and popleft both run in O(1). Using a list with pop(0) forces a shift of every remaining element on each call. A deque is the standard choice for breadth-first search and for simple FIFO queues.

```python
from collections import deque

queue = deque(["a", "b"])
queue.append("c")
first = queue.popleft()
```

## 12: How should you build a long string in a loop?

Collect the pieces in a list and call str.join once at the end. Each `+=` on a string can create a new string object and copy all the previous text, which makes the loop quadratic in the worst case. CPython has an optimization for some cases of `+=`, but it is not guaranteed, so join is the reliable choice.

```python
parts = []
for i in range(5):
    parts.append(f"line {i}")
text = "\n".join(parts)
```

## 13: Why does moving attribute and global lookups out of a loop help?

Each time the code reads a global name or a method through an object, the interpreter does a dictionary lookup. In a tight loop those lookups add up. Binding the value to a local variable before the loop replaces each lookup with a fast local access.

```python
import math

def norms(points):
    sqrt = math.sqrt
    return [sqrt(x * x + y * y) for x, y in points]
```

## 14: How does a list differ from a generator in memory use?

A list stores every item in memory at once, so its size grows with the number of items. A generator produces one item at a time and keeps only its current state, so its memory use is nearly constant. For large or endless sequences, a generator is the better choice when you only need to read the items once.

## 15: What does the yield keyword do?

A function that contains yield becomes a generator function. Calling it returns a generator object without running the body. Each call to next runs the body until the next yield, returns that value, and pauses. The function's local state is kept between pauses.

```python
def read_numbers(limit):
    n = 0
    while n < limit:
        yield n
        n += 1

for value in read_numbers(3):
    print(value)
```

## 16: What is a generator expression?

A generator expression has the same syntax as a list comprehension but uses parentheses. It produces values lazily, so nothing is computed until something asks for the next value. It is a good way to feed a large stream into sum, max or a file write without building a list first.

```python
total = sum(n * n for n in range(1_000_000))
```

## 17: What does sys.getsizeof report, and what does it miss?

The sys.getsizeof function returns the size of the object itself in bytes, not the size of the objects it refers to. A list of a thousand strings reports only the size of the list's pointer array, not the strings. To measure the full size of a structure, you need to walk the references yourself or use a tool such as pympler.

## 18: How do a tuple and a list differ in speed and memory?

A tuple is immutable and has a fixed size, so it uses less memory than a list with the same items and it is slightly faster to create and iterate. A list can grow and shrink, so it keeps extra capacity. Use a tuple for fixed records and a list for collections that change.

## 19: Why is a dict lookup so fast?

A dict is a hash table. Python computes the hash of the key, uses it to find a slot, and compares the key there. For typical keys this takes about constant time. Since Python 3.7 the dict also keeps insertion order, and its compact layout uses less memory than older versions.

## 20: What does functools.lru_cache do?

The lru_cache decorator stores the results of a function for each set of arguments and returns the stored value on repeated calls. It is useful for pure functions that are called again and again with the same inputs. The maxsize parameter limits how many results are kept, and the least recently used entry is removed when the cache is full.

```python
from functools import lru_cache

@lru_cache(maxsize=256)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)
```

## 21: What is memoization?

Memoization means saving the result of an expensive pure function call so the same call can be answered from memory later. Recursive functions such as Fibonacci go from exponential time to linear time once their results are memoized. The lru_cache and cache decorators in functools do this for you.

## 22: What does the bisect module do?

The bisect module finds the position where a value should go in a sorted list using binary search, which takes O(log n) comparisons. The bisect.insort function also inserts the value in that position. The insertion itself still moves elements, so for many inserts a different structure may be better.

```python
import bisect

scores = [10, 20, 30]
bisect.insort(scores, 25)
print(scores)  # [10, 20, 25, 30]
```

## 23: What is the heapq module used for?

The heapq module keeps a list in heap order, so the smallest item is always at index 0. Pushing and popping cost O(log n). Use it for priority queues, top-k problems and merging sorted streams.

```python
import heapq

heap = []
for value in [5, 1, 4]:
    heapq.heappush(heap, value)
smallest = heapq.heappop(heap)  # 1
```

## 24: Why does sorted with a key function run faster than a comparison function?

The key function runs once per item, and Python then compares the computed keys with fast native comparisons. A comparison function, passed through cmp_to_key, runs Python code for every pair compared, which is much slower. Prefer key over a comparison function whenever you can.

```python
people = [("Ana", 31), ("Ben", 25)]
by_age = sorted(people, key=lambda person: person[1])
```

## 25: What is Timsort?

Timsort is the sorting algorithm used by list.sort and sorted. It is a stable hybrid of merge sort and insertion sort that finds runs of data that are already ordered. On partly sorted input it does far fewer comparisons than a plain O(n log n) sort. It is also stable, so equal items keep their original order.

## 26: What is the GIL?

The Global Interpreter Lock is a mutex in the default CPython build that lets only one thread run Python bytecode at a time. It keeps reference counting safe without making every object operation thread-safe. The GIL is released during blocking I/O and in many C extensions, so threads can still overlap waiting time.

## 27: Do threads speed up CPU-bound Python code?

In the default GIL build, no. Two threads doing pure Python arithmetic take about as long as one thread doing both jobs, and sometimes longer because of lock handoffs. For CPU-bound work, use multiprocessing, a C extension that releases the GIL, or the free-threaded build of Python 3.14.

## 28: Do threads help with I/O-bound code?

Yes. A thread that waits on a network socket or a disk read releases the GIL, so other threads can run. A pool of threads can make many HTTP requests at the same time with simple blocking code. For very large numbers of connections, asyncio usually scales better because it avoids one thread per connection.

## 29: When should you use multiprocessing?

Use multiprocessing when work is CPU-bound and can be split into independent pieces. Each process has its own interpreter and its own GIL, so the work runs in parallel on several cores. The cost is that data passed between processes must be pickled, and each process uses more memory.

```python
from concurrent.futures import ProcessPoolExecutor

def cube(n):
    return n ** 3

if __name__ == "__main__":
    with ProcessPoolExecutor() as pool:
        print(list(pool.map(cube, range(10))))
```

## 30: What is asyncio, and what problem does it solve?

The asyncio module runs many I/O-bound tasks on one thread using an event loop. A coroutine gives up control at each await, so the loop can run other tasks while one waits for a network reply. It fits servers and clients with many open connections, where most of the time is spent waiting.

## 31: What is the difference between concurrency and parallelism?

Concurrency means several tasks make progress during overlapping time periods, possibly by taking turns on one core. Parallelism means tasks run at the same instant on different cores. Asyncio and threads give concurrency for I/O. Multiprocessing and the free-threaded build can give true parallelism for CPU work.

## 32: What is bytecode caching in Python?

When Python imports a module, it compiles the source to bytecode and stores the result in a `.pyc` file under the `__pycache__` folder. The next import reuses the cached file if the source has not changed. This speeds up startup, but it does not make the code run faster after it has loaded.

## 33: What does the dis module do?

The dis module disassembles a function and prints the bytecode instructions it runs. It helps you see what a line of code costs, for example whether a lookup happens inside a loop. Python 3.14 shows specialized and cached instructions in its output, which reflects the adaptive interpreter.

```python
import dis

def add(a, b):
    return a + b

dis.dis(add)
```

## 34: How does the cost of imports affect performance?

Importing a module runs its top-level code, and heavy packages can take hundreds of milliseconds. This matters for command-line tools and serverless functions that start often. You can use `python -X importtime` to see the time spent on each import, and you can move rarely used imports inside the function that needs them.

## 35: Is an f-string faster than str.format or the percent operator?

Yes, f-strings are usually the fastest option. They compile to direct formatting operations instead of a method call that parses a template at runtime. The difference is small for one string, but it adds up in logs and loops, and f-strings are also the most readable choice.

```python
name, count = "cache", 3
message = f"{name} has {count} items"
```

## 36: Why are built-in functions like sum, min and max faster than a manual loop?

Built-ins such as sum, min and max run their loop in C, so there is no Python bytecode executed per item. The only Python cost is the call itself. Replacing a hand-written accumulation loop with sum is one of the simplest speedups.

## 37: What is vectorization with NumPy?

Vectorization means applying one operation to a whole array at once instead of looping in Python. NumPy runs the operation in compiled code over contiguous memory, which is far faster than a Python loop over the same numbers. Use the array expression instead of a for loop whenever the work is numeric.

```python
import numpy as np

values = np.arange(1_000_000)
scaled = values * 2.5 + 1
```

## 38: What is a ufunc in NumPy?

A ufunc, or universal function, is a NumPy function that works element by element on arrays, such as np.add, np.sqrt and np.exp. It supports broadcasting and can write its result into an existing array with the out parameter. Most arithmetic operators on NumPy arrays call ufuncs underneath.

## 39: What is the buffer protocol and what is memoryview?

The buffer protocol lets an object expose its raw bytes to other code without copying. The memoryview built-in gives a view on those bytes, so you can slice and read large data, such as a bytes object or a NumPy array, with no copy. Writing through a view changes the underlying buffer if it is writable.

```python
data = bytearray(b"hello world")
view = memoryview(data)
chunk = view[0:5]  # no copy of the bytes
```

## 40: When would you use the array module?

The array module stores a sequence of one numeric type in a compact C array. An array of a million 32-bit integers takes about 4 MB, while a list of Python ints takes much more because each int is a separate object. Use it when you need compact storage without adding NumPy as a dependency.

## 41: Why did Python 3.11 get faster than 3.10?

Python 3.11 added the specializing adaptive interpreter, which rewrites bytecode for the types it sees at runtime. It also reduced the cost of Python-to-Python function calls, since they no longer use the C stack in the common case. Many benchmarks ran 10 to 60 percent faster with no code changes.

## 42: What is the specializing adaptive interpreter?

The specializing adaptive interpreter watches how the code runs and replaces general instructions with faster ones for the types it sees, such as an integer addition or an attribute load from an object with a fixed layout. If the assumption breaks, it falls back to the general version. It was introduced in Python 3.11 and is the main reason later versions are faster on ordinary code.

## 43: What is the cost of a shallow copy compared to a deep copy?

A shallow copy with copy.copy or slicing creates a new outer container that points to the same inner objects, so it costs about the size of the outer container. A deep copy with copy.deepcopy walks the whole object graph, creates new objects at every level and handles cycles. Deep copies are often 10 to 100 times slower, so avoid them in hot paths.

## 44: Why are local variables faster than global variables?

Local variables live in a fixed array in the function's frame, so the interpreter reads them by index. Global names are looked up in a dictionary each time. In Python 3.14 the specializing interpreter speeds up both, but locals still give the lower overhead in tight loops.

## 45: What does the slots attribute do in a class?

Setting the slots attribute to a tuple of names tells Python not to create a per-instance dictionary and to store the named attributes in fixed slots. Each instance then uses less memory and attribute access is slightly faster. The trade-off is that you cannot add attributes that are not listed.

```python
class Point:
    __slots__ = ("x", "y")

    def __init__(self, x, y):
        self.x = x
        self.y = y
```

## 46: What is the difference between is and ==, and does it affect speed?

The == operator asks whether two values are equal, and is calls the check whether two names point to the same object. The is check is a pointer comparison, so it is faster. Use is for None, True and False, and use == for values.

## 47: What is the difference between an iterator and a generator?

An iterator is any object with `__next__` and an iterable with `__iter__`. A generator is a kind of iterator that you create with a function that uses yield or with a generator expression. Generators are the easiest way to write a custom iterator, and they keep no more state than the function's locals.

## 48: Is enumerate slower than range(len(...))?

No. The enumerate function is an iterator written in C and gives the index and value together, which is clearer and usually just as fast. Indexing the list inside a range(len(...)) loop adds a lookup on every step.

```python
for index, item in enumerate(["a", "b", "c"]):
    print(index, item)
```

## 49: Is map with a lambda faster than a list comprehension?

Usually not. A lambda is a Python function call for each item, and map has to call it. A list comprehension avoids the extra call in many cases and is easier to read. Use map with a named built-in, such as map(str, values), when the function already exists in C.

## 50: How do you get reliable benchmark numbers?

Run each benchmark several times and take the minimum or median, not one run. Keep other programs quiet, pin the test to the same machine and Python version, and warm up the code before timing it. Compare the results on realistic input sizes, because a fast result on 10 items may not hold for 10 million.

# Moderate Questions (51-100)

## 51: How do you profile only one block of code with cProfile?

Create a `cProfile.Profile` object, call enable before the block and disable after it, then print the stats with pstats. This avoids profiling the whole program and keeps the output focused. You can also use it as a context manager in your own helper.

```python
import cProfile
import pstats

profiler = cProfile.Profile()
profiler.enable()
build_report()  # the code under test
profiler.disable()

stats = pstats.Stats(profiler)
stats.sort_stats("cumtime").print_stats(15)
```

## 52: What is py-spy and when is it better than cProfile?

The py-spy tool is a sampling profiler that attaches to a running Python process by its process ID, so you do not need to change the code or restart it. It reads the stack of the process several times per second, which adds very little overhead. It is the better choice for production-like load, for processes that are already running and for hangs, where cProfile would be intrusive.

```bash
py-spy top --pid 12345
py-spy record --pid 12345 --output profile.svg --duration 30
```

## 53: How do you read a flame graph?

A flame graph shows stacks of function calls over time. Each box is a function, and its width is the share of samples where that function was on the stack. Wide boxes near the top are where the time is spent. Look for wide boxes that are not split into children, because those are the functions doing the work themselves.

## 54: What does scalene add that cProfile does not?

Scalene is a profiler that separates time spent in Python code from time spent in native code, and it reports memory growth and copying per line. It can also show GPU time in some setups. Use it when you need line-level detail and want to know whether a slow line spends its time in the interpreter, in C code or in memory allocation.

```bash
scalene app.py
```

## 55: How do you find a memory leak or growth with tracemalloc?

Call tracemalloc.start early in the program, take a snapshot, run the suspect workload, take a second snapshot and compare them. The comparison lists the source lines whose allocated memory grew the most. Tracing adds overhead and memory of its own, so use it in a test or staging environment.

```python
import tracemalloc

tracemalloc.start()
before = tracemalloc.take_snapshot()
run_workload()
after = tracemalloc.take_snapshot()
for stat in after.compare_to(before, "lineno")[:5]:
    print(stat)
```

## 56: What is the difference between a sampling profiler and a tracing profiler?

A tracing profiler hooks into every function call and return, so it records exact call counts but slows down code with many small calls. A sampling profiler wakes up at a fixed rate and records the current stack, so it has low overhead but gives statistical estimates. cProfile is a tracing profiler, while py-spy is a sampling profiler.

## 57: How do you profile an asyncio application?

Python 3.14 added the asyncio command `python -m asyncio ps PID` to list running tasks and `python -m asyncio pstree PID` to show the tree of waiting tasks in a process. The capture_call_graph and print_call_graph functions can show the call graph of a task from inside the code. Use these to find tasks that wait too long, and use py-spy to find CPU-heavy code that blocks the loop.

## 58: How does functools.cache differ from lru_cache with a maxsize?

The cache decorator is the same as lru_cache with maxsize set to None. It never evicts entries, so it is fast and simple, but its memory grows with the number of distinct inputs. Use it for small input spaces, and use lru_cache with a limit when inputs are unbounded.

## 59: What are the risks of caching function results?

A cache keeps results that may go stale when the underlying data changes, so you need an invalidation rule or a short time to live. Arguments must be hashable, so passing a list means you have to convert it first. Caches also hold references to their arguments, which can keep large objects alive. Only cache pure, deterministic functions unless you have a clear plan for invalidation.

## 60: Why does the chunksize argument matter for multiprocessing pools?

Each task sent to a worker process has a fixed cost for pickling and transfer. With a chunksize of 1, the overhead dominates when the tasks are small. A larger chunksize sends batches of items, which cuts that overhead. Pool.map picks a chunksize automatically, but it can be far from the best value when items vary in cost, so measure a few values.

```python
from multiprocessing import Pool

def work(n):
    return n * n

if __name__ == "__main__":
    with Pool() as pool:
        results = pool.map(work, range(100_000), chunksize=1_000)
```

## 61: How do you share a large array between processes without copying it?

Use multiprocessing.shared_memory to create a block of memory that several processes can map by name. Wrap it with a NumPy array in each process, and only send the name and the shape through the queue. This avoids pickling a large array for every task.

```python
from multiprocessing import shared_memory
import numpy as np

shm = shared_memory.SharedMemory(create=True, size=8 * 1_000)
arr = np.ndarray((1_000,), dtype=np.float64, buffer=shm.buf)
arr[:] = 1.0
# another process attaches with shared_memory.SharedMemory(name=shm.name)
```

## 62: When is ThreadPoolExecutor the right choice?

ThreadPoolExecutor fits blocking I/O that uses a library without async support, such as a database driver or a file-based SDK. The threads release the GIL while they wait, so many calls overlap. It is also a good way to run a few blocking calls from an otherwise simple program. For CPU work it does not help in the default build.

## 63: What is the difference between asyncio.gather and TaskGroup?

The asyncio.gather function runs several awaitables and returns their results, but when one fails, the others keep running unless you cancel them yourself. The TaskGroup class, added in Python 3.11, cancels the remaining tasks when one raises an error and waits for all of them to finish before the block exits. Prefer TaskGroup for new code.

```python
import asyncio

async def fetch(name):
    await asyncio.sleep(0.1)
    return name

async def main():
    async with asyncio.TaskGroup() as group:
        first = group.create_task(fetch("a"))
        second = group.create_task(fetch("b"))
    print(first.result(), second.result())

asyncio.run(main())
```

## 64: How do you call blocking code from asyncio without blocking the loop?

Use asyncio.to_thread to run a regular function in a worker thread and await its result. The event loop keeps serving other tasks while the thread runs. This is a quick fix for a library that has no async API, but a true async client is better for many concurrent calls.

```python
import asyncio
import time

def slow_lookup(key):
    time.sleep(0.5)
    return key.upper()

async def main():
    result = await asyncio.to_thread(slow_lookup, "abc")
    print(result)

asyncio.run(main())
```

## 65: What does uvloop change, and how do you enable it?

The uvloop package provides an event loop written in Cython on top of libuv, the library that Node.js uses. It is often 2 to 4 times faster than the default asyncio loop for network-heavy code. Enable it by passing its factory to asyncio.run, which is supported from Python 3.12 on.

```python
import asyncio
import uvloop

async def main():
    await asyncio.sleep(0)

asyncio.run(main(), loop_factory=uvloop.new_event_loop)
```

## 66: Why should you reuse an HTTP client instead of creating one per request?

A client object holds a connection pool, so reusing it keeps TCP and TLS connections open for the next request. Creating a client for each request pays for a new TCP and TLS handshake every time, which can add tens of milliseconds. Create one `httpx.AsyncClient` or `aiohttp.ClientSession` for the application's lifetime and close it at shutdown.

## 67: How does a database connection pool improve performance?

Opening a database connection takes a network round trip and an authentication step, which is slow compared with a query. A pool keeps a set of open connections and hands them out on demand. Size the pool to what the database can handle, because too many connections make the database itself slower. SQLAlchemy and most drivers create pools for you.

## 68: What is the N+1 query problem?

The N+1 problem happens when code runs one query to fetch a list of rows, then one more query for each row to fetch related data. Fifty posts with their authors become 51 queries instead of two or one. It is one of the most common causes of slow web pages, and it hides in loops that touch relations.

## 69: How do select_related and prefetch_related differ in Django?

The select_related method follows a forward foreign key or one-to-one relation with a SQL join, so related rows come back in the same query. The prefetch_related method runs a separate query for many-to-many and reverse foreign key relations, then joins the results in Python. Use select_related for single related objects and prefetch_related for collections.

```python
posts = Post.objects.select_related("author").prefetch_related("tags")
```

## 70: How do only and defer reduce Django query cost?

The only method loads just the named fields, and defer skips the named fields and loads them later if you touch them. Smaller rows mean less data sent over the network and less memory on the server. Using them is helpful for large text or JSON columns that a list page does not need. Accessing a deferred field later causes an extra query for each row, so check that the code does not do that in a loop.

## 71: How does iterator help with large Django querysets?

A normal queryset loads all matching rows into a cache the first time you evaluate it. Calling iterator streams the rows from the database cursor in chunks, so memory stays flat. Use it when you only read each row once and do not need prefetch_related, which the iterator call disables.

```python
for order in Order.objects.filter(status="paid").iterator(chunk_size=2_000):
    export(order)
```

## 72: Why use bulk_create and bulk_update in Django?

The bulk_create method inserts many rows in one or a few SQL statements, instead of one INSERT per object. The bulk_update method does the same for changes to existing rows. Model save signals do not fire for these methods, so run that logic yourself when you need it.

## 73: What does Django's cache framework give you for performance?

Django provides a cache API with backends for Redis, Memcached, the database and local memory. You can cache whole views, template fragments or the result of an expensive function. Pick Redis or Memcached when several servers share a cache, because local memory is separate for each process.

```python
from django.core.cache import cache

def top_products():
    data = cache.get("top_products")
    if data is None:
        data = compute_top_products()
        cache.set("top_products", data, timeout=300)
    return data
```

## 74: How does FastAPI run def endpoints compared with async def endpoints?

A plain def endpoint runs in a worker thread from a thread pool, so blocking code inside it does not stop the event loop. An async def endpoint runs on the event loop, so any blocking call inside it, such as time.sleep or a synchronous database query, stops every other request until it finishes. Use async def only when every call inside it is awaitable.

## 75: How do server workers affect throughput?

A Python process runs one interpreter with one GIL, so several worker processes are needed to use several cores for CPU work. Uvicorn can start multiple workers, and Gunicorn is often used with the Uvicorn worker class to manage them. Keep the number of workers near the number of CPU cores for CPU-heavy apps, and add more async concurrency inside each worker for I/O-heavy apps.

## 76: What does gc.freeze do for long-running servers?

The gc.freeze function moves all objects that exist at the moment of the call into a permanent generation that the collector ignores. If a server loads a large set of configuration or model objects at startup, a full collection then skips them, which shortens pauses. Call it after the startup code has finished and before the server takes traffic.

```python
import gc

load_large_config()
gc.freeze()
```

## 77: How do the garbage collector thresholds affect speed?

CPython runs a generational collector that scans young objects often and old objects rarely. The thresholds, read with gc.get_threshold, set how many allocations trigger a scan of each generation. Raising the first threshold can reduce collector work in allocation-heavy code, but it also lets cyclic garbage stay in memory longer. Change these values only after you measure a gain.

## 78: How do orjson and msgspec compare with the json module?

The json module is in the standard library, but it is slower and creates more intermediate objects. The orjson package is a Rust-based library that serializes to bytes and is often several times faster, with some differences in types it accepts. The msgspec library adds fast typed encoding and decoding for structs. Pick one after benchmarking with your real payloads.

```python
import orjson

payload = {"id": 1, "tags": ["a", "b"]}
raw = orjson.dumps(payload)
data = orjson.loads(raw)
```

## 79: Why should you compile regular expressions once?

Calling re.compile once at module level saves the cost of parsing the pattern on each use. The re module also caches recently used patterns, but that cache is limited and adds a lookup. A compiled pattern object is also easier to read because its name shows the intent.

```python
import re

EMAIL = re.compile(r"[^@\s]+@[^@\s]+\.[^@\s]+")

def is_email(text):
    return EMAIL.fullmatch(text) is not None
```

## 80: How do you process a huge JSON or CSV file without loading it all?

For CSV, the csv.reader and csv.DictReader classes read one row at a time from an open file. For JSON, load the whole file only when it fits in memory. For large JSON arrays, use a streaming parser such as ijson, which yields items as it reads them. Stream from input to output so memory stays flat.

```python
import csv

with open("sales.csv", newline="", encoding="utf-8") as src:
    total = 0.0
    for row in csv.DictReader(src):
        total += float(row["amount"])
```

## 81: What is a generator pipeline and why is it useful?

A generator pipeline chains generator functions, so each stage pulls one item from the stage before it. Only one item is in flight at a time, so memory use stays small even for huge inputs. The pipeline also lets you stop early, because nothing after the last consumed item runs.

```python
def read_lines(path):
    with open(path, encoding="utf-8") as file:
        yield from file

def non_empty(lines):
    return (line for line in lines if line.strip())

for line in non_empty(read_lines("app.log")):
    process(line)
```

## 82: How does buffering affect file I/O speed?

Each unbuffered read or write makes a system call, which is slow when it happens for every byte. Python's open function uses a buffer by default, so small reads and writes are batched. Use a larger buffer size for big sequential files, and read or write in blocks instead of byte by byte.

```python
with open("large.bin", "rb", buffering=1024 * 1024) as file:
    while block := file.read(1024 * 1024):
        handle(block)
```

## 83: How do you keep logging from slowing down hot code?

Pass arguments to the logger instead of formatting the string yourself, so the message is built only when the level is enabled. Guard expensive arguments with logger.isEnabledFor, or call logger.debug only where needed. An f-string inside a debug call runs even when debug logging is off.

```python
logger.debug("loaded %d rows from %s", count, path)  # formatted only if enabled
```

## 84: What does dataclass with slots=True change?

The slots=True option of the dataclass decorator, added in Python 3.10, generates a class with the slots attribute. Instances then have no per-instance dictionary, which cuts memory use and makes attribute access a little faster. The class is a regular dataclass otherwise, so you keep the same fields, defaults and equality.

```python
from dataclasses import dataclass

@dataclass(slots=True)
class Reading:
    sensor: str
    value: float
```

## 85: What does itertools.batched do?

The itertools.batched function, added in Python 3.12, splits an iterable into tuples of a fixed size, and the last batch may be shorter. It works on any iterable and does not need the data in a list first. It is a clean way to send rows to a database or an API in chunks.

```python
from itertools import batched

for chunk in batched(range(7), 3):
    print(chunk)  # (0, 1, 2), (3, 4, 5), (6,)
```

## 86: Why is iterrows slow in pandas, and what should you use instead?

The iterrows method builds a new Series object for each row and runs Python code per row, which is slow on large frames. Vectorized column operations, such as df["total"] = df["price"] * df["qty"], run the work in compiled code over whole columns. Use apply only when no vectorized form exists, because it still calls Python once per row.

## 87: What is broadcasting in NumPy?

Broadcasting lets NumPy combine arrays of different shapes by stretching the dimensions of size 1, without copying the data. A row vector added to a matrix adds the vector to every row. Broadcasting lets you write the math as one expression, which is faster and shorter than nested loops.

```python
import numpy as np

matrix = np.ones((3, 4))
row = np.arange(4)
result = matrix + row  # row is applied to each of the three rows
```

## 88: How do NumPy views and copies affect performance?

A basic slice returns a view that shares memory with the original array, so it costs almost nothing. Fancy indexing with a list or a boolean mask returns a copy, which costs memory and time. Check whether a result shares memory with `np.shares_memory`, and avoid copying a large array inside a loop.

## 89: Why does memory layout matter for NumPy speed?

NumPy stores arrays in contiguous memory in C order by default, so row-wise operations read memory in order. Operations that walk down columns jump across memory and cause cache misses. Choose the axis order that matches the loop direction, and use np.ascontiguousarray before heavy column work.

## 90: When would you reach for Numba?

Numba compiles a subset of Python and NumPy code to machine code when you decorate a function with njit. It helps with loops over arrays that cannot be written as one NumPy expression, such as a numerical simulation with branching. The first call pays the compile cost, and the code must use the supported types.

```python
from numba import njit

@njit
def running_sum(values):
    total = 0.0
    out = 0.0
    for v in values:
        total += v
        out += total
    return out
```

## 91: How do set operations compare with loops over lists?

Set intersection, union and difference run in C and use the hash table, so they are much faster than nested loops that check membership in a list. The intersection of two sets with a million items each takes a fraction of the time of the equivalent double loop. Use sets whenever order does not matter and items are hashable.

## 92: Are string methods faster than regular expressions for simple tasks?

Often, yes. Methods such as startswith, endswith, split and replace run in C with no pattern compilation, so they are a good choice for fixed text. Regular expressions are better when you need patterns or captures. Test both with timeit on your inputs, because the answer depends on the pattern.

## 93: Is it faster to use exceptions or checks in a loop?

Python follows an EAFP style, which means try first and handle the exception. When the exception is rare, a try block costs almost nothing in Python 3.11 and later, because the cost is paid only when an error is raised. When errors are common, a cheap check such as `if key in mapping` is faster than raising and catching many exceptions.

## 94: How much does a property cost compared with a plain attribute?

A property runs a Python function on each read, so it costs a function call, while a plain attribute is a direct slot or dictionary read. In a hot loop, that difference can be noticeable. Use a plain attribute for simple values, and a property when you need validation or computed values that are read rarely.

## 95: What does sys.setswitchinterval control, and when does it matter?

The sys.setswitchinterval function sets how long a thread in the default build runs before it asks the GIL to switch to another waiting thread. The default is 5 milliseconds. Lowering it can improve latency for I/O threads when a CPU thread holds the GIL, but it adds switching overhead. Change it only after measuring thread latency.

## 96: How do you find slow SQL queries from a Python app?

Log the SQL that the ORM sends and time each query, for example with SQLAlchemy event hooks or Django's logging of database queries. For a suspect query, run EXPLAIN ANALYZE in the database to see the plan and the time. Django Debug Toolbar shows the number of queries and their duration for each request in development.

## 97: When should you choose a dict over a dataclass in a hot path?

A plain dict is built by a single C call and needs no class lookup, so creating many small records can be faster than creating dataclass instances. A dataclass with slots is close in speed and adds names, types and methods. For a hot path that builds millions of records, benchmark both. For everything else, pick the dataclass for clarity.

## 98: How do HTTP caching headers reduce load on a Python web app?

The Cache-Control header tells browsers and proxies how long a response can be reused, and an ETag lets the client ask whether its copy is still valid. When the server answers 304 Not Modified, it skips sending the body. In Django and FastAPI you set these headers on responses, and a CDN or reverse proxy can serve the cached copy without reaching Python at all.

## 99: Why is printing inside a loop slow?

The print function writes to sys.stdout, which may be a terminal or a pipe with line buffering, so each call can cause a system call. Printing a million lines can take far longer than the work itself. Collect the output and write it once with sys.stdout.write, or write to a file with a large buffer.

## 100: How do you load test a Python web service?

Use a load tool such as Locust, k6 or wrk against a staging copy of the service with realistic data and traffic. Track requests per second, the error rate and latency percentiles such as p95 and p99, not only the average. Increase the load in steps to find the point where latency rises sharply, and watch CPU, memory and database connections during the test.

# Advanced Questions (101-150)

## 101: What is the free-threaded build, and how do you check which build is running?

The free-threaded build is a CPython variant compiled without the GIL, so threads can run Python code in parallel. It was introduced in Python 3.13 as experimental and became officially supported in Python 3.14 under PEP 779. Python 3.14 still ships the GIL build as the default. To check, read `sysconfig.get_config_var("Py_GIL_DISABLED")`, which is 1 in the free-threaded build, and call `sys._is_gil_enabled()` to see whether the GIL is active at runtime.

```python
import sys
import sysconfig

print("free-threaded build:", bool(sysconfig.get_config_var("Py_GIL_DISABLED")))
print("GIL enabled:", sys._is_gil_enabled())
```

## 102: How do you turn the GIL on or off in the free-threaded build?

The PYTHON_GIL environment variable and the `-X gil` option control whether the GIL is used. Setting `PYTHON_GIL=0` or `-X gil=0` runs the free-threaded build without the GIL, and `PYTHON_GIL=1` turns it back on. Importing a C extension that does not declare support for free-threading can also re-enable the GIL at runtime, with a warning. Check `sys._is_gil_enabled()` after startup to confirm the state.

## 103: Why is the free-threaded build slower on single-threaded code?

Removing the GIL means objects need protection from concurrent access, so the free-threaded build uses per-object locks and a different reference counting scheme. Python 3.14 reduced the cost, and the specializing interpreter is enabled in this build too. The remaining single-threaded overhead is roughly 5 to 10 percent, depending on the platform and compiler. Benchmark your workload on both builds before you switch.

## 104: What is biased reference counting?

Biased reference counting is the scheme the free-threaded build uses to keep reference counts correct without a lock on every increment. Each object has an owning thread, which updates a fast local count without atomic operations. Other threads update a shared count with atomic operations, and the object is freed when both counts reach zero. Most objects are touched by one thread at a time, so the common path stays cheap.

## 105: What does the immortal object change (PEP 683) add?

Immortal objects, introduced in Python 3.12, are objects whose reference count is never changed, such as None, True, small integers and interned strings. Because the count never changes, many threads can share these objects without writing to the same memory. This reduces cache contention, and it is one of the reasons the free-threaded build can scale. It also means that these objects are never freed.

## 106: How does the specializing interpreter use inline caches?

Each bytecode instruction has space next to it for a cache that stores data from earlier runs, such as the type of an operand or the position of an attribute in an object's layout. When the cached type matches again, the instruction takes the fast path without a full lookup. Specialization is triggered after the code runs enough times, and a miss sends the instruction back to a generic form.

## 107: What is the copy-and-patch JIT (PEP 744), and what is its status in Python 3.14?

PEP 744 describes a JIT that builds machine code by copying pre-compiled templates for each micro-operation and patching in the operands. It is a small, simple compiler that builds on the same micro-operations as the interpreter. In Python 3.14 the JIT is still experimental and off by default. The official macOS and Windows binaries include it, and you turn it on with the PYTHON_JIT=1 environment variable.

## 108: How do you build CPython with the JIT, and what does it give you today?

Compile CPython from source with the `--enable-experimental-jit` configure option, and run it with `PYTHON_JIT=1` to turn it on. Official binaries from python.org include the JIT, so you can enable it with the environment variable alone. The speed gain depends on the workload, and for many programs it is small. The free-threaded build does not support the JIT, so the two features cannot be combined in 3.14.

## 109: What does PEP 836 propose for the JIT?

PEP 836 describes a plan to move the JIT from experimental to a supported part of CPython, with work on its design, testing and the criteria for supported status. Read the current PEP and the What's New page for your release before depending on the JIT in production. Until the status changes, treat it as an opt-in tool for benchmarking.

## 110: What is the tail-calling interpreter, and how do you enable it?

The tail-calling interpreter is an alternative interpreter loop in which small C functions call each other for each opcode, instead of using one large switch statement. Modern compilers can turn these calls into jumps, which helps the CPU predict branches better. Python 3.14 enables it with the `--with-tail-call-interp` configure option, and it needs Clang 19 or newer on x86-64 or AArch64. Preliminary results show a geometric mean speedup of about 3 to 5 percent.

## 111: What happened to the incremental garbage collector in Python 3.14?

Python 3.14.0 through 3.14.4 shipped an incremental cycle collector that worked on an increment of the old generation along with the young one. Reports of significant memory pressure in production led the project to revert it to the generational collector from 3.13 in Python 3.14.5. When you tune GC behavior, check the patch level of your interpreter first.

## 112: How does PyPy's tracing JIT differ from CPython's approach?

PyPy records the traces of frequently executed loops and compiles them into machine code with type specialization and inlining across function calls. This makes long-running pure Python loops much faster, often several times faster than CPython. CPython's approach is a specializing interpreter with a smaller JIT on top, so its gains are more modest but its C API support is complete.

## 113: When does PyPy help, and when does it hurt?

PyPy helps with long-running pure Python code that has hot loops and object-heavy logic, such as a simulation or a parser. It can hurt with code that depends on C extensions, because calls through the compatibility layer are slower, and with short programs, because the JIT needs time to warm up. Test your full dependency set on PyPy before deciding, because some packages with native code may not install.

## 114: What does Cython add, and how do typed declarations speed up code?

Cython compiles a Python-like language to C, which then compiles to a native extension module. Typed declarations such as `cdef int i` let the C compiler use machine integers and avoid Python object checks on each operation. A loop over typed variables can run tens of times faster than the same loop in pure Python. Cython also lets you release the GIL with a `with nogil` block.

```python
# counter.pyx
def count_below(int limit):
    cdef long total = 0
    cdef int i
    for i in range(limit):
        total += i
    return total
```

## 115: How do ctypes and cffi compare with writing a C extension?

Both let Python call a shared library without a separate build step for Python bindings. The ctypes module is in the standard library and uses C types and function signatures you write in Python. The cffi package reads C declarations and is usually faster to call than ctypes. A hand-written C extension, or one generated by Cython or PyO3, gives the lowest per-call overhead and can take Python objects directly.

## 116: What is PyO3, and why would you write an extension in Rust?

PyO3 is a Rust library and toolchain for building Python extension modules. It gives memory safety and strong typing for the native part, and tools such as maturin build wheels for several platforms. Rust is a good fit for CPU-heavy parsing or numerical code that needs safety guarantees. Crossing the boundary still costs something, so move whole loops across it rather than many small calls.

## 117: Why does releasing the GIL in a C extension matter?

A C extension can hold the GIL during its work, which blocks every other Python thread for that time. Releasing it around pure native work, with macros such as Py_BEGIN_ALLOW_THREADS and Py_END_ALLOW_THREADS, lets other threads run in parallel. NumPy and many compression libraries do this, which is why thread pools can speed up their calls. Never touch Python objects while the GIL is released.

## 118: What is the stable ABI, and does using it cost performance?

The stable ABI, also called abi3 in the wheel tag, is a subset of the C API that is binary compatible across Python 3 versions. A single wheel built for abi3 works on several interpreter versions, which simplifies distribution. The limited API hides some internals, so a few fast paths are not available, and a small slowdown in hot code is possible. Choose it when the distribution benefit outweighs that cost.

## 119: How do subinterpreters differ from threads?

A subinterpreter has its own module dictionaries, its own imports and, since PEP 684 in Python 3.12, its own GIL. Threads inside one interpreter share all objects and the single GIL in the default build. Subinterpreters can run CPU-bound Python in parallel without the multiprocessing cost of pickling, but they must pass data through a channel because they do not share Python objects freely.

## 120: What does concurrent.interpreters provide in Python 3.14?

The concurrent.interpreters module, defined in PEP 734, exposes subinterpreters to Python code with an interface similar to threads. You create an interpreter, run code in it and send objects through supported channels. Startup is slower than a thread and memory use per interpreter is higher, and only a few object types can cross the boundary without copying. The companion concurrent.futures.InterpreterPoolExecutor offers a pool interface.

## 121: How does InterpreterPoolExecutor compare with ProcessPoolExecutor?

The InterpreterPoolExecutor runs tasks in subinterpreters inside one process, so it avoids starting new operating system processes. Its startup and memory costs are usually lower than for processes, and data transfer uses a cheaper path for some types. Third-party extension modules may not yet support multiple interpreters, so process pools remain the safe default for CPU work with mixed dependencies.

## 122: How much memory does a Python object use, and how do you cut it?

Every Python object has a header with a reference count and a type pointer, so a small object takes far more memory than its value. An instance of an ordinary class also has a dictionary unless the class uses the slots attribute. Storing large numeric data in an array, a NumPy array or a structured layout avoids a separate object per value. Measure with tracemalloc or a per-object estimator, because sys.getsizeof misses the referenced parts.

## 123: What does the key-sharing dictionary optimization do?

CPython shares the key layout of instance dictionaries across instances of the same class, so the keys are stored once and each instance keeps only its values. This makes instances with the same attribute names smaller and faster to create. Setting the same attributes in the same order in `__init__` keeps the sharing working, which is one more reason to set every attribute there.

## 124: How does the pymalloc allocator affect memory use?

Python allocates small objects, up to 512 bytes, from pools and arenas managed by pymalloc. Freed memory returns to these arenas, but an arena can only be released to the operating system when all of its blocks are free. A long-running process with mixed object lifetimes can keep high resident memory after a burst, even though the Python objects are gone. Restarting workers on a schedule is a common mitigation.

## 125: How do small integer caching and string interning affect memory?

CPython keeps preallocated objects for integers from -5 to 256, so arithmetic that produces these values does not allocate. Identifier-like string literals are interned, which means equal names share one object. These are CPython implementation details, so your memory estimates should not assume them. Do not rely on `is` to compare numbers or strings in your own logic.

## 126: What does PEP 768 add for profiling a running process in Python 3.14?

PEP 768 adds a safe interface for attaching to a running Python process and running code in it, exposed as sys.remote_exec. Debuggers and profilers can inject code without the unsafe ptrace-style tricks many tools relied on before. The target process still has to allow remote debugging through its settings or a flag. This lets tools sample or inspect a live service in a supported way.

## 127: How does sys.monitoring help build low-overhead tools?

The sys.monitoring API, introduced in Python 3.12 under PEP 669, lets a tool register callbacks for specific events such as calls, returns and line execution, and enable each event only for the code it needs. It replaces the older settrace and setprofile hooks, which cost time on every event. Coverage and some profilers use it to keep the overhead of instrumentation low.

## 128: How do you profile Python code with perf on Linux?

Python 3.12 and later can emit perf trampolines, which give the Linux perf tool names for Python frames. Start the interpreter with `PYTHONPERFSUPPORT=1` or `-X perf`, then record with `perf record -F 999 -g -- python3 app.py` and view the report. The trace shows both C and Python frames, which helps when time is spent in native extension code.

```bash
PYTHONPERFSUPPORT=1 perf record -F 999 -g -- python3 app.py
perf report
```

## 129: What does the eager task factory do?

The eager task factory, added in Python 3.12 as asyncio.eager_task_factory, starts a task's coroutine immediately in the current call instead of scheduling it for the next loop iteration. If the coroutine finishes without waiting, the task completes right away and the scheduling cost is avoided. You install it on the loop with `loop.set_task_factory`. It helps workloads that create many short tasks, and it changes ordering, so test your code after enabling it.

## 130: How does the asyncio event loop run callbacks, and why does blocking code hurt latency?

The event loop waits on the operating system selector for ready sockets and timers, then runs each ready callback until it yields. A coroutine that calls a blocking function holds the thread, so no other task runs until the call returns. Latency for all requests then rises to the length of the longest blocking call. Watch for long synchronous calls with asyncio debug mode, which warns about slow callbacks.

## 131: How do you keep asyncio from overloading a downstream service?

Use a bounded concurrency limit, such as an asyncio.Semaphore or a worker pool of fixed size, so only a set number of requests run at once. Without a limit, asyncio will start thousands of requests and the downstream service may time out or throttle you. Combine the limit with timeouts and retries with backoff so slow responses do not pile up.

```python
import asyncio

limit = asyncio.Semaphore(20)

async def fetch(client, url):
    async with limit:
        return await client.get(url)
```

## 132: How does pickle protocol 5 reduce copying for large data?

Protocol 5, added in Python 3.8, supports out-of-band buffers through the buffer_callback parameter. You have to ask for it with `protocol=5`, because the default protocol is lower. Large byte buffers, such as NumPy arrays, are passed by reference to a callback instead of being copied into the pickle stream. The receiving side passes the buffers back in, so a transfer can avoid one full copy of the data. Multiprocessing and some libraries use this path for large arrays.

## 133: How do object dictionaries interact with slots in memory-heavy classes?

A class with the slots attribute has no instance dictionary, so each instance stores only its listed attributes. A class without slots pays for the dictionary as well, even when the instance has few attributes. Slots are the simplest memory fix, but they block dynamic attributes and can complicate pickling in some older code. Use `dataclass(slots=True)` when you want the same saving with less boilerplate.

## 134: What does a Django async view cost compared with a sync view?

An async Django view runs on the ASGI event loop, which helps when it waits on many external calls. Django ORM calls are still synchronous in most versions, so each query inside an async view has to be wrapped with sync_to_async, and that adds thread hops. A sync view under a threaded server is often just as fast for database-heavy pages. Choose async for fan-out to external APIs, not for simple CRUD.

## 135: How do you batch database or API calls in async GraphQL resolvers?

Use a DataLoader pattern: collect the keys that resolvers ask for within one event loop tick, then fetch them in one batched call and resolve each waiting future with its result. This turns the N+1 pattern into a single batch per level of the query. The strawberry-graphql library ships a DataLoader class, and you can write a small version with asyncio futures if you use another framework.

## 136: Why is pyperf better than timeit for benchmarks?

The pyperf toolkit runs benchmarks in several worker processes, calibrates the loop count, and reports the mean and standard deviation of many samples. It accounts for warm-up and for noise between processes, which timeit does not. Use `python -m pyperf timeit` for a quick microbenchmark and the full pyperf API for a result you plan to publish or compare across versions.

## 137: How does Python integer arithmetic affect performance?

Python integers have arbitrary precision, so they grow in size as needed, and each arithmetic operation on large values allocates a new object. Multiplying two huge numbers is much slower than multiplying two 64-bit machine integers in NumPy. For exact decimal arithmetic the standard decimal module is correct but slower, so keep it to money-type logic and use vectorized floats for analysis.

## 138: What is hash randomization, and why does it matter for dict performance?

CPython randomizes the hash seed for strings and bytes at startup, which protects servers from hash flooding attacks where an attacker sends keys that all collide. A collision-heavy dict becomes slow with O(n) lookups. The PYTHONHASHSEED variable can fix the seed for reproducible tests, but leaving it fixed in production exposes you to flooding. Keep the default in servers and set the seed only in tests.

## 139: How does the recursion limit affect performance?

Python limits recursion depth with sys.getrecursionlimit to protect the C stack. Deep recursion is slow and can crash the interpreter when the limit is raised too high. Python 3.12 and later separate the pure Python recursion limit from the C recursion limit. Rewrite deep recursion as a loop with an explicit stack for production code.

## 140: What is CPU affinity and why does it matter for Python workers?

CPU affinity is the set of cores a process is allowed to run on, and it can be set with taskset on Linux or os.sched_setaffinity in Python. Pinning workers to cores can reduce cache misses and scheduler movement, which helps latency-sensitive services. On multi-socket machines, keeping a worker's memory and cores on the same NUMA node avoids slow cross-socket access. Measure before pinning, because pinning can also leave cores idle.

## 141: How do you choose between threads, processes and asyncio for a mixed pipeline?

Split the pipeline by the kind of work each stage does. Use asyncio for stages that mostly wait on network calls, a process pool for CPU-heavy transforms, and threads or a thread pool for blocking libraries with no async version. Connect the stages with bounded queues so a slow stage applies backpressure instead of letting memory grow. Measure each stage separately before choosing the final design.

## 142: How does the free-threaded build change thread safety for shared containers?

In the free-threaded build, built-in containers such as list and dict use internal locks so single operations do not corrupt memory. A compound operation that reads and then writes, such as checking a key and then setting it, is still a race condition. Protect it with your own lock or use an atomic pattern. Do not assume that list.append from several threads gives an ordering guarantee across your logic.

## 143: How do you diagnose a latency spike caused by garbage collection?

Register a callback with gc.callbacks to record the start and stop of each collection, the generation and the time spent. Compare the timestamps with the slow requests, and check gc.get_stats for the number of collections per generation. If the pauses line up with spikes, look for reference cycles that create garbage and for large objects that the collector scans often. Freezing startup objects or breaking cycles usually fixes it.

## 144: How do you detect a slow memory leak in a long-running service?

Export the process resident memory over time and watch the trend across hours of traffic, not minutes. Take tracemalloc snapshots at intervals, compare them, and read the top growing source lines. Look for caches without a bound, global lists that keep appending and objects held by closures or exception tracebacks. Confirm the fix by checking that the trend flattens under the same load.

## 145: A CPU-bound image resize endpoint in FastAPI is slow under load. How do you fix it?

First profile the endpoint with py-spy under load to confirm that the resize code is the cost, not the upload. Move the resize to a process pool, or to a separate worker queue such as Celery or RQ, so the event loop and the request workers stay free. Use a native library such as Pillow with its C code, or pyvips, and limit concurrency to the number of cores. Return a job ID when the work is slow, and let the client poll.

## 146: You need to make 1,000 HTTP calls and parse each response on a 4-core machine. Which design do you choose?

The calls are I/O-bound, so use asyncio with an HTTP client that keeps a connection pool, and cap the number of requests in flight at about 50 with a semaphore. The parsing is CPU work, so if it is heavy, send the raw bodies to a process pool of about four workers. Keep the two stages connected with a bounded queue. Measure the throughput and the time spent in parsing to confirm the balance.

## 147: A NumPy function is slower on the free-threaded build. How do you diagnose it?

First check whether NumPy and the other compiled dependencies are built for free-threading, because a wheel without support can re-enable the GIL and run on the slow path. Confirm with `sys._is_gil_enabled()`. Then benchmark single-threaded code on both builds to measure the base overhead, and benchmark the parallel version to see whether threads scale. If the single-threaded gap is the same as the known overhead, the problem is in the workload, not the build.

## 148: A pandas aggregation over 50 million rows runs out of memory. What options do you have?

Start by using smaller dtypes, such as category for repeated strings and int32 or float32 where precision allows, and load only the needed columns. Process the file in chunks with read_csv and chunksize when the operation can be combined across chunks. For larger data, consider Polars with lazy evaluation, or DuckDB, which runs SQL over Parquet and CSV files without loading everything into memory.

```python
import pandas as pd

df = pd.read_csv(
    "events.csv",
    usecols=["user_id", "amount", "country"],
    dtype={"user_id": "int32", "amount": "float32", "country": "category"},
)
```

## 149: How do you set a performance plan and SLO for an API migration to Python 3.14?

Define the SLOs first, such as p95 latency and throughput at a target load, and measure the current service on the same hardware. Run the test suite and the load test on Python 3.14 in staging, with the same dependency versions, and compare the numbers. Test the JIT and the free-threaded build only as separate experiments, because each has its own compatibility and overhead. Roll out behind a canary, watch the SLOs, and keep the old version ready for rollback.

## 150: When would you choose PyPy, Cython or a Rust extension over optimizing the Python code first?

Optimize the Python first, because algorithm changes, caching, batching and the right built-in usually give the biggest gains with no new build step. Choose Cython or a Rust extension when a small, stable kernel dominates the profile and NumPy cannot express it. Consider PyPy when the whole workload is long-running pure Python and its dependencies run on it. Each option adds build, deploy and debugging cost, so the profile should justify it.
