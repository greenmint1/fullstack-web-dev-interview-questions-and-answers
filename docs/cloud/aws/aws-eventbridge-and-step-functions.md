# AWS EventBridge and Step Functions Interview Questions and Answers

_Last updated: December 8, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. Questions cover Amazon EventBridge (event buses, rules, targets, Pipes, Scheduler, archives and replay) and AWS Step Functions (state machines, the Amazon States Language, JSONPath and JSONata, service integrations and limits). The answers follow the current AWS documentation as of December 2026. Code examples use JavaScript, Node.js and AWS SDK for JavaScript v3 (`@aws-sdk/client-eventbridge` and `@aws-sdk/client-sfn`), and state machines are written in the Amazon States Language (JSON).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Amazon EventBridge?](#1-what-is-amazon-eventbridge)
- [2: What is an event bus, and what types exist?](#2-what-is-an-event-bus-and-what-types-exist)
- [3: What does an EventBridge event look like?](#3-what-does-an-eventbridge-event-look-like)
- [4: What is a rule in EventBridge?](#4-what-is-a-rule-in-eventbridge)
- [5: What is an event pattern?](#5-what-is-an-event-pattern)
- [6: How do you send a custom event with the AWS SDK for JavaScript v3?](#6-how-do-you-send-a-custom-event-with-the-aws-sdk-for-javascript-v3)
- [7: Why should you check FailedEntryCount after PutEvents?](#7-why-should-you-check-failedentrycount-after-putevents)
- [8: How many targets can one rule have?](#8-how-many-targets-can-one-rule-have)
- [9: What is the Amazon States Language?](#9-what-is-the-amazon-states-language)
- [10: What is a state machine in Step Functions?](#10-what-is-a-state-machine-in-step-functions)
- [11: What are the two workflow types in Step Functions?](#11-what-are-the-two-workflow-types-in-step-functions)
- [12: What is a Task state?](#12-what-is-a-task-state)
- [13: What do the Pass, Wait, Succeed and Fail states do?](#13-what-do-the-pass-wait-succeed-and-fail-states-do)
- [14: What is a Choice state?](#14-what-is-a-choice-state)
- [15: How does data move from one state to the next?](#15-how-does-data-move-from-one-state-to-the-next)
- [16: What is an execution in Step Functions?](#16-what-is-an-execution-in-step-functions)
- [17: How do you start an execution with the SDK?](#17-how-do-you-start-an-execution-with-the-sdk)
- [18: What does a Parallel state do?](#18-what-does-a-parallel-state-do)
- [19: What is a Map state?](#19-what-is-a-map-state)
- [20: How do you pause a workflow for 30 seconds?](#20-how-do-you-pause-a-workflow-for-30-seconds)
- [21: What events arrive on the default event bus?](#21-what-events-arrive-on-the-default-event-bus)
- [22: How do AWS services send events to EventBridge?](#22-how-do-aws-services-send-events-to-eventbridge)
- [23: What is the detail-type field for?](#23-what-is-the-detail-type-field-for)
- [24: How do you run a job on a schedule with EventBridge?](#24-how-do-you-run-a-job-on-a-schedule-with-eventbridge)
- [25: What does a state machine ARN look like?](#25-what-does-a-state-machine-arn-look-like)
- [26: How do you make a Standard workflow wait for a long job?](#26-how-do-you-make-a-standard-workflow-wait-for-a-long-job)
- [27: What does a Catch field do?](#27-what-does-a-catch-field-do)
- [28: Which EventBridge targets need an IAM role?](#28-which-eventbridge-targets-need-an-iam-role)
- [29: What is an event schema?](#29-what-is-an-event-schema)
- [30: What is the EventBridge schema registry?](#30-what-is-the-eventbridge-schema-registry)
- [31: How do you add a Lambda function as a target?](#31-how-do-you-add-a-lambda-function-as-a-target)
- [32: Must Step Functions execution names be unique?](#32-must-step-functions-execution-names-be-unique)
- [33: What are the StartAt and States fields?](#33-what-are-the-startat-and-states-fields)
- [34: What does it mean when a rule is disabled?](#34-what-does-it-mean-when-a-rule-is-disabled)
- [35: What is EventBridge Pipes?](#35-what-is-eventbridge-pipes)
- [36: What is EventBridge Scheduler?](#36-what-is-eventbridge-scheduler)
- [37: How do you stop a running Step Functions execution?](#37-how-do-you-stop-a-running-step-functions-execution)
- [38: How do you list the executions of a state machine?](#38-how-do-you-list-the-executions-of-a-state-machine)
- [39: Where do you see an execution's history?](#39-where-do-you-see-an-executions-history)
- [40: What is the Pass state Result field used for?](#40-what-is-the-pass-state-result-field-used-for)
- [41: What is a Map state's ItemsPath?](#41-what-is-a-map-states-itemspath)
- [42: What is a state machine version?](#42-what-is-a-state-machine-version)
- [43: What is Workflow Studio?](#43-what-is-workflow-studio)
- [44: What is the difference between events and commands in EventBridge?](#44-what-is-the-difference-between-events-and-commands-in-eventbridge)
- [45: What is an API destination?](#45-what-is-an-api-destination)
- [46: What is an EventBridge connection?](#46-what-is-an-eventbridge-connection)
- [47: What is the TimeoutSeconds field?](#47-what-is-the-timeoutseconds-field)
- [48: What is the Step Functions Parallel versus Map difference?](#48-what-is-the-step-functions-parallel-versus-map-difference)
- [49: What is a Step Functions state machine's Comment field?](#49-what-is-a-step-functions-state-machines-comment-field)
- [50: What is the difference between StartExecution and StartSyncExecution?](#50-what-is-the-difference-between-startexecution-and-startsyncexecution)

### Moderate Questions (51-100)

- [51: How do you filter events by a prefix in an event pattern?](#51-how-do-you-filter-events-by-a-prefix-in-an-event-pattern)
- [52: How do you match a value that ends with a given suffix?](#52-how-do-you-match-a-value-that-ends-with-a-given-suffix)
- [53: How does anything-but work, and what can it exclude?](#53-how-does-anything-but-work-and-what-can-it-exclude)
- [54: How do numeric matches work in an event pattern?](#54-how-do-numeric-matches-work-in-an-event-pattern)
- [55: How does the exists operator work?](#55-how-does-the-exists-operator-work)
- [56: Can you use a wildcard in an event pattern?](#56-can-you-use-a-wildcard-in-an-event-pattern)
- [57: How do multiple conditions combine in an event pattern?](#57-how-do-multiple-conditions-combine-in-an-event-pattern)
- [58: What is an input transformer on a target?](#58-what-is-an-input-transformer-on-a-target)
- [59: How do you pass only part of the event to a target?](#59-how-do-you-pass-only-part-of-the-event-to-a-target)
- [60: What is the Input field on a target?](#60-what-is-the-input-field-on-a-target)
- [61: What retry behavior does EventBridge have for targets?](#61-what-retry-behavior-does-eventbridge-have-for-targets)
- [62: What is a dead-letter queue for an EventBridge target?](#62-what-is-a-dead-letter-queue-for-an-eventbridge-target)
- [63: Does EventBridge guarantee the order of events?](#63-does-eventbridge-guarantee-the-order-of-events)
- [64: How do you archive events in EventBridge?](#64-how-do-you-archive-events-in-eventbridge)
- [65: How do you replay archived events?](#65-how-do-you-replay-archived-events)
- [66: How do you send events from one account to a bus in another account?](#66-how-do-you-send-events-from-one-account-to-a-bus-in-another-account)
- [67: How do you send events to a bus in another region?](#67-how-do-you-send-events-to-a-bus-in-another-region)
- [68: What is the difference between a rule and a Pipe?](#68-what-is-the-difference-between-a-rule-and-a-pipe)
- [69: What does an enrichment step in a Pipe do?](#69-what-does-an-enrichment-step-in-a-pipe-do)
- [70: How do you filter events in a Pipe?](#70-how-do-you-filter-events-in-a-pipe)
- [71: What is a cron expression in EventBridge Scheduler?](#71-what-is-a-cron-expression-in-eventbridge-scheduler)
- [72: What is a flexible time window in Scheduler?](#72-what-is-a-flexible-time-window-in-scheduler)
- [73: What is a schedule group in Scheduler?](#73-what-is-a-schedule-group-in-scheduler)
- [74: Why is Scheduler preferred over legacy scheduled rules?](#74-why-is-scheduler-preferred-over-legacy-scheduled-rules)
- [75: How do you start a Step Functions execution from a Scheduler schedule?](#75-how-do-you-start-a-step-functions-execution-from-a-scheduler-schedule)
- [76: How do you start a Step Functions workflow from an EventBridge rule?](#76-how-do-you-start-a-step-functions-workflow-from-an-eventbridge-rule)
- [77: What are the two ways to pass data to a Step Functions execution from an event?](#77-what-are-the-two-ways-to-pass-data-to-a-step-functions-execution-from-an-event)
- [78: What is the Retry field in Step Functions?](#78-what-is-the-retry-field-in-step-functions)
- [79: What do States.ALL and States.Timeout mean?](#79-what-do-statesall-and-statestimeout-mean)
- [80: How does Catch work with ResultPath or Output?](#80-how-does-catch-work-with-resultpath-or-output)
- [81: How do you run a Choice state with JSONata?](#81-how-do-you-run-a-choice-state-with-jsonata)
- [82: What is the Assign field, and how do you use it?](#82-what-is-the-assign-field-and-how-do-you-use-it)
- [83: What are the limits on Step Functions variables?](#83-what-are-the-limits-on-step-functions-variables)
- [84: How do Arguments and Output differ?](#84-how-do-arguments-and-output-differ)
- [85: How do you call a service with an optimized integration?](#85-how-do-you-call-a-service-with-an-optimized-integration)
- [86: What is the difference between an optimized integration and an SDK integration?](#86-what-is-the-difference-between-an-optimized-integration-and-an-sdk-integration)
- [87: What does the .sync suffix do?](#87-what-does-the-sync-suffix-do)
- [88: What is the waitForTaskToken pattern?](#88-what-is-the-waitfortasktoken-pattern)
- [89: How do you send the task token to a queue for a waitForTaskToken call?](#89-how-do-you-send-the-task-token-to-a-queue-for-a-waitfortasktoken-call)
- [90: How do you report a successful callback from Node.js?](#90-how-do-you-report-a-successful-callback-from-nodejs)
- [91: How do you limit concurrency in a Map state?](#91-how-do-you-limit-concurrency-in-a-map-state)
- [92: What is a Distributed Map?](#92-what-is-a-distributed-map)
- [93: How does a Distributed Map read items from S3?](#93-how-does-a-distributed-map-read-items-from-s3)
- [94: What is ProcessorConfig in a Distributed Map?](#94-what-is-processorconfig-in-a-distributed-map)
- [95: What is the Wait state with a timestamp?](#95-what-is-the-wait-state-with-a-timestamp)
- [96: How do you move a failed Standard execution forward again?](#96-how-do-you-move-a-failed-standard-execution-forward-again)
- [97: What is a Step Functions alias?](#97-what-is-a-step-functions-alias)
- [98: How do you start an execution from an alias?](#98-how-do-you-start-an-execution-from-an-alias)
- [99: How do you test a single state without running the whole workflow?](#99-how-do-you-test-a-single-state-without-running-the-whole-workflow)
- [100: How do you test a whole state machine locally?](#100-how-do-you-test-a-whole-state-machine-locally)

### Advanced Questions (101-150)

- [101: How does EventBridge deliver events, and what does at-least-once mean here?](#101-how-does-eventbridge-deliver-events-and-what-does-at-least-once-mean-here)
- [102: How would you design an idempotent consumer for EventBridge events?](#102-how-would-you-design-an-idempotent-consumer-for-eventbridge-events)
- [103: What is the difference between a rule's event bus and cross-account delivery in terms of permissions?](#103-what-is-the-difference-between-a-rules-event-bus-and-cross-account-delivery-in-terms-of-permissions)
- [104: How do you control access to a bus with a resource policy?](#104-how-do-you-control-access-to-a-bus-with-a-resource-policy)
- [105: How does an event pattern handle nested arrays?](#105-how-does-an-event-pattern-handle-nested-arrays)
- [106: What is the event pattern size limit, and how do you stay within it?](#106-what-is-the-event-pattern-size-limit-and-how-do-you-stay-within-it)
- [107: How would you route an event to a different target based on the event type with one bus?](#107-how-would-you-route-an-event-to-a-different-target-based-on-the-event-type-with-one-bus)
- [108: How would you implement the saga pattern with Step Functions?](#108-how-would-you-implement-the-saga-pattern-with-step-functions)
- [109: How do you handle partial failures inside a Distributed Map?](#109-how-do-you-handle-partial-failures-inside-a-distributed-map)
- [110: How do you find which Distributed Map children failed?](#110-how-do-you-find-which-distributed-map-children-failed)
- [111: What are the Step Functions limits you would design around for long workflows?](#111-what-are-the-step-functions-limits-you-would-design-around-for-long-workflows)
- [112: What happens when a Standard execution hits the history limit?](#112-what-happens-when-a-standard-execution-hits-the-history-limit)
- [113: How do you pass large data between states?](#113-how-do-you-pass-large-data-between-states)
- [114: Why does Express suit high-volume workflows, and what are its trade-offs?](#114-why-does-express-suit-high-volume-workflows-and-what-are-its-trade-offs)
- [115: How do you get execution logs for an Express workflow?](#115-how-do-you-get-execution-logs-for-an-express-workflow)
- [116: How do you use StartSyncExecution safely?](#116-how-do-you-use-startsyncexecution-safely)
- [117: How do you protect a state machine that calls a rate-limited API?](#117-how-do-you-protect-a-state-machine-that-calls-a-rate-limited-api)
- [118: What is JitterStrategy in a Retry block?](#118-what-is-jitterstrategy-in-a-retry-block)
- [119: How do you design a fan-out workflow that aggregates results?](#119-how-do-you-design-a-fan-out-workflow-that-aggregates-results)
- [120: How do you make an Express workflow observable?](#120-how-do-you-make-an-express-workflow-observable)
- [121: How do you pass the trace context from EventBridge to Step Functions?](#121-how-do-you-pass-the-trace-context-from-eventbridge-to-step-functions)
- [122: How do Step Functions optimized integrations differ from calling a Lambda through the SDK?](#122-how-do-step-functions-optimized-integrations-differ-from-calling-a-lambda-through-the-sdk)
- [123: How do you pass a result between two AWS accounts with Step Functions?](#123-how-do-you-pass-a-result-between-two-aws-accounts-with-step-functions)
- [124: How do you version a state machine in production?](#124-how-do-you-version-a-state-machine-in-production)
- [125: How would you release a new Step Functions definition with a canary rollout?](#125-how-would-you-release-a-new-step-functions-definition-with-a-canary-rollout)
- [126: What is the difference between StopExecution and a Fail state?](#126-what-is-the-difference-between-stopexecution-and-a-fail-state)
- [127: How do you make a Choice state safe for unexpected data?](#127-how-do-you-make-a-choice-state-safe-for-unexpected-data)
- [128: How do you check which version of the JSONata engine a workflow uses?](#128-how-do-you-check-which-version-of-the-jsonata-engine-a-workflow-uses)
- [129: How does the context object differ between JSONPath and JSONata?](#129-how-does-the-context-object-differ-between-jsonpath-and-jsonata)
- [130: How would you migrate a JSONPath workflow to JSONata?](#130-how-would-you-migrate-a-jsonpath-workflow-to-jsonata)
- [131: How does TestState help you test a Choice or Map state?](#131-how-does-teststate-help-you-test-a-choice-or-map-state)
- [132: How do you handle the EventBridge target's failure without losing events?](#132-how-do-you-handle-the-eventbridge-targets-failure-without-losing-events)
- [133: How do you build an event-driven pipeline with EventBridge Pipes and Step Functions?](#133-how-do-you-build-an-event-driven-pipeline-with-eventbridge-pipes-and-step-functions)
- [134: How does EventBridge handle SaaS partner events?](#134-how-does-eventbridge-handle-saas-partner-events)
- [135: What is the difference between a Step Functions Express child in a Map and a Standard child?](#135-what-is-the-difference-between-a-step-functions-express-child-in-a-map-and-a-standard-child)
- [136: How would you prevent duplicate side effects when a Standard state is retried?](#136-how-would-you-prevent-duplicate-side-effects-when-a-standard-state-is-retried)
- [137: What are the main security controls for EventBridge?](#137-what-are-the-main-security-controls-for-eventbridge)
- [138: What are the main security controls for Step Functions?](#138-what-are-the-main-security-controls-for-step-functions)
- [139: How do you keep secrets out of a state machine definition?](#139-how-do-you-keep-secrets-out-of-a-state-machine-definition)
- [140: How would you monitor an EventBridge rule for failed deliveries?](#140-how-would-you-monitor-an-eventbridge-rule-for-failed-deliveries)
- [141: How would you monitor a Step Functions state machine?](#141-how-would-you-monitor-a-step-functions-state-machine)
- [142: How do you handle throttling of Step Functions executions?](#142-how-do-you-handle-throttling-of-step-functions-executions)
- [143: When would you choose EventBridge Scheduler over a Step Functions Wait loop?](#143-when-would-you-choose-eventbridge-scheduler-over-a-step-functions-wait-loop)
- [144: How do you run a job once per day across many time zones with Scheduler?](#144-how-do-you-run-a-job-once-per-day-across-many-time-zones-with-scheduler)
- [145: How would you design an order workflow that must not charge a customer twice?](#145-how-would-you-design-an-order-workflow-that-must-not-charge-a-customer-twice)
- [146: How would you migrate a large scheduled job from legacy rules to Scheduler?](#146-how-would-you-migrate-a-large-scheduled-job-from-legacy-rules-to-scheduler)
- [147: What is the difference between a Pipe's filter and a rule's event pattern?](#147-what-is-the-difference-between-a-pipes-filter-and-a-rules-event-pattern)
- [148: How do you test an EventBridge event pattern before you deploy it?](#148-how-do-you-test-an-eventbridge-event-pattern-before-you-deploy-it)
- [149: How would you design an archive and replay strategy for compliance?](#149-how-would-you-design-an-archive-and-replay-strategy-for-compliance)
- [150: How would you explain the trade-offs between EventBridge and Step Functions in one architecture?](#150-how-would-you-explain-the-trade-offs-between-eventbridge-and-step-functions-in-one-architecture)

---

# Easy Questions (1-50)

## 1: What is Amazon EventBridge?

Amazon EventBridge is a serverless event bus service from AWS. Producers send events to a bus, and EventBridge routes each event to the targets whose rules match it. Producers and consumers do not need to know about each other, so you can add a new consumer without changing the producer.

## 2: What is an event bus, and what types exist?

An event bus is a pipe that receives events. EventBridge has three kinds of bus. The default bus receives events from AWS services in your account. A custom bus is one you create for your own application events. A partner bus receives events from SaaS partners that have been connected to your account.

## 3: What does an EventBridge event look like?

An event is a JSON object with a fixed envelope. The main fields are `source`, `detail-type`, `account`, `region`, `time`, `resources` and `detail`. Your own data goes in `detail`, and `source` and `detail-type` are what you usually match on in rules.

```json
{
  "version": "0",
  "id": "6a7e8feb-b491-4cf7-a9f1-bf3703467718",
  "source": "shop.orders",
  "detail-type": "OrderPlaced",
  "account": "123456789012",
  "region": "us-east-1",
  "time": "2026-12-08T10:00:00Z",
  "resources": [],
  "detail": { "orderId": "o-100", "total": 42.5 }
}
```

## 4: What is a rule in EventBridge?

A rule is attached to one event bus. It holds an event pattern and one or more targets. When an event on that bus matches the pattern, EventBridge sends the event to each target. A rule can also run on a schedule instead of matching events.

## 5: What is an event pattern?

An event pattern is a JSON document that describes which events a rule should match. Each key in the pattern must match a key in the event, and arrays list the allowed values. Fields that are not in the pattern are ignored.

```json
{
  "source": ["shop.orders"],
  "detail-type": ["OrderPlaced"],
  "detail": { "total": [{ "numeric": [">", 100] }] }
}
```

## 6: How do you send a custom event with the AWS SDK for JavaScript v3?

Use `PutEventsCommand` from `@aws-sdk/client-eventbridge`. Each entry needs a `Source`, a `DetailType` and a `Detail` string, which is the JSON-encoded payload. Set `EventBusName` if you do not want the default bus.

```js
import {
  EventBridgeClient,
  PutEventsCommand,
} from "@aws-sdk/client-eventbridge";

const client = new EventBridgeClient({ region: "us-east-1" });

const result = await client.send(
  new PutEventsCommand({
    Entries: [
      {
        EventBusName: "orders",
        Source: "shop.orders",
        DetailType: "OrderPlaced",
        Detail: JSON.stringify({ orderId: "o-100", total: 42.5 }),
      },
    ],
  }),
);

console.log(result.FailedEntryCount, result.Entries);
```

## 7: Why should you check FailedEntryCount after PutEvents?

`PutEvents` can return a successful HTTP response even when some entries were rejected. Each rejected entry has an `ErrorCode` and `ErrorMessage` in the response, and `FailedEntryCount` tells you how many failed. Your code should look at the response and retry only the failed entries.

## 8: How many targets can one rule have?

A rule can have up to five targets. Each target has its own `Id`, its own ARN and optional input settings. If you need more than five destinations, you can route the event to another bus or use a Pipe.

## 9: What is the Amazon States Language?

The Amazon States Language (ASL) is a JSON format for defining a Step Functions state machine. It has a `StartAt` field that names the first state, and a `States` object that lists every state by name. Each state has a `Type`, such as `Task`, `Choice` or `Pass`, and a `Next` field or an `End` flag that says what runs after it.

## 10: What is a state machine in Step Functions?

A state machine is a workflow made of states. You define it once in ASL and then start it many times. Each run is called an execution and gets its own input, output and history. The state machine has an Amazon Resource Name (ARN) that you use to start executions.

## 11: What are the two workflow types in Step Functions?

Standard workflows run for up to one year and give exactly-once execution of each state. Express workflows run for up to five minutes and give at-least-once execution, so they suit high-volume, short tasks. Express workflows are billed by request count, duration and memory, while Standard workflows are billed per state transition.

## 12: What is a Task state?

A Task state does one unit of work. Its `Resource` field names the thing to call, such as a Lambda function ARN or a service integration ARN. A Task state may also have `Retry` and `Catch` fields to handle failures.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "ChargeCard",
  "States": {
    "ChargeCard": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Arguments": {
        "FunctionName": "charge-card",
        "Payload": "{% $states.input %}"
      },
      "End": true
    }
  }
}
```

## 13: What do the Pass, Wait, Succeed and Fail states do?

A Pass state passes its input to its output, and can add a fixed `Result`. A Wait state pauses the execution for a number of seconds or until a timestamp. A Succeed state ends the execution with success, and a Fail state ends it with failure and a custom `Error` and `Cause`.

## 14: What is a Choice state?

A Choice state branches the workflow based on the data. It holds a list of rules, each with a condition, and a `Default` state for when no rule matches. Choice states do not do work themselves, they only pick the next state.

## 15: How does data move from one state to the next?

By default, each state receives the output of the previous state as its input. The state's output becomes the input of the next state. You can shape that data with the query language fields, such as `InputPath` and `OutputPath` in JSONPath or `Arguments` and `Output` in JSONata.

## 16: What is an execution in Step Functions?

An execution is one run of a state machine. It starts with an input document, moves through the states, and ends with an output document or a failure. Each execution has a name, a status such as `RUNNING` or `SUCCEEDED`, and an event history.

## 17: How do you start an execution with the SDK?

Use `StartExecutionCommand` from `@aws-sdk/client-sfn`. The `input` must be a JSON string. You can pass a `name` to make the execution easy to find later.

```js
import { SFNClient, StartExecutionCommand } from "@aws-sdk/client-sfn";

const sfn = new SFNClient({ region: "us-east-1" });

const { executionArn } = await sfn.send(
  new StartExecutionCommand({
    stateMachineArn:
      "arn:aws:states:us-east-1:123456789012:stateMachine:order-flow",
    name: "order-o-100",
    input: JSON.stringify({ orderId: "o-100" }),
  }),
);

console.log(executionArn);
```

## 18: What does a Parallel state do?

A Parallel state runs several branches at the same time. Each branch is a small state machine with its own states. When all branches finish, the Parallel state returns an array with one output per branch, in the order the branches are listed.

## 19: What is a Map state?

A Map state runs the same set of steps for each item in an array. The `ItemsPath` or `Items` field points to the array, and `MaxConcurrency` limits how many items run at once. The output is an array with one result per item.

## 20: How do you pause a workflow for 30 seconds?

Use a Wait state with `Seconds` set to 30. The execution does not run compute while it waits, and Standard workflows are billed only for state transitions.

```json
{
  "WaitThirty": {
    "Type": "Wait",
    "Seconds": 30,
    "Next": "CheckStatus"
  }
}
```

## 21: What events arrive on the default event bus?

The default bus receives events from AWS services in the same account and region, such as EC2 state changes and CodePipeline status changes. You can also send your own events to the default bus with `PutEvents`, but most teams create a custom bus for their own events.

## 22: How do AWS services send events to EventBridge?

Many AWS services publish events on their own. For example, Amazon EC2 sends an instance state change event to the default bus. You write a rule that matches those events and points at a target, and EventBridge handles the delivery.

## 23: What is the detail-type field for?

`detail-type` is a short label that describes what kind of event it is, such as `OrderPlaced` or `EC2 Instance State-change Notification`. Rules often match on `source` plus `detail-type` to pick a specific event type from a bus.

## 24: How do you run a job on a schedule with EventBridge?

You can create a rule with a schedule expression, such as a cron or rate expression, instead of an event pattern. For new work, AWS recommends EventBridge Scheduler, which has more features. Scheduled rules still exist as a legacy option.

## 25: What does a state machine ARN look like?

A state machine ARN has the form `arn:aws:states:<region>:<account-id>:stateMachine:<name>`. An execution ARN uses the word `execution` in place of `stateMachine`, and it adds the state machine name and the execution name after it.

```text
arn:aws:states:us-east-1:123456789012:stateMachine:order-flow
arn:aws:states:us-east-1:123456789012:execution:order-flow:order-o-100
```

## 26: How do you make a Standard workflow wait for a long job?

Use a Task state with the `.sync` suffix on a supported integration, such as `arn:aws:states:::batch:submitJob.sync`. Step Functions starts the job and waits until it finishes before it moves to the next state. You do not need to write a polling loop.

## 27: What does a Catch field do?

A Catch field names a state to run when the current state fails. It lists the error names to match in `ErrorEquals`, and `Next` gives the recovery state. The error details are passed to that state, so it can clean up or record the failure.

## 28: Which EventBridge targets need an IAM role?

Targets that need EventBridge to call a service on your behalf need a role. You set it with `RoleArn` on the target. Examples are Step Functions state machines, Kinesis streams and some API destinations. Lambda and SNS targets use resource-based permissions instead, so they do not need a role on the target.

## 29: What is an event schema?

A schema describes the shape of an event, including its fields and their types. EventBridge can discover schemas from events on a bus. You can use the schema to generate code bindings for your language.

## 30: What is the EventBridge schema registry?

The schema registry is a catalog of event schemas. It has a built-in registry for AWS events and a discovered registry, which EventBridge fills when schema discovery is turned on for a bus. You can also create your own registry and add schemas to it.

## 31: How do you add a Lambda function as a target?

Create the rule first, then call `PutTargets` with the function's ARN. You also need to give EventBridge permission to invoke the function with the Lambda `AddPermission` API. The console does both steps for you.

```js
import {
  EventBridgeClient,
  PutTargetsCommand,
} from "@aws-sdk/client-eventbridge";

const client = new EventBridgeClient({ region: "us-east-1" });

await client.send(
  new PutTargetsCommand({
    Rule: "order-placed",
    EventBusName: "orders",
    Targets: [
      {
        Id: "notify-fn",
        Arn: "arn:aws:lambda:us-east-1:123456789012:function:notify",
      },
    ],
  }),
);
```

## 32: Must Step Functions execution names be unique?

Yes, but only in a window. For Standard workflows, you cannot reuse an execution name within the same state machine for 90 days, even if the first execution has ended. If you do not give a name, Step Functions creates one for you.

## 33: What are the StartAt and States fields?

`StartAt` is the name of the first state, and it must match one of the keys in `States`. `States` is an object that maps each state name to its definition. Every name must be unique within the state machine.

## 34: What does it mean when a rule is disabled?

A disabled rule stays in place but does not match or deliver events. You can turn a rule off to stop delivery during an incident and turn it on again later. Events that arrive while the rule is disabled are not sent to its targets.

## 35: What is EventBridge Pipes?

EventBridge Pipes connects one source to one target with optional steps in between. The steps can filter, enrich and transform the data. A Pipe reads from sources such as Amazon SQS, Kinesis or DynamoDB Streams and writes to targets such as Lambda, Step Functions or another EventBridge bus.

## 36: What is EventBridge Scheduler?

EventBridge Scheduler is a service that runs a target once or on a repeating schedule. It supports cron and rate expressions, one-time schedules and time zones. It can call more than 200 AWS services directly, so you do not need a rule to start a Lambda function or a state machine on a timer.

## 37: How do you stop a running Step Functions execution?

Call `StopExecutionCommand` with the execution ARN. You can add an `error` and a `cause` to record why it stopped. The execution ends with the status `ABORTED`.

```js
import { SFNClient, StopExecutionCommand } from "@aws-sdk/client-sfn";

const sfn = new SFNClient({ region: "us-east-1" });

await sfn.send(
  new StopExecutionCommand({
    executionArn:
      "arn:aws:states:us-east-1:123456789012:execution:order-flow:order-o-100",
    error: "OperatorStop",
    cause: "Stopped during an incident",
  }),
);
```

## 38: How do you list the executions of a state machine?

Call `ListExecutionsCommand` with the state machine ARN and an optional `statusFilter`, such as `RUNNING` or `FAILED`. The result is paginated, so use `nextToken` to get the rest. The list shows recent executions only, and it is not a replacement for your own logs.

## 39: Where do you see an execution's history?

Open the execution in the Step Functions console to see the graph and the event list. From code, call `GetExecutionHistoryCommand` with the execution ARN. Each state entry and exit is one event, and each event has an ID and a timestamp.

## 40: What is the Pass state Result field used for?

`Result` lets a Pass state add a fixed value to the data flow without calling anything. This is handy for test data or for building a value that later states read. Without `Result`, a Pass state simply copies its input to its output.

## 41: What is a Map state's ItemsPath?

`ItemsPath` is a JSONPath expression that points to the array inside the state's input. For example, `$.order.items` tells Step Functions which array to loop over. In JSONata, you use `Items` with an expression instead.

## 42: What is a state machine version?

A version is a fixed snapshot of a state machine definition. You create one with `PublishStateMachineVersion`, and Step Functions gives it a version ARN. Executions started on a version always run that exact definition, even if you change the live state machine later.

## 43: What is Workflow Studio?

Workflow Studio is the visual editor in the Step Functions console. You drag states onto a canvas, and it writes the ASL for you. You can switch between the visual view and the code view, and the code view is what you commit to source control.

## 44: What is the difference between events and commands in EventBridge?

An event says something already happened, such as `OrderPlaced`, and the producer does not care who reacts to it. A command says what should happen next, such as `SendInvoice`, and the sender expects a particular receiver to act on it. EventBridge fits events best, and a direct call or a queue fits commands better.

## 45: What is an API destination?

An API destination is an HTTP endpoint that you register as a target. It is defined with a URL, an HTTP method and a connection that stores the credentials. Rules can send events to it, and you can limit how many calls per second it receives.

## 46: What is an EventBridge connection?

A connection stores the authorization details for an API destination. It supports API key, basic auth and OAuth. EventBridge keeps the secret in AWS Secrets Manager on your behalf, so your code does not have to handle it.

## 47: What is the TimeoutSeconds field?

`TimeoutSeconds` is set on a state machine or on a state, and it limits how long that step can run. When the time is up, the state fails with the error `States.Timeout`. You can then catch that error and run a fallback state.

## 48: What is the Step Functions Parallel versus Map difference?

Parallel runs a fixed number of different branches, each with its own states. Map runs the same steps over every item in an array. Use Parallel when the steps are different, and Map when the steps are the same for many items.

## 49: What is a Step Functions state machine's Comment field?

`Comment` is a free text description placed on a state or on the top level of the state machine. It has no effect on the run, but it helps people read the definition. Keep comments short and describe what the state is for.

## 50: What is the difference between StartExecution and StartSyncExecution?

`StartExecution` is asynchronous. It returns the execution ARN right away and the workflow runs in the background. `StartSyncExecution` waits and returns the result, but it works only with Express workflows and is limited to five minutes.

# Moderate Questions (51-100)

## 51: How do you filter events by a prefix in an event pattern?

Use the `prefix` operator inside a list. The rule matches when the field value starts with the given text. This is useful for namespaced values such as account paths or S3 object keys.

```json
{
  "source": ["shop.orders"],
  "detail": {
    "orderId": [{ "prefix": "o-1" }]
  }
}
```

## 52: How do you match a value that ends with a given suffix?

Use the `suffix` operator. Add `"equals-ignore-case": true` if the match should ignore letter case. Suffix matching works on string fields only.

```json
{
  "detail": {
    "fileName": [{ "suffix": ".pdf", "equals-ignore-case": true }]
  }
}
```

## 53: How does anything-but work, and what can it exclude?

`anything-but` matches any value except the ones you list. It works with strings and numbers, and you can combine it with `prefix` or a wildcard. For suffix, you can exclude only one value at a time.

```json
{
  "detail": {
    "status": [{ "anything-but": ["cancelled", "refunded"] }]
  }
}
```

## 54: How do numeric matches work in an event pattern?

Use the `numeric` operator with pairs of comparison operators and numbers, such as `>`, `>=`, `<`, `<=` and `=`. Two pairs make a range. Numeric matching works only on number values, so a value sent as a string does not match.

```json
{
  "detail": {
    "total": [{ "numeric": [">=", 100, "<", 500] }]
  }
}
```

## 55: How does the exists operator work?

`exists: true` matches when the field is present in the event, and `exists: false` matches when it is missing. It applies only to leaf fields, so you cannot use it on a whole object. It is often used to route events that carry an optional field.

```json
{
  "detail": {
    "couponCode": [{ "exists": true }]
  }
}
```

## 56: Can you use a wildcard in an event pattern?

Yes. The `wildcard` operator takes a string with `*` standing for any sequence of characters. It can be combined with `anything-but`, so you can exclude a family of values in one clause.

```json
{
  "detail": {
    "path": [{ "wildcard": "/var/*/logs/*" }]
  }
}
```

## 57: How do multiple conditions combine in an event pattern?

Fields at the same level are combined with AND, so every field must match. Values inside one array are combined with OR, so any value in the list can match. For nested objects, each level of the pattern must match.

## 58: What is an input transformer on a target?

An input transformer changes the event before it reaches the target. It has `InputPathsMap`, which pulls values out of the event by JSONPath, and `InputTemplate`, which builds a new payload using those values. Use it when the target expects a shape different from the event.

```json
{
  "InputPathsMap": {
    "id": "$.detail.orderId",
    "amount": "$.detail.total"
  },
  "InputTemplate": "\"Order <id> was charged <amount>\""
}
```

## 59: How do you pass only part of the event to a target?

Use `InputPath` on the target to send just one part of the event, such as `$.detail`. It is simpler than an input transformer and works well when the target only needs the payload. You cannot combine `InputPath` with `Input` or an input transformer on the same target.

## 60: What is the Input field on a target?

`Input` is a fixed JSON string that EventBridge sends to the target in place of the event. Every matching event sends the same payload, so this suits a target that needs a constant message, such as a trigger for a job.

## 61: What retry behavior does EventBridge have for targets?

EventBridge retries failed deliveries using the target's `RetryPolicy`. You can set `MaximumRetryAttempts` up to 185 and `MaximumEventAgeInSeconds` up to 86,400, which is 24 hours. After the retries are used up, the event is dropped unless you configured a dead-letter queue.

## 62: What is a dead-letter queue for an EventBridge target?

A dead-letter queue (DLQ) is an Amazon SQS queue that stores events EventBridge could not deliver to a target. Set it with `DeadLetterConfig` on the target. Read the queue later to find and replay failed events.

```js
const target = {
  Id: "notify-fn",
  Arn: "arn:aws:lambda:us-east-1:123456789012:function:notify",
  RetryPolicy: { MaximumRetryAttempts: 10, MaximumEventAgeInSeconds: 3600 },
  DeadLetterConfig: { Arn: "arn:aws:sqs:us-east-1:123456789012:orders-dlq" },
};
```

## 63: Does EventBridge guarantee the order of events?

No. EventBridge does not guarantee order across events, and deliveries can be retried, so the same event may arrive more than once. Consumers should be idempotent and use the event `id` or a business key to skip duplicates.

## 64: How do you archive events in EventBridge?

Create an archive on a bus with `CreateArchive`. You choose the source bus, an optional event pattern to limit what is stored, and a retention period. EventBridge then stores matching events, and you can replay them later.

## 65: How do you replay archived events?

Call `StartReplay` with the archive's ARN as the source, a time window and a destination bus or rule. EventBridge sends the archived events to the destination. Replayed events carry a field that shows they are a replay, so consumers can tell them apart.

## 66: How do you send events from one account to a bus in another account?

The receiving account adds a resource policy to its bus with `PutPermission`, which allows the sending account to put events. The sending account creates a rule with the receiving bus ARN as the target. A role is needed only if the sender uses an IAM role to call the target.

## 67: How do you send events to a bus in another region?

Create a rule in the source region and use the destination bus ARN as the target. Give the target a role that allows `events:PutEvents` on that ARN. EventBridge then forwards each matching event across regions.

## 68: What is the difference between a rule and a Pipe?

A rule routes each event to up to five targets, and it matches events on a bus. A Pipe takes events from one source and sends them to one target, with optional filter, enrichment and transform steps between them. Use a rule for fan-out, and a Pipe for point-to-point integration.

## 69: What does an enrichment step in a Pipe do?

An enrichment step calls a Lambda function, a Step Functions workflow, an API destination or another service between the source and the target. It returns extra data that is added to the event. Enrichment is useful when you need a lookup, such as adding a customer name to an order event.

## 70: How do you filter events in a Pipe?

Each Pipe has filter patterns that use the same syntax as rule event patterns. Only events that match a pattern pass to the next step. This reduces the number of calls to the target and lowers cost.

## 71: What is a cron expression in EventBridge Scheduler?

A cron expression is a six-field string such as `cron(0 12 * * ? *)`. It runs at a fixed clock time. Scheduler also accepts rate expressions such as `rate(5 minutes)` and one-time `at` expressions.

## 72: What is a flexible time window in Scheduler?

A flexible time window lets Scheduler start the job within a range of time after the scheduled moment, such as within 15 minutes. It spreads out load when many schedules fire together. Set it to `OFF` when the job must run at the exact time.

## 73: What is a schedule group in Scheduler?

A schedule group is a container that holds related schedules. Groups make it easy to list, tag and delete many schedules together. Every schedule belongs to a group, and the `default` group exists in every account.

## 74: Why is Scheduler preferred over legacy scheduled rules?

Scheduler supports time zones, one-time schedules, a flexible time window, retries, and a wider set of targets. It is not limited to the event bus. AWS recommends Scheduler for new work and treats scheduled rules as a legacy feature.

## 75: How do you start a Step Functions execution from a Scheduler schedule?

Create a schedule whose target uses the universal target type for `states:startExecution`. Give the state machine ARN, a role that allows `states:StartExecution`, and an input JSON string. The schedule then starts a new execution on each run.

## 76: How do you start a Step Functions workflow from an EventBridge rule?

Set the state machine ARN as the rule's target and give the rule a role that allows `states:StartExecution`. Matching events become the execution input. Standard and Express workflows both work as targets.

## 77: What are the two ways to pass data to a Step Functions execution from an event?

You can send the full event with the default input, or you can use `Input` or `InputPath` to send a specific part. Each rule target has its own choice, so the same event can start different workflows with different input.

## 78: What is the Retry field in Step Functions?

`Retry` is a list of rules that tell Step Functions how to retry a failed state. Each rule lists `ErrorEquals` names, `IntervalSeconds`, `MaxAttempts`, and `BackoffRate` to increase the delay between attempts. Retry runs before Catch.

```json
{
  "Retry": [
    {
      "ErrorEquals": ["States.TaskFailed", "Lambda.ServiceException"],
      "IntervalSeconds": 2,
      "MaxAttempts": 4,
      "BackoffRate": 2,
      "JitterStrategy": "FULL"
    }
  ]
}
```

## 79: What do States.ALL and States.Timeout mean?

`States.ALL` matches any error, and it is often used as a last catch-all in `Catch` or `Retry`. `States.Timeout` is the error raised when a state runs longer than its timeout, and `States.TaskFailed` is raised when a task fails without a more specific error name.

## 80: How does Catch work with ResultPath or Output?

With JSONPath, `ResultPath` in a Catch decides where the error details are written in the state's input. With JSONata, the Catch block uses `Output` or `Assign` to build the value. Either way, the recovery state receives the original data plus the error details.

## 81: How do you run a Choice state with JSONata?

Each choice has a `Condition` that is a JSONata expression, and the state has a `Default` state for no match. The expression is evaluated against the state's input, so it can refer to `$states.input`. Use `Condition` instead of the JSONPath fields such as `Variable` and `StringEquals`.

```json
{
  "QueryLanguage": "JSONata",
  "Type": "Choice",
  "Choices": [
    {
      "Condition": "{% $states.input.total > 100 %}",
      "Next": "ManagerApproval"
    }
  ],
  "Default": "AutoApprove"
}
```

## 82: What is the Assign field, and how do you use it?

`Assign` stores values in workflow variables that later states can read. In JSONata, you write a map of variable names to expressions, for example `"orderId": "{% $states.input.orderId %}"`. Later states read the variable as `$orderId`. Variables are available for the rest of the execution.

## 83: What are the limits on Step Functions variables?

All variables in one execution together can use up to 10 MiB. Variables are set with `Assign` and are read by name in JSONata expressions. A variable set in one state is visible to the states that run after it.

## 84: How do Arguments and Output differ?

`Arguments` shapes the input sent to an action, such as the payload for a Lambda call. `Output` shapes what the state returns to the next state. Both take JSONata expressions or plain JSON values, and both are available only when `QueryLanguage` is JSONata.

## 85: How do you call a service with an optimized integration?

Set the Task state's `Resource` to the optimized ARN, such as `arn:aws:states:::dynamodb:getItem`. Pass the API parameters in `Arguments` for JSONata or `Parameters` for JSONPath. Optimized integrations handle some service-specific details, such as formatting, for you.

## 86: What is the difference between an optimized integration and an SDK integration?

An optimized integration is a built-in Step Functions integration with a shortened ARN, and it supports `.sync` and `.waitForTaskToken` patterns on some services. An SDK integration calls any AWS API directly, using a Resource such as `arn:aws:states:::aws-sdk:s3:getObject`. Use the optimized form when it exists, and the SDK form for other API actions.

## 87: What does the .sync suffix do?

The `.sync` suffix tells Step Functions to wait for the called job to finish. For example, `arn:aws:states:::ecs:runTask.sync` starts a task and moves on only after the task stops. Without `.sync`, the state moves on as soon as the call returns.

## 88: What is the waitForTaskToken pattern?

The `.waitForTaskToken` pattern pauses the workflow until an outside system sends back the task token. Step Functions passes the token in the request, and the workflow waits until `SendTaskSuccess` or `SendTaskFailure` is called with that token. This is useful when a human or a slow external system must finish the step.

## 89: How do you send the task token to a queue for a waitForTaskToken call?

In a JSONPath workflow, use the context object `$$.Task.Token` in `Parameters`. In a JSONata workflow, use `$states.context.Task.Token` in `Arguments`. The worker reads the token from the message and later calls `SendTaskSuccess` with it.

```json
{
  "QueueForApproval": {
    "Type": "Task",
    "Resource": "arn:aws:states:::sqs:sendMessage.waitForTaskToken",
    "Arguments": {
      "QueueUrl": "https://sqs.us-east-1.amazonaws.com/123456789012/approvals",
      "MessageBody": {
        "orderId": "{% $states.input.orderId %}",
        "taskToken": "{% $states.context.Task.Token %}"
      }
    },
    "End": true
  }
}
```

## 90: How do you report a successful callback from Node.js?

Call `SendTaskSuccessCommand` from `@aws-sdk/client-sfn` with the `taskToken` and an `output` JSON string. The waiting execution resumes with that output. Use `SendTaskHeartbeatCommand` to keep a long callback from timing out.

```js
import { SFNClient, SendTaskSuccessCommand } from "@aws-sdk/client-sfn";

const sfn = new SFNClient({ region: "us-east-1" });

await sfn.send(
  new SendTaskSuccessCommand({
    taskToken: "AQCEAAAAKgAAAAMAAAAAAAAAA...",
    output: JSON.stringify({ approved: true }),
  }),
);
```

## 91: How do you limit concurrency in a Map state?

Set `MaxConcurrency` on the Map state. A value of 0 means no limit in inline mode, but it is a good idea to set a number to protect downstream services. The state runs at most that many iterations at a time.

## 92: What is a Distributed Map?

A Distributed Map runs each item as a child workflow execution. It can read items from Amazon S3 with an `ItemReader`, run up to 10,000 child executions in parallel, and write results with a `ResultWriter`. It avoids the 25,000-event history limit of a single execution, so it suits large batches.

## 93: How does a Distributed Map read items from S3?

Set an `ItemReader` with a `Resource` of `arn:aws:states:::s3:getObject` for a single object or `arn:aws:states:::s3:listObjectsV2` for many. Then set `ReaderConfig` for the input format, such as JSON or CSV. Step Functions reads the items in batches and runs one child per item or per batch.

## 94: What is ProcessorConfig in a Distributed Map?

`ProcessorConfig` sets the mode for the Map. Use `Mode` of `DISTRIBUTED` for a Distributed Map or `INLINE` for an inline Map. `ExecutionType` picks `STANDARD` or `EXPRESS` for the child executions. Express children are faster and cheaper for short work.

## 95: What is the Wait state with a timestamp?

A Wait state can pause until a fixed time by using `Timestamp`, or until a time read from the input by using `TimestampPath` in JSONPath. In JSONata, the Wait state takes an expression for its timestamp instead. The execution stays idle while it waits, and the timestamp must be in ISO 8601 format.

## 96: How do you move a failed Standard execution forward again?

Use `RedriveExecutionCommand` from `@aws-sdk/client-sfn` on the execution. Redrive restarts the failed or aborted execution from the point of failure and keeps the earlier work. It works only for Standard executions within the 14-day redrive window.

```js
import { SFNClient, RedriveExecutionCommand } from "@aws-sdk/client-sfn";

const sfn = new SFNClient({ region: "us-east-1" });

await sfn.send(
  new RedriveExecutionCommand({
    executionArn:
      "arn:aws:states:us-east-1:123456789012:execution:order-flow:order-o-100",
  }),
);
```

## 97: What is a Step Functions alias?

An alias is a named pointer to one or more state machine versions. You create one with `CreateStateMachineAlias`. The alias can split traffic between two versions with weights, which allows a gradual rollout.

## 98: How do you start an execution from an alias?

Pass the alias ARN instead of the state machine ARN to `StartExecution`. The alias chooses the version, and it can change to a new version without you changing the calling code. The execution keeps the version it started with.

## 99: How do you test a single state without running the whole workflow?

Use the `TestState` API. Pass the state definition as JSON, a role ARN and an input. It runs only that state and returns its output, so you can check a Choice rule or an input path quickly. It does not start a full execution.

## 100: How do you test a whole state machine locally?

AWS does not give you a full local runtime for Step Functions. Teams commonly use the Step Functions Local Docker image for offline runs, use `TestState` for single states, and write integration tests that start a real execution in a test account.

# Advanced Questions (101-150)

## 101: How does EventBridge deliver events, and what does at-least-once mean here?

EventBridge routes each event to every matching rule and target, and it retries failed deliveries. A target may therefore receive the same event more than once. Design consumers to be idempotent, for example by storing the event `id` and skipping IDs that were already processed.

## 102: How would you design an idempotent consumer for EventBridge events?

Store the event `id` in a table with a conditional write, such as a DynamoDB `PutItem` with `attribute_not_exists`. If the write fails, the event was already handled, so return success without repeating the side effect. Keep the write and the side effect in one transaction where the target supports it.

## 103: What is the difference between a rule's event bus and cross-account delivery in terms of permissions?

Within one account, a rule needs permission to call the target, which is either a resource policy on the target or a role on the rule's target. Across accounts, the receiving bus needs a resource policy that allows `events:PutEvents` from the sending account. The sender still needs a rule and a target that points at that bus.

## 104: How do you control access to a bus with a resource policy?

Use `PutPermission` to add a statement to the bus policy, or write a policy with conditions such as the source account or the organization ID. A conditional policy can allow only accounts in an AWS Organization. Keeping the policy narrow protects a shared bus from events you did not expect.

## 105: How does an event pattern handle nested arrays?

EventBridge matches arrays inside the event by looking at each element. A pattern matches when at least one element satisfies the condition. Negative operators such as `anything-but` and `exists: false` behave differently with arrays, so test them with real samples before you deploy.

## 106: What is the event pattern size limit, and how do you stay within it?

Each rule pattern has a size limit that is set by the service quotas for your account. Large patterns often come from long lists of values. Move long allowlists into several rules, or match on one field and filter the rest in the target.

## 107: How would you route an event to a different target based on the event type with one bus?

Create one rule per event type on the bus, each with its own pattern and its own target. Alternatively, use one rule that matches several types with a list in `detail-type` and let the target handle the branch. Separate rules are easier to test, monitor and disable.

## 108: How would you implement the saga pattern with Step Functions?

Write each forward step as a Task state, and attach a `Catch` to each step that routes to a compensation state. Compensation states undo the completed steps in reverse order, such as refunding a payment or releasing a reservation. End each path in a `Fail` or `Succeed` state so the outcome is explicit.

```json
{
  "ReserveStock": {
    "Type": "Task",
    "Resource": "arn:aws:states:::lambda:invoke",
    "Arguments": {
      "FunctionName": "reserve-stock",
      "Payload": "{% $states.input %}"
    },
    "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "RefundPayment" }],
    "Next": "ShipOrder"
  }
}
```

## 109: How do you handle partial failures inside a Distributed Map?

Set `ToleratedFailurePercentage` or `ToleratedFailureCount` on the Map state so the run continues when some children fail. Use a `ResultWriter` to write each child's status to S3, then read the failures from the output. Redrive the failed children later if they are recoverable.

## 110: How do you find which Distributed Map children failed?

Read the manifest written by the `ResultWriter` in S3, which lists each child execution and its status. You can also query the child executions from the parent execution's history. Use the manifest for large runs, because the history is limited in size.

## 111: What are the Step Functions limits you would design around for long workflows?

A Standard execution keeps up to 25,000 events in its history, and a payload between states is limited to 256 KB. Long loops can reach the history limit, so move bulk work into a Distributed Map or split the workflow into child executions. Keep large data in S3 and pass only references between states.

## 112: What happens when a Standard execution hits the history limit?

The execution fails, so it does not finish the work. You avoid this by moving loops into a Distributed Map, which runs its items as child executions with their own history, or by starting child workflows with `startExecution.sync` for each batch.

## 113: How do you pass large data between states?

Store the large object in Amazon S3 or DynamoDB and pass its key or ARN in the state payload. The limit for input and output data on each state is 256 KB, and workflow variables can hold up to 10 MiB in total. Refer to the data by pointer whenever it grows beyond that.

## 114: Why does Express suit high-volume workflows, and what are its trade-offs?

Express workflows start faster and cost less per run at high volume, and they support synchronous calls with `StartSyncExecution`. The trade-offs are the five-minute limit, at-least-once execution, and no redrive for failed executions. Choose Standard when you need exactly-once steps, long waits or an audit trail.

## 115: How do you get execution logs for an Express workflow?

Turn on CloudWatch Logs for the state machine with the logging configuration. Choose the log level and whether to include execution data. Express workflows write their history to CloudWatch Logs rather than to the Step Functions console history.

## 116: How do you use StartSyncExecution safely?

Call it from a short, synchronous path such as an API Gateway integration, and keep the workflow well under the five-minute limit. Set a timeout on the caller, and handle the case where the execution fails or times out. Retries from the caller can start a second execution, so make the workflow idempotent.

## 117: How do you protect a state machine that calls a rate-limited API?

Set `MaxConcurrency` on the Map state that makes the calls, and add `Retry` with `JitterStrategy` of `FULL` and a `BackoffRate` above 1. For EventBridge API destinations, set the invocation rate limit on the destination. These two controls together spread out bursts.

## 118: What is JitterStrategy in a Retry block?

`JitterStrategy` adds randomness to the wait time between retries. Setting it to `FULL` picks a random delay between zero and the computed interval. This prevents many failing executions from retrying at the same moment and overloading the same service.

## 119: How do you design a fan-out workflow that aggregates results?

Use a Map or Parallel state for the fan-out, and use `ResultPath` or `Output` to collect results into an array. Then a final Task state combines them. For large fan-outs, use a Distributed Map with a `ResultWriter` and an aggregate step that reads the results from S3.

## 120: How do you make an Express workflow observable?

Turn on logging at the `ALL` level with execution data, and emit custom metrics or traces from each Task. Use X-Ray tracing on the state machine to see service calls in a service map. Include the execution ID in every log line so logs can be matched to a run.

## 121: How do you pass the trace context from EventBridge to Step Functions?

Put the trace header in the event `detail`, and have the Step Functions input carry it into the Task states. Each Lambda then reads it and continues the trace. X-Ray and CloudWatch can then follow one request from the event to the end of the workflow.

## 122: How do Step Functions optimized integrations differ from calling a Lambda through the SDK?

An optimized integration is run by Step Functions itself, so it needs no Lambda code and handles retries, IAM and output formatting for the service. A Lambda SDK call runs your code, which costs more and needs more code to handle errors. Prefer the optimized integration for simple API calls.

## 123: How do you pass a result between two AWS accounts with Step Functions?

Create a role in the target account that trusts the Step Functions execution role, and grant it only the actions it needs. Then set the `Credentials` field with the role ARN on the Task state, so that call runs with those permissions. Keep the cross-account flow small and audit it, since the calling account now has a path into the other account.

## 124: How do you version a state machine in production?

Publish a version each time you release a new definition with `PublishStateMachineVersion`. Create an alias that points to the current version and move the alias to the new version after tests pass. Keep the old version available so you can roll back by moving the alias back.

## 125: How would you release a new Step Functions definition with a canary rollout?

Create an alias with two versions in its routing configuration, such as 90 percent on the old version and 10 percent on the new one. Watch the failure metrics, then change the weights step by step. Set the weight to 100 percent on the new version when the rollout is safe.

## 126: What is the difference between StopExecution and a Fail state?

A Fail state is part of the definition, and it ends the execution as a planned failure with an `Error` and `Cause` chosen by the author. `StopExecution` is an external action that ends a running execution from outside. Use Fail to model business failures, and StopExecution for operators or timeouts managed by another system.

## 127: How do you make a Choice state safe for unexpected data?

Always include a `Default` branch, and make each condition check that the field exists before it compares the value. In JSONata, use `$exists` or a default value in the expression. Without a default, an unmatched input fails the execution with a `States.NoChoiceMatched` error.

## 128: How do you check which version of the JSONata engine a workflow uses?

Step Functions runs a fixed JSONata version, which the transforming-data docs name, and only the functions and syntax of that version are available. Test your expressions with `TestState` against the same definition you deploy. Keep the JSONata expressions short, and move complex logic into a Lambda function if it grows hard to read.

## 129: How does the context object differ between JSONPath and JSONata?

In JSONPath, you read the context object with `$$`, such as `$$.Execution.Id` or `$$.Task.Token`. In JSONata, the same data is in `$states.context`, such as `$states.context.Execution.Id`. The two sets of names are not interchangeable, so a migration must update every reference.

## 130: How would you migrate a JSONPath workflow to JSONata?

Set `QueryLanguage` to `JSONata` on one state at a time, and replace `InputPath`, `Parameters`, `ResultSelector`, `ResultPath` and `OutputPath` with `Arguments`, `Output` and `Assign`. Replace `$$` references with `$states.context`. Test each state with `TestState` and run a full execution in a test account before you move production traffic.

## 131: How does TestState help you test a Choice or Map state?

`TestState` runs one state with the input you pass and returns the output or the next state name. You can pass an `inspectionLevel` to get more detail on each step. It helps you check a Choice branch or the items of a Map without starting a full execution, which keeps tests fast.

## 132: How do you handle the EventBridge target's failure without losing events?

Set a retry policy on the target, and a DLQ on the target that is an SQS queue. Monitor the queue depth with an alarm. Replay the events from the queue after the consumer is fixed. Keep the DLQ encrypted and set its retention period to cover the time you need to recover.

## 133: How do you build an event-driven pipeline with EventBridge Pipes and Step Functions?

Use a Pipe with an SQS source that filters for the events you want. Add a Lambda enrichment step if the event needs extra data, then set a Step Functions state machine as the target. The Pipe handles batching and polling, and the state machine runs the business steps with retries and compensations.

## 134: How does EventBridge handle SaaS partner events?

Partners publish events to a partner event source that you accept in your account. The partner event source creates a partner bus, and you create rules on that bus like any other bus. Partner events follow the same event envelope and pattern syntax as AWS events.

## 135: What is the difference between a Step Functions Express child in a Map and a Standard child?

An Express child is cheaper and faster for short work, but it has at-least-once behavior and its own five-minute limit. A Standard child gets exactly-once execution and its own history, and it can run for up to a year. Use Express for high-volume short items and Standard for work that changes data.

## 136: How would you prevent duplicate side effects when a Standard state is retried?

Pass an idempotency key, such as the execution ID plus the state name, into the service call. Use a conditional write or the service's idempotency token where it exists. This makes repeated calls produce one effect even when Step Functions retries the state.

## 137: What are the main security controls for EventBridge?

Use IAM policies on the callers and resource policies on buses to control who can put events. Use role-based targets with the smallest permissions possible. Encrypt archives and connections, and use VPC endpoints or PrivateLink for API destinations on private networks.

## 138: What are the main security controls for Step Functions?

Give each state machine its own execution role with only the actions it needs. Use the resource-scoped permissions in IAM for each integration. Encrypt the data with a customer managed KMS key, and limit who can call `StopExecution` and `RedriveExecution`.

## 139: How do you keep secrets out of a state machine definition?

Do not put secrets in the ASL, because the definition is visible to anyone who can read the state machine. Store secrets in Secrets Manager or Parameter Store, and read them in a Lambda or through a Step Functions integration that fetches them at run time. Pass only the secret's name through the workflow.

## 140: How would you monitor an EventBridge rule for failed deliveries?

Watch the `FailedInvocations` and `Invocations` metrics for each target in CloudWatch. Set an alarm on a rise in failed invocations. Pair the alarm with the target's DLQ depth, so you can see the failures and the events that were not delivered.

## 141: How would you monitor a Step Functions state machine?

Use CloudWatch metrics such as `ExecutionsFailed`, `ExecutionsTimedOut` and `ExecutionThrottled`. Set alarms on the failed count and on execution duration. For detail, use X-Ray tracing and the execution history in the console.

## 142: How do you handle throttling of Step Functions executions?

Standard and Express have per-account rates for starting executions. When you hit a throttle, the start call returns an error that you can retry with backoff. Smooth bursts by putting work in a queue and having a consumer start executions at a steady rate.

## 143: When would you choose EventBridge Scheduler over a Step Functions Wait loop?

Use Scheduler when the job starts at a time, repeats on a schedule or runs once at a set time, because it keeps the timing outside the workflow. A Wait loop fits a workflow that must pause between steps within one execution. Scheduler also avoids paying for a long-running execution that only waits.

## 144: How do you run a job once per day across many time zones with Scheduler?

Create one schedule per time zone, or one schedule with a time zone set in `ScheduleExpressionTimezone`. Each schedule can target the same Lambda or state machine with a different input for the zone. Scheduler handles daylight saving changes for you when you set the time zone.

## 145: How would you design an order workflow that must not charge a customer twice?

Use a Standard workflow with a Task state that calls the payment service with an idempotency key built from the order ID. Store the charge ID in the workflow state before moving on. If the execution retries, the payment service returns the same charge rather than creating a new one.

## 146: How would you migrate a large scheduled job from legacy rules to Scheduler?

Create the Scheduler schedules with the same expressions and targets, and run them alongside the legacy rules in a test account. Compare the results, then disable the legacy rule and delete it after a safe period. Keep the target idempotent so a short overlap does not cause double processing.

## 147: What is the difference between a Pipe's filter and a rule's event pattern?

Both use the same pattern syntax, but a Pipe filter runs before the enrichment step and works on events from one source. A rule matches events on a bus and can route to up to five targets. Use the filter to reduce the number of events a Pipe sends on, and the rule to fan out to many targets.

## 148: How do you test an EventBridge event pattern before you deploy it?

Use the console's pattern test to check a sample event against the pattern. From code, use `TestEventPatternCommand` in `@aws-sdk/client-eventbridge`, passing the pattern and the event as JSON. This lets you run the same check in a unit test before a rule changes.

```js
import {
  EventBridgeClient,
  TestEventPatternCommand,
} from "@aws-sdk/client-eventbridge";

const client = new EventBridgeClient({ region: "us-east-1" });

const { Result } = await client.send(
  new TestEventPatternCommand({
    EventPattern: JSON.stringify({
      source: ["shop.orders"],
      "detail-type": ["OrderPlaced"],
    }),
    Event: JSON.stringify({
      source: "shop.orders",
      "detail-type": "OrderPlaced",
      detail: {},
    }),
  }),
);

console.log(Result);
```

## 149: How would you design an archive and replay strategy for compliance?

Archive the bus with a pattern for the events that matter, and set the retention period to the compliance requirement. Keep the archive in the same region as the data it stores. Test a replay into a sandbox bus regularly, so you know the restore path works before you need it.

## 150: How would you explain the trade-offs between EventBridge and Step Functions in one architecture?

EventBridge routes events from producers to consumers and fans out to many targets without coupling them. Step Functions runs a stateful workflow with retries, branches and compensations for one business process. A common design uses EventBridge to start a Step Functions execution, and uses Step Functions to coordinate the steps after that.
