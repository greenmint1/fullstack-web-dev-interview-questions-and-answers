# Agent State Management and Checkpoints Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about agent state: what it is, how agents keep it between steps, how checkpoints and sessions let a run pick up later, and how state changes over time. The split is 50 easy, 50 moderate and 50 advanced. The answers target LangGraph.js (`@langchain/langgraph` with checkpointers), the OpenAI Agents SDK for JavaScript (`@openai/agents`), the Claude Agent SDK for TypeScript (`@anthropic-ai/claude-agent-sdk`) and the OpenAI Responses API. SDKs change often, so check the current docs before you copy any code.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is agent state?](#1-what-is-agent-state)
- [2: Why do agents need state that lasts across steps?](#2-why-do-agents-need-state-that-lasts-across-steps)
- [3: How is agent state different from conversation history?](#3-how-is-agent-state-different-from-conversation-history)
- [4: What is a checkpoint?](#4-what-is-a-checkpoint)
- [5: What is a thread in LangGraph.js?](#5-what-is-a-thread-in-langgraphjs)
- [6: What does thread_id do in LangGraph.js?](#6-what-does-thread_id-do-in-langgraphjs)
- [7: What is a checkpointer in LangGraph.js?](#7-what-is-a-checkpointer-in-langgraphjs)
- [8: What is MemorySaver and when should you use it?](#8-what-is-memorysaver-and-when-should-you-use-it)
- [9: How do you attach a checkpointer to a LangGraph.js graph?](#9-how-do-you-attach-a-checkpointer-to-a-langgraphjs-graph)
- [10: What is the Annotation API in LangGraph.js?](#10-what-is-the-annotation-api-in-langgraphjs)
- [11: What is a reducer in LangGraph.js state?](#11-what-is-a-reducer-in-langgraphjs-state)
- [12: What happens to a state key with no reducer when a node returns a value?](#12-what-happens-to-a-state-key-with-no-reducer-when-a-node-returns-a-value)
- [13: What is the default value of an Annotation?](#13-what-is-the-default-value-of-an-annotation)
- [14: How do you read the latest state of a thread?](#14-how-do-you-read-the-latest-state-of-a-thread)
- [15: What does getState return in LangGraph.js?](#15-what-does-getstate-return-in-langgraphjs)
- [16: What is the next field on a state snapshot?](#16-what-is-the-next-field-on-a-state-snapshot)
- [17: What is updateState used for?](#17-what-is-updatestate-used-for)
- [18: What does getStateHistory return?](#18-what-does-getstatehistory-return)
- [19: What is time travel in LangGraph.js?](#19-what-is-time-travel-in-langgraphjs)
- [20: What is a fork in agent state?](#20-what-is-a-fork-in-agent-state)
- [21: What is the Session in the OpenAI Agents SDK?](#21-what-is-the-session-in-the-openai-agents-sdk)
- [22: What is MemorySession in the OpenAI Agents SDK?](#22-what-is-memorysession-in-the-openai-agents-sdk)
- [23: How do you pass a session to a run in the OpenAI Agents SDK?](#23-how-do-you-pass-a-session-to-a-run-in-the-openai-agents-sdk)
- [24: What is RunState in the OpenAI Agents SDK?](#24-what-is-runstate-in-the-openai-agents-sdk)
- [25: How do you save a RunState?](#25-how-do-you-save-a-runstate)
- [26: How do you restore a RunState?](#26-how-do-you-restore-a-runstate)
- [27: What is a session ID in the Claude Agent SDK?](#27-what-is-a-session-id-in-the-claude-agent-sdk)
- [28: What does the resume option do in the Claude Agent SDK?](#28-what-does-the-resume-option-do-in-the-claude-agent-sdk)
- [29: What does the continue option do in the Claude Agent SDK?](#29-what-does-the-continue-option-do-in-the-claude-agent-sdk)
- [30: What is previous_response_id in the OpenAI Responses API?](#30-what-is-previous_response_id-in-the-openai-responses-api)
- [31: What does the store parameter do in the Responses API?](#31-what-does-the-store-parameter-do-in-the-responses-api)
- [32: What is a conversation in the OpenAI Conversations API?](#32-what-is-a-conversation-in-the-openai-conversations-api)
- [33: What are file checkpoints in the Claude Agent SDK?](#33-what-are-file-checkpoints-in-the-claude-agent-sdk)
- [34: What does rewindFiles do?](#34-what-does-rewindfiles-do)
- [35: Does rewindFiles roll back the conversation too?](#35-does-rewindfiles-roll-back-the-conversation-too)
- [36: What is the replay-user-messages option for?](#36-what-is-the-replay-user-messages-option-for)
- [37: What is the difference between MemorySaver and PostgresSaver?](#37-what-is-the-difference-between-memorysaver-and-postgressaver)
- [38: What does setup do on PostgresSaver?](#38-what-does-setup-do-on-postgressaver)
- [39: Why should agent state be serializable?](#39-why-should-agent-state-be-serializable)
- [40: Can you store a function in agent state?](#40-can-you-store-a-function-in-agent-state)
- [41: What is interrupt in LangGraph.js?](#41-what-is-interrupt-in-langgraphjs)
- [42: How does a Command with resume continue a paused graph?](#42-how-does-a-command-with-resume-continue-a-paused-graph)
- [43: What is a super-step in LangGraph.js?](#43-what-is-a-super-step-in-langgraphjs)
- [44: What is the difference between in-memory and durable checkpoint storage?](#44-what-is-the-difference-between-in-memory-and-durable-checkpoint-storage)
- [45: What is a checkpoint ID?](#45-what-is-a-checkpoint-id)
- [46: Why keep agent state small?](#46-why-keep-agent-state-small)
- [47: What do you use the next field for after a pause?](#47-what-do-you-use-the-next-field-for-after-a-pause)
- [48: How does the OpenAI Agents SDK show a pending approval?](#48-how-does-the-openai-agents-sdk-show-a-pending-approval)
- [49: What is message history in agent state?](#49-what-is-message-history-in-agent-state)
- [50: How do you start a new conversation with a clean state?](#50-how-do-you-start-a-new-conversation-with-a-clean-state)

### Moderate Questions (51-100)

- [51: How would you model a chat agent's state with Annotation.Root?](#51-how-would-you-model-a-chat-agents-state-with-annotationroot)
- [52: How do you write a reducer that caps the length of a list?](#52-how-do-you-write-a-reducer-that-caps-the-length-of-a-list)
- [53: What is MessagesAnnotation and when do you use it?](#53-what-is-messagesannotation-and-when-do-you-use-it)
- [54: How do you run the same graph for two users at the same time?](#54-how-do-you-run-the-same-graph-for-two-users-at-the-same-time)
- [55: How do you resume a graph after a process restart with PostgresSaver?](#55-how-do-you-resume-a-graph-after-a-process-restart-with-postgressaver)
- [56: How do you create a PostgresSaver with a custom schema?](#56-how-do-you-create-a-postgressaver-with-a-custom-schema)
- [57: How does an interrupt pause a graph for human approval?](#57-how-does-an-interrupt-pause-a-graph-for-human-approval)
- [58: How do you send the human answer back to an interrupted graph?](#58-how-do-you-send-the-human-answer-back-to-an-interrupted-graph)
- [59: What does updateState with asNode do?](#59-what-does-updatestate-with-asnode-do)
- [60: How do you rewind a thread to an earlier checkpoint?](#60-how-do-you-rewind-a-thread-to-an-earlier-checkpoint)
- [61: How do you fork from a past checkpoint with changed state?](#61-how-do-you-fork-from-a-past-checkpoint-with-changed-state)
- [62: How do you find the checkpoint for a given step?](#62-how-do-you-find-the-checkpoint-for-a-given-step)
- [63: What does the metadata field on a snapshot hold?](#63-what-does-the-metadata-field-on-a-snapshot-hold)
- [64: What is the parentConfig field for?](#64-what-is-the-parentconfig-field-for)
- [65: How does the OpenAI Agents SDK session store items?](#65-how-does-the-openai-agents-sdk-session-store-items)
- [66: How do you approve a tool call that paused an OpenAI Agents run?](#66-how-do-you-approve-a-tool-call-that-paused-an-openai-agents-run)
- [67: How do you save a RunState that has a pending approval and resume it later?](#67-how-do-you-save-a-runstate-that-has-a-pending-approval-and-resume-it-later)
- [68: Why must you pass the same agent to RunState.fromString?](#68-why-must-you-pass-the-same-agent-to-runstatefromstring)
- [69: Why do agent names need to be unique for RunState serialization?](#69-why-do-agent-names-need-to-be-unique-for-runstate-serialization)
- [70: How do you resume a specific Claude Agent SDK session by ID?](#70-how-do-you-resume-a-specific-claude-agent-sdk-session-by-id)
- [71: How do you capture the session ID in the Claude Agent SDK?](#71-how-do-you-capture-the-session-id-in-the-claude-agent-sdk)
- [72: How do you fork a Claude Agent SDK session?](#72-how-do-you-fork-a-claude-agent-sdk-session)
- [73: How do you turn on file checkpointing and capture the restore points?](#73-how-do-you-turn-on-file-checkpointing-and-capture-the-restore-points)
- [74: How do you rewind files after the stream has finished?](#74-how-do-you-rewind-files-after-the-stream-has-finished)
- [75: What causes the "ProcessTransport is not ready for writing" error?](#75-what-causes-the-processtransport-is-not-ready-for-writing-error)
- [76: How do you use previous_response_id in Node.js?](#76-how-do-you-use-previous_response_id-in-nodejs)
- [77: How do you use the Conversations API in Node.js?](#77-how-do-you-use-the-conversations-api-in-nodejs)
- [78: Does previous_response_id reduce input token charges?](#78-does-previous_response_id-reduce-input-token-charges)
- [79: What should you do when a previous_response_id can no longer be used?](#79-what-should-you-do-when-a-previous_response_id-can-no-longer-be-used)
- [80: How do you choose between previous_response_id and a conversation object?](#80-how-do-you-choose-between-previous_response_id-and-a-conversation-object)
- [81: How would you store your own agent state in Redis with an expiry?](#81-how-would-you-store-your-own-agent-state-in-redis-with-an-expiry)
- [82: How do you store agent state in a Postgres table without a checkpoint package?](#82-how-do-you-store-agent-state-in-a-postgres-table-without-a-checkpoint-package)
- [83: How do you version saved agent state?](#83-how-do-you-version-saved-agent-state)
- [84: What is a schema migration for saved agent state?](#84-what-is-a-schema-migration-for-saved-agent-state)
- [85: How do you migrate old state when you rename a key?](#85-how-do-you-migrate-old-state-when-you-rename-a-key)
- [86: What goes wrong when a reducer changes for old checkpoints?](#86-what-goes-wrong-when-a-reducer-changes-for-old-checkpoints)
- [87: How do you stop two requests from changing the same thread at the same time?](#87-how-do-you-stop-two-requests-from-changing-the-same-thread-at-the-same-time)
- [88: What goes wrong when two runs write to the same thread at once?](#88-what-goes-wrong-when-two-runs-write-to-the-same-thread-at-once)
- [89: How do you prune old checkpoints?](#89-how-do-you-prune-old-checkpoints)
- [90: How do you test graph state transitions with MemorySaver?](#90-how-do-you-test-graph-state-transitions-with-memorysaver)
- [91: How do you log state changes for debugging?](#91-how-do-you-log-state-changes-for-debugging)
- [92: Why avoid storing large objects in agent state?](#92-why-avoid-storing-large-objects-in-agent-state)
- [93: How do you keep API keys out of checkpointed state?](#93-how-do-you-keep-api-keys-out-of-checkpointed-state)
- [94: What should you know about nodes that re-run after an interrupt?](#94-what-should-you-know-about-nodes-that-re-run-after-an-interrupt)
- [95: How does time travel interact with side effects?](#95-how-does-time-travel-interact-with-side-effects)
- [96: How do you handle tool results when you replay a thread?](#96-how-do-you-handle-tool-results-when-you-replay-a-thread)
- [97: How do you show users a list of past runs from checkpoints?](#97-how-do-you-show-users-a-list-of-past-runs-from-checkpoints)
- [98: How do you compare two forks of a thread?](#98-how-do-you-compare-two-forks-of-a-thread)
- [99: How do you resume a Claude Agent SDK session after it stopped at a turn limit?](#99-how-do-you-resume-a-claude-agent-sdk-session-after-it-stopped-at-a-turn-limit)
- [100: How do you choose a state store for a small internal tool?](#100-how-do-you-choose-a-state-store-for-a-small-internal-tool)

### Advanced Questions (101-150)

- [101: How does LangGraph.js store channel values for each checkpoint?](#101-how-does-langgraphjs-store-channel-values-for-each-checkpoint)
- [102: How do pending writes work when a node fails in the middle of a step?](#102-how-do-pending-writes-work-when-a-node-fails-in-the-middle-of-a-step)
- [103: How does a checkpoint relate to a super-step with parallel branches?](#103-how-does-a-checkpoint-relate-to-a-super-step-with-parallel-branches)
- [104: How would you write a custom checkpointer for LangGraph.js?](#104-how-would-you-write-a-custom-checkpointer-for-langgraphjs)
- [105: What must a custom checkpointer store?](#105-what-must-a-custom-checkpointer-store)
- [106: How do serializers affect checkpoint compatibility?](#106-how-do-serializers-affect-checkpoint-compatibility)
- [107: How does checkpointing work with subgraphs?](#107-how-does-checkpointing-work-with-subgraphs)
- [108: How do you time travel into a subgraph?](#108-how-do-you-time-travel-into-a-subgraph)
- [109: Why can't you time travel to a point between nodes in a default subgraph?](#109-why-cant-you-time-travel-to-a-point-between-nodes-in-a-default-subgraph)
- [110: How do you handle cycles and the recursion limit in a checkpointed graph?](#110-how-do-you-handle-cycles-and-the-recursion-limit-in-a-checkpointed-graph)
- [111: How do you design state so that parallel nodes do not conflict?](#111-how-do-you-design-state-so-that-parallel-nodes-do-not-conflict)
- [112: How do reducers behave when two parallel nodes write the same key?](#112-how-do-reducers-behave-when-two-parallel-nodes-write-the-same-key)
- [113: How would you build an audit trail of state changes from checkpoints?](#113-how-would-you-build-an-audit-trail-of-state-changes-from-checkpoints)
- [114: How do you encrypt checkpoint data at rest?](#114-how-do-you-encrypt-checkpoint-data-at-rest)
- [115: How do you enforce tenant isolation with thread IDs?](#115-how-do-you-enforce-tenant-isolation-with-thread-ids)
- [116: How do you stop a user from reading another user's thread by guessing its ID?](#116-how-do-you-stop-a-user-from-reading-another-users-thread-by-guessing-its-id)
- [117: What are the failure modes when a checkpoint write fails halfway?](#117-what-are-the-failure-modes-when-a-checkpoint-write-fails-halfway)
- [118: How do you scale a checkpointer across many workers?](#118-how-do-you-scale-a-checkpointer-across-many-workers)
- [119: How do you pick checkpoint granularity for a long-running agent?](#119-how-do-you-pick-checkpoint-granularity-for-a-long-running-agent)
- [120: How do you migrate state when a reducer changes across a live fleet?](#120-how-do-you-migrate-state-when-a-reducer-changes-across-a-live-fleet)
- [121: How do you change state keys without breaking threads that are in flight?](#121-how-do-you-change-state-keys-without-breaking-threads-that-are-in-flight)
- [122: How does the OpenAI Agents SDK keep RunState compatible across versions?](#122-how-does-the-openai-agents-sdk-keep-runstate-compatible-across-versions)
- [123: What happens when you restore a RunState saved by an older SDK version?](#123-what-happens-when-you-restore-a-runstate-saved-by-an-older-sdk-version)
- [124: How do you restore a RunState with a new context object?](#124-how-do-you-restore-a-runstate-with-a-new-context-object)
- [125: How do you keep secrets such as tracing keys out of a serialized RunState?](#125-how-do-you-keep-secrets-such-as-tracing-keys-out-of-a-serialized-runstate)
- [126: How do you keep tool arguments from leaking through a saved RunState?](#126-how-do-you-keep-tool-arguments-from-leaking-through-a-saved-runstate)
- [127: How do you resume a RunState on another machine?](#127-how-do-you-resume-a-runstate-on-another-machine)
- [128: How do you stop two workers from resuming the same RunState?](#128-how-do-you-stop-two-workers-from-resuming-the-same-runstate)
- [129: How do you make tool calls safe to repeat after an interruption?](#129-how-do-you-make-tool-calls-safe-to-repeat-after-an-interruption)
- [130: What are the trade-offs between server-side state and client-side state in the Responses API?](#130-what-are-the-trade-offs-between-server-side-state-and-client-side-state-in-the-responses-api)
- [131: How do you handle Responses API conversation state when a tool call fails?](#131-how-do-you-handle-responses-api-conversation-state-when-a-tool-call-fails)
- [132: How do you branch a Claude session and keep file state consistent?](#132-how-do-you-branch-a-claude-session-and-keep-file-state-consistent)
- [133: Why does rewindFiles not undo Bash side effects, and what do you do about it?](#133-why-does-rewindfiles-not-undo-bash-side-effects-and-what-do-you-do-about-it)
- [134: How do you combine git commits with file checkpoints?](#134-how-do-you-combine-git-commits-with-file-checkpoints)
- [135: How do you build a safe-checkpoint pattern before a risky refactor?](#135-how-do-you-build-a-safe-checkpoint-pattern-before-a-risky-refactor)
- [136: What happens to file rewinds when a subagent edited files?](#136-what-happens-to-file-rewinds-when-a-subagent-edited-files)
- [137: How would you design the state for a multi-agent system with handoffs?](#137-how-would-you-design-the-state-for-a-multi-agent-system-with-handoffs)
- [138: How do LangGraph checkpoints, OpenAI RunState and Claude sessions compare?](#138-how-do-langgraph-checkpoints-openai-runstate-and-claude-sessions-compare)
- [139: How do you test a time travel flow from start to end?](#139-how-do-you-test-a-time-travel-flow-from-start-to-end)
- [140: How do you debug a state that looks wrong after a resume?](#140-how-do-you-debug-a-state-that-looks-wrong-after-a-resume)
- [141: How do you handle a deletion request under a data retention rule?](#141-how-do-you-handle-a-deletion-request-under-a-data-retention-rule)
- [142: How do you handle a checkpoint that refers to a tool that no longer exists?](#142-how-do-you-handle-a-checkpoint-that-refers-to-a-tool-that-no-longer-exists)
- [143: How do you move from MemorySaver to PostgresSaver in production?](#143-how-do-you-move-from-memorysaver-to-postgressaver-in-production)
- [144: How do you measure checkpoint size and cost?](#144-how-do-you-measure-checkpoint-size-and-cost)
- [145: How do you build an undo button in a chat agent using state history?](#145-how-do-you-build-an-undo-button-in-a-chat-agent-using-state-history)
- [146: How do you show a diff between two checkpoints?](#146-how-do-you-show-a-diff-between-two-checkpoints)
- [147: How do you avoid write amplification when you store full message lists at each step?](#147-how-do-you-avoid-write-amplification-when-you-store-full-message-lists-at-each-step)
- [148: How do you handle a run that is interrupted in the middle of streaming tokens?](#148-how-do-you-handle-a-run-that-is-interrupted-in-the-middle-of-streaming-tokens)
- [149: How do you choose between LangGraph checkpoints, OpenAI RunState and Claude sessions for a new product?](#149-how-do-you-choose-between-langgraph-checkpoints-openai-runstate-and-claude-sessions-for-a-new-product)
- [150: How would you design state for a support agent that pauses for refunds, survives deploys, and lets a human rewind?](#150-how-would-you-design-state-for-a-support-agent-that-pauses-for-refunds-survives-deploys-and-lets-a-human-rewind)

---

# Easy Questions (1-50)

## 1: What is agent state?

Agent state is the data an agent keeps while it works on a task. It can include the chat messages, the results of tool calls, counters, flags such as "waiting for approval", and any intermediate values the next step needs. Each step reads the state, does some work, and writes changes back.

## 2: Why do agents need state that lasts across steps?

A single model call has no memory of earlier calls. An agent that loops over tools, asks a user a question or runs for minutes needs a place to keep what it already learned. Without saved state, a retry or a restart would repeat work or lose the thread of the task.

## 3: How is agent state different from conversation history?

Conversation history is the list of messages sent to and from the model. Agent state is wider. It can hold the history plus tool outputs, plan steps, retry counts, approval status and business data. Many frameworks store the history as one key inside the larger state object.

## 4: What is a checkpoint?

A checkpoint is a saved copy of the agent state at a known point in a run. It is taken after a step finishes, so a later run can start from that point. Checkpoints let you resume after a crash, pause for a human, or go back to an earlier point and try something else.

## 5: What is a thread in LangGraph.js?

A thread is a series of related runs that share one line of checkpoints. You pick a thread for each conversation or task. Every run on the same thread continues from the latest saved state of that thread.

## 6: What does thread_id do in LangGraph.js?

The `thread_id` key inside `configurable` tells the checkpointer which thread to load and save. Two runs with the same `thread_id` share state. Two runs with different IDs stay separate.

```js
const config = { configurable: { thread_id: "user-42" } };
await graph.invoke({ messages: [{ role: "user", content: "Hi" }] }, config);
```

## 7: What is a checkpointer in LangGraph.js?

A checkpointer is the object that saves and loads checkpoints. You pass it to `compile()`. Without one, the graph still runs, but it cannot pause, resume, read past state or fork.

## 8: What is MemorySaver and when should you use it?

`MemorySaver` is a checkpointer that keeps every checkpoint in process memory. It is fine for tests, demos and local work. All checkpoints are lost when the process restarts, so use a database-backed saver in production.

```js
import { MemorySaver } from "@langchain/langgraph";

const checkpointer = new MemorySaver();
```

## 9: How do you attach a checkpointer to a LangGraph.js graph?

Pass it to `compile()` on the graph builder. Then every call that includes a `thread_id` in `configurable` saves its steps.

```js
const graph = builder.compile({ checkpointer: new MemorySaver() });
```

## 10: What is the Annotation API in LangGraph.js?

`Annotation.Root` defines the shape of the graph state. Each key gets its own `Annotation` with an optional reducer and default value. The graph uses this definition to merge node outputs and to type the state.

```js
import { Annotation, StateGraph } from "@langchain/langgraph";

const StateAnnotation = Annotation.Root({
  topic: Annotation,
  answers: Annotation({
    reducer: (current, update) => current.concat(update),
    default: () => [],
  }),
});

const builder = new StateGraph(StateAnnotation);
```

## 11: What is a reducer in LangGraph.js state?

A reducer is a function that combines the current value of a state key with the value a node returns. It takes `(current, update)` and returns the new value. Reducers let several nodes add to the same list or total without overwriting each other.

## 12: What happens to a state key with no reducer when a node returns a value?

The new value replaces the old one. That is the default behavior for a key with no reducer. Use a reducer for lists and counters, where you want appends or sums instead of replacement.

## 13: What is the default value of an Annotation?

The `default` option is a function that returns the starting value for that key when the thread has no state yet. Use a function, not a fixed object, so each thread gets its own fresh array or object.

## 14: How do you read the latest state of a thread?

Call `graph.getState(config)` with a config that has the `thread_id`. It returns a snapshot of the most recent checkpoint for that thread.

```js
const snapshot = await graph.getState({
  configurable: { thread_id: "user-42" },
});
console.log(snapshot.values);
```

## 15: What does getState return in LangGraph.js?

It returns a `StateSnapshot`. The main fields are `values` (the state), `next` (the node names that would run next), `config` (which includes the checkpoint ID), `metadata` and `createdAt`. The `tasks` field lists work that is pending or interrupted.

## 16: What is the next field on a state snapshot?

`next` is an array of node names that are still scheduled to run from this checkpoint. An empty array means the graph reached its end. A non-empty array after a pause tells you where execution will continue.

## 17: What is updateState used for?

`updateState` writes new values into a thread's state as if a node had produced them. Use it to correct a value, add a human decision or insert a message before the next run. The write creates a new checkpoint.

```js
await graph.updateState(config, { topic: "pricing" });
```

## 18: What does getStateHistory return?

It returns the checkpoints for a thread, from newest to oldest, as an async iterable of `StateSnapshot` objects. You can scan it to see every step of a run or to find the checkpoint you want to restore.

```js
for await (const snapshot of graph.getStateHistory(config)) {
  console.log(snapshot.metadata?.step, snapshot.values);
}
```

## 19: What is time travel in LangGraph.js?

Time travel means running a thread again from an earlier checkpoint. You pick a past snapshot, then call `invoke` with `null` input and that snapshot's config. The graph re-runs from that point, and the old checkpoints stay in place.

## 20: What is a fork in agent state?

A fork is a new line of checkpoints that starts from an older checkpoint. You change the state at that point, then run the graph from there. The original line of checkpoints is not changed, so you can compare both outcomes.

## 21: What is the Session in the OpenAI Agents SDK?

A session is an object that stores the conversation items for a run, so you do not pass the full history by hand. You give the same session to each `run()` call. The SDK loads the stored items before each turn and saves the new ones after it.

## 22: What is MemorySession in the OpenAI Agents SDK?

`MemorySession` is a built-in session that keeps items in process memory. It works for tests and single-process apps. Its data is gone when the process exits, so use a persistent store when a conversation must survive a restart.

```js
import { Agent, MemorySession, run } from "@openai/agents";

const agent = new Agent({ name: "Helper", instructions: "Be brief." });
const session = new MemorySession();

await run(agent, "My name is Ana.", { session });
const result = await run(agent, "What is my name?", { session });
console.log(result.finalOutput);
```

## 23: How do you pass a session to a run in the OpenAI Agents SDK?

Pass it in the options object of `run()` as `session`. Use the same session object for every turn of the same conversation.

## 24: What is RunState in the OpenAI Agents SDK?

`RunState` is a snapshot of an agent run in progress. It holds the run's context, usage and any pending interruptions, such as tool calls that need approval. You can save it and restore it later, which is how a run survives a pause.

## 25: How do you save a RunState?

Call `toString()` on the state from the run result. The result is a string you can store in a database or a file. `JSON.stringify` on the state also works, as the SDK guide describes.

```js
const result = await run(agent, "Refund order 1182");
const saved = result.state.toString();
```

## 26: How do you restore a RunState?

Call `RunState.fromString` with the agent that started the run and the saved string. The agent is needed so the SDK can match the stored state to agent definitions. Then pass the restored state to `run()` to continue.

```js
import { RunState, run } from "@openai/agents";

const state = await RunState.fromString(agent, saved);
const resumed = await run(agent, state);
```

## 27: What is a session ID in the Claude Agent SDK?

A session ID is a UUID that names one stored conversation. The SDK gives it on the first message of a run and again on the result message. You save it and pass it back later to continue that same conversation.

## 28: What does the resume option do in the Claude Agent SDK?

`resume` takes a session ID and loads that session's history before the new prompt runs. The agent then has the earlier context. Use it when you need a specific past session, not just the latest one.

```js
for await (const message of query({
  prompt: "Now write the tests",
  options: { resume: savedSessionId },
})) {
  // handle messages
}
```

## 29: What does the continue option do in the Claude Agent SDK?

`continue: true` resumes the most recent session in the current directory without you tracking an ID. It is simple for an app that runs one conversation at a time. Use `resume` when several sessions can be active.

## 30: What is previous_response_id in the OpenAI Responses API?

It is a request field that names an earlier response. The server loads that response's stored context and adds the new input to it, so you do not resend the full history. Each response has an `id` you can save for this purpose.

```js
import OpenAI from "openai";

const client = new OpenAI();
const first = await client.responses.create({
  model: "gpt-4.1",
  input: "My name is Ana.",
});
const second = await client.responses.create({
  model: "gpt-4.1",
  input: "What is my name?",
  previous_response_id: first.id,
});
```

## 31: What does the store parameter do in the Responses API?

`store` controls whether OpenAI keeps the response on its servers so you can chain to it later. Stored responses are kept for a limited time, which the docs list as 30 days by default. If you set `store` to false, you cannot use that response as a `previous_response_id`.

## 32: What is a conversation in the OpenAI Conversations API?

A conversation is a durable object on OpenAI's side that holds the items of one conversation. You create it once, then pass its ID with each Responses API request. It is a different option from chaining with `previous_response_id`.

## 33: What are file checkpoints in the Claude Agent SDK?

File checkpoints are backups the SDK makes of files before the Write, Edit and NotebookEdit tools change them. Each prompt that starts a turn gets a checkpoint, and the user message UUID is the restore point. You turn them on with `enableFileCheckpointing`.

## 34: What does rewindFiles do?

`rewindFiles(uuid)` restores the files on disk to what they looked like at that checkpoint. It deletes files the agent created after that point and puts back the content of files it changed. You call it on the query object, not on the result.

## 35: Does rewindFiles roll back the conversation too?

No. The docs say it restores files only. The conversation history and context stay as they were, so the agent still remembers the change it made and can talk about it.

## 36: What is the replay-user-messages option for?

It makes the SDK send user messages back in the response stream. Those messages carry the UUIDs you need for file checkpoints. Without it, `message.uuid` is missing and you cannot pick a restore point.

```js
const options = {
  enableFileCheckpointing: true,
  extraArgs: { "replay-user-messages": null },
};
```

## 37: What is the difference between MemorySaver and PostgresSaver?

`MemorySaver` keeps checkpoints in RAM and loses them on restart. `PostgresSaver` writes checkpoints to a PostgreSQL database, so threads survive restarts and can be read by other workers. Both implement the same checkpointer interface, so the graph code does not change.

## 38: What does setup do on PostgresSaver?

`setup()` creates the tables the saver needs if they do not exist. Call it once before the first use, typically at startup or in a migration step. Skipping it leads to errors on the first save.

```js
import { PostgresSaver } from "@langchain/langgraph-checkpoint-postgres";

const checkpointer = PostgresSaver.fromConnString(process.env.DATABASE_URL);
await checkpointer.setup();
```

## 39: Why should agent state be serializable?

Checkpoints and session records are stored as bytes, often as JSON. Values such as functions, open sockets or class instances with hidden fields cannot be saved and loaded back correctly. Keep state to plain data: strings, numbers, booleans, arrays and plain objects.

## 40: Can you store a function in agent state?

You should not. A function cannot be stored in a database, and after a reload it is gone or points to old code. Store an ID or a name, then look up the function again in code when a node runs.

## 41: What is interrupt in LangGraph.js?

`interrupt(value)` pauses the graph inside a node and returns the value to the caller. The thread's state is saved, so the graph can wait for a human or an external system. Calling it needs a checkpointer.

```js
import { interrupt } from "@langchain/langgraph";

const approved = interrupt({ question: "Approve this refund?" });
```

## 42: How does a Command with resume continue a paused graph?

You call `invoke` again with `new Command({ resume: value })` and the same `thread_id`. The value becomes the return value of the `interrupt` call, and the node continues from there.

```js
import { Command } from "@langchain/langgraph";

await graph.invoke(new Command({ resume: true }), config);
```

## 43: What is a super-step in LangGraph.js?

A super-step is one round of execution in the graph, where all nodes that are ready run together. The checkpointer saves state at the boundary of each super-step. Resume and time travel work on those boundaries, not in the middle of a node.

## 44: What is the difference between in-memory and durable checkpoint storage?

In-memory storage is fast and simple but gone after a restart or a crash. Durable storage, such as PostgreSQL, keeps checkpoints across restarts and lets several workers share a thread. Choose durable storage for anything users depend on.

## 45: What is a checkpoint ID?

A checkpoint ID identifies one saved snapshot inside a thread. It appears in the `config` of a snapshot as `checkpoint_id`. Pass it back in a config to load or restore that exact snapshot.

## 46: Why keep agent state small?

Every checkpoint stores a copy of the state, so big values are copied again and again. A state that holds whole documents can make the database grow quickly and slow down reads. Store large content elsewhere and keep an ID or a short summary in the state.

## 47: What do you use the next field for after a pause?

`next` tells you which node will run when the graph resumes. If you show a review screen, you can display it so the reviewer knows what happens after their answer. An empty `next` means the run is finished.

## 48: How does the OpenAI Agents SDK show a pending approval?

When a tool needs approval, the run stops and returns interruptions on the result. You approve or reject each one on the state with methods such as `state.approve(interruption)`. Then you call `run()` with that state to continue.

## 49: What is message history in agent state?

It is the list of messages the model has seen in the thread, such as user turns, assistant turns and tool results. Frameworks often keep it as a reducer-managed array, so new messages are appended instead of replacing the list.

## 50: How do you start a new conversation with a clean state?

Use a new thread ID in LangGraph.js, or a new session object in the OpenAI Agents SDK. The old state stays saved, and the new run starts from an empty state. This is safer than trying to clear old data in place.

# Moderate Questions (51-100)

## 51: How would you model a chat agent's state with Annotation.Root?

Use one key for the messages and one for any counters the agent needs. Give the messages key a reducer that appends, so each node only returns the new messages.

```js
import { Annotation, StateGraph } from "@langchain/langgraph";

const ChatState = Annotation.Root({
  messages: Annotation({
    reducer: (current, update) => current.concat(update),
    default: () => [],
  }),
  toolCalls: Annotation({
    reducer: (current, update) => current + update,
    default: () => 0,
  }),
});

const builder = new StateGraph(ChatState);
```

## 52: How do you write a reducer that caps the length of a list?

Write a reducer that appends and then keeps only the last N items. This keeps a long chat from growing without limit inside the state. Decide the cap based on what the model needs, and keep a summary elsewhere if older turns still matter.

```js
const MAX_ITEMS = 50;

const cappedAppend = (current, update) => {
  const merged = current.concat(update);
  return merged.slice(-MAX_ITEMS);
};
```

## 53: What is MessagesAnnotation and when do you use it?

`MessagesAnnotation` is a prebuilt state definition for LangGraph.js with a `messages` key that already has the append reducer. Use it for chat agents that only need messages. Add your own keys with `Annotation.Root` when you need more.

## 54: How do you run the same graph for two users at the same time?

Give each user their own `thread_id`. The graph definition and the compiled checkpointer are shared, but each thread has its own saved state. Keep user IDs in the thread ID so you can find a user's threads later.

## 55: How do you resume a graph after a process restart with PostgresSaver?

Create the saver with the same database, call `setup()` once at startup, then call `invoke` or `getState` with the saved `thread_id`. The saver loads the latest checkpoint from PostgreSQL, so the new process does not need the old memory.

```js
const graph = builder.compile({ checkpointer });
const config = { configurable: { thread_id: savedThreadId } };
const snapshot = await graph.getState(config);
```

## 56: How do you create a PostgresSaver with a custom schema?

Pass a `schema` option to `fromConnString`. The default schema is `public`. Use a separate schema when the agent tables must not mix with your app tables.

```js
const checkpointer = PostgresSaver.fromConnString(process.env.DATABASE_URL, {
  schema: "agent_state",
});
await checkpointer.setup();
```

## 57: How does an interrupt pause a graph for human approval?

A node calls `interrupt()` with a payload that describes the decision. The graph saves the state, returns control to the caller, and waits. Nothing runs until someone resumes the thread.

```js
import { interrupt } from "@langchain/langgraph";

async function reviewNode(state) {
  const decision = interrupt({ action: "refund", amount: state.amount });
  return { approved: decision === "yes" };
}
```

## 58: How do you send the human answer back to an interrupted graph?

Call `invoke` with `new Command({ resume: answer })` and the same config. The value you pass becomes the return value of the `interrupt` call in the paused node.

## 59: What does updateState with asNode do?

The `asNode` argument makes the update behave as if the named node had written it. Reducers and the graph edges then act as they would after that node. Use it when a human edit should go through the same path as the node's normal output.

```js
await graph.updateState(config, { approved: true }, "reviewNode");
```

## 60: How do you rewind a thread to an earlier checkpoint?

Find the checkpoint in `getStateHistory`, then call `invoke(null, snapshot.config)` with that snapshot's config. The graph runs again from that checkpoint, and the newer checkpoints stay in the history.

```js
const history = [];
for await (const snapshot of graph.getStateHistory(config)) {
  history.push(snapshot);
}
const earlier = history[3];
const result = await graph.invoke(null, earlier.config);
```

## 61: How do you fork from a past checkpoint with changed state?

Pass the past snapshot's config to `updateState` with the new values. The call returns a config with a new `checkpoint_id`. Run `invoke(null, newConfig)` to continue the fork. The old branch is still there in the history.

```js
const past = history[3];
const forkConfig = await graph.updateState(past.config, { topic: "shipping" });
const result = await graph.invoke(null, forkConfig);
```

## 62: How do you find the checkpoint for a given step?

Iterate over `getStateHistory` and check `metadata.step` or the `next` field. Store the checkpoint ID when you need it later, because the list is in the order the graph saved it, not by name.

## 63: What does the metadata field on a snapshot hold?

It records how the checkpoint was made, such as the step number, the source (input, loop or update) and the writes that produced it. Use it for debugging and for finding a checkpoint by step. Do not rely on it for business logic.

## 64: What is the parentConfig field for?

`parentConfig` points to the checkpoint that came before this one. You can follow it to walk back through the chain of a branch. It helps you draw the history tree when a thread has forks.

## 65: How does the OpenAI Agents SDK session store items?

A session stores the conversation items as a list, such as user messages, model output and tool calls. Before each run, the SDK reads the list and adds it to the input. After the run, it writes the new items back. Your code only passes the session object.

## 66: How do you approve a tool call that paused an OpenAI Agents run?

Read `result.interruptions` to get the pending tool calls. For each one you want to allow, call `state.approve(interruption)`. For a call you want to block, call `state.reject(interruption)`. Then resume the run with the same state.

```js
const result = await run(agent, "Delete the old invoices");
for (const interruption of result.interruptions) {
  result.state.approve(interruption);
}
const finished = await run(agent, result.state);
```

## 67: How do you save a RunState that has a pending approval and resume it later?

Call `result.state.toString()` right after the run pauses and store the string with the thread ID. Later, load the string, restore it with `RunState.fromString(agent, saved)`, approve or reject the pending calls, and pass the state to `run()`. The state keeps the pending calls, so the tool call runs only after the approval.

## 68: Why must you pass the same agent to RunState.fromString?

The serialized state records the agent names and their structure, not the code. The SDK needs the live agent object to match those records and rebuild the run. If the agent definition changed a lot, the restore can fail, so keep agent names and tool names stable.

## 69: Why do agent names need to be unique for RunState serialization?

When agents hand off or call each other as tools, the SDK uses names to tell them apart in the saved state. Two agents with the same name make that lookup ambiguous. The SDK raises an error during serialization or restore when it finds duplicates, so give every agent a unique name.

## 70: How do you resume a specific Claude Agent SDK session by ID?

Save the session ID from the run, then pass it as `resume` in the options of a new `query()` call with the new prompt. The SDK loads the stored history for that session. Use this when you cannot rely on `continue` because several sessions exist.

```js
const next = query({
  prompt: "Add error handling to the parser",
  options: { resume: sessionId, allowedTools: ["Read", "Edit"] },
});
```

## 71: How do you capture the session ID in the Claude Agent SDK?

In TypeScript, read `session_id` from the system init message, which arrives first. The result message also has `session_id`, and it is present even when the run ended with an error. Save the value as soon as you see it.

```js
let sessionId;
for await (const message of query({ prompt: "Read the README" })) {
  if ("session_id" in message && !sessionId) sessionId = message.session_id;
}
```

## 72: How do you fork a Claude Agent SDK session?

Pass `resume` with the original session ID and set `forkSession: true`. The SDK creates a new session that starts with a copy of the history. The original session is not changed, so you can resume it on another path later.

## 73: How do you turn on file checkpointing and capture the restore points?

Set `enableFileCheckpointing: true` and `extraArgs: { "replay-user-messages": null }` in the options. While you read the stream, keep the UUID of the first user message, which is the checkpoint for that prompt.

```js
let checkpointId;
for await (const message of query({
  prompt: "Refactor the auth module",
  options: {
    enableFileCheckpointing: true,
    permissionMode: "acceptEdits",
    extraArgs: { "replay-user-messages": null },
  },
})) {
  if (message.type === "user" && message.uuid && !checkpointId) {
    checkpointId = message.uuid;
  }
}
```

## 74: How do you rewind files after the stream has finished?

Resume the session with an empty prompt, turn on `enableFileCheckpointing` again on that call, and call `rewindFiles(checkpointId)` on the new query object inside its loop. The first call's connection is closed when its stream ends, so you need a new one.

```js
const rewind = query({
  prompt: "",
  options: { resume: sessionId, enableFileCheckpointing: true },
});
for await (const message of rewind) {
  await rewind.rewindFiles(checkpointId);
  break;
}
```

## 75: What causes the "ProcessTransport is not ready for writing" error?

It happens when you call `rewindFiles()` after the loop over the response has finished. The connection to the CLI process closes at the end of the loop. The fix is to resume the session with an empty prompt and rewind from that new query.

## 76: How do you use previous_response_id in Node.js?

Save the `id` of each response and pass it as `previous_response_id` in the next request. The server adds the stored context, so you send only the new input. Keep the stored IDs with the user or thread that owns them.

```js
const next = await client.responses.create({
  model: "gpt-4.1",
  input: "Summarize that in one line.",
  previous_response_id: lastResponseId,
});
```

## 77: How do you use the Conversations API in Node.js?

Create a conversation once, then pass its `id` as `conversation` on each Responses API call. The conversation keeps the items for you, and you keep the conversation ID with your user record.

```js
const conversation = await client.conversations.create();

const reply = await client.responses.create({
  model: "gpt-4.1",
  input: "What did we talk about first?",
  conversation: conversation.id,
});
```

## 78: Does previous_response_id reduce input token charges?

No. The OpenAI docs say that even with chaining, the earlier input in the chain is billed as input tokens. The saving is in the code you write, since you do not resend the history. Plan your token budget as if the full history were sent each time.

## 79: What should you do when a previous_response_id can no longer be used?

Catch the error, then send a new request with no `previous_response_id`. Include the messages you need in the input, such as a short summary and the recent turns. Save the new response ID so the chain can start again.

## 80: How do you choose between previous_response_id and a conversation object?

Use `previous_response_id` when a chain of responses is enough and you want simple per-response IDs. Use a conversation object when the same conversation should be shared across jobs, devices or days. Do not mix them in one request without checking the current docs, since combining them has caused errors.

## 81: How would you store your own agent state in Redis with an expiry?

Serialize the state to JSON, store it under a key that includes the thread ID, and set a TTL with the `EX` option. The TTL stops old sessions from piling up. Load and save the whole value in one step, and handle a missing key as a new thread.

```js
import Redis from "ioredis";

const redis = new Redis(process.env.REDIS_URL);
const key = `agent:state:${threadId}`;

await redis.set(key, JSON.stringify(state), "EX", 60 * 60 * 24);
const raw = await redis.get(key);
const loaded = raw ? JSON.parse(raw) : { messages: [] };
```

## 82: How do you store agent state in a Postgres table without a checkpoint package?

Create a table with a thread ID, a version number, a `jsonb` column for the state and an `updated_at` timestamp. Insert a new row for each saved step, or update the row in place when you do not need history. Read the latest row by thread ID.

## 83: How do you version saved agent state?

Add a `schemaVersion` field to every saved state. When you load a state, check the version and run a migration function if it is old. This keeps the code that reads the state in one place.

## 84: What is a schema migration for saved agent state?

It is a change that converts saved state from an old shape to the new one, such as renaming a key or splitting a field. Old checkpoints or sessions still hold the old shape, so the code that reads them must handle both. Plan the migration before you deploy the new shape.

## 85: How do you migrate old state when you rename a key?

Keep reading the old key for a while. When you load a state that has the old name, copy the value to the new name and drop the old one. Write the state back on the next save, so the migration happens gradually.

```js
function migrate(state) {
  if (state.userQuery && !state.query) {
    return { ...state, query: state.userQuery, userQuery: undefined };
  }
  return state;
}
```

## 86: What goes wrong when a reducer changes for old checkpoints?

Old checkpoints hold values that were merged with the old reducer. If the new reducer merges them differently, replaying those checkpoints gives different results. Keep the old behavior for old threads, or run a one-time migration that rewrites the stored values.

## 87: How do you stop two requests from changing the same thread at the same time?

Take a lock keyed by the thread ID before you start a run. A Redis lock with a short TTL works, or a row lock in Postgres. Release the lock when the run pauses or ends, and make the second request wait or return a clear error.

## 88: What goes wrong when two runs write to the same thread at once?

Both runs read the same latest checkpoint and write their own steps. The history then has two branches, and the user may see one run's changes replace the other's. Put a queue or lock in front of each thread so only one run writes at a time.

## 89: How do you prune old checkpoints?

Decide how long to keep history, then delete rows older than that date for each thread. Keep the latest checkpoint of every active thread. Run the job during quiet hours and check that the threads you still use can resume after the cleanup.

## 90: How do you test graph state transitions with MemorySaver?

Compile the graph with `new MemorySaver()` in the test, run a few inputs on a test thread ID, and check `getState` after each run. Because each test uses a new thread ID, tests do not share state. Use a real database saver in a separate integration test.

## 91: How do you log state changes for debugging?

Iterate over `getStateHistory` for a thread and print each step's `metadata` and the changed keys. Store the log with the thread ID and timestamp. Avoid logging full messages or user data without redaction.

## 92: Why avoid storing large objects in agent state?

Each checkpoint copies the state, so a large object is saved over and over. A 2 MB document stored in state across 40 steps is about 80 MB of rows for one thread. Store the document in object storage and keep a reference in the state.

## 93: How do you keep API keys out of checkpointed state?

Never put keys in the state. Read them from environment variables or a secret manager inside the code that calls the API. If a key reaches a state by mistake, rotate it, since saved checkpoints and sessions are kept.

## 94: What should you know about nodes that re-run after an interrupt?

When the graph resumes, the interrupted node runs again from its start. Code before the `interrupt()` call runs a second time. Keep side effects such as sending email or charging a card after the interrupt, or guard them with a check that the work was not done.

## 95: How does time travel interact with side effects?

Time travel re-runs nodes, so calls to external services run again. A payment or an email sent in an earlier step is not undone by rewinding the state. Use idempotency keys for external calls and record which ones already happened.

## 96: How do you handle tool results when you replay a thread?

Store the tool outputs in the state, so replay uses the saved output rather than calling the tool again. If the tool must run again, make sure the old output is replaced, not appended twice. Check the message list after the replay to confirm it has no duplicate results.

## 97: How do you show users a list of past runs from checkpoints?

Store a small index row per thread with a title, last update time and status. Update that row on each run, and read it to build the list. Use `getStateHistory` only when you need the detail for one thread.

## 98: How do you compare two forks of a thread?

Load the final state of each fork with `getState` using each fork's config. Diff the values key by key, and show the differences, such as the answers or the approvals. Keep both forks until the user picks one.

## 99: How do you resume a Claude Agent SDK session after it stopped at a turn limit?

Catch the error that the SDK raises after the error result. Read the session ID from the result, then call `query()` with `resume` and a higher limit, such as `maxTurns`. The agent keeps its full context from the first run.

## 100: How do you choose a state store for a small internal tool?

Start with a database you already run, such as PostgreSQL, and a checkpointer or a table you control. Use in-memory state only for tests. The best choice depends on how long threads must last, how many workers run, and who needs to read the state.

# Advanced Questions (101-150)

## 101: How does LangGraph.js store channel values for each checkpoint?

Each state key is a channel with its own value and version number. A checkpoint records the channel values and the versions at that point, along with which nodes have seen each version. The graph compares versions to decide which nodes must run next, so a checkpoint is more than a copy of the state object.

## 102: How do pending writes work when a node fails in the middle of a step?

When one node in a parallel step fails, the writes of the nodes that already finished are saved as pending writes. On the next run, the graph uses those saved writes and re-runs only the work that did not finish. This means a failed step does not repeat the work of its successful siblings.

## 103: How does a checkpoint relate to a super-step with parallel branches?

A super-step can run several nodes at once, and the checkpoint is saved once the whole round finishes. You cannot resume between the parallel nodes of one round. Time travel points are the boundaries between rounds, so plan your state so each round has a clear result.

## 104: How would you write a custom checkpointer for LangGraph.js?

Extend `BaseCheckpointSaver` and implement the methods the graph calls to save a checkpoint, save pending writes, and load a checkpoint or a list of them. Store the data in a table keyed by thread ID, checkpoint namespace and checkpoint ID. Test it against the same scenarios you run for MemorySaver, including resume and fork.

## 105: What must a custom checkpointer store?

It must keep the checkpoint data, the metadata, the parent checkpoint ID and the pending writes. Missing any of these breaks resume, time travel or forking. Keep the storage format versioned, so future changes to the checkpoint shape can be read.

## 106: How do serializers affect checkpoint compatibility?

A checkpoint is stored in the format the serializer writes. If you change how dates, binary values or class instances are serialized, older checkpoints may not load. Pin the serializer version for a deployment and test that an old checkpoint still loads before you upgrade.

## 107: How does checkpointing work with subgraphs?

A subgraph can use its own checkpointer, or it can inherit the parent's. When it has its own, its steps are saved on their own thread namespace and you can resume it directly. When it does not, its steps belong to the parent's checkpoints.

## 108: How do you time travel into a subgraph?

Subgraph checkpoints have their own namespace, shown in the config as `checkpoint_ns`. Pick the snapshot in the subgraph's history and invoke with that config. If the subgraph has no checkpointer of its own, time travel from before the subgraph re-runs the whole subgraph.

## 109: Why can't you time travel to a point between nodes in a default subgraph?

A default subgraph does not save checkpoints between its nodes, so there is no saved point to jump to. The graph can only restore the boundaries that were saved. Give the subgraph its own checkpointer if you need finer points.

## 110: How do you handle cycles and the recursion limit in a checkpointed graph?

Loops save a checkpoint per step, so a long loop grows the history quickly. The recursion limit stops runaway loops, and it is set in the run config. Store a loop counter in state, and stop the loop with a clear condition, so a stuck agent does not write thousands of checkpoints.

## 111: How do you design state so that parallel nodes do not conflict?

Give each parallel node its own key, or give shared keys a reducer that can merge the results in any order. Avoid having two nodes replace the same scalar value in one round, because the winner depends on order. Keep the write set of each node small and clear.

## 112: How do reducers behave when two parallel nodes write the same key?

The reducer is called for each write, so the result depends on the reducer. An append reducer keeps both values, but their order can vary. A replace reducer without a reducer keeps only one value. Design reducers to be order-independent when the writes can happen in parallel.

## 113: How would you build an audit trail of state changes from checkpoints?

Read the history for each thread and record each step's time, node, changed keys and actor into an audit table. Keep the actor for human updates, such as the user ID that made an `updateState` call. The audit table is a copy, so it can outlive the checkpoints when you prune them.

## 114: How do you encrypt checkpoint data at rest?

Use database encryption for the whole database, such as disk encryption or a managed service with encryption on. For field-level protection, encrypt sensitive values inside the state before they are saved, and decrypt them in the node that needs them. Keep the key in a secret manager, not in the state.

## 115: How do you enforce tenant isolation with thread IDs?

Build the thread ID from the tenant ID and the thread ID, and check the tenant on every read. Never accept a raw thread ID from the client without checking that it belongs to the caller. Add a row-level policy in the database if the storage is shared.

## 116: How do you stop a user from reading another user's thread by guessing its ID?

Use random IDs that are hard to guess, such as UUIDv4 values, and store a mapping from the user to the thread. Check the owner on every request, not just when the thread is created. A guessable ID with no ownership check is a data leak.

## 117: What are the failure modes when a checkpoint write fails halfway?

A failed write can leave the state at the previous checkpoint, which is safe, or leave a partial set of pending writes, which the saver should reject. Make sure the saver writes the checkpoint and its writes in one transaction. Retry the step on failure rather than assuming the write happened.

## 118: How do you scale a checkpointer across many workers?

Let any worker load and save any thread, since the state lives in the database. Use a lock per thread so two workers do not write the same thread at once. Watch database connections and table size, because each step adds rows.

## 119: How do you pick checkpoint granularity for a long-running agent?

Checkpoint at each step that has a real cost or a side effect, such as after a tool call that charges money. Fewer checkpoints mean less storage but more repeated work after a failure. Decide it per workflow, and measure the cost of replay.

## 120: How do you migrate state when a reducer changes across a live fleet?

Deploy the code that can read both the old and new behavior first. Then switch the reducer once every worker runs that code. Keep a version on each thread so old threads keep the old behavior until a migration rewrites them.

## 121: How do you change state keys without breaking threads that are in flight?

Add new keys with defaults so old checkpoints load without them. Keep old keys as readable fields until no active thread uses them, and remove them in a later release. Avoid renaming and retyping keys in one deploy.

## 122: How does the OpenAI Agents SDK keep RunState compatible across versions?

The serialized RunState carries a schema version. When the schema changes, the SDK increments the version, and it can reject data it does not know. Treat the stored string like a file format, and test a restore after each SDK upgrade.

## 123: What happens when you restore a RunState saved by an older SDK version?

It may work if the version is still supported, or the restore may fail with a version error. The safe approach is to finish or drain in-flight runs before upgrading. For long-lived pauses, store the SDK version with each saved state so you know what to expect.

## 124: How do you restore a RunState with a new context object?

Use the restore call that takes a context, rather than the plain `fromString`, when the run needs fresh values such as a new user session or new credentials. The SDK docs describe a `fromStringWithContext` variant for this case. Check the current reference for the exact name and signature before you rely on it.

## 125: How do you keep secrets such as tracing keys out of a serialized RunState?

Check the SDK's defaults and options for the serializer before you save the string. Do not put credentials in the context or in tool arguments, since those can end up in the saved state. Treat the stored string as sensitive, and encrypt it at rest.

## 126: How do you keep tool arguments from leaking through a saved RunState?

A RunState holds the pending tool call, which includes its arguments. If the arguments contain personal data, the saved string contains that data too. Encrypt the stored state, keep its access tight, and delete it when the approval is done.

## 127: How do you resume a RunState on another machine?

Save the serialized string in a shared store, such as a database, and make sure the new machine has the same agent definitions and tool names. Load the string with `RunState.fromString` and the agent, then continue. Check that the tool code does not depend on files that exist only on the first machine.

## 128: How do you stop two workers from resuming the same RunState?

Use a compare-and-set on the stored row, such as a version column, so only one worker can take the state at a time. Mark the state as claimed before the run continues, and release the claim when the run pauses or ends. Without this, two workers can run the same tool call twice.

## 129: How do you make tool calls safe to repeat after an interruption?

Give each external action an idempotency key based on the run ID and the call ID. The external service then returns the old result when the same key comes back. Store the result in the state after the call succeeds, so the next resume can skip the call.

## 130: What are the trade-offs between server-side state and client-side state in the Responses API?

Server-side state with `previous_response_id` or a conversation keeps requests small and lets you chain easily. The cost is that your data lives on the provider's side for a set time, and you depend on that storage working. Client-side state gives you full control and portability, but you must send the history on every request and manage its size.

## 131: How do you handle Responses API conversation state when a tool call fails?

Send the failed tool output back as a tool result item, with the error text, so the model can react. Do not leave a tool call without a result, since the next request may be rejected. Keep the response ID for the successful turn, and retry the failed step from there.

## 132: How do you branch a Claude session and keep file state consistent?

Fork the session to get a new conversation, and use file checkpoints to restore the files to the point where the branch started. Forking copies the history but not the files, so the two sessions share one working directory unless you separate them. Use separate working copies or git branches for branches that edit code.

## 133: Why does rewindFiles not undo Bash side effects, and what do you do about it?

The checkpoints track only the files changed by Write, Edit and NotebookEdit. A Bash command such as `sed -i` or a `mv` in the main conversation can change files that are not tracked. Run risky commands under version control, such as git, so you can revert the rest.

## 134: How do you combine git commits with file checkpoints?

Commit the working tree before a risky step, then use `rewindFiles` for quick undo during the session. Use git to cover what the checkpoints miss, such as Bash output, new directories and subagent edits. Record the commit hash with the checkpoint so you can find it later.

## 135: How do you build a safe-checkpoint pattern before a risky refactor?

Store the UUID of the last safe user message, update it after each turn that passed your checks, and rewind to it when a check fails. Use a validation step, such as tests, to decide whether the turn was safe. Keep only the latest safe checkpoint so the logic stays simple.

## 136: What happens to file rewinds when a subagent edited files?

Subagent edits are not tracked, so a rewind does not undo them, except in files the main conversation had already edited with a tool. Use git or copy the files before the subagent starts. If you rely on rewinds, keep the risky edits in the main conversation.

## 137: How would you design the state for a multi-agent system with handoffs?

Keep a small shared state with the task, the decisions made and the artifacts produced. Give each agent its own key for working notes, so agents do not overwrite each other. Use unique agent names, since serialization depends on them, and version the shape from the start.

## 138: How do LangGraph checkpoints, OpenAI RunState and Claude sessions compare?

LangGraph saves a checkpoint after every step, keyed by thread and checkpoint ID, and supports fork and time travel on any saved point. The OpenAI Agents SDK saves a RunState that is mainly useful for pauses and approvals, plus sessions for conversation items. Claude sessions save the conversation and can resume or fork, and file checkpoints cover the files only.

## 139: How do you test a time travel flow from start to end?

Run a thread through three steps with MemorySaver, pick the second checkpoint from `getStateHistory`, fork with an update, and run the fork to the end. Assert the forked state, then check that the original thread still has its old values. Repeat the test with PostgresSaver in CI.

## 140: How do you debug a state that looks wrong after a resume?

Read the history for the thread and find the first snapshot where the value went wrong. Check the reducer for that key and the node that wrote it. Look for a second run on the same thread, since two writers can leave a mixed history.

## 141: How do you handle a deletion request under a data retention rule?

Find every place the user's state is saved, including checkpoints, pending writes, sessions, RunState strings, audit logs and backups. Delete or anonymize those rows by thread ID, and record that the deletion ran. Check that backups expire on a known schedule.

## 142: How do you handle a checkpoint that refers to a tool that no longer exists?

Catch the error when the state is loaded or when the node runs, and return a clear message to the user. Keep a list of retired tools and map them to replacements in the code that resumes the thread. For RunState, the serialized agent must still match, so plan the tool rename before the restore.

## 143: How do you move from MemorySaver to PostgresSaver in production?

Create the PostgresSaver tables in a migration, run the new code in a shadow mode with a test thread, and switch the compile call for new threads first. In-flight threads on MemorySaver are lost on restart, so accept that or drain them before the switch. Monitor table growth and latency after the change.

## 144: How do you measure checkpoint size and cost?

Sum the stored bytes per thread, using the size of the checkpoint rows or a JSON size of each state. Track the number of checkpoints per thread and the growth per day. Use these numbers to choose which keys to move out of state and how often to prune.

## 145: How do you build an undo button in a chat agent using state history?

Each user turn records the checkpoint ID after the turn ends. Undo asks for the checkpoint before the last user turn, then runs the graph with `invoke(null, config)` from that snapshot. The UI shows the restored messages and keeps the newer checkpoints in the history.

## 146: How do you show a diff between two checkpoints?

Load the values of both snapshots and compare the keys one by one. For message lists, compare by message ID or position, and show added and removed items. Keep the diff code outside the graph so it does not affect the state.

## 147: How do you avoid write amplification when you store full message lists at each step?

Store only the new messages in each checkpoint by using an append reducer, and keep the full list in a view built on read. For long threads, store a summary checkpoint every N turns and drop old raw messages from the active state. Measure the row size before and after to confirm the change helps.

## 148: How do you handle a run that is interrupted in the middle of streaming tokens?

Partial output is not a step, so the checkpoint does not hold it. Save the streamed text in a separate record as it arrives, mark it as partial, and let the UI show it. On resume, decide whether to keep the partial text or start the step again, and make the choice explicit in the code.

## 149: How do you choose between LangGraph checkpoints, OpenAI RunState and Claude sessions for a new product?

Use LangGraph when you own the graph and need step-level saves, fork and time travel across many nodes. Use the OpenAI Agents SDK when your agent runs on OpenAI models and needs sessions and approvals. Use the Claude Agent SDK for coding agents that edit files and need resume, fork and file rewinds. Pick the one whose save points match the points where your product must pause or restart.

## 150: How would you design state for a support agent that pauses for refunds, survives deploys, and lets a human rewind?

Store the conversation and the refund request as state keys with reducers that append. Use a PostgreSQL checkpointer keyed by a random thread ID that belongs to the customer, and call `interrupt()` before the refund node. The support tool resumes with a `Command` after the human decision, and the rewind button uses `getStateHistory` to fork from a past checkpoint, with an idempotency key on the refund call so a replay cannot charge twice.
