# Python asyncio Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about asyncio, the Python standard library for concurrent code written with `async` and `await`. The questions split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers target Python 3.14, the latest stable release I could confirm. Where an API arrived in 3.11 or 3.12, the answer says so. Examples use only the standard library unless a question names a third-party package. Code is written for Python 3.11 or newer, so `asyncio.TaskGroup` and `asyncio.timeout()` are available.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is asyncio?](#1-what-is-asyncio)
- [2: What does calling an async def function return?](#2-what-does-calling-an-async-def-function-return)
- [3: What does the await keyword do?](#3-what-does-the-await-keyword-do)
- [4: How do you start an asyncio program?](#4-how-do-you-start-an-asyncio-program)
- [5: Does asyncio run Python code in parallel?](#5-does-asyncio-run-python-code-in-parallel)
- [6: What is the event loop in asyncio, and how is it like the Node.js event loop?](#6-what-is-the-event-loop-in-asyncio-and-how-is-it-like-the-nodejs-event-loop)
- [7: Why does Python sometimes print "coroutine was never awaited"?](#7-why-does-python-sometimes-print-coroutine-was-never-awaited)
- [8: What is the difference between a coroutine and a Task?](#8-what-is-the-difference-between-a-coroutine-and-a-task)
- [9: How do you run several coroutines at the same time?](#9-how-do-you-run-several-coroutines-at-the-same-time)
- [10: What does asyncio.create_task do?](#10-what-does-asynciocreate_task-do)
- [11: What does asyncio.sleep do, and why not use time.sleep?](#11-what-does-asynciosleep-do-and-why-not-use-timesleep)
- [12: What kinds of objects can you await?](#12-what-kinds-of-objects-can-you-await)
- [13: What is a Future?](#13-what-is-a-future)
- [14: What happens to other tasks when one task in gather raises an exception?](#14-what-happens-to-other-tasks-when-one-task-in-gather-raises-an-exception)
- [15: What does return_exceptions=True do in gather?](#15-what-does-return_exceptionstrue-do-in-gather)
- [16: What is asyncio.wait_for used for?](#16-what-is-asynciowait_for-used-for)
- [17: What is asyncio.to_thread used for?](#17-what-is-asyncioto_thread-used-for)
- [18: What does async with do?](#18-what-does-async-with-do)
- [19: What does async for do?](#19-what-does-async-for-do)
- [20: What is an async generator?](#20-what-is-an-async-generator)
- [21: What is asyncio.Queue and when do you use it?](#21-what-is-asyncioqueue-and-when-do-you-use-it)
- [22: What is asyncio.Lock for?](#22-what-is-asynciolock-for)
- [23: What is asyncio.Semaphore used for?](#23-what-is-asynciosemaphore-used-for)
- [24: What is asyncio.Event?](#24-what-is-asyncioevent)
- [25: What does asyncio.as_completed return?](#25-what-does-asyncioas_completed-return)
- [26: What do asyncio.get_running_loop and asyncio.current_task return?](#26-what-do-asyncioget_running_loop-and-asynciocurrent_task-return)
- [27: What is asyncio.CancelledError?](#27-what-is-asynciocancellederror)
- [28: How do you cancel a task?](#28-how-do-you-cancel-a-task)
- [29: What does asyncio.shield do?](#29-what-does-asyncioshield-do)
- [30: Can you use await outside an async function?](#30-can-you-use-await-outside-an-async-function)
- [31: What happens if you call asyncio.run inside a running loop?](#31-what-happens-if-you-call-asynciorun-inside-a-running-loop)
- [32: How do you give a task a name?](#32-how-do-you-give-a-task-a-name)
- [33: What is asyncio.Condition used for?](#33-what-is-asynciocondition-used-for)
- [34: What is asyncio.Runner?](#34-what-is-asynciorunner)
- [35: What happens if you call a blocking function inside a coroutine?](#35-what-happens-if-you-call-a-blocking-function-inside-a-coroutine)
- [36: What is asyncio.timeout and how is it different from wait_for?](#36-what-is-asynciotimeout-and-how-is-it-different-from-wait_for)
- [37: What does await asyncio.sleep(0) do?](#37-what-does-await-asynciosleep0-do)
- [38: What is an async comprehension?](#38-what-is-an-async-comprehension)
- [39: What does asyncio.wait return?](#39-what-does-asynciowait-return)
- [40: How do you send work from a thread to the event loop?](#40-how-do-you-send-work-from-a-thread-to-the-event-loop)
- [41: How is asyncio.Lock different from threading.Lock?](#41-how-is-asynciolock-different-from-threadinglock)
- [42: What is function coloring?](#42-what-is-function-coloring)
- [43: How do you read the result of a Task?](#43-how-do-you-read-the-result-of-a-task)
- [44: Can you await the same coroutine twice?](#44-can-you-await-the-same-coroutine-twice)
- [45: How do you check whether a Task is done, cancelled or failed?](#45-how-do-you-check-whether-a-task-is-done-cancelled-or-failed)
- [46: How do you collect all items from an async generator into a list?](#46-how-do-you-collect-all-items-from-an-async-generator-into-a-list)
- [47: How do you open a TCP connection with asyncio?](#47-how-do-you-open-a-tcp-connection-with-asyncio)
- [48: How do you run an external program from asyncio?](#48-how-do-you-run-an-external-program-from-asyncio)
- [49: What does debug mode do in asyncio?](#49-what-does-debug-mode-do-in-asyncio)
- [50: Which Python version first added asyncio.run?](#50-which-python-version-first-added-asynciorun)

### Moderate Questions (51-100)

- [51: Why use asyncio.TaskGroup instead of gather?](#51-why-use-asynciotaskgroup-instead-of-gather)
- [52: What is an ExceptionGroup and how do you catch it?](#52-what-is-an-exceptiongroup-and-how-do-you-catch-it)
- [53: What happens to sibling tasks when one TaskGroup task fails?](#53-what-happens-to-sibling-tasks-when-one-taskgroup-task-fails)
- [54: How do you set an absolute deadline with asyncio.timeout_at?](#54-how-do-you-set-an-absolute-deadline-with-asynciotimeout_at)
- [55: How did asyncio.wait_for change in Python 3.12?](#55-how-did-asynciowait_for-change-in-python-312)
- [56: How do you know whether a timeout block actually timed out?](#56-how-do-you-know-whether-a-timeout-block-actually-timed-out)
- [57: What is the eager task factory in Python 3.12?](#57-what-is-the-eager-task-factory-in-python-312)
- [58: What is a task factory?](#58-what-is-a-task-factory)
- [59: How does Queue.shutdown work in Python 3.13?](#59-how-does-queueshutdown-work-in-python-313)
- [60: How do you process a long list with a fixed concurrency limit?](#60-how-do-you-process-a-long-list-with-a-fixed-concurrency-limit)
- [61: How do you retry an async call with exponential backoff?](#61-how-do-you-retry-an-async-call-with-exponential-backoff)
- [62: How do you run a background task without losing its errors?](#62-how-do-you-run-a-background-task-without-losing-its-errors)
- [63: What does add_done_callback do on a Task?](#63-what-does-add_done_callback-do-on-a-task)
- [64: What is asyncio.Barrier?](#64-what-is-asynciobarrier)
- [65: What is asyncio.BoundedSemaphore and how is it different?](#65-what-is-asyncioboundedsemaphore-and-how-is-it-different)
- [66: How do you set connection limits with aiohttp?](#66-how-do-you-set-connection-limits-with-aiohttp)
- [67: How is loop.run_in_executor different from asyncio.to_thread?](#67-how-is-looprun_in_executor-different-from-asyncioto_thread)
- [68: How do you schedule a plain callback to run later?](#68-how-do-you-schedule-a-plain-callback-to-run-later)
- [69: How do you run CPU-heavy work without blocking the loop?](#69-how-do-you-run-cpu-heavy-work-without-blocking-the-loop)
- [70: Why does the process pool example need a main module guard?](#70-why-does-the-process-pool-example-need-a-main-module-guard)
- [71: How do contextvars flow into asyncio tasks?](#71-how-do-contextvars-flow-into-asyncio-tasks)
- [72: How do you run a task with a specific context?](#72-how-do-you-run-a-task-with-a-specific-context)
- [73: How do you write your own async iterator?](#73-how-do-you-write-your-own-async-iterator)
- [74: When do you write an async context manager as a class instead of a generator?](#74-when-do-you-write-an-async-context-manager-as-a-class-instead-of-a-generator)
- [75: What is contextlib.aclosing for?](#75-what-is-contextlibaclosing-for)
- [76: What happens to unfinished async generators when asyncio.run ends?](#76-what-happens-to-unfinished-async-generators-when-asynciorun-ends)
- [77: What happens when you cancel a task that is awaiting gather?](#77-what-happens-when-you-cancel-a-task-that-is-awaiting-gather)
- [78: How does asyncio.run handle Ctrl+C?](#78-how-does-asynciorun-handle-ctrlc)
- [79: How do you react to SIGTERM in an asyncio service?](#79-how-do-you-react-to-sigterm-in-an-asyncio-service)
- [80: How do you write async unit tests with the standard library?](#80-how-do-you-write-async-unit-tests-with-the-standard-library)
- [81: What is AsyncMock and how do you use it?](#81-what-is-asyncmock-and-how-do-you-use-it)
- [82: How do you test async code with pytest?](#82-how-do-you-test-async-code-with-pytest)
- [83: How do you read a regular file without blocking the event loop?](#83-how-do-you-read-a-regular-file-without-blocking-the-event-loop)
- [84: How do you write a simple TCP server with asyncio?](#84-how-do-you-write-a-simple-tcp-server-with-asyncio)
- [85: How do you take the first successful result from several attempts?](#85-how-do-you-take-the-first-successful-result-from-several-attempts)
- [86: How do you run a periodic job and stop it cleanly?](#86-how-do-you-run-a-periodic-job-and-stop-it-cleanly)
- [87: What happens to unfinished tasks when asyncio.run returns?](#87-what-happens-to-unfinished-tasks-when-asynciorun-returns)
- [88: How do you cancel every other task in the program?](#88-how-do-you-cancel-every-other-task-in-the-program)
- [89: How do you stop many callers from fetching the same thing twice?](#89-how-do-you-stop-many-callers-from-fetching-the-same-thing-twice)
- [90: What does "Task was destroyed but it is pending" mean?](#90-what-does-task-was-destroyed-but-it-is-pending-mean)
- [91: Which clock should you use for deadlines in asyncio?](#91-which-clock-should-you-use-for-deadlines-in-asyncio)
- [92: How do you use a database pool with asyncio?](#92-how-do-you-use-a-database-pool-with-asyncio)
- [93: How do you wait for all items in a queue to be processed by several workers?](#93-how-do-you-wait-for-all-items-in-a-queue-to-be-processed-by-several-workers)
- [94: Why can a loop of await calls be slow?](#94-why-can-a-loop-of-await-calls-be-slow)
- [95: How do you pass an exception from a producer to a consumer through a Queue?](#95-how-do-you-pass-an-exception-from-a-producer-to-a-consumer-through-a-queue)
- [96: When should you use an asyncio.Future instead of an Event?](#96-when-should-you-use-an-asynciofuture-instead-of-an-event)
- [97: How do you limit calls to a rate, such as 5 per second?](#97-how-do-you-limit-calls-to-a-rate-such-as-5-per-second)
- [98: How do you stream a large HTTP response with aiohttp?](#98-how-do-you-stream-a-large-http-response-with-aiohttp)
- [99: What does an exception inside a fire-and-forget task look like if nobody awaits it?](#99-what-does-an-exception-inside-a-fire-and-forget-task-look-like-if-nobody-awaits-it)
- [100: What are the most common asyncio mistakes?](#100-what-are-the-most-common-asyncio-mistakes)

### Advanced Questions (101-150)

- [101: What does one iteration of the asyncio event loop do?](#101-what-does-one-iteration-of-the-asyncio-event-loop-do)
- [102: How does a coroutine hand control back to the event loop?](#102-how-does-a-coroutine-hand-control-back-to-the-event-loop)
- [103: What is the difference between the selector and proactor event loops?](#103-what-is-the-difference-between-the-selector-and-proactor-event-loops)
- [104: Which event loop does asyncio use on Windows by default?](#104-which-event-loop-does-asyncio-use-on-windows-by-default)
- [105: What is uvloop and when would you use it?](#105-what-is-uvloop-and-when-would-you-use-it)
- [106: How do you choose the event loop implementation?](#106-how-do-you-choose-the-event-loop-implementation)
- [107: Why was asyncio.get_event_loop() changed and deprecated?](#107-why-was-asyncioget_event_loop-changed-and-deprecated)
- [108: What are asyncio event loop policies, and why are they being removed?](#108-what-are-asyncio-event-loop-policies-and-why-are-they-being-removed)
- [109: What is the cancelling counter in asyncio.Task?](#109-what-is-the-cancelling-counter-in-asynciotask)
- [110: When do you call Task.uncancel()?](#110-when-do-you-call-taskuncancel)
- [111: How does asyncio.timeout decide between TimeoutError and CancelledError?](#111-how-does-asynciotimeout-decide-between-timeouterror-and-cancellederror)
- [112: Why is swallowing CancelledError dangerous?](#112-why-is-swallowing-cancellederror-dangerous)
- [113: How is Task.cancel different from Future.cancel?](#113-how-is-taskcancel-different-from-futurecancel)
- [114: How do async generator hooks work?](#114-how-do-async-generator-hooks-work)
- [115: What is the slow callback warning in asyncio?](#115-what-is-the-slow-callback-warning-in-asyncio)
- [116: How does asyncio apply backpressure to a writing protocol?](#116-how-does-asyncio-apply-backpressure-to-a-writing-protocol)
- [117: When should you use Protocols instead of streams?](#117-when-should-you-use-protocols-instead-of-streams)
- [118: How does StreamWriter.drain work, and how do you tune the buffer?](#118-how-does-streamwriterdrain-work-and-how-do-you-tune-the-buffer)
- [119: How do you build a pipeline with backpressure?](#119-how-do-you-build-a-pipeline-with-backpressure)
- [120: How much does a task cost, and what happens when you create millions at once?](#120-how-much-does-a-task-cost-and-what-happens-when-you-create-millions-at-once)
- [121: How does asyncio fit with free-threaded Python?](#121-how-does-asyncio-fit-with-free-threaded-python)
- [122: Can you run several event loops at the same time?](#122-can-you-run-several-event-loops-at-the-same-time)
- [123: What does the "is bound to a different event loop" error mean?](#123-what-does-the-is-bound-to-a-different-event-loop-error-mean)
- [124: How do you expose an async library through a sync API?](#124-how-do-you-expose-an-async-library-through-a-sync-api)
- [125: How big is the default thread pool used by asyncio.to_thread?](#125-how-big-is-the-default-thread-pool-used-by-asyncioto_thread)
- [126: How do you change the default thread pool size?](#126-how-do-you-change-the-default-thread-pool-size)
- [127: What security problems do asyncio servers have that synchronous ones don't?](#127-what-security-problems-do-asyncio-servers-have-that-synchronous-ones-dont)
- [128: How does the StreamReader limit protect a server?](#128-how-does-the-streamreader-limit-protect-a-server)
- [129: How do you design graceful shutdown for an asyncio service?](#129-how-do-you-design-graceful-shutdown-for-an-asyncio-service)
- [130: A service hangs after you cancel a task. What do you check?](#130-a-service-hangs-after-you-cancel-a-task-what-do-you-check)
- [131: How do you measure event loop lag in production?](#131-how-do-you-measure-event-loop-lag-in-production)
- [132: How do you give a whole request one time budget across several calls?](#132-how-do-you-give-a-whole-request-one-time-budget-across-several-calls)
- [133: How do you fetch 10,000 URLs without running out of sockets?](#133-how-do-you-fetch-10000-urls-without-running-out-of-sockets)
- [134: How do you call a blocking library from an async web app?](#134-how-do-you-call-a-blocking-library-from-an-async-web-app)
- [135: How can subprocesses leave zombie processes behind?](#135-how-can-subprocesses-leave-zombie-processes-behind)
- [136: Are asyncio locks fair?](#136-are-asyncio-locks-fair)
- [137: How can one task starve the others?](#137-how-can-one-task-starve-the-others)
- [138: Can a finalizer method await something?](#138-can-a-finalizer-method-await-something)
- [139: Why is nesting event loops risky?](#139-why-is-nesting-event-loops-risky)
- [140: What happens to the inner exception when asyncio.shield's outer task is cancelled?](#140-what-happens-to-the-inner-exception-when-asyncioshields-outer-task-is-cancelled)
- [141: What is the difference between asyncio.Future and concurrent.futures.Future?](#141-what-is-the-difference-between-asynciofuture-and-concurrentfuturesfuture)
- [142: Does asyncio guarantee the order in which tasks run?](#142-does-asyncio-guarantee-the-order-in-which-tasks-run)
- [143: What is the difference between put_nowait and put, and get_nowait and get?](#143-what-is-the-difference-between-put_nowait-and-put-and-get_nowait-and-get)
- [144: Why is TaskGroup better than create_task for structured concurrency?](#144-why-is-taskgroup-better-than-create_task-for-structured-concurrency)
- [145: How do you choose between asyncio, threads and processes?](#145-how-do-you-choose-between-asyncio-threads-and-processes)
- [146: How do you make async code testable with fake time?](#146-how-do-you-make-async-code-testable-with-fake-time)
- [147: What do you use to see what a running asyncio program is doing?](#147-what-do-you-use-to-see-what-a-running-asyncio-program-is-doing)
- [148: How would you design a web crawler with asyncio?](#148-how-would-you-design-a-web-crawler-with-asyncio)
- [149: What are the risks of creating a task inside a loop that runs forever?](#149-what-are-the-risks-of-creating-a-task-inside-a-loop-that-runs-forever)
- [150: How would you explain asyncio's model to a Node.js developer in one interview answer?](#150-how-would-you-explain-asyncios-model-to-a-nodejs-developer-in-one-interview-answer)

---

# Easy Questions (1-50)

## 1: What is asyncio?

asyncio is the standard library module for writing concurrent code with coroutines. It lets one thread handle many I/O-bound jobs, such as network calls, database queries and timers, by switching to another job whenever the current one has to wait. Many popular libraries are built on it, including aiohttp, asyncpg and the uvicorn server.

## 2: What does calling an async def function return?

It returns a coroutine object. The body of the function does not run at that point. The body runs only when the coroutine is awaited, or when it is wrapped in a task and scheduled on the event loop.

```python
async def fetch_name():
    return "ada"

coro = fetch_name()
print(type(coro))  # <class 'coroutine'>
coro.close()
```

## 3: What does the await keyword do?

`await` pauses the current coroutine until the awaited object finishes. While it is paused, the event loop can run other tasks. When the awaited object finishes, the coroutine resumes and the `await` expression evaluates to the result. You can only use `await` inside an `async def` function, or at the top level of an asyncio REPL.

## 4: How do you start an asyncio program?

Call `asyncio.run()` with your main coroutine. It creates a new event loop, runs the coroutine until it finishes, closes the loop and returns the result. Call it once, at the entry point of the program.

```python
import asyncio

async def main():
    await asyncio.sleep(1)
    print("done")

asyncio.run(main())
```

## 5: Does asyncio run Python code in parallel?

No. An event loop runs on a single thread, so only one coroutine runs at any moment. Concurrency comes from switching between coroutines at `await` points. This helps a lot with I/O-bound work, where most of the time is spent waiting. It does not make CPU-heavy code faster, because there is still only one thread doing the computing.

## 6: What is the event loop in asyncio, and how is it like the Node.js event loop?

The event loop keeps track of ready callbacks, timers and I/O events, and resumes each coroutine when it can continue. Both systems run one thread, use a loop to pick the next piece of ready work, and hand slow I/O to the operating system. The main difference is timing. A Promise in Node starts running as soon as it is created, but a Python coroutine does not start until it is awaited or wrapped in a task.

## 7: Why does Python sometimes print "coroutine was never awaited"?

You called an `async def` function but did not await it or schedule it. The call only created a coroutine object, so its body never ran, and Python warns you when that object is garbage collected. Add `await`, or pass the coroutine to `asyncio.create_task()` or `asyncio.gather()`.

```python
async def save():
    print("saved")

async def main():
    save()          # warning: the coroutine is never run
    await save()    # correct
```

## 8: What is the difference between a coroutine and a Task?

A coroutine is a paused function body. When you await a coroutine directly, it runs inside the current task. A Task wraps a coroutine and hands it to the event loop, so it runs on its own and can overlap with other tasks. You create a Task with `asyncio.create_task()`.

## 9: How do you run several coroutines at the same time?

Pass them to `asyncio.gather()`. It waits for all of them and returns a list of results in the same order as the inputs, not in the order they finished.

```python
import asyncio

async def job(name, delay):
    await asyncio.sleep(delay)
    return f"{name} finished"

async def main():
    results = await asyncio.gather(job("a", 2), job("b", 1))
    print(results)  # ['a finished', 'b finished'], after about 2 seconds

asyncio.run(main())
```

## 10: What does asyncio.create_task do?

It wraps a coroutine in a Task, schedules it on the running event loop and returns the Task at once. The task begins running the next time the current coroutine yields control at an `await`. The docs say to keep a reference to the task until it finishes, because the loop only holds a weak reference to it, and a task with no strong reference can be garbage collected while it is still running.

## 11: What does asyncio.sleep do, and why not use time.sleep?

`await asyncio.sleep(seconds)` pauses only the current coroutine, and lets other tasks run during the wait. `time.sleep()` blocks the whole thread, so no other coroutine can run until it returns. Inside async code, always use `asyncio.sleep()`.

## 12: What kinds of objects can you await?

Anything that counts as awaitable. The three common kinds are coroutines, Tasks and Futures. A class can also be awaitable by defining an `__await__` method that returns an iterator. Most application code only awaits coroutines and tasks.

## 13: What is a Future?

A Future is a low-level object that holds a result which will be set later. A Task is a subclass of Future that also drives a coroutine. Application code rarely creates Futures directly. Library code uses them to connect callback-based APIs with coroutines, and `loop.create_future()` creates one.

## 14: What happens to other tasks when one task in gather raises an exception?

By default, the exception is raised in the code that awaits `gather()` as soon as it happens. The other awaitables are not cancelled, so they keep running in the background. If you want them stopped, you need to cancel them yourself, or use `asyncio.TaskGroup` (covered later).

## 15: What does return_exceptions=True do in gather?

With that flag, `gather()` does not raise the first error. Each exception is returned as an item in the result list, next to the normal results. This is useful when partial failure is acceptable and you want to check each result.

```python
results = await asyncio.gather(job_a(), job_b(), return_exceptions=True)
for item in results:
    if isinstance(item, Exception):
        print("failed:", item)
    else:
        print("ok:", item)
```

## 16: What is asyncio.wait_for used for?

It waits for an awaitable, but only for a limited number of seconds. If the time runs out, it cancels the awaitable and raises `TimeoutError`. Since Python 3.11, `asyncio.TimeoutError` is the same object as the built-in `TimeoutError`.

```python
try:
    result = await asyncio.wait_for(fetch_report(), timeout=5)
except TimeoutError:
    print("the report took longer than 5 seconds")
```

## 17: What is asyncio.to_thread used for?

It runs a blocking function in a worker thread from the default thread pool. It returns an awaitable for the result, so the event loop keeps serving other tasks while the function runs. Use it for blocking calls that have no async version, such as a slow file read or a CPU-light library call.

```python
import asyncio
import time

def slow_read():
    time.sleep(1)
    return "data"

async def main():
    data = await asyncio.to_thread(slow_read)
    print(data)

asyncio.run(main())
```

## 18: What does async with do?

`async with` works like `with`, but both the setup and the cleanup can await. The object must define an async enter method and an async exit method. Those are called on entry and exit, so the cleanup can wait for I/O such as closing a connection. The `contextlib.asynccontextmanager` decorator lets you write one as a generator.

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def connection():
    print("open")
    try:
        yield "conn"
    finally:
        print("close")

async def main():
    async with connection() as conn:
        print("using", conn)
```

## 19: What does async for do?

It loops over an async iterable, which is an object that gives back awaitables for its next items. Each step can wait without blocking the event loop. Use it with async generators, streams and many libraries that return results over time.

```python
async def main():
    async for line in read_lines_from_socket():
        print(line)
```

## 20: What is an async generator?

It is a function written with `async def` that contains `yield`. Each `await` inside it can pause, and each `yield` produces one value for the consumer. You read its values with `async for`.

```python
import asyncio

async def ticker(count):
    for i in range(count):
        await asyncio.sleep(0.1)
        yield i

async def main():
    async for n in ticker(3):
        print(n)

asyncio.run(main())
```

## 21: What is asyncio.Queue and when do you use it?

`asyncio.Queue` is a first-in, first-out queue for passing items between tasks. A producer calls `await queue.put(item)` and a consumer calls `await queue.get()`. If the queue was created with `maxsize`, `put()` waits while the queue is full, which gives you back pressure. Consumers call `task_done()` after each item, and `await queue.join()` waits until every item has been processed.

```python
import asyncio

async def producer(queue):
    for i in range(3):
        await queue.put(i)
    await queue.put(None)  # tells the consumer to stop

async def consumer(queue):
    while True:
        item = await queue.get()
        if item is None:
            break
        print("got", item)
        queue.task_done()

async def main():
    queue = asyncio.Queue(maxsize=10)
    await asyncio.gather(producer(queue), consumer(queue))

asyncio.run(main())
```

## 22: What is asyncio.Lock for?

An `asyncio.Lock` makes sure only one task at a time runs a protected block. Use it with `async with`. It is for coordinating tasks on the same event loop, not for threads. Since Python 3.10, you can create a Lock outside a running loop.

```python
import asyncio

lock = asyncio.Lock()
counter = {"n": 0}

async def bump():
    async with lock:
        value = counter["n"]
        await asyncio.sleep(0)  # other tasks could run here without the lock
        counter["n"] = value + 1
```

## 23: What is asyncio.Semaphore used for?

A semaphore allows up to N tasks into a section at the same time. It is the usual way to cap concurrent requests, so you don't open 1,000 connections at once. Each task uses `async with semaphore:`, and the extra tasks wait their turn.

```python
import asyncio

limit = asyncio.Semaphore(5)

async def fetch(url):
    async with limit:
        await asyncio.sleep(0.5)  # stands in for a real HTTP request
        return url
```

## 24: What is asyncio.Event?

An Event is a flag that tasks can wait on. One task calls `set()` to turn the flag on, and every task waiting on `wait()` continues. Call `clear()` to turn it off again.

```python
import asyncio

ready = asyncio.Event()

async def waiter():
    await ready.wait()
    print("ready")

async def setter():
    await asyncio.sleep(1)
    ready.set()

async def main():
    await asyncio.gather(waiter(), setter())

asyncio.run(main())
```

## 25: What does asyncio.as_completed return?

It takes a group of awaitables and gives you one awaitable per item, in the order the items finish, not the order you passed them. This lets you handle each result as soon as it is ready. Each awaitable you get back must be awaited, and it returns the result of whichever item finished next.

```python
for future in asyncio.as_completed([job("a", 2), job("b", 1)]):
    result = await future
    print(result)  # prints "b finished" first
```

## 26: What do asyncio.get_running_loop and asyncio.current_task return?

`get_running_loop()` returns the event loop that is running the current code. It raises `RuntimeError` if no loop is running. `current_task()` returns the Task object for the coroutine that is running, or `None` if the code is not running inside a task. Use them when you need the loop or the task from inside a coroutine, for example to schedule a callback.

## 27: What is asyncio.CancelledError?

It is the exception raised inside a coroutine when its task is cancelled. Since Python 3.8 it inherits from `BaseException`, not `Exception`, so a plain `except Exception:` does not catch it by accident. Clean up in a `finally` block, and re-raise the error unless you have a good reason to stop it.

```python
async def worker():
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        print("cleaning up")
        raise
    finally:
        print("worker stopped")
```

## 28: How do you cancel a task?

Call `task.cancel()`. It does not stop the task on the spot. It asks the loop to raise `CancelledError` at the task's next `await`. The method returns `True` when the request was made. Then `await` the task, and catch `CancelledError` if you need to handle it.

```python
async def main():
    task = asyncio.create_task(asyncio.sleep(10))
    await asyncio.sleep(1)
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        print("task was cancelled")
```

## 29: What does asyncio.shield do?

`shield()` protects an awaitable from being cancelled by the outer code. If the outer task is cancelled, the `CancelledError` is raised there, but the inner operation keeps running in the background. Use it for work that must finish, such as a commit that should not be interrupted by a client disconnect. It does not stop the inner work from being cancelled by someone who holds it directly.

## 30: Can you use await outside an async function?

No. Using `await` in a regular `def` function is a `SyntaxError`. Put the code in an `async def` function and start it with `asyncio.run()`. The only common exception is the interactive asyncio REPL, started with `python -m asyncio`, where you can await at the top level.

## 31: What happens if you call asyncio.run inside a running loop?

It raises `RuntimeError` because a loop is already running in that thread. Inside async code, use `await` directly, or `asyncio.create_task()` if you want the work to run in the background. The mistake shows up often in Jupyter notebooks, where a loop is already running.

## 32: How do you give a task a name?

Pass `name=` to `asyncio.create_task()`, or call `set_name()` on the task. Read it with `get_name()`. Names are useful in logs and in `asyncio.all_tasks()` output when you are tracking down a problem.

```python
task = asyncio.create_task(fetch_orders(), name="fetch-orders")
print(task.get_name())  # fetch-orders
```

## 33: What is asyncio.Condition used for?

A Condition lets tasks wait until some state changes, and then wake up. It is used together with a lock. A waiting task calls `await condition.wait_for(predicate)`, and a task that changes the state calls `notify_all()` or `notify()` while holding the lock. The predicate is checked again each time the task wakes.

```python
import asyncio

cond = asyncio.Condition()
items = []

async def consumer():
    async with cond:
        await cond.wait_for(lambda: len(items) > 0)
        print("got", items.pop())

async def producer():
    async with cond:
        items.append("job")
        cond.notify_all()
```

## 34: What is asyncio.Runner?

`asyncio.Runner` is a context manager, added in Python 3.11, that gives you `asyncio.run()` behavior with more control. You can call `run()` several times on the same loop, and you can pass a `loop_factory` to choose the loop implementation. `asyncio.run()` is built on it.

```python
import asyncio

async def job(n):
    await asyncio.sleep(0.1)
    return n * 2

with asyncio.Runner() as runner:
    print(runner.run(job(1)))
    print(runner.run(job(2)))
```

## 35: What happens if you call a blocking function inside a coroutine?

The whole event loop stops until the call returns, because the loop runs on one thread. Other tasks cannot make progress, so timers fire late and requests pile up. Common culprits are `time.sleep()`, the `requests` library, and heavy CPU loops. Replace them with async equivalents, or move the blocking call into a thread with `asyncio.to_thread()`.

## 36: What is asyncio.timeout and how is it different from wait_for?

`asyncio.timeout(delay)` is an async context manager, added in Python 3.11. Everything inside the `async with` block must finish within the delay, or a `TimeoutError` is raised at the current point. It is often easier to read than `wait_for()`, because the timed code stays inline and you can add more awaits inside the block.

```python
async def main():
    try:
        async with asyncio.timeout(3):
            await fetch_profile()
            await fetch_orders()
    except TimeoutError:
        print("the whole block took longer than 3 seconds")
```

## 37: What does await asyncio.sleep(0) do?

It gives control back to the event loop once, without waiting for any real time. Other ready tasks get a turn before the current coroutine continues. People use it to let other tasks run inside a long loop that has no other `await`.

## 38: What is an async comprehension?

It is a list, set, dict or generator comprehension that uses `async for` to read from an async iterable. It must be inside an `async def` function. Inside the comprehension you can also use `await`.

```python
async def main():
    names = [name async for name in read_names()]
    doubled = [await double(x) for x in [1, 2, 3]]
```

## 39: What does asyncio.wait return?

It takes a set or list of Tasks and waits according to a `return_when` option, such as `FIRST_COMPLETED`, `FIRST_EXCEPTION` or `ALL_COMPLETED`. It returns two sets: the finished tasks and the pending tasks. Unlike `gather()`, it does not return the results directly, so you read them from each task. Since Python 3.11, you must pass Tasks, not bare coroutines.

```python
tasks = {asyncio.create_task(job("a", 1)), asyncio.create_task(job("b", 3))}
done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)
for t in pending:
    t.cancel()
```

## 40: How do you send work from a thread to the event loop?

Use `loop.call_soon_threadsafe(callback, *args)` to run a plain function on the loop thread. To run a coroutine, use `asyncio.run_coroutine_threadsafe(coro, loop)`, which returns a `concurrent.futures.Future` you can wait on from the other thread. Do not call normal loop methods from another thread, because they are not thread-safe.

## 41: How is asyncio.Lock different from threading.Lock?

`asyncio.Lock` coordinates tasks on one event loop. Acquiring it with `await` lets other tasks run while it waits. `threading.Lock` coordinates OS threads, and a thread that waits on it blocks. Don't use a threading lock to guard code inside async functions, because a blocked acquire would stall the whole loop.

## 42: What is function coloring?

It is the idea that async and sync functions cannot call each other freely. An `async def` function can call a sync function, but a sync function cannot `await` the async one. To run async code from sync code, you have to start an event loop with `asyncio.run()`. The term was coined by Bob Nystrom in a well-known essay about this split in language design.

## 43: How do you read the result of a Task?

Use `await task` to wait for it and get its return value. If the task is already done, `task.result()` returns the value without waiting, and raises the stored exception if there was one. Calling `result()` before the task finishes raises `InvalidStateError`. `task.exception()` returns the stored exception, or `None` if the task finished normally.

## 44: Can you await the same coroutine twice?

No. A coroutine can only be run once, and awaiting it a second time raises `RuntimeError: cannot reuse already awaited coroutine`. If you need the result in two places, store it in a variable, or wrap the coroutine in a Task and await the Task as many times as you like.

## 45: How do you check whether a Task is done, cancelled or failed?

Use `task.done()`, which is `True` once the task has finished in any way. `task.cancelled()` is `True` if it ended from a cancel. `task.exception()` returns the error for a failed task. Checking these methods avoids guessing from the state of your variables.

## 46: How do you collect all items from an async generator into a list?

Use an async comprehension, or loop with `async for` and append. There is no `list()` for async iterables, because `list()` expects a normal iterable.

```python
async def main():
    items = [x async for x in ticker(3)]
    print(items)  # [0, 1, 2]
```

## 47: How do you open a TCP connection with asyncio?

Call `asyncio.open_connection(host, port)`, which returns a `StreamReader` and a `StreamWriter`. Write bytes with `writer.write()`, then call `await writer.drain()` to wait until they are sent. Read with `await reader.read()` or `await reader.readline()`. Close with `writer.close()` followed by `await writer.wait_closed()`.

```python
import asyncio

async def main():
    reader, writer = await asyncio.open_connection("example.com", 80)
    writer.write(b"HEAD / HTTP/1.0\r\nHost: example.com\r\n\r\n")
    await writer.drain()
    status = await reader.readline()
    print(status)
    writer.close()
    await writer.wait_closed()

asyncio.run(main())
```

## 48: How do you run an external program from asyncio?

Use `asyncio.create_subprocess_exec()` for a program and its arguments, which is safer than a shell string. It returns a process object. Read its output with `await process.communicate()`, which waits for the program to exit and returns `(stdout, stderr)`.

```python
import asyncio

async def main():
    process = await asyncio.create_subprocess_exec(
        "python3", "--version",
        stdout=asyncio.subprocess.PIPE,
    )
    stdout, _ = await process.communicate()
    print(stdout.decode().strip())

asyncio.run(main())
```

## 49: What does debug mode do in asyncio?

Debug mode adds checks that catch common mistakes. It logs coroutines that were never awaited, warns about callbacks that take too long, and reports blocking calls made from the loop thread. Turn it on with `asyncio.run(main(), debug=True)` or by setting the `PYTHONASYNCIODEBUG=1` environment variable. It slows the program down, so don't use it in production.

## 50: Which Python version first added asyncio.run?

`asyncio.run()` was added in Python 3.7. Before that, people had to create and manage a loop by hand with `loop.run_until_complete()`. Modern code should always use `asyncio.run()` for the top-level entry point, and `asyncio.Runner` when it needs more control.

# Moderate Questions (51-100)

## 51: Why use asyncio.TaskGroup instead of gather?

`asyncio.TaskGroup`, added in Python 3.11, is the modern way to run a set of related tasks. Tasks created inside the `async with` block are guaranteed to finish before the block exits. If one task fails, the group cancels the others, waits for them to stop, and raises the errors together. With `gather()`, the other tasks keep running, which is easy to forget.

```python
import asyncio

async def fetch(name, delay):
    await asyncio.sleep(delay)
    return f"{name} done"

async def main():
    async with asyncio.TaskGroup() as tg:
        a = tg.create_task(fetch("a", 1))
        b = tg.create_task(fetch("b", 2))
    print(a.result(), b.result())

asyncio.run(main())
```

## 52: What is an ExceptionGroup and how do you catch it?

When a TaskGroup has several failures, it raises an `ExceptionGroup` that holds all of them in its `exceptions` attribute. Both `ExceptionGroup` and the `except*` clause were added in Python 3.11. A plain `except ValueError` does not match a group, so you use `except*`, which matches each matching exception inside the group.

```python
async def bad(n):
    await asyncio.sleep(0.1)
    raise ValueError(f"bad {n}")

async def main():
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(bad(1))
            tg.create_task(bad(2))
    except* ValueError as eg:
        for exc in eg.exceptions:
            print(exc)
```

## 53: What happens to sibling tasks when one TaskGroup task fails?

The TaskGroup cancels every other task that is still running in the group. It waits until they have all stopped, then raises an `ExceptionGroup` with the errors. The same thing happens if the body of the `async with` block raises. Because the tasks are cancelled, they should clean up in a `finally` block.

## 54: How do you set an absolute deadline with asyncio.timeout_at?

`asyncio.timeout_at(when)` takes a time on the loop's clock, not a number of seconds from now. Get the clock value with `loop.time()`. This is useful when several steps must finish before one shared deadline.

```python
async def main():
    loop = asyncio.get_running_loop()
    deadline = loop.time() + 5
    try:
        async with asyncio.timeout_at(deadline):
            await step_one()
            await step_two()
    except TimeoutError:
        print("missed the shared 5 second deadline")
```

## 55: How did asyncio.wait_for change in Python 3.12?

In Python 3.12, `wait_for()` was reimplemented on top of `asyncio.timeout()`. The main visible change is that `wait_for()` now waits until the inner awaitable has actually finished being cancelled before it raises. Older versions could return early or leave the inner work running in some edge cases. For new code, `asyncio.timeout()` is usually the clearer choice.

## 56: How do you know whether a timeout block actually timed out?

Give the `asyncio.timeout()` context manager a name with `as`, then call `expired()` after the block. It returns `True` if the deadline passed. This helps when a `TimeoutError` could come from somewhere else inside the block.

```python
async def main():
    async with asyncio.timeout(2) as cm:
        await work()
    if cm.expired():
        print("the deadline passed")
```

## 57: What is the eager task factory in Python 3.12?

`asyncio.eager_task_factory` makes `create_task()` run the coroutine immediately, right up to its first real suspension point, instead of waiting for the next loop iteration. Tasks that never wait finish without ever touching the scheduler, which can cut overhead in some services. You install it with `loop.set_task_factory()`. Code that depends on tasks starting late may change behavior, so test it before turning it on.

```python
async def main():
    loop = asyncio.get_running_loop()
    loop.set_task_factory(asyncio.eager_task_factory)
    task = asyncio.create_task(quick_check())  # starts before this line returns
```

## 58: What is a task factory?

It is a callable the loop uses whenever it creates a Task, set with `loop.set_task_factory()`. It receives the loop, the coroutine and any extra keyword arguments, and must return a Task-like object. Frameworks and tracing tools use it to attach names, context or logging to every task. Keep the factory small and fast, because every task goes through it.

## 59: How does Queue.shutdown work in Python 3.13?

`queue.shutdown()` closes a queue. After it is called, `put()` raises `asyncio.QueueShutDown`. Consumers keep getting the items already in the queue, and once it is empty, `get()` raises `QueueShutDown` too. Pass `immediate=True` to drop the remaining items right away. This gives consumers a clean way to exit a loop without a sentinel value.

```python
async def consumer(queue):
    while True:
        try:
            item = await queue.get()
        except asyncio.QueueShutDown:
            break
        print("processing", item)
        queue.task_done()
```

## 60: How do you process a long list with a fixed concurrency limit?

Create a Semaphore with the limit, wrap each job in `async with`, and gather all of them. The gather call still starts every task at once, but only `limit` of them can do work at a time. `get` below stands for any async function that fetches one URL.

```python
import asyncio

async def fetch_all(urls, limit=10):
    sem = asyncio.Semaphore(limit)

    async def fetch(url):
        async with sem:
            return await get(url)

    return await asyncio.gather(*(fetch(u) for u in urls))
```

## 61: How do you retry an async call with exponential backoff?

Catch the errors you expect, wait a little longer after each failure, and re-raise on the last attempt. Add a random jitter to the delay in production, so many clients do not retry at the same moment. Only retry errors that are safe to retry, such as timeouts and connection resets.

```python
import asyncio
import random

async def retry(func, attempts=4, base=0.5):
    for attempt in range(attempts):
        try:
            return await func()
        except (ConnectionError, TimeoutError):
            if attempt == attempts - 1:
                raise
            delay = base * 2 ** attempt + random.uniform(0, 0.1)
            await asyncio.sleep(delay)
```

## 62: How do you run a background task without losing its errors?

Keep a strong reference to the task in a set, so it cannot be garbage collected. Remove it when it finishes with `add_done_callback()`, and log any exception there. Without this, a failed fire-and-forget task only shows a "Task exception was never retrieved" message when it is collected.

```python
import asyncio
import logging

background = set()

def spawn(coro):
    task = asyncio.create_task(coro)
    background.add(task)
    task.add_done_callback(background.discard)
    task.add_done_callback(log_failure)
    return task

def log_failure(task):
    if not task.cancelled() and task.exception() is not None:
        logging.error("background task failed", exc_info=task.exception())
```

## 63: What does add_done_callback do on a Task?

It registers a plain function to be called with the Task once it finishes, whether it succeeded, failed or was cancelled. The callback runs as a normal loop callback, not inline. Use it for cleanup, logging or updating a status table. Inside the callback, check `cancelled()` before calling `result()` or `exception()`, because those raise for a cancelled task.

## 64: What is asyncio.Barrier?

`asyncio.Barrier`, added in Python 3.11, lets a fixed number of tasks wait for each other before any of them continues. Each task calls `await barrier.wait()`. When the last one arrives, all of them are released together. It is useful for phased work, such as "all workers load their config before any starts processing".

```python
import asyncio

barrier = asyncio.Barrier(3)

async def worker(n):
    await asyncio.sleep(n * 0.1)  # workers arrive at different times
    print("worker", n, "waiting")
    await barrier.wait()
    print("worker", n, "released")
```

## 65: What is asyncio.BoundedSemaphore and how is it different?

A BoundedSemaphore is a Semaphore that raises `ValueError` if you call `release()` more times than it was acquired. A plain Semaphore lets the count grow beyond its starting value, which hides bugs where a release runs twice. Prefer `BoundedSemaphore` when the limit is a real resource, such as a connection pool.

## 66: How do you set connection limits with aiohttp?

Create a `TCPConnector` with `limit` for the total number of connections and `limit_per_host` for each host, then pass it to the `ClientSession`. aiohttp is a third-party package, so install it with pip first. Reuse one session for the whole app, instead of creating one per request.

```python
import asyncio
import aiohttp

async def main():
    connector = aiohttp.TCPConnector(limit=100, limit_per_host=10)
    async with aiohttp.ClientSession(connector=connector) as session:
        async with session.get("https://example.com") as resp:
            print(resp.status)

asyncio.run(main())
```

## 67: How is loop.run_in_executor different from asyncio.to_thread?

Both run a blocking function in a thread pool and return an awaitable. `to_thread()` accepts keyword arguments, and it copies the current `contextvars` context into the worker thread. `loop.run_in_executor(executor, func, *args)` takes positional arguments only, and passing `None` for the executor uses the default pool. Use `to_thread()` in most new code, and `run_in_executor()` when you need a custom executor, such as a process pool.

## 68: How do you schedule a plain callback to run later?

Use `loop.call_later(delay, callback, *args)` for a delay in seconds, or `loop.call_at(when, callback, *args)` for a time on the loop's clock. Both return a `TimerHandle` that you can cancel with `handle.cancel()`. These are callbacks, not coroutines, so they cannot `await`. For most code, `asyncio.sleep()` in a task is easier to read.

## 69: How do you run CPU-heavy work without blocking the loop?

Send it to a process pool with `loop.run_in_executor()`. A process pool runs the work in separate processes, so it can use several CPU cores, unlike threads, which share the GIL. The function and its arguments must be picklable, which means a top-level function, not a lambda or a nested function.

```python
import asyncio
from concurrent.futures import ProcessPoolExecutor

def crunch(n):
    return sum(i * i for i in range(n))

async def main():
    loop = asyncio.get_running_loop()
    with ProcessPoolExecutor() as pool:
        results = await asyncio.gather(
            *(loop.run_in_executor(pool, crunch, n) for n in (10**6, 2 * 10**6))
        )
    print(results)

if __name__ == "__main__":
    asyncio.run(main())
```

## 70: Why does the process pool example need a main module guard?

On platforms that start child processes with the spawn method, such as Windows and macOS, each child imports the main module again. Without the guard, the child would call `asyncio.run()` on import and start the program over. The guard makes sure the startup code runs only in the main process.

## 71: How do contextvars flow into asyncio tasks?

When a task is created, it copies the current `contextvars` context. The child sees the values that existed at the moment of creation. Changes made inside the child do not affect the parent, and later changes in the parent do not reach the child's copy. This is why per-request values, such as a request ID, can be set once at the start of a request and read anywhere below it.

```python
import asyncio
import contextvars

request_id = contextvars.ContextVar("request_id", default="none")

async def child():
    print("child sees", request_id.get())

async def main():
    request_id.set("abc")
    await asyncio.create_task(child())  # prints: child sees abc
    request_id.set("xyz")  # the child already has its own copy

asyncio.run(main())
```

## 72: How do you run a task with a specific context?

Since Python 3.11, `asyncio.create_task()` accepts a `context=` argument. Take a snapshot with `contextvars.copy_context()`, change it if needed, and pass it in. The task runs with that context instead of a fresh copy of the current one. This is useful for running background work with a known set of values.

## 73: How do you write your own async iterator?

Define `__aiter__()` to return the object itself, and `async def __anext__()` that returns the next item. Raise `StopAsyncIteration` when there are no more items. Inside `__anext__`, you can await, so each item can wait for I/O.

```python
import asyncio

class Countdown:
    def __init__(self, start):
        self.current = start

    def __aiter__(self):
        return self

    async def __anext__(self):
        if self.current <= 0:
            raise StopAsyncIteration
        await asyncio.sleep(0.1)
        self.current -= 1
        return self.current + 1

async def main():
    async for n in Countdown(3):
        print(n)  # 3, 2, 1

asyncio.run(main())
```

## 74: When do you write an async context manager as a class instead of a generator?

Use a class when the resource needs state, several methods, or a clear reuse pattern, such as a connection pool. A class defines `async def __aenter__(self)` and `async def __aexit__(self, exc_type, exc, tb)`. For a one-off setup and teardown, `@asynccontextmanager` on a generator is shorter, and the code before and after `yield` is the setup and teardown.

## 75: What is contextlib.aclosing for?

`break` out of an `async for` loop does not close the async generator right away. It stays suspended until it is garbage collected, and its `finally` blocks run late. `aclosing()`, added in Python 3.10, calls `aclose()` on exit, so cleanup happens at a known point.

```python
from contextlib import aclosing

async def main():
    async with aclosing(ticker(10)) as gen:
        async for n in gen:
            if n == 2:
                break
    # ticker's finally block has run by this line
```

## 76: What happens to unfinished async generators when asyncio.run ends?

The event loop tracks the async generators it starts. When `asyncio.run()` shuts down, it calls `loop.shutdown_asyncgens()`, which closes each generator that is still open. That runs their `finally` blocks. If your generator opens resources, cleaning up in `finally` makes sure they are released even when a consumer stops early.

## 77: What happens when you cancel a task that is awaiting gather?

Cancelling the outer task cancels the `gather()` future, and that cancels every awaitable it is still waiting on. The `CancelledError` then reaches the outer task. This is different from an error in one child, which does not cancel the others by default.

## 78: How does asyncio.run handle Ctrl+C?

Since Python 3.11, `asyncio.run()` installs a SIGINT handler while it runs. Pressing Ctrl+C cancels the main task, so its `finally` blocks and `except CancelledError` handlers run. After that, `asyncio.run()` raises `KeyboardInterrupt`. Put your shutdown code in a `finally` block so it runs in both paths.

## 79: How do you react to SIGTERM in an asyncio service?

Use `loop.add_signal_handler(signal.SIGTERM, callback)`. The callback can set an `asyncio.Event` that the main coroutine waits on, so the program can shut down in order. This works on Unix-like systems only. On Windows, `add_signal_handler()` raises `NotImplementedError`.

```python
import asyncio
import signal

async def main():
    stop = asyncio.Event()
    loop = asyncio.get_running_loop()
    loop.add_signal_handler(signal.SIGTERM, stop.set)
    await stop.wait()
    print("shutting down")

asyncio.run(main())
```

## 80: How do you write async unit tests with the standard library?

Subclass `unittest.IsolatedAsyncioTestCase`, added in Python 3.8. Each test method can be `async def`, and the test case creates a fresh loop for each test. Use `self.assertEqual()` and the other usual assertions.

```python
import asyncio
import unittest

class FetchTests(unittest.IsolatedAsyncioTestCase):
    async def test_waits_and_returns(self):
        await asyncio.sleep(0)
        self.assertEqual(1 + 1, 2)

if __name__ == "__main__":
    unittest.main()
```

## 81: What is AsyncMock and how do you use it?

`unittest.mock.AsyncMock`, added in Python 3.8, is a mock whose call returns an awaitable. Set `return_value` for the result, or `side_effect` to raise an error or return different values per call. You can check calls with `assert_awaited_once_with()`, which confirms the call was also awaited.

```python
import asyncio
from unittest.mock import AsyncMock

async def main():
    fetch = AsyncMock(return_value={"id": 1})
    result = await fetch(1)
    print(result)  # {'id': 1}
    fetch.assert_awaited_once_with(1)

asyncio.run(main())
```

## 82: How do you test async code with pytest?

The `pytest-asyncio` plugin is the usual choice. It is a third-party package, so install it first. Mark each async test with `@pytest.mark.asyncio` or set the plugin's mode in your config. Keep waits short in tests, and avoid real network calls by mocking the awaitables.

## 83: How do you read a regular file without blocking the event loop?

asyncio does not do async file I/O on regular files, so use `asyncio.to_thread()` around the blocking read. For large files, read in chunks inside the thread function, or use a streaming library. The `aiofiles` package is a common third-party wrapper, and it also works through threads.

```python
import asyncio

def read_bytes(path):
    with open(path, "rb") as f:
        return f.read()

async def main():
    data = await asyncio.to_thread(read_bytes, "data.bin")
    print(len(data))

asyncio.run(main())
```

## 84: How do you write a simple TCP server with asyncio?

Call `asyncio.start_server()` with a handler coroutine. The handler receives a `StreamReader` and a `StreamWriter` for each connection. Use the server object as an async context manager, then call `serve_forever()`.

```python
import asyncio

async def handle(reader, writer):
    data = await reader.readline()
    writer.write(b"echo: " + data)
    await writer.drain()
    writer.close()
    await writer.wait_closed()

async def main():
    server = await asyncio.start_server(handle, "127.0.0.1", 8888)
    async with server:
        await server.serve_forever()

asyncio.run(main())
```

## 85: How do you take the first successful result from several attempts?

Start all the attempts as tasks, then wait with `asyncio.wait(..., return_when=FIRST_COMPLETED)`. If the first finished task failed, keep waiting on the rest. When you get a good result, cancel the tasks still pending. This pattern is often used to query several mirrors or regions and keep the fastest answer.

```python
import asyncio

async def first_ok(coros):
    tasks = {asyncio.create_task(c) for c in coros}
    try:
        while tasks:
            done, tasks = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)
            for task in done:
                if task.exception() is None:
                    return task.result()
        raise RuntimeError("every attempt failed")
    finally:
        for task in tasks:
            task.cancel()
```

## 86: How do you run a periodic job and stop it cleanly?

Write a loop that does the work, then `await asyncio.sleep(interval)`. Keep the task in a variable. On shutdown, cancel it and await it, catching `CancelledError` so the stop is clean. Use an `asyncio.Event` with `asyncio.wait_for()` if you also want a stop signal that wakes the loop early.

```python
import asyncio

async def heartbeat(interval):
    while True:
        print("alive")
        await asyncio.sleep(interval)

async def main():
    task = asyncio.create_task(heartbeat(1))
    await asyncio.sleep(3)
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        print("heartbeat stopped")

asyncio.run(main())
```

## 87: What happens to unfinished tasks when asyncio.run returns?

`asyncio.run()` cancels every task that is still pending when the main coroutine finishes, then waits for them to handle the cancellation. This prevents stray tasks from outliving the program. If you need background work to finish, await it inside `main()` before returning.

## 88: How do you cancel every other task in the program?

Call `asyncio.all_tasks()` to get the set of running tasks, skip the current one with `asyncio.current_task()`, cancel the rest, and gather them with `return_exceptions=True` so their cancellation does not raise. This is a common shutdown step in servers.

```python
import asyncio

async def cancel_others():
    current = asyncio.current_task()
    others = [t for t in asyncio.all_tasks() if t is not current]
    for task in others:
        task.cancel()
    await asyncio.gather(*others, return_exceptions=True)
```

## 89: How do you stop many callers from fetching the same thing twice?

Keep a dict of in-flight tasks. The first caller starts the fetch and stores the task. Other callers await the same task, so the work runs once. This is sometimes called single-flight. Remove the entry when the fetch finishes, so failures are not cached forever.

```python
import asyncio

cache = {}
inflight = {}

async def get_user(user_id):
    if user_id in cache:
        return cache[user_id]
    if user_id not in inflight:
        inflight[user_id] = asyncio.create_task(load_user(user_id))
    try:
        cache[user_id] = await inflight[user_id]
        return cache[user_id]
    finally:
        inflight.pop(user_id, None)
```

## 90: What does "Task was destroyed but it is pending" mean?

A task was garbage collected before it finished. The usual cause is that nothing kept a reference to the task, so it had no owner. Another cause is that the loop was closed while the task was still waiting. Keep references to background tasks, and wait for or cancel them before the program exits.

## 91: Which clock should you use for deadlines in asyncio?

Use `loop.time()` or `time.monotonic()`, which never go backward. Don't use `time.time()` for timeouts, because the system clock can jump because of NTP or manual changes. The loop's `call_at()` and `timeout_at()` already work on the loop clock, so `loop.time()` is the right base for them.

## 92: How do you use a database pool with asyncio?

Create the pool once at startup and reuse it. Each request acquires a connection, runs its queries, and releases the connection when the block ends. This example uses the third-party `asyncpg` package, which is built for asyncio. The DSN is a placeholder.

```python
import asyncio
import asyncpg

async def main():
    pool = await asyncpg.create_pool("postgresql://user:pass@localhost/app")
    async with pool.acquire() as conn:
        value = await conn.fetchval("SELECT 1")
        print(value)
    await pool.close()

asyncio.run(main())
```

## 93: How do you wait for all items in a queue to be processed by several workers?

Start a fixed number of worker tasks that loop on `queue.get()`, call `task_done()` after each item, and run until they are cancelled. The main code calls `await queue.join()`, which returns once every item has had `task_done()` called. Then cancel the workers and gather them.

```python
import asyncio

async def worker(queue):
    while True:
        item = await queue.get()
        try:
            print("handled", item)
        finally:
            queue.task_done()

async def main():
    queue = asyncio.Queue()
    workers = [asyncio.create_task(worker(queue)) for _ in range(3)]
    for i in range(10):
        queue.put_nowait(i)
    await queue.join()
    for w in workers:
        w.cancel()
    await asyncio.gather(*workers, return_exceptions=True)

asyncio.run(main())
```

## 94: Why can a loop of await calls be slow?

Each `await` in a loop waits for the previous call to finish before the next one starts. If the calls don't depend on each other, the total time is the sum of all of them. Start them together with `asyncio.gather()` or a TaskGroup, so the waits overlap.

```python
# runs one after another
results = []
for url in urls:
    results.append(await get(url))

# runs at the same time
results = await asyncio.gather(*(get(url) for url in urls))
```

## 95: How do you pass an exception from a producer to a consumer through a Queue?

Queues carry values, not exceptions, so wrap the error in a marker object and put it on the queue. The consumer checks for the marker and raises the stored error. If the producers and consumers run in a TaskGroup, you can usually let the group propagate errors, which is simpler.

## 96: When should you use an asyncio.Future instead of an Event?

Use a Future when one piece of code produces a single result that others need once, and you want to pass the result or an exception. Use an Event for a signal with no value, which can be set and cleared again. A Future can only be resolved once, so it fits a one-time answer such as a login result.

## 97: How do you limit calls to a rate, such as 5 per second?

Track the time of the next allowed slot in a lock-protected variable. Each caller reserves a slot, then sleeps until that slot's time. This spaces calls evenly. A full token bucket also allows short bursts, but the sketch below shows the core idea.

```python
import asyncio

class RateLimiter:
    def __init__(self, per_second):
        self.interval = 1 / per_second
        self.lock = asyncio.Lock()
        self.next_slot = 0.0

    async def acquire(self):
        loop = asyncio.get_running_loop()
        async with self.lock:
            now = loop.time()
            wait = max(0.0, self.next_slot - now)
            self.next_slot = max(now, self.next_slot) + self.interval
        if wait:
            await asyncio.sleep(wait)
```

## 98: How do you stream a large HTTP response with aiohttp?

Read the body with `resp.content.iter_chunked()` inside `async for`. Each chunk is processed as it arrives, so the whole body never sits in memory. Use it for downloads and large JSON-lines feeds. The `aiohttp` package is third-party.

```python
import aiohttp

async def download(session, url):
    async with session.get(url) as resp:
        async for chunk in resp.content.iter_chunked(64 * 1024):
            await handle(chunk)  # handle is your own async function
```

## 99: What does an exception inside a fire-and-forget task look like if nobody awaits it?

It is not raised anywhere. Asyncio logs a "Task exception was never retrieved" message when the task is garbage collected. The error is easy to miss in production, so attach a done callback that logs the exception, or keep the task in a group that awaits it.

## 100: What are the most common asyncio mistakes?

The usual ones are: calling blocking code inside a coroutine, forgetting `await`, letting tasks lose their references, running CPU work on the loop, awaiting in a loop when the calls could overlap, and swallowing `CancelledError`. Turning on debug mode and reading the warnings catches many of these. Each one has a fix covered in the earlier questions.

# Advanced Questions (101-150)

## 101: What does one iteration of the asyncio event loop do?

The loop has a ready queue of callbacks and a heap of timers. In each iteration it works out how long it can wait, asks the selector (epoll on Linux, kqueue on macOS) for ready sockets with that timeout, and turns the I/O events into ready callbacks. It then moves every timer that is due into the ready queue, and runs the callbacks that were ready at the start of the iteration. Callbacks added during the iteration wait for the next one, which is why a busy coroutine can delay everything else.

## 102: How does a coroutine hand control back to the event loop?

A coroutine runs through `send()` and yields values up the chain of `await` calls. When it awaits a Future that is not done yet, the Future yields itself up to the Task that is driving the coroutine. The Task adds a done callback to that Future. When the Future completes, the callback schedules the Task's next step on the loop. The coroutine never runs on its own, because a Task drives every step.

## 103: What is the difference between the selector and proactor event loops?

The selector loop, used on Unix-like systems, waits for readiness: the OS says a socket can be read or written, and the loop then performs the I/O. The proactor loop, used on Windows, starts overlapped I/O operations through IOCP and gets completion notices when they finish. Both present the same API, but code that works with one can behave differently in edge cases, so test on the platform you deploy to.

## 104: Which event loop does asyncio use on Windows by default?

Since Python 3.8, the default on Windows is `ProactorEventLoop`, which is built on IOCP. Subprocess support and pipes work well with it. To pick the loop explicitly, use `asyncio.run(main(), loop_factory=...)` in Python 3.12 and later, or `asyncio.set_event_loop_policy()` on older versions, which is now deprecated.

## 105: What is uvloop and when would you use it?

uvloop is a third-party event loop built on libuv, the same library Node.js uses. It is written in Cython and is often faster than the default loop for network-heavy services. You plug it in through the loop factory, for example `asyncio.run(main(), loop_factory=uvloop.new_event_loop)`. Measure your own service before switching, because the gain depends on the workload.

## 106: How do you choose the event loop implementation?

Pass a `loop_factory` to `asyncio.run()` or to `asyncio.Runner`. The factory is a zero-argument callable that returns a new loop, and asyncio uses it instead of creating the default loop. This replaced the older approach of setting a custom event loop policy, which is being phased out.

```python
import asyncio

async def main():
    print(type(asyncio.get_running_loop()).__name__)

asyncio.run(main(), loop_factory=asyncio.new_event_loop)
```

## 107: Why was asyncio.get_event_loop() changed and deprecated?

In older versions, `get_event_loop()` created a loop for the current thread if there was none, which hid bugs. Python 3.10 and 3.12 added warnings when no loop is running, and in Python 3.14 the call through the default policy raises `RuntimeError` when no loop has been set. The recommended calls are `asyncio.get_running_loop()` inside coroutines, and `asyncio.run()` or `asyncio.Runner` at the top level.

## 108: What are asyncio event loop policies, and why are they being removed?

A policy object decided how the current loop was created and stored per thread. The model became unnecessary once the rule was clear: each thread runs its own loop, and you start it explicitly. In Python 3.14 the policy functions and classes were deprecated, with removal planned for Python 3.16. New code should use `asyncio.Runner` with `loop_factory` rather than setting a policy.

## 109: What is the cancelling counter in asyncio.Task?

Since Python 3.11, `task.cancelling()` returns how many cancellation requests are pending for the task. Each `cancel()` call increments the count. This lets code tell apart its own cancellation from one that came from outside. `asyncio.timeout()` and `TaskGroup` use the counter to decide what to raise, so the same mechanism has to work when they are nested.

## 110: When do you call Task.uncancel()?

Call `uncancel()` only when your code catches a `CancelledError` and goes on running instead of stopping. It decreases the counter by one and returns the new value. If you skip it, the task still looks cancelled to `TaskGroup` and `timeout()`, and they may raise or stop in the wrong place. Most application code should re-raise instead of calling `uncancel()`.

## 111: How does asyncio.timeout decide between TimeoutError and CancelledError?

When its deadline passes, `timeout()` cancels the current task. On exit, it checks whether the cancellation was its own, using the cancelling counter. If it was, the context manager turns the `CancelledError` into `TimeoutError`. If an outer scope cancelled the task, the `CancelledError` keeps going up. This is why nested timeouts and task groups behave predictably.

## 112: Why is swallowing CancelledError dangerous?

Cancellation is how a parent says "stop". If a coroutine catches the error and carries on, the parent may wait forever for a task that never stops, and `TaskGroup` and `timeout()` cannot finish their work. Clean up in `finally`, and re-raise. If you need to run async code during cleanup, do it in the `finally` block, which still runs while the cancel is in progress.

## 113: How is Task.cancel different from Future.cancel?

`Task.cancel(msg)` does not mark the task cancelled right away. It schedules a `CancelledError` to be thrown into the coroutine at its next `await`, and the coroutine decides what to do. `Future.cancel()` marks a plain Future as cancelled immediately, with nothing to throw into. The optional `msg` argument, added in Python 3.9, is passed along in the `CancelledError`, which helps when you trace where a cancel came from.

## 114: How do async generator hooks work?

When the loop starts an async generator, it registers hooks with `sys.set_asyncgen_hooks()`. The first hook records the generator in a weak set, so the loop knows which generators are open. The finalizer hook runs when a generator is garbage collected without finishing, and it schedules `aclose()` on the loop. This is how cleanup still happens when a generator is dropped in the middle.

## 115: What is the slow callback warning in asyncio?

In debug mode, the loop measures how long each callback runs. If a callback takes longer than `loop.slow_callback_duration`, which defaults to 0.1 seconds, the loop logs a warning that names the callback. It is a good way to find synchronous code that blocks the loop. The check only runs in debug mode, so there is no cost in normal runs.

## 116: How does asyncio apply backpressure to a writing protocol?

Each transport has a write buffer with a high-water mark and a low-water mark. When the buffer grows above the high mark, the transport calls `protocol.pause_writing()`, and your code should stop producing data. When it drains below the low mark, it calls `protocol.resume_writing()`. A producer that ignores these calls can fill memory.

## 117: When should you use Protocols instead of streams?

Streams are built on top of Protocols, and they are the right choice for most application code. They give you `reader.readline()` and `writer.drain()`, which are simple and safe. Writing a `Protocol` class with `loop.create_connection()` or `loop.create_server()` skips some of that work and gives direct control over buffering. Use it for high-throughput servers where you have measured a real need.

## 118: How does StreamWriter.drain work, and how do you tune the buffer?

`writer.write()` puts bytes into the transport's buffer and returns right away. `await writer.drain()` waits only when that buffer is above its high-water mark, so a fast producer slows down when the peer is slow. You can set the marks with `writer.transport.set_write_buffer_limits(high=..., low=...)`. Skipping `drain()` in a loop lets the buffer grow without limit.

## 119: How do you build a pipeline with backpressure?

Connect stages with bounded `asyncio.Queue` objects. Create each queue with a `maxsize`, so `await queue.put()` waits when the next stage is behind. Each stage runs one or more worker tasks. The slowest stage then sets the pace for the whole pipeline, and memory stays bounded. Without a bound, a fast producer can fill memory before the consumer catches up.

## 120: How much does a task cost, and what happens when you create millions at once?

Each task holds a coroutine frame, a context copy, callbacks and bookkeeping. The cost per task is small, but it adds up. Calling `gather()` on a million coroutines creates a million tasks and a large result list at once, which uses a lot of memory and scheduler time. Bound the work with a Semaphore or a bounded queue, and process results as they come in.

## 121: How does asyncio fit with free-threaded Python?

Free-threaded builds of CPython, which have no GIL, are officially supported starting with Python 3.14. asyncio still runs one loop per thread, and a single loop never runs its callbacks in parallel. Objects such as `asyncio.Queue`, `Lock` and `Future` are not thread-safe, so don't touch them from another thread. Use `loop.call_soon_threadsafe()` to pass work across threads.

## 122: Can you run several event loops at the same time?

Yes, with one loop per thread. Each thread can call `asyncio.run()` on its own, and the loops never share callbacks or tasks. Problems come from sharing objects between them. An asyncio lock or queue created for one loop should not be awaited from another, because the object is tied to the loop that first used it.

## 123: What does the "is bound to a different event loop" error mean?

It means an asyncio object was used by one loop and then by another. Objects such as `Lock`, `Event` and `Queue` bind to a loop the first time they need to wait. Since Python 3.10 they no longer take a `loop=` argument. The fix is to create them inside the coroutine that runs on the loop that will use them, or to recreate them when a new loop starts, as happens between test cases.

## 124: How do you expose an async library through a sync API?

Start a loop in a dedicated background thread, and submit coroutines to it with `asyncio.run_coroutine_threadsafe()`. The sync method waits for the returned future. Avoid calling `asyncio.run()` on every sync call, because that creates and tears down a loop each time, and it fails when a loop is already running in the current thread.

```python
import asyncio
import threading

class LoopThread:
    def __init__(self):
        self.loop = asyncio.new_event_loop()
        self.thread = threading.Thread(target=self.loop.run_forever, daemon=True)
        self.thread.start()

    def run(self, coro, timeout=None):
        future = asyncio.run_coroutine_threadsafe(coro, self.loop)
        return future.result(timeout)
```

## 125: How big is the default thread pool used by asyncio.to_thread?

The default executor is a `ThreadPoolExecutor` with `max_workers` set to `min(32, os.cpu_count() + 4)`. This is a sensible default for I/O-bound blocking calls, but a service that blocks on many slow calls can run out of workers, and then new calls queue up behind them. Check the size against your workload.

## 126: How do you change the default thread pool size?

Create your own executor and install it with `loop.set_default_executor()`. Every later call to `to_thread()` or `run_in_executor(None, ...)` uses it.

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

async def main():
    loop = asyncio.get_running_loop()
    loop.set_default_executor(ThreadPoolExecutor(max_workers=64))
    await asyncio.to_thread(print, "using the new pool")

asyncio.run(main())
```

## 127: What security problems do asyncio servers have that synchronous ones don't?

Many connections can be open at once, so a client that connects and sends data slowly (a slowloris attack) can hold them for a long time. Each connection also costs memory, so unbounded buffers and missing timeouts are the usual weak spots. Set read timeouts with `asyncio.timeout()`, limit the number of connections with a Semaphore, and set a size limit on reads.

## 128: How does the StreamReader limit protect a server?

`asyncio.open_connection()` and `asyncio.start_server()` accept a `limit` argument, which defaults to 64 KiB. `readline()`, `readuntil()` and `read()` do not hold more than that for a single read. When `readuntil()` passes the limit it raises `LimitOverrunError`, and `readline()` raises `ValueError`. Handle both by closing the connection, so an attacker cannot send an endless line.

## 129: How do you design graceful shutdown for an asyncio service?

Catch the stop signal with `add_signal_handler()`, and set an Event. Stop accepting new work: close the server or the listening socket first. Let the in-flight work finish within a deadline, using `asyncio.timeout()`. Cancel what is left, and await the cancellations so cleanup code runs. Each step should log what it did, so an incomplete shutdown is easy to see.

## 130: A service hangs after you cancel a task. What do you check?

Look for three usual causes. First, a coroutine may catch `CancelledError` and keep running. Second, the task may be waiting on `asyncio.shield()`, which keeps the inner work alive on purpose. Third, the task may be awaiting `asyncio.to_thread()`: cancelling that await raises at once, but the thread itself keeps running, and a `shutdown()` that waits for the executor will block. Use `asyncio.all_tasks()` to see what is still pending.

## 131: How do you measure event loop lag in production?

Sleep for a fixed interval in a background task, and measure how much later than planned you wake up. That late time is the lag, caused by blocking code or a busy loop. Send the number to your metrics system and alert on it.

```python
import asyncio

async def lag_monitor(interval=0.5):
    loop = asyncio.get_running_loop()
    while True:
        start = loop.time()
        await asyncio.sleep(interval)
        lag = loop.time() - start - interval
        print(f"loop lag {lag:.3f}s")
```

## 132: How do you give a whole request one time budget across several calls?

Compute a deadline once with `loop.time() + budget`, then wrap the request in `asyncio.timeout_at(deadline)`. Each downstream call shares the same deadline, so a slow first call leaves less time for the rest. Avoid giving each call its own fixed timeout, because the total can then be much larger than the budget.

```python
import asyncio

async def handle_request(budget=2.0):
    loop = asyncio.get_running_loop()
    deadline = loop.time() + budget
    async with asyncio.timeout_at(deadline):
        profile = await fetch_profile()
        orders = await fetch_orders(profile)
        return profile, orders
```

## 133: How do you fetch 10,000 URLs without running out of sockets?

Combine three limits. A Semaphore caps the number of tasks in flight. A connector limit in the HTTP client caps the open sockets. The operating system file-descriptor limit (`ulimit -n`) must be higher than the total you plan to use. Stream the results to disk or a queue as they arrive, instead of collecting 10,000 responses in a list.

## 134: How do you call a blocking library from an async web app?

Run the calls with `asyncio.to_thread()` or a dedicated executor, so the loop keeps serving other requests. Size the pool to match what the library can handle at once, such as the number of database connections. Watch for contention on the GIL, because CPU work in threads still competes for it on standard builds, and move heavy computation to a process pool.

## 135: How can subprocesses leave zombie processes behind?

A child process that exits stays in the process table until its parent collects the exit status. In asyncio, that happens when you `await process.wait()`, or when `communicate()` finishes. If you drop the process object without waiting, the child becomes a zombie. Always await the process to finish, and treat the child watcher policies as part of the phased-out policy system.

## 136: Are asyncio locks fair?

asyncio locks wake waiting tasks in first-in, first-out order. A task that arrives when the lock is free takes it right away, and there is no separate queue for it. This keeps waits predictable under contention, but it doesn't help when one task holds the lock for a long time, so keep critical sections short and avoid awaiting slow I/O while holding a lock.

## 137: How can one task starve the others?

asyncio is cooperative. A task that never awaits keeps the loop busy, and no other task can run until it yields. A tight loop over a big list, or a parser that works through a large input in one go, causes this. Add `await asyncio.sleep(0)` every so often inside the loop, or split the work into chunks.

## 138: Can a finalizer method await something?

No. A `__del__` method runs at an arbitrary point during garbage collection, and it is not a coroutine, so it cannot `await`. If cleanup needs async work, have the object expose an `async def aclose()` method and use `async with` or `aclosing()` at the call site. A synchronous finalizer can schedule a task with `loop.create_task()`, but that task may run after the loop has stopped, so it's a last resort.

## 139: Why is nesting event loops risky?

Calling `asyncio.run()` inside a running loop raises an error, and tools such as `nest_asyncio` patch asyncio to allow it. That patch changes how tasks and the ready queue behave, so code can run in an order you didn't expect. The cleaner fix is to restructure the code so there is one entry point and every other call uses `await`.

## 140: What happens to the inner exception when asyncio.shield's outer task is cancelled?

The outer task gets `CancelledError`, but the inner task keeps running. If the inner task fails later, nothing awaits it, so its exception is never retrieved, and asyncio logs "Task exception was never retrieved" at garbage collection. Keep a reference to the inner task, and add a done callback that reads its exception.

## 141: What is the difference between asyncio.Future and concurrent.futures.Future?

`asyncio.Future` is tied to an event loop and is meant to be awaited inside coroutines. It is not thread-safe, so only the loop thread should set its result. `concurrent.futures.Future` is used by thread and process pools, and its methods can be called from any thread. `asyncio.wrap_future()` converts a concurrent future into an asyncio future on the current loop, and `run_coroutine_threadsafe()` returns a concurrent future.

## 142: Does asyncio guarantee the order in which tasks run?

Ready callbacks run in the order they were scheduled, which is usually first-in, first-out. Once tasks start awaiting real I/O or timers, the order depends on when each event arrives. Don't rely on the order of two independent tasks. If one step must happen before another, express that with an await, a Future or an Event.

## 143: What is the difference between put_nowait and put, and get_nowait and get?

`put()` and `get()` are coroutines. They wait when the queue is full or empty. `put_nowait()` and `get_nowait()` are plain calls that raise `asyncio.QueueFull` or `asyncio.QueueEmpty` right away. Use the nowait versions in a callback or a loop that must not block, and handle the exception. Use the awaiting versions in worker tasks.

## 144: Why is TaskGroup better than create_task for structured concurrency?

`create_task()` starts a task that can outlive the code that created it, unless someone remembers to await or cancel it. A `TaskGroup` ties the lifetime of its tasks to a block. When the block exits, every task has finished or been cancelled, and errors are raised together. This makes resource cleanup and error handling local to one place.

## 145: How do you choose between asyncio, threads and processes?

Use asyncio for many concurrent I/O waits, such as network calls, where most time is spent waiting. Use threads for blocking I/O libraries that have no async version, or for a few concurrent blocking calls. Use processes for CPU-heavy work, because processes avoid the GIL on standard builds. Many real services mix all three: asyncio for the server, a thread pool for legacy clients, and a process pool for computation.

## 146: How do you make async code testable with fake time?

Don't make tests wait on real clocks. Pass the clock in as a dependency, such as a function that returns the current loop time, and replace it in tests. For timeouts, use short real delays with generous margins, or patch the sleep function that your code calls. Keep the fake-time helpers in one place, so every test uses the same approach.

## 147: What do you use to see what a running asyncio program is doing?

Name your tasks, and use `asyncio.all_tasks()` to list them. `Task.get_stack()` and `Task.print_stack()` show where a suspended task is waiting. Debug mode adds warnings for slow callbacks and unawaited coroutines. Python 3.14 added command-line introspection for asyncio, so you can inspect a running process's tasks from outside it, with `python -m asyncio ps` for a list and `python -m asyncio pstree` for the tree.

## 148: How would you design a web crawler with asyncio?

Use a bounded `asyncio.Queue` for URLs to visit, and a set for URLs already seen. Start a fixed number of worker tasks inside a TaskGroup, each with a timeout on every request and a retry with backoff for transient errors. Store results as you go, not at the end. For shutdown, stop adding new URLs, let the queue drain with `join()` under a deadline, then cancel the workers.

## 149: What are the risks of creating a task inside a loop that runs forever?

Each iteration can create more tasks than the previous ones finish, and the set of pending tasks grows until memory runs out. A slow downstream service makes this worse. Bound the number of tasks with a Semaphore, wait for batches to finish, or feed a fixed set of workers from a bounded queue. Also keep references to the tasks so they don't disappear mid-run.

## 150: How would you explain asyncio's model to a Node.js developer in one interview answer?

Both run one thread with an event loop, and both wait for I/O without blocking. The main differences are that Python coroutines are lazy and only start when awaited or scheduled, while Promises start eagerly. Python has structured concurrency through TaskGroup and timeouts, which Node.js does not have built in. And asyncio does not solve CPU-bound work, so you move that to a process pool. Mention these trade-offs, and show that you know which tool fits which kind of work.
