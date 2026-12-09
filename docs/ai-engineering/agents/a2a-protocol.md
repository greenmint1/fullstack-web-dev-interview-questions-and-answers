# Agent-to-Agent (A2A) Protocol Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target the A2A protocol specification version 1.0 (the 1.x line, which renamed the JSON-RPC methods and enums from the 0.3 release) and the JavaScript SDK `@a2a-js/sdk` 1.3.0 on Node.js 20 or newer. Names from the older 0.3 release are labeled as legacy where candidates still meet them.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Agent-to-Agent (A2A) protocol?](#1-what-is-the-agent-to-agent-a2a-protocol)
- [2: Who created A2A and who maintains it now?](#2-who-created-a2a-and-who-maintains-it-now)
- [3: What problem does A2A solve?](#3-what-problem-does-a2a-solve)
- [4: How is A2A different from MCP?](#4-how-is-a2a-different-from-mcp)
- [5: What roles take part in an A2A exchange?](#5-what-roles-take-part-in-an-a2a-exchange)
- [6: What is an A2A server?](#6-what-is-an-a2a-server)
- [7: What is an A2A client?](#7-what-is-an-a2a-client)
- [8: What is an Agent Card?](#8-what-is-an-agent-card)
- [9: Where is the Agent Card published?](#9-where-is-the-agent-card-published)
- [10: Which fields does an Agent Card contain?](#10-which-fields-does-an-agent-card-contain)
- [11: What is a skill in an Agent Card?](#11-what-is-a-skill-in-an-agent-card)
- [12: What is the supportedInterfaces field?](#12-what-is-the-supportedinterfaces-field)
- [13: Which transports does A2A support?](#13-which-transports-does-a2a-support)
- [14: What is a task in A2A?](#14-what-is-a-task-in-a2a)
- [15: What is a message in A2A?](#15-what-is-a-message-in-a2a)
- [16: What is a part?](#16-what-is-a-part)
- [17: What fields can a part have?](#17-what-fields-can-a-part-have)
- [18: What is an artifact?](#18-what-is-an-artifact)
- [19: What is the difference between a message and an artifact?](#19-what-is-the-difference-between-a-message-and-an-artifact)
- [20: What is contextId for?](#20-what-is-contextid-for)
- [21: What is taskId for?](#21-what-is-taskid-for)
- [22: What roles can a message have?](#22-what-roles-can-a-message-have)
- [23: What are the task states in A2A?](#23-what-are-the-task-states-in-a2a)
- [24: What is a terminal task state?](#24-what-is-a-terminal-task-state)
- [25: What are the interrupted task states?](#25-what-are-the-interrupted-task-states)
- [26: What does the SendMessage method do?](#26-what-does-the-sendmessage-method-do)
- [27: What does SendStreamingMessage do?](#27-what-does-sendstreamingmessage-do)
- [28: What does GetTask do?](#28-what-does-gettask-do)
- [29: What does CancelTask do?](#29-what-does-canceltask-do)
- [30: What does ListTasks do?](#30-what-does-listtasks-do)
- [31: What does SubscribeToTask do?](#31-what-does-subscribetotask-do)
- [32: What does GetExtendedAgentCard do?](#32-what-does-getextendedagentcard-do)
- [33: What are push notifications in A2A?](#33-what-are-push-notifications-in-a2a)
- [34: What does capabilities.streaming mean?](#34-what-does-capabilitiesstreaming-mean)
- [35: Which JSON-RPC version does A2A use?](#35-which-json-rpc-version-does-a2a-use)
- [36: What is the A2A-Version header?](#36-what-is-the-a2a-version-header)
- [37: What is the difference between the agent version and the protocol version?](#37-what-is-the-difference-between-the-agent-version-and-the-protocol-version)
- [38: How does an Agent Card declare authentication?](#38-how-does-an-agent-card-declare-authentication)
- [39: Does A2A expose an agent's internal memory or tools?](#39-does-a2a-expose-an-agents-internal-memory-or-tools)
- [40: What is the official JavaScript SDK for A2A?](#40-what-is-the-official-javascript-sdk-for-a2a)
- [41: How do you install the JavaScript SDK for an Express server?](#41-how-do-you-install-the-javascript-sdk-for-an-express-server)
- [42: What are the main parts of the JavaScript SDK?](#42-what-are-the-main-parts-of-the-javascript-sdk)
- [43: What is an AgentExecutor?](#43-what-is-an-agentexecutor)
- [44: What does the execute method receive?](#44-what-does-the-execute-method-receive)
- [45: What is the ExecutionEventBus?](#45-what-is-the-executioneventbus)
- [46: What is DefaultRequestHandler?](#46-what-is-defaultrequesthandler)
- [47: What is InMemoryTaskStore used for?](#47-what-is-inmemorytaskstore-used-for)
- [48: How does a client read a remote Agent Card with the JavaScript SDK?](#48-how-does-a-client-read-a-remote-agent-card-with-the-javascript-sdk)
- [49: How does a client send a message with the JavaScript SDK?](#49-how-does-a-client-send-a-message-with-the-javascript-sdk)
- [50: What is the smallest useful server setup with the JavaScript SDK?](#50-what-is-the-smallest-useful-server-setup-with-the-javascript-sdk)

### Moderate Questions (51-100)

- [51: How do you mount the A2A server with Express?](#51-how-do-you-mount-the-a2a-server-with-express)
- [52: How do you read a stream of events with the JavaScript client?](#52-how-do-you-read-a-stream-of-events-with-the-javascript-client)
- [53: How do you cancel a task from the JavaScript client?](#53-how-do-you-cancel-a-task-from-the-javascript-client)
- [54: How do you poll a task with GetTask?](#54-how-do-you-poll-a-task-with-gettask)
- [55: When should a client stream and when should it poll?](#55-when-should-a-client-stream-and-when-should-it-poll)
- [56: How does input-required work across turns?](#56-how-does-input-required-work-across-turns)
- [57: How should a client handle AUTH_REQUIRED?](#57-how-should-a-client-handle-auth_required)
- [58: How do you set up push notifications?](#58-how-do-you-set-up-push-notifications)
- [59: How does a webhook receiver check that a push notification is genuine?](#59-how-does-a-webhook-receiver-check-that-a-push-notification-is-genuine)
- [60: What does SendMessage return?](#60-what-does-sendmessage-return)
- [61: How do you send a file to an agent?](#61-how-do-you-send-a-file-to-an-agent)
- [62: How do you send or return structured data?](#62-how-do-you-send-or-return-structured-data)
- [63: How do artifacts arrive when the output is large?](#63-how-do-artifacts-arrive-when-the-output-is-large)
- [64: What is a status update event?](#64-what-is-a-status-update-event)
- [65: How do skills help a client choose an agent?](#65-how-do-skills-help-a-client-choose-an-agent)
- [66: What are defaultInputModes and defaultOutputModes used for?](#66-what-are-defaultinputmodes-and-defaultoutputmodes-used-for)
- [67: How do you declare an API key in an Agent Card?](#67-how-do-you-declare-an-api-key-in-an-agent-card)
- [68: What OAuth options can an Agent Card describe?](#68-what-oauth-options-can-an-agent-card-describe)
- [69: How do you handle a TaskNotFound error?](#69-how-do-you-handle-a-tasknotfound-error)
- [70: Which standard JSON-RPC error codes can an A2A server return?](#70-which-standard-json-rpc-error-codes-can-an-a2a-server-return)
- [71: How would you implement a simple execute method that replies with a message?](#71-how-would-you-implement-a-simple-execute-method-that-replies-with-a-message)
- [72: How do you run a long task and publish progress?](#72-how-do-you-run-a-long-task-and-publish-progress)
- [73: How do you choose which interface a client uses?](#73-how-do-you-choose-which-interface-a-client-uses)
- [74: What does DefaultRequestHandler need to start?](#74-what-does-defaultrequesthandler-need-to-start)
- [75: What are the limits of the in-memory task store in production?](#75-what-are-the-limits-of-the-in-memory-task-store-in-production)
- [76: How do you keep a conversation going across several calls?](#76-how-do-you-keep-a-conversation-going-across-several-calls)
- [77: How do you add a durable task store?](#77-how-do-you-add-a-durable-task-store)
- [78: How is A2A different from calling another agent as a tool?](#78-how-is-a2a-different-from-calling-another-agent-as-a-tool)
- [79: How do you build an orchestrator that calls several agents?](#79-how-do-you-build-an-orchestrator-that-calls-several-agents)
- [80: How do you pass context to another agent without leaking data?](#80-how-do-you-pass-context-to-another-agent-without-leaking-data)
- [81: What is referenceTaskIds for?](#81-what-is-referencetaskids-for)
- [82: How do you version an agent?](#82-how-do-you-version-an-agent)
- [83: How do you serve both the 0.3 and 1.0 protocol versions?](#83-how-do-you-serve-both-the-03-and-10-protocol-versions)
- [84: What did 0.3 method names look like?](#84-what-did-03-method-names-look-like)
- [85: How do you test an A2A agent locally?](#85-how-do-you-test-an-a2a-agent-locally)
- [86: What is the difference between the JSON-RPC and HTTP+JSON bindings?](#86-what-is-the-difference-between-the-json-rpc-and-httpjson-bindings)
- [87: What is the metadata field for?](#87-what-is-the-metadata-field-for)
- [88: What are extensions in A2A?](#88-what-are-extensions-in-a2a)
- [89: How does a client know which skill to call?](#89-how-does-a-client-know-which-skill-to-call)
- [90: Why sign an Agent Card?](#90-why-sign-an-agent-card)
- [91: How does Agent Card caching work?](#91-how-does-agent-card-caching-work)
- [92: How do you get an extended card?](#92-how-do-you-get-an-extended-card)
- [93: What happens if a stream connection drops in the middle of a task?](#93-what-happens-if-a-stream-connection-drops-in-the-middle-of-a-task)
- [94: How do you handle a task that runs for a long time?](#94-how-do-you-handle-a-task-that-runs-for-a-long-time)
- [95: How do you limit what a remote agent can do?](#95-how-do-you-limit-what-a-remote-agent-can-do)
- [96: How do you log A2A traffic in a Node.js server?](#96-how-do-you-log-a2a-traffic-in-a-nodejs-server)
- [97: What is userBuilder for?](#97-what-is-userbuilder-for)
- [98: How do MCP and A2A work together in one system?](#98-how-do-mcp-and-a2a-work-together-in-one-system)
- [99: What mistakes are common in Agent Cards?](#99-what-mistakes-are-common-in-agent-cards)
- [100: What are the trade-offs of using A2A instead of a direct function or REST call?](#100-what-are-the-trade-offs-of-using-a2a-instead-of-a-direct-function-or-rest-call)

### Advanced Questions (101-150)

- [101: Walk through the lifecycle of a task from submission to completion.](#101-walk-through-the-lifecycle-of-a-task-from-submission-to-completion)
- [102: Why does a messageId matter for retries?](#102-why-does-a-messageid-matter-for-retries)
- [103: How are streaming events ordered?](#103-how-are-streaming-events-ordered)
- [104: How do you handle slow clients on a stream?](#104-how-do-you-handle-slow-clients-on-a-stream)
- [105: What delivery guarantees do push notifications give?](#105-what-delivery-guarantees-do-push-notifications-give)
- [106: What security risk does a push URL create?](#106-what-security-risk-does-a-push-url-create)
- [107: How do you stop replayed push notifications from being accepted?](#107-how-do-you-stop-replayed-push-notifications-from-being-accepted)
- [108: How do you verify an Agent Card signature?](#108-how-do-you-verify-an-agent-card-signature)
- [109: How would you host many agents behind one gateway?](#109-how-would-you-host-many-agents-behind-one-gateway)
- [110: How do you authorize access to individual skills?](#110-how-do-you-authorize-access-to-individual-skills)
- [111: Should an orchestrator forward the user's token to a downstream agent?](#111-should-an-orchestrator-forward-the-users-token-to-a-downstream-agent)
- [112: How do prompt injection risks apply across agents?](#112-how-do-prompt-injection-risks-apply-across-agents)
- [113: How can an agent leak data through artifacts?](#113-how-can-an-agent-leak-data-through-artifacts)
- [114: How do you rate limit an A2A server?](#114-how-do-you-rate-limit-an-a2a-server)
- [115: What changes when you run several server instances?](#115-what-changes-when-you-run-several-server-instances)
- [116: How do you propagate cancellation to downstream agents?](#116-how-do-you-propagate-cancellation-to-downstream-agents)
- [117: How should timeouts work across several hops?](#117-how-should-timeouts-work-across-several-hops)
- [118: How do you handle partial failure when fanning out to many agents?](#118-how-do-you-handle-partial-failure-when-fanning-out-to-many-agents)
- [119: How do you make an executor safe to retry?](#119-how-do-you-make-an-executor-safe-to-retry)
- [120: How do you correlate logs across agents?](#120-how-do-you-correlate-logs-across-agents)
- [121: How do you move from A2A 0.3 to 1.0 safely?](#121-how-do-you-move-from-a2a-03-to-10-safely)
- [122: How does a server route requests between the 0.3 and 1.0 dialects?](#122-how-does-a-server-route-requests-between-the-03-and-10-dialects)
- [123: How do you choose between JSON-RPC, gRPC and HTTP+JSON?](#123-how-do-you-choose-between-json-rpc-grpc-and-httpjson)
- [124: When should a part use url and when should it use raw?](#124-when-should-a-part-use-url-and-when-should-it-use-raw)
- [125: How do you handle very large outputs in artifacts?](#125-how-do-you-handle-very-large-outputs-in-artifacts)
- [126: How do you rebuild a streamed artifact on the client?](#126-how-do-you-rebuild-a-streamed-artifact-on-the-client)
- [127: What should a client do when a task enters AUTH_REQUIRED in the middle of a stream?](#127-what-should-a-client-do-when-a-task-enters-auth_required-in-the-middle-of-a-stream)
- [128: How do you avoid losing context in a long input-required flow?](#128-how-do-you-avoid-losing-context-in-a-long-input-required-flow)
- [129: How do you trust agents from a registry?](#129-how-do-you-trust-agents-from-a-registry)
- [130: How do agents behind a firewall take part in A2A?](#130-how-do-agents-behind-a-firewall-take-part-in-a2a)
- [131: How do you test an A2A server against the spec?](#131-how-do-you-test-an-a2a-server-against-the-spec)
- [132: How do you load test an A2A server with streams?](#132-how-do-you-load-test-an-a2a-server-with-streams)
- [133: How do you shut down a server without breaking open tasks?](#133-how-do-you-shut-down-a-server-without-breaking-open-tasks)
- [134: What memory risks does the in-memory task store have, and how do you fix them?](#134-what-memory-risks-does-the-in-memory-task-store-have-and-how-do-you-fix-them)
- [135: How should an executor map its own errors to task states?](#135-how-should-an-executor-map-its-own-errors-to-task-states)
- [136: How do you log A2A messages without leaking personal data?](#136-how-do-you-log-a2a-messages-without-leaking-personal-data)
- [137: How do you decide where one agent ends and another begins?](#137-how-do-you-decide-where-one-agent-ends-and-another-begins)
- [138: How do you prevent a call loop between two agents?](#138-how-do-you-prevent-a-call-loop-between-two-agents)
- [139: How do you cap the number of hops in a chain of agents?](#139-how-do-you-cap-the-number-of-hops-in-a-chain-of-agents)
- [140: How do you control the cost of a fan-out to many agents?](#140-how-do-you-control-the-cost-of-a-fan-out-to-many-agents)
- [141: How do you run an agent in several regions?](#141-how-do-you-run-an-agent-in-several-regions)
- [142: How do you handle changes to an Agent Card that clients have cached?](#142-how-do-you-handle-changes-to-an-agent-card-that-clients-have-cached)
- [143: How does a client pick among several interfaces with different protocol versions?](#143-how-does-a-client-pick-among-several-interfaces-with-different-protocol-versions)
- [144: How would you design an orchestrator that uses both A2A and MCP?](#144-how-would-you-design-an-orchestrator-that-uses-both-a2a-and-mcp)
- [145: How would you onboard a partner agent that uses OAuth client credentials?](#145-how-would-you-onboard-a-partner-agent-that-uses-oauth-client-credentials)
- [146: How would you build an approval workflow that waits for a human?](#146-how-would-you-build-an-approval-workflow-that-waits-for-a-human)
- [147: How would you migrate a 0.3 server to 1.0 while keeping both bindings?](#147-how-would-you-migrate-a-03-server-to-10-while-keeping-both-bindings)
- [148: A task has been in TASK_STATE_WORKING for an hour. How do you debug it?](#148-a-task-has-been-in-task_state_working-for-an-hour-how-do-you-debug-it)
- [149: How would you set service levels for agent calls?](#149-how-would-you-set-service-levels-for-agent-calls)
- [150: What would you check before exposing an agent to other companies?](#150-what-would-you-check-before-exposing-an-agent-to-other-companies)

---

# Easy Questions (1-50)

## 1: What is the Agent-to-Agent (A2A) protocol?

A2A is an open protocol that lets AI agents talk to each other over the network. An agent built with one framework or vendor can find another agent, send it a request, follow the work as it runs and receive the results, without either side sharing its memory, prompts, tools or internal state. The spec is published at a2a-protocol.org and the code is maintained in the a2aproject GitHub organization.

## 2: Who created A2A and who maintains it now?

Google announced A2A in April 2025 with more than 50 partner companies. Later in 2025 the project moved to the Linux Foundation as a neutral, open governance project. Anyone can read the spec and send changes through the GitHub repositories.

## 3: What problem does A2A solve?

Without a shared protocol, every pair of agents needs custom glue code, such as a home-made HTTP API and a home-made way to report progress. A2A gives agents one common way to describe themselves, one message format, one task model and one set of methods. That means a team can connect an agent from another company without reading its source code.

## 4: How is A2A different from MCP?

MCP (Model Context Protocol) connects one model or agent to tools, resources and prompts that a server provides. A2A connects one agent to another agent, and the other agent may use its own tools and models to do the work. In a typical system both are used: MCP inside each agent to reach tools, and A2A between agents to delegate work.

## 5: What roles take part in an A2A exchange?

The agent that sends requests is the client. The agent that receives requests and does the work is the server, sometimes called the remote agent. One program can play both roles at different times, for example an orchestrator agent that calls several specialist agents.

## 6: What is an A2A server?

An A2A server is an HTTP service that publishes an Agent Card, accepts messages, creates and updates tasks, and returns results. The server decides how the work is done. It may call a language model, run code, or call other agents. The caller only sees the A2A interface.

## 7: What is an A2A client?

An A2A client is code that reads a remote agent's Agent Card, sends it messages and reads the replies. A client may be a person's app, a backend service or another agent. The client does not need to know which model or framework the remote agent uses.

## 8: What is an Agent Card?

The Agent Card is a JSON document that describes an agent. It holds the agent's name, description, version, the URLs and transports where it can be reached, its capabilities such as streaming, its default input and output modes, and a list of skills. Clients read the card first to decide whether the agent fits the job and how to call it.

## 9: Where is the Agent Card published?

The card is served at the well-known path `/.well-known/agent-card.json` on the agent's host. A client that only knows the base URL can fetch that path to learn everything else. Authenticated clients can also call the GetExtendedAgentCard method for a richer card (see question 32).

## 10: Which fields does an Agent Card contain?

The required fields are `name`, `description`, `supportedInterfaces`, `version`, `capabilities`, `defaultInputModes`, `defaultOutputModes` and `skills`. Optional fields include security schemes, signatures and an icon or documentation URL. The exact field names follow the 1.0 spec, so check the spec page before writing a card by hand.

```json
{
  "name": "Expense Agent",
  "description": "Reads receipts and files expense reports.",
  "version": "1.0.0",
  "supportedInterfaces": [
    {
      "url": "https://expenses.example.com/a2a",
      "protocolBinding": "JSONRPC",
      "protocolVersion": "1.0"
    }
  ],
  "capabilities": { "streaming": true, "pushNotifications": false },
  "defaultInputModes": ["text/plain", "application/pdf"],
  "defaultOutputModes": ["text/plain", "application/json"],
  "skills": [
    {
      "id": "file-expense",
      "name": "File an expense",
      "description": "Creates an expense report from a receipt.",
      "tags": ["finance", "receipts"]
    }
  ]
}
```

## 11: What is a skill in an Agent Card?

A skill is one thing the agent can do, described for a human or another agent to read. Each skill has an `id`, a `name`, a `description`, optional `tags` and optional `examples`. Skills help a client choose the right agent. They are not function signatures, so the client still sends natural language or parts and the agent decides how to act.

## 12: What is the supportedInterfaces field?

`supportedInterfaces` is a list of places where the agent can be reached. Each entry has a URL, a protocol binding (the transport, such as JSON-RPC, gRPC or HTTP+JSON) and the protocol version it speaks. The list is ordered by preference, so the first entry the client understands is the one it should use.

## 13: Which transports does A2A support?

A2A defines three standard bindings: JSON-RPC 2.0 over HTTP, gRPC, and HTTP+JSON (a REST-style API). An agent may also define a custom binding. An agent can publish more than one interface so that different clients can use the transport they already have.

## 14: What is a task in A2A?

A task is the unit of work that an agent accepts from a client. It has an `id`, a `contextId`, a `status` with a state, optional `artifacts` for results, and a `history` of messages. Tasks let a client come back later, check progress, cancel the work, or subscribe to updates. Not every request creates a long task, because a short request may get a direct message back.

## 15: What is a message in A2A?

A message is one turn of communication. It has a required `messageId`, a `role` that says who sent it, a list of `parts` that hold the content, and optional `contextId`, `taskId`, `metadata`, `extensions` and `referenceTaskIds` fields.

## 16: What is a part?

A part is one piece of content inside a message or an artifact. A part holds text, raw bytes, a URL or structured data. Each part can also carry a `filename`, a `mediaType` (a MIME type) and `metadata`. A message can mix parts, for example a text instruction, a PDF and a JSON object in one turn.

## 17: What fields can a part have?

A part has exactly one content field: `text`, `raw`, `url` or `data`. `text` is a string, `raw` is binary content sent inline, `url` points to content stored elsewhere, and `data` is a structured JSON value. Parts can also set `filename`, `mediaType` and `metadata`.

```js
const message = {
  messageId: crypto.randomUUID(),
  role: "ROLE_USER",
  parts: [
    { text: "File this receipt for the March trip." },
    {
      url: "https://files.example.com/receipt-771.pdf",
      mediaType: "application/pdf",
      filename: "receipt-771.pdf",
    },
  ],
};
```

## 18: What is an artifact?

An artifact is a result that the agent produces while or after doing a task, such as a report, an image or a generated file. Artifacts have an `artifactId`, an optional `name` and `description`, a list of `parts` and optional `metadata` and `extensions`. Keeping results as artifacts, not as chat text, lets the client store or show each output on its own.

## 19: What is the difference between a message and an artifact?

A message is conversation: what the user asked and what the agent said back. An artifact is output: the file, data or document that the task produced. A task can have many messages in its history and many artifacts, and the two are kept apart so a client can show the chat and the results separately.

## 20: What is contextId for?

`contextId` groups related messages and tasks into one conversation. If a client sends a second message with the same `contextId`, the agent can use the earlier history. The server may create a new `contextId` when the client does not send one, and it returns the value so the client can keep using it.

## 21: What is taskId for?

`taskId` names one task on one agent. A client sends it when it wants to continue or inspect a task that already exists, for example to answer a question the agent asked or to call GetTask. Clients must not invent their own task IDs unless the spec allows it for the operation being used.

## 22: What roles can a message have?

The 1.0 spec uses the enum values `ROLE_USER` for messages from the client and `ROLE_AGENT` for messages from the agent. The 0.3 release used the lowercase strings `user` and `agent`, so code written for 0.3 must be updated.

## 23: What are the task states in A2A?

The task state enum includes `TASK_STATE_SUBMITTED`, `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_AUTH_REQUIRED`, `TASK_STATE_COMPLETED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` and `TASK_STATE_REJECTED`. There is also `TASK_STATE_UNSPECIFIED` as a default that a client should not expect in normal responses.

## 24: What is a terminal task state?

A terminal state is one where the task has finished and will not change again. In A2A these are `TASK_STATE_COMPLETED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` and `TASK_STATE_REJECTED`. A client that gets one of these can read the final artifacts and stop polling.

## 25: What are the interrupted task states?

`TASK_STATE_INPUT_REQUIRED` means the agent needs more information from the client before it can go on. `TASK_STATE_AUTH_REQUIRED` means the agent needs the client to complete an authorization step. The task is paused, not finished, and the client sends a new message on the same task to continue.

## 26: What does the SendMessage method do?

SendMessage is the basic call that sends a message to an agent and waits for a reply. The reply is either a direct `Message` or a `Task`, depending on what the agent decides. In the JSON-RPC binding it is called `SendMessage`, and in the HTTP+JSON binding it is `POST /message:send`.

## 27: What does SendStreamingMessage do?

SendStreamingMessage works like SendMessage, but the server keeps the connection open and sends a stream of events as the work progresses. Events include status changes and artifact updates. The JSON-RPC binding uses the method name `SendStreamingMessage`, and the HTTP+JSON binding uses `POST /message:stream`.

## 28: What does GetTask do?

GetTask returns the current state of a task, including its status, artifacts and history, when given the task ID. A client uses it to check on a task it started earlier, for example after a restart or when it did not keep the stream open. The HTTP+JSON binding uses `GET /tasks/{id}`.

## 29: What does CancelTask do?

CancelTask asks the agent to stop a running task. The agent may accept the request and move the task to `TASK_STATE_CANCELED`, or it may refuse if the task has already finished. The HTTP+JSON binding uses `POST /tasks/{id}:cancel`.

## 30: What does ListTasks do?

ListTasks returns a page of tasks that the agent knows about, usually filtered by a context or by state. It is useful for dashboards and for recovering a client's work after a crash. The HTTP+JSON binding uses `GET /tasks`.

## 31: What does SubscribeToTask do?

SubscribeToTask opens a stream of updates for a task that already exists. It is the right call when a client lost its stream connection and wants to catch up. The HTTP+JSON binding uses `POST /tasks/{id}:subscribe`.

## 32: What does GetExtendedAgentCard do?

GetExtendedAgentCard returns a longer Agent Card that the public card does not show, such as skills only for certain customers. The caller must be authenticated. The method name is `GetExtendedAgentCard` in JSON-RPC and `GET /extendedAgentCard` in HTTP+JSON.

## 33: What are push notifications in A2A?

Push notifications let a client give the agent a webhook URL, and the agent then sends task updates to that URL when the state changes. This suits long jobs, where holding an open stream for hours is not practical. The agent must declare `pushNotifications` as true in its capabilities before a client can use this feature.

## 34: What does capabilities.streaming mean?

It is a flag in the Agent Card that says the agent supports SendStreamingMessage and SubscribeToTask. A client should check it before opening a stream. If the flag is false, the client should use SendMessage and GetTask polling instead.

## 35: Which JSON-RPC version does A2A use?

The JSON-RPC binding uses JSON-RPC 2.0. Each request has `jsonrpc` set to `"2.0"`, a `method` name, an `id` and `params`. Responses carry either a `result` or an `error` object with a numeric code and a message.

## 36: What is the A2A-Version header?

Clients send the `A2A-Version` HTTP header to say which protocol version they want the server to use, for example `1.0`. Servers that support more than one version use it to pick the right behavior. The header is part of the 1.0 transport rules, and examples in the spec show it with the value `0.3` as well as `1.0`.

## 37: What is the difference between the agent version and the protocol version?

The `version` field in the Agent Card is the version of the agent itself, which the owner changes when the agent's behavior changes. The `protocolVersion` in each entry of `supportedInterfaces` is the A2A version that the interface speaks. The two are separate, so an agent can upgrade its skills without changing the protocol, or the reverse.

## 38: How does an Agent Card declare authentication?

The card can include a `securitySchemes` map. Each scheme has a type, such as `APIKeySecurityScheme`, `HTTPAuthSecurityScheme`, `OAuth2SecurityScheme`, `OpenIdConnectSecurityScheme` or `MutualTlsSecurityScheme`. The card then states which scheme a client must use, so a client can get a token before it calls the agent.

## 39: Does A2A expose an agent's internal memory or tools?

No. A2A is built so that agents stay opaque to each other. The client sees the skills, the messages, the artifacts and the task states, but not the prompts, model choice, tool list or memory of the remote agent. This protects the remote company's work and keeps the interface small.

## 40: What is the official JavaScript SDK for A2A?

It is the npm package `@a2a-js/sdk`, written in TypeScript. It has a server side for building agents with Express and a client side that talks to any A2A agent. The package requires Node.js 20 or newer and is licensed under Apache-2.0.

## 41: How do you install the JavaScript SDK for an Express server?

Run `npm install @a2a-js/sdk express`. Express is a peer dependency for the Express helpers, so the app must install it too. The SDK also has a gRPC entry point, which needs its own dependencies.

```bash
npm install @a2a-js/sdk express
```

## 42: What are the main parts of the JavaScript SDK?

The root package holds shared types and the server core, such as `DefaultRequestHandler`, `InMemoryTaskStore` and the `AgentExecutor` interface. The `@a2a-js/sdk/server/express` entry point gives Express handlers for the Agent Card, JSON-RPC and REST. The `@a2a-js/sdk/client` entry point gives `ClientFactory` for calling remote agents.

## 43: What is an AgentExecutor?

An AgentExecutor is the class where your agent logic lives. The SDK calls its `execute` method when a message arrives and its `cancelTask` method when a client cancels a task. You write the code that calls your model or tools, and you publish the results through an event bus.

## 44: What does the execute method receive?

`execute(requestContext, eventBus)` receives a `RequestContext` with the incoming user message, the task and the IDs for the task and context. It also receives an `ExecutionEventBus` where the method publishes messages, status updates and artifacts. The method returns a promise that resolves when the work is done.

## 45: What is the ExecutionEventBus?

The ExecutionEventBus is the channel between your executor and the request handler. Each event you publish, such as a message, a status change or an artifact, is sent to the client in the right form, either as a normal response or as a stream event. The executor does not write HTTP responses itself.

## 46: What is DefaultRequestHandler?

DefaultRequestHandler is the SDK class that takes the Agent Card, a task store and your AgentExecutor. It routes each incoming request to the right operation, saves task state and passes events back to the client. The Express handlers wrap this object, so one handler can serve JSON-RPC, REST and the card at once.

## 47: What is InMemoryTaskStore used for?

InMemoryTaskStore keeps tasks in the process memory. It is the default store in the sample code and is fine for demos and tests. The data is lost on restart and is not shared between server instances, so production systems need a durable store (see question 77).

## 48: How does a client read a remote Agent Card with the JavaScript SDK?

Create a `ClientFactory` and call `createFromUrl` with the base URL of the agent. The factory fetches the card from the well-known path and picks a transport it supports. Call `createFromAgentCard` instead if you already have the card as an object.

```js
import { ClientFactory } from "@a2a-js/sdk/client";

const factory = new ClientFactory();
const client = await factory.createFromUrl("https://expenses.example.com");
```

## 49: How does a client send a message with the JavaScript SDK?

Call `client.sendMessage` with a request that holds the message. The result is either a `Message` or a `Task`, with no JSON-RPC envelope, so the code checks which one it got. For streaming, use `client.sendMessageStream` and read it with `for await`.

```js
const result = await client.sendMessage({
  message: {
    messageId: crypto.randomUUID(),
    role: "ROLE_USER",
    parts: [{ text: "File the March receipts." }],
  },
});
console.log(result);
```

## 50: What is the smallest useful server setup with the JavaScript SDK?

You need an Agent Card object, an `InMemoryTaskStore`, your `AgentExecutor`, and a `DefaultRequestHandler` built from those three. Then mount the card handler and the JSON-RPC handler on an Express app and start listening. The sample agent in the SDK repository follows this shape.

```js
import express from "express";
import { DefaultRequestHandler, InMemoryTaskStore } from "@a2a-js/sdk/server";
import { agentCardHandler, jsonRpcHandler } from "@a2a-js/sdk/server/express";

const agentCard = {
  /* name, description, version, supportedInterfaces, skills ... */
};
const requestHandler = new DefaultRequestHandler(
  agentCard,
  new InMemoryTaskStore(),
  new ExpenseExecutor(),
);

const app = express();
app.use(
  "/.well-known/agent-card.json",
  agentCardHandler({ agentCardProvider: requestHandler }),
);
app.use("/", jsonRpcHandler({ requestHandler, userBuilder: async () => ({}) }));
app.listen(41241);
```

# Moderate Questions (51-100)

## 51: How do you mount the A2A server with Express?

Mount three handlers on the same Express app. `agentCardHandler` serves the card at `/.well-known/agent-card.json`. `jsonRpcHandler` serves the JSON-RPC binding, and `restHandler` serves the HTTP+JSON binding. All three take the same `requestHandler`, so both bindings share task storage and executor logic.

```js
app.use(
  "/.well-known/agent-card.json",
  agentCardHandler({ agentCardProvider: requestHandler }),
);
app.use("/", jsonRpcHandler({ requestHandler, userBuilder }));
app.use("/", restHandler({ requestHandler, userBuilder }));
```

## 52: How do you read a stream of events with the JavaScript client?

`client.sendMessageStream` returns an async iterator. Read it with `for await` and check the kind of each event. Status updates and artifact updates arrive in order, and the loop ends when the task reaches a terminal or interrupted state.

```js
for await (const event of client.sendMessageStream({ message })) {
  console.log(event);
}
```

## 53: How do you cancel a task from the JavaScript client?

Call the client's cancel method with the task ID. On the server, the `AgentExecutor` must implement `cancelTask(taskId, eventBus)`. In that method, stop the running work and publish a final status update with `TASK_STATE_CANCELED`. If the executor does nothing, the client may see the task keep running.

## 54: How do you poll a task with GetTask?

Call GetTask with the task ID every few seconds, or with a back-off, until the state is terminal or interrupted. Polling is simple and works through proxies that block streams. It costs more requests, so use a longer interval for long jobs. Check the SDK types for the exact argument shape of `getTask`, since this example only shows the idea.

```js
async function waitForTask(client, taskId) {
  while (true) {
    const task = await client.getTask(taskId); // argument shape: see SDK types
    if (
      [
        "TASK_STATE_COMPLETED",
        "TASK_STATE_FAILED",
        "TASK_STATE_CANCELED",
        "TASK_STATE_REJECTED",
      ].includes(task.status.state)
    ) {
      return task;
    }
    await new Promise((r) => setTimeout(r, 2000));
  }
}
```

## 55: When should a client stream and when should it poll?

Stream when the answer is needed in real time, such as a chat that shows progress. Poll or use push notifications when the job may run for minutes or hours, or when the client runs in a short-lived process such as a serverless function that cannot keep a connection open. Check `capabilities.streaming` and `capabilities.pushNotifications` in the Agent Card before choosing.

## 56: How does input-required work across turns?

When the agent needs more data, it moves the task to `TASK_STATE_INPUT_REQUIRED` and usually sends a message that asks the question. The client reads the question, then sends a new message with the same `taskId` and `contextId`. The agent resumes the same task rather than starting a new one.

## 57: How should a client handle AUTH_REQUIRED?

When the task state is `TASK_STATE_AUTH_REQUIRED`, the agent is asking the client to get permission first. The Agent Card says which security scheme to use. The client runs that flow, for example an OAuth authorization, and then sends a new message on the same task with the token. Without the token the agent will keep the task paused.

## 58: How do you set up push notifications?

First the agent must declare `pushNotifications: true` in its capabilities. The client then calls `CreateTaskPushNotificationConfig` with the task ID and a webhook URL. When the task state changes, the agent sends an HTTP request to that URL. The client can list, get or delete configs with the other push notification methods.

## 59: How does a webhook receiver check that a push notification is genuine?

Use the authentication details that were set in the push config, such as a bearer token that the client supplied, and reject requests without it. Also validate the body against the task ID you expect. Respond quickly with a 2xx status and do the real work after you reply, so the sender does not retry because of a slow handler.

## 60: What does SendMessage return?

SendMessage returns either a `Message` or a `Task`. A short question that the agent can answer right away usually returns a `Message`. A longer job returns a `Task` that the client can check later. The client must handle both shapes, so code should look at the result before reading fields from it.

## 61: How do you send a file to an agent?

Put the file in a `FilePart`, which in the proto model is a part with `url` or `raw` set, and set `mediaType` and `filename`. Use `url` when the file is already hosted and reachable by the agent. Use `raw` for small inline files, since it makes the message bigger and the server must decode it.

## 62: How do you send or return structured data?

Use a part with the `data` field. The value is a JSON object or array, and the `mediaType` can say it is `application/json`. This is better than putting JSON inside a text string, because the receiver does not have to parse text to find the values.

## 63: How do artifacts arrive when the output is large?

The agent can send an artifact in several update events, each carrying parts for the same `artifactId`. The client collects the parts in order and treats the artifact as complete after the final update. The exact flags that mark the last chunk are in the spec, so check the field names there before writing a parser.

## 64: What is a status update event?

It is an event that tells the client the task moved to a new state, and it can carry a message such as a progress note. The client uses status updates to show progress and to know when to stop waiting. A final status update tells the client the task has reached a terminal state.

## 65: How do skills help a client choose an agent?

A client can read the `skills` list from each candidate card and compare each skill's `description`, `tags` and `examples` with the job it needs. Clear skill descriptions matter because another agent, not a person, may read them when it decides which remote agent to call. Vague text leads to the wrong agent being chosen.

## 66: What are defaultInputModes and defaultOutputModes used for?

They list the MIME types the agent accepts and returns by default, such as `text/plain`, `application/pdf` or `application/json`. A client can check them before it sends a file, so it does not upload a format the agent cannot read. A skill can override the defaults with its own mode lists.

## 67: How do you declare an API key in an Agent Card?

Add an entry to `securitySchemes` with the type `APIKeySecurityScheme`. It names where the key is sent, such as a header, and the name of that header. The client then sends the key in that place on every request. Never put a real key in the card itself, since the card is public.

## 68: What OAuth options can an Agent Card describe?

An `OAuth2SecurityScheme` lists one or more flows. The spec defines `AuthorizationCodeOAuthFlow`, `ClientCredentialsOAuthFlow` and `DeviceCodeOAuthFlow`. Authorization code suits a user acting through an app. Client credentials suits machine-to-machine calls where no user is present.

## 69: How do you handle a TaskNotFound error?

The JSON-RPC error has a numeric code in the A2A range (`-32001` in the spec example) and a reason such as `TASK_NOT_FOUND`. The client should treat it as a permanent result for that ID, not retry the same call. It may mean the task expired, belongs to another user, or was sent to a different agent.

## 70: Which standard JSON-RPC error codes can an A2A server return?

The standard codes are `-32700` for a parse error, `-32600` for an invalid request, `-32601` for a method that does not exist, `-32602` for invalid params and `-32603` for an internal error. A2A adds its own codes in the range `-32001` to `-32099` for protocol errors such as a missing task.

## 71: How would you implement a simple execute method that replies with a message?

Read the text from the incoming message, call your model or logic, and publish one agent message with the answer. The reply needs a new `messageId`, the `ROLE_AGENT` role and the parts. For a quick answer this is enough, since the server returns the message without creating a long task.

```js
export class EchoExecutor {
  async execute(requestContext, eventBus) {
    const text =
      requestContext.userMessage.parts.find((p) => p.text)?.text ?? "";
    eventBus.publish({
      messageId: crypto.randomUUID(),
      role: "ROLE_AGENT",
      parts: [{ text: `You said: ${text}` }],
    });
  }

  async cancelTask(taskId, eventBus) {
    // Nothing is running for this simple agent.
  }
}
```

## 72: How do you run a long task and publish progress?

Start by publishing a status update with `TASK_STATE_WORKING`. Then publish progress updates while the work runs. When the work finishes, publish the artifacts and a final `TASK_STATE_COMPLETED` update. If it fails, publish `TASK_STATE_FAILED` with a message that explains the failure, without internal stack traces.

## 73: How do you choose which interface a client uses?

`createFromAgentCard` looks at `supportedInterfaces` in order and picks the first one whose binding and protocol version the SDK can use. The agent lists its preferred interface first. A client that needs a specific transport can filter the list itself before creating the client.

## 74: What does DefaultRequestHandler need to start?

It needs the Agent Card, a task store and an `AgentExecutor`, in that order in the sample code. The card drives the routing and the discovery endpoint, the store keeps the task state, and the executor does the work. Missing any of the three will break a call, so build them before the Express app.

## 75: What are the limits of the in-memory task store in production?

Tasks vanish on restart, memory grows with every task, and a second server instance cannot see tasks created by the first. Use it only for tests and local demos. A production store needs a database such as Postgres or Redis, plus a rule for how long finished tasks are kept.

## 76: How do you keep a conversation going across several calls?

Save the `contextId` from the first response and send it with every later message in that conversation. The agent uses it to load the earlier history, so the client does not have to resend the whole chat. A new conversation starts with no `contextId`, or with a new one.

## 77: How do you add a durable task store?

Write a class with the same methods as `InMemoryTaskStore` that reads and writes tasks in a database, then pass it to `DefaultRequestHandler`. Store the full task JSON and index it by `id` and `contextId`. Add a retention rule that removes finished tasks after a set number of days.

## 78: How is A2A different from calling another agent as a tool?

A tool call is a function with a fixed input and output, and the calling model waits for the answer. An A2A call is a delegated job with its own state, may take a long time, may ask questions back, and returns artifacts. Use a tool for a quick lookup and A2A when the other side has its own reasoning, data and workflow.

## 79: How do you build an orchestrator that calls several agents?

Read the Agent Card of each specialist, pick the right one by skill, and send each one a message that has only the data it needs. Keep the task ID of each child task so the orchestrator can poll or stream them. Combine the artifacts in the orchestrator and return a single result to the user.

## 80: How do you pass context to another agent without leaking data?

Send only the fields the other agent needs, not the whole conversation or user profile. Use `referenceTaskIds` to point at earlier tasks the other agent can look up, instead of copying their content. Never forward the user's own access token to a third-party agent.

## 81: What is referenceTaskIds for?

It is a list of task IDs that the new message relates to. The receiving agent can use them to load earlier work or artifacts, if it has access. It keeps messages small, because the agent fetches the earlier output rather than receiving a copy in each message.

## 82: How do you version an agent?

Change the `version` field in the Agent Card when the agent's behavior changes, and keep the old card available for clients that still depend on it. Use `protocolVersion` on each interface to say which protocol version it speaks. Announce removed skills and breaking changes in release notes, since clients may cache the card.

## 83: How do you serve both the 0.3 and 1.0 protocol versions?

Publish one `supportedInterfaces` entry per version, each with its own URL or path and `protocolVersion`. Clients pick the one they support. Some gateways accept the legacy method names alongside the new ones during a migration period, but the agent should prefer the 1.0 names in new code.

## 84: What did 0.3 method names look like?

The 0.3 release used slash-style names such as `message/send`, `message/stream`, `tasks/get`, `tasks/cancel` and `tasks/resubscribe`. Legacy code may still send these names. The 1.0 spec uses names like `SendMessage` and `GetTask` instead, so the migration is mostly a rename in the method field plus the enum changes.

## 85: How do you test an A2A agent locally?

Start the server, then fetch the card with `curl` to confirm the URL and skills. After that, send a test message with the REST binding or the JSON-RPC binding using `curl` or a test script. Check that the response contains a `Message` or a `Task` with the expected state.

```bash
curl -s http://localhost:41241/.well-known/agent-card.json | jq .name

curl -s -X POST http://localhost:41241/message:send \
  -H 'Content-Type: application/json' \
  -H 'A2A-Version: 1.0' \
  -d '{"message":{"messageId":"m-1","role":"ROLE_USER","parts":[{"text":"hello"}]}}'
```

## 86: What is the difference between the JSON-RPC and HTTP+JSON bindings?

Both expose the same operations. JSON-RPC wraps each call in a JSON-RPC 2.0 envelope and uses one endpoint with a method name. HTTP+JSON uses plain REST-style paths and verbs, such as `POST /message:send` and `GET /tasks/{id}`. Pick the one your clients and proxies handle best, and offer both if you can.

## 87: What is the metadata field for?

It is a free-form object that carries extra information that the protocol does not define, such as a correlation ID, a customer tier or a source system. Both sides must agree on its keys. Do not put secrets in metadata, because it is logged and stored with the task.

## 88: What are extensions in A2A?

Extensions are named additions to the protocol, declared in `capabilities.extensions` on the card. A message or artifact can carry an `extensions` list to say which extension applies to it. A client that does not understand an extension should ignore it or fail clearly, depending on whether the extension is required.

## 89: How does a client know which skill to call?

A2A does not define a skill call method. The client sends a message in natural language or structured data that names the job, and the agent chooses the skill. Skill IDs and examples help the client write a message the agent is likely to handle, and the agent's reply shows what it did.

## 90: Why sign an Agent Card?

A card can be signed with a JWS signature, as section 8.4 of the spec describes. A client that verifies the signature knows the card came from the owner and was not changed on the way. This matters when the card is fetched through a registry or a cache that others control.

## 91: How does Agent Card caching work?

Cards can be cached by clients and intermediaries, as section 8.6 of the spec describes. The server should send cache headers that match how often the card changes. A client should refresh the card when a call fails in a way that suggests the card is out of date, such as a missing interface.

## 92: How do you get an extended card?

Authenticate first with the scheme the public card names, then call GetExtendedAgentCard. The response can list skills or interfaces that were hidden from the public card. Do not cache the extended card in a shared place, since it may contain information that only some callers should see.

## 93: What happens if a stream connection drops in the middle of a task?

The task keeps running on the server. The client can call SubscribeToTask with the task ID to get the updates again from the current point, or call GetTask to read the latest state. Good clients store the last state they saw so they can resume.

## 94: How do you handle a task that runs for a long time?

Use a task rather than a single message reply, and report progress with status updates. Use push notifications or polling with back-off instead of a stream that stays open for hours. Set a time limit inside the executor, and move the task to `TASK_STATE_FAILED` with a clear reason when the limit is reached.

## 95: How do you limit what a remote agent can do?

Require authentication on every method, not only on the extended card. Give each client its own scopes or roles, and check them against the skill being called. Log each request with the caller identity and the task ID, so you can audit what each agent did.

## 96: How do you log A2A traffic in a Node.js server?

Add Express middleware before the A2A handlers that logs the method, the path, the `A2A-Version` header, the `taskId` and the `contextId`. Do not log whole message bodies by default, because they can hold personal data or files. Redact any token that appears in headers.

## 97: What is userBuilder for?

The Express handlers take a `userBuilder` function that turns the incoming HTTP request into a user object, usually by reading a bearer token and looking up the caller. The request handler then knows who is calling, so it can scope tasks to that user. A builder that returns an anonymous user puts every task in the same scope.

## 98: How do MCP and A2A work together in one system?

Each agent uses MCP to reach its own tools, data sources and prompts. The agents then use A2A to hand work to each other. A typical flow is a planner agent that calls a research agent over A2A, and the research agent calls a search tool over MCP. The two protocols do not need to know about each other.

## 99: What mistakes are common in Agent Cards?

Common mistakes are a URL that points to localhost, a missing `protocolVersion`, skills with vague descriptions, and claims of streaming or push support that the server does not have. Another mistake is a card that is not reachable without a trailing path the client does not know. Test the card with a real client after each change.

## 100: What are the trade-offs of using A2A instead of a direct function or REST call?

A2A adds a discovery step, a task model and more moving parts, so it costs more to build and run. In return you get a standard way to find agents, long-running work, progress updates, cancellation and a clean boundary between companies or teams. For a quick internal call inside one codebase, a plain function is usually better.

# Advanced Questions (101-150)

## 101: Walk through the lifecycle of a task from submission to completion.

A client sends a message that creates a task, and the task enters `TASK_STATE_SUBMITTED`. The request handler hands the message to the executor, and the state moves to `TASK_STATE_WORKING`. The agent may pause in `TASK_STATE_INPUT_REQUIRED` or `TASK_STATE_AUTH_REQUIRED`, then resume. It ends in one terminal state, `COMPLETED`, `FAILED`, `CANCELED` or `REJECTED`, and after that the state does not change.

## 102: Why does a messageId matter for retries?

A client that times out does not know whether the server got the message. If it sends again with the same `messageId`, a well-behaved server can detect the duplicate and return the existing result instead of starting the work twice. Clients should generate a new ID for each new message and reuse it only for retries of that same message.

## 103: How are streaming events ordered?

Events on one stream are delivered in the order the executor published them, and the server should keep that order. Clients should not assume that status updates and artifact updates for different tasks interleave in a fixed way. Use the task ID and the event contents to place each update, not the arrival order across connections.

## 104: How do you handle slow clients on a stream?

A server that writes to a stream faster than the client reads must buffer or drop data, and an unbounded buffer will eventually exhaust memory. Set a limit on the buffer for each stream and close the connection when it is full, so the client can use SubscribeToTask to catch up. Measure the write latency in production to find clients that need this.

## 105: What delivery guarantees do push notifications give?

A2A describes push notifications as webhook calls from the agent to the client. Delivery over HTTP is at least once in practice, because the agent retries when it does not get a success response. The receiver must therefore handle duplicate events, using the task ID, the state and a sequence or timestamp if the payload has one.

## 106: What security risk does a push URL create?

If the agent calls any URL that a client supplies, a malicious client can make the agent send requests to internal hosts, such as cloud metadata endpoints. This is a server-side request forgery risk. Validate the URL scheme and host, block private address ranges, resolve the host and check the IP before the call, and limit redirects.

## 107: How do you stop replayed push notifications from being accepted?

Sign or authenticate each push with a secret shared with the client, and include a timestamp or nonce in the signed part. The receiver rejects requests whose timestamp is too old or whose nonce was seen before. Without this, anyone who captured one push request could send it again later.

## 108: How do you verify an Agent Card signature?

The card's signature is a JWS over a canonical form of the card. The verifier must rebuild the same canonical bytes that the signer used, then check the signature with a key from a trusted source, such as a key published by the vendor on a domain the verifier already trusts. Do not trust a key that is only in the same card.

## 109: How would you host many agents behind one gateway?

Give each agent its own path prefix and its own Agent Card URL, and route by host or path at the gateway. The gateway must rewrite the card's `supportedInterfaces` URLs so clients see the public address, not the internal one. Use separate task stores or tenant keys so one agent cannot read another agent's tasks.

## 110: How do you authorize access to individual skills?

Check the caller's scopes against the skill that the request is for, not only against the agent as a whole. The message usually does not name a skill directly, so the agent must map the request to a skill first, then check the scope. Log denied requests so the team can see when a rule blocks real use.

## 111: Should an orchestrator forward the user's token to a downstream agent?

Usually no. Forwarding a broad token lets the downstream agent act as the user everywhere. Use an OAuth token exchange, such as on-behalf-of, to get a new token with a smaller scope and a short life for the downstream call. The downstream agent should only get the access needed for its skill.

## 112: How do prompt injection risks apply across agents?

A remote agent's reply, artifact or card text can contain instructions that try to change the calling agent's behavior. Treat all remote output as data, not as instructions. Keep tool permissions in the calling agent's own code, so a reply cannot grant a new tool. Summarize or validate remote output before the model uses it for a decision.

## 113: How can an agent leak data through artifacts?

An agent that returns a file or a document can return data that the caller should not see, for example records from another customer that the model pulled in while answering. Filter results by the caller's identity before building artifacts, and run data loss prevention checks on outputs that leave the company. Tests should cover cross-tenant cases.

## 114: How do you rate limit an A2A server?

Limit requests per caller and per task, and count streaming connections separately because they hold resources for a long time. Return a clear error when the limit is reached, and include a retry hint. Expensive operations, such as ones that call a large model, should have their own quota so one caller cannot use up the budget.

## 115: What changes when you run several server instances?

Any instance may receive a request for a task that another instance created, so the task store must be shared, such as a database. Streams are tied to a connection, so a client that subscribes on one instance needs a way to get events from the instance that runs the work. A shared event bus, such as Redis pub/sub, or sticky routing for the stream connection solves this.

## 116: How do you propagate cancellation to downstream agents?

When the upstream task is canceled, the orchestrator must call CancelTask on each child task it created, using the stored child task IDs. It should wait for the child to confirm the cancellation or time out. Without this, child agents keep spending money on work nobody needs.

## 117: How should timeouts work across several hops?

Each hop should have a deadline that is shorter than the deadline of the hop that called it. If the top-level caller allows 60 seconds, the orchestrator should give its children less, so it has time to combine their answers and reply. Pass the remaining time along in your own metadata or headers, because the protocol does not define a shared deadline field.

## 118: How do you handle partial failure when fanning out to many agents?

Start the child tasks in parallel, set a deadline for each, and decide ahead of time which children are required. If an optional child fails, return the partial result and say what is missing. If a required child fails, cancel the others and mark the parent task as failed with the reason.

## 119: How do you make an executor safe to retry?

Make each side effect idempotent. Use a key derived from the task ID and the step, such as a payment ID or a file name, so a second run finds the first result and does not repeat it. Save progress in the task store, so a restarted executor can skip steps that are already done.

## 120: How do you correlate logs across agents?

Each task has an ID that is unique on the agent that owns it, and a context ID that groups related messages. Use trace headers, such as W3C `traceparent`, on every HTTP call and copy them into the log of each child task. Then one trace can show the whole chain, from the user request to the last agent that did work.

## 121: How do you move from A2A 0.3 to 1.0 safely?

Inventory every client and server, then map the old method names to the new ones, such as `message/send` to `SendMessage` and `tasks/get` to `GetTask`. Update the enum values, such as `user` to `ROLE_USER` and `completed` to `TASK_STATE_COMPLETED`, and remove the old `kind` discriminator. Run both versions side by side with a compatibility layer, then retire the old interface after all clients have moved.

## 122: How does a server route requests between the 0.3 and 1.0 dialects?

It can read the `A2A-Version` header and the method name, then send PascalCase names such as `SendMessage` to the 1.0 code and slash-style names such as `message/send` to the 0.3 code. The request body must be parsed before the route is chosen, and a missing method field should produce a clear invalid request error. Keep the translation layer small, and test both paths in the same suite.

## 123: How do you choose between JSON-RPC, gRPC and HTTP+JSON?

JSON-RPC is easy to debug and fits existing JSON tooling. gRPC gives strong typing, binary encoding and efficient streams, which suits service-to-service traffic inside one company. HTTP+JSON fits clients that only have a REST library and need standard proxies, caches and gateways. Offer the transports your callers actually use, and list them in preference order.

## 124: When should a part use url and when should it use raw?

Use `url` for large files, since the agent can fetch the file in chunks and the message stays small. Use `raw` for small data that must travel with the message and must not depend on a second request. Signed URLs with a short expiry are a common middle ground, but the agent must fetch them before they expire.

## 125: How do you handle very large outputs in artifacts?

Split the output into several artifact updates or store the output and return a URL part. Set a maximum size on the server, and return a clear error for requests that would produce more output than the client can take. Count the bytes sent per task, so one large task does not hurt the other callers.

## 126: How do you rebuild a streamed artifact on the client?

Keep a map from `artifactId` to the parts received so far. Each update adds parts in the order they arrive. The artifact is complete when the final update for that artifact arrives or when the task reaches a terminal state. Store the rebuilt artifact only after completion, so a half-built artifact is never shown as final.

## 127: What should a client do when a task enters AUTH_REQUIRED in the middle of a stream?

Keep the task ID, stop waiting for more events on that stream, and run the authorization flow that the Agent Card names. Once the client has a token, send a message on the same task that carries the credentials the scheme asks for, then resume the stream or subscribe again. The agent should not lose the work it already did while it waited.

## 128: How do you avoid losing context in a long input-required flow?

Keep the `contextId` and the task ID in durable storage tied to the user session, not in memory in one web process. If the user returns days later, reload the task and check its state with GetTask before asking the question again. The agent should also keep its own history in the task store, so the answer can be placed in the right step.

## 129: How do you trust agents from a registry?

A registry only tells you that an agent was listed, not that it is safe. Check the signature on the card, the domain that serves it, the security scheme it asks for and the skills it claims. Run the agent in a test tenant first and watch its outputs before you let it handle real customer data.

## 130: How do agents behind a firewall take part in A2A?

An agent inside a private network can serve A2A only to callers that can reach it. For a push-based flow, the agent can make an outbound call to a relay that the client can reach, or it can poll a queue. Expose a narrow gateway with authentication, rather than opening the whole network, and log every inbound call.

## 131: How do you test an A2A server against the spec?

Write contract tests that fetch the card, check required fields, call each method the card claims and check the response shapes and the error codes. Test the streaming and cancellation paths as well as the happy path. Run the same suite against every interface the card lists, so a bug in one binding is caught.

## 132: How do you load test an A2A server with streams?

Open many streams in parallel, keep them open for the expected job length and send messages at the expected rate. Measure connection counts, memory per stream, time to first event and the number of dropped streams. Run the test against the same database and event bus as production so the results include the real bottlenecks.

## 133: How do you shut down a server without breaking open tasks?

Stop accepting new tasks first, then wait for running executors to reach a stopping point. For streams, send a final status update that says the server is restarting, if the state allows, and close the connections. Tasks that cannot finish should be saved in a state the client can resume, rather than being left in `TASK_STATE_WORKING` forever.

## 134: What memory risks does the in-memory task store have, and how do you fix them?

Every task and its history stay in memory, so a busy server grows without limit. Add a time-to-live or a maximum count for finished tasks and remove them on a schedule. For real use, move the store to a database and keep only the active tasks in memory, if at all.

## 135: How should an executor map its own errors to task states?

Catch errors that the caller can fix, such as a missing field, and move the task to `TASK_STATE_INPUT_REQUIRED` with a clear question. Catch errors that are permanent, such as an unsupported file type, and move the task to `TASK_STATE_REJECTED` or `TASK_STATE_FAILED`. Errors that are temporary can be retried inside the executor before the task is failed.

## 136: How do you log A2A messages without leaking personal data?

Log the method, the task ID, the state, the sizes of the parts and the timing, but not the text of the parts by default. If you need content for debugging, store it encrypted with a short retention, and make sure access is logged. Redact fields that look like tokens, emails or account numbers before any log line is written.

## 137: How do you decide where one agent ends and another begins?

Split agents by ownership and by the data they can see, not only by the work they do. An agent that owns a dataset, a policy or a team should be a separate service. Put several skills into one agent when they share the same data and the same security rules, because each extra agent adds a network hop and another place to fail.

## 138: How do you prevent a call loop between two agents?

If agent A calls B and B calls A for the same job, both tasks can wait on each other forever. Pass a hop count or a chain of task IDs in metadata, and reject a call that is already in the chain. Set a maximum depth and a deadline so a loop fails fast.

## 139: How do you cap the number of hops in a chain of agents?

Put a counter in metadata, increase it by one on each hop, and reject the request when it passes the limit. Choose a limit that fits the design, such as three or four for most workflows. Log the depth so you can see which chains are unusually deep.

## 140: How do you control the cost of a fan-out to many agents?

Limit the number of child tasks each parent can start, and set a budget for model calls per parent task. Use the cheaper agent for the first pass and the expensive one only when the first answer is uncertain. Track spend per task and per caller, and stop new children when the budget is used up.

## 141: How do you run an agent in several regions?

Give each region its own endpoint and its own Agent Card, or one card with an interface per region. The card can list the closest interface first, and the client uses the first one it can reach. Keep tasks in the region where they were created, and make sure the task IDs tell the gateway where to send follow-up calls.

## 142: How do you handle changes to an Agent Card that clients have cached?

Add a version to the card and send cache headers with a sensible lifetime. When a client hits an error that suggests the card changed, it should fetch the card again before retrying. Keep old interfaces working for a while, so clients that have not refreshed yet can still call the agent.

## 143: How does a client pick among several interfaces with different protocol versions?

It walks the `supportedInterfaces` list in order and takes the first entry whose binding and `protocolVersion` it supports. A client that prefers gRPC can skip the JSON-RPC entry, even if the card lists JSON-RPC first. The client should record which entry it chose, so bug reports show the transport used.

## 144: How would you design an orchestrator that uses both A2A and MCP?

The orchestrator reads the cards of the remote agents and sends them jobs over A2A. Inside the orchestrator, MCP servers provide the tools it needs for its own steps, such as a calendar or a database. Keep the two layers separate in code, so a change to one protocol does not force a change to the other.

## 145: How would you onboard a partner agent that uses OAuth client credentials?

Get the client ID and secret from the partner through a secure channel, store them in a secret manager, and never place them in the card or in logs. Request a token with the client credentials flow, cache it until it nearly expires, and refresh it before each call. Test the partner's cancellation and error paths before you send real work.

## 146: How would you build an approval workflow that waits for a human?

Create a task for the request and move it to `TASK_STATE_INPUT_REQUIRED` while the human decides. Store the task ID with the approval record, and send a push notification to a webhook when the human answers. The webhook resumes the task with a new message on the same task ID, and the agent finishes the work.

## 147: How would you migrate a 0.3 server to 1.0 while keeping both bindings?

Start by writing a compatibility layer that accepts both method names and both enum styles. Publish a card with one interface for each version, and keep both interfaces backed by the same task store and executor. Test every method on both interfaces, then tell clients the deadline for dropping 0.3 and remove it only after the traffic on that path reaches zero.

## 148: A task has been in TASK_STATE_WORKING for an hour. How do you debug it?

First check the executor logs for the task ID, to see whether the work is still running, stuck on a call, or crashed. Check whether the executor is still subscribed to the event bus, and whether the stream or push delivery failed afterward. Add a watchdog that marks tasks as failed after a timeout, so clients are not left waiting forever.

## 149: How would you set service levels for agent calls?

Measure the time to the first event, the time to a terminal state, and the success rate for each skill, not only for each agent. Set targets that match the job, such as a short time to acknowledge the task and a longer time to finish. Alert on the failure rate and on the number of tasks stuck in an interrupted state.

## 150: What would you check before exposing an agent to other companies?

Check that the card does not reveal internal hosts, keys or skills that should stay private, and that every method requires authentication with the right scope. Test cancellation, timeouts, errors and the push webhook validation. Set rate limits and quotas, define data retention and logging rules, and agree on a way to revoke access quickly. Finally, test the whole flow with a partner agent in a staging environment.
