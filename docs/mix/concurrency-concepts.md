# Concurrency Concepts (Threads, Locks, Race Conditions) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers on concurrency: processes and threads, locks, race conditions, deadlocks, atomics, memory models, the event loop, actors and distributed locks. The questions are split into 50 easy, 50 moderate and 50 advanced. Code examples use Node.js 22 or later, with `worker_threads`, `SharedArrayBuffer`, `Atomics` and the built-in async APIs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a process?](#1-what-is-a-process)
- [2: What is a thread?](#2-what-is-a-thread)
- [3: What is the difference between a process and a thread?](#3-what-is-the-difference-between-a-process-and-a-thread)
- [4: What is concurrency?](#4-what-is-concurrency)
- [5: What is parallelism?](#5-what-is-parallelism)
- [6: What is the difference between concurrency and parallelism?](#6-what-is-the-difference-between-concurrency-and-parallelism)
- [7: What is a race condition?](#7-what-is-a-race-condition)
- [8: What is a critical section?](#8-what-is-a-critical-section)
- [9: What is a mutex?](#9-what-is-a-mutex)
- [10: What is a semaphore?](#10-what-is-a-semaphore)
- [11: What is the difference between a mutex and a semaphore?](#11-what-is-the-difference-between-a-mutex-and-a-semaphore)
- [12: What is a counting semaphore and when do you use one?](#12-what-is-a-counting-semaphore-and-when-do-you-use-one)
- [13: What is a deadlock?](#13-what-is-a-deadlock)
- [14: What are the four conditions for a deadlock?](#14-what-are-the-four-conditions-for-a-deadlock)
- [15: What is livelock?](#15-what-is-livelock)
- [16: What is starvation?](#16-what-is-starvation)
- [17: What is an atomic operation?](#17-what-is-an-atomic-operation)
- [18: What is a lock?](#18-what-is-a-lock)
- [19: What is a spinlock?](#19-what-is-a-spinlock)
- [20: What is a read-write lock?](#20-what-is-a-read-write-lock)
- [21: What is a condition variable?](#21-what-is-a-condition-variable)
- [22: What is a memory barrier or fence?](#22-what-is-a-memory-barrier-or-fence)
- [23: What is thread safety?](#23-what-is-thread-safety)
- [24: What is the event loop in Node.js?](#24-what-is-the-event-loop-in-nodejs)
- [25: What is the difference between synchronous and asynchronous code?](#25-what-is-the-difference-between-synchronous-and-asynchronous-code)
- [26: Is JavaScript single-threaded?](#26-is-javascript-single-threaded)
- [27: What is a worker thread in Node.js?](#27-what-is-a-worker-thread-in-nodejs)
- [28: What is the difference between worker_threads and child_process?](#28-what-is-the-difference-between-worker_threads-and-child_process)
- [29: Does Promise.all run tasks in parallel?](#29-does-promiseall-run-tasks-in-parallel)
- [30: What is the difference between microtasks and macrotasks?](#30-what-is-the-difference-between-microtasks-and-macrotasks)
- [31: What is the libuv thread pool?](#31-what-is-the-libuv-thread-pool)
- [32: What is shared memory?](#32-what-is-shared-memory)
- [33: What is a data race?](#33-what-is-a-data-race)
- [34: What is the difference between a data race and a race condition?](#34-what-is-the-difference-between-a-data-race-and-a-race-condition)
- [35: What is context switching?](#35-what-is-context-switching)
- [36: What is the difference between preemptive and cooperative multitasking?](#36-what-is-the-difference-between-preemptive-and-cooperative-multitasking)
- [37: Why reuse threads with a thread pool?](#37-why-reuse-threads-with-a-thread-pool)
- [38: Why do retries need idempotent operations?](#38-why-do-retries-need-idempotent-operations)
- [39: What is the producer-consumer problem?](#39-what-is-the-producer-consumer-problem)
- [40: What is a message queue or channel?](#40-what-is-a-message-queue-or-channel)
- [41: What is the difference between blocking and non-blocking I/O?](#41-what-is-the-difference-between-blocking-and-non-blocking-io)
- [42: What is the difference between I/O-bound and CPU-bound work?](#42-what-is-the-difference-between-io-bound-and-cpu-bound-work)
- [43: What is a fiber or green thread?](#43-what-is-a-fiber-or-green-thread)
- [44: What is a SharedArrayBuffer?](#44-what-is-a-sharedarraybuffer)
- [45: What is a reentrant lock?](#45-what-is-a-reentrant-lock)
- [46: What is a barrier?](#46-what-is-a-barrier)
- [47: What is a future or a promise in concurrency?](#47-what-is-a-future-or-a-promise-in-concurrency)
- [48: What is a timeout and why use one with locks?](#48-what-is-a-timeout-and-why-use-one-with-locks)
- [49: What is a thread-local variable?](#49-what-is-a-thread-local-variable)
- [50: What is an async queue?](#50-what-is-an-async-queue)

### Moderate Questions (51-100)

- [51: How do you count safely across worker threads with SharedArrayBuffer?](#51-how-do-you-count-safely-across-worker-threads-with-sharedarraybuffer)
- [52: Why is counter[0]++ unsafe on a SharedArrayBuffer?](#52-why-is-counter0-unsafe-on-a-sharedarraybuffer)
- [53: How do Atomics.wait and Atomics.notify work?](#53-how-do-atomicswait-and-atomicsnotify-work)
- [54: How would you build a cross-thread mutex with Atomics?](#54-how-would-you-build-a-cross-thread-mutex-with-atomics)
- [55: What is Atomics.waitAsync and when should you use it?](#55-what-is-atomicswaitasync-and-when-should-you-use-it)
- [56: How do you pass large data to a worker without copying it?](#56-how-do-you-pass-large-data-to-a-worker-without-copying-it)
- [57: What is structured clone and what does it cost?](#57-what-is-structured-clone-and-what-does-it-cost)
- [58: How do you write a promise-based mutex in one Node.js process?](#58-how-do-you-write-a-promise-based-mutex-in-one-nodejs-process)
- [59: How do you build a semaphore for async work?](#59-how-do-you-build-a-semaphore-for-async-work)
- [60: How do you limit how many async tasks run at once?](#60-how-do-you-limit-how-many-async-tasks-run-at-once)
- [61: Why can async code still have race conditions?](#61-why-can-async-code-still-have-race-conditions)
- [62: How do you fix a check-then-act race in async code?](#62-how-do-you-fix-a-check-then-act-race-in-async-code)
- [63: How can async locks deadlock?](#63-how-can-async-locks-deadlock)
- [64: How do you add a timeout when waiting for a lock?](#64-how-do-you-add-a-timeout-when-waiting-for-a-lock)
- [65: What does UV_THREADPOOL_SIZE do?](#65-what-does-uv_threadpool_size-do)
- [66: When should you use worker_threads instead of cluster?](#66-when-should-you-use-worker_threads-instead-of-cluster)
- [67: How do you spread work across CPU cores in Node.js?](#67-how-do-you-spread-work-across-cpu-cores-in-nodejs)
- [68: How do you build a worker pool?](#68-how-do-you-build-a-worker-pool)
- [69: How do Promise.all and Promise.allSettled differ for concurrent work?](#69-how-do-promiseall-and-promiseallsettled-differ-for-concurrent-work)
- [70: What is the difference between Promise.race and Promise.any?](#70-what-is-the-difference-between-promiserace-and-promiseany)
- [71: How do you cancel concurrent async tasks in Node.js?](#71-how-do-you-cancel-concurrent-async-tasks-in-nodejs)
- [72: What is AsyncLocalStorage and when is it used?](#72-what-is-asynclocalstorage-and-when-is-it-used)
- [73: What is the order of process.nextTick, promises and setImmediate?](#73-what-is-the-order-of-processnexttick-promises-and-setimmediate)
- [74: Why does a long synchronous loop block other requests?](#74-why-does-a-long-synchronous-loop-block-other-requests)
- [75: How do you let other work run during a CPU heavy loop?](#75-how-do-you-let-other-work-run-during-a-cpu-heavy-loop)
- [76: How does backpressure relate to concurrency?](#76-how-does-backpressure-relate-to-concurrency)
- [77: How do you build a producer-consumer pipeline in Node.js?](#77-how-do-you-build-a-producer-consumer-pipeline-in-nodejs)
- [78: What do the standard transaction isolation levels protect against?](#78-what-do-the-standard-transaction-isolation-levels-protect-against)
- [79: What is a lost update and how do you prevent it?](#79-what-is-a-lost-update-and-how-do-you-prevent-it)
- [80: How does SELECT ... FOR UPDATE work?](#80-how-does-select--for-update-work)
- [81: What is FOR UPDATE SKIP LOCKED used for?](#81-what-is-for-update-skip-locked-used-for)
- [82: What are PostgreSQL advisory locks?](#82-what-are-postgresql-advisory-locks)
- [83: How do you implement optimistic locking?](#83-how-do-you-implement-optimistic-locking)
- [84: What is a distributed lock and why is it hard?](#84-what-is-a-distributed-lock-and-why-is-it-hard)
- [85: How do you build a simple Redis lock in Node.js?](#85-how-do-you-build-a-simple-redis-lock-in-nodejs)
- [86: Why must the lock value be unique and checked on release?](#86-why-must-the-lock-value-be-unique-and-checked-on-release)
- [87: What is Redlock and what are its criticisms?](#87-what-is-redlock-and-what-are-its-criticisms)
- [88: What is a fencing token?](#88-what-is-a-fencing-token)
- [89: How do you make an API handle duplicate requests from a double submit?](#89-how-do-you-make-an-api-handle-duplicate-requests-from-a-double-submit)
- [90: What is the ABA problem?](#90-what-is-the-aba-problem)
- [91: What is false sharing?](#91-what-is-false-sharing)
- [92: What is the difference between a lock-based and a lock-free approach?](#92-what-is-the-difference-between-a-lock-based-and-a-lock-free-approach)
- [93: How do you debug a race condition?](#93-how-do-you-debug-a-race-condition)
- [94: How do you test code for race conditions?](#94-how-do-you-test-code-for-race-conditions)
- [95: How do you write to one file from many async tasks safely?](#95-how-do-you-write-to-one-file-from-many-async-tasks-safely)
- [96: What happens to a worker thread that throws an uncaught error?](#96-what-happens-to-a-worker-thread-that-throws-an-uncaught-error)
- [97: What is the cost of creating a thread compared with a process?](#97-what-is-the-cost-of-creating-a-thread-compared-with-a-process)
- [98: Why can't you share a regular Map between Node.js workers?](#98-why-cant-you-share-a-regular-map-between-nodejs-workers)
- [99: How do you run a function once across concurrent callers?](#99-how-do-you-run-a-function-once-across-concurrent-callers)
- [100: How do you handle concurrent cache refreshes?](#100-how-do-you-handle-concurrent-cache-refreshes)

### Advanced Questions (101-150)

- [101: What is a memory model and why does it matter?](#101-what-is-a-memory-model-and-why-does-it-matter)
- [102: What is sequential consistency?](#102-what-is-sequential-consistency)
- [103: Why do plain reads and writes on SharedArrayBuffer not guarantee order?](#103-why-do-plain-reads-and-writes-on-sharedarraybuffer-not-guarantee-order)
- [104: What is acquire and release semantics?](#104-what-is-acquire-and-release-semantics)
- [105: What does Atomics.compareExchange return?](#105-what-does-atomicscompareexchange-return)
- [106: How do you write a lock-free counter that keeps the maximum value?](#106-how-do-you-write-a-lock-free-counter-that-keeps-the-maximum-value)
- [107: What is lock-free versus wait-free?](#107-what-is-lock-free-versus-wait-free)
- [108: What is the difference between a spinlock and a futex-based lock?](#108-what-is-the-difference-between-a-spinlock-and-a-futex-based-lock)
- [109: How does a V8 isolate relate to worker threads?](#109-how-does-a-v8-isolate-relate-to-worker-threads)
- [110: What is the actor model?](#110-what-is-the-actor-model)
- [111: How can you build a simple actor in Node.js?](#111-how-can-you-build-a-simple-actor-in-nodejs)
- [112: What are the trade-offs of the actor model?](#112-what-are-the-trade-offs-of-the-actor-model)
- [113: What is a CSP-style channel design?](#113-what-is-a-csp-style-channel-design)
- [114: How does MessageChannel help with worker communication?](#114-how-does-messagechannel-help-with-worker-communication)
- [115: How do you avoid a deadlock in a system with many locks?](#115-how-do-you-avoid-a-deadlock-in-a-system-with-many-locks)
- [116: How do you detect a deadlock in production?](#116-how-do-you-detect-a-deadlock-in-production)
- [117: How does a database detect deadlocks?](#117-how-does-a-database-detect-deadlocks)
- [118: How do you retry a transaction that hit a deadlock or serialization failure?](#118-how-do-you-retry-a-transaction-that-hit-a-deadlock-or-serialization-failure)
- [119: What is MVCC and how does it reduce locking?](#119-what-is-mvcc-and-how-does-it-reduce-locking)
- [120: What is write skew?](#120-what-is-write-skew)
- [121: What does SERIALIZABLE isolation cost?](#121-what-does-serializable-isolation-cost)
- [122: How do you handle a long running transaction safely?](#122-how-do-you-handle-a-long-running-transaction-safely)
- [123: How do you run idempotent consumers for a message queue?](#123-how-do-you-run-idempotent-consumers-for-a-message-queue)
- [124: How do you ensure only one instance of a job runs across many servers?](#124-how-do-you-ensure-only-one-instance-of-a-job-runs-across-many-servers)
- [125: What is a lease?](#125-what-is-a-lease)
- [126: How does the event loop handle a promise and a timer scheduled in the same tick?](#126-how-does-the-event-loop-handle-a-promise-and-a-timer-scheduled-in-the-same-tick)
- [127: Why can a microtask loop starve the event loop?](#127-why-can-a-microtask-loop-starve-the-event-loop)
- [128: What is the phase order of the Node.js event loop?](#128-what-is-the-phase-order-of-the-nodejs-event-loop)
- [129: How does async/await differ from raw promise chains at runtime?](#129-how-does-asyncawait-differ-from-raw-promise-chains-at-runtime)
- [130: How do you use AbortController to stop a group of async tasks?](#130-how-do-you-use-abortcontroller-to-stop-a-group-of-async-tasks)
- [131: What are the limits of cancellation in async code?](#131-what-are-the-limits-of-cancellation-in-async-code)
- [132: How would you design a rate limiter that works across many instances?](#132-how-would-you-design-a-rate-limiter-that-works-across-many-instances)
- [133: How do you make a counter that works correctly across many servers?](#133-how-do-you-make-a-counter-that-works-correctly-across-many-servers)
- [134: What is eventual consistency and how does it relate to concurrency?](#134-what-is-eventual-consistency-and-how-does-it-relate-to-concurrency)
- [135: What is a version vector?](#135-what-is-a-version-vector)
- [136: What is a hybrid logical clock?](#136-what-is-a-hybrid-logical-clock)
- [137: Why are wall clock timestamps unsafe for ordering writes?](#137-why-are-wall-clock-timestamps-unsafe-for-ordering-writes)
- [138: How do you make a read-modify-write operation safe on a Node.js cache like Redis?](#138-how-do-you-make-a-read-modify-write-operation-safe-on-a-nodejs-cache-like-redis)
- [139: What is the cost of a memory fence in hot loops?](#139-what-is-the-cost-of-a-memory-fence-in-hot-loops)
- [140: How do you choose between a mutex, atomics and a message queue?](#140-how-do-you-choose-between-a-mutex-atomics-and-a-message-queue)
- [141: How do you scale a single-threaded Node.js server that does CPU work?](#141-how-do-you-scale-a-single-threaded-nodejs-server-that-does-cpu-work)
- [142: How do you find where the event loop is blocked?](#142-how-do-you-find-where-the-event-loop-is-blocked)
- [143: Why is Promise.all with unbounded input a risk?](#143-why-is-promiseall-with-unbounded-input-a-risk)
- [144: What is the thundering herd problem?](#144-what-is-the-thundering-herd-problem)
- [145: How do you make a Node.js HTTP server safe under a burst of identical requests?](#145-how-do-you-make-a-nodejs-http-server-safe-under-a-burst-of-identical-requests)
- [146: What is a bulkhead pattern?](#146-what-is-a-bulkhead-pattern)
- [147: What are the risks of using a global lock in a Node.js service?](#147-what-are-the-risks-of-using-a-global-lock-in-a-nodejs-service)
- [148: How do you implement per-key locking in Node.js?](#148-how-do-you-implement-per-key-locking-in-nodejs)
- [149: Walk through how you would fix a race in an order checkout where two requests buy the last item.](#149-walk-through-how-you-would-fix-a-race-in-an-order-checkout-where-two-requests-buy-the-last-item)
- [150: How would you design concurrency control for a system that processes payments and must never charge twice?](#150-how-would-you-design-concurrency-control-for-a-system-that-processes-payments-and-must-never-charge-twice)

---

# Easy Questions (1-50)

## 1: What is a process?

A process is a running program with its own memory space. The operating system gives each process its own address space, file handles and resources. One process cannot read or change the memory of another process by accident, which makes processes safer but more expensive to create and to talk to.

## 2: What is a thread?

A thread is a unit of execution inside a process. All threads in the same process share the same memory, so they can read and write the same variables. Each thread has its own call stack and its own program counter, so it can run a different part of the code at the same time as other threads.

## 3: What is the difference between a process and a thread?

A process has its own memory. Threads inside one process share memory. Creating a thread is cheaper than creating a process, and switching between threads is usually faster. The downside is that shared memory makes bugs like race conditions possible, while separate processes need explicit inter-process communication such as pipes, sockets or message passing.

## 4: What is concurrency?

Concurrency means that several tasks make progress over the same period of time. The tasks may take turns on one CPU core, or they may run at the same instant on different cores. A web server handling many connections at once is a common example. Concurrency is about structuring a program so that many things can be in progress, not about running them at the exact same moment.

## 5: What is parallelism?

Parallelism means that several tasks actually run at the same instant, usually on different CPU cores. It is a form of concurrency that needs hardware with more than one execution unit. Matrix math split across four cores is parallel work.

## 6: What is the difference between concurrency and parallelism?

Concurrency is about dealing with many tasks at once. Parallelism is about doing many tasks at once. A program can be concurrent on a single core by switching between tasks. It becomes parallel only when two tasks run on two cores at the same time. You can have concurrency without parallelism, but parallelism always needs some form of concurrent design.

## 7: What is a race condition?

A race condition happens when the result of a program depends on the timing or order in which concurrent operations run. If two operations read and write the same data without coordination, one of the updates can be lost or the data can end up in an invalid state. The bug often shows up only once in many runs, which makes it hard to reproduce.

## 8: What is a critical section?

A critical section is a part of the code that accesses a shared resource and must not be run by more than one thread or task at the same time. The goal of a lock or other synchronization tool is to make sure only one owner is inside the critical section at a time. Keep critical sections as short as you can, so other threads do not wait longer than needed.

## 9: What is a mutex?

A mutex (short for mutual exclusion) is a lock that only one thread can hold at a time. A thread acquires the mutex before it enters a critical section and releases it when it leaves. If another thread tries to acquire the same mutex while it is held, that thread waits. In most languages a mutex should be released by the same thread that acquired it.

## 10: What is a semaphore?

A semaphore is a counter that controls how many tasks can use a resource at the same time. A task decreases the counter when it takes the semaphore and increases it when it releases it. When the counter reaches zero, the next task waits. Semaphores are useful when you want to allow up to N concurrent operations, such as a pool of five database connections.

## 11: What is the difference between a mutex and a semaphore?

A mutex allows one owner at a time, and only the owner can release it. A semaphore is a counter that can allow several holders, and any task can signal it. A binary semaphore looks like a mutex, but it is not the same thing because it has no ownership rule. Use a mutex to protect data, and a semaphore to limit how many tasks can run at once.

## 12: What is a counting semaphore and when do you use one?

A counting semaphore starts with a value N and lets up to N tasks pass before the rest have to wait. It is used for limiting access to a pool of limited resources, such as connections, file handles or outgoing HTTP requests. In Node.js you can build one with a counter and a queue of waiting promises, as shown in a later question.

## 13: What is a deadlock?

A deadlock happens when two or more tasks wait forever for each other. For example, thread A holds lock 1 and waits for lock 2, while thread B holds lock 2 and waits for lock 1. Neither can move forward, so the program hangs. Deadlocks are usually caused by taking locks in a different order in different places.

## 14: What are the four conditions for a deadlock?

The four Coffman conditions are mutual exclusion, hold and wait, no preemption and circular wait. All four must be true at the same time for a deadlock to happen. To prevent deadlocks, you can break one of them. The most common fix is circular wait, which you break by always taking locks in the same global order.

## 15: What is livelock?

A livelock is when tasks keep changing their state in response to each other but never make progress. A common example is two people in a narrow hallway who keep stepping to the same side to let the other pass. Unlike a deadlock, the threads are not blocked. They are busy, but they get nowhere. Adding a random delay before retrying is a common fix.

## 16: What is starvation?

Starvation happens when a task never gets the resource it needs, because other tasks keep getting it first. For example, a low priority job may never run if high priority jobs always arrive before it. Fair queues, which serve waiting tasks in the order they arrived, help prevent starvation.

## 17: What is an atomic operation?

An atomic operation is an operation that finishes completely or not at all, and other threads see it as a single step. Reading or writing a single atomic variable, or adding one to a counter with an atomic add, cannot be interrupted halfway by another thread. In JavaScript, the `Atomics` object provides atomic operations on typed arrays that live in shared memory.

## 18: What is a lock?

A lock is a synchronization tool that controls access to a shared resource. A thread takes the lock before using the resource and releases it afterwards. Other threads that want the lock have to wait. A mutex is the most common kind of lock. Other kinds include read-write locks and spinlocks.

## 19: What is a spinlock?

A spinlock is a lock where a waiting thread keeps checking the lock in a loop instead of going to sleep. It avoids the cost of putting the thread to sleep and waking it up, so it works well when the lock is held for a very short time. If the lock is held for a long time, spinning wastes CPU, so most general purpose code uses a regular mutex.

## 20: What is a read-write lock?

A read-write lock lets many readers hold the lock at the same time, but only one writer can hold it, and no readers can be active while the writer holds it. It helps when reads are much more common than writes. The cost is more complex bookkeeping, so a plain mutex is often just as fast for small critical sections.

## 21: What is a condition variable?

A condition variable lets a thread wait until some condition becomes true, without spinning. The thread releases its lock while it waits and gets it back when another thread signals the variable. It is always used together with a lock and a loop that checks the condition again after waking up. In Node.js, `Atomics.wait` and `Atomics.notify` play a similar role on shared memory.

## 22: What is a memory barrier or fence?

A memory barrier is an instruction that stops the CPU or compiler from reordering memory reads and writes across it. It makes sure that writes done before the barrier are visible to other cores before writes after it. Locks and atomic operations include the barriers they need, so application code usually does not add them by hand.

## 23: What is thread safety?

A piece of code is thread safe when it behaves correctly even if many threads use it at the same time. Thread safe code either has no shared mutable state, protects shared state with locks or atomics, or is designed so that the shared state can only be changed in a safe way. A plain object or array used from many threads without protection is not thread safe.

## 24: What is the event loop in Node.js?

The event loop is the mechanism that lets Node.js handle many I/O operations on a single thread. JavaScript code runs on the main thread. When it starts an I/O operation such as reading a file or a network call, it registers a callback and moves on. When the operation finishes, its callback is put in a queue, and the loop runs it when the call stack is empty.

## 25: What is the difference between synchronous and asynchronous code?

Synchronous code blocks the thread until the work is done. The next line runs only after the current one returns. Asynchronous code starts a task and returns right away, and the result is delivered later through a callback, a promise or an `await`. In Node.js, a synchronous file read in a request handler blocks every other request, while an asynchronous read does not.

## 26: Is JavaScript single-threaded?

JavaScript code runs on a single main thread in Node.js and in browsers, so two pieces of your own JavaScript never run at the exact same time on that thread. Node.js can still do work in parallel, because libuv uses a thread pool for some I/O and crypto tasks, and because `worker_threads` lets you run JavaScript on extra threads with their own event loop.

## 27: What is a worker thread in Node.js?

A worker thread is a separate thread that runs JavaScript with its own event loop and its own V8 isolate. It is created with the `Worker` class from the `node:worker_threads` module. Workers do not share ordinary JavaScript objects. They talk through messages with `postMessage`, and they can share memory only through `SharedArrayBuffer`.

```js
const { Worker, isMainThread, parentPort } = require("node:worker_threads");

if (isMainThread) {
  const worker = new Worker(__filename);
  worker.on("message", (msg) => console.log("from worker:", msg));
} else {
  parentPort.postMessage("hello from the worker thread");
}
```

## 28: What is the difference between worker_threads and child_process?

A worker thread runs in the same OS process as the main script and can share memory through `SharedArrayBuffer`. A child process is a separate OS process with its own memory, started with `child_process.fork` or `spawn`. Workers are lighter and faster to start, so they suit CPU heavy tasks in one app. Child processes give more isolation, which helps when a crash or a memory leak in one part must not affect the rest.

## 29: Does Promise.all run tasks in parallel?

No. `Promise.all` only waits for a list of promises to settle. The tasks start as soon as their promises are created, and their I/O can overlap, so the total time can be shorter than running them one by one. But the JavaScript code inside those tasks still runs on one thread, so CPU work does not run in parallel. Use worker threads for CPU work that must truly run in parallel.

```js
const urls = ["https://example.com/a", "https://example.com/b"];
const responses = await Promise.all(urls.map((url) => fetch(url)));
```

## 30: What is the difference between microtasks and macrotasks?

Microtasks are promise callbacks and `queueMicrotask` callbacks. They run right after the current piece of JavaScript finishes, before the event loop moves on. Macrotasks are things like timers, I/O callbacks and `setImmediate`. The event loop runs all pending microtasks before it takes the next macrotask. This ordering decides which callback runs first when several are ready.

## 31: What is the libuv thread pool?

libuv is the library Node.js uses for the event loop. It keeps a small thread pool, four threads by default, for work that cannot be done without blocking, such as some file system calls, DNS lookups with `dns.lookup`, and some crypto functions. You can change the size with the `UV_THREADPOOL_SIZE` environment variable. Long running work in the pool can delay other pool tasks.

## 32: What is shared memory?

Shared memory is a region of memory that two or more threads or processes can read and write. Threads in one process share memory by default. Between Node.js workers, shared memory exists only when you create a `SharedArrayBuffer` and pass it to each worker. Shared memory is fast, but it needs locks or atomics to avoid race conditions.

## 33: What is a data race?

A data race happens when two threads access the same memory location at the same time, at least one of the accesses is a write, and the accesses are not synchronized. In languages like C and C++, a data race is undefined behavior. In JavaScript, a data race on a `SharedArrayBuffer` gives unpredictable values, so you should use `Atomics` for shared writes.

## 34: What is the difference between a data race and a race condition?

A data race is a low level problem with unsynchronized memory access. A race condition is a higher level problem where the program's logic gives a wrong result depending on timing. You can have a race condition without a data race. For example, two async functions can both check a balance, await a database call, and then both withdraw money, even though each memory access is safe on its own.

## 35: What is context switching?

Context switching is when the operating system stops one thread and starts another on the same CPU core. It saves the state of the first thread and loads the state of the second. Context switches cost time and cache warmth, so running many more threads than cores can slow a program down.

## 36: What is the difference between preemptive and cooperative multitasking?

In preemptive multitasking, the operating system can stop a running task at any time and give the CPU to another task. In cooperative multitasking, a task keeps the CPU until it chooses to yield. Node.js uses a cooperative model inside one thread, because a JavaScript function runs to completion before the event loop starts another callback. A long synchronous loop therefore blocks everything else.

## 37: Why reuse threads with a thread pool?

Creating a thread takes time and memory. A thread pool creates a fixed number of threads at start up and gives them tasks from a queue. This saves the cost of creating threads for each task and keeps the number of threads under control. Node.js offers worker pool libraries, and the libuv thread pool is itself a reused pool of threads.

## 38: Why do retries need idempotent operations?

When a request times out, a client does not know whether the server finished it. If the client retries, the operation may run twice. An idempotent operation gives the same result no matter how many times it runs, such as setting a value to 5. Operations like "add 5 to the balance" are not idempotent, so retries can cause double charges unless you use an idempotency key.

## 39: What is the producer-consumer problem?

The producer-consumer problem is about one or more producers adding items to a shared buffer or queue while one or more consumers take items out. The buffer must not overflow when it is full, and consumers must wait when it is empty. A bounded queue with a lock and condition variables, or an async queue in Node.js, solves it.

## 40: What is a message queue or channel?

A message queue or channel is a structure that passes data from one task to another without sharing the data's memory directly. The sender puts a message in, and the receiver takes it out. Channels make ownership clear, because only one side holds a message at a time. The `postMessage` method between Node.js workers is a channel-style design.

## 41: What is the difference between blocking and non-blocking I/O?

Blocking I/O makes the calling thread wait until the operation finishes. Non-blocking I/O returns right away, and the result is delivered later through a callback, promise or event. A blocking read in a single-threaded server stops all other requests, while non-blocking reads let the same thread serve many clients.

## 42: What is the difference between I/O-bound and CPU-bound work?

I/O-bound work spends most of its time waiting for disk, network or database responses. CPU-bound work spends most of its time computing, such as image resizing, hashing or large sorts. Async code and more concurrency help I/O-bound work, while CPU-bound work needs more cores, such as worker threads or child processes.

## 43: What is a fiber or green thread?

A fiber or green thread is a unit of execution managed by a runtime library instead of the operating system. Many fibers run on a few OS threads. Go goroutines are a well known example. JavaScript async functions are similar in idea, because each `await` pauses the function and lets other work run, but they are not fibers in the strict sense.

## 44: What is a SharedArrayBuffer?

A `SharedArrayBuffer` is a fixed size block of raw bytes that can be shared between the main thread and workers in the same process. You wrap it in a typed array such as `Int32Array` to read and write values. Because the memory is shared, changes made by one thread are visible to the others, so you must use `Atomics` to coordinate access.

```js
const shared = new SharedArrayBuffer(4);
const view = new Int32Array(shared);
view[0] = 42;
// pass `shared` to a worker through workerData to share the same bytes
```

## 45: What is a reentrant lock?

A reentrant lock, also called a recursive lock, can be acquired again by the thread that already holds it. Without reentrancy, a function that takes a lock and then calls another function that takes the same lock would deadlock with itself. Java's `ReentrantLock` and the default `synchronized` monitor are reentrant. A plain mutex in many C libraries is not.

## 46: What is a barrier?

A barrier is a synchronization point where a group of tasks must all arrive before any of them can continue. It is used when each step of a parallel job depends on all the work in the previous step, such as parallel matrix passes. A simple barrier can be built with a counter and a notify step, or with `Atomics.wait` on shared memory.

## 47: What is a future or a promise in concurrency?

A future or promise is an object that represents a value that is not ready yet. The code that needs the value can wait for it, while the work that produces it runs in the background. JavaScript promises are the standard example. A promise is settled once, either resolved with a value or rejected with an error, and it keeps that state.

## 48: What is a timeout and why use one with locks?

A timeout is a limit on how long a task waits for something. When you wait for a lock, a timeout stops the task from waiting forever if the lock holder is stuck. Without a timeout, a bug or a deadlock can freeze the whole service. A timeout does not make the lock safe by itself, so you still need to handle the case where you gave up.

## 49: What is a thread-local variable?

A thread-local variable has a separate copy for each thread. Each thread reads and writes its own value, so no locking is needed. Examples are per-request context in a thread per request server, or a random number generator state per thread. In Node.js, `AsyncLocalStorage` gives a similar per-request store for async code, even though all callbacks run on one thread.

## 50: What is an async queue?

An async queue is a queue that runs tasks one at a time or with a fixed limit, where each task returns a promise. It takes tasks in order, starts up to the limit, and starts the next task when one finishes. It is the simplest way to control concurrency for async work in Node.js, and it avoids sending too many requests at once.

# Moderate Questions (51-100)

## 51: How do you count safely across worker threads with SharedArrayBuffer?

Use `Atomics.add` instead of `counter[0]++`. The `Atomics` methods perform the read, add and write as one indivisible step, so no increment is lost. The example below starts four workers that each add 100,000 times. The final value is always 400000.

```js
const { Worker, isMainThread, workerData } = require("node:worker_threads");

if (isMainThread) {
  const shared = new SharedArrayBuffer(4);
  const counter = new Int32Array(shared);
  const jobs = Array.from(
    { length: 4 },
    () =>
      new Promise((resolve, reject) => {
        const worker = new Worker(__filename, { workerData: { shared } });
        worker.on("error", reject);
        worker.on("exit", () => resolve());
      }),
  );
  Promise.all(jobs).then(() => console.log(Atomics.load(counter, 0))); // 400000
} else {
  const counter = new Int32Array(workerData.shared);
  for (let i = 0; i < 100000; i++) {
    Atomics.add(counter, 0, 1);
  }
}
```

## 52: Why is counter[0]++ unsafe on a SharedArrayBuffer?

The `++` operator is three steps: read the value, add one, and write it back. Two threads can read the same old value, both add one, and both write the same result, so one increment is lost. The `Atomics` methods do the three steps as one protected operation. Plain reads and writes on shared memory have no such guarantee.

## 53: How do Atomics.wait and Atomics.notify work?

`Atomics.wait(typedArray, index, value, timeout)` puts the calling thread to sleep only if the value at that index still equals `value`. If the value has already changed, it returns right away with `'not-equal'`. `Atomics.notify(typedArray, index, count)` wakes up to `count` threads that are waiting on that index and returns how many it woke. Together they let you build sleeping locks and queues without spinning.

## 54: How would you build a cross-thread mutex with Atomics?

Use one `Int32` slot as the lock word, where 0 means free and 1 means held. To lock, try to swap 0 for 1 with `Atomics.compareExchange`. If the old value was not 0, wait on that slot with `Atomics.wait`. To unlock, store 0 and call `Atomics.notify` to wake one waiter. This is the same design as a basic futex-based mutex.

```js
function lock(int32) {
  while (Atomics.compareExchange(int32, 0, 0, 1) !== 0) {
    Atomics.wait(int32, 0, 1);
  }
}

function unlock(int32) {
  Atomics.store(int32, 0, 0);
  Atomics.notify(int32, 0, 1);
}
```

This works, but it has no timeouts, no fairness and no protection from a worker that crashes while holding the lock. Use it for learning or simple cases, and prefer a tested library or a higher level design for production code.

## 55: What is Atomics.waitAsync and when should you use it?

`Atomics.waitAsync` does the same check as `Atomics.wait`, but it does not block the thread. It returns an object. If the value is different or the wait times out right away, the `async` field is `false`. Otherwise `async` is `true` and `value` is a promise that resolves when another thread calls `Atomics.notify`, or with `'timed-out'`. Use it on the main thread, where a blocking `Atomics.wait` would freeze the event loop.

```js
const result = Atomics.waitAsync(view, 0, 0, 5000);
if (result.async) {
  const outcome = await result.value; // 'ok' or 'timed-out'
}
```

## 56: How do you pass large data to a worker without copying it?

Use transferable objects, such as an `ArrayBuffer` or a `MessagePort`, in the transfer list of `postMessage`. Ownership moves to the receiver, and the sender's copy becomes detached, so it cannot be used after the transfer. This avoids copying megabytes of data. Shared data that both sides must read at the same time should use a `SharedArrayBuffer` instead.

```js
const buffer = new ArrayBuffer(10 * 1024 * 1024);
worker.postMessage({ buffer }, [buffer]);
// buffer.byteLength is now 0 on this side
```

## 57: What is structured clone and what does it cost?

Structured clone is the algorithm used by `postMessage` to copy values between threads. It copies plain objects, arrays, dates, maps, sets and typed arrays deeply. It does not copy functions, class instances' methods or DOM nodes. The copy costs CPU time and memory in proportion to the size of the data, so sending big objects often is slow. Send smaller messages, or transfer buffers.

## 58: How do you write a promise-based mutex in one Node.js process?

A mutex in a single process only needs to keep a flag and a queue of waiting resolvers. When a caller asks for the lock and it is free, it gets it right away. Otherwise its resolver waits in the queue. On release, the lock is handed to the next waiter so no other caller can jump in between.

```js
class Mutex {
  constructor() {
    this.locked = false;
    this.waiters = [];
  }

  acquire() {
    if (!this.locked) {
      this.locked = true;
      return Promise.resolve(() => this.release());
    }
    return new Promise((resolve) => this.waiters.push(resolve)).then(
      () => () => this.release(),
    );
  }

  release() {
    const next = this.waiters.shift();
    if (next) {
      next(); // hand the lock to the next waiter, it stays locked
    } else {
      this.locked = false;
    }
  }
}

// usage
const mutex = new Mutex();
const release = await mutex.acquire();
try {
  // critical section
} finally {
  release();
}
```

## 59: How do you build a semaphore for async work?

Keep a count of free slots and a queue of waiting resolvers. Taking a slot decreases the count, or waits in the queue if the count is zero. Releasing a slot wakes the next waiter, or increases the count when nobody waits. Always release in a `finally` block so an error does not leak the slot.

```js
class Semaphore {
  constructor(limit) {
    this.free = limit;
    this.waiters = [];
  }

  acquire() {
    if (this.free > 0) {
      this.free--;
      return Promise.resolve();
    }
    return new Promise((resolve) => this.waiters.push(resolve));
  }

  release() {
    const next = this.waiters.shift();
    if (next) next();
    else this.free++;
  }
}
```

## 60: How do you limit how many async tasks run at once?

Start a fixed number of runners. Each runner takes the next item from a shared index, awaits the work, and then takes another item until the list is empty. This keeps at most `limit` tasks in flight and keeps the results in input order. The same idea is what libraries like `p-limit` do.

```js
async function mapWithConcurrency(items, limit, worker) {
  const results = new Array(items.length);
  let next = 0;

  async function runner() {
    while (next < items.length) {
      const index = next++;
      results[index] = await worker(items[index], index);
    }
  }

  await Promise.all(
    Array.from({ length: Math.min(limit, items.length) }, runner),
  );
  return results;
}
```

## 61: Why can async code still have race conditions?

Each `await` is a point where other code can run. If you read a value, await something, and then write a value based on the old read, another request may have changed the value in the meantime. A check followed by an await followed by an action is a classic race. The fix is to make the check and the change happen together, using a lock, a database transaction or a conditional update.

## 62: How do you fix a check-then-act race in async code?

Move the decision into the storage layer so it happens in one step. For example, use a conditional `UPDATE ... WHERE seats_free > 0`, and read the number of changed rows. Or hold a lock across the whole read and write. Avoid doing the check in JavaScript, then awaiting a separate write, because the state can change in between.

```js
// one atomic statement: only one request can take the last seat
const result = await pool.query(
  "UPDATE seats SET taken_by = $1 WHERE id = $2 AND taken_by IS NULL",
  [userId, seatId],
);
const reserved = result.rowCount === 1;
```

## 63: How can async locks deadlock?

If task A holds lock X and waits for lock Y, while task B holds Y and waits for X, both wait forever, just like with threads. This happens easily when code takes locks inside nested helper calls. The usual fix is a global lock order, such as always taking the lock for the lower id first. Keep lock scopes small, and do not hold a lock while you wait on an unrelated network call.

## 64: How do you add a timeout when waiting for a lock?

Wrap the acquire call in a timer, or let the mutex accept an abort signal. Be careful with `Promise.race` alone: if the timer wins, the mutex can still hand you the lock later, and nobody releases it. The waiter must be removed from the queue when it times out, or the lock must be released as soon as it is granted to a caller that already gave up. Test this case, because it is easy to leak the lock.

## 65: What does UV_THREADPOOL_SIZE do?

It sets how many threads the libuv thread pool has. The default is four. Operations like `fs` calls, `dns.lookup`, `zlib` and some `crypto` functions use this pool. If many slow file or crypto tasks are queued, they can delay each other, even though the event loop itself is free. Raising the size can help for I/O heavy work, but it does not add CPU cores.

```bash
UV_THREADPOOL_SIZE=8 node server.js
```

## 66: When should you use worker_threads instead of cluster?

Use `worker_threads` when you need to run CPU heavy JavaScript in parallel inside one app and you want to share memory or move data cheaply. Use `cluster` when you want several copies of the same HTTP server, one per core, that share a port. Cluster workers are separate processes, so they have separate memory and a crash in one does not affect the others.

## 67: How do you spread work across CPU cores in Node.js?

You can start one process per core with `cluster`, or run a pool of worker threads inside one process. The number of workers is usually `os.availableParallelism()`, which returns the number of CPUs available to the process. For a CPU bound job, more workers than cores does not help, because the extra threads only add context switching.

```js
const os = require("node:os");
const workerCount = os.availableParallelism();
```

## 68: How do you build a worker pool?

Start a fixed number of workers and keep a list of idle ones and a queue of jobs. When a job arrives, give it to an idle worker, or queue it if none is free. When the worker posts its result, resolve the caller's promise and give the worker the next job. Handle worker errors by failing that job and starting a replacement worker, so one crash does not shrink the pool forever.

## 69: How do Promise.all and Promise.allSettled differ for concurrent work?

`Promise.all` rejects as soon as one promise rejects, but the other tasks keep running in the background. Its result is lost, which can hide work that finished. `Promise.allSettled` waits for every task and returns the status of each one. Use `allSettled` when you want all results, such as batch jobs where one failure should not hide the rest.

## 70: What is the difference between Promise.race and Promise.any?

`Promise.race` settles with the first promise to settle, whether it resolves or rejects. `Promise.any` settles with the first promise that resolves, and only rejects when all of them reject. For concurrent requests to several mirrors, `Promise.any` is usually what you want, because a fast failure should not end the call. `Promise.race` is useful for timeouts.

## 71: How do you cancel concurrent async tasks in Node.js?

Pass an `AbortSignal` to each task, and have the task check it or pass it to APIs that accept it, such as `fetch` and `timers/promises`. Create one `AbortController` for the batch and call `abort()` when you want to stop everything. Tasks that do not accept a signal cannot be stopped in the middle, so they should check `signal.aborted` between steps.

```js
const controller = new AbortController();
const { setTimeout: wait } = require("node:timers/promises");

async function task(signal) {
  await wait(1000, undefined, { signal }); // rejects with AbortError on abort
  return "done";
}
```

## 72: What is AsyncLocalStorage and when is it used?

`AsyncLocalStorage` from `node:async_hooks` stores values that follow an async call chain. You start a context with `run` and read it with `getStore` from any callback started inside it. It is used for request IDs, logging context and tracing, so you do not have to pass the request object through every function. It is not the same as a thread-local variable, because one thread runs many async contexts.

```js
const { AsyncLocalStorage } = require("node:async_hooks");
const requestContext = new AsyncLocalStorage();

requestContext.run({ requestId: "abc-123" }, async () => {
  await someAsyncWork();
  console.log(requestContext.getStore().requestId); // abc-123
});
```

## 73: What is the order of process.nextTick, promises and setImmediate?

`process.nextTick` callbacks run before promise callbacks, and both run after the current JavaScript finishes but before the event loop moves on. `setImmediate` runs in the check phase of the event loop, which is after I/O callbacks in the same loop iteration. Using `process.nextTick` heavily can starve I/O, because its queue is always drained before the loop continues.

## 74: Why does a long synchronous loop block other requests?

Node.js runs all JavaScript for the main thread on one thread. A loop that runs for 500 milliseconds blocks the event loop for that long, so timers, network callbacks and new requests all wait. Other requests look slow even though the database and the network are fine. Find these blocks with event loop delay monitoring, and move CPU work to worker threads.

## 75: How do you let other work run during a CPU heavy loop?

Split the work into chunks and yield to the event loop between chunks. Use `setImmediate` or `await new Promise((resolve) => setImmediate(resolve))` after each chunk. This keeps the loop responsive, but the total time gets a little longer. For heavy tasks like hashing or image processing, a worker thread is usually a better choice than chunking.

```js
const { setImmediate: yieldNow } = require("node:timers/promises");

async function processAll(items) {
  for (let i = 0; i < items.length; i++) {
    handle(items[i]);
    if (i % 1000 === 0) await yieldNow();
  }
}
```

## 76: How does backpressure relate to concurrency?

Backpressure is the signal that tells a producer to slow down when the consumer cannot keep up. Without it, data piles up in memory and the process can run out of RAM. In Node.js streams, `write` returns `false` when the internal buffer is full, and the producer should wait for the `drain` event. Stream pipelines using `pipeline` from `node:stream/promises` handle this for you.

```js
const { pipeline } = require("node:stream/promises");
await pipeline(sourceStream, transformStream, destinationStream);
```

## 77: How do you build a producer-consumer pipeline in Node.js?

Use a bounded queue. Producers push items and wait when the queue is full. Consumers take items and wait when the queue is empty. In async code, a simple version keeps two lists of pending promise resolvers, one for full waits and one for empty waits. A library or a stream pipeline is usually safer than a hand-made queue.

## 78: What do the standard transaction isolation levels protect against?

The SQL standard defines four levels: read uncommitted, read committed, repeatable read and serializable. Higher levels block more anomalies. Read committed stops dirty reads, where you see data that was never committed. Repeatable read also stops non-repeatable reads. Serializable makes the result look as if transactions ran one after another. PostgreSQL's default is read committed.

## 79: What is a lost update and how do you prevent it?

A lost update happens when two transactions read the same row, compute new values, and write them back, so the second write overwrites the first. Prevent it with `SELECT ... FOR UPDATE`, with an atomic update such as `SET balance = balance - 10`, or with optimistic locking that checks a version column. Choose the one that fits your query.

```js
// atomic update in the database instead of read then write in JavaScript
await pool.query("UPDATE accounts SET balance = balance - $1 WHERE id = $2", [
  10,
  id,
]);
```

## 80: How does SELECT ... FOR UPDATE work?

`SELECT ... FOR UPDATE` locks the rows it reads until the transaction commits or rolls back. Other transactions that try to update or lock those rows wait. It must run inside a transaction, so you need `BEGIN` and `COMMIT` on the same connection. Keep the transaction short, because every waiting transaction holds up its request.

```js
const client = await pool.connect();
try {
  await client.query("BEGIN");
  const { rows } = await client.query(
    "SELECT balance FROM accounts WHERE id = $1 FOR UPDATE",
    [id],
  );
  const newBalance = rows[0].balance - 10;
  await client.query("UPDATE accounts SET balance = $1 WHERE id = $2", [
    newBalance,
    id,
  ]);
  await client.query("COMMIT");
} catch (err) {
  await client.query("ROLLBACK");
  throw err;
} finally {
  client.release();
}
```

## 81: What is FOR UPDATE SKIP LOCKED used for?

`SKIP LOCKED` makes the query skip rows that another transaction has already locked, instead of waiting for them. It is the standard way to build a job queue inside a database. Each worker claims a different job, and no two workers take the same row. Without it, workers queue up behind the first one.

```sql
UPDATE jobs
SET status = 'running', started_at = now()
WHERE id = (
  SELECT id FROM jobs
  WHERE status = 'queued'
  ORDER BY id
  LIMIT 1
  FOR UPDATE SKIP LOCKED
)
RETURNING *;
```

## 82: What are PostgreSQL advisory locks?

Advisory locks are locks that the application names with a number, and the database does not attach them to any table row. `pg_advisory_xact_lock(key)` takes a lock that is released at the end of the transaction. `pg_try_advisory_xact_lock(key)` returns `false` instead of waiting. They are useful for making sure a cron job runs on only one server at a time. Session level locks stay until the connection closes, so use them with care in a pool.

```js
// session locks belong to one connection, so keep that connection for the whole job
const client = await pool.connect();
try {
  const { rows } = await client.query(
    "SELECT pg_try_advisory_lock($1) AS locked",
    [4242],
  );
  if (rows[0].locked) {
    // run the job here
    await client.query("SELECT pg_advisory_unlock($1)", [4242]);
  }
} finally {
  client.release();
}
```

## 83: How do you implement optimistic locking?

Add a `version` column to the table. Read the row with its version, do your work, and then update only if the version is still the same. Increase the version in the same statement. If no row changed, another writer got there first, so you reload and retry or report a conflict. This avoids holding locks while the user thinks, which suits web forms.

```js
const { rows } = await pool.query(
  "SELECT id, title, version FROM posts WHERE id = $1",
  [id],
);
const post = rows[0];

const result = await pool.query(
  "UPDATE posts SET title = $1, version = version + 1 WHERE id = $2 AND version = $3",
  [newTitle, id, post.version],
);
if (result.rowCount === 0) {
  throw new Error("conflict: the post was changed by someone else");
}
```

## 84: What is a distributed lock and why is it hard?

A distributed lock is a lock that works across several machines or processes, usually backed by a shared store such as Redis, etcd, ZooKeeper or a database. It is hard because machines can crash, networks can split, and a process can pause for a long time, for example during garbage collection. A lock holder may think it still owns the lock after its lease has expired. Make sure the protected resource can detect stale holders.

## 85: How do you build a simple Redis lock in Node.js?

Use `SET key value NX PX ttl`. `NX` makes the set succeed only if the key does not exist, and `PX` sets an expiry in milliseconds, so a crashed holder does not keep the lock forever. Store a random token as the value, and only delete the key later if the value still matches that token. This check must happen atomically, so use a small Lua script.

```js
const { randomUUID } = require("node:crypto");

const token = randomUUID();
const acquired = await client.set("lock:invoice:42", token, {
  NX: true,
  PX: 10000,
});
if (acquired === "OK") {
  try {
    // do the work
  } finally {
    const release = `if redis.call("get", KEYS[1]) == ARGV[1] then
      return redis.call("del", KEYS[1])
    else
      return 0
    end`;
    await client.eval(release, {
      keys: ["lock:invoice:42"],
      arguments: [token],
    });
  }
}
```

## 86: Why must the lock value be unique and checked on release?

If a lock value is not unique, a slow client may release a lock that now belongs to another client. Here is what happens: client A gets the lock, its TTL expires, client B gets the lock, and then A calls `DEL` and deletes B's lock. A random token and a compare-then-delete script prevent this. The check and the delete must be one atomic step, or another client can take the lock between them.

## 87: What is Redlock and what are its criticisms?

Redlock is an algorithm from Redis's author that asks a majority of several independent Redis nodes for the lock. It is meant to survive one node failing. Martin Kleppmann argued that it is unsafe when processes pause or clocks jump, because a client can think it still holds a lock that has expired. His main point is that a lock service alone cannot guarantee correctness, so the protected storage needs fencing tokens.

## 88: What is a fencing token?

A fencing token is a number that increases every time a new lock is granted. The lock holder sends the token with each write to the storage. The storage rejects any write whose token is lower than one it has already seen. This stops an old holder that paused for a long time from overwriting newer data. Databases can enforce this with a monotonic version column in the write condition.

## 89: How do you make an API handle duplicate requests from a double submit?

Ask the client to send an `Idempotency-Key` header, unique per user action. The server stores the key with the result when it first processes the request. When a second request with the same key arrives while the first is still running, it should wait or get a conflict response. Once the first finishes, later requests return the stored result. The key should be stored with a unique constraint so two servers cannot both claim it.

## 90: What is the ABA problem?

The ABA problem happens in compare-and-swap code. A thread reads value A, gets interrupted, and another thread changes A to B and back to A. When the first thread runs its compare-and-swap, it sees A and succeeds, even though the state changed in between. It matters most with pointers to reused memory. Fixes include version counters stored next to the value or garbage collection of the old nodes.

## 91: What is false sharing?

False sharing happens when two threads write to different variables that sit on the same CPU cache line, which is typically 64 bytes. The cores keep invalidating each other's cache, so the program runs slower even though there is no real sharing. In shared memory code, you can avoid it by spacing hot counters far apart, for example by putting each counter in its own 64 byte slot.

```js
// one counter per 64 byte slot instead of packed next to each other
const shared = new SharedArrayBuffer(64 * 4);
const counters = new Int32Array(shared);
const slot = (workerId) => workerId * 16; // 16 Int32 values = 64 bytes
Atomics.add(counters, slot(2), 1);
```

## 92: What is the difference between a lock-based and a lock-free approach?

A lock-based design makes threads wait when another thread holds the lock. A lock-free design lets threads make progress with atomic operations, usually compare-and-swap loops, so one stalled thread cannot block the others. Lock-free code is harder to write and test, and it can still spin under heavy contention. Lock-based code is simpler and is fine for most application code.

## 93: How do you debug a race condition?

Start by reproducing it. Add delays with `setTimeout` or `Atomics.wait` at the suspected points, run the test many times, and use stress tests with many concurrent calls. Log the order of events with a request ID. Then check each read and write to shared state and ask whether another operation can run between them. Fix it by making the read and write one step, and add a test that fails without the fix.

## 94: How do you test code for race conditions?

Write tests that start many concurrent operations at once with `Promise.all` and check the final state. Run them in a loop, because races show up only sometimes. Add small random delays to widen the window. In databases, run two real connections in tests so that locks and isolation levels are exercised. Tests of single operations will never find a race, so test the interleavings.

```js
const { test } = require("node:test");
const assert = require("node:assert");

test("100 concurrent increments add up to 100", async () => {
  let count = 0;
  await Promise.all(
    Array.from({ length: 100 }, async () => {
      const current = count;
      await new Promise((r) => setImmediate(r));
      count = current + 1; // broken on purpose: this loses updates
    }),
  );
  assert.strictEqual(count, 100);
});
```

The test above fails, which shows the bug. Fix the code by doing the update in one step, or by taking a lock around it, and the test passes.

## 95: How do you write to one file from many async tasks safely?

Concurrent `fs.appendFile` calls usually work, but overlapping `writeFile` calls on the same path can produce a mixed or truncated file. Put all writes through one async queue or lock. For full file replacement, write to a temp file and then rename it over the target, because a rename on the same file system replaces the file in one step.

```js
const fs = require("node:fs/promises");

async function saveAtomically(path, data) {
  const tmp = `${path}.${process.pid}.tmp`;
  await fs.writeFile(tmp, data);
  await fs.rename(tmp, path);
}
```

## 96: What happens to a worker thread that throws an uncaught error?

The worker stops, and its `error` event fires on the `Worker` object in the main thread. The other workers and the main thread keep running, unless the main thread has no handler and the error reaches the process. Always attach an `error` listener to each worker, and start a replacement if the worker was part of a pool.

## 97: What is the cost of creating a thread compared with a process?

Creating a thread is cheaper because it shares the address space and most resources with its parent. Creating a process copies or sets up a new address space, file tables and more. Starting a Node.js worker thread takes milliseconds and a bit of memory for a new V8 isolate, while a child process also starts a whole new runtime. Pools avoid the cost for repeated work.

## 98: Why can't you share a regular Map between Node.js workers?

Workers have separate JavaScript heaps. A `Map` lives in one heap, and `postMessage` only sends a copy. Changes made in one worker are not seen by the others. To share state, either send messages to one owner that holds the `Map`, or keep the data in a `SharedArrayBuffer` with a fixed layout that you protect with `Atomics`, or use an external store like Redis.

## 99: How do you run a function once across concurrent callers?

Keep a map of in-flight promises keyed by the operation's name. The first caller starts the work and stores the promise. Later callers get the same promise. Remove the entry when the promise settles, so the next call does fresh work. This is called single-flight or request coalescing.

```js
const inFlight = new Map();

function singleFlight(key, fn) {
  if (inFlight.has(key)) return inFlight.get(key);
  const promise = fn().finally(() => inFlight.delete(key));
  inFlight.set(key, promise);
  return promise;
}
```

## 100: How do you handle concurrent cache refreshes?

Use single-flight for the refresh, so only one request goes to the origin when the cache entry expires. Serve the stale value while the refresh runs if your data can be a little old, which is called stale-while-revalidate. Without this, a popular key that expires can cause a burst of identical requests, which is a thundering herd.

# Advanced Questions (101-150)

## 101: What is a memory model and why does it matter?

A memory model is the set of rules that says which values a read can see when other threads write to memory. CPUs and compilers reorder reads and writes to run faster, so without rules a thread may see writes in a different order than the code wrote them. The memory model tells you which synchronization makes writes visible in order. JavaScript defines its model for `SharedArrayBuffer` and `Atomics` in the ECMAScript spec, and it is based on the C++ model.

## 102: What is sequential consistency?

Sequential consistency means the result of any run looks like all reads and writes from all threads happened in one global order, and each thread's own operations appear in the order its code wrote them. It is the easiest model to reason about. Modern CPUs do not give it for plain memory access, because of store buffers and reordering. `Atomics` operations in JavaScript are sequentially consistent, so they give you this order for the accesses you mark with them.

## 103: Why do plain reads and writes on SharedArrayBuffer not guarantee order?

Non-atomic accesses to a `SharedArrayBuffer` are allowed to be reordered and merged by the compiler and the CPU. One thread may write a data value and then a flag, and another thread may see the flag before the data. The spec treats such races as having undefined visible results. To publish data safely, write the data with plain stores, then set the flag with `Atomics.store`, and read the flag with `Atomics.load` before reading the data.

```js
// writer thread
data[0] = 123; // plain write
Atomics.store(flags, 0, 1); // publish: all earlier writes are visible after this

// reader thread
while (Atomics.load(flags, 0) !== 1) {} // in a worker you can use Atomics.wait instead
const value = data[0]; // safe to read after seeing the flag
```

## 104: What is acquire and release semantics?

A release store makes all writes before it visible to any thread that does an acquire load of the same location and sees the stored value. An acquire load makes sure reads after it see those writes. Together they form a synchronizes-with edge. Sequentially consistent atomics in JavaScript are stronger than this, so acquire and release reasoning still holds, but you get a total order on all atomic operations as well.

## 105: What does Atomics.compareExchange return?

It returns the value that was in memory before the call, not a boolean. If that value equals the expected value, the new value is written. To check for success, compare the returned value to the expected value. This pattern is the basis of spin loops and lock-free updates. It only changes memory when the expected value matches, so the check and the write happen as one step.

## 106: How do you write a lock-free counter that keeps the maximum value?

Read the current value, compute the larger value, and try to write it with `Atomics.compareExchange`. If another thread changed the value in the meantime, the exchange returns a different value, and you retry with it. The loop ends when your value is not bigger or your write succeeds. This is a compare-and-swap loop, and it makes progress as long as some thread succeeds.

```js
function atomicMax(int32, index, candidate) {
  let current = Atomics.load(int32, index);
  while (candidate > current) {
    const seen = Atomics.compareExchange(int32, index, current, candidate);
    if (seen === current) return; // our write went in
    current = seen; // someone else wrote; try again
  }
}
```

## 107: What is lock-free versus wait-free?

A lock-free algorithm guarantees that some thread makes progress in a bounded number of steps, even if other threads are slow or stopped. A wait-free algorithm guarantees that every thread finishes its own operation in a bounded number of steps. Wait-free is stronger and harder to build. A compare-and-swap retry loop is usually lock-free, not wait-free, because one thread can keep losing the race.

## 108: What is the difference between a spinlock and a futex-based lock?

A spinlock keeps the thread busy in a loop until the lock is free, which is fast for very short waits. A futex-based lock first tries the fast path with an atomic operation, and only asks the operating system to sleep the thread when the lock is contended. `Atomics.wait` and `Atomics.notify` play the futex role in JavaScript. Good lock implementations combine a short spin with a sleep, so they are fast under light load and fair under heavy load.

## 109: How does a V8 isolate relate to worker threads?

Each worker thread gets its own V8 isolate, which has its own heap, garbage collector and JavaScript objects. Isolates cannot touch each other's objects, so they communicate by copying messages or by sharing raw memory through `SharedArrayBuffer`. This is why a worker has a startup cost and why you cannot share a plain object. Isolates also have their own event loops, so a blocked worker does not block the main thread.

## 110: What is the actor model?

The actor model is a design where each actor owns its private state and handles one message at a time from a mailbox. Actors never read each other's state directly. They send messages to each other, and each message is processed in order. Because only one message runs inside an actor at a time, the actor's state needs no locks. Erlang, Akka and Orleans are well known actor systems.

## 111: How can you build a simple actor in Node.js?

Give each actor a mailbox, which is a queue of messages, and a loop that takes one message at a time. The actor's state lives in a closure and is only touched inside the loop. Callers send a message with a resolve callback when they want a reply. This gives you single-threaded access to state without a lock, even though many callers send messages at once.

```js
function createActor(initialState, handler) {
  let state = initialState;
  const mailbox = [];
  let running = false;

  async function drain() {
    if (running) return;
    running = true;
    while (mailbox.length > 0) {
      const { message, resolve, reject } = mailbox.shift();
      try {
        state = await handler(state, message);
        resolve(state);
      } catch (err) {
        reject(err);
      }
    }
    running = false;
  }

  return {
    send(message) {
      return new Promise((resolve, reject) => {
        mailbox.push({ message, resolve, reject });
        drain();
      });
    },
  };
}

const counter = createActor(0, async (count, msg) =>
  msg === "inc" ? count + 1 : count,
);
await counter.send("inc");
```

## 112: What are the trade-offs of the actor model?

Actors remove most lock bugs and make state easy to reason about. The costs are that each message has overhead, a slow actor builds a long mailbox, and a request that needs several actors can become hard to follow. Deadlocks can still happen when actors wait for each other's replies in a cycle, and a crashed actor loses its in-memory state unless it persists it. Supervision, where a parent restarts failed children, is the usual answer to crashes.

## 113: What is a CSP-style channel design?

Communicating sequential processes, or CSP, is a model where independent processes pass messages through channels instead of sharing memory. Go channels follow this idea. A channel can be buffered or unbuffered, and a sender can block until a receiver takes the value. In Node.js, you can build a channel from an async queue, or use `MessageChannel` between workers, which is a channel with two ports.

## 114: How does MessageChannel help with worker communication?

`MessageChannel` creates two linked ports. You can send one port to another thread through `postMessage`, and then both sides talk directly without going through the main thread. Messages are copied or transferred just like normal `postMessage`. This is useful when a worker needs a private line to another worker, or when you want to avoid routing every message through a central thread.

## 115: How do you avoid a deadlock in a system with many locks?

Use a global lock order and write it down. Take locks in that order everywhere, and never take a lower one while holding a higher one. Keep the number of locks small by protecting related data with one lock. Use timeouts so a stuck wait becomes an error. Some teams also use lock hierarchy checks in tests, which fail early when the order is broken.

## 116: How do you detect a deadlock in production?

Track how long each lock wait takes and alert when waits exceed a threshold. Dump the state of workers or tasks when a request hangs, and record the lock owners. In databases, look at lock wait views and the deadlock log, because the database detects cycles and aborts one transaction. In Node.js, an event loop lag metric and a count of pending promises help show a stalled system.

## 117: How does a database detect deadlocks?

Most databases keep a wait-for graph of which transaction waits for which. A background check looks for cycles in this graph. When it finds one, it picks a victim, usually the transaction that has done the least work, and rolls it back with an error. Your code must catch that error and retry the transaction. The database does not fix the cause, so reduce how often the same rows are locked in different orders.

## 118: How do you retry a transaction that hit a deadlock or serialization failure?

Catch the error code (for example `40P01` for a PostgreSQL deadlock or `40001` for a serialization failure), wait a short random delay with backoff, and run the whole transaction again from the start. Do not retry only part of it, because the earlier reads may be stale. Limit the number of retries so a hot row does not cause endless loops.

```js
async function withRetry(fn, attempts = 5) {
  for (let i = 1; ; i++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.code === "40P01" || err.code === "40001";
      if (!retryable || i >= attempts) throw err;
      const delay = Math.random() * 50 * 2 ** i;
      await new Promise((r) => setTimeout(r, delay));
    }
  }
}
```

## 119: What is MVCC and how does it reduce locking?

Multi-version concurrency control keeps several versions of each row. A reader sees the version that was committed when its transaction started, so readers do not block writers and writers do not block readers. PostgreSQL and MySQL InnoDB use MVCC. Writers still lock the rows they change, so two writers can still conflict, and snapshot reads can see a view that is not the latest state.

## 120: What is write skew?

Write skew is an anomaly where two transactions read overlapping data, each checks a rule, and each writes to a different row, so the combined result breaks the rule. Snapshot isolation does not prevent it. For example, two doctors each check that at least one other doctor is on call, then both go off call. The fix is to serializable isolation, a lock on the rows that the rule reads, or a constraint in the database.

## 121: What does SERIALIZABLE isolation cost?

Serializable isolation prevents all anomalies, including write skew, but it needs more checks. PostgreSQL uses predicate locks and tracks dependencies between transactions. When it finds a dangerous pattern, it aborts one transaction with a serialization failure, and the client must retry. The cost is more aborts and retries under contention, so use it only for the parts of the app that need it.

## 122: How do you handle a long running transaction safely?

Keep transactions short, and do not call external APIs while holding locks. Long transactions hold row locks, block vacuum in PostgreSQL, and keep old row versions alive. Set `idle_in_transaction_session_timeout` or the equivalent to stop forgotten transactions. Move slow work outside the transaction, and use a status column to mark the work as in progress.

## 123: How do you run idempotent consumers for a message queue?

Messages can be delivered more than once, so the consumer must handle duplicates. Store a unique message or event ID in the same transaction as the side effect, with a unique constraint. If the insert fails because the ID exists, the work was already done, so acknowledge the message and skip it. This gives effectively once processing for the database effect.

```js
async function handleOrder(client, message) {
  const { rows } = await client.query(
    "INSERT INTO processed_messages (id) VALUES ($1) ON CONFLICT DO NOTHING RETURNING id",
    [message.id],
  );
  if (rows.length === 0) return; // already processed
  await client.query("UPDATE orders SET status = $1 WHERE id = $2", [
    "paid",
    message.orderId,
  ]);
}
```

## 124: How do you ensure only one instance of a job runs across many servers?

Use a lock with a lease, such as a database row with an expiry time, a PostgreSQL advisory lock or a Redis lock with a TTL. The job renews the lease while it runs and stops if renewal fails. For strict correctness, pair the lock with a fencing token that the job's writes check. Cron platforms that run one copy at a time also solve this, but check their guarantees, because many give at-least-once runs.

## 125: What is a lease?

A lease is a lock that expires after a set time unless the holder renews it. Leases protect the system when a holder crashes, because the lock frees itself. The risk is that a holder can pause, for example during a long garbage collection, and keep acting after its lease expired. Use a lease with a fencing token, or check the lease before every write that matters.

## 126: How does the event loop handle a promise and a timer scheduled in the same tick?

Promise callbacks are microtasks, and they run as soon as the current script finishes, before any timer. A `setTimeout` with delay 0 runs in the timers phase of the next loop iteration, so the promise callback always goes first. This is true even if the timer was scheduled first in the code. Knowing this ordering helps when you debug code that depends on the order of callbacks.

## 127: Why can a microtask loop starve the event loop?

The event loop runs all queued microtasks before it moves on to timers or I/O. If a promise callback schedules another promise callback that schedules another, the queue never empties, so no timers or I/O callbacks run. The same happens with `process.nextTick` callbacks that keep adding more ticks. The fix is to break the chain with a macrotask, such as `setImmediate`, once in a while.

## 128: What is the phase order of the Node.js event loop?

Each loop iteration runs these phases in order: timers, pending callbacks, idle and prepare, poll, check and close callbacks. Between phases, Node runs the `process.nextTick` queue and the promise microtask queue. The poll phase waits for I/O, but only as long as needed for the next timer. Knowing the order explains why `setImmediate` runs before a timer when both are scheduled from an I/O callback.

## 129: How does async/await differ from raw promise chains at runtime?

`await` does not start a new thread. It pauses the async function, saves its state, and resumes it as a microtask when the awaited promise settles. Each `await` adds a microtask hop, so code with many awaits in a loop can be slower than a `Promise.all` batch. The compiled code is a state machine, and the observable ordering matches a promise chain.

## 130: How do you use AbortController to stop a group of async tasks?

Create one `AbortController` per group, pass its signal to every task, and listen for the abort event where a task needs cleanup. When one task fails, you call `controller.abort()`, and the other tasks stop at their next signal check. Remember that abort only stops code that listens for it. Network calls and timers stop on their own, but your own loops must check `signal.aborted`.

## 131: What are the limits of cancellation in async code?

Cancellation is cooperative. A task must check the signal or be built on APIs that honor it. A CPU loop without checks cannot be cancelled, and a worker thread continues until it exits or gets a message to stop. Cancellation also races with completion, so a task may finish just after you aborted it, and the caller must treat the result as possibly late. Design the cleanup to be safe in both cases.

## 132: How would you design a rate limiter that works across many instances?

A per-instance limiter does not limit the total, so keep the counters in a shared store. A token bucket in Redis uses a Lua script that refills tokens based on elapsed time and takes one if available, all in one atomic step. A fixed window counter with `INCR` and `EXPIRE` is simpler but allows bursts at window edges. Pick the algorithm based on how strict the limit must be.

## 133: How do you make a counter that works correctly across many servers?

A single `INCR` in Redis or an `UPDATE counter = counter + 1` in SQL is atomic on the server, so every server can increment without locks in the app. Avoid reading the value, adding one in the app, and writing it back. For very high write rates, use sharded counters that each server updates separately, then sum them on read. This trades exact reads for much higher throughput.

## 134: What is eventual consistency and how does it relate to concurrency?

Eventual consistency means replicas may disagree for a while, but they converge when writes stop. Concurrent writes to different replicas can conflict, and the system must decide the winner. Last writer wins is simple but can lose data. CRDTs and version vectors let some data merge without losing updates. Your app must decide which conflicts are acceptable for each kind of data.

## 135: What is a version vector?

A version vector is a map from node IDs to counters that tracks how each replica has changed an item. Comparing two vectors tells you whether one write happened before the other or whether the writes were concurrent. Concurrent writes can be kept as siblings for the app to merge. Dynamo-style stores and some sync engines use this idea to detect conflicts without a global clock.

## 136: What is a hybrid logical clock?

A hybrid logical clock combines physical time with a logical counter. It gives timestamps that are close to wall clock time, and it orders events that happen on one node even when clocks are slightly off. It is used in some distributed databases to order writes across nodes. Physical clocks alone can jump backward or drift, so they cannot safely order concurrent writes.

## 137: Why are wall clock timestamps unsafe for ordering writes?

Clocks on different machines drift and can be corrected backward by time sync. Two writes with timestamps can be ordered wrong, so the later write in real time may lose. Last write wins by timestamp can drop a valid update. Use a logical version, a sequence from the database, or a hybrid logical clock when you need an order.

## 138: How do you make a read-modify-write operation safe on a Node.js cache like Redis?

Use an atomic command when one exists, such as `INCR`, `HINCRBY` or `SADD`. For more complex changes, use a Lua script, which Redis runs as one command without interleaving. Use `WATCH` with `MULTI` and `EXEC` for optimistic locking when the change must read several keys. Avoid `GET` then `SET` from the app, because another client can change the key in between.

```js
// Lua runs atomically inside Redis: only one call can take the last ticket
const script = `
  local left = tonumber(redis.call('GET', KEYS[1]) or '0')
  if left > 0 then
    redis.call('DECR', KEYS[1])
    return 1
  end
  return 0
`;
const taken = await client.eval(script, { keys: ["tickets:event:7"] });
```

## 139: What is the cost of a memory fence in hot loops?

A fence or a sequentially consistent atomic operation can cost tens of nanoseconds on modern CPUs, more under contention, because it forces cache and store buffer work. In a tight loop, that cost adds up fast. The usual approach is to keep the loop local, use plain variables inside each thread, and publish the result once at the end with one atomic write. Measure before you optimize, because the cost depends on the CPU.

## 140: How do you choose between a mutex, atomics and a message queue?

Use a mutex when several fields must change together and the critical section is short. Use atomics when you update one number or flag, such as a counter, a status or a lock word, and you need no more than that. Use a message queue or actor when the work is a stream of commands, and you want one owner for the state. Pick the simplest one that keeps the invariant.

## 141: How do you scale a single-threaded Node.js server that does CPU work?

Measure first, then move the expensive parts to a worker pool, so the main thread keeps serving I/O. Keep messages small, transfer buffers when possible, and cache results that repeat. Run several processes with `cluster` or a process manager if one event loop cannot handle the traffic. Add backpressure, so a long queue does not grow until memory runs out.

## 142: How do you find where the event loop is blocked?

Use `perf_hooks.monitorEventLoopDelay` to get a histogram of how late timers fire, and log the p99 value. Run `node --cpu-prof` or `--prof` under load to see which functions take the time. Compare the CPU profile with the requests that are slow. A block shows as a long gap with no I/O, while slow I/O shows as waiting in the poll phase.

```js
const { monitorEventLoopDelay } = require("node:perf_hooks");
const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setInterval(() => {
  console.log("event loop p99 ms:", histogram.percentile(99) / 1e6);
  histogram.reset();
}, 10000);
```

## 143: Why is Promise.all with unbounded input a risk?

`Promise.all` starts every task at once, so a list of 100,000 URLs opens 100,000 connections or allocates a huge amount of memory. This can crash the process or overload the remote service. Limit concurrency with a pool or a semaphore, and feed tasks in batches. The code looks simple, but it moves the load limit from your code to the network and the kernel.

## 144: What is the thundering herd problem?

A thundering herd happens when many waiters wake up for one event, and only one can take it. Each woken waiter competes for the same resource, so most of the work is wasted, and the resource gets overloaded at the moment it is most fragile. Fixes include waking one waiter instead of all, jittered expiry for caches, and single-flight for refreshes.

## 145: How do you make a Node.js HTTP server safe under a burst of identical requests?

Coalesce identical in-flight requests with single-flight, keyed by the request's cache key. Add a short cache for the result, so later requests in the next second skip the origin. Set timeouts on upstream calls, and shed load with a fast error when the queue is full. Combine these so one popular key does not turn into a flood of database queries.

## 146: What is a bulkhead pattern?

A bulkhead splits resources into separate pools, so a slow or failing dependency cannot use up everything. For example, give the payment API its own pool of 10 connections and the search API another pool of 20. If payments hang, only their pool fills, and search still works. It is a way to limit how much damage one concurrency problem can do.

## 147: What are the risks of using a global lock in a Node.js service?

A global lock turns parallel work into a line, so throughput drops to one request at a time for that section. It also hides how often the code waits, which makes performance problems hard to see. If the lock holder awaits network calls, the whole service stalls behind one slow call. Prefer per-key locks, short critical sections and designs that need no shared lock.

## 148: How do you implement per-key locking in Node.js?

Keep a map from key to a mutex or a promise chain. When a request needs a key, it chains onto the promise stored for that key. The chain runs one task at a time per key, while different keys run in parallel. Delete the map entry when the chain is idle, so the map does not grow forever.

```js
const chains = new Map();

function withKeyLock(key, task) {
  const previous = chains.get(key) ?? Promise.resolve();
  const next = previous.catch(() => {}).then(task);
  chains.set(key, next);
  next.finally(() => {
    if (chains.get(key) === next) chains.delete(key);
  });
  return next;
}
```

## 149: Walk through how you would fix a race in an order checkout where two requests buy the last item.

Start by finding the check and the write. The bug is a read of stock in JavaScript, then an await, then a write that subtracts one. Replace it with one conditional update in the database, such as `UPDATE items SET stock = stock - 1 WHERE id = $1 AND stock > 0`, and check the row count. If the row count is zero, return an out-of-stock error. Wrap the order insert in the same transaction, add a test that sends 50 concurrent checkouts for 10 items, and confirm that exactly 10 succeed.

## 150: How would you design concurrency control for a system that processes payments and must never charge twice?

Give each payment attempt an idempotency key from the client, and store it with a unique constraint before calling the payment provider. Record the provider's result in the same database, and treat a timeout as unknown, not as failure. Reconcile unknown results by querying the provider with the same key. Use a lease with a fencing token for the worker that calls the provider, so an old worker cannot send a stale charge. Keep each step idempotent, so a retry at any point is safe.
