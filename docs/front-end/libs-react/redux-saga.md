# Redux-Saga Interview Questions and Answers

_Last updated: December 9, 2026_

150 questions split into three levels: easy, moderate and advanced. The answers target Redux-Saga 1.x (the `redux-saga` package, whose npm `latest` tag was 1.6.0 when this file was written) and use Redux Toolkit's `configureStore` for store setup. Code examples are in JavaScript.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Redux-Saga?](#1-what-is-redux-saga)
- [2: What problem does Redux-Saga solve?](#2-what-problem-does-redux-saga-solve)
- [3: How do you install Redux-Saga?](#3-how-do-you-install-redux-saga)
- [4: What is a saga?](#4-what-is-a-saga)
- [5: Why does Redux-Saga use generator functions?](#5-why-does-redux-saga-use-generator-functions)
- [6: What does yield do inside a saga?](#6-what-does-yield-do-inside-a-saga)
- [7: What is an effect?](#7-what-is-an-effect)
- [8: Where do you import effects from?](#8-where-do-you-import-effects-from)
- [9: What does createSagaMiddleware return?](#9-what-does-createsagamiddleware-return)
- [10: How do you add the saga middleware to a store with configureStore?](#10-how-do-you-add-the-saga-middleware-to-a-store-with-configurestore)
- [11: Why do you call sagaMiddleware.run?](#11-why-do-you-call-sagamiddlewarerun)
- [12: What does take do?](#12-what-does-take-do)
- [13: What does put do?](#13-what-does-put-do)
- [14: What is the difference between put and dispatch?](#14-what-is-the-difference-between-put-and-dispatch)
- [15: What does call do?](#15-what-does-call-do)
- [16: How do you call a method on an object with call?](#16-how-do-you-call-a-method-on-an-object-with-call)
- [17: What does select do?](#17-what-does-select-do)
- [18: What does takeEvery do?](#18-what-does-takeevery-do)
- [19: What does takeLatest do?](#19-what-does-takelatest-do)
- [20: What does takeLeading do?](#20-what-does-takeleading-do)
- [21: What is the difference between take and takeEvery?](#21-what-is-the-difference-between-take-and-takeevery)
- [22: What does fork do?](#22-what-does-fork-do)
- [23: What is the difference between call and fork?](#23-what-is-the-difference-between-call-and-fork)
- [24: What does all do?](#24-what-does-all-do)
- [25: What does race do?](#25-what-does-race-do)
- [26: What is delay?](#26-what-is-delay)
- [27: How do you wait for a specific action in a saga?](#27-how-do-you-wait-for-a-specific-action-in-a-saga)
- [28: What does the wildcard pattern do in take?](#28-what-does-the-wildcard-pattern-do-in-take)
- [29: Can take accept more than one pattern?](#29-can-take-accept-more-than-one-pattern)
- [30: What is a worker saga?](#30-what-is-a-worker-saga)
- [31: What is a watcher saga?](#31-what-is-a-watcher-saga)
- [32: What is the root saga?](#32-what-is-the-root-saga)
- [33: How do you handle an error in a saga?](#33-how-do-you-handle-an-error-in-a-saga)
- [34: What happens if a worker throws and there is no try/catch?](#34-what-happens-if-a-worker-throws-and-there-is-no-trycatch)
- [35: What does cancelled do?](#35-what-does-cancelled-do)
- [36: How do you cancel a running task?](#36-how-do-you-cancel-a-running-task)
- [37: What does join do?](#37-what-does-join-do)
- [38: What does spawn do?](#38-what-does-spawn-do)
- [39: What is a task?](#39-what-is-a-task)
- [40: What does task.toPromise do?](#40-what-does-tasktopromise-do)
- [41: What does apply do?](#41-what-does-apply-do)
- [42: What is a plain value yielded in a saga?](#42-what-is-a-plain-value-yielded-in-a-saga)
- [43: Does Redux-Saga work with React?](#43-does-redux-saga-work-with-react)
- [44: Is Redux-Saga part of Redux Toolkit?](#44-is-redux-saga-part-of-redux-toolkit)
- [45: What happens to an action when no saga is watching it?](#45-what-happens-to-an-action-when-no-saga-is-watching-it)
- [46: Why do the action creators from createSlice work with Redux-Saga?](#46-why-do-the-action-creators-from-createslice-work-with-redux-saga)
- [47: What is the difference between a saga and a thunk?](#47-what-is-the-difference-between-a-saga-and-a-thunk)
- [48: What is the effect object for a call?](#48-what-is-the-effect-object-for-a-call)
- [49: Can a saga dispatch an action that another saga reacts to?](#49-can-a-saga-dispatch-an-action-that-another-saga-reacts-to)
- [50: What is the simplest possible saga?](#50-what-is-the-simplest-possible-saga)

### Moderate Questions (51-100)

- [51: How do you load data with a saga and track its loading state?](#51-how-do-you-load-data-with-a-saga-and-track-its-loading-state)
- [52: How do you use takeLatest for a search box?](#52-how-do-you-use-takelatest-for-a-search-box)
- [53: How do you debounce an action in a saga?](#53-how-do-you-debounce-an-action-in-a-saga)
- [54: How do you throttle an action in a saga?](#54-how-do-you-throttle-an-action-in-a-saga)
- [55: How does the worker receive the action payload?](#55-how-does-the-worker-receive-the-action-payload)
- [56: How do you pass extra arguments to a worker saga?](#56-how-do-you-pass-extra-arguments-to-a-worker-saga)
- [57: How do you run several requests in parallel?](#57-how-do-you-run-several-requests-in-parallel)
- [58: How do you add a timeout to a request?](#58-how-do-you-add-a-timeout-to-a-request)
- [59: How do you poll an API with a saga?](#59-how-do-you-poll-an-api-with-a-saga)
- [60: How do you stop polling when a stop action is dispatched?](#60-how-do-you-stop-polling-when-a-stop-action-is-dispatched)
- [61: How do you run two tasks in parallel and wait for both?](#61-how-do-you-run-two-tasks-in-parallel-and-wait-for-both)
- [62: When should you use all instead of fork and join?](#62-when-should-you-use-all-instead-of-fork-and-join)
- [63: How do you read a value from the store inside a worker?](#63-how-do-you-read-a-value-from-the-store-inside-a-worker)
- [64: Can you use a slice selector with select?](#64-can-you-use-a-slice-selector-with-select)
- [65: Should I use createAsyncThunk or a saga?](#65-should-i-use-createasyncthunk-or-a-saga)
- [66: How do you retry a failed request?](#66-how-do-you-retry-a-failed-request)
- [67: How do you add exponential backoff with Redux-Saga?](#67-how-do-you-add-exponential-backoff-with-redux-saga)
- [68: What is a channel?](#68-what-is-a-channel)
- [69: How do you read messages from a channel?](#69-how-do-you-read-messages-from-a-channel)
- [70: What is eventChannel used for?](#70-what-is-eventchannel-used-for)
- [71: How do you wrap a websocket with eventChannel?](#71-how-do-you-wrap-a-websocket-with-eventchannel)
- [72: What is the END value?](#72-what-is-the-end-value)
- [73: How do you set up Redux-Saga with a context?](#73-how-do-you-set-up-redux-saga-with-a-context)
- [74: How do you read a context value in a saga?](#74-how-do-you-read-a-context-value-in-a-saga)
- [75: How do you change context values inside a saga?](#75-how-do-you-change-context-values-inside-a-saga)
- [76: How do you test a saga without the store?](#76-how-do-you-test-a-saga-without-the-store)
- [77: How do you step through a saga in a unit test?](#77-how-do-you-step-through-a-saga-in-a-unit-test)
- [78: What is cloneableGenerator?](#78-what-is-cloneablegenerator)
- [79: What is redux-saga-test-plan?](#79-what-is-redux-saga-test-plan)
- [80: How do you structure sagas by feature?](#80-how-do-you-structure-sagas-by-feature)
- [81: What is actionChannel used for?](#81-what-is-actionchannel-used-for)
- [82: What does flush do?](#82-what-does-flush-do)
- [83: How do you handle a login flow that waits for several actions?](#83-how-do-you-handle-a-login-flow-that-waits-for-several-actions)
- [84: How do you cancel a saga when the user leaves a page?](#84-how-do-you-cancel-a-saga-when-the-user-leaves-a-page)
- [85: How do you clean up a saga with finally?](#85-how-do-you-clean-up-a-saga-with-finally)
- [86: How do you use cps to call a Node-style callback function?](#86-how-do-you-use-cps-to-call-a-node-style-callback-function)
- [87: How do you call a callback-based function that is not Node-style?](#87-how-do-you-call-a-callback-based-function-that-is-not-node-style)
- [88: How do you use takeLeading for a form submit?](#88-how-do-you-use-takeleading-for-a-form-submit)
- [89: How do you handle a request that must not run twice at the same time?](#89-how-do-you-handle-a-request-that-must-not-run-twice-at-the-same-time)
- [90: How do you dispatch an action from a saga for an optimistic update?](#90-how-do-you-dispatch-an-action-from-a-saga-for-an-optimistic-update)
- [91: How do you use the RTK action creator with put?](#91-how-do-you-use-the-rtk-action-creator-with-put)
- [92: How do you test an error path in a saga?](#92-how-do-you-test-an-error-path-in-a-saga)
- [93: How do you add a saga middleware option for error handling?](#93-how-do-you-add-a-saga-middleware-option-for-error-handling)
- [94: How do you use sagaMonitor for debugging?](#94-how-do-you-use-sagamonitor-for-debugging)
- [95: What are the trade-offs between Redux-Saga and Redux Toolkit listener middleware?](#95-what-are-the-trade-offs-between-redux-saga-and-redux-toolkit-listener-middleware)
- [96: How do you use takeEvery with several action types?](#96-how-do-you-use-takeevery-with-several-action-types)
- [97: How do you avoid a watcher being stopped by a failing worker?](#97-how-do-you-avoid-a-watcher-being-stopped-by-a-failing-worker)
- [98: How do you keep a watcher loop alive after one failure?](#98-how-do-you-keep-a-watcher-loop-alive-after-one-failure)
- [99: How do you write a saga in TypeScript?](#99-how-do-you-write-a-saga-in-typescript)
- [100: How do you handle the typed result of a yield in TypeScript?](#100-how-do-you-handle-the-typed-result-of-a-yield-in-typescript)

### Advanced Questions (101-150)

- [101: How does the middleware run an effect internally?](#101-how-does-the-middleware-run-an-effect-internally)
- [102: What is the saga scheduler?](#102-what-is-the-saga-scheduler)
- [103: Why can a put not run inside a reducer?](#103-why-can-a-put-not-run-inside-a-reducer)
- [104: What states does a task go through?](#104-what-states-does-a-task-go-through)
- [105: How does cancellation reach child tasks?](#105-how-does-cancellation-reach-child-tasks)
- [106: What is an attached fork?](#106-what-is-an-attached-fork)
- [107: What is a detached task and when should you use it?](#107-what-is-a-detached-task-and-when-should-you-use-it)
- [108: What happens to losers in a race?](#108-what-happens-to-losers-in-a-race)
- [109: How do you abort a fetch when a saga is cancelled?](#109-how-do-you-abort-a-fetch-when-a-saga-is-cancelled)
- [110: What is the difference between takeLatest and cancelling manually?](#110-what-is-the-difference-between-takelatest-and-cancelling-manually)
- [111: How do the buffer types differ?](#111-how-do-the-buffer-types-differ)
- [112: What is multicastChannel?](#112-what-is-multicastchannel)
- [113: How is END different from a regular message?](#113-how-is-end-different-from-a-regular-message)
- [114: How do you clean up an eventChannel properly?](#114-how-do-you-clean-up-an-eventchannel-properly)
- [115: What causes memory leaks with long-running sagas?](#115-what-causes-memory-leaks-with-long-running-sagas)
- [116: How do you limit concurrency to three requests at a time?](#116-how-do-you-limit-concurrency-to-three-requests-at-a-time)
- [117: How does an error in a forked child affect the parent?](#117-how-does-an-error-in-a-forked-child-affect-the-parent)
- [118: What happens to the root saga when a child throws?](#118-what-happens-to-the-root-saga-when-a-child-throws)
- [119: How do you start a saga after the store is created?](#119-how-do-you-start-a-saga-after-the-store-is-created)
- [120: How do you replace or hot reload sagas?](#120-how-do-you-replace-or-hot-reload-sagas)
- [121: How do you use Redux-Saga with server-side rendering?](#121-how-do-you-use-redux-saga-with-server-side-rendering)
- [122: Why is a store per request important in SSR?](#122-why-is-a-store-per-request-important-in-ssr)
- [123: What does the context option protect against?](#123-what-does-the-context-option-protect-against)
- [124: How do you handle a race between an optimistic update and the server response?](#124-how-do-you-handle-a-race-between-an-optimistic-update-and-the-server-response)
- [125: How do you handle token refresh for many requests at once?](#125-how-do-you-handle-token-refresh-for-many-requests-at-once)
- [126: How do you make a saga idempotent when it retries a request?](#126-how-do-you-make-a-saga-idempotent-when-it-retries-a-request)
- [127: How does select interact with performance?](#127-how-does-select-interact-with-performance)
- [128: How do you avoid selecting too much state?](#128-how-do-you-avoid-selecting-too-much-state)
- [129: How do sagas interact with React rendering?](#129-how-do-sagas-interact-with-react-rendering)
- [130: How do you wait for several actions in any order?](#130-how-do-you-wait-for-several-actions-in-any-order)
- [131: How do you handle the case where an action arrives before the saga is ready?](#131-how-do-you-handle-the-case-where-an-action-arrives-before-the-saga-is-ready)
- [132: What is actionChannel and how is it different from takeLeading?](#132-what-is-actionchannel-and-how-is-it-different-from-takeleading)
- [133: How do you structure sagas for a multi-step wizard?](#133-how-do-you-structure-sagas-for-a-multi-step-wizard)
- [134: How do you report saga errors to a monitoring service?](#134-how-do-you-report-saga-errors-to-a-monitoring-service)
- [135: How do you test a saga with a fake clock?](#135-how-do-you-test-a-saga-with-a-fake-clock)
- [136: What does the return value of a saga become?](#136-what-does-the-return-value-of-a-saga-become)
- [137: What is the risk of yielding a non-effect value?](#137-what-is-the-risk-of-yielding-a-non-effect-value)
- [138: How do you protect secrets in sagas?](#138-how-do-you-protect-secrets-in-sagas)
- [139: How do you keep sagas fast in big apps?](#139-how-do-you-keep-sagas-fast-in-big-apps)
- [140: How do you handle a websocket that reconnects with backoff?](#140-how-do-you-handle-a-websocket-that-reconnects-with-backoff)
- [141: How do you migrate from redux-saga 0.x to 1.x?](#141-how-do-you-migrate-from-redux-saga-0x-to-1x)
- [142: How do you migrate an old store setup to configureStore?](#142-how-do-you-migrate-an-old-store-setup-to-configurestore)
- [143: How do you handle sagas that depend on state being rehydrated?](#143-how-do-you-handle-sagas-that-depend-on-state-being-rehydrated)
- [144: What makes a saga easy to test?](#144-what-makes-a-saga-easy-to-test)
- [145: How do you use delay instead of setTimeout in a saga?](#145-how-do-you-use-delay-instead-of-settimeout-in-a-saga)
- [146: Scenario: how do you build a file upload with progress?](#146-scenario-how-do-you-build-a-file-upload-with-progress)
- [147: Scenario: how do you handle a checkout that must be cancelled on navigation?](#147-scenario-how-do-you-handle-a-checkout-that-must-be-cancelled-on-navigation)
- [148: Scenario: a search page sends many requests as the user types. How do you design it?](#148-scenario-a-search-page-sends-many-requests-as-the-user-types-how-do-you-design-it)
- [149: Scenario: how do you share one saga flow between a web and a mobile app?](#149-scenario-how-do-you-share-one-saga-flow-between-a-web-and-a-mobile-app)
- [150: When should you not use Redux-Saga?](#150-when-should-you-not-use-redux-saga)

---

# Easy Questions (1-50)

## 1: What is Redux-Saga?

Redux-Saga is a middleware library for Redux that handles side effects such as API calls, timers, and websocket messages. You write the side effect logic as generator functions called sagas. The sagas run alongside your reducers, so reducers stay pure and do not need to know about async work.

## 2: What problem does Redux-Saga solve?

Plain Redux reducers must be pure, so they cannot fetch data or wait for a timer. Side effects end up in components or in action creators, which spreads the logic out and makes it hard to test. Redux-Saga keeps this logic in one place, lets you describe the steps of a flow in order, and gives you tools to cancel, race, and retry those steps.

## 3: How do you install Redux-Saga?

Install the package with npm or yarn. You also need Redux Toolkit if you want to use `configureStore` as shown in the later answers.

```bash
npm install redux-saga @reduxjs/toolkit react-redux
```

## 4: What is a saga?

A saga is a generator function that yields effects. Each `yield` pauses the saga until the middleware has carried out the effect and, in most cases, sent back a result. Sagas are usually split into watchers, which listen for actions, and workers, which do the actual work.

## 5: Why does Redux-Saga use generator functions?

A generator can pause at each `yield` and resume later, which lets the middleware run an async step, wait for it, and then continue with the next line. This makes async code read like normal sequential code. The generator also gives the middleware a single place to cancel the flow, since it can stop resuming the generator at any point.

## 6: What does yield do inside a saga?

The `yield` keyword hands an effect object to the saga middleware. The middleware runs the effect, such as a `call` to an API, and resumes the generator with the result. If the effect fails, the error is thrown back into the generator at the `yield` line, so a `try/catch` around it works as expected.

## 7: What is an effect?

An effect is a plain JavaScript object that describes an instruction for the middleware, such as "call this function", "dispatch this action", or "wait for this action". Effect creators like `call`, `put`, and `take` only build these objects, so the saga stays easy to test. The middleware is the one that actually performs the work.

## 8: Where do you import effects from?

Effects are imported from the `redux-saga/effects` entry point. The default export of the `redux-saga` package is the middleware factory.

```js
import { call, put, take, takeEvery } from "redux-saga/effects";
import createSagaMiddleware from "redux-saga";
```

## 9: What does createSagaMiddleware return?

`createSagaMiddleware` is a factory that returns a Redux middleware. You call it once, add the result to the store's middleware list, and then call `run` on it to start your root saga. It can also take options such as `context` and `onError`.

## 10: How do you add the saga middleware to a store with configureStore?

Create the middleware, add it with `concat` to the default middleware list, and run the root saga after the store exists. The example below assumes you have a `reducer`, which can be a single reducer or a combined one, and a `rootSaga` generator.

```js
// store.js
import { configureStore } from "@reduxjs/toolkit";
import createSagaMiddleware from "redux-saga";
import rootReducer from "./reducers";
import rootSaga from "./sagas";

const sagaMiddleware = createSagaMiddleware();

export const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(sagaMiddleware),
});

sagaMiddleware.run(rootSaga);
```

## 11: Why do you call sagaMiddleware.run?

The middleware does nothing until you call `run` with a root saga. `run` starts the generator, runs its effects, and returns a task object you can use to track or cancel it. Forgetting this call is a common reason a saga seems to do nothing.

## 12: What does take do?

`take` pauses the saga until an action matching the pattern is dispatched, then resumes with that action as the value of the `yield`. It is the main way a saga waits for something to happen in the app. The saga only receives the action once, so a loop is needed to handle the action again.

```js
import { take } from "redux-saga/effects";

function* waitForLogin() {
  const action = yield take("auth/loginSuccess");
  console.log("user id:", action.payload.id);
}
```

## 13: What does put do?

`put` dispatches an action to the Redux store from inside a saga. It is the saga version of calling `dispatch`. The action goes through the normal reducers and middleware, so your slices update as usual.

```js
import { put } from 'redux-saga/effects'
import { usersLoaded } from './usersSlice'

yield put(usersLoaded(users))
```

## 14: What is the difference between put and dispatch?

Both send an action through the store. `put` is an effect, so the middleware runs it and it is queued through the saga scheduler, which keeps the order of steps predictable. `dispatch` is a plain function call that you would use in components or thunks. Inside a saga, use `put`.

## 15: What does call do?

`call` tells the middleware to run a function and wait for its result. If the function returns a promise, the saga waits until the promise settles. If it throws, the error is raised at the `yield` line.

```js
import { call } from 'redux-saga/effects'

const user = yield call(fetchUser, userId)
```

## 16: How do you call a method on an object with call?

Pass an array with the object and the method as the first argument. This keeps `this` set to the object, which a plain function call would lose.

```js
import { call } from 'redux-saga/effects'

const user = yield call([api, api.fetchUser], userId)
```

## 17: What does select do?

`select` reads from the Redux state. It takes a selector function, runs it against the current state, and returns the result to the saga. Using `select` keeps state access inside the saga rather than passing values in from the component.

```js
import { select } from 'redux-saga/effects'

const token = yield select((state) => state.auth.token)
```

## 18: What does takeEvery do?

`takeEvery` is a helper that starts a worker saga every time a matching action is dispatched. It does not wait for earlier workers to finish, so several can run at the same time. Each call is a separate task.

```js
import { takeEvery } from "redux-saga/effects";

function* rootSaga() {
  yield takeEvery("users/fetchRequested", fetchUsers);
}
```

## 19: What does takeLatest do?

`takeLatest` starts a worker for each matching action, but it cancels the previous worker if it is still running. Only the result of the most recent action is kept. It is a good fit for search boxes or any request where only the latest answer matters.

## 20: What does takeLeading do?

`takeLeading` starts a worker for the first matching action and ignores any further matching actions until that worker finishes. It suits actions like form submits, where you do not want a second click to start a second request while the first is still running.

## 21: What is the difference between take and takeEvery?

`take` is an effect that waits for one matching action inside a generator, and the saga must loop to wait again. `takeEvery` is a helper that does that loop for you and forks a new worker for each action. Use `take` when a flow has several steps in a fixed order, and `takeEvery` when each action should be handled on its own.

## 22: What does fork do?

`fork` starts a function as a child task without blocking the parent saga. The parent continues right away and does not wait for the child. If the child throws an error, the error bubbles up to the parent, which is one reason `try/catch` is often placed inside the worker.

## 23: What is the difference between call and fork?

`call` blocks the saga until the function finishes and then returns its result. `fork` starts the function and returns a task immediately, so the saga keeps running. Use `call` when the next step needs the result, and `fork` when work can run in the background.

## 24: What does all do?

`all` runs several effects at the same time and waits until every one of them finishes. It returns an array or an object of results in the same shape as the input. If any effect fails, the whole `all` fails.

```js
import { all, call } from 'redux-saga/effects'

const [user, posts] = yield all([
  call(fetchUser, id),
  call(fetchPosts, id),
])
```

## 25: What does race do?

`race` runs several effects at the same time and resumes with the result of the first one to finish. The other effects are cancelled. It is often used to set timeouts or to stop a task when a cancel action arrives.

```js
import { call, race, delay } from 'redux-saga/effects'

const { response, timeout } = yield race({
  response: call(fetchUser, id),
  timeout: delay(5000),
})
```

## 26: What is delay?

`delay` is an effect that pauses the saga for a number of milliseconds. It is the saga version of `setTimeout` that works with cancellation. If the saga is cancelled during a `delay`, the timer stops too.

```js
import { delay, put } from 'redux-saga/effects'

yield delay(300)
yield put({ type: 'toast/hide' })
```

## 27: How do you wait for a specific action in a saga?

Use `take` with the action type string, or with an action creator's `match` function if you use Redux Toolkit. Both work because `take` accepts a string or a predicate function.

```js
import { take } from 'redux-saga/effects'
import { logout } from './authSlice'

yield take(logout.match)
```

## 28: What does the wildcard pattern do in take?

Passing `'*'` to `take` matches every dispatched action. It is useful for logging or for building a middleware-like saga that watches the whole store. Use it sparingly, because a saga that handles every action can be expensive.

## 29: Can take accept more than one pattern?

Yes. Pass an array of patterns to `take`, and it resumes on the first action that matches any of them. This is handy when a step can finish in more than one way.

```js
import { take } from 'redux-saga/effects'

const action = yield take(['order/paid', 'order/cancelled'])
```

## 30: What is a worker saga?

A worker saga does one job, such as fetching a user or saving a form. It usually takes the action as an argument, performs its effects, and then ends. Workers are kept small so they can be tested on their own.

## 31: What is a watcher saga?

A watcher saga listens for actions and starts the matching worker. Watchers are usually written with `takeEvery`, `takeLatest`, or `takeLeading`, and they run for the life of the app. Keeping watchers separate from workers makes the flow easier to read.

## 32: What is the root saga?

The root saga is the top-level generator that you pass to `sagaMiddleware.run`. It usually starts all the watchers for the app, often with `all`. Adding a new feature means adding its watcher to the root saga.

```js
import { all } from "redux-saga/effects";
import { watchUsers } from "./users/sagas";
import { watchCart } from "./cart/sagas";

export default function* rootSaga() {
  yield all([watchUsers(), watchCart()]);
}
```

## 33: How do you handle an error in a saga?

Wrap the effect in a `try/catch` block inside the generator. This keeps the error from ending the watcher, so the saga can dispatch a failure action and carry on.

```js
import { call, put, takeEvery } from "redux-saga/effects";
import { fetchUsersFailed, fetchUsersSucceeded } from "./usersSlice";

function* fetchUsers() {
  try {
    const users = yield call(api.getUsers);
    yield put(fetchUsersSucceeded(users));
  } catch (error) {
    yield put(fetchUsersFailed(error.message));
  }
}
```

## 34: What happens if a worker throws and there is no try/catch?

The error is raised in the worker's task, and it bubbles up to the parent. For a `takeEvery` watcher, that can stop the watcher from handling new actions. Catching errors inside the worker avoids that outcome.

## 35: What does cancelled do?

`cancelled()` returns true when the saga is being cancelled. It is usually used inside a `finally` block to tidy up, such as closing a connection or aborting a request.

```js
import { cancelled, call } from "redux-saga/effects";

function* task() {
  try {
    yield call(longJob);
  } finally {
    if (yield cancelled()) {
      console.log("task was cancelled, cleaning up");
    }
  }
}
```

## 36: How do you cancel a running task?

Call `cancel` on the task object returned by `fork` or `run`, or yield the `cancel` effect with the task. The cancelled saga runs its `finally` blocks, and any child tasks are cancelled too.

## 37: What does join do?

`join` waits for a forked task to finish and then returns its result. Use it after `fork` when the parent needs the child's result before moving on.

```js
import { fork, join, call } from 'redux-saga/effects'

const task = yield fork(fetchUser, id)
const user = yield join(task)
```

## 38: What does spawn do?

`spawn` starts a task that is detached from the parent. Errors in a spawned task do not bubble up to the parent, and the parent does not cancel it when the parent ends. Use it for work that should live on its own.

## 39: What is a task?

A task is the object that represents a running saga. Tasks come from `fork`, `spawn`, and `sagaMiddleware.run`. You can check whether a task is still running, cancel it, or convert it to a promise.

## 40: What does task.toPromise do?

`task.toPromise()` returns a promise that resolves with the saga's return value when the saga finishes. It is often used in tests and in server-side rendering to wait for a saga to complete.

## 41: What does apply do?

`apply` works like `call`, but you pass the context object and the function name with the arguments as a separate array. It is the explicit form of a method call, similar to `fn.apply(context, args)`.

```js
import { apply } from 'redux-saga/effects'

const data = yield apply(storage, storage.getItem, ['key'])
```

## 42: What is a plain value yielded in a saga?

If you yield a value that is not an effect, the middleware returns it straight away without waiting. It is allowed, but it is not useful for anything other than tests, so most code yields effects only.

## 43: Does Redux-Saga work with React?

Yes. Redux-Saga is independent of React, and it works through the store. Components read state with `useSelector` and dispatch actions with `useDispatch`, and the sagas react to those actions in the background.

## 44: Is Redux-Saga part of Redux Toolkit?

No. Redux-Saga is a separate package with its own API. Redux Toolkit's `configureStore` accepts it as one of the middleware in its list, and the two work well together.

## 45: What happens to an action when no saga is watching it?

The action still goes through the reducers as usual. The saga middleware passes every action to the next middleware, so a missing watcher does not block the update.

## 46: Why do the action creators from createSlice work with Redux-Saga?

Each action creator from `createSlice` has a `type` string and a `match` function. You can use either one in `take`, `takeEvery`, or `takeLatest`, so the saga reads the same action type that the reducer handles.

```js
import { takeLatest } from 'redux-saga/effects'
import { fetchUsers } from './usersSlice'

yield takeLatest(fetchUsers.type, loadUsers)
```

## 47: What is the difference between a saga and a thunk?

A thunk is a function that Redux Toolkit or Redux Thunk calls with `dispatch` and `getState`. It runs once and returns a value or a promise. A saga is a generator that the middleware runs, so it can wait for actions, race tasks, and cancel work. Sagas suit complex flows, while thunks suit simpler requests.

## 48: What is the effect object for a call?

An effect for `call` is a plain object whose `type` is `'CALL'`, with a `payload` that holds the context, the function, and its arguments. The middleware reads it and runs the function. You rarely build these objects by hand, but reading one helps when debugging or writing tests.

## 49: Can a saga dispatch an action that another saga reacts to?

Yes. A `put` sends an action through the store, and any saga with a matching `take` or `takeEvery` reacts to it. This is a common way to chain steps across features.

## 50: What is the simplest possible saga?

A saga can be a generator that dispatches one action and ends. It is a good first step to confirm the middleware is wired up correctly.

```js
import { put } from "redux-saga/effects";

function* hello() {
  yield put({ type: "app/started" });
}
```

# Moderate Questions (51-100)

## 51: How do you load data with a saga and track its loading state?

Dispatch a request action, then in the worker set a loading flag, call the API, and store the result or the error. The slice reducers handle each action, so the saga only sends actions and does the async work.

```js
import { call, put, takeLatest } from "redux-saga/effects";
import {
  fetchUsersStarted,
  fetchUsersSucceeded,
  fetchUsersFailed,
  fetchUsers,
} from "./usersSlice";
import { api } from "./api";

function* loadUsers() {
  yield put(fetchUsersStarted());
  try {
    const users = yield call(api.getUsers);
    yield put(fetchUsersSucceeded(users));
  } catch (error) {
    yield put(fetchUsersFailed(error.message));
  }
}

export function* watchUsers() {
  yield takeLatest(fetchUsers.type, loadUsers);
}
```

## 52: How do you use takeLatest for a search box?

Use `takeLatest` on the search action so each new keystroke cancels the request for the previous one. Only the answer to the newest query reaches the store. Pair it with `debounce` if you also want to wait for the user to stop typing.

## 53: How do you debounce an action in a saga?

Use the `debounce` helper with a delay in milliseconds, the action pattern, and the worker. It waits until no matching action has arrived for that long, then runs the worker once with the last action.

```js
import { debounce, call, put } from "redux-saga/effects";
import { searchChanged, searchSucceeded } from "./searchSlice";
import { api } from "./api";

function* runSearch(action) {
  const results = yield call(api.search, action.payload);
  yield put(searchSucceeded(results));
}

export function* watchSearch() {
  yield debounce(300, searchChanged.type, runSearch);
}
```

## 54: How do you throttle an action in a saga?

The `throttle` helper runs the worker for the first matching action, then ignores matches for the given time window, and keeps the most recent one to run after the window ends. It suits scroll or resize handlers that should not flood the store.

## 55: How does the worker receive the action payload?

`takeEvery`, `takeLatest`, and `takeLeading` pass the matching action as the first argument to the worker. The worker can read `action.payload` from it. If the worker needs more arguments, wrap it in another function that passes them along.

## 56: How do you pass extra arguments to a worker saga?

Give the worker extra arguments through a wrapper, because the helpers only pass the action. The wrapper is a generator that calls the worker with the values you need.

```js
import { takeEvery, call } from "redux-saga/effects";

function* saveItem(apiClient, action) {
  yield call([apiClient, apiClient.save], action.payload);
}

export function* watchSave(apiClient) {
  yield takeEvery("items/saveRequested", saveItem, apiClient);
}
```

## 57: How do you run several requests in parallel?

Use `all` with one `call` effect for each request. The saga waits for all of them, then continues with the combined results. If one fails, the others are cancelled and the error is thrown into the saga.

## 58: How do you add a timeout to a request?

Use `race` between the request and a `delay` effect. If the delay finishes first, the request is cancelled and you can dispatch a timeout failure.

```js
import { call, delay, put, race } from "redux-saga/effects";

function* fetchWithTimeout(action) {
  const { data, timeout } = yield race({
    data: call(api.fetchReport, action.payload),
    timeout: delay(10000),
  });
  if (timeout) {
    yield put({ type: "report/timedOut" });
    return;
  }
  yield put({ type: "report/loaded", payload: data });
}
```

## 59: How do you poll an API with a saga?

Write a loop that calls the API, dispatches the result, and waits with `delay` before the next call. The loop runs until a stop action arrives or the task is cancelled.

```js
import { call, delay, put } from "redux-saga/effects";

function* poll() {
  while (true) {
    const status = yield call(api.getStatus);
    yield put({ type: "status/received", payload: status });
    yield delay(5000);
  }
}
```

## 60: How do you stop polling when a stop action is dispatched?

Use `race` between the poll loop and a `take` for the stop action. When the stop action arrives first, the race cancels the loop.

```js
import { call, delay, put, race, take } from "redux-saga/effects";

function* pollUntilStopped() {
  yield race({
    loop: call(pollLoop),
    stop: take("status/pollStopped"),
  });
}

function* pollLoop() {
  while (true) {
    const status = yield call(api.getStatus);
    yield put({ type: "status/received", payload: status });
    yield delay(5000);
  }
}
```

## 61: How do you run two tasks in parallel and wait for both?

Use `fork` for each task to start them without blocking, then `join` each task to wait for its result. This gives the same outcome as `all`, but it lets you start the tasks at different times.

## 62: When should you use all instead of fork and join?

Use `all` when the tasks are known up front and you just need their results together. Use `fork` and `join` when you need to start work in steps, or when you want to read one result before starting another task.

## 63: How do you read a value from the store inside a worker?

Use `select` with a selector function. You can pass a selector from a slice, such as one created with `createSelector` from Reselect, which Redux Toolkit re-exports.

```js
import { select, call } from "redux-saga/effects";
import { selectAuthToken } from "./authSlice";

function* fetchProfile() {
  const token = yield select(selectAuthToken);
  const profile = yield call(api.getProfile, token);
  return profile;
}
```

## 64: Can you use a slice selector with select?

Yes. A slice selector is a plain function that takes the state and returns part of it, so `select` works with it directly. Keeping selectors in the slice file means the saga and the components read the same data.

## 65: Should I use createAsyncThunk or a saga?

`createAsyncThunk` handles the common fetch flow with pending, fulfilled, and rejected actions and needs very little code. A saga is better for flows with several steps, cancellation, racing, or debouncing. Many teams use `createAsyncThunk` for simple requests and sagas for the rest.

## 66: How do you retry a failed request?

Use the `retry` effect with the number of tries, the delay between tries in milliseconds, and the function with its arguments. If every try fails, the last error is thrown into the saga.

```js
import { call, retry } from 'redux-saga/effects'

const data = yield retry(3, 1000, api.fetchOrders, customerId)
```

## 67: How do you add exponential backoff with Redux-Saga?

The `retry` effect uses a fixed delay. For exponential backoff, write a small loop with `delay` and double the wait time after each failure. Put the loop in a worker, and cap the maximum number of attempts.

## 68: What is a channel?

A channel is a queue that sagas use to send and receive messages. You create one with `channel()`, and one saga can `put` messages into it while another saga `take`s them. Channels are useful when messages come from outside Redux, such as a websocket.

## 69: How do you read messages from a channel?

Yield `take` with the channel as the argument. The saga pauses until a message arrives, and it resumes with that message as the result.

```js
import { call, put, take } from "redux-saga/effects";
import { channel } from "redux-saga";

function* consumer(chan) {
  while (true) {
    const message = yield take(chan);
    yield put({ type: "chat/received", payload: message });
  }
}
```

## 70: What is eventChannel used for?

`eventChannel` turns a callback-based API into a channel that sagas can take from. You pass a subscribe function that receives an `emit` callback and returns an unsubscribe function. Websockets, DOM events, and timers are common examples.

## 71: How do you wrap a websocket with eventChannel?

Create the socket inside the subscribe function, emit each message, and return a function that closes the socket. The saga takes messages from the channel and closes it in a `finally` block.

```js
import { eventChannel, END } from "redux-saga";

function createSocketChannel(url) {
  return eventChannel((emit) => {
    const socket = new WebSocket(url);
    socket.onmessage = (event) => emit(JSON.parse(event.data));
    socket.onclose = () => emit(END);
    return () => socket.close();
  });
}
```

## 72: What is the END value?

`END` is a special value that tells a channel to close. A saga that takes from a closed channel receives `END` and then finishes. Emitting `END` from an event channel is the standard way to tell the saga the source is done.

## 73: How do you set up Redux-Saga with a context?

Pass a `context` object to `createSagaMiddleware`. Sagas can then read those values with `getContext`, which is a clean way to inject an API client or a logger without importing it everywhere.

```js
import { configureStore } from "@reduxjs/toolkit";
import createSagaMiddleware from "redux-saga";
import { api } from "./api";
import rootReducer from "./reducers";
import rootSaga from "./sagas";

const sagaMiddleware = createSagaMiddleware({ context: { api } });

export const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(sagaMiddleware),
});

sagaMiddleware.run(rootSaga);
```

## 74: How do you read a context value in a saga?

Use the `getContext` effect with the key name. It returns the value that was passed in the middleware options or set with `setContext`.

```js
import { call, getContext } from "redux-saga/effects";

function* fetchUser(action) {
  const api = yield getContext("api");
  const user = yield call([api, api.getUser], action.payload);
  return user;
}
```

## 75: How do you change context values inside a saga?

Use `setContext` to add or update values for the saga and its child tasks. The change does not affect the parent or sibling tasks, which makes it useful for scoped settings such as a request id.

## 76: How do you test a saga without the store?

Run it with `runSaga`, which takes options such as `dispatch`, `getState`, and `context`, then the saga and its arguments. Record the dispatched actions into an array, then check the array after the saga finishes.

```js
import { runSaga } from "redux-saga";
import { fetchUsers } from "./sagas";

test("dispatches the loaded users", async () => {
  const dispatched = [];
  const fakeApi = { getUsers: async () => [{ id: 1 }] };

  await runSaga(
    {
      dispatch: (action) => dispatched.push(action),
      getState: () => ({}),
      context: { api: fakeApi },
    },
    fetchUsers,
  ).toPromise();

  expect(dispatched).toEqual([
    { type: "users/fetchSucceeded", payload: [{ id: 1 }] },
  ]);
});
```

## 77: How do you step through a saga in a unit test?

Call `next()` on the generator and compare each yielded effect with the expected one. This checks the order of effects without running them. Use `deepEqual` helpers from your test library, because effect objects are plain objects.

## 78: What is cloneableGenerator?

`cloneableGenerator` is a helper from `redux-saga/utils` that creates a generator you can clone at any point. It lets you test two branches of a saga, such as success and failure, from the same starting state.

```js
import { cloneableGenerator } from "redux-saga/utils";
import { call } from "redux-saga/effects";

const gen = cloneableGenerator(fetchUser)(action);
gen.next();
const success = gen.clone();
const failure = gen.clone();
```

## 79: What is redux-saga-test-plan?

`redux-saga-test-plan` is a third-party library that adds `expectSaga` and `testSaga` helpers. `expectSaga` runs the saga with a real or mocked store and checks the effects and dispatched actions. It is a popular choice when step-by-step generator tests become hard to read.

## 80: How do you structure sagas by feature?

Keep one folder per feature with a `sagas.js` file that holds its watchers and workers, next to the slice. The root saga imports the watchers from each feature and combines them with `all`. This keeps related code together and makes features easy to remove.

## 81: What is actionChannel used for?

`actionChannel` buffers matching actions so a saga can process them one at a time, even when they arrive quickly. It is useful when you need to handle actions in order and never run two at once. Unlike `takeLeading`, it keeps every action in the queue.

## 82: What does flush do?

`flush` takes all the messages that are waiting in a channel, or in an action channel, and returns them as an array. It is useful when you want to clear a backlog at once, for example after a reconnect.

## 83: How do you handle a login flow that waits for several actions?

Write a loop with `take` for the login request, then call the API, then wait for either a logout action or a session expiry. Each step is a separate `yield` in the generator, so the flow reads in order.

```js
import { call, put, take, race } from "redux-saga/effects";
import { api } from "./api";

function* authFlow() {
  while (true) {
    const { payload } = yield take("auth/loginRequested");
    const session = yield call(api.login, payload);
    yield put({ type: "auth/loggedIn", payload: session });

    yield race({
      logout: take("auth/logoutRequested"),
      expired: take("auth/sessionExpired"),
    });
    yield put({ type: "auth/loggedOut" });
  }
}
```

## 84: How do you cancel a saga when the user leaves a page?

Dispatch a navigation action from the router, or use a `take` for it in a `race` with the page flow. The race cancels the page saga, which runs its `finally` blocks to clean up.

## 85: How do you clean up a saga with finally?

Put cleanup code in a `finally` block. It runs when the saga finishes normally, throws an error, or is cancelled. Combine it with `cancelled()` when the cleanup should only happen on cancellation.

## 86: How do you use cps to call a Node-style callback function?

`cps` calls a function that takes a callback in the form `(error, result) => void`. The saga waits for the callback and resumes with the result or throws the error.

```js
import { cps } from 'redux-saga/effects'
import fs from 'node:fs'

const contents = yield cps(fs.readFile, '/tmp/notes.txt', 'utf8')
```

## 87: How do you call a callback-based function that is not Node-style?

Use `call` with a wrapper that returns a promise, or use `cps` if the callback follows the error-first pattern. For other callback styles, `eventChannel` or `call` with a small wrapper usually works better.

## 88: How do you use takeLeading for a form submit?

Use `takeLeading` on the submit action so only the first submit runs until it finishes. Later clicks are ignored, which stops double posts without extra state in the component.

```js
import { takeLeading, call, put } from "redux-saga/effects";

function* submitForm(action) {
  try {
    yield call(api.submitOrder, action.payload);
    yield put({ type: "order/submitted" });
  } catch (error) {
    yield put({ type: "order/submitFailed", payload: error.message });
  }
}

export function* watchSubmit() {
  yield takeLeading("order/submitRequested", submitForm);
}
```

## 89: How do you handle a request that must not run twice at the same time?

Use `takeLeading` for the worker, or use a `take` loop that waits for the worker to finish before reading the next action. Both approaches make sure only one copy of the task is active.

## 90: How do you dispatch an action from a saga for an optimistic update?

Put the optimistic action first so the UI updates at once, call the API, and then either confirm the change or roll it back with a failure action. The reducers handle both cases, so the saga only coordinates the order.

## 91: How do you use the RTK action creator with put?

Call the action creator and pass its result to `put`. This keeps the payload shape in sync with the slice, and the compiler or editor can help when the slice changes.

```js
import { put } from 'redux-saga/effects'
import { usersLoaded } from './usersSlice'

yield put(usersLoaded([{ id: 1, name: 'Ada' }]))
```

## 92: How do you test an error path in a saga?

Use `throw` at the `yield` line in the generator with `gen.throw(error)`, or mock the API to reject in a `runSaga` test. Then check that the saga dispatches the failure action.

## 93: How do you add a saga middleware option for error handling?

Pass an `onError` function to `createSagaMiddleware`. It receives errors that are not caught inside any saga, which makes it a good place to send errors to a monitoring service.

```js
import createSagaMiddleware from "redux-saga";

const sagaMiddleware = createSagaMiddleware({
  onError: (error, { sagaStack }) => {
    console.error(error, sagaStack);
  },
});
```

## 94: How do you use sagaMonitor for debugging?

Pass a `sagaMonitor` object with the hooks you need, such as `effectTriggered` or `effectResolved`, to `createSagaMiddleware`. The hooks run for every effect, so you can log them or record timings. Use it for development, because it adds work for each effect.

## 95: What are the trade-offs between Redux-Saga and Redux Toolkit listener middleware?

Listener middleware from Redux Toolkit runs effects with `listenerApi` and works with plain async functions, so it needs no generator syntax. Redux-Saga has richer tools for cancellation, racing, channels, and buffered actions. Pick the listener for simpler reactions and sagas for complex flows.

## 96: How do you use takeEvery with several action types?

Pass an array of action types, or a function that matches more than one type, to the helper. Both forms work with `takeEvery`, `takeLatest`, and `takeLeading`.

```js
import { takeEvery } from 'redux-saga/effects'

yield takeEvery(['cart/itemAdded', 'cart/itemRemoved'], syncCart)
```

## 97: How do you avoid a watcher being stopped by a failing worker?

Catch errors inside the worker, so no error reaches the watcher. You can also use `fork` with a wrapper that catches errors, then keep the watcher loop running.

## 98: How do you keep a watcher loop alive after one failure?

Write the watcher as a `while (true)` loop with `take`, and wrap the worker call in `try/catch`. The loop goes on to the next action even if the worker fails.

## 99: How do you write a saga in TypeScript?

Type the generator with `SagaIterator` from `redux-saga`, and type each `yield` through the effect creators. The return type is the iterator type, and effects like `call` and `select` keep the types of their arguments and results.

```ts
import { SagaIterator } from "redux-saga";
import { call, put } from "redux-saga/effects";
import { usersLoaded } from "./usersSlice";

export function* loadUsers(): SagaIterator {
  const users: User[] = yield call(api.getUsers);
  yield put(usersLoaded(users));
}
```

## 100: How do you handle the typed result of a yield in TypeScript?

Assign the yielded value to a typed variable, as shown in the previous answer. Redux-Saga's types do not infer the result of every effect in a generator, so the explicit annotation keeps the rest of the saga type-safe.

# Advanced Questions (101-150)

## 101: How does the middleware run an effect internally?

When the saga yields, the middleware reads the effect's type and runs a matching handler, such as the one for `CALL` or `PUT`. The handler then resumes the generator with the result or throws the error into it. The generator is driven by a small internal runner, often called a proc, that keeps the saga's state, its children, and its callbacks together.

## 102: What is the saga scheduler?

The scheduler is a queue that Redux-Saga uses to run work in a defined order. When a `put` is yielded during a dispatch, the scheduler delays its action until the current dispatch finishes. This avoids nested dispatches interrupting each other and keeps the order of actions predictable.

## 103: Why can a put not run inside a reducer?

Reducers must be pure, and a `put` changes the store. The scheduler is not meant to run inside a reducer, so putting from there leads to odd order or errors. Put only from sagas, or move the logic into a middleware or listener.

## 104: What states does a task go through?

A task starts as running and then ends in one of three ways: it completes with a result, it fails with an error, or it is cancelled. Once it has ended, it stays in that state. `isRunning`, `isCancelled`, and `result` on the task reflect these states.

## 105: How does cancellation reach child tasks?

Cancelling a task cancels every child that is attached to it, which means children started with `fork`. Each child runs its `finally` blocks, and the cancellation travels down the tree. Tasks started with `spawn` are detached and are not cancelled this way.

## 106: What is an attached fork?

An attached fork is a child started with `fork`. The parent waits for it to finish before it completes, and an error in it bubbles up. This is the default behavior, and it keeps related work tied to the lifecycle of the parent.

## 107: What is a detached task and when should you use it?

A detached task starts with `spawn`. The parent does not wait for it, and an error in it does not stop the parent. Use it for work that must outlive the flow that started it, such as a background sync, but make sure it is cancelled some other way.

## 108: What happens to losers in a race?

When one effect in a `race` wins, the others are cancelled. If a loser is a call to a promise-returning function, Redux-Saga cannot abort the network request by itself. Use an `AbortController` inside the function and abort it in a `finally` block when `cancelled()` is true.

## 109: How do you abort a fetch when a saga is cancelled?

Create an `AbortController` in the worker, pass its signal to `fetch`, and abort it in a `finally` block when the saga is cancelled. This frees the connection and prevents the old response from being processed.

```js
import { call, cancelled } from "redux-saga/effects";

function* fetchData(url) {
  const controller = new AbortController();
  try {
    const response = yield call(fetch, url, { signal: controller.signal });
    return yield call([response, response.json]);
  } finally {
    if (yield cancelled()) {
      controller.abort();
    }
  }
}
```

## 110: What is the difference between takeLatest and cancelling manually?

`takeLatest` is a helper that forks a new worker and cancels the old one for each action, which is the same as writing the cancel by hand with a `fork` and a `cancel`. Manual code gives you control over when to cancel and what to clean up, while the helper keeps the common pattern short.

## 111: How do the buffer types differ?

A channel has a buffer that holds messages until a taker reads them. `buffers.fixed(n)` holds up to n messages and throws when full. `buffers.expanding` grows without a limit. `buffers.dropping(n)` drops new messages when full, and `buffers.sliding(n)` drops the oldest message to make room. Pick the one that matches what should happen under load.

```js
import { buffers, channel } from "redux-saga";

const latestOnly = channel(buffers.sliding(1));
```

## 112: What is multicastChannel?

A `multicastChannel` sends each message to every taker that is waiting at that moment, so several sagas can receive the same message. Unlike a normal channel, a message is not kept for later takers. It is the right tool when several consumers need the same event stream.

## 113: How is END different from a regular message?

A regular message is delivered to one taker and the channel stays open. `END` closes the channel for all takers. A saga that takes `END` from a channel ends, and it is the standard way to tell sagas that the source of messages has finished.

## 114: How do you clean up an eventChannel properly?

Return an unsubscribe function from the subscribe callback, which the channel calls when it closes. Close the channel from the saga with `chan.close()` in a `finally` block so the subscription does not stay open after cancellation.

## 115: What causes memory leaks with long-running sagas?

A watcher that forks a worker for each action without removing the finished task keeps references alive. Event channels that are never closed keep their subscriptions. Using `takeEvery` with cleanup, closing channels in `finally`, and avoiding unbounded buffers all help.

## 116: How do you limit concurrency to three requests at a time?

Use a channel as a queue and start three worker sagas that take from it. Each worker processes one job at a time, so no more than three requests run at once. The channel buffer holds the rest of the jobs.

```js
import { call, channel, fork, take } from "redux-saga/effects";
import { buffers } from "redux-saga";

function* worker(jobs) {
  while (true) {
    const job = yield take(jobs);
    yield call(api.processJob, job);
  }
}

export function* pool() {
  const jobs = yield call(channel, buffers.expanding());
  for (let i = 0; i < 3; i++) {
    yield fork(worker, jobs);
  }
  // producers put jobs into the channel with `put(jobs, job)`
}
```

## 117: How does an error in a forked child affect the parent?

The error is thrown into the parent saga at the point where it is joined or where it is waiting. If the parent does not catch it, the parent fails and cancels its other children. This is why a worker that must not stop its parent should catch its own errors.

## 118: What happens to the root saga when a child throws?

If a child attached to the root saga throws and nothing catches the error, the root saga fails, and the middleware reports the error through `onError`. The other sagas under the root are cancelled. Catch errors in workers to keep the root alive.

## 119: How do you start a saga after the store is created?

Call `sagaMiddleware.run` with a saga at any time after the middleware is applied. This is useful for code split features, where you register their sagas when the feature loads. Keep a reference to the returned task so you can cancel it later.

## 120: How do you replace or hot reload sagas?

Keep the task returned from `run`, cancel it, and start the new root saga with `run`. This works in development when a saga file changes. Be careful that the old watchers are fully cancelled first, or the same action may run twice.

## 121: How do you use Redux-Saga with server-side rendering?

Create a new store per request, run the root saga, dispatch `END`, and wait for the task to finish. Dispatching `END` tells the watchers that no more actions are coming, so the task can complete. Then render with the final state.

```js
import { END } from "redux-saga";

store.dispatch(END);
await sagaTask.toPromise();
const html = renderToString(<App store={store} />);
```

## 122: Why is a store per request important in SSR?

A shared store would leak one user's data into another user's response, and the sagas from one request could affect another. Creating the store and its middleware per request keeps the state and the task tree separate.

## 123: What does the context option protect against?

The context option lets you inject dependencies such as an API client, a logger, or a feature flag service. It makes the saga depend on values passed in, not on imported globals. Tests can pass a fake client, which keeps tests fast and deterministic.

## 124: How do you handle a race between an optimistic update and the server response?

Apply the optimistic change with a `put`, then wait for the server response with `take` or `call`. If the server rejects the change, dispatch a rollback action that restores the previous state. Use a request id so late responses for old requests are ignored.

## 125: How do you handle token refresh for many requests at once?

Use `takeLeading` or a shared task for the refresh, so only one refresh runs at a time. Other requests that get a 401 wait for that task with `join`, then retry with the new token. This avoids a refresh storm.

## 126: How do you make a saga idempotent when it retries a request?

Send an idempotency key with each attempt, which the server uses to ignore duplicates. Generate the key once in the worker, before the retry loop, so every retry uses the same value.

## 127: How does select interact with performance?

`select` runs the selector each time the saga reads it, so an expensive selector runs often. Use memoized selectors from Reselect, which Redux Toolkit provides, and select only the small slice of state the saga needs.

## 128: How do you avoid selecting too much state?

Select the specific fields you need, not the whole state. Returning a large object from a selector creates a new value on each call unless it is memoized. Smaller selectors make the saga easier to test too.

## 129: How do sagas interact with React rendering?

Sagas run outside the render cycle and dispatch actions to the store, so React only re-renders when subscribed state changes. Avoid reading or writing React state from a saga. Components should read data with `useSelector` and send intent with `dispatch`.

## 130: How do you wait for several actions in any order?

Use `race` with several `take` effects, or use a loop that tracks which actions have arrived. The loop approach is more flexible when the order changes and the saga must keep the results it has so far.

```js
import { all, put, take } from "redux-saga/effects";

function* waitForBoth() {
  yield all([take("profile/loaded"), take("settings/loaded")]);
  yield put({ type: "app/ready" });
}
```

Both `take` effects are registered when the `all` starts, so the actions can arrive in either order. The saga must start waiting before the actions are dispatched, because an action that arrives earlier is not stored.

## 131: How do you handle the case where an action arrives before the saga is ready?

Use a channel with a buffer, or start the watcher before dispatching the action. An action dispatched before any `take` is running is not stored, so it is lost. Buffering with `actionChannel` solves this for watchers that start late.

## 132: What is actionChannel and how is it different from takeLeading?

`actionChannel` queues matching actions, and the saga takes them in order one at a time. `takeLeading` ignores new actions while a worker is busy. The queue keeps every action, while leading drops the extra ones.

## 133: How do you structure sagas for a multi-step wizard?

Use one saga per wizard that waits for each step's action in order with `take`, and stores progress in the slice. If the user goes back, the saga reads the store and resumes from the right step. Race the wizard against a cancel action so it stops cleanly.

## 134: How do you report saga errors to a monitoring service?

Use `onError` on the middleware for uncaught errors, and catch expected errors inside workers, then send them with a logging call. Keep the service call inside a `call` effect so it is testable and does not block the flow.

## 135: How do you test a saga with a fake clock?

Use `delay` in the saga and mock the time source, or use Jest fake timers and advance them. Because `delay` is an effect, a test can step past it without waiting real time, which keeps timing tests fast.

## 136: What does the return value of a saga become?

The value a saga returns becomes the result of its task. A parent can read it with `join`, and `task.toPromise()` resolves with it. Returning the final state is an easy way to pass data back to a caller.

## 137: What is the risk of yielding a non-effect value?

Yielding a plain value returns it immediately, so a missing `yield` or a forgotten effect creator goes unnoticed. The code looks correct but does nothing. Linting rules and typed effects help catch these mistakes.

## 138: How do you protect secrets in sagas?

Avoid putting tokens or passwords in action payloads, because Redux DevTools and logs can show them. Read secrets from the context or the store when the call is made, and remove them from logged actions with a middleware that redacts known keys.

## 139: How do you keep sagas fast in big apps?

Keep watchers light, use `takeLatest` or `takeLeading` to limit work, and avoid selecting large state. Batch related updates into one `put` when possible, and avoid logging every effect in production by leaving `sagaMonitor` off.

## 140: How do you handle a websocket that reconnects with backoff?

Put the socket in an event channel and run a loop that opens it, takes messages, and on close waits with `delay` before reconnecting. Double the delay after each failure, reset it after a successful open, and cancel the loop on logout.

## 141: How do you migrate from redux-saga 0.x to 1.x?

Most of the effect creators and helpers keep their names, so the main work is checking imports from `redux-saga/effects` and the types package. Read the changelog for each major release, because some behavior changed between versions. Then run the test suite, and update the library and its types together, since mismatched versions cause confusing errors.

## 142: How do you migrate an old store setup to configureStore?

Replace `createStore` and `applyMiddleware` with `configureStore`, and pass the saga middleware through the `middleware` callback with `getDefaultMiddleware().concat(sagaMiddleware)`. The sagas themselves stay the same, and `run` is still called after the store is created.

## 143: How do you handle sagas that depend on state being rehydrated?

Wait for the rehydration action before starting the flow, for example with `take` on the persist action that marks the state as ready. Starting too early can read the default state and cause a wrong request.

## 144: What makes a saga easy to test?

A saga with small workers, injected dependencies through context, and selectors kept outside the generator is easier to test. Tests can then check the effects one by one, or run the saga with `runSaga` and fake dependencies.

## 145: How do you use delay instead of setTimeout in a saga?

Use the `delay` effect, which the middleware cancels with the task. A `setTimeout` inside a saga would keep running after cancellation and could dispatch an action for a flow that no longer exists.

## 146: Scenario: how do you build a file upload with progress?

Create an event channel that emits progress events from the upload and a final message when it completes. A saga takes from the channel and dispatches progress actions. A `race` with a cancel action stops the upload, and the channel is closed in `finally`.

## 147: Scenario: how do you handle a checkout that must be cancelled on navigation?

Run the checkout flow inside a task, and race it against a navigation action. If the user leaves, the race cancels the flow, and the `finally` block releases any reserved stock. Use `call` for each step so the cancellation reaches the pending request.

## 148: Scenario: a search page sends many requests as the user types. How do you design it?

Use `debounce` to wait for typing to pause, then `takeLatest` so only the newest query is in flight. Cancel the previous request with an abort controller, and store results keyed by query so a stale response never shows. Test the flow with a fake clock.

## 149: Scenario: how do you share one saga flow between a web and a mobile app?

Keep the sagas and slices in a shared package and inject the platform specifics, such as the HTTP client or storage, through the context option. Each app creates its own store and passes its own context. The shared flows stay identical on both platforms.

## 150: When should you not use Redux-Saga?

Skip Redux-Saga for small apps with simple fetches, where Redux Toolkit's `createAsyncThunk` or RTK Query is enough. Teams that are new to generators may also find the extra concepts slow them down. Redux-Saga pays off when flows are long, need cancellation or racing, or coordinate many actions.
