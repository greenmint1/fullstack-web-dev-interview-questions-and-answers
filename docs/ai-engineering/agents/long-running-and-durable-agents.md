# Long-Running and Durable Agents Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The Temporal answers target the Temporal TypeScript SDK 1.x packages (`@temporalio/client`, `@temporalio/worker`, `@temporalio/workflow`, `@temporalio/activity`). The Inngest answers target the `inngest` TypeScript SDK (v4 call shape, with v3 differences noted where they matter) and `@inngest/agent-kit`. Restate, DBOS, Trigger.dev and Vercel Workflow are covered briefly.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a long-running agent?](#1-what-is-a-long-running-agent)
- [2: What goes wrong when an agent run lives only in memory?](#2-what-goes-wrong-when-an-agent-run-lives-only-in-memory)
- [3: What is durable execution?](#3-what-is-durable-execution)
- [4: What is the difference between a workflow and an activity in Temporal?](#4-what-is-the-difference-between-a-workflow-and-an-activity-in-temporal)
- [5: What is a Temporal Worker?](#5-what-is-a-temporal-worker)
- [6: What is a Workflow Execution in Temporal?](#6-what-is-a-workflow-execution-in-temporal)
- [7: How do you call an activity from a workflow?](#7-how-do-you-call-an-activity-from-a-workflow)
- [8: What does startToCloseTimeout mean for an activity?](#8-what-does-starttoclosetimeout-mean-for-an-activity)
- [9: What is a retry policy in Temporal?](#9-what-is-a-retry-policy-in-temporal)
- [10: What is a non-retryable error?](#10-what-is-a-non-retryable-error)
- [11: What is a signal in Temporal?](#11-what-is-a-signal-in-temporal)
- [12: What is a query in Temporal?](#12-what-is-a-query-in-temporal)
- [13: How does a query differ from a signal?](#13-how-does-a-query-differ-from-a-signal)
- [14: What is a Temporal Update?](#14-what-is-a-temporal-update)
- [15: How do you wait for a human approval in a Temporal workflow?](#15-how-do-you-wait-for-a-human-approval-in-a-temporal-workflow)
- [16: What does sleep do in Temporal workflow code?](#16-what-does-sleep-do-in-temporal-workflow-code)
- [17: What is Inngest?](#17-what-is-inngest)
- [18: How do you define an Inngest function?](#18-how-do-you-define-an-inngest-function)
- [19: What does step.run do in Inngest?](#19-what-does-steprun-do-in-inngest)
- [20: What does step.sleep do in Inngest?](#20-what-does-stepsleep-do-in-inngest)
- [21: What does step.waitForEvent return?](#21-what-does-stepwaitforevent-return)
- [22: What is an event in Inngest?](#22-what-is-an-event-in-inngest)
- [23: What is AgentKit?](#23-what-is-agentkit)
- [24: What is idempotency and why do agents need it?](#24-what-is-idempotency-and-why-do-agents-need-it)
- [25: Why can a retry be harmful for an agent?](#25-why-can-a-retry-be-harmful-for-an-agent)
- [26: What is a durable timer?](#26-what-is-a-durable-timer)
- [27: What is replay?](#27-what-is-replay)
- [28: Why must Temporal workflow code be deterministic?](#28-why-must-temporal-workflow-code-be-deterministic)
- [29: What is a Workflow Id?](#29-what-is-a-workflow-id)
- [30: How is a Run Id different from a Workflow Id?](#30-how-is-a-run-id-different-from-a-workflow-id)
- [31: What is a Task Queue?](#31-what-is-a-task-queue)
- [32: What is an Event History?](#32-what-is-an-event-history)
- [33: How do you start a Temporal workflow from Node.js?](#33-how-do-you-start-a-temporal-workflow-from-nodejs)
- [34: How do you send a signal to a running workflow?](#34-how-do-you-send-a-signal-to-a-running-workflow)
- [35: What is a heartbeat in a Temporal activity?](#35-what-is-a-heartbeat-in-a-temporal-activity)
- [36: What is Continue-As-New in simple terms?](#36-what-is-continue-as-new-in-simple-terms)
- [37: What does step.run return, and when does it run again in Inngest?](#37-what-does-steprun-return-and-when-does-it-run-again-in-inngest)
- [38: Why must Inngest step ids be unique?](#38-why-must-inngest-step-ids-be-unique)
- [39: What is the retries option in Inngest?](#39-what-is-the-retries-option-in-inngest)
- [40: What is Restate?](#40-what-is-restate)
- [41: What is DBOS?](#41-what-is-dbos)
- [42: What is Trigger.dev?](#42-what-is-triggerdev)
- [43: What is Vercel Workflow?](#43-what-is-vercel-workflow)
- [44: What is a tool call in an agent?](#44-what-is-a-tool-call-in-an-agent)
- [45: Why should tool calls run inside a step or an activity?](#45-why-should-tool-calls-run-inside-a-step-or-an-activity)
- [46: What is the difference between a cron job and a durable workflow?](#46-what-is-the-difference-between-a-cron-job-and-a-durable-workflow)
- [47: What is a timeout in a workflow compared with an activity?](#47-what-is-a-timeout-in-a-workflow-compared-with-an-activity)
- [48: What does it mean for a workflow to be paused?](#48-what-does-it-mean-for-a-workflow-to-be-paused)
- [49: Why should agent state live outside process memory?](#49-why-should-agent-state-live-outside-process-memory)
- [50: What is a reasonable first design for a durable agent?](#50-what-is-a-reasonable-first-design-for-a-durable-agent)

### Moderate Questions (51-100)

- [51: How do you split a research agent between workflow code and activities?](#51-how-do-you-split-a-research-agent-between-workflow-code-and-activities)
- [52: How do you handle large tool outputs between activities?](#52-how-do-you-handle-large-tool-outputs-between-activities)
- [53: What happens if a Worker crashes in the middle of an activity?](#53-what-happens-if-a-worker-crashes-in-the-middle-of-an-activity)
- [54: What is the difference between at-least-once and exactly-once for agent actions?](#54-what-is-the-difference-between-at-least-once-and-exactly-once-for-agent-actions)
- [55: How do you make a model call safe to retry?](#55-how-do-you-make-a-model-call-safe-to-retry)
- [56: How do you use heartbeats with a long streaming model call?](#56-how-do-you-use-heartbeats-with-a-long-streaming-model-call)
- [57: What is scheduleToStartTimeout and when does it matter?](#57-what-is-scheduletostarttimeout-and-when-does-it-matter)
- [58: How do you cancel a running agent workflow?](#58-how-do-you-cancel-a-running-agent-workflow)
- [59: How do you clean up when a workflow is cancelled?](#59-how-do-you-clean-up-when-a-workflow-is-cancelled)
- [60: How do you add an approval gate with a timeout?](#60-how-do-you-add-an-approval-gate-with-a-timeout)
- [61: How do you show streaming progress from a durable agent to a UI?](#61-how-do-you-show-streaming-progress-from-a-durable-agent-to-a-ui)
- [62: How do you use a query to show agent progress?](#62-how-do-you-use-a-query-to-show-agent-progress)
- [63: When should you use an Update instead of a signal?](#63-when-should-you-use-an-update-instead-of-a-signal)
- [64: How do you validate an Update input?](#64-how-do-you-validate-an-update-input)
- [65: How does the client call an Update and get the result?](#65-how-does-the-client-call-an-update-and-get-the-result)
- [66: Why does the Update id matter?](#66-why-does-the-update-id-matter)
- [67: How do you use different retry policies for different tools?](#67-how-do-you-use-different-retry-policies-for-different-tools)
- [68: How do you stop retries for a bad tool input?](#68-how-do-you-stop-retries-for-a-bad-tool-input)
- [69: How should a model provider rate-limit error be handled?](#69-how-should-a-model-provider-rate-limit-error-be-handled)
- [70: How do you run many tool calls in parallel in a workflow?](#70-how-do-you-run-many-tool-calls-in-parallel-in-a-workflow)
- [71: How do you limit concurrency across many agent workflows?](#71-how-do-you-limit-concurrency-across-many-agent-workflows)
- [72: What are child workflows and when should an agent use one?](#72-what-are-child-workflows-and-when-should-an-agent-use-one)
- [73: How do you keep a long agent run from growing the Event History forever?](#73-how-do-you-keep-a-long-agent-run-from-growing-the-event-history-forever)
- [74: What state should you carry into a Continue-As-New?](#74-what-state-should-you-carry-into-a-continue-as-new)
- [75: What does continueAsNewSuggested mean?](#75-what-does-continueasnewsuggested-mean)
- [76: What are the Event History size limits, and why do they matter for agents?](#76-what-are-the-event-history-size-limits-and-why-do-they-matter-for-agents)
- [77: How do you keep workflow input and activity results under the size limit?](#77-how-do-you-keep-workflow-input-and-activity-results-under-the-size-limit)
- [78: What does patched do in Temporal?](#78-what-does-patched-do-in-temporal)
- [79: How do you roll out a workflow change while old runs are still active?](#79-how-do-you-roll-out-a-workflow-change-while-old-runs-are-still-active)
- [80: What is Worker Versioning in Temporal?](#80-what-is-worker-versioning-in-temporal)
- [81: How do you test a Temporal workflow in Node.js?](#81-how-do-you-test-a-temporal-workflow-in-nodejs)
- [82: How do you make sure a step runs only once in an Inngest function?](#82-how-do-you-make-sure-a-step-runs-only-once-in-an-inngest-function)
- [83: How does step.waitForEvent match an event?](#83-how-does-stepwaitforevent-match-an-event)
- [84: How do you fan out work in Inngest?](#84-how-do-you-fan-out-work-in-inngest)
- [85: How do you call another Inngest function and get its result?](#85-how-do-you-call-another-inngest-function-and-get-its-result)
- [86: How do you limit concurrency in Inngest?](#86-how-do-you-limit-concurrency-in-inngest)
- [87: How do you throttle a function in Inngest?](#87-how-do-you-throttle-a-function-in-inngest)
- [88: How do you test an Inngest function locally?](#88-how-do-you-test-an-inngest-function-locally)
- [89: How do you choose between Temporal and Inngest for a long agent?](#89-how-do-you-choose-between-temporal-and-inngest-for-a-long-agent)
- [90: How do you model an agent loop with tool calls as steps in AgentKit?](#90-how-do-you-model-an-agent-loop-with-tool-calls-as-steps-in-agentkit)
- [91: What happens to saved work when a step fails halfway?](#91-what-happens-to-saved-work-when-a-step-fails-halfway)
- [92: How do you handle a timeout on a human approval in Inngest?](#92-how-do-you-handle-a-timeout-on-a-human-approval-in-inngest)
- [93: How do you use NonRetriableError in Inngest?](#93-how-do-you-use-nonretriableerror-in-inngest)
- [94: Where should random values and dates go in Inngest code?](#94-where-should-random-values-and-dates-go-in-inngest-code)
- [95: How do Trigger.dev waits compare with Temporal sleep and signals?](#95-how-do-triggerdev-waits-compare-with-temporal-sleep-and-signals)
- [96: What are the trade-offs of using a Postgres table as the agent state store?](#96-what-are-the-trade-offs-of-using-a-postgres-table-as-the-agent-state-store)
- [97: How do you observe a running durable agent?](#97-how-do-you-observe-a-running-durable-agent)
- [98: What is the difference between run timeout and execution timeout in Temporal?](#98-what-is-the-difference-between-run-timeout-and-execution-timeout-in-temporal)
- [99: How do you keep secrets out of workflow inputs and history?](#99-how-do-you-keep-secrets-out-of-workflow-inputs-and-history)
- [100: How do you choose a heartbeat timeout?](#100-how-do-you-choose-a-heartbeat-timeout)

### Advanced Questions (101-150)

- [101: How does Temporal replay rebuild workflow state?](#101-how-does-temporal-replay-rebuild-workflow-state)
- [102: What is a sticky queue and why does it matter?](#102-what-is-a-sticky-queue-and-why-does-it-matter)
- [103: What is a nondeterminism error and how do you debug it?](#103-what-is-a-nondeterminism-error-and-how-do-you-debug-it)
- [104: What is a workflow task and how is it different from an activity task?](#104-what-is-a-workflow-task-and-how-is-it-different-from-an-activity-task)
- [105: How does Temporal order signals and updates?](#105-how-does-temporal-order-signals-and-updates)
- [106: Why can an Update handler be async while the main workflow must stay deterministic?](#106-why-can-an-update-handler-be-async-while-the-main-workflow-must-stay-deterministic)
- [107: How do you build a saga with compensations for agent actions?](#107-how-do-you-build-a-saga-with-compensations-for-agent-actions)
- [108: How would you orchestrate many sub-agents with child workflows?](#108-how-would-you-orchestrate-many-sub-agents-with-child-workflows)
- [109: How do you keep an agent that runs for weeks from growing its history?](#109-how-do-you-keep-an-agent-that-runs-for-weeks-from-growing-its-history)
- [110: How do you avoid losing signals during Continue-As-New?](#110-how-do-you-avoid-losing-signals-during-continue-as-new)
- [111: How do you handle the update limits in one execution?](#111-how-do-you-handle-the-update-limits-in-one-execution)
- [112: How do you version a workflow with a large fleet of running executions?](#112-how-do-you-version-a-workflow-with-a-large-fleet-of-running-executions)
- [113: What does a workflow reset do and when would you use it?](#113-what-does-a-workflow-reset-do-and-when-would-you-use-it)
- [114: How do you get an exactly-once effect with idempotency keys in workflow state?](#114-how-do-you-get-an-exactly-once-effect-with-idempotency-keys-in-workflow-state)
- [115: How would you design a human-in-the-loop agent that waits seven days?](#115-how-would-you-design-a-human-in-the-loop-agent-that-waits-seven-days)
- [116: How do you stream an LLM answer to a client that reconnects?](#116-how-do-you-stream-an-llm-answer-to-a-client-that-reconnects)
- [117: How do you handle cancellation when a tool starts an external job?](#117-how-do-you-handle-cancellation-when-a-tool-starts-an-external-job)
- [118: How do you size a worker fleet for LLM-heavy activities?](#118-how-do-you-size-a-worker-fleet-for-llm-heavy-activities)
- [119: How do you stop a runaway agent from spending too much?](#119-how-do-you-stop-a-runaway-agent-from-spending-too-much)
- [120: How does Inngest memoize steps?](#120-how-does-inngest-memoize-steps)
- [121: What limits apply to Inngest step output size?](#121-what-limits-apply-to-inngest-step-output-size)
- [122: How do you design an Inngest agent loop that does not run forever?](#122-how-do-you-design-an-inngest-agent-loop-that-does-not-run-forever)
- [123: What happens when a step succeeded but its response was lost?](#123-what-happens-when-a-step-succeeded-but-its-response-was-lost)
- [124: How do you reason about at-least-once delivery in Inngest?](#124-how-do-you-reason-about-at-least-once-delivery-in-inngest)
- [125: How do wait features interact with concurrency limits in Inngest?](#125-how-do-wait-features-interact-with-concurrency-limits-in-inngest)
- [126: How does Restate's journal differ from Temporal's Event History?](#126-how-does-restates-journal-differ-from-temporals-event-history)
- [127: How does DBOS persist workflow state?](#127-how-does-dbos-persist-workflow-state)
- [128: What are the trade-offs of Vercel Workflow's directive model?](#128-what-are-the-trade-offs-of-vercel-workflows-directive-model)
- [129: How do you test for determinism violations in CI?](#129-how-do-you-test-for-determinism-violations-in-ci)
- [130: How do you migrate running agent executions from one engine to another?](#130-how-do-you-migrate-running-agent-executions-from-one-engine-to-another)
- [131: How should time be handled in durable workflows?](#131-how-should-time-be-handled-in-durable-workflows)
- [132: How do you structure a tool registry so the workflow stays deterministic?](#132-how-do-you-structure-a-tool-registry-so-the-workflow-stays-deterministic)
- [133: How do you store large model context in durable state?](#133-how-do-you-store-large-model-context-in-durable-state)
- [134: How do you share one token budget across many workflows?](#134-how-do-you-share-one-token-budget-across-many-workflows)
- [135: How do you build a durable message queue for a chat agent?](#135-how-do-you-build-a-durable-message-queue-for-a-chat-agent)
- [136: How do you undo a tool action after the agent changes its mind?](#136-how-do-you-undo-a-tool-action-after-the-agent-changes-its-mind)
- [137: How do you secure access between the workflow engine and agent tools?](#137-how-do-you-secure-access-between-the-workflow-engine-and-agent-tools)
- [138: How do you set up tracing for Temporal workflows?](#138-how-do-you-set-up-tracing-for-temporal-workflows)
- [139: What goes wrong when a Worker on an old build runs during a deploy?](#139-what-goes-wrong-when-a-worker-on-an-old-build-runs-during-a-deploy)
- [140: How do you handle workflow id reuse for agent sessions?](#140-how-do-you-handle-workflow-id-reuse-for-agent-sessions)
- [141: How do you add a max-steps and max-cost guard to an agent loop?](#141-how-do-you-add-a-max-steps-and-max-cost-guard-to-an-agent-loop)
- [142: Should each agent run be its own workflow, or one long-lived entity per user?](#142-should-each-agent-run-be-its-own-workflow-or-one-long-lived-entity-per-user)
- [143: How do you handle a webhook that arrives before the workflow starts?](#143-how-do-you-handle-a-webhook-that-arrives-before-the-workflow-starts)
- [144: How do you handle the limit on in-flight updates?](#144-how-do-you-handle-the-limit-on-in-flight-updates)
- [145: What is the risk of putting a full chat transcript in workflow state?](#145-what-is-the-risk-of-putting-a-full-chat-transcript-in-workflow-state)
- [146: How do you test a durable agent end to end with fake model responses?](#146-how-do-you-test-a-durable-agent-end-to-end-with-fake-model-responses)
- [147: How do you handle a model provider outage in a long-running agent?](#147-how-do-you-handle-a-model-provider-outage-in-a-long-running-agent)
- [148: Scenario: a three-day agent run loses its model API key mid-run. How do you recover?](#148-scenario-a-three-day-agent-run-loses-its-model-api-key-mid-run-how-do-you-recover)
- [149: Scenario: your Inngest function sends emails and sometimes sends the same email twice. How do you fix it?](#149-scenario-your-inngest-function-sends-emails-and-sometimes-sends-the-same-email-twice-how-do-you-fix-it)
- [150: Scenario: move a support agent from a cron job and queue setup to a durable engine. What is the plan?](#150-scenario-move-a-support-agent-from-a-cron-job-and-queue-setup-to-a-durable-engine-what-is-the-plan)

---

# Easy Questions (1-50)

## 1: What is a long-running agent?

A long-running agent is an AI agent whose run takes minutes, hours or days instead of a single request. It usually calls a model many times, runs tools, waits for people or external events, and keeps state between steps. Because the run lasts longer than one process or one HTTP request, it needs a way to survive restarts, deploys and crashes.

## 2: What goes wrong when an agent run lives only in memory?

If the agent loop runs in one Node.js process, a deploy, an out-of-memory crash or a server reboot kills the run. The conversation state, the tool results and the position in the loop are all lost. The user has to start again, and any tool that already charged money or sent an email may run a second time.

## 3: What is durable execution?

Durable execution means the runtime records each completed step of a program in a durable store, such as a database. When the process dies, another worker reads that record and continues from the last completed step instead of starting over. The code looks like normal sequential code, but the runtime makes it survive failures.

## 4: What is the difference between a workflow and an activity in Temporal?

A workflow is the orchestration code. It decides what happens next, waits for signals and timers, and must be deterministic. An activity is a function that does the real work, such as calling a model API, writing to a database or sending an email. Activities can fail and retry, and they can do non-deterministic things like reading the clock or calling the network.

## 5: What is a Temporal Worker?

A Worker is a Node.js process that polls a Task Queue on the Temporal server. It runs the workflow code and the activity code that you register with it. You can run many Workers, and the server hands tasks to any Worker that is free. A Worker does not store state itself, so it can be replaced at any time.

## 6: What is a Workflow Execution in Temporal?

A Workflow Execution is one run of a workflow type with a specific Workflow Id. The Temporal server stores its Event History, which is the list of everything that happened in the run. The execution can run for a few seconds or for months, and it survives Worker restarts.

## 7: How do you call an activity from a workflow?

Inside the workflow file, you create an activity proxy with `proxyActivities` and then call the activity like an async function. The proxy takes the options such as timeouts and the retry policy.

```ts
// workflows.ts
import { proxyActivities } from "@temporalio/workflow";
import type * as activities from "./activities";

const { callModel, runTool } = proxyActivities<typeof activities>({
  startToCloseTimeout: "2 minutes",
  retry: {
    initialInterval: "1 second",
    maximumAttempts: 5,
  },
});

export async function researchWorkflow(question: string): Promise<string> {
  const plan = await callModel(question);
  const result = await runTool("search", plan);
  return result;
}
```

## 8: What does startToCloseTimeout mean for an activity?

It is the maximum time one attempt of an activity may run after a Worker starts it. If the attempt takes longer, Temporal times it out and the retry policy decides whether to try again. It is the timeout most teams set for every activity, because it stops a hung model call from holding a slot forever.

## 9: What is a retry policy in Temporal?

A retry policy tells the server how to retry a failed activity. The main fields are `initialInterval`, `backoffCoefficient`, `maximumInterval`, `maximumAttempts` and `nonRetryableErrorTypes`. If `maximumAttempts` is not set, the activity retries until it succeeds or the workflow times out, which is often not what you want for paid model calls.

## 10: What is a non-retryable error?

It is an error type that the retry policy should not retry, such as bad input or a permission error. You list its name in `nonRetryableErrorTypes`, or you throw an `ApplicationFailure` with `nonRetryable` set to true. Marking these errors stops the agent from spending money on attempts that will always fail.

## 11: What is a signal in Temporal?

A signal is an asynchronous message sent from a client, another workflow or an external system into a running workflow. It does not return a value. The workflow handles it with a handler registered by `setHandler`, and the signal is recorded in the Event History, so it is not lost if the workflow is waiting or restarting.

## 12: What is a query in Temporal?

A query reads the current state of a running workflow without changing it. The client sends the query, and the workflow handler returns a value. Queries must not change state or wait on activities, because they are not stored in the Event History.

## 13: How does a query differ from a signal?

A signal changes the workflow state and is recorded in history. A query only reads state and is not recorded. Use a signal to tell the agent something, and use a query to ask the agent how it is doing.

## 14: What is a Temporal Update?

An Update is a request that changes workflow state and returns a result to the caller. Unlike a signal, the caller waits for the handler to finish and gets its return value. Updates can have a validator that rejects bad input before the update is recorded in history.

## 15: How do you wait for a human approval in a Temporal workflow?

The workflow waits with `condition`, which resolves when a function returns true or when a timeout passes. A signal handler sets the approval flag. The call returns false if the timeout passes first, so the workflow can decide what to do.

```ts
import { condition, defineSignal, setHandler } from "@temporalio/workflow";

export const approveSignal = defineSignal<[boolean]>("approve");

export async function approvalWorkflow(): Promise<string> {
  let approved: boolean | undefined;
  setHandler(approveSignal, (ok: boolean) => {
    approved = ok;
  });

  const gotAnswer = await condition(() => approved !== undefined, "3 days");
  if (!gotAnswer) return "timed-out";
  return approved ? "approved" : "rejected";
}
```

## 16: What does sleep do in Temporal workflow code?

The `sleep` function from `@temporalio/workflow` pauses the workflow for a duration, such as `'1 hour'` or `'7 days'`. The timer is stored on the server, so the worker can be restarted while the workflow sleeps. It does not hold a thread or a process while it waits.

## 17: What is Inngest?

Inngest is a platform and SDK for running durable functions. You write a function in your app, and Inngest runs it in steps. Each step result is saved, so if a later step fails, the function resumes from the failed step on the next attempt instead of running every step again.

## 18: How do you define an Inngest function?

You create a client with `new Inngest({ id })`, then call `createFunction`. In the current v4 call shape, the first argument holds the function id and its triggers, and the second argument is the handler. The handler receives `event` and `step`.

```ts
import { Inngest } from "inngest";

const inngest = new Inngest({ id: "agent-app" });

export const summarize = inngest.createFunction(
  { id: "summarize-doc", triggers: [{ event: "doc/uploaded" }] },
  async ({ event, step }) => {
    const text = await step.run("load-doc", async () => {
      return fetchDocText(event.data.docId);
    });
    return { length: text.length };
  },
);
```

Older Inngest v3 code passes the trigger as a separate argument, so check the SDK version in `package.json` before copying code.

## 19: What does step.run do in Inngest?

`step.run` runs a piece of code as a retriable step and saves its return value. When the function is re-run, Inngest does not run the code again for steps that already finished. It returns the saved value instead. Each step id must be unique inside one function run.

## 20: What does step.sleep do in Inngest?

`step.sleep` pauses the function for a duration, such as `'30m'` or `'1d'`. The function does not keep a process running while it waits. Inngest wakes it up when the time passes.

```ts
await step.sleep("cool-down", "10m");
```

## 21: What does step.waitForEvent return?

It returns the first matching event, or `null` if the timeout passes before a matching event arrives. You can set `event` for the event name, `timeout` for how long to wait, and `match` to compare one field of the event with the triggering event. Check for `null` before using the result.

## 22: What is an event in Inngest?

An event is a named message with a `name` and a `data` object, for example `agent/task.requested`. Sending an event with `inngest.send` can start a function whose trigger matches the name. Functions can also wait for later events with `step.waitForEvent`.

## 23: What is AgentKit?

AgentKit (`@inngest/agent-kit`) is a TypeScript library from Inngest for building agents and multi-step AI workflows. It runs model calls and tool calls as Inngest steps, so the agent loop can survive retries and restarts. It is a layer on top of the Inngest functions, not a separate runtime.

## 24: What is idempotency and why do agents need it?

An operation is idempotent when running it twice has the same effect as running it once. Agents need it because retries and replays can run the same step again. A payment, an email or a ticket creation that runs twice is a real bug, so the side effect should use an idempotency key or check a stored result first.

## 25: Why can a retry be harmful for an agent?

A retry repeats the whole unit of work that failed. If the unit includes a side effect that already happened but whose response was lost, the retry repeats the side effect. This is why side effects should be in their own step or activity and should be idempotent.

## 26: What is a durable timer?

A durable timer is a timer that the platform stores, so it still fires after a process restart or a deploy. `sleep` in Temporal and `step.sleep` in Inngest are durable timers. A plain `setTimeout` in Node.js is not durable, because it lives in process memory.

## 27: What is replay?

Replay means re-running workflow code from the start while using the recorded results of earlier steps instead of doing the work again. The runtime uses the saved history to rebuild the state of the program. Temporal and Inngest both use replay, but they record different things to do it.

## 28: Why must Temporal workflow code be deterministic?

During replay the workflow code runs again and must make the same decisions it made the first time. If the code reads random numbers, the wall clock or environment variables directly, a replay can take a different path. The Temporal SDK replaces `Math.random` and `Date.now` inside workflows for this reason, and side effects belong in activities.

## 29: What is a Workflow Id?

The Workflow Id is the id you give a workflow when you start it, for example `agent-session-42`. It identifies the workflow across runs and is what you use to send signals or queries. Two workflows that are running at the same time cannot have the same Workflow Id by default.

## 30: How is a Run Id different from a Workflow Id?

The Workflow Id stays the same across the life of one logical workflow. The Run Id is unique to one execution of it. When you use Continue-As-New, the Workflow Id stays the same and the Run Id changes.

## 31: What is a Task Queue?

A Task Queue is a named queue on the Temporal server that holds workflow and activity tasks. Workers subscribe to a queue, so you can route work to different fleets, for example a queue for GPU-heavy model calls and a queue for normal tools.

## 32: What is an Event History?

The Event History is the ordered log the Temporal server keeps for each workflow execution. It records the start, activity scheduled and completed events, timers, signals and updates. Replay reads this log to rebuild the workflow state.

## 33: How do you start a Temporal workflow from Node.js?

You create a `Client`, then call `client.workflow.start` with the workflow function, the Task Queue, the Workflow Id and the arguments.

```ts
import { Client, Connection } from "@temporalio/client";
import { researchWorkflow } from "./workflows";

const connection = await Connection.connect({ address: "localhost:7233" });
const client = new Client({ connection });

const handle = await client.workflow.start(researchWorkflow, {
  taskQueue: "agents",
  workflowId: "research-42",
  args: ["What changed in the EU AI Act?"],
});

console.log("started", handle.workflowId);
```

## 34: How do you send a signal to a running workflow?

You get a handle with `client.workflow.getHandle(workflowId)` and call `handle.signal` with the signal definition and its arguments. The signal definition is the same object the workflow imported and passed to `setHandler`.

```ts
const handle = client.workflow.getHandle("research-42");
await handle.signal(approveSignal, true);
```

## 35: What is a heartbeat in a Temporal activity?

A heartbeat is a message a long activity sends to the server to show it is still working. It is sent with `Context.current().heartbeat(details)` from `@temporalio/activity`. If the heartbeat timeout passes with no heartbeat, the server treats the attempt as failed and retries it.

## 36: What is Continue-As-New in simple terms?

Continue-As-New ends the current run and starts a new run of the same workflow with new input and an empty Event History. Agents that run for a long time use it to keep the history small. The Workflow Id stays the same.

## 37: What does step.run return, and when does it run again in Inngest?

It returns the value the callback returned. On a later attempt of the same function run, Inngest uses the saved value and does not call the callback again. The callback runs again only if its step has not finished successfully.

## 38: Why must Inngest step ids be unique?

Inngest uses the step id as the key for the saved output. If two steps share an id inside one function run, Inngest cannot tell which saved result belongs to which step. Use names that describe the step, such as `plan-1`, `tool-search-2`, and add a loop index when a step runs in a loop.

## 39: What is the retries option in Inngest?

The `retries` option in the function config sets how many times Inngest retries a failed step or function run. You can set it to a number. Set it lower for functions that call paid APIs, and use `NonRetriableError` for failures that should never be retried.

## 40: What is Restate?

Restate is a durable execution engine. Your handlers record each side effect in a journal that the Restate server keeps. The TypeScript SDK exposes this as a context object with methods such as `ctx.run` for side effects and `ctx.sleep` for durable timers.

## 41: What is DBOS?

DBOS is a durable workflow library that stores workflow state in Postgres. You mark functions as workflows and steps with decorators or wrappers, and the library recovers unfinished workflows after a restart. It does not need a separate workflow server, which makes it simple to add to an existing app that already has Postgres.

## 42: What is Trigger.dev?

Trigger.dev is a platform for background jobs and AI tasks written in TypeScript. You define tasks with the SDK, and the platform runs them with retries, queues and waits. Its wait helpers let a task pause for a time or until an external token is returned.

## 43: What is Vercel Workflow?

Vercel Workflow is a durable workflow model from Vercel. You mark functions with directives such as `"use workflow"` and `"use step"`, and the runtime records step results so a run can pause and resume. It is tied to the Vercel platform, so check the current docs for supported hosting before choosing it.

## 44: What is a tool call in an agent?

A tool call is a request from the model to run a function, such as searching a database or sending an email. The agent runs the function and sends the result back to the model. Tool calls are the main source of side effects in an agent, so they need careful retry and idempotency rules.

## 45: Why should tool calls run inside a step or an activity?

A step or an activity saves its result, so a replay or retry uses the saved result instead of running the tool again. Without this, a crash after the tool ran but before the model saw the result causes the tool to run twice. Wrapping each tool call gives you a clear retry boundary.

## 46: What is the difference between a cron job and a durable workflow?

A cron job starts code at fixed times and usually forgets everything after it finishes. A durable workflow keeps its state across many steps, waits, and retries, and it can be started by events or by a schedule. A cron job can start a durable workflow, but it does not replace one.

## 47: What is a timeout in a workflow compared with an activity?

An activity timeout limits one attempt of a single activity. A workflow timeout limits the whole workflow, such as `workflowExecutionTimeout` for all runs together or `workflowRunTimeout` for one run. Set both so a single slow model call and a stuck agent loop are both caught.

## 48: What does it mean for a workflow to be paused?

A paused workflow is waiting for something. It may be waiting for a timer, a signal, an update's follow-up, an event or an activity result. While it is paused, it uses no worker slots, so a run can wait for days at no compute cost.

## 49: Why should agent state live outside process memory?

Process memory disappears on a crash or a deploy. If the state is stored in the durable engine, a database or an object store, any worker can continue the run. Keeping the state outside the process is the basic requirement for a long-running agent.

## 50: What is a reasonable first design for a durable agent?

Put the agent loop in one workflow or one function run. Put each model call, tool call and external write in its own activity or step with a retry policy and a timeout. Use a signal or event for human input, a timer for waits, and store the transcript and state in the durable engine or a database.

# Moderate Questions (51-100)

## 51: How do you split a research agent between workflow code and activities?

Keep the decisions in the workflow: which tool to call next, when to stop, and when to ask a human. Move every call to a model, a search API or a database into an activity. The workflow only sees the activity results, so a replay can rebuild the whole plan from history without calling the model again.

## 52: How do you handle large tool outputs between activities?

Temporal payloads have a size limit, and large payloads make the Event History grow fast. Store the big output in object storage or a database in the activity, then return a small reference such as a key and a short summary. The next activity reads the full content from the store using the key.

## 53: What happens if a Worker crashes in the middle of an activity?

The server notices the lost Worker when the activity misses its heartbeat or its start-to-close timeout. It then schedules another attempt on a healthy Worker, subject to the retry policy. The workflow code does not need to do anything, because its state is rebuilt from history.

## 54: What is the difference between at-least-once and exactly-once for agent actions?

Both Temporal and Inngest run an activity or step at least once, because a crash can happen after the side effect but before the result is saved. True exactly-once effects are only possible when the external system deduplicates by a key you send. Design each side effect so that running it twice is safe.

## 55: How do you make a model call safe to retry?

Model calls are read-only in most cases, so a retry only costs money. Use a stable request key stored with the step, cache the response in the activity's store, and check the cache before calling the provider again. For calls that write, such as creating a ticket, send an idempotency key that the target API supports.

## 56: How do you use heartbeats with a long streaming model call?

Start a heartbeat timer inside the activity and send the partial output count or the last token index with each heartbeat. Set `heartbeatTimeout` on the activity so a stuck stream is caught quickly. When the activity retries, read the heartbeat details from the failed attempt to resume from the last saved position.

```ts
import { Context } from "@temporalio/activity";

// openStream is your own helper that yields text chunks from the provider.
export async function streamAnswer(prompt: string): Promise<string> {
  let text = "";
  for await (const chunk of openStream(prompt)) {
    text += chunk;
    Context.current().heartbeat({ chars: text.length });
  }
  return text;
}
```

## 57: What is scheduleToStartTimeout and when does it matter?

It is the time an activity may wait in the Task Queue before a Worker picks it up. It matters when Workers are busy or scaled down, because a backlog can make a run wait for a long time without any error. Setting it lets the workflow fail fast or switch to a backup queue.

## 58: How do you cancel a running agent workflow?

The client calls `handle.cancel()`, which requests cancellation of the workflow. The workflow sees the cancellation at its next await point, so its `CancellationScope` can clean up. Activities that were started with a cancellation type of `TRY_CANCEL` or `WAIT_CANCELLATION_COMPLETED` get a cancel request.

## 59: How do you clean up when a workflow is cancelled?

Put the cleanup in a `try` and `finally` block, or in a cancellation scope that you run with `CancellationScope.nonCancellable`. Call activities in the cleanup block, for example to release a lock or delete a temporary file. Without this, the run stops and leaves external resources behind.

## 60: How do you add an approval gate with a timeout?

Use `condition` with a timeout and a signal handler that stores the answer. Send a reminder activity before the timeout by racing a `sleep` against the condition. If the timeout hits, the workflow runs the default action, such as rejecting the change.

## 61: How do you show streaming progress from a durable agent to a UI?

The workflow keeps a progress object in memory and updates it after each step. The UI reads it with a query, usually on a short poll. Queries are cheap and do not write to history, so the UI can poll often without changing the run.

## 62: How do you use a query to show agent progress?

Register a query handler with `defineQuery` and `setHandler`, and return a plain object from the workflow state. The handler must not do I/O or change state. The client calls `handle.query(progressQuery)` to read it.

```ts
import { defineQuery, setHandler } from "@temporalio/workflow";

export const progressQuery = defineQuery<{ step: string; done: number }>(
  "progress",
);

let progress = { step: "start", done: 0 };
setHandler(progressQuery, () => progress);
```

## 63: When should you use an Update instead of a signal?

Use an Update when the caller needs a result or must know the change was accepted, such as "add this note" that returns the new note count. A signal is fire and forget and gives no direct answer. Updates also let you run a validator before the change is written to history.

## 64: How do you validate an Update input?

Pass a `validator` function in the options of `setHandler`. The validator runs before the update is accepted and recorded. If it throws, the caller gets an error and the workflow history does not change.

```ts
import { defineUpdate, setHandler } from "@temporalio/workflow";

export const addNoteUpdate = defineUpdate<number, [string]>("addNote");
const notes: string[] = [];

setHandler(
  addNoteUpdate,
  async (note: string) => {
    notes.push(note);
    return notes.length;
  },
  {
    validator: (note: string) => {
      if (note.trim() === "") throw new Error("note must not be empty");
    },
  },
);
```

## 65: How does the client call an Update and get the result?

The client calls `handle.executeUpdate(addNoteUpdate, { args: ['check the invoice'], updateId: 'note-1' })`. The call waits until the workflow handler returns, then gives the return value. The `updateId` lets the client retry the call safely.

## 66: Why does the Update id matter?

The server uses the Update id to skip duplicates. If a client sends the same update twice with the same id, the second call gets the result of the first. Pick an id that is stable for one logical request, such as a UUID that the client creates once and reuses on retry.

## 67: How do you use different retry policies for different tools?

Create one `proxyActivities` object per policy. A fast tool such as a cache lookup can use a short policy with many attempts, and a slow tool such as a paid API can use a longer timeout with fewer attempts. This keeps one bad tool from changing the behavior of the others.

```ts
const fast = proxyActivities<typeof activities>({
  startToCloseTimeout: "10 seconds",
  retry: { maximumAttempts: 10 },
});

const paid = proxyActivities<typeof activities>({
  startToCloseTimeout: "5 minutes",
  retry: { maximumAttempts: 2 },
});
```

## 68: How do you stop retries for a bad tool input?

Throw an `ApplicationFailure` with `nonRetryable` set to true, or list the error's type in `nonRetryableErrorTypes` in the retry policy. The workflow then receives the error and can ask the model to fix the input. This saves attempts that will always fail.

## 69: How should a model provider rate-limit error be handled?

A rate limit is a retryable error, so the activity should throw a normal error and let the retry policy back off. If the provider sends a retry-after value, set the next retry delay from it by throwing an `ApplicationFailure` with a custom `nextRetryDelay` option. Without this, many agents retry at the same time and get limited again.

## 70: How do you run many tool calls in parallel in a workflow?

Start several activity calls without awaiting them, then await them together with `Promise.all`. The workflow records each one in history, so the results come back in the same order on replay. Use a limit on the number of concurrent calls if the tool has a rate limit.

```ts
const [web, docs] = await Promise.all([searchWeb(query), searchDocs(query)]);
```

## 71: How do you limit concurrency across many agent workflows?

Use a dedicated Task Queue with a limited number of Workers, or set `maxConcurrentActivityTaskExecutions` on the Worker. The limit is per Worker, so you need to count Workers to get the total. For a global limit across all workflows, use a semaphore in a separate workflow or in a database.

## 72: What are child workflows and when should an agent use one?

A child workflow is a workflow started by another workflow. Use one when a sub-task is big enough to need its own history, retries and timers, such as a sub-agent that does a long research job. Start it with `startChild` for a handle you can await later, or `executeChild` to wait for the result right away.

## 73: How do you keep a long agent run from growing the Event History forever?

Use Continue-As-New when the history gets large. Pass the state you need as input to the new run, and drop the old history. Check `workflowInfo().continueAsNewSuggested` in the loop, and call `continueAsNew` when it is true.

```ts
import { continueAsNew, workflowInfo } from "@temporalio/workflow";

if (workflowInfo().continueAsNewSuggested) {
  await continueAsNew<typeof agentWorkflow>(state);
}
```

## 74: What state should you carry into a Continue-As-New?

Carry the minimum state that the next run needs: the goal, the summary of the work so far, pending updates, and the ids of processed requests for dedup. Store large data such as full transcripts outside the workflow, and pass a reference. The input has a size limit, so large state will fail.

## 75: What does continueAsNewSuggested mean?

It is a flag the server sets when the Event History or its count is getting near a limit. The workflow should react by finishing its current work and calling Continue-As-New. Ignoring it can end the run with a hard error when the history reaches its limit.

## 76: What are the Event History size limits, and why do they matter for agents?

Temporal stops accepting new events when a run reaches its hard limit, which is about 51,200 events or 50 MB. Each activity, signal and update adds events, so a chatty agent can reach the limit in days. Plan a Continue-As-New trigger well before the limit, based on the number of steps or the time.

## 77: How do you keep workflow input and activity results under the size limit?

Temporal limits each payload to about 2 MB. Keep inputs as ids and short strings, and store large documents in an object store or database. Return summaries from activities instead of whole documents. Check payload size in tests with a large fixture so the limit is found early.

## 78: What does patched do in Temporal?

`patched` marks a code change so old runs and new runs take the same path during replay. You call `patched('change-id')` where the new code branches, and the old code path runs for executions that started before the change. Without it, replay of an old run can fail with a nondeterminism error.

```ts
import { patched } from "@temporalio/workflow";

if (patched("use-tool-v2")) {
  await runTool2(input);
} else {
  await runTool1(input);
}
```

## 79: How do you roll out a workflow change while old runs are still active?

Use `patched` for small logic changes and wait until the old runs finish before you remove the old branch. For bigger changes, use the Worker Versioning feature or start a new workflow type and leave the old one running. Test the change with a replay test against a saved history before you deploy.

## 80: What is Worker Versioning in Temporal?

Worker Versioning lets you assign a build id to each Worker deploy, so the server can route work for a run to Workers that run the same code version. It helps when a workflow change is not compatible with old runs. Check the current docs for the exact setup, because the feature has changed in recent releases.

## 81: How do you test a Temporal workflow in Node.js?

Use the `TestWorkflowEnvironment` from `@temporalio/testing`. It starts an in-memory server with time skipping, so a workflow that sleeps for seven days finishes in a few seconds. Mock activities by passing fake implementations to the Worker in the test.

## 82: How do you make sure a step runs only once in an Inngest function?

Put the work in its own `step.run` with a stable step id. Once the step succeeds, Inngest saves its result, so a rerun of the function uses the saved output. For effects outside Inngest, also send an idempotency key to the external system, because a crash between the effect and the save can still run it twice.

## 83: How does step.waitForEvent match an event?

By default it matches the event name, and the `match` option compares one field of the waiting event with the same field of the incoming event. For example, `match: 'data.taskId'` makes the wait return only the event for the same task. The `if` option takes an expression for more complex checks.

```ts
const reply = await step.waitForEvent("wait-reply", {
  event: "agent/reply.received",
  timeout: "2d",
  match: "data.taskId",
});
```

## 84: How do you fan out work in Inngest?

Use `step.sendEvent` to send one event per item, and let another Inngest function handle each event. This keeps each item retriable on its own and lets Inngest run them in parallel up to the concurrency limit. The parent function does not need to wait for all of them.

## 85: How do you call another Inngest function and get its result?

Use `step.invoke` with the target function. The parent function waits for the child result, and Inngest saves it like any other step. Use this when the parent needs the answer to continue, and use `step.sendEvent` when it does not.

## 86: How do you limit concurrency in Inngest?

Set a `concurrency` option in the function config with a `limit`. You can also add a `key` so the limit applies per user or per tenant. This protects a model API from too many parallel runs for one customer.

## 87: How do you throttle a function in Inngest?

Use the `throttle` option in the function config. It limits how often the function starts, for example a number of runs per period. It is a start rate limit, so use `concurrency` if you need a limit on runs that are still in progress.

## 88: How do you test an Inngest function locally?

Run the Inngest dev server with `npx inngest-cli@latest dev`, then open its dashboard. Send test events from the dashboard or with `inngest.send`, and watch each step run and its output. Local dev runs the same step rules as production, so replay bugs show up early.

## 89: How do you choose between Temporal and Inngest for a long agent?

Choose Temporal when you need long histories, strong workflow versioning, many signals and updates, and you can run or pay for its server. Choose Inngest when you want a managed platform that works with serverless functions and events, and the agent fits a step-based model. Both can run a durable agent loop, so compare the operational work and the features you need.

## 90: How do you model an agent loop with tool calls as steps in AgentKit?

Each model call and each tool call should be a step, so a retry replays the saved outputs instead of repeating them. Keep the loop counter in the function state and use a step id that includes the loop index. Stop the loop when the model returns no tool calls or when a max-steps limit is reached.

## 91: What happens to saved work when a step fails halfway?

Each step saves its output only after it succeeds, so a failed step has no saved result. The steps before it keep their saved outputs and do not run again on retry. Make each step do one unit of work, so a failure costs as little repeated work as possible.

## 92: How do you handle a timeout on a human approval in Inngest?

Use `step.waitForEvent` with a `timeout`. Check whether the result is `null`, and if it is, take the default action, such as rejecting the request and notifying the user. Do not let the function wait without a timeout, because a missing reply would keep the run open forever.

## 93: How do you use NonRetriableError in Inngest?

Throw `NonRetriableError` from `inngest` inside a step when a retry cannot succeed, such as a missing record or invalid input. Inngest marks the run as failed and does not try again. Use it with clear error messages so the failure can be found in the dashboard.

```ts
import { NonRetriableError } from "inngest";

await step.run("load-ticket", async () => {
  const ticket = await db.tickets.find(event.data.ticketId);
  if (!ticket) throw new NonRetriableError("ticket not found");
  return ticket;
});
```

## 94: Where should random values and dates go in Inngest code?

Put them inside `step.run` so the value is saved. If you generate a random id outside a step, each run can get a different value, and a retry may create a second record with a new id. Generate ids inside the step that uses them.

## 95: How do Trigger.dev waits compare with Temporal sleep and signals?

Trigger.dev has wait helpers for a duration and for an external token, so a task can pause until a webhook returns the token. Temporal gives you sleep, signals, updates and queries inside one workflow type with a rich history. Both pause without holding compute, and the choice depends on the platform and features you need.

## 96: What are the trade-offs of using a Postgres table as the agent state store?

A table is simple, easy to query, and works with existing tools and backups. It does not give you automatic retries, timers or replay, so you must write those yourself. Use it for the transcript and results, and keep the step logic in the durable engine.

## 97: How do you observe a running durable agent?

Use OpenTelemetry tracing from the SDK, log each step with the run id and workflow id, and store step inputs and outputs with a size limit. Temporal's UI and Inngest's dashboard show each run and its history. Add a metric for the number of steps and cost per run, so you can spot loops early.

## 98: What is the difference between run timeout and execution timeout in Temporal?

`workflowRunTimeout` limits one run of the workflow. `workflowExecutionTimeout` limits the whole execution, including all runs created by Continue-As-New. Set the execution timeout for the total time an agent session may last, and the run timeout for a single segment.

## 99: How do you keep secrets out of workflow inputs and history?

Do not pass API keys or tokens as workflow arguments, because the input is saved in the Event History. Let the activity read the secret from a secret manager or environment variable at run time. Use the SDK's payload codec to encrypt payloads when the data is sensitive.

## 100: How do you choose a heartbeat timeout?

Pick a heartbeat timeout a little longer than the longest gap between heartbeats in normal operation. A short value finds stuck calls faster but causes false failures under load. Measure the real gaps in staging and set the value above the worst normal case.

# Advanced Questions (101-150)

## 101: How does Temporal replay rebuild workflow state?

When a Worker gets a workflow task, it runs the workflow function from the top using the Event History. Each call that already has a result in history, such as a completed activity, returns that result right away. The code runs until it reaches a call with no recorded result, then it stops and sends the new commands to the server. State is therefore rebuilt from the code and the history, not stored as a snapshot.

## 102: What is a sticky queue and why does it matter?

After a Worker runs a workflow task, the server can route the next task for that run to the same Worker. That Worker still has the workflow state cached in memory, so it does not need to replay the full history. Sticky queues cut latency and CPU for long histories, and the server falls back to a full replay when the sticky Worker is gone.

## 103: What is a nondeterminism error and how do you debug it?

It happens when replay produces different commands from the ones in history, for example when the code calls a different activity or changes the order of timers. The usual causes are a code change without `patched`, reading the clock or random values outside the SDK, and iterating over unordered data. To debug, replay the saved history locally with the Worker's replay tool, then find the first command that differs.

## 104: What is a workflow task and how is it different from an activity task?

A workflow task asks a Worker to run the workflow code and produce the next commands. An activity task asks a Worker to run one activity function. Workflow tasks are short and deterministic, while activity tasks can take a long time and do I/O. The server schedules both on Task Queues.

## 105: How does Temporal order signals and updates?

The server records signals and updates in the order it accepts them, and each one is delivered to the workflow in a batch with the next workflow task. Within one batch, the SDK calls the handlers in the order they were recorded. Your code should not assume that a signal sent before an activity result arrives at a fixed point, because the batch timing depends on the server.

## 106: Why can an Update handler be async while the main workflow must stay deterministic?

Handlers run as part of the workflow and their awaits are recorded in history, so the SDK can replay them. The main function is the one that must make the same decisions every time. Keep the handler logic small and deterministic too, and never use the wall clock or random values there.

## 107: How do you build a saga with compensations for agent actions?

Record each completed action and the compensating action in a list inside the workflow. If a later step fails, run the compensations in reverse order, each in its own activity with its own retries. Compensations must be idempotent, because they may run more than once after a crash.

## 108: How would you orchestrate many sub-agents with child workflows?

The parent workflow starts a child workflow per sub-task with `startChild`, and sets a limit on how many run at the same time. Each child has its own history, so a large parent does not carry all of the child work. The parent collects the child results and decides when the job is done.

## 109: How do you keep an agent that runs for weeks from growing its history?

Use a schedule of Continue-As-New points, such as every N steps or every day. Summarize the transcript inside an activity and pass the summary forward. Move bulky data to an object store and keep only references in the workflow state.

## 110: How do you avoid losing signals during Continue-As-New?

Signals that arrive while the old run is closing can be lost if the handler is not finished. Set a flag that stops new signal processing, wait for all handlers to finish with `condition(allHandlersFinished)`, then call `continueAsNew`. A caller that gets an error from a closed run should send the signal again to the same Workflow Id, which now points at the new run.

## 111: How do you handle the update limits in one execution?

Temporal limits the number of in-flight updates and the total number of updates recorded in one execution, and the server suggests Continue-As-New before those limits. For an agent that takes many updates, batch them in the client or merge them into a single update with a list of changes. Continue-As-New resets the count for the new run.

## 112: How do you version a workflow with a large fleet of running executions?

Old executions keep replaying their own history, so the code must still support their path. Use `patched` for changes that are not yet on the old runs, and `deprecatePatch` once no run has the old path. For big changes, start new executions on a new workflow type or a new build id, and let the old ones drain.

## 113: What does a workflow reset do and when would you use it?

A reset starts a new run from an earlier event in the history, and it keeps the earlier events. Operators use it to recover from a bad activity result or a bug fix that should apply to the run from that point. It is an operator action, so put access control around it.

## 114: How do you get an exactly-once effect with idempotency keys in workflow state?

Generate a unique key for each effect with `uuid4` inside the workflow, which is deterministic under replay. Store the key in the workflow state with a result field, and pass it to the external API on the activity call. After a crash, the next attempt uses the same key, so the external system returns the first result instead of acting again.

## 115: How would you design a human-in-the-loop agent that waits seven days?

Use a signal for the answer, a condition with a seven-day timeout, and a reminder timer that fires after two days. The reminder is an activity that sends a message and then the workflow waits again. On timeout, the workflow records the default decision and ends. All of this state is in the history, so the wait survives deploys.

## 116: How do you stream an LLM answer to a client that reconnects?

Store the streamed chunks as an ordered list in the durable store, keyed by the run id and chunk index. The client reads from its last seen index when it reconnects, so no chunk is lost or shown twice. The activity heartbeats its position so a retry can resume from the last saved chunk.

## 117: How do you handle cancellation when a tool starts an external job?

Cancelling the activity does not stop the external job unless you stop it yourself. Store the external job id in the heartbeat details, and in the cancellation handler call the provider's cancel endpoint. For jobs that cannot be cancelled, let them finish and ignore the result, and say so in the agent state.

## 118: How do you size a worker fleet for LLM-heavy activities?

Count the rate limit of each model provider and the average call time, then set the concurrency per Worker and the number of Workers to fit under the limit. Use separate Task Queues for each provider so one slow provider does not block the others. Watch schedule-to-start latency, because it shows when the fleet is too small.

## 119: How do you stop a runaway agent from spending too much?

Keep a budget counter in the workflow state, add the cost of each model call from its activity result, and stop the loop when the budget is spent. Add a max-steps limit as a second guard, and a workflow execution timeout as the last guard. Alert when a run gets close to its budget.

## 120: How does Inngest memoize steps?

Inngest records each step's output under its step id and replays the function from the top on each attempt. When it reaches a step that has a saved output, it returns that output without running the callback again. This is why step ids must be stable, and why code outside steps must be safe to run many times.

## 121: What limits apply to Inngest step output size?

Each saved step output has a size limit, and the whole function run stores all the outputs. Large outputs make the run slow and can fail the run. Store large data in object storage and return a reference from the step.

## 122: How do you design an Inngest agent loop that does not run forever?

Keep the loop counter and the budget in the event data or the returned state, and check both at the top of each iteration. Use one `step.run` per iteration with a step id that includes the loop index, so each step is saved on its own. Add a maximum number of iterations in the code, because Inngest does not know what a good stop is for your agent.

## 123: What happens when a step succeeded but its response was lost?

The platform does not know the step finished, so it retries the step. The side effect can happen twice, which is why the external call needs an idempotency key. Store the key in the step's input so the retry uses the same key.

## 124: How do you reason about at-least-once delivery in Inngest?

Inngest runs each step at least once, and a step's saved output is used after success, so the common case is exactly one visible effect. The gap is between the side effect and the save, which can run twice. Design each side effect to be safe to repeat, or pass an idempotency key to the external system.

## 125: How do wait features interact with concurrency limits in Inngest?

A function that is sleeping or waiting for an event does not hold a concurrency slot, so the slot goes to other runs. When the wait ends, the run needs a slot again to continue. Plan the limit for the active work, not for the total number of waiting runs.

## 126: How does Restate's journal differ from Temporal's Event History?

Both record results so a handler can resume. Restate's journal is kept per invocation of a handler and is tied to the Restate server that routes calls to your services. Temporal's history is per workflow execution and includes timers, signals and updates as first-class events. Pick based on whether you need the workflow model or a request-handler model.

## 127: How does DBOS persist workflow state?

DBOS writes workflow and step records to Postgres in the same database as your app data. When a process restarts, the library finds unfinished workflows and resumes them from the last saved step. This keeps the setup small, but the database becomes a critical dependency and needs backups and capacity planning.

## 128: What are the trade-offs of Vercel Workflow's directive model?

The directives make durable code look like normal async functions, which keeps the code short. The runtime controls the step boundaries, so you must follow its rules about what can run inside a step. Check the current platform docs for hosting, limits and pricing, since the product is newer than the older engines.

## 129: How do you test for determinism violations in CI?

Save a workflow history from a real run as a fixture, and replay it in a test with the current code. The replay fails if the new code makes different commands. Run this test for every workflow file in CI so a risky change fails before deploy.

## 130: How do you migrate running agent executions from one engine to another?

Stop starting new runs on the old engine, let the runs that can finish in time complete, and export the state of the rest. Rebuild each unfinished run as a new run on the new engine with the saved state, and mark the old one as cancelled. Test the migration on a copy of real data, because the state format rarely maps one to one.

## 131: How should time be handled in durable workflows?

Use the workflow's own time source, such as `sleep` and `condition` timeouts, for logic that must replay. Store timestamps that come from activity results, not from the workflow clock inside a branch. Clock skew between Workers does not matter for timers, because the server schedules them.

## 132: How do you structure a tool registry so the workflow stays deterministic?

The workflow should refer to tools by name and receive their results from activities. The registry with the real functions lives in the activity module, and it can change without changing the workflow code. Keep the list of tool names and their schemas in a versioned constant that the workflow reads from its input.

## 133: How do you store large model context in durable state?

Save the context to object storage with a content hash as the key, and store only the key and a short summary in the workflow state. Each activity loads the context it needs by key. This keeps payloads small and lets old context be deleted by a retention rule.

## 134: How do you share one token budget across many workflows?

Use a shared counter in Redis or a database with an atomic decrement, and check it in an activity before each model call. Return a clear error when the budget is empty so the workflow can wait or stop. Use a rolling window or a daily reset to match the provider's limits.

## 135: How do you build a durable message queue for a chat agent?

Use one long-running workflow per chat session with a signal for each user message. The workflow processes messages in order, and it keeps a list of pending messages in its state. Each message carries a client-generated id, so a retried send does not create a duplicate reply.

## 136: How do you undo a tool action after the agent changes its mind?

Use a compensation action, such as cancelling a booking or deleting a draft, and run it in an activity. If the tool has no undo, record the action in the agent's state so the user sees what happened and can act on it. Do not assume the agent can silently reverse an external effect.

## 137: How do you secure access between the workflow engine and agent tools?

Use mTLS or API keys between the Worker and the Temporal server, and store the keys in a secret manager. Give each tool activity only the credentials it needs, and run risky tools in a separate Task Queue with its own Workers. Log all tool calls with the run id for audit.

## 138: How do you set up tracing for Temporal workflows?

The SDK has OpenTelemetry interceptors for the client, the Worker and activities, so spans link across the start, the workflow task and the activity. Add the workflow id and run id as span attributes. Export the traces to your backend and check the schedule-to-start and activity latency panels.

## 139: What goes wrong when a Worker on an old build runs during a deploy?

If the old build gets a task for a run that was started on a newer build, replay can fail with a nondeterminism error. Build ids and `patched` prevent this by keeping the paths compatible. During a rolling deploy, keep the old Workers running until the new code has been stable for long enough.

## 140: How do you handle workflow id reuse for agent sessions?

Use the `WorkflowIdReusePolicy` option to decide if a new start with the same id is allowed after the last run closed. For a session id that a user keeps forever, the typical choice is to reject a second start while the run is open and to allow reuse after it closes. Pick the policy to match what a duplicate start means in your product.

## 141: How do you add a max-steps and max-cost guard to an agent loop?

Count steps and cost in the workflow state, and check both before the next model call. When a guard trips, end the loop with a clear status and keep the partial results. Test the guard with a fake model that always asks for another tool call.

## 142: Should each agent run be its own workflow, or one long-lived entity per user?

A workflow per run is simple, has clear history, and ends cleanly. A long-lived entity per user fits chat agents that handle many requests, but it needs Continue-As-New and careful update limits. Pick per run for batch jobs and per entity for ongoing conversations.

## 143: How do you handle a webhook that arrives before the workflow starts?

Send the webhook payload to a durable store or an event queue first, then start the workflow, and let the workflow read the stored event. Alternatively, start the workflow from the webhook handler with a deterministic id, so a second start is rejected and the signal is sent once. Do not drop the event because the workflow is not ready.

## 144: How do you handle the limit on in-flight updates?

Limit the number of concurrent update calls in the client, and retry with backoff when the server says the limit is reached. If the workflow needs many updates, send one update with a batch of changes. Watch the suggestion flag so the workflow can continue as new before it hits the cap.

## 145: What is the risk of putting a full chat transcript in workflow state?

The state is saved in every history event that carries it, so the history grows fast and can hit the size limit. A long transcript also slows replay and makes payloads big. Store the transcript in a database and keep a summary and a pointer in the workflow.

## 146: How do you test a durable agent end to end with fake model responses?

Replace the model activity with a fake that returns a scripted sequence of tool calls and final answers. Use the test environment with time skipping to run waits and timeouts quickly. Assert on the final output, the activity call order and the saved state.

## 147: How do you handle a model provider outage in a long-running agent?

Use a retry policy with a long backoff for transient errors, and fall back to a second provider in an activity when the first one is down. Mark the run as waiting if no provider is available and resume with a timer. Alert the team when fallbacks are used so the cost and quality change is visible.

## 148: Scenario: a three-day agent run loses its model API key mid-run. How do you recover?

The activity that calls the model fails with an authentication error. Mark that error as non-retryable so the run does not spin, then move the workflow into a waiting state with a signal for a new key. When the key is updated in the secret store, the operator sends the signal, and the activity runs again with the new key. No completed work is repeated.

## 149: Scenario: your Inngest function sends emails and sometimes sends the same email twice. How do you fix it?

Find which step sends the email and check whether the send is inside a step with a stable id. Add an idempotency key to the email provider call, built from the event id and the recipient. Move the send to its own step so a retry of the other steps does not repeat it.

## 150: Scenario: move a support agent from a cron job and queue setup to a durable engine. What is the plan?

List the current jobs and their failure modes, then map each one to a workflow or function with its steps, retries and waits. Migrate one job type at a time, run the old and new paths in parallel for a short period, and compare results. Keep the database as the source of truth for tickets, and add metrics for each step before you turn off the old jobs.
