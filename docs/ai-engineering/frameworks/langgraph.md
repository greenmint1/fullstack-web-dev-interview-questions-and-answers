# LangGraph Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about LangGraph, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target LangGraph.js 1.x, the `@langchain/langgraph` package (version 1.7.x at the time of writing). Python is mentioned only where it behaves differently.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is LangGraph?](#1-what-is-langgraph)
- [2: What problem does LangGraph solve that a plain chain does not?](#2-what-problem-does-langgraph-solve-that-a-plain-chain-does-not)
- [3: Which languages does LangGraph support?](#3-which-languages-does-langgraph-support)
- [4: How do you install LangGraph.js?](#4-how-do-you-install-langgraphjs)
- [5: What are the three core building blocks of a LangGraph graph?](#5-what-are-the-three-core-building-blocks-of-a-langgraph-graph)
- [6: What is state in LangGraph?](#6-what-is-state-in-langgraph)
- [7: What is a node?](#7-what-is-a-node)
- [8: What is an edge?](#8-what-is-an-edge)
- [9: What are START and END?](#9-what-are-start-and-end)
- [10: What is StateGraph?](#10-what-is-stategraph)
- [11: How do you declare the shape of the state?](#11-how-do-you-declare-the-shape-of-the-state)
- [12: What is a reducer?](#12-what-is-a-reducer)
- [13: What happens when a field has no reducer?](#13-what-happens-when-a-field-has-no-reducer)
- [14: What is MessagesAnnotation?](#14-what-is-messagesannotation)
- [15: How do you add nodes and edges to a graph?](#15-how-do-you-add-nodes-and-edges-to-a-graph)
- [16: How do you compile a graph?](#16-how-do-you-compile-a-graph)
- [17: How do you run a compiled graph?](#17-how-do-you-run-a-compiled-graph)
- [18: What does a node function return?](#18-what-does-a-node-function-return)
- [19: What is a conditional edge?](#19-what-is-a-conditional-edge)
- [20: How does addConditionalEdges map return values to nodes?](#20-how-does-addconditionaledges-map-return-values-to-nodes)
- [21: Can a LangGraph graph contain cycles?](#21-can-a-langgraph-graph-contain-cycles)
- [22: What is the recursion limit?](#22-what-is-the-recursion-limit)
- [23: What is a checkpointer?](#23-what-is-a-checkpointer)
- [24: What is a thread?](#24-what-is-a-thread)
- [25: What is the difference between invoke and stream?](#25-what-is-the-difference-between-invoke-and-stream)
- [26: What are the stream modes in LangGraph?](#26-what-are-the-stream-modes-in-langgraph)
- [27: What is a prebuilt agent in LangGraph?](#27-what-is-a-prebuilt-agent-in-langgraph)
- [28: What is ToolNode?](#28-what-is-toolnode)
- [29: What is the difference between LangGraph and LangChain?](#29-what-is-the-difference-between-langgraph-and-langchain)
- [30: Does a LangGraph node have to call an LLM?](#30-does-a-langgraph-node-have-to-call-an-llm)
- [31: What is a message in LangGraph state?](#31-what-is-a-message-in-langgraph-state)
- [32: How do you pass an initial message to a graph?](#32-how-do-you-pass-an-initial-message-to-a-graph)
- [33: How do you draw a graph?](#33-how-do-you-draw-a-graph)
- [34: What is LangGraph Studio?](#34-what-is-langgraph-studio)
- [35: How do you trace LangGraph runs?](#35-how-do-you-trace-langgraph-runs)
- [36: What is the difference between a normal node and a node that calls another graph?](#36-what-is-the-difference-between-a-normal-node-and-a-node-that-calls-another-graph)
- [37: Can nodes be async?](#37-can-nodes-be-async)
- [38: What does a node receive as its second argument?](#38-what-does-a-node-receive-as-its-second-argument)
- [39: How do you pass a value that is not part of the state?](#39-how-do-you-pass-a-value-that-is-not-part-of-the-state)
- [40: What does invoke return?](#40-what-does-invoke-return)
- [41: How do you type the state in TypeScript?](#41-how-do-you-type-the-state-in-typescript)
- [42: Why use a state schema instead of a plain object?](#42-why-use-a-state-schema-instead-of-a-plain-object)
- [43: What is a linear graph?](#43-what-is-a-linear-graph)
- [44: Can one node have more than one outgoing edge?](#44-can-one-node-have-more-than-one-outgoing-edge)
- [45: What happens if a node name is misspelled in an edge?](#45-what-happens-if-a-node-name-is-misspelled-in-an-edge)
- [46: What is an entry point?](#46-what-is-an-entry-point)
- [47: Can you run the same graph in parallel for many inputs?](#47-can-you-run-the-same-graph-in-parallel-for-many-inputs)
- [48: What is a human-in-the-loop step?](#48-what-is-a-human-in-the-loop-step)
- [49: Does LangGraph run on the server only?](#49-does-langgraph-run-on-the-server-only)
- [50: What is LangGraph Platform?](#50-what-is-langgraph-platform)

### Moderate Questions (51-100)

- [51: What is the Send API?](#51-what-is-the-send-api)
- [52: How do you build a map-reduce workflow in LangGraph?](#52-how-do-you-build-a-map-reduce-workflow-in-langgraph)
- [53: How do parallel nodes write to the same key?](#53-how-do-parallel-nodes-write-to-the-same-key)
- [54: What is a Command?](#54-what-is-a-command)
- [55: What is interrupt?](#55-what-is-interrupt)
- [56: How do you resume a paused graph?](#56-how-do-you-resume-a-paused-graph)
- [57: Why does a node re-run after an interrupt?](#57-why-does-a-node-re-run-after-an-interrupt)
- [58: What happens if you call interrupt without a checkpointer?](#58-what-happens-if-you-call-interrupt-without-a-checkpointer)
- [59: How do you add a breakpoint without writing an interrupt call?](#59-how-do-you-add-a-breakpoint-without-writing-an-interrupt-call)
- [60: What is the difference between interrupt and interruptBefore?](#60-what-is-the-difference-between-interrupt-and-interruptbefore)
- [61: How do you use a Postgres checkpointer?](#61-how-do-you-use-a-postgres-checkpointer)
- [62: Which checkpointers exist for JavaScript?](#62-which-checkpointers-exist-for-javascript)
- [63: How do you read the current state of a thread?](#63-how-do-you-read-the-current-state-of-a-thread)
- [64: How do you see the history of a thread?](#64-how-do-you-see-the-history-of-a-thread)
- [65: What is updateState used for?](#65-what-is-updatestate-used-for)
- [66: What is time travel in LangGraph?](#66-what-is-time-travel-in-langgraph)
- [67: How do you keep a conversation across many messages?](#67-how-do-you-keep-a-conversation-across-many-messages)
- [68: How do you trim long chat history?](#68-how-do-you-trim-long-chat-history)
- [69: What is a store, and how is it different from a checkpointer?](#69-what-is-a-store-and-how-is-it-different-from-a-checkpointer)
- [70: How do you use the store from a node?](#70-how-do-you-use-the-store-from-a-node)
- [71: What is short-term memory compared to long-term memory in LangGraph?](#71-what-is-short-term-memory-compared-to-long-term-memory-in-langgraph)
- [72: How do you stream tokens from a model call?](#72-how-do-you-stream-tokens-from-a-model-call)
- [73: What does streamEvents give you?](#73-what-does-streamevents-give-you)
- [74: What is the difference between stream modes values and updates?](#74-what-is-the-difference-between-stream-modes-values-and-updates)
- [75: How do you pass tools to a model inside a node?](#75-how-do-you-pass-tools-to-a-model-inside-a-node)
- [76: How do you write a tool loop by hand?](#76-how-do-you-write-a-tool-loop-by-hand)
- [77: How does ToolNode handle tool errors?](#77-how-does-toolnode-handle-tool-errors)
- [78: How do you add a retry policy to a node?](#78-how-do-you-add-a-retry-policy-to-a-node)
- [79: What is a recursion limit error and how do you handle it?](#79-what-is-a-recursion-limit-error-and-how-do-you-handle-it)
- [80: How do you add an approval step before a tool runs?](#80-how-do-you-add-an-approval-step-before-a-tool-runs)
- [81: What is a supervisor pattern?](#81-what-is-a-supervisor-pattern)
- [82: How do agents hand work to each other?](#82-how-do-agents-hand-work-to-each-other)
- [83: How do you call a subgraph with a different state shape?](#83-how-do-you-call-a-subgraph-with-a-different-state-shape)
- [84: How do you test a LangGraph graph without calling a real model?](#84-how-do-you-test-a-langgraph-graph-without-calling-a-real-model)
- [85: How do you test interrupts?](#85-how-do-you-test-interrupts)
- [86: How do you debug a graph that behaves oddly?](#86-how-do-you-debug-a-graph-that-behaves-oddly)
- [87: How do you set a run name, tags or metadata?](#87-how-do-you-set-a-run-name-tags-or-metadata)
- [88: How do you stop a run that takes too long?](#88-how-do-you-stop-a-run-that-takes-too-long)
- [89: How do you use a Zod schema for state or outputs?](#89-how-do-you-use-a-zod-schema-for-state-or-outputs)
- [90: How do you get structured output from a model inside a node?](#90-how-do-you-get-structured-output-from-a-model-inside-a-node)
- [91: How do you run a graph inside an Express or Fastify route?](#91-how-do-you-run-a-graph-inside-an-express-or-fastify-route)
- [92: What is a checkpoint namespace?](#92-what-is-a-checkpoint-namespace)
- [93: What is the difference between the Command update and a normal return?](#93-what-is-the-difference-between-the-command-update-and-a-normal-return)
- [94: What are the options for running a graph in the background?](#94-what-are-the-options-for-running-a-graph-in-the-background)
- [95: How do you limit how many model calls run at once?](#95-how-do-you-limit-how-many-model-calls-run-at-once)
- [96: What is a dynamic interrupt?](#96-what-is-a-dynamic-interrupt)
- [97: How do you handle an interrupt inside a parallel branch?](#97-how-do-you-handle-an-interrupt-inside-a-parallel-branch)
- [98: What is the difference between a conditional edge and Command goto?](#98-what-is-the-difference-between-a-conditional-edge-and-command-goto)
- [99: How do you migrate from createReactAgent to createAgent?](#99-how-do-you-migrate-from-createreactagent-to-createagent)
- [100: When should you not use LangGraph?](#100-when-should-you-not-use-langgraph)

### Advanced Questions (101-150)

- [101: How does LangGraph execute a graph internally?](#101-how-does-langgraph-execute-a-graph-internally)
- [102: What are channels in LangGraph?](#102-what-are-channels-in-langgraph)
- [103: What is inside a checkpoint?](#103-what-is-inside-a-checkpoint)
- [104: What is the interface a custom checkpointer must implement?](#104-what-is-the-interface-a-custom-checkpointer-must-implement)
- [105: Why does a checkpointer need a serializer?](#105-why-does-a-checkpointer-need-a-serializer)
- [106: What does durability mean for a LangGraph run?](#106-what-does-durability-mean-for-a-langgraph-run)
- [107: How do you make side effects safe when a step may run twice?](#107-how-do-you-make-side-effects-safe-when-a-step-may-run-twice)
- [108: How does a resume after a crash work with interrupts?](#108-how-does-a-resume-after-a-crash-work-with-interrupts)
- [109: What are the risks of a resume value arriving twice?](#109-what-are-the-risks-of-a-resume-value-arriving-twice)
- [110: How does state growth affect performance?](#110-how-does-state-growth-affect-performance)
- [111: How would you scale LangGraph across many servers?](#111-how-would-you-scale-langgraph-across-many-servers)
- [112: What goes wrong when two runs use the same thread at the same time?](#112-what-goes-wrong-when-two-runs-use-the-same-thread-at-the-same-time)
- [113: How do you protect against infinite loops in production?](#113-how-do-you-protect-against-infinite-loops-in-production)
- [114: How do you control cost in an agent graph?](#114-how-do-you-control-cost-in-an-agent-graph)
- [115: How do you handle prompt injection from tool output?](#115-how-do-you-handle-prompt-injection-from-tool-output)
- [116: How do you limit what an agent can do with tools?](#116-how-do-you-limit-what-an-agent-can-do-with-tools)
- [117: How do you protect user data in checkpoints?](#117-how-do-you-protect-user-data-in-checkpoints)
- [118: How do you isolate tenants in a shared LangGraph service?](#118-how-do-you-isolate-tenants-in-a-shared-langgraph-service)
- [119: How does LangGraph help with observability?](#119-how-does-langgraph-help-with-observability)
- [120: How do you evaluate an agent graph?](#120-how-do-you-evaluate-an-agent-graph)
- [121: When should you choose the functional API instead of StateGraph?](#121-when-should-you-choose-the-functional-api-instead-of-stategraph)
- [122: How do the two styles relate?](#122-how-do-the-two-styles-relate)
- [123: What is the cost of a very wide fan-out with Send?](#123-what-is-the-cost-of-a-very-wide-fan-out-with-send)
- [124: How do you handle partial failures in a fan-out?](#124-how-do-you-handle-partial-failures-in-a-fan-out)
- [125: Why can concurrent writes to a list key give a surprising order?](#125-why-can-concurrent-writes-to-a-list-key-give-a-surprising-order)
- [126: What is the Pregel state for a node that is waiting?](#126-what-is-the-pregel-state-for-a-node-that-is-waiting)
- [127: How do you migrate state when the schema changes?](#127-how-do-you-migrate-state-when-the-schema-changes)
- [128: How do you version a graph?](#128-how-do-you-version-a-graph)
- [129: What happens when you rename a node in a graph with saved checkpoints?](#129-what-happens-when-you-rename-a-node-in-a-graph-with-saved-checkpoints)
- [130: What is a store index?](#130-what-is-a-store-index)
- [131: What are the consistency concerns for the store?](#131-what-are-the-consistency-concerns-for-the-store)
- [132: How do you handle race conditions between two threads writing the same store item?](#132-how-do-you-handle-race-conditions-between-two-threads-writing-the-same-store-item)
- [133: How do you stream a long answer to a browser without buffering?](#133-how-do-you-stream-a-long-answer-to-a-browser-without-buffering)
- [134: What happens to a run when the client disconnects?](#134-what-happens-to-a-run-when-the-client-disconnects)
- [135: How do you test a graph with a real checkpointer?](#135-how-do-you-test-a-graph-with-a-real-checkpointer)
- [136: What is the risk of relying on MemorySaver in production?](#136-what-is-the-risk-of-relying-on-memorysaver-in-production)
- [137: How does LangGraph compare to a workflow engine like Temporal?](#137-how-does-langgraph-compare-to-a-workflow-engine-like-temporal)
- [138: What is the trade-off of putting a whole agent in one graph?](#138-what-is-the-trade-off-of-putting-a-whole-agent-in-one-graph)
- [139: How do you choose between a conditional edge and a subgraph for branching?](#139-how-do-you-choose-between-a-conditional-edge-and-a-subgraph-for-branching)
- [140: How do you handle deeply nested interrupts?](#140-how-do-you-handle-deeply-nested-interrupts)
- [141: What does the Command goto with a list of nodes do?](#141-what-does-the-command-goto-with-a-list-of-nodes-do)
- [142: How do you avoid a deadlock in a graph with a join?](#142-how-do-you-avoid-a-deadlock-in-a-graph-with-a-join)
- [143: How do you debug an interrupt that does not resume?](#143-how-do-you-debug-an-interrupt-that-does-not-resume)
- [144: How do you handle long-running human waits, such as a week-long approval?](#144-how-do-you-handle-long-running-human-waits-such-as-a-week-long-approval)
- [145: What is the role of AbortSignal in LangGraph?](#145-what-is-the-role-of-abortsignal-in-langgraph)
- [146: How do you type a graph in TypeScript for safer nodes?](#146-how-do-you-type-a-graph-in-typescript-for-safer-nodes)
- [147: What are the signs that a graph should be split into two services?](#147-what-are-the-signs-that-a-graph-should-be-split-into-two-services)
- [148: How do you handle a model provider outage in a graph?](#148-how-do-you-handle-a-model-provider-outage-in-a-graph)
- [149: How would you design a support agent with refunds and approvals?](#149-how-would-you-design-a-support-agent-with-refunds-and-approvals)
- [150: What should you check before shipping a LangGraph app to production?](#150-what-should-you-check-before-shipping-a-langgraph-app-to-production)

---

# Easy Questions (1-50)

## 1: What is LangGraph?

LangGraph is an open-source library from the LangChain team for building stateful, multi-step applications, especially LLM agents. You describe your app as a graph of nodes (functions) connected by edges (transitions), and LangGraph runs that graph while keeping a shared state object.

It is a low-level orchestration layer. You can use it on its own or through higher-level helpers like `createAgent` from the `langchain` package.

## 2: What problem does LangGraph solve that a plain chain does not?

A plain chain runs steps in a fixed order from start to finish. Agents often need loops (call a tool, read the result, decide again), branches, pauses for a human, and memory across many calls.

LangGraph adds these as first-class features: cycles, conditional routing, state that persists between steps, checkpoints that let a run resume later, and streaming of intermediate results.

## 3: Which languages does LangGraph support?

LangGraph has two official implementations: Python (`langgraph`) and JavaScript/TypeScript (`@langchain/langgraph`). The concepts are the same in both. The main differences are the package names, the import paths, and the way the state schema is declared. JavaScript uses camelCase names and passes the thread id under `configurable`, while Python uses snake_case names.

## 4: How do you install LangGraph.js?

Install the core package. If you want to call a model, install the LangChain integration for that provider as well.

```bash
npm install @langchain/langgraph @langchain/core
npm install @langchain/openai
```

The core package re-exports the graph API, so you import `StateGraph`, `START`, `END` and others from `@langchain/langgraph`.

## 5: What are the three core building blocks of a LangGraph graph?

They are state, nodes and edges. State is the shared data object that the graph reads and writes. Nodes are functions that receive the current state and return an update. Edges decide which node runs next.

Every run starts from the entry point, moves through nodes according to the edges, and stops when it reaches the end.

## 6: What is state in LangGraph?

State is a typed object that holds everything the graph knows during one run, such as the user's question, tool results and a list of messages. Every node receives the full state as input, but it returns only the fields it wants to change.

LangGraph merges those partial updates into the state using a reducer for each field.

## 7: What is a node?

A node is a function (sync or async) that does one unit of work. It receives the state and returns a partial state update, which is an object with only the keys to change.

```js
const callModel = async (state) => {
  const reply = await model.invoke(state.messages);
  return { messages: [reply] };
};
```

## 8: What is an edge?

An edge is a connection from one node to the next. A plain edge always goes from node A to node B. A conditional edge chooses the next node at runtime based on the state.

Edges are added with `addEdge` and `addConditionalEdges` on the graph builder.

## 9: What are START and END?

`START` and `END` are special node names exported from `@langchain/langgraph`. An edge from `START` marks the entry point of the graph, and an edge to `END` marks a place where the run finishes.

```js
import { START, END } from "@langchain/langgraph";

builder.addEdge(START, "callModel");
builder.addEdge("callModel", END);
```

## 10: What is StateGraph?

`StateGraph` is the graph builder class that most LangGraph apps use. You create it with a state definition, add nodes and edges to it, and then call `compile()` to get a runnable graph.

```js
import { StateGraph } from "@langchain/langgraph";

const builder = new StateGraph(State);
```

## 11: How do you declare the shape of the state?

In JavaScript you usually use `Annotation.Root`, which takes an object where each key is a state channel. Each channel can have a default value, a reducer, or both.

```js
import { Annotation } from "@langchain/langgraph";

const State = Annotation.Root({
  question: Annotation,
  answer: Annotation,
});
```

You can also use `MessagesAnnotation` from the same package when your state is a chat history.

## 12: What is a reducer?

A reducer is a function that combines the current value of a state key with an update from a node. It has the form `(current, update) => newValue`.

The default behaviour for a plain `Annotation` is to overwrite the old value with the new one. Reducers are useful for lists you want to append to.

```js
const State = Annotation.Root({
  logs: Annotation({
    reducer: (current, update) => [...current, ...update],
    default: () => [],
  }),
});
```

## 13: What happens when a field has no reducer?

The last write wins. If two nodes write the same key in one step, LangGraph raises an error when the key has no reducer, because it cannot know which value to keep. Across separate steps, the newest value simply replaces the old one.

For concurrent writes in the same step, add a reducer that can combine the values.

## 14: What is MessagesAnnotation?

`MessagesAnnotation` is a prebuilt state definition with a single `messages` key. Its reducer merges message updates by id, so a node can return a new message or replace an existing one.

```js
import { MessagesAnnotation, StateGraph } from "@langchain/langgraph";

const graph = new StateGraph(MessagesAnnotation)
  .addNode("model", async (state) => ({
    messages: [await model.invoke(state.messages)],
  }))
  .addEdge(START, "model")
  .addEdge("model", END)
  .compile();
```

## 15: How do you add nodes and edges to a graph?

Call `addNode` with a name and a function, then connect nodes with `addEdge` or `addConditionalEdges`. Node names must be unique strings.

```js
const builder = new StateGraph(State)
  .addNode("search", searchNode)
  .addNode("answer", answerNode)
  .addEdge(START, "search")
  .addEdge("search", "answer")
  .addEdge("answer", END);
```

## 16: How do you compile a graph?

Call `compile()` on the builder. It checks the graph structure and returns a runnable object with methods such as `invoke`, `stream` and `getState`.

```js
const graph = builder.compile();
```

You can pass options to `compile`, such as a checkpointer, a store, or breakpoints.

## 17: How do you run a compiled graph?

Call `invoke` with the initial input, which is a partial state object. It returns the final state after the graph reaches `END`.

```js
const result = await graph.invoke({ question: "What is LangGraph?" });
console.log(result.answer);
```

## 18: What does a node function return?

A node returns a partial update, which is a plain object with only the keys it wants to change. LangGraph applies each key through its reducer.

Returning `undefined` or an empty object is allowed. It means the node made no changes to the state.

## 19: What is a conditional edge?

A conditional edge runs a routing function on the current state and picks the next node from its return value. You use it for branching, such as sending a request to a tool when the model asked for one and to the end otherwise.

```js
builder.addConditionalEdges("callModel", (state) => {
  const last = state.messages.at(-1);
  return last.tool_calls?.length ? "tools" : END;
});
```

## 20: How does addConditionalEdges map return values to nodes?

The routing function returns a string, which is the name of the next node (or `END`). If you prefer, you can pass a third argument that maps each return value to a node name, which also makes the possible paths visible when you draw the graph.

```js
builder.addConditionalEdges("review", routeAfterReview, {
  approve: "publish",
  reject: "rewrite",
});
```

## 21: Can a LangGraph graph contain cycles?

Yes. A cycle is a loop where an edge points back to an earlier node. Agents use cycles to call a tool, feed the result back to the model, and repeat until the model stops asking for tools.

To make a loop stop, your routing function must eventually send the run to `END`. LangGraph also enforces a recursion limit as a safety net.

## 22: What is the recursion limit?

The recursion limit is the maximum number of steps a single run may take. It defaults to 25 in recent versions. When a run exceeds the limit, LangGraph throws a `GraphRecursionError`.

You can change it per run.

```js
await graph.invoke(input, { recursionLimit: 50 });
```

## 23: What is a checkpointer?

A checkpointer saves a snapshot of the state after each step, under a thread id. With a checkpointer, you can resume a run, read the current state later, keep a multi-turn conversation, and pause a graph for human input.

`MemorySaver` is the simplest one. It keeps snapshots in process memory, so they are lost when the process restarts.

```js
import { MemorySaver } from "@langchain/langgraph";

const graph = builder.compile({ checkpointer: new MemorySaver() });
```

## 24: What is a thread?

A thread is one conversation or one long-running workflow. Every checkpoint belongs to a thread, and you identify the thread with a `thread_id` in the config under `configurable`.

Calls that use the same `thread_id` share state. Calls with a different id start fresh.

```js
const config = { configurable: { thread_id: "user-42" } };
await graph.invoke({ messages: [{ role: "user", content: "Hi" }] }, config);
```

## 25: What is the difference between invoke and stream?

`invoke` waits until the graph finishes and returns the final state. `stream` returns an async iterable that yields chunks while the graph runs, so the user sees progress before the whole run is done.

```js
for await (const chunk of await graph.stream(input, {
  streamMode: "updates",
})) {
  console.log(chunk);
}
```

## 26: What are the stream modes in LangGraph?

The `streamMode` option controls what each chunk contains. `values` sends the full state after each step, `updates` sends only the changed keys per node, and `messages` streams the tokens of chat model calls as they arrive.

You can pass one mode or an array of modes. The `debug` mode adds detailed events, which helps when you trace a problem.

## 27: What is a prebuilt agent in LangGraph?

LangGraph ships helpers for common agent shapes so you do not have to write the tool loop yourself. The main one is the tool-calling agent built from a model and a list of tools.

In current LangChain releases you create it with `createAgent` from the `langchain` package, which is built on LangGraph. The older `createReactAgent` helper from `@langchain/langgraph/prebuilt` is deprecated, so new code should not use it.

## 28: What is ToolNode?

`ToolNode` is a prebuilt node from `@langchain/langgraph/prebuilt`. It reads the `tool_calls` from the last AI message in the state, runs the matching tools, and returns one tool message for each call.

```js
import { ToolNode } from "@langchain/langgraph/prebuilt";

const toolNode = new ToolNode([getWeather, searchDocs]);
```

## 29: What is the difference between LangGraph and LangChain?

LangChain is a broad toolkit. It has model wrappers, prompt templates, document loaders, retrievers, output parsers and tools. LangGraph is the runtime for control flow, meaning how steps are wired together, how state is kept, and how a run can pause and resume.

The two work together. LangChain components are used inside LangGraph nodes, and LangGraph is the engine behind LangChain's agent helpers.

## 30: Does a LangGraph node have to call an LLM?

No. A node is any function. Many nodes only read the state, call an HTTP API, query a database, validate data or format output. A graph with no LLM at all is still a valid LangGraph graph.

Using plain code for steps that do not need a model makes the system cheaper and easier to test.

## 31: What is a message in LangGraph state?

Chat state is usually a list of messages. Each message has a role or type, such as `human`, `ai`, `system` or `tool`, and content. Tool calls requested by the model are stored on the AI message, and each tool result is stored as a tool message with a matching id.

Keeping the full message list in state means the model sees the whole conversation on every call.

## 32: How do you pass an initial message to a graph?

Pass an object whose `messages` key holds an array. You can use plain objects with `role` and `content`, or LangChain message classes such as `HumanMessage`.

```js
import { HumanMessage } from "@langchain/core/messages";

const result = await graph.invoke(
  { messages: [new HumanMessage("Book a table for two")] },
  { configurable: { thread_id: "chat-1" } },
);
```

## 33: How do you draw a graph?

Call `getGraph()` on the compiled graph. It returns a description of nodes and edges, and you can render it as a Mermaid diagram with `drawMermaid()`.

```js
console.log(graph.getGraph().drawMermaid());
```

Paste the output into any Mermaid viewer to see the flow. This is useful during code review.

## 34: What is LangGraph Studio?

LangGraph Studio is a visual development tool for graphs. It shows the nodes and edges, lets you run inputs, and lets you inspect the state after each step. It is meant for development and debugging, not for production traffic.

## 35: How do you trace LangGraph runs?

LangGraph has built-in support for LangSmith, the tracing service from LangChain. When you set the LangSmith environment variables, every node and model call is recorded with its inputs, outputs, timing and tokens.

```bash
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY=your-key
```

Tracing needs no code changes in your nodes.

## 36: What is the difference between a normal node and a node that calls another graph?

A normal node runs a function. A subgraph node is a compiled graph added as a node in a parent graph. The parent passes the state it has, the subgraph runs with its own state schema, and the result is merged back into the parent.

Subgraphs help you split a large app into smaller graphs that you can test separately.

## 37: Can nodes be async?

Yes. Nodes can be `async` functions, and the graph awaits them. Most nodes are async because they call models or APIs.

```js
builder.addNode("fetchUser", async (state) => {
  const res = await fetch(`https://api.example.com/users/${state.userId}`);
  return { user: await res.json() };
});
```

## 38: What does a node receive as its second argument?

A node receives the state as the first argument and a config object as the second. The config holds the run's `configurable` values, such as the `thread_id`, and runtime information like tags and callbacks.

```js
builder.addNode("callModel", async (state, config) => {
  const model = config.configurable?.model ?? "gpt-4o-mini";
  // use model here
  return {};
});
```

## 39: How do you pass a value that is not part of the state?

Use the `configurable` object in the run config. This is the right place for values that are fixed for one run, such as a user id, a model name or an API key handle. It is not saved in the graph state.

```js
await graph.invoke(input, {
  configurable: { thread_id: "t1", userId: "u-7" },
});
```

## 40: What does invoke return?

It returns the final state as a plain object with every state key. When the graph was interrupted, the returned object includes an `__interrupt__` key with the pending interrupt values.

Keys that never received a value are either absent or have their default value.

## 41: How do you type the state in TypeScript?

Annotation definitions carry their types. With `Annotation.Root`, the state type is inferred from the reducers and defaults you provide, and nodes get typed access to state keys.

In TypeScript, use `Annotation<string>` to give a key an explicit type when there is no default value to infer it from.

## 42: Why use a state schema instead of a plain object?

A declared schema tells LangGraph how to merge each key, which keys exist and what their defaults are. Without it, the graph has no way to know that a list should be appended to rather than replaced.

It also gives you type checking and makes the state easier to read for other developers.

## 43: What is a linear graph?

A linear graph is a chain of nodes where each node points to the next one with no branches or loops. It is the simplest shape and is the same idea as a sequence of function calls.

```js
new StateGraph(State)
  .addNode("a", nodeA)
  .addNode("b", nodeB)
  .addEdge(START, "a")
  .addEdge("a", "b")
  .addEdge("b", END);
```

## 44: Can one node have more than one outgoing edge?

Yes. When several edges leave the same node, LangGraph runs all the target nodes in the next step, in parallel. Their updates are merged into the state before the following step, so the reducers on the shared keys matter.

Parallel branches are a common way to run independent API calls at the same time.

## 45: What happens if a node name is misspelled in an edge?

`compile()` fails with an error that names the unknown node, so the mistake shows up before the first run. Typed node names in TypeScript catch the same problem earlier, in the editor.

## 46: What is an entry point?

The entry point is the node that runs first. You set it by adding an edge from `START` to that node. A graph with no edge from `START` cannot compile.

## 47: Can you run the same graph in parallel for many inputs?

Yes. You can call `invoke` for several inputs at once, for example with `Promise.all` and a separate thread id for each input. Each run has its own state, so the runs do not affect each other.

```js
const answers = await Promise.all(
  questions.map((q, i) =>
    graph.invoke({ question: q }, { configurable: { thread_id: `q-${i}` } }),
  ),
);
```

## 48: What is a human-in-the-loop step?

It is a point where the graph stops and waits for a person to approve, edit or answer something before it continues. LangGraph does this with the `interrupt` function and a checkpointer.

Interrupts are covered in more detail later, but the idea is simple: the run pauses and can be resumed later with a value from the user.

## 49: Does LangGraph run on the server only?

No. LangGraph.js runs anywhere Node.js runs, including serverless functions, background workers and desktop apps built with Electron. Persistence needs an external store when the process does not keep memory between requests, which is covered later in this file.

## 50: What is LangGraph Platform?

LangGraph Platform is the hosted option from LangChain for deploying graphs as APIs. It adds a server with endpoints for threads, runs, streaming and persistence, so you do not have to build those yourself.

The hosted product has been renamed over time. Check the current LangChain docs for the exact product name and pricing before you quote it in an interview.

# Moderate Questions (51-100)

## 51: What is the Send API?

`Send` lets a routing function start a node many times with different inputs in the same step. Each `Send` names a node and carries its own private state, so you can fan out over a list at runtime.

```js
import { Send } from "@langchain/langgraph";

builder.addConditionalEdges(START, (state) =>
  state.docs.map((doc) => new Send("summarize", { doc })),
);
```

The results of each run are merged back into the shared state through the reducers.

## 52: How do you build a map-reduce workflow in LangGraph?

Use `Send` for the map step, so each item is processed by its own node run. Add a reducer on the output key that collects the results, and then add a final node that reads the collected list.

This pattern fits summarizing many documents, scoring a list of candidates, or calling an API once per row of data.

## 53: How do parallel nodes write to the same key?

They need a reducer on that key. Without one, two writes in the same step raise an `InvalidUpdateError`. A list with an append reducer or a counter that sums values is a common choice.

```js
const State = Annotation.Root({
  scores: Annotation({
    reducer: (a, b) => a.concat(b),
    default: () => [],
  }),
});
```

## 54: What is a Command?

`Command` is an object that a node can return to change the state and choose the next node in one step. It has an `update` field for state changes and a `goto` field for the next node or nodes.

```js
import { Command } from "@langchain/langgraph";

const triage = async (state) => {
  if (state.isUrgent) {
    return new Command({ update: { priority: "high" }, goto: "escalate" });
  }
  return new Command({ update: { priority: "low" }, goto: "queue" });
};
```

When a node uses `Command` for routing, the graph needs no separate conditional edge for that node.

## 55: What is interrupt?

`interrupt` is a function that pauses the graph at the current point and returns a value to the caller. The value you pass is the question or data that the person needs to see.

The graph state is saved, and the run stays paused until someone resumes it. It needs a checkpointer, because the pause must be stored somewhere.

```js
import { interrupt } from "@langchain/langgraph";

const reviewDraft = async (state) => {
  const decision = interrupt({
    draft: state.draft,
    question: "Send this email?",
  });
  return { approved: decision === "yes" };
};
```

## 56: How do you resume a paused graph?

Call `invoke` again with the same thread id and a `Command` whose `resume` field holds the answer. The value becomes the return value of the `interrupt` call, and the node continues from that point.

```js
import { Command } from "@langchain/langgraph";

const config = { configurable: { thread_id: "email-88" } };
await graph.invoke(new Command({ resume: "yes" }), config);
```

## 57: Why does a node re-run after an interrupt?

When a run resumes, LangGraph runs the interrupted node again from its start. The `interrupt` call returns the resume value instead of pausing a second time.

This means any code before the `interrupt` call runs twice. Keep side effects such as payments or emails after the interrupt, or put them in a separate node.

## 58: What happens if you call interrupt without a checkpointer?

The graph raises an error, because there is no place to store the paused state. Add a checkpointer such as `MemorySaver` for development, or a database-backed saver for production.

## 59: How do you add a breakpoint without writing an interrupt call?

Use the `interruptBefore` or `interruptAfter` options in `compile`. They list node names where the graph stops automatically, and it is useful for debugging or for a simple approval step before a tool runs.

```js
const graph = builder.compile({
  checkpointer: new MemorySaver(),
  interruptBefore: ["tools"],
});
```

After the pause, call `invoke` with `null` input and the same thread id to continue.

## 60: What is the difference between interrupt and interruptBefore?

`interrupt` is called in code, so you can pass a question or data to the person and read their answer. `interruptBefore` and `interruptAfter` are static breakpoints set at compile time, with no data passed to the caller.

Use `interrupt` for approvals and questions. Use the static breakpoints for debugging or for simple pauses.

## 61: How do you use a Postgres checkpointer?

Install the Postgres checkpointer package, create a saver from a connection string, and run `setup()` once to create the tables. Then pass the saver to `compile`.

```js
import { PostgresSaver } from "@langchain/langgraph-checkpoint-postgres";

const checkpointer = PostgresSaver.fromConnString(process.env.DATABASE_URL);
await checkpointer.setup();

const graph = builder.compile({ checkpointer });
```

Install the package with `npm install @langchain/langgraph-checkpoint-postgres`. Check the package README for the current connection options.

## 62: Which checkpointers exist for JavaScript?

The core package ships `MemorySaver` for tests and development. Official packages add durable savers, including Postgres and SQLite. You can also write your own saver by implementing the checkpointer interface.

Pick a durable saver for any app where a run may last longer than one process.

## 63: How do you read the current state of a thread?

Call `getState` with the config. It returns a snapshot with the state values, the next nodes to run, the pending tasks and the config of that checkpoint.

```js
const snapshot = await graph.getState({ configurable: { thread_id: "t1" } });
console.log(snapshot.values, snapshot.next);
```

## 64: How do you see the history of a thread?

Call `getStateHistory` with the config. It returns an async iterable of past snapshots, newest first. Each snapshot includes a checkpoint id that you can use to load or resume from that point.

```js
for await (const snap of graph.getStateHistory({
  configurable: { thread_id: "t1" },
})) {
  console.log(snap.metadata.step, snap.values);
}
```

## 65: What is updateState used for?

`updateState` writes values into a thread's state as if a node had produced them. You use it to correct a value after a human edit, or to inject a result from outside the graph before the next step.

```js
await graph.updateState(
  { configurable: { thread_id: "t1" } },
  { draft: "Revised text" },
);
```

Reducers still apply, so list fields are appended to rather than replaced.

## 66: What is time travel in LangGraph?

Time travel means you pick an earlier checkpoint and run the graph again from that point. You load the checkpoint through its id, and the run continues from that state, which is useful for debugging and for trying a different path.

The earlier steps are not deleted. A new branch of checkpoints is created from the chosen point.

## 67: How do you keep a conversation across many messages?

Use a checkpointer and the same `thread_id` for each message. Each call adds the new message to the saved message list, and the model gets the full history on each turn.

If the history grows too large, trim or summarize the older messages in a node before the model call.

## 68: How do you trim long chat history?

Add a node before the model that removes or summarizes older messages, and write the shorter list back to state. LangChain has a `trimMessages` helper in `@langchain/core/messages` that trims by token count.

Be careful not to cut a tool call from its tool result, because most model APIs reject that.

## 69: What is a store, and how is it different from a checkpointer?

A checkpointer saves the state of one thread at each step. A store is a key-value memory that any thread can read and write, which suits facts about a user that should be kept across conversations.

Pass a store to `compile` and access it from nodes through the config. `InMemoryStore` is the built-in option for development.

## 70: How do you use the store from a node?

The store is passed in the config, so a node can read and write items namespaced by user or project. Namespaces are arrays of strings, and keys are strings.

```js
const memoryNode = async (state, config) => {
  const store = config.store;
  const userId = config.configurable.userId;
  await store.put(["memories", userId], "lang", { value: "TypeScript" });
  return {};
};
```

## 71: What is short-term memory compared to long-term memory in LangGraph?

Short-term memory is the state of the current thread, saved by the checkpointer. Long-term memory is information shared across threads, kept in a store, such as a user's preferences.

Most agent apps use both: the checkpointer keeps the chat, and the store keeps facts that should survive a new conversation.

## 72: How do you stream tokens from a model call?

Use `streamMode: "messages"` in `stream`. Each chunk includes a message chunk with a token, and metadata that tells you which node produced it. You can filter by node name to show only the answer text.

```js
for await (const [chunk, meta] of await graph.stream(input, {
  streamMode: "messages",
  configurable: { thread_id: "t1" },
})) {
  if (meta.langgraph_node === "callModel") process.stdout.write(chunk.content);
}
```

## 73: What does streamEvents give you?

`streamEvents` returns a detailed stream of events from the run, including model start and end, tool calls, chain starts and custom events. It is useful for UI progress bars and for debugging. The `version: "v2"` option selects the current event format.

## 74: What is the difference between stream modes values and updates?

`values` sends the full state after each step, which is easy to render but larger. `updates` sends only the node name and the keys that node changed, which is smaller and shows which node did what.

Choose `updates` for progress views and `values` when the client wants the latest full state.

## 75: How do you pass tools to a model inside a node?

Bind the tools to the chat model with `bindTools`, then call the model in the node. The model returns an AI message with `tool_calls` when it wants to use a tool, and a `ToolNode` or your own node runs them.

```js
const modelWithTools = model.bindTools([getWeather]);

const callModel = async (state) => ({
  messages: [await modelWithTools.invoke(state.messages)],
});
```

## 76: How do you write a tool loop by hand?

Add a model node, a tool node and a conditional edge. The conditional edge sends the run to the tool node when the last AI message has tool calls, and to `END` otherwise. The tool node has an edge back to the model node.

This is the same loop that `createAgent` builds for you. Writing it yourself is useful when you need extra steps in the loop.

## 77: How does ToolNode handle tool errors?

By default, a tool error is returned to the model as a tool message, so the model can try again. You can change this with the `handleToolErrors` option, for example to pass a custom message or to rethrow the error.

## 78: How do you add a retry policy to a node?

Pass a `retryPolicy` in the options of `addNode`. It controls how many attempts the node gets and how long to wait between attempts. Use it for calls to flaky APIs, not for steps with side effects that are not safe to repeat.

```js
builder.addNode("callApi", callApi, {
  retryPolicy: { maxAttempts: 3 },
});
```

## 79: What is a recursion limit error and how do you handle it?

`GraphRecursionError` is thrown when a run takes more steps than the recursion limit. It usually means the routing logic never reaches `END`, for example because the model keeps calling tools.

Fix the routing or add a counter in state that forces the run to stop. Raising the limit only hides the bug.

## 80: How do you add an approval step before a tool runs?

Use `interrupt` in a node that sits between the model and the tool node. The node shows the tool name and arguments, waits for the reviewer's answer, and then either continues to the tool or routes back to the model with a message.

This keeps the human decision inside the graph, so the state and the pause are saved.

## 81: What is a supervisor pattern?

A supervisor is an agent or node that receives the task, decides which worker agent should handle it, and collects the result. Each worker is a node or a subgraph with its own tools.

The supervisor is often a model that picks the next worker by name, and the graph routes to that worker with a conditional edge or a `Command`.

## 82: How do agents hand work to each other?

One way is a `Command` with `goto` set to the next agent's node name, and an `update` that carries the handoff message. Another way is a shared message list, where each agent reads the history and appends its own messages.

Use explicit handoffs when the routing must be logged or tested.

## 83: How do you call a subgraph with a different state shape?

Wrap the call in a normal node. The wrapper maps the parent state to the subgraph's input, calls `invoke` on the subgraph, and maps the result back to the parent keys. This keeps the two schemas separate.

```js
const callResearch = async (state) => {
  const out = await researchGraph.invoke({ query: state.question });
  return { findings: out.summary };
};
```

## 84: How do you test a LangGraph graph without calling a real model?

Replace the model with a fake chat model that returns fixed replies. LangChain core has test helpers such as `FakeListChatModel`, which return the next answer from a list in order.

Test the routing function and the reducers as plain functions too. They are pure logic, so they need no model at all.

## 85: How do you test interrupts?

Run the graph with a `MemorySaver` and a fixed thread id. Check that the first call returns an interrupt, then send a `Command` with a resume value and check the final state.

Use a new thread id for every test case so the tests do not share state.

## 86: How do you debug a graph that behaves oddly?

Use `streamMode: "debug"` to see every task and checkpoint in order. Check `getState` at the point of trouble to see the exact values and the next nodes. Enable LangSmith tracing to inspect the model inputs and outputs.

Most problems are in reducers or routing functions, so log the state before each route decision.

## 87: How do you set a run name, tags or metadata?

Pass them in the run config. Tags and metadata show up in LangSmith traces, so you can filter runs by feature or by customer.

```js
await graph.invoke(input, {
  configurable: { thread_id: "t1" },
  tags: ["support-bot"],
  metadata: { plan: "pro" },
});
```

## 88: How do you stop a run that takes too long?

Pass an `AbortSignal` in the run config. When the signal fires, the run is cancelled, and any model or HTTP call that accepts the signal stops too.

```js
const controller = new AbortController();
setTimeout(() => controller.abort(), 30_000);
await graph.invoke(input, {
  signal: controller.signal,
  configurable: { thread_id: "t1" },
});
```

## 89: How do you use a Zod schema for state or outputs?

LangGraph works with Zod for validating values such as interrupt resume payloads and structured outputs. Zod schemas also describe the shape of tool inputs for models.

Check the version notes in the official docs, since Zod support for interrupt payloads depends on the LangGraph release.

## 90: How do you get structured output from a model inside a node?

Use `withStructuredOutput` on the chat model with a Zod schema. The node receives a parsed object, which it can write to a typed state key.

```js
import { z } from "zod";

const Ticket = z.object({ category: z.string(), urgent: z.boolean() });
const classifier = model.withStructuredOutput(Ticket);

const classify = async (state) => ({
  ticket: await classifier.invoke(state.text),
});
```

## 91: How do you run a graph inside an Express or Fastify route?

Call `invoke` or `stream` in the route handler, with the thread id from the request. For streaming, write each chunk to the response as Server-Sent Events, and close the stream when the run ends.

Keep the thread id under your own user checks, so one user cannot read another user's thread.

## 92: What is a checkpoint namespace?

Subgraphs save their own checkpoints under a namespace that is linked to the parent run. This lets LangGraph keep the parent's history and the subgraph's history apart, while still allowing both to resume.

You rarely set namespaces yourself. They matter when you read history for nested graphs.

## 93: What is the difference between the Command update and a normal return?

A normal return gives a partial update and the graph follows its edges. A `Command` gives an update and a `goto` in one value, so the node decides the next step itself.

Use `Command` when the choice of next node depends on logic that is easiest to read inside the node.

## 94: What are the options for running a graph in the background?

Start the run in a worker or queue job, store the thread id, and let the client poll `getState` or subscribe to a stream. Because the checkpointer holds the state, a crash in the worker does not lose the thread.

This pattern suits long tasks like report generation, where the user should not keep an HTTP request open.

## 95: How do you limit how many model calls run at once?

Use a concurrency limit in your own code, for example a queue or a semaphore library, around the model call inside the node. LangGraph does not limit parallel model calls by default, so a wide `Send` fan-out can send many requests at once.

## 96: What is a dynamic interrupt?

A dynamic interrupt is an `interrupt` call that happens based on the state at run time, such as only when the amount is above a limit. The static breakpoints are fixed at compile time, while a dynamic interrupt is decided inside the node.

## 97: How do you handle an interrupt inside a parallel branch?

When one branch interrupts, LangGraph saves the state of the other branches and waits. Each interrupt is identified by its id, so the resume values must match the interrupts they answer.

Keep parallel branches that can interrupt small and independent, so the resume logic stays easy to follow.

## 98: What is the difference between a conditional edge and Command goto?

A conditional edge is defined once when you build the graph, and its routing function only returns a node name. A `Command` is returned from the node itself, so it can also change the state in the same step.

Both are valid. Conditional edges make the full map of the graph visible in one place, and `Command` keeps a decision close to the work that produced it.

## 99: How do you migrate from createReactAgent to createAgent?

Replace the `createReactAgent` import from `@langchain/langgraph/prebuilt` with `createAgent` from the `langchain` package. Move the model, tools and system prompt into the new options, and check the tool and prompt options against the current docs, since the names changed between versions.

Test the agent after the change, because the default message handling may differ.

## 100: When should you not use LangGraph?

Use plain code or a single model call when the steps are fixed, short and easy to test. A chain of two or three calls with no branches or waits does not need a graph.

LangGraph pays off when you need loops, branches, persistence, pauses for humans, or parallel work with shared state.

# Advanced Questions (101-150)

## 101: How does LangGraph execute a graph internally?

LangGraph uses a runtime based on Pregel, a model from graph processing. Execution happens in steps, called supersteps. In each step, every node that has a pending input runs, and all their writes are collected.

After the writes are applied through the reducers, the runtime saves a checkpoint and computes the next set of nodes. The run ends when no node has pending work.

## 102: What are channels in LangGraph?

Each state key is backed by a channel. A channel stores the current value, applies the reducer when a write comes in, and tracks a version number. Nodes read channels, and edges are triggered by channel updates.

Knowing this helps explain why a key with no reducer raises an error when two nodes write it in the same step.

## 103: What is inside a checkpoint?

A checkpoint holds the channel values, the version numbers of each channel, the pending writes and the metadata for the step. It also stores which nodes have seen which versions, so the runtime knows what to run next.

Because the checkpoint is the full state, its size grows with the state. Large blobs in state make every checkpoint large.

## 104: What is the interface a custom checkpointer must implement?

A checkpointer extends `BaseCheckpointSaver` from `@langchain/langgraph-checkpoint`. It must provide methods to save a checkpoint, save pending writes, load the latest or a specific checkpoint for a thread, and list checkpoints.

Writing your own saver is rare. Start with the official Postgres or SQLite savers unless you have a special storage need.

## 105: Why does a checkpointer need a serializer?

The state contains values that must be stored as bytes, such as dates, messages and custom class instances. The serializer converts them to a stored format and back.

If you store sensitive data in state, the serializer and the storage decide how that data looks at rest, so plan encryption at the database level.

## 106: What does durability mean for a LangGraph run?

Durability is about whether the state survives a crash. With a durable checkpointer, each completed step is saved, so a restarted worker can resume from the last saved step instead of starting over.

Steps that are in progress when the crash happens may run again. This is why side effects should be safe to repeat.

## 107: How do you make side effects safe when a step may run twice?

Use idempotency keys. For example, when a node charges a card, pass a key derived from the thread id and step, so the payment provider returns the same result for a repeated call instead of charging twice.

Keep external writes in separate nodes where possible, and record what was done in the state before the next step.

## 108: How does a resume after a crash work with interrupts?

The saved checkpoint holds the pending interrupt. When the worker restarts, a `Command` with the resume value continues the node from its start, as with any interrupt. Code before the `interrupt` call runs again, so it must be safe to repeat.

## 109: What are the risks of a resume value arriving twice?

If the client sends the same resume value twice, the second call may fail or start a new run, depending on the state. Protect the resume endpoint with a check that the thread is still waiting at the expected interrupt.

Return the current state to the client after a resume so retries can see what happened.

## 110: How does state growth affect performance?

Each checkpoint stores the full state, so large message lists or big tool outputs increase write time, storage and load time on each step. For long threads this can dominate the latency.

Store large payloads in an external store and keep only ids or short summaries in the graph state.

## 111: How would you scale LangGraph across many servers?

The checkpointer must be shared, such as a Postgres database, so any server can load any thread. Requests for the same thread must not run at the same time, because two runs writing one thread can conflict.

Use a queue or a lock keyed by the thread id, and keep the workers stateless so you can add or remove them freely.

## 112: What goes wrong when two runs use the same thread at the same time?

Both runs read the same checkpoint, run their nodes, and write new checkpoints. The second write can overwrite or branch the history in a way that is hard to explain.

Serialize runs per thread, or reject new runs while one is active.

## 113: How do you protect against infinite loops in production?

Set a recursion limit, add a step counter in state, and check it in the routing function. Also set timeouts with an `AbortSignal` so a stuck model call cannot hold a worker forever.

Alert on runs that reach the limit, because they usually point to a prompt or routing bug.

## 114: How do you control cost in an agent graph?

Track token usage in the state or in the traces, set a maximum number of model calls, and route to a cheaper model for simple steps. Trim history so each call sends fewer tokens.

Set a budget per thread and stop the run with a clear message when the budget is reached.

## 115: How do you handle prompt injection from tool output?

Treat tool results as untrusted text. Do not let tool output change the routing decisions directly, and do not let it add tools or change the system prompt. Pass tool output to the model inside clearly marked data, and keep the list of allowed tools fixed in code.

For high-risk actions, put an `interrupt` before the action so a person checks it.

## 116: How do you limit what an agent can do with tools?

Give each node only the tools it needs. Check permissions inside the tool function, using the user id from the config, rather than trusting the model's arguments. Log every tool call with its arguments and result.

A tool that deletes data or sends money should require explicit confirmation.

## 117: How do you protect user data in checkpoints?

Checkpoints hold the full chat and any data in state, so they count as personal data. Encrypt the database, limit access, set a retention period, and delete threads when a user asks.

Avoid putting secrets such as API keys in state, because they would be saved in every checkpoint.

## 118: How do you isolate tenants in a shared LangGraph service?

Build the thread id from the tenant and user, and check on every request that the caller owns that thread. Use separate namespaces in the store for each tenant, and never let a client pick a thread id without checking it.

Test the isolation with two accounts, because a missing check here leaks data between customers.

## 119: How does LangGraph help with observability?

With LangSmith tracing, you get one trace per run with a tree of nodes, model calls and tools, including inputs, outputs, latency and token counts. You can filter traces by tags and metadata and group them by feature.

For other systems, you can use the callbacks in LangChain core and forward events to your own telemetry tools.

## 120: How do you evaluate an agent graph?

Build a dataset of inputs with expected outcomes, run the graph on each one, and score the results. Score the final answer, the tool calls, and the path through the graph, because a correct answer can still come from a bad path.

Run the same dataset after each change to catch regressions. LangSmith can store and compare these runs.

## 121: When should you choose the functional API instead of StateGraph?

The functional API, with `entrypoint` and `task`, lets you write normal control flow such as loops and ifs inside one function. Each `task` call is checkpointed, so a resume skips the finished tasks.

Use the graph builder when you want an explicit picture of nodes and edges, or when you need the visual graph. Use the functional API when the logic is mostly sequential code with a few waits and parallel calls.

## 122: How do the two styles relate?

Both run on the same runtime, and both support checkpoints, interrupts and streaming. The difference is how you express the control flow: as edges between nodes, or as code in one function.

You can mix them, for example by calling a compiled graph from inside a task.

## 123: What is the cost of a very wide fan-out with Send?

Each `Send` starts a separate node run, which means one model call or API call per item. A list of a thousand items creates a thousand calls, each with its own latency and cost.

Batch the items into chunks, cap the concurrency, and check the rate limits of the model provider before you deploy.

## 124: How do you handle partial failures in a fan-out?

Catch errors inside the node that handles one item, and return an error record in the state instead of throwing. Then the reduce step can count the failures and decide whether to retry only those items.

Throwing from one branch stops the step, which may lose the work of the other branches if no checkpoint was saved yet.

## 125: Why can concurrent writes to a list key give a surprising order?

Parallel nodes finish in any order, so the reducer receives the updates in the order they complete, not the order you started them. If the order matters, include an index in each item and sort after the reduce step.

Do not rely on timing for correctness.

## 126: What is the Pregel state for a node that is waiting?

A node that has an interrupt is stored as a pending task in the checkpoint. The snapshot from `getState` lists it in `tasks`, along with the interrupt values, so a UI can show the question to the user.

You can use this to render the approval screen from the saved state rather than from a separate table.

## 127: How do you migrate state when the schema changes?

Old checkpoints still contain the old keys. Add defaults for new keys, and handle missing or renamed keys in the first node that reads them. Plan the migration before you deploy, because a run that resumes with an old checkpoint may fail on a new schema.

For major changes, run the old and new versions side by side until the old threads finish.

## 128: How do you version a graph?

Keep a version field in the state or in the thread metadata, and keep the old graph code available until its threads end. Route each thread to the graph version it started with.

Do not change the node names of a running graph without a migration, because the checkpoints store the names of the next tasks.

## 129: What happens when you rename a node in a graph with saved checkpoints?

A checkpoint that points to the old node name cannot be resumed, because the graph no longer has that node. Keep a mapping from old to new names or drain the old threads before the change.

## 130: What is a store index?

A store can index items for semantic search, which means it stores an embedding for each item and finds items by meaning. You configure the embedding model and the fields to index when you create the store.

Search results are approximate, so combine them with filters on user id or namespace for correct results.

## 131: What are the consistency concerns for the store?

The store and the checkpointer are separate, so a run can write to the store and then fail before its checkpoint is saved. On retry, the store write may happen again.

Write store items with stable keys, so a repeated write replaces the item instead of creating a duplicate.

## 132: How do you handle race conditions between two threads writing the same store item?

Use a versioned write or a read-modify-write under a lock keyed by the item. Without that, the last writer wins and an earlier update is lost.

For counters, store deltas and sum them at read time, or use an atomic update in the database.

## 133: How do you stream a long answer to a browser without buffering?

Use `streamMode: "messages"` and write each token to the response as it arrives. Set the response headers for event streams, flush after each write, and handle client disconnects by aborting the run through the signal.

Buffering in a proxy or CDN can hide the stream, so check that the proxy does not wait for the full response.

## 134: What happens to a run when the client disconnects?

The run keeps going unless you abort it. If the work is worth finishing, let it finish and save the result to the thread, so the client can load it later. If not, abort the run using the signal.

Decide this per endpoint and write it down.

## 135: How do you test a graph with a real checkpointer?

Use a test database that the tests can reset, such as a Postgres container started for the test run. Check that a thread resumes correctly after you create a new graph instance, which simulates a restart.

Memory tests can miss bugs that only appear when state is serialized and loaded.

## 136: What is the risk of relying on MemorySaver in production?

Its checkpoints live in the process memory, so a restart or a deploy loses every active thread. It also grows without limit, because it keeps old checkpoints in memory.

Use a database-backed saver for production, and set a retention policy for old checkpoints.

## 137: How does LangGraph compare to a workflow engine like Temporal?

Temporal is a general durable workflow engine that replays code from an event history and runs activities with strong retry rules. LangGraph focuses on LLM agent control flow and provides checkpoints, interrupts and model-aware helpers.

For a long business workflow with many systems, a workflow engine may be the better base. LangGraph fits agent logic inside one service.

## 138: What is the trade-off of putting a whole agent in one graph?

One graph is easy to trace, but it grows hard to read and test as nodes are added. Splitting into subgraphs keeps each part small, at the cost of more state mapping between the parts.

Split when a part has its own state, its own tests or its own team.

## 139: How do you choose between a conditional edge and a subgraph for branching?

A conditional edge is best for a short choice between a few nodes that share the same state. A subgraph is better when a branch has many steps and its own state.

Keep the number of conditional edges per node small, because each branch adds a path to test.

## 140: How do you handle deeply nested interrupts?

Each subgraph interrupt bubbles up to the top-level run, so the caller sees one pending interrupt with a path to the node that raised it. The resume value is sent to the top-level graph, which passes it down.

Test the full path with the top-level thread id, because a resume sent to the wrong level will not reach the paused node.

## 141: What does the Command goto with a list of nodes do?

A `Command` with `goto` set to an array of node names starts all of them in the next step, in parallel. Each node receives the current state, and the results are merged through the reducers.

This is an alternative to a fan-out with `Send` when the targets are fixed and the input is the same.

## 142: How do you avoid a deadlock in a graph with a join?

A join node waits for its incoming branches in the same step, so a branch that never finishes blocks the rest of the run. Make sure every branch reaches the join or ends the run, and use timeouts on slow branches.

A branch that loops forever is the usual cause, and the recursion limit stops it.

## 143: How do you debug an interrupt that does not resume?

Check that the thread id matches the one used at the pause, and that the resume value is a `Command` and not a plain object. Then call `getState` and look at the pending tasks and their interrupt ids.

Often the code sent a new input instead of a resume, which starts a new run rather than resuming the old one.

## 144: How do you handle long-running human waits, such as a week-long approval?

Keep the thread in the durable checkpointer and do not hold any connection open. When the approval arrives, call the graph with the resume value.

Set a timeout in your own job system that resumes the thread with a default answer if no one replies in time.

## 145: What is the role of AbortSignal in LangGraph?

The signal is passed in the run config and forwarded to model and tool calls that accept it. Aborting stops the run and cancels the in-flight requests, which saves cost and frees workers.

A node that does its own fetch should pass the signal along as well, otherwise the call keeps running after the abort.

## 146: How do you type a graph in TypeScript for safer nodes?

Declare the state with `Annotation.Root` so the state type is inferred. Keep each node function typed with that state, and use typed node names so a route to a missing node fails to compile.

Share the state type between the graph and its tests, so changes in the state show up in one place.

## 147: What are the signs that a graph should be split into two services?

Split when the parts have different scaling needs, different owners, or different failure modes, such as a slow retrieval step that needs its own worker pool. A shared checkpoint store makes the split possible without losing thread state.

Do not split just to make the code look smaller, because each network hop adds latency and failure points.

## 148: How do you handle a model provider outage in a graph?

Add a fallback model in the node, or route to a fallback node after a set number of failures. Keep the retry count in state, so a restarted run does not retry forever.

Return a clear message to the user when every model is down, and keep the thread so the run can resume once the provider recovers.

## 149: How would you design a support agent with refunds and approvals?

Use a model node for triage, a tool node for read-only lookups, and a separate node for refunds. The refund node sits behind an `interrupt` so a person approves any amount above a limit, and the tool checks the user's permissions and the order's status before it runs.

Store each step in the checkpoint, log every tool call and set a recursion limit and a cost budget per thread.

## 150: What should you check before shipping a LangGraph app to production?

Check that the checkpointer is durable, that every thread is tied to an authenticated user, and that side effects are safe to repeat. Set recursion limits, timeouts and cost budgets, and confirm that tracing is on.

Test resume after a restart, test interrupts with real thread ids, and run an evaluation set against the current model before each release.
