# AI Product UX Patterns (Streaming UI, Generative UI) Interview Questions and Answers

_Last updated: December 9, 2026_

50 interview questions with answers about designing and building the user experience of AI features: streaming text, loading and stop states, tool call progress, approvals, and generative UI. The questions split into three levels: 50 easy, 50 moderate and 50 advanced.

The code examples use React, Node.js, fetch streams, Server-Sent Events and the Vercel AI SDK (version 5 and later) with `useChat` from `@ai-sdk/react`. The ideas apply to any model provider. The API names were checked against the official AI SDK docs when this file was written, so check them again when you upgrade.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AI product UX?](#1-what-is-ai-product-ux)
- [2: Why do AI apps stream responses instead of waiting for the full answer?](#2-why-do-ai-apps-stream-responses-instead-of-waiting-for-the-full-answer)
- [3: What is time to first token and why does it matter for UX?](#3-what-is-time-to-first-token-and-why-does-it-matter-for-ux)
- [4: What is perceived latency?](#4-what-is-perceived-latency)
- [5: What is the difference between a spinner and a streaming text response?](#5-what-is-the-difference-between-a-spinner-and-a-streaming-text-response)
- [6: What is a skeleton loader and when should an AI feature use one?](#6-what-is-a-skeleton-loader-and-when-should-an-ai-feature-use-one)
- [7: What is a typing indicator?](#7-what-is-a-typing-indicator)
- [8: What does a stop button do in a chat UI?](#8-what-does-a-stop-button-do-in-a-chat-ui)
- [9: How do you cancel a streamed request in the browser?](#9-how-do-you-cancel-a-streamed-request-in-the-browser)
- [10: How do you read a streamed response with fetch?](#10-how-do-you-read-a-streamed-response-with-fetch)
- [11: What is a regenerate action?](#11-what-is-a-regenerate-action)
- [12: What is an edit and resend action?](#12-what-is-an-edit-and-resend-action)
- [13: Why should an AI answer show its sources?](#13-why-should-an-ai-answer-show-its-sources)
- [14: What is a good empty state for an AI chat?](#14-what-is-a-good-empty-state-for-an-ai-chat)
- [15: What are suggested prompts?](#15-what-are-suggested-prompts)
- [16: How should an app show an error during a streamed answer?](#16-how-should-an-app-show-an-error-during-a-streamed-answer)
- [17: What should a rate limit message say?](#17-what-should-a-rate-limit-message-say)
- [18: What do thumbs up and thumbs down buttons do?](#18-what-do-thumbs-up-and-thumbs-down-buttons-do)
- [19: What is a markdown rendering issue during streaming?](#19-what-is-a-markdown-rendering-issue-during-streaming)
- [20: Why is auto-scroll tricky in a streaming chat?](#20-why-is-auto-scroll-tricky-in-a-streaming-chat)
- [21: Should the send button stay enabled while the model is answering?](#21-should-the-send-button-stay-enabled-while-the-model-is-answering)
- [22: What is optimistic UI in an AI chat?](#22-what-is-optimistic-ui-in-an-ai-chat)
- [23: What is a blinking cursor in a streamed answer?](#23-what-is-a-blinking-cursor-in-a-streamed-answer)
- [24: What is generative UI?](#24-what-is-generative-ui)
- [25: How is generative UI different from a plain text answer?](#25-how-is-generative-ui-different-from-a-plain-text-answer)
- [26: What is a tool result card?](#26-what-is-a-tool-result-card)
- [27: What should a user see while a tool is running?](#27-what-should-a-user-see-while-a-tool-is-running)
- [28: Why should you avoid showing raw tool JSON to end users?](#28-why-should-you-avoid-showing-raw-tool-json-to-end-users)
- [29: Is a confidence score a good idea in an AI product?](#29-is-a-confidence-score-a-good-idea-in-an-ai-product)
- [30: What is a step list for a multi-step agent?](#30-what-is-a-step-list-for-a-multi-step-agent)
- [31: What does a copy button do in an AI answer?](#31-what-does-a-copy-button-do-in-an-ai-answer)
- [32: Why should code blocks in an AI answer show a language label and a copy button?](#32-why-should-code-blocks-in-an-ai-answer-show-a-language-label-and-a-copy-button)
- [33: What is a good loading state for an image generation feature?](#33-what-is-a-good-loading-state-for-an-image-generation-feature)
- [34: What is a follow-up question suggestion?](#34-what-is-a-follow-up-question-suggestion)
- [35: What should happen when the user sends a message while the last answer is still streaming?](#35-what-should-happen-when-the-user-sends-a-message-while-the-last-answer-is-still-streaming)
- [36: Where should an AI disclaimer go?](#36-where-should-an-ai-disclaimer-go)
- [37: What keyboard shortcuts should a chat input support?](#37-what-keyboard-shortcuts-should-a-chat-input-support)
- [38: How should the chat input grow as the user types?](#38-how-should-the-chat-input-grow-as-the-user-types)
- [39: Why wrap a generated component in an error boundary?](#39-why-wrap-a-generated-component-in-an-error-boundary)
- [40: What should the UI show when the model returns something it cannot render?](#40-what-should-the-ui-show-when-the-model-returns-something-it-cannot-render)
- [41: Why does each chat message need a stable ID?](#41-why-does-each-chat-message-need-a-stable-id)
- [42: What is the difference between retry and regenerate?](#42-what-is-the-difference-between-retry-and-regenerate)
- [43: How should a very long answer be shown?](#43-how-should-a-very-long-answer-be-shown)
- [44: Why should an AI feature say what data it used?](#44-why-should-an-ai-feature-say-what-data-it-used)
- [45: What is undo for an AI action?](#45-what-is-undo-for-an-ai-action)
- [46: What is a preview before an AI change is applied?](#46-what-is-a-preview-before-an-ai-change-is-applied)
- [47: What is a diff view?](#47-what-is-a-diff-view)
- [48: What is a "why did you say that" control?](#48-what-is-a-why-did-you-say-that-control)
- [49: How should a very short streamed answer look?](#49-how-should-a-very-short-streamed-answer-look)
- [50: What is a mobile concern for a streaming chat?](#50-what-is-a-mobile-concern-for-a-streaming-chat)

### Moderate Questions (51-100)

- [51: How do you start a streaming chat with useChat in React?](#51-how-do-you-start-a-streaming-chat-with-usechat-in-react)
- [52: Who owns the input field in AI SDK UI, the hook or the app?](#52-who-owns-the-input-field-in-ai-sdk-ui-the-hook-or-the-app)
- [53: What does the status value of useChat mean?](#53-what-does-the-status-value-of-usechat-mean)
- [54: How do you show a waiting indicator between submit and the first token?](#54-how-do-you-show-a-waiting-indicator-between-submit-and-the-first-token)
- [55: What is the difference between submitted and streaming in a UI?](#55-what-is-the-difference-between-submitted-and-streaming-in-a-ui)
- [56: How do you stop a streaming answer with useChat?](#56-how-do-you-stop-a-streaming-answer-with-usechat)
- [57: How do you regenerate the last answer with useChat?](#57-how-do-you-regenerate-the-last-answer-with-usechat)
- [58: What does the server route look like for useChat in AI SDK 5 and later?](#58-what-does-the-server-route-look-like-for-usechat-in-ai-sdk-5-and-later)
- [59: Why does the server need convertToModelMessages?](#59-why-does-the-server-need-converttomodelmessages)
- [60: How do you render different message parts in a UI?](#60-how-do-you-render-different-message-parts-in-a-ui)
- [61: What is a tool part in AI SDK 5 and later?](#61-what-is-a-tool-part-in-ai-sdk-5-and-later)
- [62: What states can a tool part have?](#62-what-states-can-a-tool-part-have)
- [63: How do you render a weather card when a tool finishes?](#63-how-do-you-render-a-weather-card-when-a-tool-finishes)
- [64: What is addToolOutput used for?](#64-what-is-addtooloutput-used-for)
- [65: How do you make the chat send the next request once all tool results are back?](#65-how-do-you-make-the-chat-send-the-next-request-once-all-tool-results-are-back)
- [66: What is an approval step in a chat with tools?](#66-what-is-an-approval-step-in-a-chat-with-tools)
- [67: How should a UI show a tool that changes data?](#67-how-should-a-ui-show-a-tool-that-changes-data)
- [68: What is a custom data part?](#68-what-is-a-custom-data-part)
- [69: What is a transient data part?](#69-what-is-a-transient-data-part)
- [70: What does a reasoning part look like in the UI?](#70-what-does-a-reasoning-part-look-like-in-the-ui)
- [71: How do you show sources or citations from a streamed answer?](#71-how-do-you-show-sources-or-citations-from-a-streamed-answer)
- [72: How do you handle errors from useChat?](#72-how-do-you-handle-errors-from-usechat)
- [73: How do you keep the partial answer when a stream fails?](#73-how-do-you-keep-the-partial-answer-when-a-stream-fails)
- [74: What does an onFinish callback do in streamText on the server?](#74-what-does-an-onfinish-callback-do-in-streamtext-on-the-server)
- [75: How do you stop the model when the client disconnects?](#75-how-do-you-stop-the-model-when-the-client-disconnects)
- [76: What is Server-Sent Events and how does it carry model output?](#76-what-is-server-sent-events-and-how-does-it-carry-model-output)
- [77: How do you write an SSE response in Node.js?](#77-how-do-you-write-an-sse-response-in-nodejs)
- [78: What is the difference between EventSource and fetch streams?](#78-what-is-the-difference-between-eventsource-and-fetch-streams)
- [79: Why does a chat need a flush after each token in Node.js?](#79-why-does-a-chat-need-a-flush-after-each-token-in-nodejs)
- [80: What is a partial JSON object in a streamed answer?](#80-what-is-a-partial-json-object-in-a-streamed-answer)
- [81: How do you show a streamed list of items without it jumping?](#81-how-do-you-show-a-streamed-list-of-items-without-it-jumping)
- [82: How do you avoid too many re-renders while text streams?](#82-how-do-you-avoid-too-many-re-renders-while-text-streams)
- [83: How do you render markdown while it streams?](#83-how-do-you-render-markdown-while-it-streams)
- [84: How do you let screen reader users follow a streamed answer?](#84-how-do-you-let-screen-reader-users-follow-a-streamed-answer)
- [85: What should focus do after the user submits a message?](#85-what-should-focus-do-after-the-user-submits-a-message)
- [86: How do you persist a chat so users see history after a reload?](#86-how-do-you-persist-a-chat-so-users-see-history-after-a-reload)
- [87: What is the initial messages option in useChat?](#87-what-is-the-initial-messages-option-in-usechat)
- [88: How do you show an optimistic user message with useChat?](#88-how-do-you-show-an-optimistic-user-message-with-usechat)
- [89: How do you build a feedback button that works with streamed answers?](#89-how-do-you-build-a-feedback-button-that-works-with-streamed-answers)
- [90: What is a stream resume and why do UIs need it?](#90-what-is-a-stream-resume-and-why-do-uis-need-it)
- [91: What is a common problem with rendering tool calls in a long chat?](#91-what-is-a-common-problem-with-rendering-tool-calls-in-a-long-chat)
- [92: How do you show progress for a long-running tool?](#92-how-do-you-show-progress-for-a-long-running-tool)
- [93: What should a generative UI component do when the data is incomplete?](#93-what-should-a-generative-ui-component-do-when-the-data-is-incomplete)
- [94: How do you turn a tool output into a form the user fills in?](#94-how-do-you-turn-a-tool-output-into-a-form-the-user-fills-in)
- [95: How do you choose between a text answer and a generated component?](#95-how-do-you-choose-between-a-text-answer-and-a-generated-component)
- [96: How do you make a generated chart accessible?](#96-how-do-you-make-a-generated-chart-accessible)
- [97: What is a message action menu?](#97-what-is-a-message-action-menu)
- [98: How should a chat handle attachments sent with a message?](#98-how-should-a-chat-handle-attachments-sent-with-a-message)
- [99: How do you test a streaming UI without calling a real model?](#99-how-do-you-test-a-streaming-ui-without-calling-a-real-model)
- [100: What metrics show whether a streaming UX is good?](#100-what-metrics-show-whether-a-streaming-ux-is-good)

### Advanced Questions (101-150)

- [101: How would you design the UX for an agent that runs for several minutes?](#101-how-would-you-design-the-ux-for-an-agent-that-runs-for-several-minutes)
- [102: What is the main trade-off between a text stream and a structured event stream?](#102-what-is-the-main-trade-off-between-a-text-stream-and-a-structured-event-stream)
- [103: How do you version the event protocol between server and UI?](#103-how-do-you-version-the-event-protocol-between-server-and-ui)
- [104: How do you handle a stream that ends without the done event?](#104-how-do-you-handle-a-stream-that-ends-without-the-done-event)
- [105: What happens to a stream behind a CDN or proxy with a timeout?](#105-what-happens-to-a-stream-behind-a-cdn-or-proxy-with-a-timeout)
- [106: How do you handle backpressure in a streamed UI?](#106-how-do-you-handle-backpressure-in-a-streamed-ui)
- [107: How does a streamed answer affect memory on a long page?](#107-how-does-a-streamed-answer-affect-memory-on-a-long-page)
- [108: What is a race condition in a chat UI?](#108-what-is-a-race-condition-in-a-chat-ui)
- [109: How do you handle the user changing the conversation while a stream is running?](#109-how-do-you-handle-the-user-changing-the-conversation-while-a-stream-is-running)
- [110: What is the difference between an optimistic update and a server-confirmed update for tool results?](#110-what-is-the-difference-between-an-optimistic-update-and-a-server-confirmed-update-for-tool-results)
- [111: How do you design approval flows so users do not click through without reading?](#111-how-do-you-design-approval-flows-so-users-do-not-click-through-without-reading)
- [112: What security issues come from rendering model output in the UI?](#112-what-security-issues-come-from-rendering-model-output-in-the-ui)
- [113: What is prompt injection in a UI context?](#113-what-is-prompt-injection-in-a-ui-context)
- [114: How do you prevent a generated link or image from leaking data?](#114-how-do-you-prevent-a-generated-link-or-image-from-leaking-data)
- [115: How should the UI handle a model that calls a tool with wrong arguments?](#115-how-should-the-ui-handle-a-model-that-calls-a-tool-with-wrong-arguments)
- [116: What is a good way to show that an answer is cached?](#116-what-is-a-good-way-to-show-that-an-answer-is-cached)
- [117: How do you design for users who turn off streaming, such as on slow networks?](#117-how-do-you-design-for-users-who-turn-off-streaming-such-as-on-slow-networks)
- [118: What are the trade-offs of generating UI on the server with React Server Components?](#118-what-are-the-trade-offs-of-generating-ui-on-the-server-with-react-server-components)
- [119: How would you migrate from AI SDK RSC to AI SDK UI?](#119-how-would-you-migrate-from-ai-sdk-rsc-to-ai-sdk-ui)
- [120: How do you test generative UI components against many model outputs?](#120-how-do-you-test-generative-ui-components-against-many-model-outputs)
- [121: What is a good way to measure the quality of a generative UI?](#121-what-is-a-good-way-to-measure-the-quality-of-a-generative-ui)
- [122: How do you handle very large tool outputs in the UI?](#122-how-do-you-handle-very-large-tool-outputs-in-the-ui)
- [123: What is a streaming JSON parser and when do you need one?](#123-what-is-a-streaming-json-parser-and-when-do-you-need-one)
- [124: How do you handle a model that streams a field with a wrong type?](#124-how-do-you-handle-a-model-that-streams-a-field-with-a-wrong-type)
- [125: How do you design a UI for multiple models or providers with different streaming behavior?](#125-how-do-you-design-a-ui-for-multiple-models-or-providers-with-different-streaming-behavior)
- [126: What is a deterministic fallback for an AI feature?](#126-what-is-a-deterministic-fallback-for-an-ai-feature)
- [127: How do you explain uncertainty in a generated answer without confusing users?](#127-how-do-you-explain-uncertainty-in-a-generated-answer-without-confusing-users)
- [128: What are the accessibility risks of a streaming region on a page?](#128-what-are-the-accessibility-risks-of-a-streaming-region-on-a-page)
- [129: How do you keep a generated form accessible?](#129-how-do-you-keep-a-generated-form-accessible)
- [130: How do you design the mobile UX for a tool that asks for approval?](#130-how-do-you-design-the-mobile-ux-for-a-tool-that-asks-for-approval)
- [131: How do you handle a conversation that gets too long for the model?](#131-how-do-you-handle-a-conversation-that-gets-too-long-for-the-model)
- [132: How do you show the user what context the model used from memory?](#132-how-do-you-show-the-user-what-context-the-model-used-from-memory)
- [133: What is a good way to show costs or quotas in an AI product?](#133-what-is-a-good-way-to-show-costs-or-quotas-in-an-ai-product)
- [134: How do you measure perceived speed in production?](#134-how-do-you-measure-perceived-speed-in-production)
- [135: What is an A/B test for streaming UX and what should you measure?](#135-what-is-an-ab-test-for-streaming-ux-and-what-should-you-measure)
- [136: How do you debug a stream that looks correct on the server but wrong in the browser?](#136-how-do-you-debug-a-stream-that-looks-correct-on-the-server-but-wrong-in-the-browser)
- [137: How do you avoid a flicker when a streamed component changes from skeleton to content?](#137-how-do-you-avoid-a-flicker-when-a-streamed-component-changes-from-skeleton-to-content)
- [138: What is the role of React keys in a streamed message list?](#138-what-is-the-role-of-react-keys-in-a-streamed-message-list)
- [139: How do you design a UI for a multi-agent system where agents hand off to each other?](#139-how-do-you-design-a-ui-for-a-multi-agent-system-where-agents-hand-off-to-each-other)
- [140: What should the UI show when the model refuses a request?](#140-what-should-the-ui-show-when-the-model-refuses-a-request)
- [141: How do you handle concurrent edits when the model and the user both change a document?](#141-how-do-you-handle-concurrent-edits-when-the-model-and-the-user-both-change-a-document)
- [142: What is the difference between a streamed answer and a streamed document edit?](#142-what-is-the-difference-between-a-streamed-answer-and-a-streamed-document-edit)
- [143: How do you design a keyboard-only workflow for a generative UI?](#143-how-do-you-design-a-keyboard-only-workflow-for-a-generative-ui)
- [144: How do you handle localization in streamed AI output?](#144-how-do-you-handle-localization-in-streamed-ai-output)
- [145: What is a common failure of progress bars in AI features?](#145-what-is-a-common-failure-of-progress-bars-in-ai-features)
- [146: How would you design the UX for a feature where the model can edit user data?](#146-how-would-you-design-the-ux-for-a-feature-where-the-model-can-edit-user-data)
- [147: What is a good way to handle a slow tool in the middle of an answer?](#147-what-is-a-good-way-to-handle-a-slow-tool-in-the-middle-of-an-answer)
- [148: How do you reduce cost and latency without hurting the UX?](#148-how-do-you-reduce-cost-and-latency-without-hurting-the-ux)
- [149: How would you explain a streaming UX design to a product manager who wants a spinner only?](#149-how-would-you-explain-a-streaming-ux-design-to-a-product-manager-who-wants-a-spinner-only)
- [150: What is the most important principle for AI product UX?](#150-what-is-the-most-important-principle-for-ai-product-ux)

---

# Easy Questions (1-50)

## 1: What is AI product UX?

AI product UX is the design of how people use features that run on a model, such as chat, summaries, search answers, or generated forms. It covers how the app shows waiting, partial answers, errors, sources, and the next step the user can take. Model output is slow, uncertain, and sometimes wrong, so the UX has to handle these things in ways that normal forms and lists do not.

## 2: Why do AI apps stream responses instead of waiting for the full answer?

A model writes text one token at a time, so a full answer can take many seconds. Streaming shows the first words early, which lowers the wait the user feels even when the total time stays the same. The user can also start reading and decide sooner whether the answer is useful.

## 3: What is time to first token and why does it matter for UX?

Time to first token (TTFT) is the delay between sending a request and receiving the first token of the reply. Users judge how fast an app feels mostly by when text first appears. Measure TTFT on the client, from the submit click to the first rendered character, not only on the server.

## 4: What is perceived latency?

Perceived latency is how long a wait feels to the user, which is not always the real elapsed time. Visible progress, early partial content, and a clear state label all make a wait feel shorter. Good UX work often cuts the perceived wait without making the server faster.

## 5: What is the difference between a spinner and a streaming text response?

A spinner says work is happening but shows no content until the work finishes. A streaming response fills the message as tokens arrive, so the user can read while the model keeps working. Streaming suits long text answers. A spinner or skeleton can still be the right choice for short results or data that arrives in one piece.

## 6: What is a skeleton loader and when should an AI feature use one?

A skeleton loader is a grey placeholder shaped like the final content, shown before the content arrives. Use it for structured results such as a card, a table, or a chart that appears in one piece. For free text, stream the words instead, so the user does not stare at an empty box.

## 7: What is a typing indicator?

A typing indicator is a small animation, often three dots, shown while the assistant prepares a reply. It tells the user that the request was received and the app is working. Remove it as soon as real content starts to appear, so two signals do not compete.

## 8: What does a stop button do in a chat UI?

A stop button cancels the current generation, so the user does not wait for an answer they no longer need. On the client, it aborts the request. The UI should keep the text that already arrived and mark the message as stopped. It should not delete the message.

## 9: How do you cancel a streamed request in the browser?

Create an `AbortController`, pass its `signal` to `fetch`, and call `abort()` when the user clicks Stop.

```js
const controller = new AbortController();

const response = await fetch("/api/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ messages }),
  signal: controller.signal,
});

// Later, when the user clicks Stop:
controller.abort();
```

The `fetch` promise rejects with an `AbortError` after `abort()`, so catch that error and keep the partial text instead of showing a failure.

## 10: How do you read a streamed response with fetch?

Use `response.body.getReader()` and a `TextDecoder` in a loop. Pass `{ stream: true }` to `decode` so a multi-byte character split across two chunks is decoded correctly.

```js
async function readStream(response, onText) {
  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    onText(decoder.decode(value, { stream: true }));
  }
}
```

## 11: What is a regenerate action?

Regenerate asks the model to write the last answer again, usually with the same prompt. Users use it when an answer was poor or when they want another option. The app should replace only the last assistant message and leave the earlier messages as they were.

## 12: What is an edit and resend action?

Edit and resend lets a user change an earlier message and send it again. The app then removes the messages after the edited one and generates a new reply. Users need to see that the later messages will be replaced, so the action should show a short warning or make the branch visible.

## 13: Why should an AI answer show its sources?

Sources let users check claims and build trust, especially for factual questions. A common pattern is short numbered citations in the text, with a list of links at the end. Show only the sources the model actually used in the answer. Otherwise the citations give a false sense of support.

## 14: What is a good empty state for an AI chat?

The empty state is what the user sees before the first message. A good one explains what the assistant can do and offers a few example prompts the user can click. This helps people who do not know what to ask, which is a common problem with a blank chat box.

## 15: What are suggested prompts?

Suggested prompts are clickable example questions shown near the input. Clicking one fills the input or sends the message right away. They lower the effort of the first message and show the range of tasks the feature supports. Keep them specific to the product and change them over time so they do not feel fixed.

## 16: How should an app show an error during a streamed answer?

If the stream fails halfway, keep the partial text, show a clear message under it, and offer a retry button. Do not clear the message and do not show a raw error code. The user should understand that part of the answer exists and that they can try again.

## 17: What should a rate limit message say?

It should say that the user sent too many requests or hit a usage cap, and when they can try again if the server tells the app. Keep it short and specific, for example "You have reached the limit for this hour. Try again at 3 PM." Avoid generic text such as "Something went wrong", because the user cannot act on it.

## 18: What do thumbs up and thumbs down buttons do?

They let users rate an answer. The ratings show the team which answers are weak and give material for evals. Store the message ID with each rating. Ask for a reason only after a thumbs down, because asking on every answer is annoying.

## 19: What is a markdown rendering issue during streaming?

Text arrives in partial pieces, so a bold marker or a code fence may not be closed yet. A naive renderer can show raw symbols or break the layout for a moment. Use a markdown renderer that handles streaming, or show an incomplete block as plain text until it closes.

## 20: Why is auto-scroll tricky in a streaming chat?

The view should follow new text while the user is at the bottom. It should stop following when the user scrolls up to read earlier content. Forcing a scroll on every token takes control away from the user. Check how far the user is from the bottom before you scroll.

```js
function isNearBottom(el, threshold = 48) {
  return el.scrollHeight - el.scrollTop - el.clientHeight < threshold;
}
```

## 21: Should the send button stay enabled while the model is answering?

Most chat apps turn the send button into a stop button while the answer streams, so the user has one clear action. Some products let the user type the next message and queue it. Pick one behavior on purpose and show it. A disabled input with no reason looks broken.

## 22: What is optimistic UI in an AI chat?

Optimistic UI shows the user's message in the list right away, before the server confirms it. This makes the app feel fast. If the request fails, remove the message or mark it as failed with a retry option.

## 23: What is a blinking cursor in a streamed answer?

A cursor after the last character shows that the text is still arriving. It tells the user the answer is not finished. Remove the cursor when the stream ends. Do not put the cursor in the text itself, because it would be copied with the answer.

## 24: What is generative UI?

Generative UI means the model picks which interface element to show, such as a weather card, a chart, or a form, and the app renders a component for that choice. The model does not write arbitrary UI code. It calls a tool or returns a structured description, and the app maps that to components it already trusts.

## 25: How is generative UI different from a plain text answer?

A text answer is only words. Generative UI returns structured data that the app turns into a real component with buttons, inputs, or a chart. It works best when the answer has a clear shape, such as a list of flight options or a date picker, and the user needs to act on the result.

## 26: What is a tool result card?

When the model calls a tool, such as a search or a lookup, the app can show the result as a card instead of raw text or JSON. Cards make results easy to scan and keep the chat readable. Show a card only for results the user cares about, and put the full details behind a click.

## 27: What should a user see while a tool is running?

A short status line that names the action, such as "Searching your orders", is better than a generic spinner. It tells the user what the assistant is doing and why they are waiting. Use plain words for the label and remove it when the tool finishes.

## 28: Why should you avoid showing raw tool JSON to end users?

Raw JSON is hard to read, and it often shows internal field names, IDs, or data the user should not see. Map the tool output to a friendly view. Keep the raw output in logs or a debug panel for developers.

## 29: Is a confidence score a good idea in an AI product?

A score such as 92% can mislead users, because model scores are often poorly calibrated. Prefer signals based on evidence, such as "Based on 3 documents in your workspace." When the answer is a guess, say so in words.

## 30: What is a step list for a multi-step agent?

When an agent runs several steps, such as reading files, searching, and then writing, a short list shows which steps finished and which is running. It makes a long task feel under control. Mark each step as pending, running, done, or failed, and let users expand a step for details.

## 31: What does a copy button do in an AI answer?

A copy button lets users move the answer into another app. Copy the rendered text or the markdown source, and show brief feedback such as "Copied". Test it with code blocks, because copying from styled HTML can lose line breaks.

## 32: Why should code blocks in an AI answer show a language label and a copy button?

Users often want to paste the code directly, and the label tells them which language it is. These small features are used all the time. Make sure the copy action copies the code as plain text, without line numbers or extra UI text.

## 33: What is a good loading state for an image generation feature?

Image generation often takes longer than text. Show a placeholder with the final size, so the layout does not jump, plus a status label. If the provider sends a preview, show it and replace it with the final image when that arrives.

## 34: What is a follow-up question suggestion?

After an answer, the app can offer one to three likely next questions. These help users go deeper without typing. Generate them from the answer, keep them short, and skip them when the answer is an error.

## 35: What should happen when the user sends a message while the last answer is still streaming?

The app has to pick a behavior: block the send, stop the current stream and send the new message, or queue the message. Blocking with no explanation feels broken. Many chat apps stop the current stream and send the new message. The UI should show that change clearly.

## 36: Where should an AI disclaimer go?

A disclaimer tells users that answers can be wrong or that the feature is experimental. Put it near the input or in the empty state, not as a warning after every answer. Use a stronger notice for high-risk topics such as medical or legal questions, and link to a path where a person can help.

## 37: What keyboard shortcuts should a chat input support?

Enter sends the message, and Shift+Enter adds a new line. Escape can stop generation. Do not send while an IME is composing text, because pressing Enter there confirms a character, not the message.

```js
function onKeyDown(event) {
  if (
    event.key === "Enter" &&
    !event.shiftKey &&
    !event.nativeEvent.isComposing
  ) {
    event.preventDefault();
    send();
  }
}
```

## 38: How should the chat input grow as the user types?

Start with one line and grow as the user types, up to a maximum height. Then scroll inside the box. Growing without a limit pushes the answer off the screen. Keep the send button visible at all times.

## 39: Why wrap a generated component in an error boundary?

An error boundary is a React component that catches render errors in its children and shows a fallback. Generated components come from model output and can get unexpected props, so wrap each one. A single broken card should not blank the whole chat.

```jsx
import { Component } from "react";

class CardBoundary extends Component {
  state = { failed: false };

  static getDerivedStateFromError() {
    return { failed: true };
  }

  render() {
    if (this.state.failed) return <p>This result could not be shown.</p>;
    return this.props.children;
  }
}
```

## 40: What should the UI show when the model returns something it cannot render?

Show the text part of the answer, or a plain message such as "I could not show this as a card", instead of a blank area. Validate the structure before rendering and log the failure. The user should always get something they can read.

## 41: Why does each chat message need a stable ID?

A stable ID lets React keep the same component for a message while its text grows. It also lets regenerate target one message and lets feedback be linked to the right answer. Use the ID that the chat library or server gives you, not the array index.

## 42: What is the difference between retry and regenerate?

Retry sends a failed request again, usually after a network or server error, and the user's message does not change. Regenerate asks for a new answer to a message that already succeeded. Keep the two labels separate, because the user's intent is different.

## 43: How should a very long answer be shown?

Collapse long answers after a set height and add a button to expand them. For long lists, let users page through the items. Keep the copy action working on the full content, not just the visible part.

## 44: Why should an AI feature say what data it used?

Users trust a feature more when they know what it read, such as "Using your last 30 days of orders". Show the scope near the answer or in a small info line. The same line helps users notice when the feature used the wrong data.

## 45: What is undo for an AI action?

When an AI action changes data, such as renaming files or editing a draft, show an undo option for a short time. Undo is often better than a confirm dialog on every step. Store the previous state so the revert is exact.

## 46: What is a preview before an AI change is applied?

The app shows the proposed change first, and the user accepts or rejects it. This is common in code and document editors. It keeps the user in control of what changes, and it lowers the cost of a wrong suggestion.

## 47: What is a diff view?

A diff view shows the old and new text, side by side or inline, with additions and removals marked. It makes it easy to check a suggested edit. Use it for text, code, and structured data, where small changes matter.

## 48: What is a "why did you say that" control?

It is a control that shows the sources or tool results behind one part of the answer. It lets users challenge a claim. Base the content on the retrieved sources or tool outputs. Do not show a made-up explanation of the model's internal thinking.

## 49: How should a very short streamed answer look?

A short answer can arrive all at once, so streaming looks like a flash. The layout should stay stable, with no jump from a skeleton to the text. Do not add an artificial typing delay to make it look live. That wastes the user's time.

## 50: What is a mobile concern for a streaming chat?

On mobile, the on-screen keyboard covers part of the page, and the bottom input can jump when the keyboard opens. Use the visual viewport or safe area insets, and keep the latest message visible. Also remember that touch targets for stop, copy, and feedback buttons need to be large enough to tap.

# Moderate Questions (51-100)

## 51: How do you start a streaming chat with useChat in React?

Install `ai`, `@ai-sdk/react`, and a provider package. Call `useChat` in a client component, keep the input text in your own state, and call `sendMessage` on submit. The hook returns `messages`, `status`, `stop`, and `regenerate`.

```jsx
"use client";
import { useState } from "react";
import { useChat } from "@ai-sdk/react";

export default function Chat() {
  const [input, setInput] = useState("");
  const { messages, sendMessage, status } = useChat();

  function onSubmit(event) {
    event.preventDefault();
    if (!input.trim()) return;
    sendMessage({ text: input });
    setInput("");
  }

  return (
    <form onSubmit={onSubmit}>
      {messages.map((m) => (
        <div key={m.id}>
          {m.parts.map((part, i) =>
            part.type === "text" ? <p key={i}>{part.text}</p> : null,
          )}
        </div>
      ))}
      <input
        value={input}
        onChange={(e) => setInput(e.target.value)}
        disabled={status !== "ready"}
      />
    </form>
  );
}
```

## 52: Who owns the input field in AI SDK UI, the hook or the app?

In AI SDK 5 and later, the app owns the input. The hook does not keep the text box value for you. This makes it easy to add attachments, mentions, or a custom send flow. Older examples that return `input` and `handleInputChange` from `useChat` belong to earlier major versions.

## 53: What does the status value of useChat mean?

The status describes where the request is. `submitted` means the message was sent and the server has not started streaming yet. `streaming` means tokens are arriving. `ready` means the chat is idle and can accept a new message. `error` means the last request failed.

## 54: How do you show a waiting indicator between submit and the first token?

Show the indicator when `status` is `submitted`, and remove it when the first text part appears or the status changes to `streaming`. The `submitted` state covers the network round trip and the model's time to first token, so it is the right place for a typing indicator.

## 55: What is the difference between submitted and streaming in a UI?

Both states mean the app is busy, but they look different to users. `submitted` has no content yet, so show a short indicator. `streaming` has partial content, so show the text with a cursor. Switching the view between them makes the wait feel shorter.

## 56: How do you stop a streaming answer with useChat?

Call `stop()` from the hook. It aborts the request on the client. The message keeps the text that already arrived, and `status` returns to `ready`.

```jsx
const { status, stop } = useChat();

{
  status === "streaming" ? (
    <button type="button" onClick={stop}>
      Stop
    </button>
  ) : null;
}
```

## 57: How do you regenerate the last answer with useChat?

Call `regenerate()`. The hook removes the last assistant message, sends the conversation again, and streams the new answer. Show the button only when the last message is from the assistant and the status is `ready`.

## 58: What does the server route look like for useChat in AI SDK 5 and later?

The route receives the UI messages, converts them to model messages, calls `streamText`, and returns a UI message stream. This sample uses Next.js route handler conventions.

```js
import { streamText, convertToModelMessages } from "ai";
import { openai } from "@ai-sdk/openai";

export async function POST(req) {
  const { messages } = await req.json();

  const result = streamText({
    model: openai("gpt-4o"),
    messages: await convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse();
}
```

## 59: Why does the server need convertToModelMessages?

The UI message format includes parts for tool calls, reasoning, sources, and custom data that the model does not accept as input. `convertToModelMessages` turns the UI messages into the format the model provider expects. Skipping it causes errors or drops context when the chat includes tool calls.

## 60: How do you render different message parts in a UI?

Loop over `message.parts` and branch on `part.type`. Text parts have a `text` field. Tool parts use a type such as `tool-getWeather`, and reasoning parts have their own type. Render unknown types as nothing, so new part types do not crash the page.

## 61: What is a tool part in AI SDK 5 and later?

A tool part is an entry in `message.parts` for one tool call. Its type is `tool-` followed by the tool name for static tools, and `dynamic-tool` for tools whose names are not known at compile time. The part has a `state` field, a `toolCallId`, and an `input`. When the tool finishes, `output` or `errorText` is set.

## 62: What states can a tool part have?

The common states are `input-streaming`, `input-available`, `output-available`, and `output-error`. The approval states are `approval-requested`, `approval-responded`, and `output-denied`. Render a different view for each state, so the user sees progress and errors clearly.

## 63: How do you render a weather card when a tool finishes?

Check the part type and state, then render the component with `part.output`. Show a short loading label while the tool runs, and show `errorText` if the tool fails.

```jsx
function renderPart(part, i) {
  if (part.type !== "tool-getWeather") return null;

  switch (part.state) {
    case "input-streaming":
    case "input-available":
      return <p key={i}>Checking the weather...</p>;
    case "output-available":
      return <WeatherCard key={i} {...part.output} />;
    case "output-error":
      return <p key={i}>Weather lookup failed: {part.errorText}</p>;
    default:
      return null;
  }
}
```

## 64: What is addToolOutput used for?

Use `addToolOutput` on the client when a tool runs in the browser, or when the user fills in a form that answers a tool call. Pass the `toolCallId`, the tool name, and the output. The chat then continues from that result.

```js
addToolOutput({
  tool: "askColor",
  toolCallId: part.toolCallId,
  output: { color: "blue" },
});
```

## 65: How do you make the chat send the next request once all tool results are back?

Set `sendAutomaticallyWhen` in `useChat` and pass `lastAssistantMessageIsCompleteWithToolCalls`. The hook then sends the messages again as soon as every tool call in the last assistant message has an output. Without it, the app has to call `sendMessage` by hand after each result.

```js
import { lastAssistantMessageIsCompleteWithToolCalls } from "ai";

const chat = useChat({
  sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithToolCalls,
});
```

## 66: What is an approval step in a chat with tools?

An approval step pauses a tool call until the user agrees. This suits actions with side effects, such as sending an email or deleting a record. The tool part moves to `approval-requested`, and the UI shows Approve and Deny buttons. The app sends the decision back with `addToolApprovalResponse`.

## 67: How should a UI show a tool that changes data?

Show what will change before the user confirms, such as the recipient and subject of an email. After the action runs, show the result and an undo option if one exists. Do not hide the action inside a generic "Done" message, because users need to know what changed.

## 68: What is a custom data part?

A custom data part lets the server send extra data to the UI, such as progress numbers or a status label, that is not part of the model's text. In AI SDK UI, these have types that start with `data-`, such as `data-progress`. The UI can render them as a progress bar or a status line, and the model never sees them.

## 69: What is a transient data part?

A transient data part is sent to the UI but not stored in the message history. It is useful for short-lived status, such as "Connecting to the database", that should disappear when the answer is done. Use stored data parts for results the user may want to see again.

## 70: What does a reasoning part look like in the UI?

Some models return reasoning text before the answer. The UI can show it in a collapsed block, such as "Thought for 4 seconds", and let the user expand it. Keep the final answer as the main content, and do not show the reasoning as if it were the answer.

## 71: How do you show sources or citations from a streamed answer?

Render source parts, which come from the model or from a retrieval tool, in a list below the answer. Link each one to its URL and show a title. Match the numbers in the text to the list, so a reader can jump from a claim to its source.

## 72: How do you handle errors from useChat?

The hook returns an `error` value when a request fails. Show a message under the last assistant message, and offer a retry button that calls `regenerate()`. You can also pass an `onError` callback to log the error with the request context.

## 73: How do you keep the partial answer when a stream fails?

The messages array keeps the parts that arrived before the failure. Do not clear them on error. Mark the message as incomplete in the UI, show the error, and let the user retry. This is better than showing an empty bubble.

## 74: What does an onFinish callback do in streamText on the server?

`onFinish` runs after the model finishes and gets the final text, usage, and steps. Use it to save the conversation or log token counts. Do not use it to send the first tokens to the client, because the stream already does that.

## 75: How do you stop the model when the client disconnects?

Pass the request's abort signal to `streamText` so the model call stops when the browser closes the connection. This saves money and time on answers that nobody will read.

```js
export async function POST(req) {
  const { messages } = await req.json();

  const result = streamText({
    model: openai("gpt-4o"),
    messages: await convertToModelMessages(messages),
    abortSignal: req.signal,
  });

  return result.toUIMessageStreamResponse();
}
```

## 76: What is Server-Sent Events and how does it carry model output?

Server-Sent Events (SSE) is a one-way stream over HTTP. The server sends lines that start with `data:` and end with a blank line, and the browser reads them with `EventSource` or a fetch reader. Many model APIs use this format. It is simple, works through most proxies, and reconnects on its own when you use `EventSource`.

## 77: How do you write an SSE response in Node.js?

Set the content type to `text/event-stream`, then write each event as `data:` followed by a blank line. Keep the connection open until the model finishes.

```js
import { createServer } from "node:http";

createServer(async (req, res) => {
  res.writeHead(200, {
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache",
    Connection: "keep-alive",
  });

  for (const word of ["Hello", " ", "world"]) {
    res.write(`data: ${JSON.stringify({ text: word })}\n\n`);
    await new Promise((r) => setTimeout(r, 100));
  }
  res.write("data: [DONE]\n\n");
  res.end();
}).listen(3000);
```

## 78: What is the difference between EventSource and fetch streams?

`EventSource` only supports GET requests and parses SSE for you, and it reconnects automatically. A fetch stream supports POST bodies, custom headers, and any response format. Chat apps often use fetch because they send the conversation in a POST body.

## 79: Why does a chat need a flush after each token in Node.js?

Node may buffer small writes, so the client sees text in large chunks, which makes the stream look jerky. Most frameworks flush for you. If you write your own stream, check that compression or a proxy does not buffer the response, and send the header `X-Accel-Buffering: no` behind nginx.

## 80: What is a partial JSON object in a streamed answer?

When the model streams a JSON object, the app gets a half-finished object, such as `{"title": "Hel`. The UI should render the fields that are complete and show placeholders for the rest. The `useObject` hook in AI SDK UI and the `partial` mode of structured output handle this for you.

## 81: How do you show a streamed list of items without it jumping?

Reserve the space for the list, use stable keys, and append new items at the end. If an item changes after it was shown, update it in place. Rebuilding the whole list on each chunk causes flicker and lost focus.

## 82: How do you avoid too many re-renders while text streams?

Each token can trigger a render, which is wasteful for long answers. Let React batch updates, and keep the streamed message in a small component so only that part re-renders. For very long answers, throttle the UI update to about every 50 to 100 ms.

## 83: How do you render markdown while it streams?

Parse the markdown on each update, but keep the layout stable. Code blocks are the main issue, because an open fence makes the rest of the text look like code until it closes. Use a streaming-aware markdown renderer, and show a code block with its language label as soon as the fence opens.

## 84: How do you let screen reader users follow a streamed answer?

Do not announce every token, because the screen reader will talk over itself. Put the finished answer in a live region with `aria-live="polite"`, or announce only the start and the end of a stream. Give the stop button a clear label.

## 85: What should focus do after the user submits a message?

Keep focus in the input so the user can type the next message. If you add a stop button, do not move focus to it automatically, because a keypress could trigger it by mistake. After an error, move focus to the error message only if the user needs to act on it.

## 86: How do you persist a chat so users see history after a reload?

Save the messages on the server after each turn, using `onFinish` or the message list from the client. Store each message with its ID and parts, not only the text, so tool results and sources come back. Load the history on the server, then pass it as the initial `messages` value.

## 87: What is the initial messages option in useChat?

The `messages` option sets the chat history when the component mounts. Pass the saved messages from the server to show past conversations. The hook uses them as the starting state, and new messages are added to the end.

## 88: How do you show an optimistic user message with useChat?

`sendMessage` adds the user's message to the list right away, before the server replies. If the request fails, the user message stays with the error state. You can show it as failed and let the user retry with `regenerate` or by sending it again.

## 89: How do you build a feedback button that works with streamed answers?

Store the message ID and the rating on the server, not the rendered text. Wait until `status` is `ready` before enabling the buttons, so you do not rate a partial answer. Send the rating with the message ID and a short reason if the user gave one.

## 90: What is a stream resume and why do UIs need it?

A stream resume lets the client reconnect to an answer that is still running after a page reload or a network drop. The server keeps the stream and replays the missed parts. This matters for long agent runs, where a short network loss should not waste minutes of work.

## 91: What is a common problem with rendering tool calls in a long chat?

Each tool call adds parts to a message, so a long agent run can produce hundreds of parts. Rendering all of them makes the page slow and noisy. Group the steps, show the last few in full, and collapse the rest.

## 92: How do you show progress for a long-running tool?

Have the tool write progress updates as custom data parts, such as a percentage or a step name. The UI renders them in the tool's card while the tool runs. Keep updates coarse, for example every few seconds, to avoid flooding the stream.

## 93: What should a generative UI component do when the data is incomplete?

It should show the fields it has and a placeholder for the rest, without crashing. Check each field before you render it, and keep the layout the same size so the card does not jump as data arrives.

## 94: How do you turn a tool output into a form the user fills in?

Create a tool with no `execute` function, so the tool waits for the user. Render a form for the tool part in `input-available` state, and call `addToolOutput` with the values when the user submits. The model then continues with the answer.

## 95: How do you choose between a text answer and a generated component?

Use a component when the user needs to act on the result, such as picking a date, comparing options, or confirming a change. Use text for explanations and short facts. A component for a simple answer adds noise, and text for a choice list forces the user to retype details.

## 96: How do you make a generated chart accessible?

Give the chart a text summary, such as the highest value and the trend, and put it near the chart. Add a data table that users can open. Color alone should not carry meaning, so mark each series with a label or pattern too.

## 97: What is a message action menu?

It is a small menu on each message with actions such as copy, share, edit, delete, and feedback. Keep the most common actions visible and move rare ones into the menu. Use a menu button with keyboard support, not a row of icons with no labels.

## 98: How should a chat handle attachments sent with a message?

Upload the file first, then send the message with a file part that points to the uploaded file. Show the upload progress in the input area and block sending until the upload finishes. Show image thumbnails in the message list, and show file names for other types.

## 99: How do you test a streaming UI without calling a real model?

Use a mock model from the AI SDK test helpers, or a fake route that streams fixed chunks. Test the states the UI must show: submitted, streaming, error, stopped, and complete. Test a stream that stops halfway, because that is where most UI bugs appear.

## 100: What metrics show whether a streaming UX is good?

Track time to first token seen by the user, time to a complete answer, the stop rate, the regenerate rate, and thumbs down rate. A high stop rate early in a stream can mean the answer started badly. Measure in the browser, because server timings miss network and render delays.

# Advanced Questions (101-150)

## 101: How would you design the UX for an agent that runs for several minutes?

Show the plan, the current step, and a clear status for each step. Let the user leave the page and come back to the same run. Allow the user to stop, pause for approval, or change the goal. Send progress as typed events, so the UI can render each step as it happens instead of waiting for the final answer.

## 102: What is the main trade-off between a text stream and a structured event stream?

A text stream is easy to build and fits chat, but the client must guess the meaning of each chunk. A structured event stream labels each chunk, such as "tool started" or "plan updated", so the UI can render each one. The cost is a stricter contract between server and client, and more work when you change an event.

## 103: How do you version the event protocol between server and UI?

Add a version field to every event and keep the old fields working for a while. The client ignores event types it does not know, so new server events do not break old pages. Test a page built against the old version with the new server before you release.

## 104: How do you handle a stream that ends without the done event?

The client should treat a stream that ends early as a failure, not as a complete answer. Compare the last event with the expected end marker, and mark the message as incomplete. Log the case with the request ID so you can see how often it happens.

## 105: What happens to a stream behind a CDN or proxy with a timeout?

Many proxies close idle connections after 30 to 60 seconds. A model that pauses longer, such as during a slow tool call, gets cut off. Send a keep-alive comment, such as `: ping`, at a short interval, and check the proxy's timeout settings.

```js
const heartbeat = setInterval(() => res.write(": ping\n\n"), 15000);
res.on("close", () => clearInterval(heartbeat));
```

## 106: How do you handle backpressure in a streamed UI?

If the server produces tokens faster than the browser renders them, the queue grows and memory rises. Read the reader in a loop that waits for each render, or batch chunks before updating state. On the server, respect the write return value and pause when the socket buffer is full.

## 107: How does a streamed answer affect memory on a long page?

Each update creates a new message object, and a long chat keeps all of them in state. Keep the old messages in a virtual list, so only the visible ones are in the DOM. Memoize the message components so a new token re-renders only the last message.

## 108: What is a race condition in a chat UI?

A race happens when two requests finish in a different order than they started. For example, a slow first answer can finish after the user sent a second message, and it overwrites the new state. Track the request ID and ignore responses that do not match the current one.

## 109: How do you handle the user changing the conversation while a stream is running?

Keep the stream bound to the conversation ID it started with. When the user switches threads, stop the old stream, or let it finish in the background and store the result under its own thread. Never write a token from one thread into another thread's view.

## 110: What is the difference between an optimistic update and a server-confirmed update for tool results?

An optimistic update shows the expected result before the server confirms it, such as a checked box. A server-confirmed update waits for the result. For actions that can fail, such as payments or deletes, wait for the server. For low-risk changes, such as a star or a draft save, the optimistic update is fine, with a rollback if the server rejects it.

## 111: How do you design approval flows so users do not click through without reading?

Show the exact action and its effect, such as the recipients or the amount. Put the risky details near the buttons, not in a link. Do not use a default Approve button that is focused on load. Log each decision with the message ID and the user ID.

## 112: What security issues come from rendering model output in the UI?

Model output can contain text that tricks the user, such as a fake login prompt, or HTML that runs scripts if the renderer allows it. Use a markdown renderer that escapes HTML by default, and do not use `dangerouslySetInnerHTML` with model text. Treat links in the answer as untrusted, and show the target URL before the user clicks.

## 113: What is prompt injection in a UI context?

Prompt injection happens when text from a web page or document tells the model to do something the user did not ask for, such as sending data to another site. In a UI, the risk is highest when the model can call tools with side effects. Show the user the tool call and its arguments before any action that leaves the app, and require approval for those actions.

## 114: How do you prevent a generated link or image from leaking data?

A markdown image can load a URL that includes data from the conversation, which sends it to another server. Allow images only from known domains, or proxy them through your own server. Strip query strings from model-generated links when they are not needed.

## 115: How should the UI handle a model that calls a tool with wrong arguments?

Validate the input on the server with a schema, and send a clear error back as the tool output. The UI should show the tool state as failed, with the reason in plain words. Let the model retry, and cap the number of retries so the user is not stuck watching a loop.

## 116: What is a good way to show that an answer is cached?

A cached answer should be marked so users know it may be older than the data. Show the time of the original answer and let the user request a fresh one. Do not make a cached answer look live, because users will trust stale data.

## 117: How do you design for users who turn off streaming, such as on slow networks?

Keep a non-streaming path, where the server returns the full answer in one response. Choose it when the client reports a slow connection or the user sets a preference. The UI should show a clear loading state for this path, and the same message format should work for both paths.

## 118: What are the trade-offs of generating UI on the server with React Server Components?

Server-generated components can read data directly and keep the client bundle small. But AI SDK RSC (`streamUI` and `createStreamableUI`) is marked experimental in the official docs, and the docs recommend AI SDK UI for production. Streaming a component tree has known costs, such as more data sent for each update and remounts when a component finishes. Most new projects use AI SDK UI, which streams data and renders components on the client.

## 119: How would you migrate from AI SDK RSC to AI SDK UI?

Move the model call to a route handler that calls `streamText` and returns a UI message stream. Replace the streamed component tree with tool parts that carry data, and render them in a client component with a switch on the tool name and state. Keep the server-side tool `execute` functions, so the business logic stays the same.

## 120: How do you test generative UI components against many model outputs?

Store a set of real model outputs as fixtures, and render each one in a component test. Include partial outputs, missing fields, extra fields, and wrong types. The goal is to check that no fixture crashes the page and that each renders a readable fallback.

## 121: What is a good way to measure the quality of a generative UI?

Measure how often users complete the action after the component is shown, not only whether it rendered. Track the rate of fallback renders, the rate of tool errors, and the time to a finished action. A card that renders correctly but is never used is a product problem, not a rendering bug.

## 122: How do you handle very large tool outputs in the UI?

Do not send the full output to the browser if the user only needs a summary. Send a summary part for the UI and keep the full data on the server with an ID. The user can open the full result on demand, which keeps the stream small and the page responsive.

## 123: What is a streaming JSON parser and when do you need one?

A streaming JSON parser builds partial objects from chunks, so the UI can show fields as soon as they are complete. Use one when the model returns a structured result that the UI shows field by field, such as a form or a table. For small outputs, waiting for the full JSON is simpler and safer.

## 124: How do you handle a model that streams a field with a wrong type?

Validate each field with a schema when it arrives, not only at the end. Drop fields that fail the check, or show them as unknown, and keep the rest. Log the failure with the model and prompt version, so you can find the regression.

## 125: How do you design a UI for multiple models or providers with different streaming behavior?

Put the provider differences behind one message format on the server. Some providers send reasoning, some send tool calls in a different order, and some do not stream tool input at all. The UI should use the shared format, so a provider change does not need a UI change.

## 126: What is a deterministic fallback for an AI feature?

A deterministic fallback is a simple, non-AI path, such as a search form or a template, that works when the model is down or slow. Show the fallback when the model fails three times in a row, and say what changed. This keeps the core task possible even during an outage.

## 127: How do you explain uncertainty in a generated answer without confusing users?

Say what the answer is based on and what it did not check, in plain words. For example, "Based on the pricing page from last week" is clearer than a percentage. Use one phrase for the uncertainty, not a warning on every line, so the warning keeps its meaning.

## 128: What are the accessibility risks of a streaming region on a page?

A live region that updates every token creates constant noise for screen reader users. Use a polite region that announces the complete answer, and let users turn off auto announcements. Also check that a generated card has headings and labels, because a card made of unlabeled divs is hard to navigate.

## 129: How do you keep a generated form accessible?

Use real `label` elements, group related fields in `fieldset` and `legend`, and show errors next to the field with `aria-describedby`. Do not rely on color alone for errors. Make sure the form can be submitted with the keyboard, and move focus to the first error after a failed submit.

## 130: How do you design the mobile UX for a tool that asks for approval?

On a small screen, the approval card may cover the input. Keep the Approve and Deny buttons in a fixed area at the bottom, with a large tap target. Show the details in a scrollable section above the buttons, so the user can read what they approve.

## 131: How do you handle a conversation that gets too long for the model?

Users do not see the model's limit, so the UI should warn them before a failure. Show a notice when the thread is near the limit, and offer to start a new thread with a summary. The summary should be visible and editable, so the user knows what carries over.

## 132: How do you show the user what context the model used from memory?

Show the memory items used in the answer, with an option to remove each one. Hidden memory makes users feel watched, and wrong memory makes the answer wrong without a clear cause. Keep the list short and linked to the answer.

## 133: What is a good way to show costs or quotas in an AI product?

Show usage as plain numbers for the period, such as "120 of 500 requests this month", and warn before the limit. Avoid showing token counts to end users unless they need them. Give developers and admins a detailed view with cost per feature.

## 134: How do you measure perceived speed in production?

Measure in the browser from the submit event to the first text paint, using `performance.now()` and a `requestAnimationFrame` after the render. Send the timing with the request ID, and compare it with the server's time to first token. The gap shows network and render costs that the server cannot see.

```js
const start = performance.now();

// after the first text is rendered into the DOM
requestAnimationFrame(() => {
  const ttfp = performance.now() - start;
  navigator.sendBeacon("/api/metrics", JSON.stringify({ ttfp }));
});
```

## 135: What is an A/B test for streaming UX and what should you measure?

Compare two UI variants, such as a stop button versus a queued send, with a fixed share of users. Measure the completion rate of the task, the stop rate, the regenerate rate, and the time to the useful part of the answer. A variant with a faster first token but a lower completion rate is not a win.

## 136: How do you debug a stream that looks correct on the server but wrong in the browser?

Capture the raw bytes the browser receives, for example with the network panel or a proxy log, and compare them with the server output. Check for buffering, compression, and line endings. A missing blank line between SSE events is a common cause of a stream that never renders.

## 137: How do you avoid a flicker when a streamed component changes from skeleton to content?

Give the skeleton the same size and layout as the final content. Avoid switching the whole subtree, and keep the same component when the data arrives. Use CSS transitions only for opacity, not for layout, so the page does not shift.

## 138: What is the role of React keys in a streamed message list?

Keys tell React which item is which when the list changes. Use the message ID and the part index, not the array position of messages, which changes when a message is removed. Wrong keys cause lost input state and components that show old content.

## 139: How do you design a UI for a multi-agent system where agents hand off to each other?

Show each agent as a separate step with its name and role, and show the handoff as an event in the list. Let the user see which agent is responsible for the current step. Hide internal messages between agents unless the user asks for the full trace, because they add noise.

## 140: What should the UI show when the model refuses a request?

A refusal should say what the feature cannot do, in plain words, and offer a related task it can do. Do not show raw safety text from the model without context. Log refusals so the team can see whether the policy blocks normal use.

## 141: How do you handle concurrent edits when the model and the user both change a document?

Keep the document version in each tool call, and reject a change when the version does not match. Show the conflict in the UI with the two versions side by side. Let the user choose, and do not merge silently.

## 142: What is the difference between a streamed answer and a streamed document edit?

A streamed answer adds text at the end, so a partial answer is still readable. A streamed document edit changes earlier text, so a partial edit can break the layout or the meaning. Stream edits into a preview layer, then apply the full change when it is valid.

## 143: How do you design a keyboard-only workflow for a generative UI?

Every generated control, such as a card button or a form field, needs a visible focus ring and a logical tab order. New content should not steal focus. Add keyboard shortcuts for the main actions, such as send, stop, and approve, and show them in the UI.

## 144: How do you handle localization in streamed AI output?

The model may answer in another language than the UI. Set the language of the answer in the request, and set the `lang` attribute on the message so screen readers use the right voice. Keep the UI labels, such as Stop and Retry, in the user's language, not from the model.

## 145: What is a common failure of progress bars in AI features?

A progress bar that jumps to 90% and waits is worse than no bar. Model work has no fixed length, so use a step list or an indeterminate indicator, and show real steps from the server when you have them. Never fake the percentage.

## 146: How would you design the UX for a feature where the model can edit user data?

Show a preview of each change, group the changes into one batch, and let the user accept or reject the batch. Record the change in an audit log with the user, the time, and the source prompt. Offer undo for a set time after the change.

## 147: What is a good way to handle a slow tool in the middle of an answer?

Let the model keep the text it already has and show the tool as running in its card. Set a timeout on the server, and send a clear error when it passes. Do not hide the wait behind a blank message, because users cannot tell a stuck request from a slow one.

## 148: How do you reduce cost and latency without hurting the UX?

Start the stream as soon as possible, and use a smaller model for quick steps such as titles or routing. Cache repeated tool results on the server. Show the fast result first, then the slower one, when the user benefits from seeing it early. Measure each change with the same user metrics, so you do not trade a faster answer for a worse one.

## 149: How would you explain a streaming UX design to a product manager who wants a spinner only?

Show the data: the time to first visible text, and how often users stop or leave during a spinner-only wait. Propose a small test that compares the two, and keep the spinner for short results. Frame streaming as a way to cut the perceived wait, not as a visual effect.

## 150: What is the most important principle for AI product UX?

Keep the user in control and make the system's state visible. Show what the AI is doing, what data it used, what it changed, and how to stop or undo it. Users forgive a wrong answer more easily than a feature that acts without warning.
