# Human-in-the-Loop and Approval Flows Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions about human-in-the-loop (HITL) and approval flows in AI agents, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers are not tied to one version. Code examples target LangGraph.js (`interrupt` and `Command`), the OpenAI Agents SDK for JavaScript (tool approval), the Vercel AI SDK (tool approval), the Claude Agent SDK (permission callbacks) and MCP elicitation. These SDKs change often, so check the current docs for the version you use before you copy any code.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is human-in-the-loop in an AI agent?](#1-what-is-human-in-the-loop-in-an-ai-agent)
- [2: Why do agents need human approval?](#2-why-do-agents-need-human-approval)
- [3: What is an approval flow?](#3-what-is-an-approval-flow)
- [4: What is the difference between reviewing an answer and approving an action?](#4-what-is-the-difference-between-reviewing-an-answer-and-approving-an-action)
- [5: What kinds of actions usually need approval?](#5-what-kinds-of-actions-usually-need-approval)
- [6: What does it mean for an agent to pause?](#6-what-does-it-mean-for-an-agent-to-pause)
- [7: What is an interrupt?](#7-what-is-an-interrupt)
- [8: Why do pauses need a checkpoint?](#8-why-do-pauses-need-a-checkpoint)
- [9: What is a thread ID and why does resuming need it?](#9-what-is-a-thread-id-and-why-does-resuming-need-it)
- [10: What do approve, reject and edit mean?](#10-what-do-approve-reject-and-edit-mean)
- [11: What is the difference between a tool call and a tool result in approval?](#11-what-is-the-difference-between-a-tool-call-and-a-tool-result-in-approval)
- [12: What is an approval gate?](#12-what-is-an-approval-gate)
- [13: What does resume mean in LangGraph.js?](#13-what-does-resume-mean-in-langgraphjs)
- [14: What is the interrupt() function in LangGraph.js?](#14-what-is-the-interrupt-function-in-langgraphjs)
- [15: What is the Command object used for in LangGraph.js?](#15-what-is-the-command-object-used-for-in-langgraphjs)
- [16: How does a LangGraph.js node receive the value sent on resume?](#16-how-does-a-langgraphjs-node-receive-the-value-sent-on-resume)
- [17: What is the needsApproval option in the OpenAI Agents SDK?](#17-what-is-the-needsapproval-option-in-the-openai-agents-sdk)
- [18: What is a RunState and why do you resume from it?](#18-what-is-a-runstate-and-why-do-you-resume-from-it)
- [19: What does needsApproval do in the Vercel AI SDK?](#19-what-does-needsapproval-do-in-the-vercel-ai-sdk)
- [20: What is the approval-requested state in the Vercel AI SDK?](#20-what-is-the-approval-requested-state-in-the-vercel-ai-sdk)
- [21: What does canUseTool do in the Claude Agent SDK?](#21-what-does-canusetool-do-in-the-claude-agent-sdk)
- [22: What does the canUseTool callback return?](#22-what-does-the-canusetool-callback-return)
- [23: What is MCP elicitation?](#23-what-is-mcp-elicitation)
- [24: What is the difference between form mode and URL mode in MCP elicitation?](#24-what-is-the-difference-between-form-mode-and-url-mode-in-mcp-elicitation)
- [25: Why should passwords not be collected with form mode elicitation?](#25-why-should-passwords-not-be-collected-with-form-mode-elicitation)
- [26: Why does the difference between read and write tools matter for approvals?](#26-why-does-the-difference-between-read-and-write-tools-matter-for-approvals)
- [27: What is a risk tier?](#27-what-is-a-risk-tier)
- [28: What is an audit log in an approval flow?](#28-what-is-an-audit-log-in-an-approval-flow)
- [29: What happens if nobody answers an approval request?](#29-what-happens-if-nobody-answers-an-approval-request)
- [30: What is a timeout in an approval flow?](#30-what-is-a-timeout-in-an-approval-flow)
- [31: What is idempotency and why does it matter when resuming?](#31-what-is-idempotency-and-why-does-it-matter-when-resuming)
- [32: What is a side effect?](#32-what-is-a-side-effect)
- [33: Why should the model not decide whether its own action needs approval?](#33-why-should-the-model-not-decide-whether-its-own-action-needs-approval)
- [34: What does a rejection tell the model?](#34-what-does-a-rejection-tell-the-model)
- [35: What is an approval with edits?](#35-what-is-an-approval-with-edits)
- [36: What is an approval queue?](#36-what-is-an-approval-queue)
- [37: What is the difference between synchronous and asynchronous approval?](#37-what-is-the-difference-between-synchronous-and-asynchronous-approval)
- [38: What is a notification channel in async approvals?](#38-what-is-a-notification-channel-in-async-approvals)
- [39: What does human-on-the-loop mean?](#39-what-does-human-on-the-loop-mean)
- [40: What is the difference between a guardrail and an approval?](#40-what-is-the-difference-between-a-guardrail-and-an-approval)
- [41: What is the cost of asking for too many approvals?](#41-what-is-the-cost-of-asking-for-too-many-approvals)
- [42: What is approval fatigue?](#42-what-is-approval-fatigue)
- [43: What should an approval request show the reviewer?](#43-what-should-an-approval-request-show-the-reviewer)
- [44: What is a dry run in the context of approvals?](#44-what-is-a-dry-run-in-the-context-of-approvals)
- [45: Why should the approval record store who approved?](#45-why-should-the-approval-record-store-who-approved)
- [46: What is an approval policy?](#46-what-is-an-approval-policy)
- [47: What is an allowlist in tool approvals?](#47-what-is-an-allowlist-in-tool-approvals)
- [48: Why is always approve a risky option?](#48-why-is-always-approve-a-risky-option)
- [49: How do you test an approval flow?](#49-how-do-you-test-an-approval-flow)
- [50: How can you build a simple approval step in a Node.js app without a framework?](#50-how-can-you-build-a-simple-approval-step-in-a-nodejs-app-without-a-framework)

### Moderate Questions (51-100)

- [51: How do you pause a LangGraph.js graph for approval and resume it later?](#51-how-do-you-pause-a-langgraphjs-graph-for-approval-and-resume-it-later)
- [52: Why does a LangGraph.js node re-run from the start on resume?](#52-why-does-a-langgraphjs-node-re-run-from-the-start-on-resume)
- [53: How do you split side effects from the approval step in LangGraph.js?](#53-how-do-you-split-side-effects-from-the-approval-step-in-langgraphjs)
- [54: What happens when a LangGraph.js graph has more than one interrupt?](#54-what-happens-when-a-langgraphjs-graph-has-more-than-one-interrupt)
- [55: How do you validate the resume value in LangGraph.js?](#55-how-do-you-validate-the-resume-value-in-langgraphjs)
- [56: What is the OpenAI Agents SDK approval loop?](#56-what-is-the-openai-agents-sdk-approval-loop)
- [57: How do you show approval requests in a web UI with the OpenAI Agents SDK?](#57-how-do-you-show-approval-requests-in-a-web-ui-with-the-openai-agents-sdk)
- [58: What does alwaysApprove do in the OpenAI Agents SDK?](#58-what-does-alwaysapprove-do-in-the-openai-agents-sdk)
- [59: How do you change the text the model sees when a tool is rejected?](#59-how-do-you-change-the-text-the-model-sees-when-a-tool-is-rejected)
- [60: How does Vercel AI SDK approval work across client and server?](#60-how-does-vercel-ai-sdk-approval-work-across-client-and-server)
- [61: Why should a Vercel AI SDK approval UI handle every message part state?](#61-why-should-a-vercel-ai-sdk-approval-ui-handle-every-message-part-state)
- [62: Can a Vercel AI SDK tool approval be automatic based on the input?](#62-can-a-vercel-ai-sdk-tool-approval-be-automatic-based-on-the-input)
- [63: What is the difference between canUseTool and a PreToolUse hook in the Claude Agent SDK?](#63-what-is-the-difference-between-canusetool-and-a-pretooluse-hook-in-the-claude-agent-sdk)
- [64: How do you ask a person for the answer inside canUseTool?](#64-how-do-you-ask-a-person-for-the-answer-inside-canusetool)
- [65: What does the signal in canUseTool options do?](#65-what-does-the-signal-in-canusetool-options-do)
- [66: How do you handle approval timeouts in Node.js?](#66-how-do-you-handle-approval-timeouts-in-nodejs)
- [67: What should happen after an approval times out?](#67-what-should-happen-after-an-approval-times-out)
- [68: How do you send approval requests to Slack?](#68-how-do-you-send-approval-requests-to-slack)
- [69: How do you handle email approvals safely?](#69-how-do-you-handle-email-approvals-safely)
- [70: What makes an approval token safe?](#70-what-makes-an-approval-token-safe)
- [71: What should an audit log entry contain?](#71-what-should-an-audit-log-entry-contain)
- [72: Why should audit logs be append-only?](#72-why-should-audit-logs-be-append-only)
- [73: How do you link an approval to the action it approved?](#73-how-do-you-link-an-approval-to-the-action-it-approved)
- [74: How do you make a resumed approval idempotent?](#74-how-do-you-make-a-resumed-approval-idempotent)
- [75: How do you prevent double approval clicks?](#75-how-do-you-prevent-double-approval-clicks)
- [76: How do you assign actions to risk tiers in code?](#76-how-do-you-assign-actions-to-risk-tiers-in-code)
- [77: What approval rules fit each risk tier?](#77-what-approval-rules-fit-each-risk-tier)
- [78: What is separation of duties in an approval flow?](#78-what-is-separation-of-duties-in-an-approval-flow)
- [79: How do you handle multi-person approval?](#79-how-do-you-handle-multi-person-approval)
- [80: How do you escalate an approval that nobody answers?](#80-how-do-you-escalate-an-approval-that-nobody-answers)
- [81: How does the agent learn that a request was rejected or expired?](#81-how-does-the-agent-learn-that-a-request-was-rejected-or-expired)
- [82: What is a stale approval?](#82-what-is-a-stale-approval)
- [83: How do you guard against approving one thing and running another?](#83-how-do-you-guard-against-approving-one-thing-and-running-another)
- [84: How should JSON key order affect a digest?](#84-how-should-json-key-order-affect-a-digest)
- [85: How do you show a reviewer what will change?](#85-how-do-you-show-a-reviewer-what-will-change)
- [86: How do you batch approvals without losing control?](#86-how-do-you-batch-approvals-without-losing-control)
- [87: How do you approve agent actions that run in the background?](#87-how-do-you-approve-agent-actions-that-run-in-the-background)
- [88: How does MCP elicitation fit into an approval flow?](#88-how-does-mcp-elicitation-fit-into-an-approval-flow)
- [89: When should an MCP server use URL mode elicitation instead of form mode?](#89-when-should-an-mcp-server-use-url-mode-elicitation-instead-of-form-mode)
- [90: What should an MCP server do if the client does not support elicitation?](#90-what-should-an-mcp-server-do-if-the-client-does-not-support-elicitation)
- [91: How do you test that a tool does not run before approval?](#91-how-do-you-test-that-a-tool-does-not-run-before-approval)
- [92: How do you test a resumed LangGraph.js graph?](#92-how-do-you-test-a-resumed-langgraphjs-graph)
- [93: How do you observe approval flows in production?](#93-how-do-you-observe-approval-flows-in-production)
- [94: How do you cancel a pending approval when the user leaves?](#94-how-do-you-cancel-a-pending-approval-when-the-user-leaves)
- [95: What is a permission mode in the Claude Agent SDK?](#95-what-is-a-permission-mode-in-the-claude-agent-sdk)
- [96: How do allow and deny rules interact with canUseTool?](#96-how-do-allow-and-deny-rules-interact-with-canusetool)
- [97: How do you approve a tool call that changes its arguments?](#97-how-do-you-approve-a-tool-call-that-changes-its-arguments)
- [98: Can prompt injection bypass an approval gate?](#98-can-prompt-injection-bypass-an-approval-gate)
- [99: How do you keep an approval summary honest?](#99-how-do-you-keep-an-approval-summary-honest)
- [100: What is a good default policy for a new agent?](#100-what-is-a-good-default-policy-for-a-new-agent)

### Advanced Questions (101-150)

- [101: What is durable execution and why does it matter for approvals?](#101-what-is-durable-execution-and-why-does-it-matter-for-approvals)
- [102: How do you keep the approval decision exactly-once?](#102-how-do-you-keep-the-approval-decision-exactly-once)
- [103: How do you handle a deploy that changes the graph while a run is paused?](#103-how-do-you-handle-a-deploy-that-changes-the-graph-while-a-run-is-paused)
- [104: What is the risk of a checkpoint schema change?](#104-what-is-the-risk-of-a-checkpoint-schema-change)
- [105: Why should secrets not be saved in checkpoints?](#105-why-should-secrets-not-be-saved-in-checkpoints)
- [106: How do you prevent the approval UI from leaking private data?](#106-how-do-you-prevent-the-approval-ui-from-leaking-private-data)
- [107: What is a confused deputy problem in agent approvals?](#107-what-is-a-confused-deputy-problem-in-agent-approvals)
- [108: How do you scope credentials for an approved action?](#108-how-do-you-scope-credentials-for-an-approved-action)
- [109: How do you bind an approval to a session?](#109-how-do-you-bind-an-approval-to-a-session)
- [110: What is a replay attack on approval links?](#110-what-is-a-replay-attack-on-approval-links)
- [111: How do you sign webhook callbacks from an approval service?](#111-how-do-you-sign-webhook-callbacks-from-an-approval-service)
- [112: How do you keep a pending approval from blocking the whole worker?](#112-how-do-you-keep-a-pending-approval-from-blocking-the-whole-worker)
- [113: How do you handle a decision that arrives while the run is still active?](#113-how-do-you-handle-a-decision-that-arrives-while-the-run-is-still-active)
- [114: What is a lease and where does it help in approval systems?](#114-what-is-a-lease-and-where-does-it-help-in-approval-systems)
- [115: How do you prevent two workers from resuming the same paused run?](#115-how-do-you-prevent-two-workers-from-resuming-the-same-paused-run)
- [116: What is a two-phase approval pattern?](#116-what-is-a-two-phase-approval-pattern)
- [117: How do you roll back an action when a later approval is rejected?](#117-how-do-you-roll-back-an-action-when-a-later-approval-is-rejected)
- [118: How do you handle approvals in a multi-agent system?](#118-how-do-you-handle-approvals-in-a-multi-agent-system)
- [119: How do you avoid giving a sub-agent more permission than the user has?](#119-how-do-you-avoid-giving-a-sub-agent-more-permission-than-the-user-has)
- [120: How do you apply rate limits to approval requests?](#120-how-do-you-apply-rate-limits-to-approval-requests)
- [121: How do you detect rubber-stamp approvals?](#121-how-do-you-detect-rubber-stamp-approvals)
- [122: How do you measure whether the approval rules are right?](#122-how-do-you-measure-whether-the-approval-rules-are-right)
- [123: How do you store PII in approval audit logs?](#123-how-do-you-store-pii-in-approval-audit-logs)
- [124: What should happen when the approver is no longer in the company?](#124-what-should-happen-when-the-approver-is-no-longer-in-the-company)
- [125: How do you handle approvals for actions that cannot be undone?](#125-how-do-you-handle-approvals-for-actions-that-cannot-be-undone)
- [126: How do you design a policy engine for approvals?](#126-how-do-you-design-a-policy-engine-for-approvals)
- [127: How do you version an approval policy?](#127-how-do-you-version-an-approval-policy)
- [128: How do you handle a policy change while requests are pending?](#128-how-do-you-handle-a-policy-change-while-requests-are-pending)
- [129: What is the difference between blocking and non-blocking approval in an agent loop?](#129-what-is-the-difference-between-blocking-and-non-blocking-approval-in-an-agent-loop)
- [130: How do you avoid an agent acting on the assumption that a pending action succeeded?](#130-how-do-you-avoid-an-agent-acting-on-the-assumption-that-a-pending-action-succeeded)
- [131: How should the model's reply change when an approval is pending?](#131-how-should-the-models-reply-change-when-an-approval-is-pending)
- [132: How do you give the reviewer enough context without leaking the model's private reasoning?](#132-how-do-you-give-the-reviewer-enough-context-without-leaking-the-models-private-reasoning)
- [133: How do you show a diff for a model-proposed code change?](#133-how-do-you-show-a-diff-for-a-model-proposed-code-change)
- [134: How do you approve destructive shell commands safely?](#134-how-do-you-approve-destructive-shell-commands-safely)
- [135: What should a Claude Agent SDK permission callback do when it cannot reach the reviewer?](#135-what-should-a-claude-agent-sdk-permission-callback-do-when-it-cannot-reach-the-reviewer)
- [136: How do you handle partial approval in batch operations?](#136-how-do-you-handle-partial-approval-in-batch-operations)
- [137: How do you design a sequence of approvals for a multi-step workflow?](#137-how-do-you-design-a-sequence-of-approvals-for-a-multi-step-workflow)
- [138: How do you protect an approval endpoint from abuse?](#138-how-do-you-protect-an-approval-endpoint-from-abuse)
- [139: Why is a GET request dangerous for approvals?](#139-why-is-a-get-request-dangerous-for-approvals)
- [140: How do you handle cancellation across a paused graph and an external approver?](#140-how-do-you-handle-cancellation-across-a-paused-graph-and-an-external-approver)
- [141: How do you handle clock skew in approval timeouts?](#141-how-do-you-handle-clock-skew-in-approval-timeouts)
- [142: How do you test timeouts without waiting for real time?](#142-how-do-you-test-timeouts-without-waiting-for-real-time)
- [143: How would you design an approval flow for a payment agent end to end?](#143-how-would-you-design-an-approval-flow-for-a-payment-agent-end-to-end)
- [144: How do you handle an approval that is granted but the tool then fails?](#144-how-do-you-handle-an-approval-that-is-granted-but-the-tool-then-fails)
- [145: What is an approval SLA and how do you set one?](#145-what-is-an-approval-sla-and-how-do-you-set-one)
- [146: How do you handle a reviewer who edits the arguments into something the policy forbids?](#146-how-do-you-handle-a-reviewer-who-edits-the-arguments-into-something-the-policy-forbids)
- [147: How do you keep the approval UX from encouraging unsafe approvals?](#147-how-do-you-keep-the-approval-ux-from-encouraging-unsafe-approvals)
- [148: How do you run chaos tests on an approval flow?](#148-how-do-you-run-chaos-tests-on-an-approval-flow)
- [149: How do you explain approval behavior to a non-technical stakeholder?](#149-how-do-you-explain-approval-behavior-to-a-non-technical-stakeholder)
- [150: What are the main design trade-offs in a human-in-the-loop approval system?](#150-what-are-the-main-design-trade-offs-in-a-human-in-the-loop-approval-system)

---

# Easy Questions (1-50)

## 1: What is human-in-the-loop in an AI agent?

Human-in-the-loop (HITL) means a person is part of the agent's run at certain points. The agent can ask for input, wait for a decision, or stop before it does something risky. The rest of the time the agent works on its own. The goal is to let the agent be useful while people keep control of the actions that matter.

## 2: Why do agents need human approval?

An agent that calls tools can change real data. It can send an email, issue a refund, delete a file or deploy code. A model can misread a request or follow instructions planted in a web page, so some actions should wait for a person to say yes. Approval is the last check before an action with real effects runs.

## 3: What is an approval flow?

An approval flow is the path an action takes from the moment the agent wants to do it to the moment it runs. The flow usually has four steps: the agent proposes an action, the system pauses and shows the proposal to a reviewer, the reviewer approves, rejects or edits it, and then the system either runs the action or tells the agent it was refused.

## 4: What is the difference between reviewing an answer and approving an action?

Reviewing an answer means a person reads the model's text and decides whether to use it. Approving an action means a person allows a tool call that will change something outside the chat. The second case is riskier because the effect happens even if nobody reads the text carefully. Approval flows are mostly about actions, not answers.

## 5: What kinds of actions usually need approval?

Actions that cost money, change or delete data, send messages to other people, change permissions, or touch production systems usually need approval. Read-only actions such as searching a knowledge base or reading a file often do not. The right list depends on what the agent can reach and how hard the effects are to undo.

## 6: What does it mean for an agent to pause?

When an agent pauses, its run stops at a known point and waits for outside input. The process does not have to stay alive during the wait. The state of the run is saved, and the run continues later from that same point when the decision arrives. A pause can last seconds or days.

## 7: What is an interrupt?

An interrupt is a signal that stops the run and hands a question or request to the caller. In LangGraph.js the `interrupt()` function does this from inside a node. The value you pass to `interrupt()` is returned to the caller, who can show it to a reviewer. The run then waits until someone resumes it.

## 8: Why do pauses need a checkpoint?

A pause can last a long time, and the process running the agent may restart in the middle of it. A checkpoint is a saved copy of the run state at the pause point. With a checkpoint, the run can resume after a restart, on another server, or hours later. Without one, the pause only works while the same process is still running.

## 9: What is a thread ID and why does resuming need it?

A thread ID is a key that identifies one conversation or run in the checkpoint store. When you resume a paused run in LangGraph.js, you pass the same thread ID in the config so the store loads the right saved state. Using the wrong ID either starts a new run or fails to find the paused one.

## 10: What do approve, reject and edit mean?

Approve means the proposed action runs as the agent asked. Reject means it does not run, and the agent gets a message saying so. Edit means the reviewer changes the arguments, for example lowers a refund amount, and the action runs with the new values. Most approval APIs support at least approve and reject, and many support edit as well.

## 11: What is the difference between a tool call and a tool result in approval?

A tool call is the model's request to run a tool with some arguments. A tool result is what the tool returned after it ran. Approval happens between these two. The model proposes the call, the approval step decides, and only then does the tool produce a result. If the call is rejected, the model gets a result that says the action was refused.

## 12: What is an approval gate?

An approval gate is a check placed in front of a tool or action. Code decides whether the call goes through directly, needs a human decision, or is blocked. The gate can be a simple flag on the tool, a function that inspects the arguments, or a separate service. The point is that the action cannot run without passing the gate.

## 13: What does resume mean in LangGraph.js?

Resume means continuing a graph that was stopped by `interrupt()`. You call `graph.invoke()` again with the same thread ID and pass a `Command` object whose `resume` field holds the reviewer's answer. The graph then goes on from the paused node, and the answer becomes the return value of `interrupt()`.

## 14: What is the interrupt() function in LangGraph.js?

`interrupt()` is imported from `@langchain/langgraph`. You call it inside a node, pass a JSON-serializable payload that describes what needs review, and it returns the value given on resume. The first time it runs, it throws an internal signal that pauses the graph, so code after it does not run until the graph is resumed.

```js
import { interrupt } from "@langchain/langgraph";

async function approvalNode(state) {
  const decision = interrupt({
    question: "Approve this refund?",
    amount: state.amount,
  });
  return { approved: decision.approved === true };
}
```

## 15: What is the Command object used for in LangGraph.js?

For approvals, `Command` is used as the input to resume a paused graph. `new Command({ resume: value })` sends the value back into the paused `interrupt()` call. Inside nodes, `Command` can also set state updates or choose the next node, but for resuming, the `resume` field is the one you need.

## 16: How does a LangGraph.js node receive the value sent on resume?

The node does not get a second call with the answer. When the graph resumes, the node runs again from the start, and the `interrupt()` call now returns the resume value instead of pausing. Any code before the `interrupt()` call runs twice, so keep it free of side effects.

## 17: What is the needsApproval option in the OpenAI Agents SDK?

In the OpenAI Agents SDK for JavaScript, a tool created with `tool()` can set `needsApproval`. If it is `true`, the run stops before the tool executes. You can also pass an async function that receives the tool arguments and returns a boolean, so approval depends on the input. The stopped run is reported as interruptions.

## 18: What is a RunState and why do you resume from it?

In the OpenAI Agents SDK, `RunState` holds the state of a run, including the messages, the pending tool calls and the interruptions. When a run stops for approval, `result.state` gives you this object. You approve or reject each interruption on the state, then call `run()` again with the state to continue. The state can be saved and restored later.

## 19: What does needsApproval do in the Vercel AI SDK?

In the Vercel AI SDK, a tool can set `needsApproval`, either to `true` or to a function that decides based on the input. When approval is needed, the SDK does not run the tool's `execute` function yet. It sends an approval request to the UI, and the tool runs only after the user approves it.

## 20: What is the approval-requested state in the Vercel AI SDK?

When a tool is waiting for approval, its message part has the state `approval-requested`. A chat UI reads this state and shows approve and deny buttons. The user's choice is sent back with `addToolApprovalResponse`, and the tool then runs or is skipped. The state name is part of the message format, so the UI should handle every state the SDK can produce.

## 21: What does canUseTool do in the Claude Agent SDK?

`canUseTool` is a callback you pass in the `options` of a Claude Agent SDK query. The SDK calls it when Claude wants to use a tool that no earlier rule has already allowed or denied. Your code looks at the tool name and input, then returns a decision. It is the main hook for asking a person before a tool runs.

## 22: What does the canUseTool callback return?

The callback returns an object with a `behavior` field. Use `"allow"` to let the tool run, and you can pass `updatedInput` to change the arguments. Use `"deny"` to block the tool, and pass a `message` so Claude knows why. The SDK uses this result to decide what happens next.

```ts
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Remove the old build folder",
  options: {
    canUseTool: async (toolName, input) => {
      if (toolName === "Bash") {
        return {
          behavior: "deny",
          message: "Shell commands need review first.",
        };
      }
      return { behavior: "allow", updatedInput: input };
    },
  },
})) {
  console.log(message.type);
}
```

## 23: What is MCP elicitation?

MCP elicitation is a way for an MCP server to ask the user for more information while a tool call is in progress. The server sends an `elicitation/create` request to the client, and the client shows the request to the user. The user accepts, declines or cancels, and the server continues with the answer. It lets a server ask a question without ending the tool call.

## 24: What is the difference between form mode and URL mode in MCP elicitation?

In form mode, the server sends a message and a JSON schema, and the client shows a form that returns the values. The data passes through the MCP client. In URL mode, the server gives the client a URL, and the user completes the step on that page outside the client. URL mode is meant for sensitive steps such as sign-in or payment, where the data should not pass through the client.

## 25: Why should passwords not be collected with form mode elicitation?

The MCP specification says servers must not use form mode to ask for sensitive values such as passwords, API keys, access tokens or payment details. Form mode data goes through the client, so a secret would be exposed to the client and any logs it keeps. For these cases, use URL mode so the user types the secret on a page that belongs to the service.

## 26: Why does the difference between read and write tools matter for approvals?

Read tools only fetch data, so an error costs little. Write tools change state, and some of those changes cannot be undone. Most approval policies start from this split: read tools run without approval, and write tools go through a gate. Mixing them in one rule usually makes the policy either too strict or too loose.

## 27: What is a risk tier?

A risk tier is a group of actions that share the same approval rule. A simple set of tiers might be low (read-only, runs freely), medium (writes that can be undone, approved by the user who started the task) and high (money, deletion or external messages, approved by a second person). Tiers keep the rules easy to read and easy to change.

## 28: What is an audit log in an approval flow?

An audit log is a record of each approval decision. It should store what the agent proposed, the exact arguments, who decided, when they decided, what they chose and any edits they made. The log lets you answer later who approved a payment and on what basis. It is also useful for debugging an agent that did something it should not have.

## 29: What happens if nobody answers an approval request?

If nobody answers, the run stays paused. That is often fine for a short wait but a problem for a long one, because the saved state and any open locks stay in place. A good design sets a timeout. When the timeout passes, the request is rejected or escalated, and the agent is told the action did not happen.

## 30: What is a timeout in an approval flow?

A timeout is the longest time the system waits for a decision. When it passes, the system takes a default action, which should be the safe one. For most write actions the default is reject. The agent is told that approval did not come in time, so it can report that to the user instead of retrying in a loop.

## 31: What is idempotency and why does it matter when resuming?

An idempotent operation gives the same result when it runs more than once. Resuming can run some code again, and a retried request can arrive twice. If the action is a payment or an email, running it twice causes real harm. Give each action an idempotency key, and check whether that key already ran before doing the work again.

## 32: What is a side effect?

A side effect is anything a piece of code does outside its own return value, such as writing to a database, sending an email or calling a payment API. Side effects are the reason approvals exist. In a resumable flow, code with side effects must run only once, or be safe to run again.

## 33: Why should the model not decide whether its own action needs approval?

The model can be wrong or be manipulated by content it reads. If it decides that a payment is safe and skips the gate, the check fails at the point it matters most. The rule for which actions need approval should live in code or in configuration that the model cannot change. The model can suggest, but the system decides.

## 34: What does a rejection tell the model?

A rejection should go back to the model as a normal tool result, with a clear message such as "The user rejected this refund." The model can then explain the outcome or choose another step. A good rejection message also tells the model not to retry the same action without a change. Without a message, the model may keep proposing the same call.

## 35: What is an approval with edits?

An approval with edits is when the reviewer changes the proposed arguments before the action runs. For example, a reviewer might lower a refund from 500 to 100. The edited values should be what actually runs, and the audit log should keep both the original proposal and the edit. Edits are useful when the idea is right but the details need a small fix.

## 36: What is an approval queue?

An approval queue is a list of pending approval requests that reviewers can work through. Each item holds the proposal, the context, the requester and the deadline. A queue lets approvals happen outside the chat window, such as in an admin page or a shared task list. It also makes it easy to see how many requests are waiting.

## 37: What is the difference between synchronous and asynchronous approval?

Synchronous approval keeps the caller waiting until the person answers, often in the same chat session. Asynchronous approval lets the agent stop, store the request, and continue later when the answer comes in from another channel. Async approval fits most real work, since reviewers are often not online at the moment the agent asks.

## 38: What is a notification channel in async approvals?

A notification channel is how the reviewer is told that a decision is needed. Common choices are a Slack message, an email or a push notification. The message should include enough context to decide without opening another tool, and it should link to the place where the decision is recorded. The channel only alerts people. The decision itself should be stored in the approval system.

## 39: What does human-on-the-loop mean?

Human-in-the-loop means a person must act before the agent continues at certain points. Human-on-the-loop means the agent runs on its own and a person watches, and steps in only when something looks wrong. The second model suits low-risk, high-volume work, where asking for approval on every step would cost more than it saves.

## 40: What is the difference between a guardrail and an approval?

A guardrail is an automatic check that blocks or changes an input or output based on rules, for example a filter that rejects a request containing a credit card number. An approval is a decision by a person. Guardrails are fast and cheap but cannot judge context well. Approvals are slower but handle the cases that rules cannot cover.

## 41: What is the cost of asking for too many approvals?

When people are asked to approve everything, they start to approve without reading. The gates stop doing their job, and the cost of human time grows with the number of agent runs. Keeping approvals to the actions that matter keeps reviewers alert. Auto-approving read-only actions is the simplest way to cut the number of requests.

## 42: What is approval fatigue?

Approval fatigue is when reviewers get so many requests that they click approve without checking. It is a design problem, not a people problem. Fix it by reducing the number of gated actions, showing clear context in each request, grouping related requests, and reviewing the rules when a pattern of always-approved requests shows up.

## 43: What should an approval request show the reviewer?

The request should show the action in plain words, the exact arguments, the reason the agent gave, the relevant context such as the customer or account, the risk tier, and what happens on approve and on reject. Showing the raw JSON alone is hard to check. A short summary with the full details one click away works well.

## 44: What is a dry run in the context of approvals?

A dry run runs the action in a mode that reports what would happen without changing anything. For example, a dry run of a bulk update can list the rows it would touch. Showing the dry run result in the approval request lets the reviewer see the real effect before deciding. It is a useful step for actions that touch many records.

## 45: Why should the approval record store who approved?

The record should store the identity of the person who decided, not just a flag. Accountability depends on it. If a rule allows only certain roles to approve refunds, the system must check the approver's role and store the identity. Storing only "approved: true" makes the log useless when something goes wrong.

## 46: What is an approval policy?

An approval policy is the set of rules that decide which actions need approval, who can approve them, what timeouts apply, and what happens on rejection. It is best kept in configuration or code the team can review. A written policy also gives auditors and new team members a single place to read the rules.

## 47: What is an allowlist in tool approvals?

An allowlist is a list of actions or arguments that run without approval. For example, a shell tool might allow `git status` but gate everything else. Allowlists are safe when they are narrow and clear. They become risky when they grow over time, so review them the same way you review code.

## 48: Why is always approve a risky option?

Always approve tells the system to skip the gate for the rest of the run or for every future run. If the first request was fine but the next one is not, the system still runs it. Use this option only for narrow cases, such as the same tool with the same target, and add an expiry so it does not last forever.

## 49: How do you test an approval flow?

Test both the pause and the resume. Check that the gated tool does not run before approval, that rejection sends a clear message back, that edits are what runs, that a timeout rejects the action, and that resuming twice does not repeat side effects. Use a fake tool that counts how many times it ran, so the test checks the number directly.

## 50: How can you build a simple approval step in a Node.js app without a framework?

Put the gate in a function that the tool code calls before it does the work. The function saves the request to a table with a status of pending, notifies the reviewer, and returns. A separate endpoint records the decision and then runs the action or marks it rejected. This works without a framework, but you must handle restarts, timeouts and duplicate requests yourself.

```js
async function requestApproval(db, action) {
  const id = crypto.randomUUID();
  await db.query(
    "INSERT INTO approvals (id, action, args, status) VALUES ($1, $2, $3, 'pending')",
    [id, action.name, JSON.stringify(action.args)],
  );
  return id;
}
```

# Moderate Questions (51-100)

## 51: How do you pause a LangGraph.js graph for approval and resume it later?

Compile the graph with a checkpointer, call `interrupt()` in the node that needs approval, and invoke the graph with a thread ID. The first call returns early with the interrupt payload. Later, call `invoke()` again with the same thread ID and `new Command({ resume: ... })`. In production, use a persistent checkpointer, since `MemorySaver` keeps state only in memory.

```js
import { MemorySaver, Command } from "@langchain/langgraph";

const app = builder.compile({ checkpointer: new MemorySaver() });
const config = { configurable: { thread_id: "refund-1001" } };

await app.invoke({ orderId: "1001", amount: 250 }, config);
// later, after a reviewer answers
await app.invoke(new Command({ resume: { approved: true } }), config);
```

## 52: Why does a LangGraph.js node re-run from the start on resume?

LangGraph resumes at the node that paused, and the node function is called again. Inside it, `interrupt()` now returns the resume value instead of stopping. Any code written before the `interrupt()` call runs again. This is why side effects belong after the interrupt, or in a separate node that runs only once.

## 53: How do you split side effects from the approval step in LangGraph.js?

Put the approval in one node and the side effect in the next node. The approval node only calls `interrupt()` and returns the decision. A conditional edge then sends the graph to the action node if approved, or to a rejection node if not. The action node runs once per successful resume.

```js
builder
  .addNode("review", reviewNode) // calls interrupt(), returns { approved }
  .addNode("refund", refundNode) // calls the payment API
  .addNode("reject", rejectNode)
  .addConditionalEdges("review", (state) =>
    state.approved ? "refund" : "reject",
  );
```

## 54: What happens when a LangGraph.js graph has more than one interrupt?

Each `interrupt()` call gets its own ID. When several branches pause in parallel, the graph returns all of them. You can resume them together by passing a map from interrupt ID to resume value, so each pending item gets its own answer. Check the current LangGraph.js docs for the exact shape of this map in your version.

## 55: How do you validate the resume value in LangGraph.js?

The resume value comes from outside the graph, so treat it as untrusted input. Validate it with a schema, for example Zod, inside the node that receives it. If the value is wrong, you can ask again with another `interrupt()` call or route to a rejection path. Do not assume the reviewer sent a value of the right shape.

## 56: What is the OpenAI Agents SDK approval loop?

The loop runs the agent, checks whether the result contains interruptions, and if so, approves or rejects each one on the run state. Then it calls `run()` again with the same state. The run continues until it returns without interruptions. A simple loop looks like this:

```js
import { run } from "@openai/agents";

let result = await run(agent, userMessage);
while (result.interruptions?.length) {
  const state = result.state;
  for (const interruption of result.interruptions) {
    const ok = await askReviewer(interruption);
    if (ok) state.approve(interruption);
    else state.reject(interruption);
  }
  result = await run(agent, state);
}
```

## 57: How do you show approval requests in a web UI with the OpenAI Agents SDK?

Send the interruptions and the serialized run state to the browser or to a backend store. The UI shows each pending tool call with its arguments and buttons for approve and reject. When the reviewer answers, the server restores the state, applies the decisions and resumes the run. The browser should never run the tool itself.

## 58: What does alwaysApprove do in the OpenAI Agents SDK?

In the JavaScript SDK, approving with an option such as `alwaysApprove` applies that decision to the same tool for the rest of the run, so later calls do not stop again. It saves clicks in a long run. Use it only for tools where the risk is low and the arguments are predictable, and check the option names against the SDK version you use.

## 59: How do you change the text the model sees when a tool is rejected?

Rejection can take a custom message. The message goes back to the model as the tool output, so it should say what happened and what the model may do next. For example: "The refund was rejected by the finance team. Do not try again without a new amount." A clear message keeps the model from repeating the same call.

## 60: How does Vercel AI SDK approval work across client and server?

The server defines the tool with `needsApproval`. When the model calls it, the server sends the message part with state `approval-requested` to the client. The client shows the choice and calls `addToolApprovalResponse` with the approval ID and the decision. The client then sends the conversation back so the server can continue. The tool's `execute` only runs on the server after approval.

## 61: Why should a Vercel AI SDK approval UI handle every message part state?

Tool parts move through several states, such as waiting for input, approval requested, and output available. If the UI only handles one state, the user may see nothing or a stuck spinner. Handle each state, and show a clear label for each one. The approval request is part of the message history, so it stays visible after a page reload.

## 62: Can a Vercel AI SDK tool approval be automatic based on the input?

Yes. `needsApproval` can be an async function that receives the tool input and returns a boolean. For example, a payment tool can allow amounts under 50 and ask for amounts above that. The check runs on the server, so the model cannot skip it by changing its own request.

## 63: What is the difference between canUseTool and a PreToolUse hook in the Claude Agent SDK?

`canUseTool` is called only when no earlier rule has already decided the call. A PreToolUse hook runs before the permission flow and can allow, deny or change a call for every matching tool use. Use the hook when you need logic that applies to all calls, such as logging or blocking a path. Use `canUseTool` when a person should decide.

## 64: How do you ask a person for the answer inside canUseTool?

The callback can await a promise. For example, it can save the request, send a message to a reviewer, and wait for the decision to arrive through a webhook or a queue. When the decision arrives, the promise resolves with `allow` or `deny`. Long waits should have a timeout, or the agent process stays blocked.

```ts
const pending = new Map<string, (decision: { behavior: "allow" | "deny"; message?: string }) => void>();

canUseTool: async (toolName, input) => {
  const id = crypto.randomUUID();
  notifyReviewer({ id, toolName, input });
  const decision = await new Promise((resolve) => pending.set(id, resolve));
  return decision.behavior === "allow"
    ? { behavior: "allow", updatedInput: input }
    : { behavior: "deny", message: decision.message ?? "Denied by reviewer." };
},
```

## 65: What does the signal in canUseTool options do?

The Claude Agent SDK passes an abort signal to the callback. The signal fires when the run is cancelled, for example when the user stops the agent or the session closes. Use it to stop waiting for a reviewer, and clean up any pending entries, so an old request does not get resolved later by mistake.

## 66: How do you handle approval timeouts in Node.js?

Race the decision promise against a timer. If the timer wins, record the timeout, mark the request as expired, and return the default decision, which for write actions should be deny. Clear the timer when the real decision arrives so it does not keep the process alive.

```js
function waitForDecision(promise, ms) {
  let timer;
  const timeout = new Promise((resolve) => {
    timer = setTimeout(
      () => resolve({ behavior: "deny", reason: "timeout" }),
      ms,
    );
  });
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
}
```

## 67: What should happen after an approval times out?

The agent should be told that approval did not arrive in time. The action must not run. The request record should move to an expired state, and the reviewer may be notified that it expired. If the user wants the action, they should start a new request, not have the old one revived later.

## 68: How do you send approval requests to Slack?

Post a message to a channel or direct message with the action summary, and add buttons with action IDs such as approve and reject. The Slack app receives button clicks through an interactivity endpoint, looks up the request by ID, and records the decision. Check the signature of each request, and make sure the clicker has permission to approve.

## 69: How do you handle email approvals safely?

Send an email that contains a link with a signed, single-use token tied to one request. Clicking the link should open a page that asks for confirmation, not one that runs the action on the first load. Email clients and link scanners can open links automatically, so a GET request must never approve anything.

## 70: What makes an approval token safe?

A safe token is random, long, tied to one request and one approver, expires after a short time, and can be used only once. Store only a hash of it in the database. Check the token on the server every time, and mark it used before the action runs, so a repeated click does nothing.

## 71: What should an audit log entry contain?

An entry should hold the request ID, the agent run ID, the tool name, the original arguments, the final arguments, the decision, the approver ID, the timestamps for the request and the decision, the risk tier, and the reason if one was given. Keep entries append-only. This is enough to answer who did what and when.

## 72: Why should audit logs be append-only?

If the same row can be changed later, a person or a bug could rewrite the history. Append-only logs add a new record for each change, such as a status update, and never edit old ones. This keeps the audit trail trustworthy. For stronger guarantees, write the log to a separate store with restricted write access.

## 73: How do you link an approval to the action it approved?

Give the action a unique ID when it is proposed, store that ID with the approval request, and pass it to the tool. When the tool runs, it writes the same ID into its own log entry. This connects the approval record to the effect, so an auditor can follow a refund from the approval to the payment.

## 74: How do you make a resumed approval idempotent?

Create an idempotency key from the request ID, and send it with every call to the external system. Also store the result of the action in the approval record. On resume, check first whether the action already has a result, and if so, return it instead of running again. Payment APIs that accept idempotency keys can then reject duplicates on their side.

## 75: How do you prevent double approval clicks?

Use a conditional update in the database. For example, change the status from pending to approved only if it is still pending, and check how many rows changed. Only the request that changed the row proceeds. The second click sees that the status has already changed and gets a clear message.

```js
const result = await db.query(
  "UPDATE approvals SET status = 'approved', decided_by = $2 WHERE id = $1 AND status = 'pending'",
  [id, approverId],
);
if (result.rowCount !== 1) throw new Error("Already decided");
```

## 76: How do you assign actions to risk tiers in code?

Keep a table that maps each tool name to a tier, and let a function decide the tier from the arguments when the same tool can be cheap or expensive. For example, a transfer under 100 is tier 1 and a transfer over 10,000 is tier 3. The gate reads the tier and applies the matching rule. Default unknown tools to the highest tier, so a new tool is gated until someone classifies it.

```js
const tiers = {
  search_docs: 0,
  send_email: 2,
  issue_refund: (args) => (args.amount > 500 ? 3 : 2),
};

function tierFor(toolName, args) {
  const rule = tiers[toolName];
  if (rule === undefined) return 3;
  return typeof rule === "function" ? rule(args) : rule;
}
```

## 77: What approval rules fit each risk tier?

Tier 0 runs without approval and is logged. Tier 1 is approved by the user who started the task, often in the chat. Tier 2 needs a named reviewer who is not the requester, and tier 3 needs two reviewers or a formal change process. The exact numbers depend on the business, but each tier should have one clear rule.

## 78: What is separation of duties in an approval flow?

Separation of duties means the person who asks for an action cannot be the person who approves it. In an agent setting, the user who started the run should not approve their own high-risk request. Enforce this in code by comparing the requester ID with the approver ID, and reject the decision if they match.

## 79: How do you handle multi-person approval?

Store the number of approvals needed for each request, for example two of three reviewers from a group. Each approval adds a record, and the request moves to approved only when the count is met. Any single rejection can end the request. Keep the counting logic in one place so the rule is easy to change.

## 80: How do you escalate an approval that nobody answers?

Set a first timeout that sends a reminder to the primary reviewer, and a second timeout that sends the request to a backup reviewer or a manager. A final timeout rejects the request if the action is still pending. Escalation helps when a request matters but the first reviewer is away. Each step should be written to the audit log.

## 81: How does the agent learn that a request was rejected or expired?

The system should return a tool result for that call, with a status such as rejected, expired or edited. For a paused LangGraph.js run, the rejection path routes the graph to a node that writes the result. For a Claude Agent SDK run, the `canUseTool` callback returns `deny` with a message. The agent should then report the outcome to the user.

## 82: What is a stale approval?

A stale approval is one that was granted for a state of the world that no longer exists. The customer may have changed the address, or the balance may have moved since the request was created. Before running the action after approval, check that the key facts still match the proposal. If they do not, send the request back for a new decision.

## 83: How do you guard against approving one thing and running another?

Hash the exact arguments when the request is created, store the hash, and check it again just before the action runs. If the arguments differ, the approval does not apply. This matters when the approval UI shows a summary and the real call has different fields. The check keeps the reviewer's decision tied to the action that runs.

```js
import { createHash } from "node:crypto";

const digest = (args) =>
  createHash("sha256").update(JSON.stringify(args)).digest("hex");

// at request time
const approvedDigest = digest(proposedArgs);

// just before running the tool
if (digest(argsToRun) !== approvedDigest) {
  throw new Error("Arguments changed after approval");
}
```

## 84: How should JSON key order affect a digest?

`JSON.stringify` keeps key order, so two equal objects with keys in a different order give different digests. Use a canonical JSON function that sorts keys before hashing, or store the exact string that was shown to the reviewer and compare that. A digest that breaks on key order causes false mismatches.

## 85: How do you show a reviewer what will change?

For file or record changes, show a diff of before and after. For a bulk action, show counts and a sample of rows. For a message, show the full text and the recipients. A reviewer can check a diff quickly, but a raw function call with a long JSON body is hard to read. Good summaries make the approval step do its job.

## 86: How do you batch approvals without losing control?

Group related requests into one review, such as ten invoice reminders that share a template. The reviewer sees the common template once, plus the list of recipients and any differences. Each item still has its own decision record, and the reviewer can reject single items. Batching reduces fatigue, but it should never approve items the reviewer did not see.

## 87: How do you approve agent actions that run in the background?

Background runs have no user online, so the approval must go to a channel the owner checks, such as a queue, a chat message or an email. The run pauses in its saved state and resumes when the decision arrives. Set a clear timeout, since nobody is watching the run in real time.

## 88: How does MCP elicitation fit into an approval flow?

An MCP server can use elicitation to ask the client for a decision in the middle of a tool call. For example, a server might ask "Confirm deleting 40 files" with a yes or no form. The client must support elicitation and show it to the user. The server should still check the answer and not trust that the client showed it correctly.

## 89: When should an MCP server use URL mode elicitation instead of form mode?

Use URL mode when the step involves a secret, a payment, or a sign-in with a third-party service. The user completes that step on the provider's page, and the MCP client never sees the secret. Form mode is for simple confirmations or missing non-sensitive values, such as a file name or a date.

## 90: What should an MCP server do if the client does not support elicitation?

The server should check the client's declared capabilities during initialization. If the client does not support elicitation, the server should avoid asking and return an error or a safe default, such as rejecting the action with a clear message. A server that waits for an answer that never comes will hang the tool call.

## 91: How do you test that a tool does not run before approval?

Use a fake tool that records each call. Start the agent with a prompt that triggers the gated tool, pause the run, and check that the fake tool has zero calls. Then approve and check that it has one call. This test catches gate bypasses, including code paths where a new tool forgot the flag.

## 92: How do you test a resumed LangGraph.js graph?

Use an in-memory checkpointer in tests. Invoke the graph until it interrupts, check the interrupt payload, then resume with a `Command` and check the final state. Add a case where you resume twice and count the side effect calls. Also test the rejection branch, since it is often the path with the least coverage.

## 93: How do you observe approval flows in production?

Track the number of requests per tier, the approval and rejection rates, the time from request to decision, the timeout rate and the number of edits. A rising timeout rate points to a reviewer problem. A very high approval rate with fast decisions may mean the rules ask too often. These numbers help you tune the policy.

## 94: How do you cancel a pending approval when the user leaves?

Mark the request as cancelled, update the run state, and tell the agent process to stop waiting. In the Claude Agent SDK, the signal given to `canUseTool` fires on cancellation, so the code can clean up. In a database-backed queue, set the status to cancelled and make the decision endpoint reject later updates.

## 95: What is a permission mode in the Claude Agent SDK?

A permission mode sets the default level of tool permission for a session. Some modes ask for everything, some accept file edits automatically, and some skip checks. The mode is set in the options, and it changes which calls reach the `canUseTool` callback. Choose the mode based on the risk of the environment, and remember that bypass modes skip your gate.

## 96: How do allow and deny rules interact with canUseTool?

Allow and deny rules are checked before `canUseTool` is called. A call that matches an allow rule runs without asking, and a call that matches a deny rule is blocked without asking. The callback gets only the calls that no rule decided. Keep rules and the callback consistent, so you do not expect a prompt that never appears.

## 97: How do you approve a tool call that changes its arguments?

Some SDKs let the approval change the arguments before the tool runs. In the Claude Agent SDK, return `updatedInput` with the new values. In the OpenAI Agents SDK, use the edit path if your version supports it, or reject and let the model retry with new values. Log both the original and the edited arguments.

## 98: Can prompt injection bypass an approval gate?

It can try to. A web page or document may tell the model to call a tool with harmful arguments. The gate still works if it runs in code, checks the call itself, and does not trust the model's reasoning. The risk grows when the approval UI is also influenced by the model's text, such as a summary written by the model. Show the reviewer the raw arguments as well.

## 99: How do you keep an approval summary honest?

Generate the summary from the real arguments with code when you can, not only from the model's text. If the model writes the summary, the reviewer may read a version that hides the real effect. Show the structured data next to any text the model wrote, and mark which part is which.

## 100: What is a good default policy for a new agent?

Start strict. Allow read-only tools, gate every write tool, gate every external message, and reject unknown tools by default. Add timeouts that reject, keep an audit log, and require a second person for the highest tier. Loosen the rules later based on the approval data, one tool at a time.

# Advanced Questions (101-150)

## 101: What is durable execution and why does it matter for approvals?

Durable execution means the workflow state is saved at each step so a run can survive crashes, deploys and long waits. Approvals wait for people, so the wait can be hours or days. Without durable state, a restart loses the pending decision. Frameworks such as LangGraph with a persistent checkpointer give this property, and workflow engines give it as well.

## 102: How do you keep the approval decision exactly-once?

True exactly-once delivery is not available across networks, so aim for effectively-once. Give the request a unique ID, make the decision write a conditional update, and make the external action idempotent with that same ID. A duplicate decision then finds the request already decided, and a duplicate action finds its result already stored.

## 103: How do you handle a deploy that changes the graph while a run is paused?

A paused run stores the node and state from the old code. If the new code renames the node or changes the state shape, the resume can fail or act wrongly. Version the graph, keep old node names alive until paused runs finish, or write a migration for saved state. Drain or check paused runs before a risky deploy.

## 104: What is the risk of a checkpoint schema change?

Checkpoints are serialized state. If a field is renamed or removed, a resumed run may read undefined values and take the wrong branch, for example approving a refund with a missing amount. Add defaults for new fields, avoid silent renames, and write a test that loads a checkpoint saved by the previous version.

## 105: Why should secrets not be saved in checkpoints?

Checkpoints are written to a database that many services can read. If a tool argument includes an API key or a token, the checkpoint stores it in plain text. Keep credentials out of tool arguments, pass references instead, and fetch the secret at execution time from a secret manager. Redact sensitive fields before saving the audit log too.

## 106: How do you prevent the approval UI from leaking private data?

The approver should see only the data they are allowed to see. Filter the request by the approver's role and mask fields such as account numbers. The API that serves pending requests must check authorization on each item, not only on the list. Otherwise a user can read approval requests from other teams by guessing IDs.

## 107: What is a confused deputy problem in agent approvals?

A confused deputy is a service that uses its own high privileges on behalf of a caller who should not have that power. An agent with a service account may approve or run actions that the requester is not allowed to run. Fix it by checking the requester's permissions at the gate and passing the user's identity into the tool, not relying on the agent's identity alone.

## 108: How do you scope credentials for an approved action?

Create a short-lived token that allows only the one action approved, such as a refund on one order up to a set amount. The tool uses that token, and it expires soon after the action. The agent never holds the broad credential, so a bug or injected instruction cannot reuse it. Many cloud platforms support this with scoped or temporary credentials.

## 109: How do you bind an approval to a session?

Include the run ID, the user session and the request ID in the approval token or record. When the decision arrives, check that the session matches the one that asked. This stops a link or token from one user being used in another user's run. Also check the time window, so old sessions cannot be approved later.

## 110: What is a replay attack on approval links?

A replay attack reuses a valid approval request or link to repeat an action. For example, someone captures an approval URL and clicks it again later. Prevent it with single-use tokens, short expiry, the request state check, and idempotency keys on the action. Signed requests with timestamps also help, but the state check is the main defense.

## 111: How do you sign webhook callbacks from an approval service?

The sender computes an HMAC over the raw request body and a timestamp using a shared secret, and puts the signature in a header. The receiver recomputes the HMAC over the raw body, compares it with a constant-time function, and rejects old timestamps. Parse the JSON only after the check passes, and read the raw body, since reformatting it changes the signature.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

function verify(rawBody, timestamp, signature, secret) {
  const expected = createHmac("sha256", secret)
    .update(`${timestamp}.${rawBody}`)
    .digest("hex");
  const a = Buffer.from(expected);
  const b = Buffer.from(signature);
  return a.length === b.length && timingSafeEqual(a, b);
}
```

## 112: How do you keep a pending approval from blocking the whole worker?

Do not hold a thread or a socket open while waiting. Save the request, release the worker, and resume the run from the stored state when the decision comes in. A worker that sits idle for a day wastes resources and hits connection limits. Waiting should cost nothing except a row in a table.

## 113: How do you handle a decision that arrives while the run is still active?

The run may still be finishing the step that created the request, so the decision can arrive early. Either the decision waits in the store until the pause is recorded, or the system records it and applies it when the run reaches the pause. Without this, the decision can be lost or applied to the wrong step.

## 114: What is a lease and where does it help in approval systems?

A lease is a time-limited lock on a resource. When a worker picks up a paused run to resume it, it takes a lease with an expiry. If the worker crashes, the lease expires and another worker can take over. Without leases, a crashed worker can leave a run locked forever, or two workers can resume the same run at once.

## 115: How do you prevent two workers from resuming the same paused run?

Use a lease or a version column. The worker updates the run row with its lock ID only if the row is unlocked or the lease has expired, and it keeps renewing the lease while it works. Only the lock holder writes the next state. Many queue libraries offer this, and the database check is the core of it.

## 116: What is a two-phase approval pattern?

In a two-phase pattern, the system first reserves the resource, such as a credit hold or a seat in a list, and then confirms it after approval. If the approval is rejected or times out, the reservation is released. This keeps the approval from being a plan that can go stale, since the resource is held during the wait.

## 117: How do you roll back an action when a later approval is rejected?

Some actions need compensation rather than rollback. If an agent created a draft, approval for publishing can reject, and the draft is deleted. Design each action with a matching compensating action, store the compensation with the request, and run it on rejection or timeout. Note that some actions, such as sent emails, cannot be undone and need approval before they start.

## 118: How do you handle approvals in a multi-agent system?

A supervisor agent can propose actions for sub-agents, but the approval gate should sit at the tool level, not only at the top. A sub-agent may call a tool that the supervisor did not know about. Track the chain of agents in the approval request, so the reviewer sees which agent wants to act and why.

## 119: How do you avoid giving a sub-agent more permission than the user has?

Pass down a permission set that is the intersection of what the user has and what the sub-agent needs. Check each tool call against the user's identity, not the sub-agent's. This prevents a helper agent from gaining rights the user does not hold, and makes the approval rule match the real owner of the action.

## 120: How do you apply rate limits to approval requests?

Limit how many requests one agent run or user can create in a time window. An agent stuck in a loop could create thousands of requests and flood reviewers. A limit stops the run and reports the problem. Also cap the number of open requests per run, so the queue stays readable.

## 121: How do you detect rubber-stamp approvals?

Track how fast each reviewer decides and how often they approve without edits. A reviewer who approves in two seconds every time may not read the request. Watch these numbers in a dashboard, and route a sample of approvals for second review. Treat it as a process signal, not a blame tool.

## 122: How do you measure whether the approval rules are right?

Compare the requests that were approved with the outcomes. If almost every request in a rule is approved, the rule may be too strict. If rejected requests often led to errors, the rule may be too loose. Review a random sample of auto-approved actions too, since those show what the gate missed.

## 123: How do you store PII in approval audit logs?

Keep the minimum needed. Store IDs instead of names where possible, mask card numbers and similar data, and set a retention period that matches your policy. A deletion request from a user may need to remove their data from the logs, so design the log schema with that in mind. Encrypt the store at rest and limit who can read it.

## 124: What should happen when the approver is no longer in the company?

The approval rule should refer to a role or group, not a single person. When a person leaves, their pending requests move to the group or a backup owner. The system should check that each approver is still active at decision time, not only when the request was created.

## 125: How do you handle approvals for actions that cannot be undone?

Set a higher tier and a stricter process. Require two approvers, a waiting period, or an explicit confirmation of the consequences. Show the irreversible effect in the request. Where possible, change the design so the action can be staged and confirmed later, such as scheduling a payment rather than sending it immediately.

## 126: How do you design a policy engine for approvals?

Keep the rules as data or code in one module, separate from the agent. The engine takes the tool name, arguments, requester, and environment, and returns allow, deny or require approval with a tier and approver group. Policy engines such as Open Policy Agent can evaluate these rules, but a small function also works. Test the policy with many sample inputs.

## 127: How do you version an approval policy?

Store each policy version with an ID and a date, and record the version ID on every approval request. When a decision is questioned later, you can see which rule applied. Roll out a new policy to new requests only, and let existing requests finish under the version they started with.

## 128: How do you handle a policy change while requests are pending?

Decide whether the new rule applies to pending requests. For a stricter rule, it is often safer to apply it, but that can strand a request that the reviewer already started. Record the policy version on each request and state the rule in the change notes. Do not change the approver of a pending request without logging the change.

## 129: What is the difference between blocking and non-blocking approval in an agent loop?

Blocking approval stops the whole loop until the decision arrives. Non-blocking approval lets the agent do other independent work while the approval is pending, then continues with the blocked step later. Non-blocking is faster but harder to get right, because the agent must not act on a result that depends on the pending action.

## 130: How do you avoid an agent acting on the assumption that a pending action succeeded?

Return the pending state to the model clearly, such as "Refund requested, waiting for approval, not yet issued." The model should not write "Refund complete" in its reply. Label pending and done states in the tool output, and make the final answer depend on the resolved status. Otherwise the user hears a success that never happened.

## 131: How should the model's reply change when an approval is pending?

The reply should state the action is pending, name the approver or the expected time, and say what the user can do next. The model should not promise the outcome. For background runs, the reply can point to a status page. The wording matters because users treat any confident reply as a done deal.

## 132: How do you give the reviewer enough context without leaking the model's private reasoning?

Show the proposed action, the input the user gave, the relevant data from tools, and a short reason written by the agent, if the product allows it. The raw chain of thought is not needed for a decision and may be unreliable. Focus on facts the reviewer can check, such as the record that was read and the value that will change.

## 133: How do you show a diff for a model-proposed code change?

Compute the diff in code from the old and new file contents, not from the model's description. Show the unified diff in the review screen, and run the same checks the reviewer would run, such as tests or a linter. Approve the exact diff that will be applied, and check its digest before writing.

## 134: How do you approve destructive shell commands safely?

Do not rely on the model's description of a command. Parse the command with a structured tool, allow a list of known safe commands, and gate anything else. Run the command in a sandbox with limited file access. Show the reviewer the exact command line and the working directory. Shell approval is weak when it is based only on text matching.

## 135: What should a Claude Agent SDK permission callback do when it cannot reach the reviewer?

It should deny the call by default and return a message that says approval could not be reached. Failing open means a network outage lets risky tools run. The callback should also set a timeout, so a hung reviewer service does not block the agent forever. Log the failure so the team can see outages.

## 136: How do you handle partial approval in batch operations?

Process each item as its own request, or let the reviewer approve a subset. The result should report which items ran, which were rejected and which failed. Make the batch idempotent per item, so a retry does not run the items that already succeeded. A batch that fails halfway should not leave the reviewer guessing.

## 137: How do you design a sequence of approvals for a multi-step workflow?

Decide whether each step needs approval on its own or whether one approval covers the whole plan. A plan approval is faster but can drift if the agent changes steps. A per-step approval is safer but slower. A common approach is to approve the plan first, then gate only the steps that exceed the plan's limits or leave its scope.

## 138: How do you protect an approval endpoint from abuse?

Require authentication and check the approver's role on each request. Use rate limits, validate the request body with a schema, reject unknown IDs with the same error as forbidden ones so attackers cannot probe for IDs, and log every failed attempt. Also protect the endpoint against cross-site requests if the reviewer uses a browser.

## 139: Why is a GET request dangerous for approvals?

GET requests are often followed by browsers, email scanners, link previewers and prefetchers. If a GET approves a request, these tools approve things nobody meant to approve. Use POST for any state change, and require a button click with a CSRF token on the web page.

## 140: How do you handle cancellation across a paused graph and an external approver?

When the user cancels the run, the graph should move to a cancel path, and the pending approval should be closed with status cancelled. The external approver should see that the request is gone, and any late approval should do nothing. The cancel must be recorded before the approval can change the state, so the two events do not race.

## 141: How do you handle clock skew in approval timeouts?

Store the deadline as an absolute time from a single server clock, and check it on the server, not on the reviewer's device. If the reviewer's clock is wrong, a client-side timer can show a wrong countdown. For cross-region systems, use UTC timestamps and allow a small tolerance for clock drift.

## 142: How do you test timeouts without waiting for real time?

Inject a clock into the approval code, so the test can move time forward. Fake timers, such as Vitest or Jest fake timers, can also advance the clock. Test the timeout path, the decision-just-before-timeout path, and the decision-just-after-timeout path. The last two catch the most bugs.

## 143: How would you design an approval flow for a payment agent end to end?

Start with a policy that tiers payments by amount and payee. Tier 0 runs without approval. Above that, the agent creates a request with a digest of the exact payment, a scoped token and an expiry. The approver gets a message with the summary and a link. The decision is recorded in an append-only log. On approval, the payment service runs with an idempotency key, the result is stored, and the agent gets the final status. Rejection and timeouts release any holds and tell the agent.

## 144: How do you handle an approval that is granted but the tool then fails?

Record the failure as the outcome of the approved request, not as an approval failure. The agent should retry only if the tool is idempotent and the failure is transient. Otherwise, it should report the error. Keep the approval, since the reviewer's decision is still valid for the same arguments, but limit how many retries can happen before a new approval is needed.

## 145: What is an approval SLA and how do you set one?

An SLA is the target time to a decision for each tier. Set it from the business need, for example 15 minutes for a customer-facing refund and 1 business day for a vendor change. Measure the time to decision, show it on a dashboard, and tie timeouts to the SLA. An SLA that is never measured is only a hope.

## 146: How do you handle a reviewer who edits the arguments into something the policy forbids?

Run the policy again on the edited arguments before the action runs. The edit is a new proposal, so it must pass the same gate. If it breaks a rule, reject it with a clear message, or send it to a higher tier. Never assume that an approved request stays within policy after an edit.

## 147: How do you keep the approval UX from encouraging unsafe approvals?

Make the safe choice easy to find and the risky one a deliberate action. Show the consequence next to the button, for example "This sends an email to 2,000 customers." Avoid default focus on approve for high-risk items. For irreversible actions, require the reviewer to type a short confirmation. Good UX reduces mistakes without slowing down low-risk work.

## 148: How do you run chaos tests on an approval flow?

Inject failures at each step: kill the worker during a pause, drop the decision message, delay the checkpoint write, duplicate the approval click, and restart the service during a resume. Check that each run ends in a known state with no duplicate actions and an audit entry for each decision. Chaos tests find the gaps that unit tests miss.

## 149: How do you explain approval behavior to a non-technical stakeholder?

Describe the rules in terms of money, risk and people: which actions need a second person, how long a request waits, and what happens if nobody answers. Show a sample request and the audit entry it creates. Stakeholders trust the flow more when they can see who decides and what happens when the answer is no.

## 150: What are the main design trade-offs in a human-in-the-loop approval system?

The biggest trade-off is safety against speed and cost. More gates mean more safety but more waiting and more reviewer load. Synchronous approval is simple but ties up resources, while async approval scales but needs durable state and timeouts. Strong audit and scoped credentials add work up front, but they limit damage when something goes wrong. Pick the balance per risk tier, and revisit it with real approval data.
