# XState Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about XState: 50 easy (1-50), 50 moderate (51-100) and 50 advanced (101-150). The answers target XState v5, the `xstate` 5.x package, with `setup()`, `createActor()` and `fromPromise()`. React examples use the `@xstate/react` hooks from the v5 line, and the small store questions use `@xstate/store`. Code examples are in JavaScript.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is XState?](#1-what-is-xstate)
- [2: What is a finite state machine?](#2-what-is-a-finite-state-machine)
- [3: What is a statechart?](#3-what-is-a-statechart)
- [4: Why would a front end developer use a state machine?](#4-why-would-a-front-end-developer-use-a-state-machine)
- [5: What is a state in XState?](#5-what-is-a-state-in-xstate)
- [6: What is an event in XState?](#6-what-is-an-event-in-xstate)
- [7: What is a transition?](#7-what-is-a-transition)
- [8: What is the difference between createMachine and setup?](#8-what-is-the-difference-between-createmachine-and-setup)
- [9: What does createActor do?](#9-what-does-createactor-do)
- [10: Why do you need to call start on an actor?](#10-why-do-you-need-to-call-start-on-an-actor)
- [11: How do you send an event to an actor?](#11-how-do-you-send-an-event-to-an-actor)
- [12: What is a snapshot?](#12-what-is-a-snapshot)
- [13: What is snapshot.value?](#13-what-is-snapshotvalue)
- [14: How do you check the current state?](#14-how-do-you-check-the-current-state)
- [15: What is context?](#15-what-is-context)
- [16: How do you update context?](#16-how-do-you-update-context)
- [17: What is an action?](#17-what-is-an-action)
- [18: What are entry and exit actions?](#18-what-are-entry-and-exit-actions)
- [19: What is a guard?](#19-what-is-a-guard)
- [20: What is the initial state?](#20-what-is-the-initial-state)
- [21: What is a final state?](#21-what-is-a-final-state)
- [22: What is a compound state?](#22-what-is-a-compound-state)
- [23: What is a parallel state?](#23-what-is-a-parallel-state)
- [24: What is an always transition?](#24-what-is-an-always-transition)
- [25: How do you delay a transition with after?](#25-how-do-you-delay-a-transition-with-after)
- [26: How do you run a promise from a machine?](#26-how-do-you-run-a-promise-from-a-machine)
- [27: What does fromPromise do?](#27-what-does-frompromise-do)
- [28: What is an actor?](#28-what-is-an-actor)
- [29: What is input in XState v5?](#29-what-is-input-in-xstate-v5)
- [30: What is output in a final state?](#30-what-is-output-in-a-final-state)
- [31: How do you start a child actor from an action?](#31-how-do-you-start-a-child-actor-from-an-action)
- [32: What is sendTo?](#32-what-is-sendto)
- [33: What is sendParent?](#33-what-is-sendparent)
- [34: What does raise do?](#34-what-does-raise-do)
- [35: What does emit do?](#35-what-does-emit-do)
- [36: How do you listen to events from an actor?](#36-how-do-you-listen-to-events-from-an-actor)
- [37: How do you stop an actor?](#37-how-do-you-stop-an-actor)
- [38: When do you use actor.getSnapshot?](#38-when-do-you-use-actorgetsnapshot)
- [39: What does actor.subscribe do?](#39-what-does-actorsubscribe-do)
- [40: What are the possible values of snapshot.status?](#40-what-are-the-possible-values-of-snapshotstatus)
- [41: What is snapshot.can?](#41-what-is-snapshotcan)
- [42: What are tags, and how do you check them?](#42-what-are-tags-and-how-do-you-check-them)
- [43: What is meta on a state?](#43-what-is-meta-on-a-state)
- [44: What is a machine provided with setup?](#44-what-is-a-machine-provided-with-setup)
- [45: What is the difference between a machine and an actor?](#45-what-is-the-difference-between-a-machine-and-an-actor)
- [46: Can you reuse one machine in several places?](#46-can-you-reuse-one-machine-in-several-places)
- [47: How do you test a machine?](#47-how-do-you-test-a-machine)
- [48: What does machine.provide do?](#48-what-does-machineprovide-do)
- [49: What are delays in setup?](#49-what-are-delays-in-setup)
- [50: What is the XState inspector?](#50-what-is-the-xstate-inspector)

### Moderate Questions (51-100)

- [51: How do you use XState in a React component?](#51-how-do-you-use-xstate-in-a-react-component)
- [52: What does useSelector do?](#52-what-does-useselector-do)
- [53: What is the difference between useActor and useActorRef?](#53-what-is-the-difference-between-useactor-and-useactorref)
- [54: How do you pass input to a machine in React?](#54-how-do-you-pass-input-to-a-machine-in-react)
- [55: How do you share one actor across components?](#55-how-do-you-share-one-actor-across-components)
- [56: Why should you not call createActor directly in a component body?](#56-why-should-you-not-call-createactor-directly-in-a-component-body)
- [57: How do you load data with fromPromise in a React app?](#57-how-do-you-load-data-with-frompromise-in-a-react-app)
- [58: How do you cancel a fetch when the user leaves the loading state?](#58-how-do-you-cancel-a-fetch-when-the-user-leaves-the-loading-state)
- [59: How do you retry a failed request?](#59-how-do-you-retry-a-failed-request)
- [60: How do you debounce input with XState?](#60-how-do-you-debounce-input-with-xstate)
- [61: What does reenter do?](#61-what-does-reenter-do)
- [62: How do you pass parameters to a guard?](#62-how-do-you-pass-parameters-to-a-guard)
- [63: What does enqueueActions do?](#63-what-does-enqueueactions-do)
- [64: How do you run a timer that sends events on an interval?](#64-how-do-you-run-a-timer-that-sends-events-on-an-interval)
- [65: How do you listen for DOM events inside a machine?](#65-how-do-you-listen-for-dom-events-inside-a-machine)
- [66: How do you save and restore a machine's state?](#66-how-do-you-save-and-restore-a-machines-state)
- [67: What happens to a pending promise when you restore a snapshot?](#67-what-happens-to-a-pending-promise-when-you-restore-a-snapshot)
- [68: How do you validate a value on entry to a state?](#68-how-do-you-validate-a-value-on-entry-to-a-state)
- [69: What does onDone do on compound and parallel states?](#69-what-does-ondone-do-on-compound-and-parallel-states)
- [70: How do you handle an error from an invoked actor?](#70-how-do-you-handle-an-error-from-an-invoked-actor)
- [71: What happens to a timeout when the state changes early?](#71-what-happens-to-a-timeout-when-the-state-changes-early)
- [72: How do you type events in TypeScript?](#72-how-do-you-type-events-in-typescript)
- [73: How do you name actions in setup?](#73-how-do-you-name-actions-in-setup)
- [74: What are common mistakes with assign?](#74-what-are-common-mistakes-with-assign)
- [75: How do you compose machines?](#75-how-do-you-compose-machines)
- [76: How do you model a multi-step form?](#76-how-do-you-model-a-multi-step-form)
- [77: How do you build a countdown timer?](#77-how-do-you-build-a-countdown-timer)
- [78: What is a history state?](#78-what-is-a-history-state)
- [79: How do you connect a router to a machine?](#79-how-do-you-connect-a-router-to-a-machine)
- [80: How do you create a store with @xstate/store?](#80-how-do-you-create-a-store-with-xstatestore)
- [81: How do you send an event to a store?](#81-how-do-you-send-an-event-to-a-store)
- [82: When should you use @xstate/store instead of a full machine?](#82-when-should-you-use-xstatestore-instead-of-a-full-machine)
- [83: How do you read a store from React?](#83-how-do-you-read-a-store-from-react)
- [84: Where should you put side effects that depend on the store?](#84-where-should-you-put-side-effects-that-depend-on-the-store)
- [85: Why should actions not call async functions directly?](#85-why-should-actions-not-call-async-functions-directly)
- [86: How do you pass data to a child actor when it starts?](#86-how-do-you-pass-data-to-a-child-actor-when-it-starts)
- [87: How do you use an actor's done status in a parent?](#87-how-do-you-use-an-actors-done-status-in-a-parent)
- [88: How do you avoid race conditions in async loads?](#88-how-do-you-avoid-race-conditions-in-async-loads)
- [89: How do you throttle an event with XState?](#89-how-do-you-throttle-an-event-with-xstate)
- [90: How do you add a timeout to an async request?](#90-how-do-you-add-a-timeout-to-an-async-request)
- [91: How do you pass event data into an invoked actor?](#91-how-do-you-pass-event-data-into-an-invoked-actor)
- [92: How do two actors share data?](#92-how-do-two-actors-share-data)
- [93: How do you write a unit test for a machine with Vitest?](#93-how-do-you-write-a-unit-test-for-a-machine-with-vitest)
- [94: Why should machines be defined outside React components?](#94-why-should-machines-be-defined-outside-react-components)
- [95: How do you handle keyboard shortcuts with a machine?](#95-how-do-you-handle-keyboard-shortcuts-with-a-machine)
- [96: How do you add a new field to a form machine?](#96-how-do-you-add-a-new-field-to-a-form-machine)
- [97: How do you reset a machine to its starting state?](#97-how-do-you-reset-a-machine-to-its-starting-state)
- [98: What is a wildcard transition?](#98-what-is-a-wildcard-transition)
- [99: How do you reduce the number of states in a big machine?](#99-how-do-you-reduce-the-number-of-states-in-a-big-machine)
- [100: How do you keep a machine readable as it grows?](#100-how-do-you-keep-a-machine-readable-as-it-grows)

### Advanced Questions (101-150)

- [101: How does XState process one event internally?](#101-how-does-xstate-process-one-event-internally)
- [102: What is the actor system?](#102-what-is-the-actor-system)
- [103: When are child actors stopped?](#103-when-are-child-actors-stopped)
- [104: How do parent and child actors communicate safely?](#104-how-do-parent-and-child-actors-communicate-safely)
- [105: What does immutable snapshot mean for performance?](#105-what-does-immutable-snapshot-mean-for-performance)
- [106: How do you avoid unnecessary React renders with useSelector?](#106-how-do-you-avoid-unnecessary-react-renders-with-useselector)
- [107: How do persisted snapshots handle child actors?](#107-how-do-persisted-snapshots-handle-child-actors)
- [108: How do you version persisted snapshots?](#108-how-do-you-version-persisted-snapshots)
- [109: How do you model optimistic updates?](#109-how-do-you-model-optimistic-updates)
- [110: How would you model offline sync with states?](#110-how-would-you-model-offline-sync-with-states)
- [111: What are the trade-offs of one big machine versus many small actors?](#111-what-are-the-trade-offs-of-one-big-machine-versus-many-small-actors)
- [112: How do you keep machines pure and testable?](#112-how-do-you-keep-machines-pure-and-testable)
- [113: What is fromTransition?](#113-what-is-fromtransition)
- [114: Show a reducer-style actor with fromTransition.](#114-show-a-reducer-style-actor-with-fromtransition)
- [115: How do you test timers with after?](#115-how-do-you-test-timers-with-after)
- [116: How do you avoid leaks with actors in React?](#116-how-do-you-avoid-leaks-with-actors-in-react)
- [117: How does XState work with server rendering?](#117-how-does-xstate-work-with-server-rendering)
- [118: Why is a module-level actor risky on a server?](#118-why-is-a-module-level-actor-risky-on-a-server)
- [119: How would you model retry with exponential backoff?](#119-how-would-you-model-retry-with-exponential-backoff)
- [120: How do you stop all background work on logout?](#120-how-do-you-stop-all-background-work-on-logout)
- [121: How do parent machines coordinate two child machines?](#121-how-do-parent-machines-coordinate-two-child-machines)
- [122: How do you report progress from a long background job?](#122-how-do-you-report-progress-from-a-long-background-job)
- [123: When is XState a better choice than useReducer?](#123-when-is-xstate-a-better-choice-than-usereducer)
- [124: How does XState compare to Redux Toolkit?](#124-how-does-xstate-compare-to-redux-toolkit)
- [125: How do you debug an unexpected transition?](#125-how-do-you-debug-an-unexpected-transition)
- [126: How would you design a checkout flow as a machine?](#126-how-would-you-design-a-checkout-flow-as-a-machine)
- [127: How would you design an authentication flow?](#127-how-would-you-design-an-authentication-flow)
- [128: How would you build a wizard with a back button?](#128-how-would-you-build-a-wizard-with-a-back-button)
- [129: How would you build an autocomplete search with cancellation?](#129-how-would-you-build-an-autocomplete-search-with-cancellation)
- [130: How would you model a drag and drop interaction?](#130-how-would-you-model-a-drag-and-drop-interaction)
- [131: How would you model a file upload with progress and cancel?](#131-how-would-you-model-a-file-upload-with-progress-and-cancel)
- [132: How would you model a WebSocket connection with reconnect?](#132-how-would-you-model-a-websocket-connection-with-reconnect)
- [133: How would you manage a stack of modal dialogs?](#133-how-would-you-manage-a-stack-of-modal-dialogs)
- [134: How would you model a turn-based game?](#134-how-would-you-model-a-turn-based-game)
- [135: How would you use feature flags in a machine?](#135-how-would-you-use-feature-flags-in-a-machine)
- [136: How would you model a job queue in Node.js with XState?](#136-how-would-you-model-a-job-queue-in-nodejs-with-xstate)
- [137: How do you model a saga with compensation?](#137-how-do-you-model-a-saga-with-compensation)
- [138: What is the risk of overusing always transitions?](#138-what-is-the-risk-of-overusing-always-transitions)
- [139: How do you prevent an infinite loop between two states?](#139-how-do-you-prevent-an-infinite-loop-between-two-states)
- [140: How do parallel regions share context?](#140-how-do-parallel-regions-share-context)
- [141: How do you handle events while a child is busy?](#141-how-do-you-handle-events-while-a-child-is-busy)
- [142: How would you implement undo and redo?](#142-how-would-you-implement-undo-and-redo)
- [143: How do you keep the bundle small with XState?](#143-how-do-you-keep-the-bundle-small-with-xstate)
- [144: How do you measure machine performance?](#144-how-do-you-measure-machine-performance)
- [145: What changed when moving from XState v4 to v5?](#145-what-changed-when-moving-from-xstate-v4-to-v5)
- [146: How do you keep nested data immutable in context?](#146-how-do-you-keep-nested-data-immutable-in-context)
- [147: Why would you use typed events with setup?](#147-why-would-you-use-typed-events-with-setup)
- [148: How do you choose between invoke and spawnChild?](#148-how-do-you-choose-between-invoke-and-spawnchild)
- [149: What security issues come with sending events from outside?](#149-what-security-issues-come-with-sending-events-from-outside)
- [150: How would you explain XState to a team new to state machines?](#150-how-would-you-explain-xstate-to-a-team-new-to-state-machines)

---

# Easy Questions (1-50)

## 1: What is XState?

XState is a JavaScript and TypeScript library for building state machines and statecharts. You describe the states your logic can be in, the events that move it from one state to another, and the actions that run along the way. It works in the browser and in Node.js, and it is not tied to one framework, although it has bindings for React and other UI libraries.

## 2: What is a finite state machine?

A finite state machine has a fixed set of states, and it is in exactly one of them at any moment. Events cause transitions from one state to another. A traffic light is a common example: green moves to yellow, yellow moves to red, and red moves back to green.

## 3: What is a statechart?

A statechart extends a finite state machine with nested states, parallel regions, history and actions that run when a state is entered or left. David Harel introduced statecharts in 1987. XState implements them, so a complex UI can stay readable as its number of states grows.

## 4: Why would a front end developer use a state machine?

Many UI bugs come from impossible combinations of flags, such as `isLoading` and `isError` both being true, or a submit button staying enabled during a request. A state machine lists the allowed states, so those combinations cannot happen. Wizards, forms, authentication flows and media players are all easier to read and test this way.

## 5: What is a state in XState?

A state is one named situation the machine can be in, such as `idle`, `loading` or `success`. You declare states under the `states` key of a machine config. The active state is available on the snapshot as `snapshot.value`.

## 6: What is an event in XState?

An event is an object with a `type` property, for example `{ type: 'FETCH' }`. Events are the only way to ask a running machine to change state. Extra data can live on the same object, like `{ type: 'SELECT', id: 3 }`.

## 7: What is a transition?

A transition moves the machine from one state to another when a matching event arrives. You declare transitions under the `on` key of a state. Each transition can name a target state and can also list actions and guards.

```js
import { createMachine } from "xstate";

const lightMachine = createMachine({
  id: "light",
  initial: "green",
  states: {
    green: { on: { TIMER: "yellow" } },
    yellow: { on: { TIMER: "red" } },
    red: { on: { TIMER: "green" } },
  },
});
```

## 8: What is the difference between createMachine and setup?

`createMachine` still works in v5, and it takes the whole config in one object. `setup()` comes first and registers named actions, guards, actors and delays, and it also takes a `types` object for context, events and input. You then call `.createMachine()` on the result. New code should use `setup()` because it gives you typed events and named implementations that are easy to swap in tests.

## 9: What does createActor do?

`createActor` takes a machine or other actor logic and returns an actor, which is a running instance of it. The machine is only a description, and the actor holds the live state and context. Create one actor per running instance, and then call `start()` on it.

```js
import { createActor } from "xstate";
import { lightMachine } from "./light.js";

const actor = createActor(lightMachine);
actor.start();
```

## 10: Why do you need to call start on an actor?

Creating an actor does not run it. `start()` enters the initial state, runs its entry actions and starts any invoked children. Events sent before `start()` are not processed as normal transitions, so start the actor first. Call `stop()` when you are done with it.

## 11: How do you send an event to an actor?

Call `actor.send(event)` with an object that has a `type`. The machine looks for a transition in the current state that matches the event, checks its guards, runs its actions and then updates the snapshot. If no state handles the event, the event is ignored.

## 12: What is a snapshot?

A snapshot is a read-only picture of an actor at one moment. It has `value` (the active state), `context` (the data), `status`, `output` and `children`. You get the current one with `actor.getSnapshot()`.

## 13: What is snapshot.value?

It holds the active state. For a flat machine it is a string such as `'green'`. For nested or parallel states it is an object, for example `{ playing: 'paused' }` or `{ form: { name: 'editing' } }`.

## 14: How do you check the current state?

Use `snapshot.matches('green')` for a top-level state, or pass an object for a nested one, such as `snapshot.matches({ playing: 'paused' })`. Prefer `matches` to comparing `snapshot.value` by hand, because `matches` works the same way for flat, nested and parallel states.

## 15: What is context?

Context is extended state: data that lives next to the state name, such as a counter, a list of items or a form value. You set the starting value with the `context` key and change it with `assign` actions. You read it as `snapshot.context`.

## 16: How do you update context?

Use the `assign` action. You can pass it an object whose keys are context properties and whose values are functions that compute the new value. XState creates a new context object, so the old one is never mutated.

```js
import { createMachine, assign } from "xstate";

const counterMachine = createMachine({
  id: "counter",
  context: { count: 0 },
  initial: "active",
  states: {
    active: {
      on: {
        INC: {
          actions: assign({
            count: ({ context }) => context.count + 1,
          }),
        },
      },
    },
  },
});
```

## 17: What is an action?

An action is a piece of work that runs during a transition, such as updating context with `assign`, logging a value, or sending an event to another actor. Actions can be attached to a transition, to entering a state, or to leaving a state. A transition can have several actions, and they run in the order you list them.

## 18: What are entry and exit actions?

`entry` actions run every time the machine enters a state, and `exit` actions run every time it leaves that state. Both accept a single action or an array of actions.

```js
const loadingState = {
  entry: () => console.log("loading started"),
  exit: () => console.log("loading finished"),
  on: { DONE: "idle" },
};
```

## 19: What is a guard?

A guard is a condition that must return `true` before a transition can run. You put it in the `guard` key of a transition. If the guard returns `false`, the transition is skipped and the machine stays in its current state.

## 20: What is the initial state?

The initial state is the child state named by `initial` on a compound state. When the actor starts, it enters that state and runs its entry actions. A compound state without an `initial` key has no state to start in, so give every compound state an `initial`.

## 21: What is a final state?

A final state is declared with `type: 'final'`, and the machine cannot leave it. When the top-level machine reaches a final state, the actor status becomes `'done'`. A final state can also declare an `output`, which the caller can read.

## 22: What is a compound state?

A compound state is a state that contains child states. It is also called a nested or hierarchical state. You enter a compound state through its `initial` child. Transitions defined on the parent apply to every child state, so you do not need to repeat them.

## 23: What is a parallel state?

A state with `type: 'parallel'` runs all of its child regions at the same time. Each region has its own states, and `snapshot.value` has one entry per region. For example, a media player can have a playback region and a volume region that change independently.

## 24: What is an always transition?

An `always` transition fires as soon as the machine enters the state and its guard passes, without waiting for an event. It is useful for routing, such as moving straight to an error state when a value is out of range. Make sure every `always` cycle has a guard that eventually becomes false.

## 25: How do you delay a transition with after?

Use the `after` key with a time in milliseconds. The timer starts when the state is entered, and the machine moves to the target when the time passes. If the machine leaves the state before the timer ends, XState cancels the timer for you.

```js
const waitingState = {
  after: {
    3000: "timedOut",
  },
};
```

## 26: How do you run a promise from a machine?

Use `invoke` on a state, with a `src` that points to promise logic created by `fromPromise`. The promise starts when the state is entered. `onDone` runs when it resolves, and `onError` runs when it rejects. In v5 the resolved value is on `event.output`, and the rejection reason is on `event.error`.

## 27: What does fromPromise do?

`fromPromise` wraps a function that returns a promise into actor logic. The function receives an object with `input`, `signal` and a few other properties. The `signal` is an `AbortSignal` that XState aborts when the invoking state is left, so you can pass it to `fetch`.

## 28: What is an actor?

An actor is anything that holds its own state, receives events and can send events out. State machines are actors, and so are promises wrapped by `fromPromise`, callbacks wrapped by `fromCallback` and transition functions wrapped by `fromTransition`. A parent actor can start child actors and talk to them.

## 29: What is input in XState v5?

Input is data you pass in when you create or invoke an actor. Use it to set starting values, such as an id or a starting count. Inside the machine config, a function-valued `context` receives `{ input }`.

```js
import { createMachine, createActor } from "xstate";

const counterMachine = createMachine({
  context: ({ input }) => ({ count: input.start ?? 0 }),
});

const actor = createActor(counterMachine, { input: { start: 5 } });
actor.start();
```

## 30: What is output in a final state?

Output is the value a final state hands back to whoever started the machine. You declare it on the final state as a function of context, for example `output: ({ context }) => context.result`. A parent reads it from `event.output` in `onDone`, and a top-level caller can read it from `snapshot.output`.

## 31: How do you start a child actor from an action?

Use the `spawnChild` action creator. It starts the child logic, gives it an `id` you choose and passes it `input`. You can read the running child from `snapshot.children` by that id. When you need the child reference in context, use `assign` with the `spawn` helper instead.

## 32: What is sendTo?

`sendTo` is an action that sends an event to another actor. You can pass it an actor reference, an id string or a function that returns one. Use it to message a child, for example `sendTo(({ context }) => context.childRef, { type: 'PING' })`.

## 33: What is sendParent?

`sendParent` is an action that sends an event to the actor that started the current one. It is a shortcut for `sendTo` aimed at the parent. A child machine uses it to report progress or completion without knowing what the parent looks like.

## 34: What does raise do?

`raise` queues an event for the same machine. The machine handles that event right after the current transition finishes, before it processes any new event from outside. Use it when one transition should be followed by another without waiting for an external event.

## 35: What does emit do?

`emit` sends an event out of the actor to listeners. It does not change the machine state and the machine does not handle the event itself. Listeners subscribe with `actor.on`. You should declare emitted event types in `setup` so TypeScript can check them.

## 36: How do you listen to events from an actor?

Call `actor.on('eventType', handler)` to receive events sent with `emit`. Call `actor.subscribe(handler)` to receive a new snapshot every time the state or context changes. Both methods return a subscription, and calling `unsubscribe()` on it removes the listener.

## 37: How do you stop an actor?

Call `actor.stop()`. XState stops the actor's children, cancels pending delayed events and aborts any running invoked work. A stopped actor cannot be started again, so create a new one when you need it.

## 38: When do you use actor.getSnapshot?

`actor.getSnapshot()` returns the current snapshot right away. Use it when you need the value at this moment, such as after a `send` call in a script or in a test. In a UI, prefer a subscription so the view updates on its own.

## 39: What does actor.subscribe do?

It registers an observer that XState calls after every snapshot change. Use it to update a UI, to log transitions or to sync the state with another store. It returns a subscription with an `unsubscribe` method, which you should call when the observer is no longer needed.

## 40: What are the possible values of snapshot.status?

The status is `'active'` while the actor runs, `'done'` after it reaches a top-level final state, and `'error'` when the actor fails. After you call `stop()`, the status is `'stopped'`. Check the status before you send work to an actor that may have finished.

## 41: What is snapshot.can?

`snapshot.can(event)` returns `true` when sending that event would cause a transition from the current state, including checks on guards. Use it to enable or disable a button. It does not run any actions, so calling it has no side effects.

```js
const snapshot = actor.getSnapshot();
const canSubmit = snapshot.can({ type: "SUBMIT" });
```

## 42: What are tags, and how do you check them?

Tags are labels you add to a state with the `tags` key, for example `tags: ['busy']`. `snapshot.hasTag('busy')` returns `true` when any active state has that tag. Tags are handy for grouping states such as "all states where the user must wait" without listing each one.

## 43: What is meta on a state?

`meta` is an object you attach to a state for documentation or for the UI, such as a page title or a description. You read it with `snapshot.getMeta()`, and it returns an object keyed by the active state's path. XState does not use `meta` to decide transitions.

## 44: What is a machine provided with setup?

`setup()` returns an object with a `createMachine` method. The machine you create from it has the types, actions, guards, actors and delays you passed to `setup`. Anything you use by name in the config, such as `'logCount'`, has to be declared in that `setup` call first.

## 45: What is the difference between a machine and an actor?

A machine is the definition, made of states, transitions and actions. An actor is a running instance of that definition, with its own state and context. One machine can back many actors, and each actor keeps its own snapshot.

## 46: Can you reuse one machine in several places?

Yes. A machine is plain data plus functions, so you can create many actors from it. Each actor has separate context and state. This works well for a list of items where each item has its own timer or form.

## 47: How do you test a machine?

Create an actor from the machine, start it, send the events and check the snapshot with `matches` or `context`. Transitions and assigns are plain functions, so you can test them without rendering any UI. Replace invoked services with fakes to keep the tests fast and deterministic.

## 48: What does machine.provide do?

`machine.provide()` returns a new machine with some implementations replaced, such as actions, guards, delays or actors. The original machine does not change. It is the usual way to swap a real API call for a fake one in tests.

## 49: What are delays in setup?

The `delays` option in `setup` is a map of named delay values that you can use in `after`. A delay can also be a function of context, which lets you compute the wait time at the moment the state is entered. Keeping timings in one place makes them easy to override in tests.

## 50: What is the XState inspector?

The inspector is a development tool that shows the actors in a running app, the events they receive and how their snapshots change over time. You connect it by passing an `inspect` option to `createActor`, using the helper from the `@statelyai/inspect` package. Use it while debugging, and leave it out of production builds.

# Moderate Questions (51-100)

## 51: How do you use XState in a React component?

Use the `useActor` hook from `@xstate/react` and pass it the machine. It starts the actor when the component mounts, stops it on unmount and returns the current snapshot, the send function and the actor reference.

```jsx
import { useActor } from "@xstate/react";
import { lightMachine } from "./light.js";

export function Light() {
  const [snapshot, send] = useActor(lightMachine);

  return (
    <button onClick={() => send({ type: "TIMER" })}>{snapshot.value}</button>
  );
}
```

## 52: What does useSelector do?

`useSelector` reads a value from an existing actor and re-renders the component only when the selected value changes. Pass it the actor reference, a selector function and an optional comparison function. It keeps large contexts from causing re-renders on every event.

## 53: What is the difference between useActor and useActorRef?

`useActor` gives you the snapshot, so the component re-renders on every change. `useActorRef` gives you the actor reference only, and the component does not re-render when the state changes. Pair `useActorRef` with `useSelector` when several parts of the UI need different slices of the same actor.

## 54: How do you pass input to a machine in React?

Give `useActor` an options object with an `input` key. The input is used when the actor is created, so the machine can read it in its function-valued context. A common case is passing a record id from a route parameter.

```jsx
const [snapshot, send] = useActor(userMachine, {
  input: { userId },
});
```

## 55: How do you share one actor across components?

Create the actor once, for example in a provider component, and pass its reference down with React context or props. Components then read it with `useSelector(actorRef, selector)` and send events with `actorRef.send`. Start the actor in the provider's effect and stop it in the cleanup.

## 56: Why should you not call createActor directly in a component body?

Each render would create a new actor, and the old ones would keep running unless something stops them. `useActor` and `useActorRef` handle the start and stop for you. If you do call `createActor` yourself, put it in an effect and stop the actor in that effect's cleanup.

## 57: How do you load data with fromPromise in a React app?

Define a machine with a `loading` state that invokes a `fromPromise` actor. Put the request in `setup` under `actors`, so you can replace it in tests. Move to `success` on `onDone` and to `failure` on `onError`.

```js
import { setup, assign } from "xstate";

const userMachine = setup({
  actors: {
    fetchUser: fromPromise(async ({ input, signal }) => {
      const res = await fetch(`/api/users/${input.id}`, { signal });
      if (!res.ok) throw new Error("Request failed");
      return res.json();
    }),
  },
}).createMachine({
  context: ({ input }) => ({ id: input.id, user: null, error: null }),
  initial: "loading",
  states: {
    loading: {
      invoke: {
        src: "fetchUser",
        input: ({ context }) => ({ id: context.id }),
        onDone: {
          target: "success",
          actions: assign({ user: ({ event }) => event.output }),
        },
        onError: {
          target: "failure",
          actions: assign({ error: ({ event }) => event.error }),
        },
      },
    },
    success: {},
    failure: {},
  },
});
```

Remember to import `fromPromise` from `xstate` next to `setup` and `assign`.

## 58: How do you cancel a fetch when the user leaves the loading state?

Pass the `signal` from `fromPromise` into `fetch`. XState aborts the signal when the invoking state exits, which cancels the request. The `signal` is the only thing you need to add, because XState handles the rest of the cleanup.

## 59: How do you retry a failed request?

Add a `retries` count to context and send the machine back to `loading` from the `failure` state while the count is below the limit. Use a guard to check the count before the transition runs. If the guard fails, the machine stays in `failure`.

```js
failure: {
  always: {
    guard: ({ context }) => context.attempts < 3,
    target: 'loading',
    actions: assign({ attempts: ({ context }) => context.attempts + 1 })
  }
}
```

This `always` transition runs right after entering `failure`, so the retry happens on its own. Check that `attempts` starts at zero in the context.

## 60: How do you debounce input with XState?

Enter a `waiting` state on each keystroke and use an `after` delay to move to `searching` when the user pauses. Each keystroke must restart the timer, so the keystroke transition sets `reenter: true`. A transition that stays in the same state without `reenter` does not restart its `after` timer.

## 61: What does reenter do?

`reenter: true` tells XState to exit and enter the source state again when a transition runs. Without it, a transition with no target does nothing to the state itself. Use `reenter` when you need entry actions or `after` timers to start over.

## 62: How do you pass parameters to a guard?

Declare the guard in `setup` as a function that receives `(args, params)`. In the transition, give the guard as an object with a `type` and `params`. This lets one guard check different limits in different places.

```js
setup({
  guards: {
    isAtLeast: ({ context }, params) => context.count >= params.min,
  },
}).createMachine({
  // ...
  on: {
    SUBMIT: {
      guard: { type: "isAtLeast", params: { min: 3 } },
      target: "submitted",
    },
  },
});
```

## 63: What does enqueueActions do?

`enqueueActions` lets one action decide, at run time, which other actions to run. You get an `enqueue` function and can call it inside an `if` or a loop. Use it when a single transition needs conditional logic that would be awkward with a list of separate actions.

## 64: How do you run a timer that sends events on an interval?

Use `fromCallback` to write actor logic that starts an interval and calls `sendBack` on each tick. Return a cleanup function, and XState calls it when the actor stops. This is the right tool for anything that is not a promise, such as a timer or an event listener.

```js
import { fromCallback } from "xstate";

const tickerLogic = fromCallback(({ sendBack }) => {
  const id = setInterval(() => sendBack({ type: "TICK" }), 1000);
  return () => clearInterval(id);
});
```

## 65: How do you listen for DOM events inside a machine?

Wrap an `addEventListener` call in `fromCallback`. Send an event with `sendBack` when the DOM event fires, and remove the listener in the cleanup function. This keeps the listener tied to the actor's lifetime, so you do not leak it when the state changes.

## 66: How do you save and restore a machine's state?

Call `actor.getPersistedSnapshot()` to get a plain object, store it in `localStorage` or a database after `JSON.stringify`, and later pass it back with `createActor(machine, { snapshot })`. Context must be serializable for this to work, so avoid storing functions or class instances in it.

## 67: What happens to a pending promise when you restore a snapshot?

The invoked promise does not resume, because promises cannot be saved. When XState restores a snapshot that is in a state with an `invoke`, it starts that invoked actor again from the beginning. Make the invoked work safe to repeat, such as an idempotent read or a write with an id.

## 68: How do you validate a value on entry to a state?

Use an `always` transition with a guard that checks the value and a target that goes to an error state when the check fails. Put it on the state that receives the value. This runs as soon as the state is entered, so no extra event is needed.

## 69: What does onDone do on compound and parallel states?

On a compound state, `onDone` runs when the machine reaches one of the final children of that state. On a parallel state, it runs only after every region has reached its final state. Use it to move on once a multi-step group of states has finished.

## 70: How do you handle an error from an invoked actor?

Add an `onError` key to the `invoke` config. The transition runs with the error on `event.error`, so you can store it in context and move to an error state. Without `onError`, a failed actor sends the error to its parent actor, which may stop the whole machine.

## 71: What happens to a timeout when the state changes early?

XState cancels an `after` timer when the machine leaves the state that owns it. Because of that, you can put a timeout on a `loading` state and be sure it does not fire after a success. You do not need to clear timers manually.

## 72: How do you type events in TypeScript?

Pass a union of event types to the `types.events` option in `setup`. TypeScript then checks every `send` call and every `on` key against that union. You can also type `context`, `input` and `output` the same way.

```ts
const toggleMachine = setup({
  types: {
    context: {} as { count: number },
    events: {} as { type: "INC" } | { type: "RESET" },
  },
}).createMachine({
  context: { count: 0 },
  on: {
    INC: { actions: assign({ count: ({ context }) => context.count + 1 }) },
    RESET: { actions: assign({ count: () => 0 }) },
  },
});
```

## 73: How do you name actions in setup?

Put named functions in the `actions` option of `setup`, then refer to them by name in the config. A named action appears under its name in the inspector and in logs, and you can swap it for a different function in tests with `provide`.

## 74: What are common mistakes with assign?

The most common mistake is writing to context directly, such as `context.count++`, which XState does not track. Another is using the value of context from before the event when you need the latest one, so compute the new value from the function arguments. Use `assign` for every context change.

## 75: How do you compose machines?

Invoke a child machine by setting `src` to the machine itself, pass its data with `input`, and handle its result with `onDone`. The child runs as its own actor, so its context is separate from the parent's. This keeps each machine small and reusable.

## 76: How do you model a multi-step form?

Give each step its own state, such as `personal`, `address` and `review`, and use `NEXT` and `BACK` events to move between them. Put the form values in context and update them with `assign`. Guards on `NEXT` stop the user from moving on while a step is invalid.

## 77: How do you build a countdown timer?

Store the remaining seconds in context and use a `fromCallback` actor that sends a `TICK` event every second. A guard on `TICK` moves to `finished` when the count reaches zero. This keeps the timer logic in one place instead of a `setInterval` in a component.

## 78: What is a history state?

A history state lets a compound state remember the child it was in when it was last left, and return there when it is entered again. Declare a child with `type: 'history'` and `history: 'shallow'` or `history: 'deep'`. Shallow history remembers only the direct child, and deep history remembers the full nested path.

## 79: How do you connect a router to a machine?

Send an event from the router's listener, such as `ROUTE_CHANGED` with the new path. The machine can then decide whether the route is allowed, and it can start or stop work for each page. Keep the router as the source of truth for the URL and let the machine handle the flow, not the rendering.

## 80: How do you create a store with @xstate/store?

Call `createStore` with one object that has `context` and `on`. Each handler in `on` receives the current context and the event, and returns the new context. This is a small event-driven store for shared state, without states or invoked actors.

```js
import { createStore } from "@xstate/store";

const store = createStore({
  context: { count: 0 },
  on: {
    inc: (context, event) => ({ count: context.count + event.by }),
  },
});
```

## 81: How do you send an event to a store?

Call `store.send` with an object that has a `type` and any payload. The matching handler in `on` runs and the store notifies its subscribers. You read the latest values with `store.getSnapshot().context`.

```js
store.send({ type: "inc", by: 1 });
console.log(store.getSnapshot().context.count); // 1
```

## 82: When should you use @xstate/store instead of a full machine?

Use the store when the state is just data with a few update rules, such as a cart or a set of filters. Use a full machine when you need named states, guards, delays or invoked async work. The store is smaller, but it cannot tell you which step the user is on.

## 83: How do you read a store from React?

The `@xstate/store-react` package has hooks that subscribe a component to a store. Pass the store and a selector to `useSelector`, and the component re-renders only when the selected value changes. Keep selectors small so the component does not update on unrelated changes.

## 84: Where should you put side effects that depend on the store?

Keep handlers in `on` pure: they should compute new context from the old context and the event. Run network calls and timers in a component effect or in a machine that invokes them. Mixing async work into store handlers makes state changes hard to follow.

## 85: Why should actions not call async functions directly?

An action runs synchronously and XState does not wait for a promise it starts. If you start a request in an action, the machine moves on without the result, and the error or response has no state to land in. Use `invoke` with `fromPromise` so the state waits for the result and handles errors.

## 86: How do you pass data to a child actor when it starts?

Give `spawnChild` or the `invoke` config an `input` value. The child reads it through its function-valued context or its `input` argument. Passing input at creation is better than sending a `SET_DATA` event right after start, because the child has its data before its first state runs.

## 87: How do you use an actor's done status in a parent?

Check `snapshot.status === 'done'` on a child you hold a reference to. You can also listen for its completion through `onDone` in the parent's invoke config. Use the parent's `onDone` when the parent should react, and the status check when you only need to read the result later.

## 88: How do you avoid race conditions in async loads?

Keep the request inside an `invoke` on a `loading` state. If the user triggers a new load while one is running, move to a state that does not invoke the old request, or use a `RELOAD` transition from `loading` back to itself with `reenter: true`. Leaving the state stops the old promise, so its result cannot overwrite the new one.

## 89: How do you throttle an event with XState?

Store the time of the last accepted event in context, and add a guard on the transition that checks whether enough time has passed. This is simple and easy to test. For a more complex rate limit, use a delayed transition in a separate state.

## 90: How do you add a timeout to an async request?

Put an `after` entry on the `loading` state that moves to `timedOut` after a few seconds. The invoked promise and the timer both run in that state, so whichever finishes first decides the next state. When the request succeeds first, XState stops the timer.

## 91: How do you pass event data into an invoked actor?

Use a function for `input` in the invoke config. It receives the current `context` and `event`, so you can read a value from the event that started the state. For example, `input: ({ event }) => ({ userId: event.userId })`.

## 92: How do two actors share data?

They do not share context. The usual way is for one actor to send the data as an event to the other, with `sendTo` or `sendParent`. A shared object outside both machines also works, but then you lose the clear ownership that actors give you.

## 93: How do you write a unit test for a machine with Vitest?

Create the actor, call `start()`, send an event and check the state with `matches` or `getSnapshot().context`. Fake any invoked services with `provide`, and use `vi.useFakeTimers()` when your machine has `after` delays. Keep each test to one transition or one flow.

```js
import { describe, it, expect } from "vitest";
import { createActor } from "xstate";
import { lightMachine } from "./light.js";

describe("light", () => {
  it("moves from green to yellow", () => {
    const actor = createActor(lightMachine).start();
    actor.send({ type: "TIMER" });
    expect(actor.getSnapshot().matches("yellow")).toBe(true);
  });
});
```

## 94: Why should machines be defined outside React components?

A machine is a description, and building it on every render creates new function objects and extra work. Defining it at module level keeps the reference stable, so `useActor` does not treat it as a new machine each time. Put any values that change per component into `input` instead.

## 95: How do you handle keyboard shortcuts with a machine?

Attach a `keydown` listener in a `fromCallback` actor, or call `send` from a React `onKeyDown` handler. Map each key to an event type, such as `ESCAPE` for closing a dialog. Keep the mapping in the machine's `on` keys, so the same keys can behave differently in each state.

## 96: How do you add a new field to a form machine?

Add the field to the `context` default and to the form's event type, then add an `on` handler that uses `assign` to update that key. Keep the field's validation in a guard or in an `always` transition. Existing states do not need to change if the field belongs to the same step.

## 97: How do you reset a machine to its starting state?

Either stop the actor and create a new one, or add a `RESET` transition to the top-level `on` that targets the initial state with `reenter: true`. The reset transition should also restore the starting context with `assign`. Stopping and creating a new actor is simpler when the machine has invoked children.

## 98: What is a wildcard transition?

The `'*'` key in an `on` block matches any event that the state does not handle more specifically. It is useful for logging or for a catch-all error. Because it matches everything, put it after the specific handlers, and only use it when you really want that behavior.

## 99: How do you reduce the number of states in a big machine?

Move values that change without changing the flow, such as a page number or a list of errors, into context. Use parallel states for independent flags like `network` and `sync`, instead of multiplying them into one long list of states. Compound states let you share one transition across many child states.

## 100: How do you keep a machine readable as it grows?

Give every state a clear name, and use `setup` to name actions, guards and actors. Split large flows into child machines that you invoke, and keep each state's `on` block short. Add a diagram from the Stately tools or the inspector, because the picture is often the fastest way to spot a missing transition.

# Advanced Questions (101-150)

## 101: How does XState process one event internally?

XState handles one event at a time per actor. It finds the matching transitions, evaluates guards, runs exit actions, transition actions and entry actions in a fixed order, and then looks for eventless `always` transitions to take. Events sent during this work go into a queue and are handled afterward. The result is one new snapshot per processed event.

## 102: What is the actor system?

Actors that belong to one tree share an actor system, and the system keeps track of them by id. This is how an actor can look up another actor by its id, rather than by a reference passed around in code. You can set a `systemId` on an actor when you create it, which gives other code a stable name to look up.

## 103: When are child actors stopped?

A child started by `invoke` lives as long as its state stays active. When the parent leaves that state, XState stops the child and its pending work. A child started with `spawnChild` lives until the parent stops it with `stopChild` or until the parent itself stops.

## 104: How do parent and child actors communicate safely?

The parent sends events to the child with `sendTo`, and the child reports back with `sendParent`. Neither side reads the other's context directly, which keeps each actor's state under its own control. Events are delivered asynchronously through the queue, so do not assume that a reply arrives in the same call stack.

## 105: What does immutable snapshot mean for performance?

Each processed event produces a new snapshot, but unchanged parts are shared rather than copied. The cost mainly depends on the size of the context you rebuild in `assign`. Keep large data out of context when it does not affect the flow, for example by storing a cache in a module outside the machine.

## 106: How do you avoid unnecessary React renders with useSelector?

Select only the value the component displays, for example `snap => snap.context.count`, not the whole snapshot. If the selector returns a new object each time, pass a comparison function such as shallow equality. Selecting primitives keeps the comparison simple and the renders few.

## 107: How do persisted snapshots handle child actors?

The persisted snapshot includes the state of each active child that has persistable logic, such as a machine. Promises and callbacks cannot be stored, so a child built from `fromPromise` or `fromCallback` is started again when the snapshot is restored. Plan for that by keeping important results in the parent's context.

## 108: How do you version persisted snapshots?

Save a version number next to the persisted snapshot, for example `{ version: 2, snapshot }`. When the machine changes its states or context shape, write a migration that turns the old snapshot into the new shape before calling `createActor` with it. Without this, a user with a saved session can crash the app after a deploy.

## 109: How do you model optimistic updates?

Add the pending change to context when the user acts, and send the request from an `invoke`. On success, remove the pending item and keep the result. On error, restore the previous value from context and show the error state. Keeping the previous value in context makes the rollback a simple `assign`.

## 110: How would you model offline sync with states?

Use a parallel state with one region for the network status, such as `online` and `offline`, and one region for the sync queue, such as `idle`, `syncing` and `failed`. Events from the queue are held in context while offline. When the network region enters `online`, an `always` or a delayed transition in the sync region starts the work.

## 111: What are the trade-offs of one big machine versus many small actors?

One big machine keeps all transitions in one place, which is easy to reason about, but it becomes hard to read and test as it grows. Many small actors keep each part simple and reusable, but the flow spreads across several places. A common middle ground is a parent machine that invokes child machines for the parts with their own lifecycle.

## 112: How do you keep machines pure and testable?

Pass dependencies such as API clients, clocks or storage through `input` or through `setup` implementations. Do not import a global fetch wrapper directly inside an action, because tests then have to mock a module. With `provide`, the same machine runs with real and fake dependencies.

## 113: What is fromTransition?

`fromTransition` turns a reducer function into actor logic. You pass it the function and an initial state, and the function receives the current state and an event and returns the next state. It is the right choice when you want reducer style logic with the actor interface, such as sending and subscribing.

## 114: Show a reducer-style actor with fromTransition.

Here is a small counter built from a reducer function. The actor has `send`, `getSnapshot` and `subscribe`, just like a machine.

```js
import { createActor, fromTransition } from "xstate";

const counterLogic = fromTransition(
  (state, event) => {
    switch (event.type) {
      case "INC":
        return { count: state.count + 1 };
      case "RESET":
        return { count: 0 };
      default:
        return state;
    }
  },
  { count: 0 },
);

const counter = createActor(counterLogic);
counter.start();
counter.send({ type: "INC" });
```

## 115: How do you test timers with after?

Use fake timers from your test runner, such as `vi.useFakeTimers()` in Vitest. Start the actor, then call `vi.advanceTimersByTime(3000)` to move past the delay. This keeps the test fast and avoids flaky real waits. Remember to restore the real timers after the test.

## 116: How do you avoid leaks with actors in React?

Use `useActor` or `useActorRef` instead of creating actors by hand, because they stop the actor on unmount. When you create an actor yourself, stop it in the effect's cleanup and unsubscribe from any listeners you added. Strict Mode runs effects twice in development, so check that your cleanup handles a second start.

## 117: How does XState work with server rendering?

Create actors per request on the server, and never keep a module-level actor that stores data from one user. Pass each request's data through `input`. On the client, you can restore the snapshot that the server sent with `createActor(machine, { snapshot })`, so the first render matches.

## 118: Why is a module-level actor risky on a server?

A shared actor keeps one context across all requests, so one user could see another user's data. Concurrent requests also send events to the same actor, which makes the order of results unpredictable. A new actor per request removes both problems.

## 119: How would you model retry with exponential backoff?

Store the attempt count in context and use a `delays` function in `setup` that returns a longer wait for each attempt, such as `1000 * 2 ** context.attempts`. Use that name in the `after` key of a `retrying` state. Cap the attempts with a guard so the retry cannot run forever.

```js
const retryMachine = setup({
  delays: {
    backoff: ({ context }) => 1000 * 2 ** context.attempts,
  },
}).createMachine({
  // states use after: { backoff: 'loading' } in the retrying state
});
```

## 120: How do you stop all background work on logout?

Move the machine from its signed-in region to a `signedOut` state. Any `invoke` or `after` on the states you leave is stopped automatically. Keep background work inside those states, not in separate actors that nothing owns, so logout cleans them all up.

## 121: How do parent machines coordinate two child machines?

The parent invokes both children and routes events between them with `sendTo`. For example, when a `cart` child reports that checkout is ready, the parent sends a `START_PAYMENT` event to the `payment` child. The children do not know about each other, which keeps them reusable.

## 122: How do you report progress from a long background job?

Use `fromCallback` or `fromPromise` with `emit`. Emit a `PROGRESS` event with the percent done, and listen for it on the parent with `actor.on` or with a `subscribe` handler. Keep the final result as the actor's output, so the parent can read it on `onDone`.

## 123: When is XState a better choice than useReducer?

`useReducer` is enough for simple state updates inside one component. XState helps when the flow has named states, guards, delayed transitions, invoked async work or child actors. It also helps when you want to inspect the flow or share it across components. For a small form, a reducer is usually simpler.

## 124: How does XState compare to Redux Toolkit?

Redux Toolkit manages data with reducers and actions, and it does not require you to name every state. XState makes the allowed states explicit, so transitions that are not in the machine simply do not happen. Redux is a good fit for a shared data store, and XState is a good fit for flows where the order of steps matters.

## 125: How do you debug an unexpected transition?

Connect the inspector to see each event and the resulting state. Log snapshots with `subscribe`, and use `snapshot.can` to check whether an event is allowed right now. Named actions and guards also help, because the inspector and logs show the names instead of anonymous functions.

## 126: How would you design a checkout flow as a machine?

Model the main path as states: `cart`, `shipping`, `payment`, `review` and `confirmed`. Each step has guards that check the data needed to move on, and the payment step invokes a `fromPromise` actor that calls the payment API. Errors from payment go to a `paymentFailed` state so the user can retry without losing the cart. Keep the cart items and address in context.

## 127: How would you design an authentication flow?

Use states for `signedOut`, `signingIn`, `signedIn` and `refreshing`. Sign-in invokes a promise, and a successful result moves to `signedIn` with the token saved in context. A delayed transition in `signedIn` starts `refreshing` before the token expires. A logout event from any signed-in state returns to `signedOut` and stops the refresh timer.

## 128: How would you build a wizard with a back button?

Use a list of steps in context, with the current step as a state name. Going back should return to the previous step with its values kept, so store every step's data in context and not inside component state. For a flow that the user can leave and return to, use a history state so the last visited child comes back.

## 129: How would you build an autocomplete search with cancellation?

Use a `typing` state with a debounce, then an `invoke` on a `searching` state that calls the search API with the `signal` from `fromPromise`. A new keystroke leaves `searching`, which aborts the old request, so older responses cannot overwrite newer ones. Keep the last results in context so the list does not flash while the next request runs.

## 130: How would you model a drag and drop interaction?

Use states for `idle`, `dragging` and `dropped`. The `pointerdown` event moves to `dragging`, and the `dragging` state holds the start position in context. A `fromCallback` actor listens for `pointermove` and `pointerup` on the window and cleans them up on exit. Keeping the listeners in an actor prevents them from firing after the drag ends.

## 131: How would you model a file upload with progress and cancel?

Use a `fromCallback` actor for the upload, because progress events come as a stream and not as a single result. Emit a progress event on each update, and add a `CANCEL` transition on the `uploading` state that aborts the request through the cleanup function. Store the progress percentage in context so the UI can show it.

## 132: How would you model a WebSocket connection with reconnect?

Use states for `connecting`, `open`, `closed` and `waitingToRetry`. The socket itself lives in a `fromCallback` actor that sends `MESSAGE`, `OPEN` and `CLOSE` events to the machine. A delayed transition in `waitingToRetry` uses a backoff delay, and a guard caps the number of attempts. Close the socket in the actor's cleanup when the machine leaves `open`.

## 133: How would you manage a stack of modal dialogs?

Keep the stack as an array in context, and use `assign` to push and pop modal ids. Each modal can be a child actor, started with `spawnChild` when it opens and stopped when it closes, so its state is cleaned up. The UI reads the top of the stack with `useSelector` to decide what to render.

## 134: How would you model a turn-based game?

Use states for `waitingForPlayer`, `resolvingTurn` and `gameOver`, with the board in context. Each player move is an event with the move data, and a guard checks that it is legal and that the player whose turn it is sent it. Keep the rules in pure functions called from actions, so the game can run in tests and on a server.

## 135: How would you use feature flags in a machine?

Pass the flags through `input` when you create the actor, and check them in guards. A guard such as `isEnabled('newPayment')` returns the right transition for each user. Because the flags come in as input, the same machine works for every user, and you do not have to create separate machines per flag.

## 136: How would you model a job queue in Node.js with XState?

Create one actor per job and use states for `queued`, `running`, `succeeded` and `failed`. A worker invokes a `fromPromise` actor that does the job, and `onError` decides whether to retry or move the job to `failed`. Persist the snapshot after each state change so the job can resume after a restart.

## 137: How do you model a saga with compensation?

Each step is a state that invokes an action, and its `onError` target runs the undo for the steps that already finished. Order the undo steps in context, starting from the last finished step. Keep compensation in the error paths so that every failure has a clear way back.

## 138: What is the risk of overusing always transitions?

An `always` transition that keeps passing its guard can loop forever. For example, a state that always moves to itself with a guard that never changes will keep running. Use guards that eventually fail, and keep the number of eventless steps small so the flow is easy to follow.

## 139: How do you prevent an infinite loop between two states?

Make sure that at least one transition in the cycle changes the context or uses a guard that eventually becomes false. For a retry loop, add an attempt counter and check it in a guard. A test that starts the machine and checks that it reaches a stable state will catch these loops early.

## 140: How do parallel regions share context?

All regions in a parallel state write to the same context, and each `assign` runs against the latest context. Regions can overwrite each other's keys, so give each region its own key, such as `network` and `sync`, to keep the writes separate. Think of the context as shared storage that each region owns part of.

## 141: How do you handle events while a child is busy?

The parent can keep the event in context and send it to the child when the child is ready, or it can ignore it when the state does not allow it. A common approach is to define the event in the parent's `on` block with a guard that checks the child's state through `getSnapshot`. Choose one policy and document it, because hidden queues make bugs hard to find.

## 142: How would you implement undo and redo?

Store past snapshots or past context values in arrays in context, and use `assign` to move the current value between the arrays on `UNDO` and `REDO`. For a large document, store only the changes, not full copies. Persisted snapshots make the history survive a reload.

## 143: How do you keep the bundle small with XState?

Import only the functions you use from `xstate`, such as `setup`, `createActor` and `fromPromise`. The library is built for tree shaking, so unused creators are removed by the bundler. Avoid importing the inspector in production code, and keep the inspector in a development-only module.

## 144: How do you measure machine performance?

Measure the time from `send` to the next snapshot in a benchmark, and count how many snapshots your subscriber receives. Most slow screens come from large context objects or from re-renders, not from transition work. In React, use the profiler to see which components re-render, and check that each `useSelector` call picks a small value.

## 145: What changed when moving from XState v4 to v5?

The main changes are `interpret` renamed to `createActor`, services renamed to actors, and `machine.withConfig` replaced by `machine.provide`. Context can now be a function that receives `input`, and typed setup replaces much of the old typegen step. The migration guide on the Stately site lists each change.

## 146: How do you keep nested data immutable in context?

Use `assign` with a function that returns a new object with the nested change, such as `{ ...context.user, name: event.name }`. Do not change `context.user.name` directly, because the old snapshot and the new one would share the same object. For deep structures, consider a small helper that copies only the changed path.

## 147: Why would you use typed events with setup?

Typed events catch misspelled event names and missing payload fields when you write `send` calls. They also show the allowed events in editor autocomplete, which helps teams work on the same machine. Without types, a typo in an event type fails silently and the machine just ignores the event.

## 148: How do you choose between invoke and spawnChild?

Use `invoke` for work that belongs to one state, because the child is stopped when that state exits. Use `spawnChild` when the child should live across several states or should be started from an action. The lifetime rule decides the choice, not the kind of work.

## 149: What security issues come with sending events from outside?

Events from a URL, a message or a third-party script can contain any data, so the machine should not trust them. Validate the payload in a guard or before the event is sent, and reject unknown event types. Also avoid putting secrets in context when the snapshot is persisted to local storage.

## 150: How would you explain XState to a team new to state machines?

Start with a small traffic light or a loading button, and show how a state name replaces a set of boolean flags. Then add context for data, guards for rules and `invoke` for async work. Show the diagram from the inspector, because seeing the states and arrows makes the model clear faster than reading the code.
