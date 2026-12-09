# Streaming (SSE) and Handling LLM Rate Limits Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers the Server-Sent Events format, streaming responses from the Anthropic, OpenAI and Gemini Node.js SDKs, proxying streams through Express and Next.js route handlers, and handling rate limits, overload errors and retries. The answers target the current Anthropic and OpenAI APIs as documented in December 2026, and the Gemini SDK examples should be checked against the current `@google/genai` reference before use.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Server-Sent Events (SSE)?](#1-what-is-server-sent-events-sse)
- [2: What does the wire format of an SSE message look like?](#2-what-does-the-wire-format-of-an-sse-message-look-like)
- [3: What does the Content-Type header need to be for an SSE response?](#3-what-does-the-content-type-header-need-to-be-for-an-sse-response)
- [4: What is the purpose of the blank line in an SSE message?](#4-what-is-the-purpose-of-the-blank-line-in-an-sse-message)
- [5: What are the data, event, id and retry fields in SSE?](#5-what-are-the-data-event-id-and-retry-fields-in-sse)
- [6: What are SSE comment lines and why do servers send them?](#6-what-are-sse-comment-lines-and-why-do-servers-send-them)
- [7: Why do LLM APIs stream responses?](#7-why-do-llm-apis-stream-responses)
- [8: What is time to first token and why does streaming improve it?](#8-what-is-time-to-first-token-and-why-does-streaming-improve-it)
- [9: How do you ask OpenAI's Node SDK for a streamed response?](#9-how-do-you-ask-openais-node-sdk-for-a-streamed-response)
- [10: How do you ask Anthropic's Node SDK for a streamed response?](#10-how-do-you-ask-anthropics-node-sdk-for-a-streamed-response)
- [11: What is a text delta?](#11-what-is-a-text-delta)
- [12: How do you collect the full text from a streamed Anthropic response?](#12-how-do-you-collect-the-full-text-from-a-streamed-anthropic-response)
- [13: What is the message_start event in the Anthropic stream?](#13-what-is-the-message_start-event-in-the-anthropic-stream)
- [14: What events does the Anthropic stream send in order?](#14-what-events-does-the-anthropic-stream-send-in-order)
- [15: What is content_block_start and why does it carry an index?](#15-what-is-content_block_start-and-why-does-it-carry-an-index)
- [16: What is message_delta and where is stop_reason found?](#16-what-is-message_delta-and-where-is-stop_reason-found)
- [17: What does message_stop tell the client?](#17-what-does-message_stop-tell-the-client)
- [18: What is the ping event in Anthropic streams?](#18-what-is-the-ping-event-in-anthropic-streams)
- [19: How is an error reported inside an Anthropic stream?](#19-how-is-an-error-reported-inside-an-anthropic-stream)
- [20: How are token usage numbers reported when streaming with Anthropic?](#20-how-are-token-usage-numbers-reported-when-streaming-with-anthropic)
- [21: How are token usage numbers reported when streaming with OpenAI Chat Completions?](#21-how-are-token-usage-numbers-reported-when-streaming-with-openai-chat-completions)
- [22: What is the Responses API event response.output_text.delta?](#22-what-is-the-responses-api-event-responseoutput_textdelta)
- [23: What event signals the end of a Responses API stream?](#23-what-event-signals-the-end-of-a-responses-api-stream)
- [24: How does tool call argument streaming work in Anthropic?](#24-how-does-tool-call-argument-streaming-work-in-anthropic)
- [25: Why can't you JSON.parse partial tool arguments in the middle of a stream?](#25-why-cant-you-jsonparse-partial-tool-arguments-in-the-middle-of-a-stream)
- [26: How do you stream Gemini responses with the @google/genai SDK?](#26-how-do-you-stream-gemini-responses-with-the-googlegenai-sdk)
- [27: What does stop_reason max_tokens mean in a stream?](#27-what-does-stop_reason-max_tokens-mean-in-a-stream)
- [28: What is an async iterator and how does for await work with streams?](#28-what-is-an-async-iterator-and-how-does-for-await-work-with-streams)
- [29: How do you write streamed text to the terminal in Node.js?](#29-how-do-you-write-streamed-text-to-the-terminal-in-nodejs)
- [30: What is response.body in fetch?](#30-what-is-responsebody-in-fetch)
- [31: What is a ReadableStream?](#31-what-is-a-readablestream)
- [32: What is TextDecoder used for when reading a stream?](#32-what-is-textdecoder-used-for-when-reading-a-stream)
- [33: What is EventSource and what does it do for you?](#33-what-is-eventsource-and-what-does-it-do-for-you)
- [34: What are the main limits of EventSource?](#34-what-are-the-main-limits-of-eventsource)
- [35: How does EventSource reconnect?](#35-how-does-eventsource-reconnect)
- [36: What is the Last-Event-ID header?](#36-what-is-the-last-event-id-header)
- [37: How do you set the headers for an SSE response in Express?](#37-how-do-you-set-the-headers-for-an-sse-response-in-express)
- [38: What does res.flushHeaders() do?](#38-what-does-resflushheaders-do)
- [39: How do you stream from a Next.js route handler?](#39-how-do-you-stream-from-a-nextjs-route-handler)
- [40: What is a rate limit in an LLM API?](#40-what-is-a-rate-limit-in-an-llm-api)
- [41: What do RPM, TPM, ITPM and OTPM mean?](#41-what-do-rpm-tpm-itpm-and-otpm-mean)
- [42: What does HTTP 429 mean?](#42-what-does-http-429-mean)
- [43: What does HTTP 529 mean in the Anthropic API?](#43-what-does-http-529-mean-in-the-anthropic-api)
- [44: What is the retry-after header?](#44-what-is-the-retry-after-header)
- [45: What is the difference between a 429 and a 529 for retry strategy?](#45-what-is-the-difference-between-a-429-and-a-529-for-retry-strategy)
- [46: What rate limit headers does Anthropic send?](#46-what-rate-limit-headers-does-anthropic-send)
- [47: What rate limit headers does OpenAI send?](#47-what-rate-limit-headers-does-openai-send)
- [48: What is exponential backoff?](#48-what-is-exponential-backoff)
- [49: Why should retries include jitter?](#49-why-should-retries-include-jitter)
- [50: Why should a retry always respect the retry-after header?](#50-why-should-a-retry-always-respect-the-retry-after-header)

### Moderate Questions (51-100)

- [51: How do you forward an upstream LLM stream to the browser through an Express route?](#51-how-do-you-forward-an-upstream-llm-stream-to-the-browser-through-an-express-route)
- [52: How do you forward an SSE stream through a Next.js route using ReadableStream and TextEncoder?](#52-how-do-you-forward-an-sse-stream-through-a-nextjs-route-using-readablestream-and-textencoder)
- [53: How do you parse an SSE stream in the browser when EventSource cannot send a POST?](#53-how-do-you-parse-an-sse-stream-in-the-browser-when-eventsource-cannot-send-a-post)
- [54: What is the split chunk problem when parsing SSE lines?](#54-what-is-the-split-chunk-problem-when-parsing-sse-lines)
- [55: What is backpressure?](#55-what-is-backpressure)
- [56: How does res.write return a value that matters for streaming?](#56-how-does-reswrite-return-a-value-that-matters-for-streaming)
- [57: How do you wait for the drain event in Node.js?](#57-how-do-you-wait-for-the-drain-event-in-nodejs)
- [58: How does backpressure work with a Web ReadableStream?](#58-how-does-backpressure-work-with-a-web-readablestream)
- [59: How does AbortController work with fetch?](#59-how-does-abortcontroller-work-with-fetch)
- [60: How do you cancel an upstream LLM call when the browser disconnects from an Express route?](#60-how-do-you-cancel-an-upstream-llm-call-when-the-browser-disconnects-from-an-express-route)
- [61: How do you cancel a stream reader on the client?](#61-how-do-you-cancel-a-stream-reader-on-the-client)
- [62: How do you combine a timeout and a manual cancel into one signal?](#62-how-do-you-combine-a-timeout-and-a-manual-cancel-into-one-signal)
- [63: How do you pass a cancel signal to the Anthropic or OpenAI SDK?](#63-how-do-you-pass-a-cancel-signal-to-the-anthropic-or-openai-sdk)
- [64: How do you tell an abort from a real error?](#64-how-do-you-tell-an-abort-from-a-real-error)
- [65: How do you resume an SSE stream after a dropped connection?](#65-how-do-you-resume-an-sse-stream-after-a-dropped-connection)
- [66: How do you add event IDs to an SSE stream?](#66-how-do-you-add-event-ids-to-an-sse-stream)
- [67: Why do reverse proxies and CDNs buffer streamed responses?](#67-why-do-reverse-proxies-and-cdns-buffer-streamed-responses)
- [68: How do you turn off proxy buffering for SSE in Nginx?](#68-how-do-you-turn-off-proxy-buffering-for-sse-in-nginx)
- [69: Why can gzip compression break a stream?](#69-why-can-gzip-compression-break-a-stream)
- [70: Why do long streams fail on serverless and platform timeouts?](#70-why-do-long-streams-fail-on-serverless-and-platform-timeouts)
- [71: How do heartbeat comments help a stream?](#71-how-do-heartbeat-comments-help-a-stream)
- [72: Why do browsers limit the number of SSE connections over HTTP/1.1?](#72-why-do-browsers-limit-the-number-of-sse-connections-over-http11)
- [73: What does the Anthropic SDK do with 429 and 5xx errors by default?](#73-what-does-the-anthropic-sdk-do-with-429-and-5xx-errors-by-default)
- [74: How do you change the SDK retry count?](#74-how-do-you-change-the-sdk-retry-count)
- [75: When should you turn off SDK retries?](#75-when-should-you-turn-off-sdk-retries)
- [76: Why are streaming requests harder to retry than normal requests?](#76-why-are-streaming-requests-harder-to-retry-than-normal-requests)
- [77: How do you retry only before the first token arrives?](#77-how-do-you-retry-only-before-the-first-token-arrives)
- [78: What is a client-side token bucket?](#78-what-is-a-client-side-token-bucket)
- [79: How do you write a simple token bucket in Node.js?](#79-how-do-you-write-a-simple-token-bucket-in-nodejs)
- [80: How do you estimate input tokens before sending a request?](#80-how-do-you-estimate-input-tokens-before-sending-a-request)
- [81: How should you handle output tokens in a token budget?](#81-how-should-you-handle-output-tokens-in-a-token-budget)
- [82: How do you build a request queue with a concurrency limit?](#82-how-do-you-build-a-request-queue-with-a-concurrency-limit)
- [83: How do you make a queue respect a retry-after header?](#83-how-do-you-make-a-queue-respect-a-retry-after-header)
- [84: How do you use multiple API keys to get more throughput?](#84-how-do-you-use-multiple-api-keys-to-get-more-throughput)
- [85: What is a failover chain between providers?](#85-what-is-a-failover-chain-between-providers)
- [86: How do you choose a fallback model on a 529 error?](#86-how-do-you-choose-a-fallback-model-on-a-529-error)
- [87: How do you avoid retry storms?](#87-how-do-you-avoid-retry-storms)
- [88: How can you use rate limit headers to slow down before a 429?](#88-how-can-you-use-rate-limit-headers-to-slow-down-before-a-429)
- [89: What should you track to monitor rate limits and streaming?](#89-what-should-you-track-to-monitor-rate-limits-and-streaming)
- [90: How do you log an error that happens after a stream has started?](#90-how-do-you-log-an-error-that-happens-after-a-stream-has-started)
- [91: How do you send an error event over SSE after the response has started?](#91-how-do-you-send-an-error-event-over-sse-after-the-response-has-started)
- [92: How should a UI handle a stop_reason of max_tokens?](#92-how-should-a-ui-handle-a-stop_reason-of-max_tokens)
- [93: How do you show a tool call that is still streaming in a UI?](#93-how-do-you-show-a-tool-call-that-is-still-streaming-in-a-ui)
- [94: How does prompt caching affect ITPM limits?](#94-how-does-prompt-caching-affect-itpm-limits)
- [95: What is a ramp limit?](#95-what-is-a-ramp-limit)
- [96: How do you test streaming code without calling a real model?](#96-how-do-you-test-streaming-code-without-calling-a-real-model)
- [97: How do you stop generation when the user clicks Stop?](#97-how-do-you-stop-generation-when-the-user-clicks-stop)
- [98: How do you parse streamed tool calls in OpenAI Chat Completions?](#98-how-do-you-parse-streamed-tool-calls-in-openai-chat-completions)
- [99: Why should the browser never hold the provider API key?](#99-why-should-the-browser-never-hold-the-provider-api-key)
- [100: How do you stop a long stream for cost control?](#100-how-do-you-stop-a-long-stream-for-cost-control)

### Advanced Questions (101-150)

- [101: Walk through the buffer points between an LLM provider and a browser.](#101-walk-through-the-buffer-points-between-an-llm-provider-and-a-browser)
- [102: How do you keep memory flat in a streaming proxy?](#102-how-do-you-keep-memory-flat-in-a-streaming-proxy)
- [103: How does stream.pipeline help with a streaming proxy in Node.js?](#103-how-does-streampipeline-help-with-a-streaming-proxy-in-nodejs)
- [104: How do you handle a fast producer and a slow client?](#104-how-do-you-handle-a-fast-producer-and-a-slow-client)
- [105: How do you enforce per-user concurrency across several Node.js instances?](#105-how-do-you-enforce-per-user-concurrency-across-several-nodejs-instances)
- [106: How would you design a distributed rate limiter for an LLM gateway?](#106-how-would-you-design-a-distributed-rate-limiter-for-an-llm-gateway)
- [107: How do you size a token bucket from provider limits?](#107-how-do-you-size-a-token-bucket-from-provider-limits)
- [108: How do you pause a shared queue across many workers when one hits a 429?](#108-how-do-you-pause-a-shared-queue-across-many-workers-when-one-hits-a-429)
- [109: How do RPM and TPM interact in admission control?](#109-how-do-rpm-and-tpm-interact-in-admission-control)
- [110: How do you reconcile estimated and actual tokens?](#110-how-do-you-reconcile-estimated-and-actual-tokens)
- [111: How do cache creation tokens count toward ITPM?](#111-how-do-cache-creation-tokens-count-toward-itpm)
- [112: How do you use Anthropic's remaining-token headers for proactive throttling?](#112-how-do-you-use-anthropics-remaining-token-headers-for-proactive-throttling)
- [113: How do spend-cap 429 errors differ from rate limit 429 errors?](#113-how-do-spend-cap-429-errors-differ-from-rate-limit-429-errors)
- [114: How do ramp limit errors differ from normal rate limit errors?](#114-how-do-ramp-limit-errors-differ-from-normal-rate-limit-errors)
- [115: What guidance does OpenAI give for sudden traffic increases?](#115-what-guidance-does-openai-give-for-sudden-traffic-increases)
- [116: Why don't immediate resends help after a 429 in OpenAI?](#116-why-dont-immediate-resends-help-after-a-429-in-openai)
- [117: Why should you not retry quota or billing errors?](#117-why-should-you-not-retry-quota-or-billing-errors)
- [118: How do you implement full jitter and decorrelated jitter?](#118-how-do-you-implement-full-jitter-and-decorrelated-jitter)
- [119: How do you cap total retry time across all attempts?](#119-how-do-you-cap-total-retry-time-across-all-attempts)
- [120: How do retries and the abort signal work together?](#120-how-do-retries-and-the-abort-signal-work-together)
- [121: What do you do when a stream fails after partial output?](#121-what-do-you-do-when-a-stream-fails-after-partial-output)
- [122: How do you rebuild the final message from stream events?](#122-how-do-you-rebuild-the-final-message-from-stream-events)
- [123: How do you validate tool arguments streamed as JSON?](#123-how-do-you-validate-tool-arguments-streamed-as-json)
- [124: How do you handle parallel tool calls in one stream?](#124-how-do-you-handle-parallel-tool-calls-in-one-stream)
- [125: How should a UI handle thinking deltas?](#125-how-should-a-ui-handle-thinking-deltas)
- [126: How do you prevent streamed model output from injecting HTML?](#126-how-do-you-prevent-streamed-model-output-from-injecting-html)
- [127: How do you store streams so a client can resume on another instance?](#127-how-do-you-store-streams-so-a-client-can-resume-on-another-instance)
- [128: Why do sticky sessions matter for SSE?](#128-why-do-sticky-sessions-matter-for-sse)
- [129: How does HTTP/2 change SSE limits?](#129-how-does-http2-change-sse-limits)
- [130: What is a circuit breaker in a multi-provider setup?](#130-what-is-a-circuit-breaker-in-a-multi-provider-setup)
- [131: Which errors should trigger a retry for each provider?](#131-which-errors-should-trigger-a-retry-for-each-provider)
- [132: How do you detect a 400 that is a spend limit rather than a bad request?](#132-how-do-you-detect-a-400-that-is-a-spend-limit-rather-than-a-bad-request)
- [133: How do you weight rate limits by model cost?](#133-how-do-you-weight-rate-limits-by-model-cost)
- [134: What is a hedged request, and what does it cost?](#134-what-is-a-hedged-request-and-what-does-it-cost)
- [135: How do you add tracing to streaming calls with OpenTelemetry?](#135-how-do-you-add-tracing-to-streaming-calls-with-opentelemetry)
- [136: Scenario: the 429 rate jumped right after a deploy. How do you investigate?](#136-scenario-the-429-rate-jumped-right-after-a-deploy-how-do-you-investigate)
- [137: Scenario: users say text arrives in big bursts. What do you check?](#137-scenario-users-say-text-arrives-in-big-bursts-what-do-you-check)
- [138: Scenario: EventSource stays in the connecting state behind a CDN. What now?](#138-scenario-eventsource-stays-in-the-connecting-state-behind-a-cdn-what-now)
- [139: Scenario: the proxy's memory grows under load. What do you look for?](#139-scenario-the-proxys-memory-grows-under-load-what-do-you-look-for)
- [140: Scenario: the server logs show a full answer, but the client shows only part of it. What could cause that?](#140-scenario-the-server-logs-show-a-full-answer-but-the-client-shows-only-part-of-it-what-could-cause-that)
- [141: Scenario: retries multiply the load and cause an outage. How do you fix it?](#141-scenario-retries-multiply-the-load-and-cause-an-outage-how-do-you-fix-it)
- [142: Scenario: the usage totals are double counted after retries. How do you fix it?](#142-scenario-the-usage-totals-are-double-counted-after-retries-how-do-you-fix-it)
- [143: How would you design a multi-tenant gateway with quotas?](#143-how-would-you-design-a-multi-tenant-gateway-with-quotas)
- [144: How do you choose between SSE, WebSocket and fetch streaming for chat?](#144-how-do-you-choose-between-sse-websocket-and-fetch-streaming-for-chat)
- [145: How do you normalize events across multiple providers?](#145-how-do-you-normalize-events-across-multiple-providers)
- [146: How do you batch bulk work without hitting real-time limits?](#146-how-do-you-batch-bulk-work-without-hitting-real-time-limits)
- [147: What are the trade-offs when a provider keeps returning 429 for a long time?](#147-what-are-the-trade-offs-when-a-provider-keeps-returning-429-for-a-long-time)
- [148: How do you test rate limit handling without a real limit?](#148-how-do-you-test-rate-limit-handling-without-a-real-limit)
- [149: How do you plan capacity for a feature that streams long answers?](#149-how-do-you-plan-capacity-for-a-feature-that-streams-long-answers)
- [150: What is the most important rule for handling streaming and rate limits together?](#150-what-is-the-most-important-rule-for-handling-streaming-and-rate-limits-together)

---

# Easy Questions (1-50)

## 1: What is Server-Sent Events (SSE)?

Server-Sent Events is a browser standard for one-way streaming from server to client over plain HTTP. The server sends a response with the `text/event-stream` content type and keeps the connection open, writing small text messages as they become ready. The browser reads them with the `EventSource` API or with `fetch` and a stream reader. SSE is one-way only, so the client sends its input through a separate request.

## 2: What does the wire format of an SSE message look like?

Each message is a block of `field: value` lines, and a blank line ends the message. A minimal message looks like this:

```text
event: message
data: {"text":"Hello"}

```

Each line is a field name, a colon, and a value. A single space after the colon is removed if present. You can send several `data:` lines in one message, and the client joins them with newline characters.

## 3: What does the Content-Type header need to be for an SSE response?

It must be `text/event-stream`. Browsers and the `EventSource` API check this header and fail the connection if it is missing or wrong. Most servers also send `Cache-Control: no-cache` so that caches and the browser do not store the response.

## 4: What is the purpose of the blank line in an SSE message?

The blank line marks the end of one event. The parser collects the lines until it sees an empty line, then dispatches the event to the client. If you forget the blank line, the client keeps waiting and the message never arrives, even though the bytes were sent.

## 5: What are the data, event, id and retry fields in SSE?

The `data` field holds the payload. The `event` field names the event type, and the browser fires a listener with that name. The default type is `message`. The `id` field sets the last event ID, which the browser sends back as the `Last-Event-ID` header when it reconnects. The `retry` field tells the browser how many milliseconds to wait before reconnecting.

## 6: What are SSE comment lines and why do servers send them?

A line that starts with a colon is a comment and the client ignores it. Servers send comments such as `: ping` as heartbeats. This keeps idle connections alive through proxies and load balancers that close quiet connections after a timeout. The browser does not fire an event for a comment.

## 7: Why do LLM APIs stream responses?

A model generates text one token at a time, and a full answer can take many seconds. Streaming sends each token as soon as it is ready, so the user sees text right away. The total time to finish is about the same, but the wait before the first visible text is much shorter.

## 8: What is time to first token and why does streaming improve it?

Time to first token (TTFT) is the delay between sending a request and receiving the first output token. With a normal request, the client waits for the full answer, so TTFT equals the total time. With streaming, TTFT is only the time for the model to produce the first few tokens, which is often a small fraction of the full time. Teams track TTFT as a key metric for chat products.

## 9: How do you ask OpenAI's Node SDK for a streamed response?

Pass `stream: true` to `chat.completions.create` and iterate the result with `for await`. Each chunk carries a delta with the new text.

```js
import OpenAI from "openai";

const client = new OpenAI();

const stream = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages: [{ role: "user", content: "Say hello in three words." }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

## 10: How do you ask Anthropic's Node SDK for a streamed response?

The simplest way is `client.messages.stream()`, which returns a helper object with `.on("text", ...)` and `.finalMessage()`. You can also call `client.messages.create({ ..., stream: true })` and iterate the raw events yourself.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const stream = client.messages
  .stream({
    model: "claude-haiku-5-5",
    max_tokens: 256,
    messages: [{ role: "user", content: "Say hello in three words." }],
  })
  .on("text", (text) => process.stdout.write(text));

const finalMessage = await stream.finalMessage();
console.log("\nstop reason:", finalMessage.stop_reason);
```

## 11: What is a text delta?

A delta is a small piece of a message that is added to what the client already has. A text delta carries a string that you append to the output. In the Anthropic stream, a `content_block_delta` event has a `delta` object whose `type` is `text_delta` and whose `text` field holds the new characters. The client must join the deltas in order to build the full text.

## 12: How do you collect the full text from a streamed Anthropic response?

You can append each text delta to a string, or you can call `finalMessage()` on the stream helper and read the content blocks from the result. The helper approach is safer because it also gives you the final usage and stop reason.

```js
let fullText = "";
for await (const event of stream) {
  if (
    event.type === "content_block_delta" &&
    event.delta.type === "text_delta"
  ) {
    fullText += event.delta.text;
  }
}
```

## 13: What is the message_start event in the Anthropic stream?

It is the first event in the stream. Its `message` field holds the message ID, the model name, the role, and an empty `content` array. It also has an initial `usage` object with input token counts. The content arrives later in the block events.

## 14: What events does the Anthropic stream send in order?

A normal text reply sends `message_start`, then for each content block a `content_block_start`, one or more `content_block_delta` events, and a `content_block_stop`. After the blocks it sends `message_delta`, which has the stop reason and the cumulative output usage, and then `message_stop`. The API can also send `ping` events and `error` events during the stream.

## 15: What is content_block_start and why does it carry an index?

It opens a content block such as a text block, a thinking block, or a tool use block. The `index` field gives the block's position in the message. Deltas refer to that index, so when a reply has several blocks, for example text followed by a tool call, you use the index to know which block each delta belongs to.

## 16: What is message_delta and where is stop_reason found?

The `message_delta` event carries the top-level changes to the final message. Its `delta.stop_reason` field tells you why generation stopped. Common values are `end_turn`, `max_tokens`, `stop_sequence`, and `tool_use`. The event also carries output token usage, and that value is cumulative, so you replace the old number rather than add to it.

## 17: What does message_stop tell the client?

It marks the end of the message. After this event no more content arrives for that message. Clients usually close their UI loading state here and save the final text. The HTTP connection then closes.

## 18: What is the ping event in Anthropic streams?

A `ping` event is a keep-alive that the server sends during long gaps, so that proxies and clients do not treat the connection as idle. Your event handler should ignore it. It has no content and does not change the message.

## 19: How is an error reported inside an Anthropic stream?

Once the response has started with status 200, the server cannot change the HTTP status code. An error that happens later is sent as an `error` event in the stream, with an error type and message. The client must check for this event type, because the HTTP response itself looks successful. The SDK helpers turn these events into thrown errors.

## 20: How are token usage numbers reported when streaming with Anthropic?

Input token counts come in the `message_start` event, and the output count is updated in `message_delta`. The output count there is cumulative, so the last `message_delta` holds the total. If you bill or log usage, read it after the stream ends, not from the first event.

## 21: How are token usage numbers reported when streaming with OpenAI Chat Completions?

By default, streamed chunks do not include usage. If you set `stream_options: { include_usage: true }`, the API sends one extra final chunk that has a `usage` object and an empty `choices` array. Your loop must not assume every chunk has a choice, or it will crash on that last chunk.

```js
const stream = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages,
  stream: true,
  stream_options: { include_usage: true },
});

let usage;
for await (const chunk of stream) {
  const text = chunk.choices[0]?.delta?.content ?? "";
  if (text) process.stdout.write(text);
  if (chunk.usage) usage = chunk.usage;
}
```

## 22: What is the Responses API event response.output_text.delta?

It is the event that carries a fragment of the text output in the OpenAI Responses API. When you stream with `stream: true`, you receive a sequence of these events, each with a `delta` string. You append the deltas in order. Other events such as `response.created` and `response.completed` mark the start and end of the response.

## 23: What event signals the end of a Responses API stream?

The `response.completed` event is sent once at the end, and it includes the final response object. That object has the complete output and the usage data. If the request fails, the stream sends an `error` event instead.

## 24: How does tool call argument streaming work in Anthropic?

When the model calls a tool, the tool use block starts with `content_block_start`, and it has the tool name and ID, but an empty `input`. The arguments then arrive as `input_json_delta` events, where each event has a `partial_json` string. You concatenate those strings for that block index, and when `content_block_stop` arrives, the string is complete JSON that you can parse.

## 25: Why can't you JSON.parse partial tool arguments in the middle of a stream?

The partial strings are fragments of JSON, so they are usually not valid JSON until the last fragment arrives. For example, `{"location": "Par` fails to parse. You should keep the text in a buffer and parse it only after the block stops. If you want to show progress while it streams, use a tolerant partial JSON parser, and treat its result as a preview, not as a final value.

## 26: How do you stream Gemini responses with the @google/genai SDK?

The `@google/genai` package exposes `ai.models.generateContentStream()`, which returns an async iterable of chunks. Each chunk has a `text` getter with the new text. Check the SDK reference for the current field names on the final chunk, because the usage metadata shape has changed between SDK versions.

```js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

const stream = await ai.models.generateContentStream({
  model: "gemini-2.5-flash",
  contents: "Say hello in three words.",
});

for await (const chunk of stream) {
  process.stdout.write(chunk.text ?? "");
}
```

## 27: What does stop_reason max_tokens mean in a stream?

It means the model stopped because it reached the `max_tokens` limit you set, not because it finished its answer. The text is cut off mid-sentence. A UI should show a notice or offer a continue action. Treat this as a normal outcome, not as an error, but log it so you can tune the limit.

## 28: What is an async iterator and how does for await work with streams?

An async iterator is an object with a `next()` method that returns a promise for the next value. The `for await...of` loop calls `next()` for you and waits for each value. Streaming SDKs use this pattern, so each chunk is handled as it arrives, and the loop ends when the stream closes.

## 29: How do you write streamed text to the terminal in Node.js?

Use `process.stdout.write()` instead of `console.log()`. The `console.log()` call adds a newline after every chunk, which breaks the text into many lines. `process.stdout.write()` writes the raw string, so the deltas join naturally.

## 30: What is response.body in fetch?

For a `fetch` response, `response.body` is a `ReadableStream` of bytes. You can read it in chunks instead of waiting for `response.text()` or `response.json()`. This is how browser code consumes an SSE stream from your own server when `EventSource` is not a fit.

## 31: What is a ReadableStream?

A `ReadableStream` is a Web Streams API object that produces data in chunks on demand. You read it with `getReader()` and call `read()`, which returns a promise for `{ value, done }`. Node.js also has this class in `node:stream/web`, and the same API is used by Next.js route handlers.

## 32: What is TextDecoder used for when reading a stream?

Network chunks are raw bytes, and a multi-byte UTF-8 character can be split across two chunks. A `TextDecoder` with `{ stream: true }` holds the incomplete bytes until the rest arrives. Without it, you can produce broken characters in the output.

```js
const decoder = new TextDecoder();
const reader = response.body.getReader();

let text = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  text += decoder.decode(value, { stream: true });
}
text += decoder.decode();
```

## 33: What is EventSource and what does it do for you?

`EventSource` is a browser API that opens an SSE connection, parses the messages, and calls your listeners for each event. It also reconnects automatically if the connection drops. You create it with `new EventSource(url)` and listen with `onmessage` or `addEventListener(name, handler)`.

## 34: What are the main limits of EventSource?

It only sends GET requests, so you cannot send a JSON body or a chat prompt in it. You cannot set custom request headers such as `Authorization`, so auth usually relies on cookies or a token in the URL. It only supports text data, and it does not expose the HTTP status of errors in a useful way. For LLM chat, most teams use `fetch` with a stream reader instead.

## 35: How does EventSource reconnect?

When the connection closes or fails, the browser waits a delay set by the server's `retry` field, or a default delay, and then opens a new GET request. It sends the last event ID it saw in the `Last-Event-ID` header. Your server can use that header to resend missed events. If the server answers with a status other than 200, or with the wrong content type, the browser fails the connection and does not retry.

## 36: What is the Last-Event-ID header?

It is the header a browser sends on reconnect, with the value of the most recent `id` field it received. The server reads it and resumes after that event. This only works if the server gave each event an ID and keeps enough history to replay the missed events.

## 37: How do you set the headers for an SSE response in Express?

Set the content type, disable caching, and keep the connection open before you write any data. Then flush the headers so the client sees the stream start right away.

```js
import express from "express";

const app = express();

app.get("/events", (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache, no-transform");
  res.setHeader("Connection", "keep-alive");
  res.flushHeaders();

  res.write(`data: ${JSON.stringify({ status: "started" })}\n\n`);
});
```

## 38: What does res.flushHeaders() do?

It sends the status line and headers to the client immediately, without waiting for a body. Without it, Node.js may hold the headers until the first body write, and the browser shows no response until then. For SSE, calling it right after setting the headers is a good habit.

## 39: How do you stream from a Next.js route handler?

Export a `POST` or `GET` function from `app/api/.../route.js` that returns a `Response` with a `ReadableStream` as its body. Set the content type to `text/event-stream` in the response headers. The stream is pushed to the browser as the controller enqueues data.

```js
export async function POST(request) {
  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    async start(controller) {
      controller.enqueue(
        encoder.encode(`data: ${JSON.stringify({ text: "Hi" })}\n\n`),
      );
      controller.close();
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache, no-transform",
    },
  });
}
```

## 40: What is a rate limit in an LLM API?

A rate limit is a cap on how much you can send in a time window. The provider counts requests and tokens for your organization or project, and rejects calls that go over the cap. Rate limits protect shared capacity and keep one customer from using all of it. They apply on top of spend limits, which cap your total monthly cost.

## 41: What do RPM, TPM, ITPM and OTPM mean?

RPM is requests per minute. TPM is tokens per minute, which is often split into input and output. Anthropic lists three separate limits per model class: requests per minute (RPM), input tokens per minute (ITPM), and output tokens per minute (OTPM). You can hit any one of them first, so you must check all the limits that apply to your account.

## 42: What does HTTP 429 mean?

429 Too Many Requests means you have exceeded a rate limit or quota. The response body has an error type, such as `rate_limit_error` in Anthropic. The request was not processed, so a retry is safe, but only after waiting. Sending another request right away usually fails again.

## 43: What does HTTP 529 mean in the Anthropic API?

529 means the API is temporarily overloaded. The error type is `overloaded_error`. It happens when traffic is high across all users, not because of your own limits. The right response is to back off and retry, or to fall back to another model or provider. It is different from a 429, which is about your own quota.

## 44: What is the retry-after header?

It is a response header that tells you how many seconds to wait before retrying. Anthropic sends it on 429 responses when a rate limit applies. You should wait at least that long. Some 429 responses have no `retry-after` header, such as a spend cap error, so your code must handle that case too.

## 45: What is the difference between a 429 and a 529 for retry strategy?

A 429 means your own rate limit or quota is exceeded, so the fix is to slow down, queue work, or raise your limits. The `retry-after` header is the best guide for the wait. A 529 means the provider is busy, so the fix is to back off with jitter and possibly switch to a fallback. Retrying a 529 too fast adds load to a system that is already struggling.

## 46: What rate limit headers does Anthropic send?

Each response can include `anthropic-ratelimit-requests-limit`, `anthropic-ratelimit-requests-remaining` and `anthropic-ratelimit-requests-reset`. It also has `anthropic-ratelimit-input-tokens-*`, `anthropic-ratelimit-output-tokens-*` and `anthropic-ratelimit-tokens-*` headers, each with a limit, a remaining count, and a reset time in RFC 3339 format. The token remaining values are rounded to the nearest thousand.

## 47: What rate limit headers does OpenAI send?

OpenAI sends `x-ratelimit-limit-requests`, `x-ratelimit-remaining-requests` and `x-ratelimit-reset-requests`. It sends the same three for tokens with `tokens` in the name. These show your limit, what is left, and when the window resets. Read them from the response even on success so you can slow down before you reach a 429.

## 48: What is exponential backoff?

Exponential backoff waits longer after each failed attempt. The delay is usually the base delay times two to the power of the attempt number, capped at a maximum. For example, with a base of 500 ms you wait 500 ms, 1 s, 2 s, 4 s, and so on. It gives an overloaded service room to recover instead of hammering it.

## 49: Why should retries include jitter?

Without jitter, many clients that failed at the same time all retry at the same moment, and they hit the limit together again. Jitter adds a random part to each wait, so the retries spread out over time. A common choice is full jitter, where the wait is a random value between zero and the computed backoff.

## 50: Why should a retry always respect the retry-after header?

The server knows when your quota will reset, and your own backoff guess does not. If you retry earlier, you waste a request, and you may count against the limit again. The best approach is to wait the larger of the `retry-after` value and your own backoff delay, then add a small jitter on top.

# Moderate Questions (51-100)

## 51: How do you forward an upstream LLM stream to the browser through an Express route?

Iterate the upstream stream with `for await`, and write each piece to the response as an SSE `data:` message. End the response when the upstream finishes. Catch errors so you can send an error event before closing.

```js
app.post("/api/chat", async (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache, no-transform");
  res.flushHeaders();

  try {
    const stream = client.messages.stream({
      model: "claude-haiku-5-5",
      max_tokens: 512,
      messages: [{ role: "user", content: req.body.prompt }],
    });

    stream.on("text", (text) => {
      res.write(`data: ${JSON.stringify({ text })}\n\n`);
    });

    await stream.finalMessage();
    res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
  } catch (err) {
    res.write(
      `event: error\ndata: ${JSON.stringify({ message: "Stream failed" })}\n\n`,
    );
  } finally {
    res.end();
  }
});
```

## 52: How do you forward an SSE stream through a Next.js route using ReadableStream and TextEncoder?

Create a `ReadableStream` whose `start` or `pull` function reads from the upstream source and calls `controller.enqueue()` with encoded bytes. `TextEncoder` turns each SSE string into a `Uint8Array`. Return the stream in a `Response` with the event stream headers.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

export async function POST(request) {
  const { prompt } = await request.json();
  const encoder = new TextEncoder();
  const upstream = client.messages.stream({
    model: "claude-haiku-5-5",
    max_tokens: 512,
    messages: [{ role: "user", content: prompt }],
  });

  const body = new ReadableStream({
    async start(controller) {
      try {
        for await (const event of upstream) {
          if (
            event.type === "content_block_delta" &&
            event.delta.type === "text_delta"
          ) {
            const line = `data: ${JSON.stringify({ text: event.delta.text })}\n\n`;
            controller.enqueue(encoder.encode(line));
          }
        }
      } catch (err) {
        controller.enqueue(
          encoder.encode(`event: error\ndata: {"message":"failed"}\n\n`),
        );
      } finally {
        controller.close();
      }
    },
    cancel() {
      upstream.abort();
    },
  });

  return new Response(body, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache, no-transform",
    },
  });
}
```

## 53: How do you parse an SSE stream in the browser when EventSource cannot send a POST?

Use `fetch` with a `POST` body, then read `response.body` with a reader. Decode the bytes with `TextDecoder`, split the text on blank lines, and parse each `data:` line. This gives you full control over the method, headers, and body, which `EventSource` does not allow.

```js
async function streamChat(prompt, onText) {
  const response = await fetch("/api/chat", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ prompt }),
  });

  if (!response.ok) throw new Error(`HTTP ${response.status}`);

  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  let buffer = "";

  while (true) {
    const { value, done } = await reader.read();
    if (done) break;
    buffer += decoder.decode(value, { stream: true });

    let end;
    while ((end = buffer.indexOf("\n\n")) !== -1) {
      const message = buffer.slice(0, end);
      buffer = buffer.slice(end + 2);
      const dataLine = message
        .split("\n")
        .find((line) => line.startsWith("data: "));
      if (dataLine) onText(JSON.parse(dataLine.slice(6)));
    }
  }
}
```

## 54: What is the split chunk problem when parsing SSE lines?

A network read can end in the middle of a message. One chunk may hold half of a `data:` line, and the rest arrives in the next chunk. If you parse each chunk on its own, you get invalid JSON or lose text. The fix is to keep a buffer, append every decoded chunk to it, and only process complete messages that end with a blank line.

## 55: What is backpressure?

Backpressure is the signal that lets a slow consumer tell a fast producer to slow down. Without it, data piles up in memory between them. In Node.js the signal is the return value of `write()` and the `drain` event. In Web Streams it is the `pull` model and the queuing strategy.

## 56: How does res.write return a value that matters for streaming?

`res.write()` returns `false` when the internal buffer is full and the socket cannot take more data right now. It returns `true` when the data was accepted. If you keep writing after a `false`, Node keeps the extra data in memory. Pausing the producer until `drain` is the correct response.

## 57: How do you wait for the drain event in Node.js?

When `write()` returns `false`, wait for the `drain` event before writing more. You can wrap that in a promise and await it inside your loop.

```js
function waitForDrain(res) {
  return new Promise((resolve) => res.once("drain", resolve));
}

for await (const text of upstreamTextChunks) {
  const ok = res.write(`data: ${JSON.stringify({ text })}\n\n`);
  if (!ok) await waitForDrain(res);
}
```

## 58: How does backpressure work with a Web ReadableStream?

A `ReadableStream` calls your `pull()` function only when the queue of unread chunks is below its high water mark. The consumer's `read()` calls drain the queue, which triggers the next `pull()`. If the consumer is slow, the queue fills and the source stops being pulled. You set the limit with a queuing strategy, such as `new CountQueuingStrategy({ highWaterMark: 16 })`.

## 59: How does AbortController work with fetch?

Create an `AbortController`, pass its `signal` in the `fetch` options, and call `controller.abort()` to cancel the request. The pending `fetch` or the active `reader.read()` rejects with an `AbortError`. This stops the network transfer, so the server sees the connection close.

```js
const controller = new AbortController();
const response = await fetch("/api/chat", {
  method: "POST",
  body: JSON.stringify({ prompt }),
  headers: { "Content-Type": "application/json" },
  signal: controller.signal,
});

stopButton.onclick = () => controller.abort();
```

## 60: How do you cancel an upstream LLM call when the browser disconnects from an Express route?

Listen for the `close` event on the request, or on the response when it closes before it ends. Inside that handler, call `abort()` on an `AbortController` and pass its signal to the SDK call. Without this, the model keeps generating and billing tokens for a response nobody reads.

```js
app.post("/api/chat", async (req, res) => {
  const controller = new AbortController();
  res.on("close", () => {
    if (!res.writableEnded) controller.abort();
  });

  const stream = client.messages.stream(
    {
      model: "claude-haiku-5-5",
      max_tokens: 512,
      messages: [{ role: "user", content: req.body.prompt }],
    },
    { signal: controller.signal },
  );
  // write deltas as before
});
```

## 61: How do you cancel a stream reader on the client?

Call `reader.cancel()` to stop reading and release the connection. Unlike `reader.releaseLock()`, which only frees the reader, `cancel()` tells the source to stop. Use it when the user closes the panel or starts a new prompt.

## 62: How do you combine a timeout and a manual cancel into one signal?

`AbortSignal.timeout(ms)` creates a signal that aborts after the given time. `AbortSignal.any([a, b])` returns a signal that aborts when either input aborts. This is available in current Node.js and browsers, so you can use one signal for the user's stop button and a deadline.

```js
const userCancel = new AbortController();
const signal = AbortSignal.any([
  userCancel.signal,
  AbortSignal.timeout(60_000),
]);
```

## 63: How do you pass a cancel signal to the Anthropic or OpenAI SDK?

Both SDKs accept a second argument with request options, and one of them is `signal`. Pass the `AbortSignal` there, not inside the request body. The SDK then rejects the call with an abort error when the signal fires.

## 64: How do you tell an abort from a real error?

An abort rejects with an error whose `name` is `AbortError`, or the SDK may wrap it in its own abort error class. Check the signal state before you log the error. Treat a user-initiated abort as a normal outcome. Log a real failure with the request ID so it can be traced.

```js
} catch (err) {
  if (signal.aborted) return;
  console.error("LLM call failed", err);
}
```

## 65: How do you resume an SSE stream after a dropped connection?

Give each event an `id`, and store the recent events on the server, for example in a short Redis list or stream. When the client reconnects, read the `Last-Event-ID` header and replay every event after that ID, then continue with live events. For fetch-based clients, send the last ID in a custom header, because `EventSource` does this automatically.

## 66: How do you add event IDs to an SSE stream?

Send an `id:` line before the `data:` line in each message. Use a counter or the upstream's own message ID plus an index. The client stores the value and sends it back on reconnect.

```js
let seq = 0;
function sendEvent(res, text) {
  seq += 1;
  res.write(`id: ${seq}\ndata: ${JSON.stringify({ text })}\n\n`);
}
```

## 67: Why do reverse proxies and CDNs buffer streamed responses?

Proxies are built to collect a response and send it in larger blocks, which is good for normal pages. For SSE, that buffering hides every event until a big block fills up or the stream ends, so the user sees nothing for a long time. Nginx, for example, buffers proxied responses by default. You must turn buffering off for the streaming path.

## 68: How do you turn off proxy buffering for SSE in Nginx?

Set `proxy_buffering off;` in the location block that serves the stream. You can also send the response header `X-Accel-Buffering: no` from the app, which Nginx reads per response. Also raise `proxy_read_timeout`, because the default idle timeout can close a quiet stream.

```nginx
location /api/chat {
    proxy_pass http://app:3000;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_read_timeout 300s;
}
```

## 69: Why can gzip compression break a stream?

Compression middleware waits to fill a block before it writes compressed bytes. That delays every small SSE message. Many Express setups use `compression()`, which can hold data back. Skip compression for `text/event-stream` responses, or flush the compressor after each write.

## 70: Why do long streams fail on serverless and platform timeouts?

Serverless platforms cap how long one invocation may run, and they may also cap how long a response may stay open. A long model answer can exceed that cap and get cut off, which looks like a truncated stream. Check the platform's streaming support and its maximum duration before you choose it for chat.

## 71: How do heartbeat comments help a stream?

A heartbeat is a comment line like `: keep-alive` sent every 15 to 30 seconds while no real data is ready. Idle connections often get closed by load balancers and proxies after a timeout. The heartbeat keeps the path active, and the browser ignores it.

```js
const heartbeat = setInterval(() => res.write(": keep-alive\n\n"), 20_000);
res.on("close", () => clearInterval(heartbeat));
```

## 72: Why do browsers limit the number of SSE connections over HTTP/1.1?

Browsers allow only a small number of connections to one origin over HTTP/1.1, often six. Each open SSE stream uses one of them. If a user has several tabs or several streams open, the rest can stall. HTTP/2 multiplexes many streams over one connection, which removes most of this limit.

## 73: What does the Anthropic SDK do with 429 and 5xx errors by default?

Both the Anthropic and OpenAI Node SDKs retry some failures automatically. They retry connection errors, timeouts, and the statuses 408, 409, 429, and 500 and above. They honor the `retry-after` header when present, and otherwise use exponential backoff. The default is a small number of retries, so you still need your own handling for the errors that remain.

## 74: How do you change the SDK retry count?

Set `maxRetries` when you create the client, or pass it per request in the options object. A value of `0` turns automatic retries off. Use the client-level setting for a default and a per-request override for special calls.

```js
const client = new Anthropic({ maxRetries: 4, timeout: 60_000 });

const message = await client.messages.create(
  { model: "claude-haiku-5-5", max_tokens: 200, messages },
  { maxRetries: 0 },
);
```

## 75: When should you turn off SDK retries?

Turn them off when your own queue or scheduler already decides when to retry. Two retry layers stack up: each SDK retry can multiply the calls your queue thinks it made. Also turn them off for non-idempotent work where you want to log every attempt yourself.

## 76: Why are streaming requests harder to retry than normal requests?

A retry before the first token is simple, because the client has shown nothing yet. After text has reached the user, a retry starts a new generation, so the text may change or repeat. You also pay for the tokens already generated. Most systems retry only before the first event and surface an error after that.

## 77: How do you retry only before the first token arrives?

Track a flag that is set when the first delta is forwarded. If the error happens before the flag is set, retry with backoff. If it happens after, send an error event and let the user press regenerate.

```js
let started = false;
for (let attempt = 0; attempt < 3; attempt++) {
  try {
    for await (const event of client.messages.stream(params)) {
      started = true;
      forward(event);
    }
    break;
  } catch (err) {
    if (started || !isRetryable(err) || attempt === 2) throw err;
    await sleep(backoffMs(attempt));
  }
}
```

## 78: What is a client-side token bucket?

A token bucket holds up to a fixed number of tokens, and it refills at a steady rate. Each request takes some tokens from the bucket. If the bucket is empty, the request waits. It allows short bursts up to the bucket size while keeping the long-run rate at the refill rate. Providers also use this model, which is why it matches their limits well.

## 79: How do you write a simple token bucket in Node.js?

Store the current count and the last refill time. On each request, add the tokens earned since the last refill, cap at the capacity, and then take what you need or wait.

```js
class TokenBucket {
  constructor({ capacity, refillPerSecond }) {
    this.capacity = capacity;
    this.refillPerSecond = refillPerSecond;
    this.tokens = capacity;
    this.last = Date.now();
  }

  refill() {
    const now = Date.now();
    const elapsed = (now - this.last) / 1000;
    this.tokens = Math.min(
      this.capacity,
      this.tokens + elapsed * this.refillPerSecond,
    );
    this.last = now;
  }

  async take(amount) {
    for (;;) {
      this.refill();
      if (this.tokens >= amount) {
        this.tokens -= amount;
        return;
      }
      const waitMs = ((amount - this.tokens) / this.refillPerSecond) * 1000;
      await new Promise((r) => setTimeout(r, waitMs));
    }
  }
}

const inputBudget = new TokenBucket({
  capacity: 200_000,
  refillPerSecond: 2_000_000 / 60,
});
await inputBudget.take(estimatedInputTokens);
```

## 80: How do you estimate input tokens before sending a request?

You can call the token counting endpoint, which Anthropic exposes as `client.messages.countTokens()`, for an exact count. For a rough local estimate, divide the character count by about four for English text. Use the estimate to reserve budget in your client-side bucket, then reconcile with the real usage after the response.

## 81: How should you handle output tokens in a token budget?

Output tokens are counted as they are generated, so the rate limit uses the real output count. Anthropic says `max_tokens` does not count toward OTPM. That still matters for your own budget, because you cannot know the output size in advance. Reserve a planning estimate, then correct it with the actual `output_tokens` value after the stream ends.

## 82: How do you build a request queue with a concurrency limit?

Keep a queue of pending jobs and a counter of running ones. Start a job only when the counter is below the limit, and start the next job when one finishes. This caps simultaneous calls. Combine it with the token bucket so that the queue respects both concurrency and tokens per minute.

```js
class Queue {
  constructor(limit) {
    this.limit = limit;
    this.running = 0;
    this.waiting = [];
  }

  run(task) {
    return new Promise((resolve, reject) => {
      this.waiting.push({ task, resolve, reject });
      this.next();
    });
  }

  next() {
    if (this.running >= this.limit || this.waiting.length === 0) return;
    const { task, resolve, reject } = this.waiting.shift();
    this.running += 1;
    task()
      .then(resolve, reject)
      .finally(() => {
        this.running -= 1;
        this.next();
      });
  }
}
```

## 83: How do you make a queue respect a retry-after header?

When a 429 arrives with `retry-after`, set a shared `pausedUntil` time for the whole queue, not just the failed job. Every worker checks that time before it starts a call. This stops the rest of the queue from sending calls that will also fail.

## 84: How do you use multiple API keys to get more throughput?

Rotating keys only helps when each key has its own limits. In Anthropic, rate limits are set per organization and workspace, so keys in the same workspace share one pool. In OpenAI and Gemini, limits are per project, so keys from the same project share one pool too. Pool keys only across separate organizations or projects, and check the provider's terms first.

## 85: What is a failover chain between providers?

A failover chain tries a primary model, then a second provider or model when the first returns a retryable error or times out. Each provider has its own limits and its own outages, so a second provider helps during an overload. You must normalize the request and the streamed events, because the event shapes differ between providers.

## 86: How do you choose a fallback model on a 529 error?

Pick a model from the same family or a smaller tier that you have tested for the same task. Switch only after a short retry budget is used up, and keep the switch visible in logs. Falling back to a much weaker model can change the answers, so decide that trade-off in advance.

## 87: How do you avoid retry storms?

A retry storm happens when many clients retry at once and multiply the load on an already failing service. Use exponential backoff with jitter, a small maximum retry count, and a shared retry budget. Stop retrying when the error rate is high, so the system can recover.

## 88: How can you use rate limit headers to slow down before a 429?

Read the `remaining` value from each response. When it drops below a threshold, such as 20 percent of the limit, lower the queue's concurrency or pause new calls until the `reset` time. This keeps you under the limit and avoids the cost of a failed request.

## 89: What should you track to monitor rate limits and streaming?

Track the count of 429 and 529 responses per model and per key, the `retry-after` values, the queue wait time, and the time to first token. For streams, also track total duration, output tokens per second, and the rate of aborted streams. Alert when the 429 rate or the queue wait rises.

## 90: How do you log an error that happens after a stream has started?

The HTTP status is already 200, so the log entry must describe the stream failure, not a status code. Log the event type, the error message, the request ID, the number of deltas sent, and the elapsed time. Also send a final `error` event to the client so the UI can show a message.

## 91: How do you send an error event over SSE after the response has started?

Write an `event: error` message with a JSON payload, then end the response. The client listens for that event name and shows a message instead of waiting. Keep the payload free of secrets and internal stack traces.

```js
res.write(
  `event: error\ndata: ${JSON.stringify({ message: "Generation interrupted" })}\n\n`,
);
res.end();
```

## 92: How should a UI handle a stop_reason of max_tokens?

The answer is cut off, so show a short notice such as "Reply stopped at the length limit" and offer a continue button. Do not treat it as an error. If it happens often, raise the `max_tokens` value or ask the model to be more concise.

## 93: How do you show a tool call that is still streaming in a UI?

Show the tool name as soon as `content_block_start` arrives, with a loading state. Keep the partial argument text in a buffer and show it as a preview if you like. Replace the preview with the parsed arguments when `content_block_stop` arrives, and then run the tool.

## 94: How does prompt caching affect ITPM limits?

Anthropic's default ITPM limits count only uncached input tokens and tokens written to the cache. Tokens read from the cache do not count toward ITPM. A large, stable prefix such as a system prompt or tool list can therefore raise your effective throughput a lot, as long as you mark it for caching and keep it identical between calls.

## 95: What is a ramp limit?

A ramp limit caps how fast your token use on a model can grow. A sharp jump in traffic can cause 429 errors even when you are under your ITPM and OTPM limits. Anthropic's error for this case has the `ramp_limit_exceeded` error code. The fix is to raise traffic in small steps over time and start bulk jobs at a low rate.

## 96: How do you test streaming code without calling a real model?

Write a fake upstream that yields a fixed list of events with small delays, and inject it in place of the SDK client. Test the parser with messages split across chunks, the abort path, and an error in the middle of the stream. Keep a few end-to-end tests with a real key that run less often.

## 97: How do you stop generation when the user clicks Stop?

On the client, call `controller.abort()` for the fetch request, so the connection closes. On the server, the close event aborts the upstream SDK call. Show the partial text as final, and mark it as stopped in the UI. Stopping early saves output tokens and cost.

## 98: How do you parse streamed tool calls in OpenAI Chat Completions?

Each chunk can have `choices[0].delta.tool_calls`, an array of partial call objects with an `index` field. The `function.arguments` value in each piece is a fragment of JSON text. Group the fragments by `index`, join them in order, and parse the joined string after the stream ends.

## 99: Why should the browser never hold the provider API key?

Anyone who can open the page can read a key that is sent to the browser, so they can run up your bill or reach the provider's rate limit. Put the call behind your own server route, add authentication, and keep the key in server-side environment variables.

## 100: How do you stop a long stream for cost control?

Set a server-side `max_tokens` limit, a total timeout with `AbortSignal.timeout()`, and abort when the client disconnects. Also track the output tokens per user. These three guards make sure one request cannot run for a long time or produce an unbounded amount of output.

# Advanced Questions (101-150)

## 101: Walk through the buffer points between an LLM provider and a browser.

A token travels from the model to the provider's edge, then to your backend SDK, then to your route handler, then through your proxy or CDN, and finally to the browser's parser. Each hop can hold data: the SDK parser, your write buffer, compression middleware, a reverse proxy, a CDN, and the browser's stream reader. A stall at any hop looks like a slow model, so you test each hop by timing the first bytes at every point.

## 102: How do you keep memory flat in a streaming proxy?

Forward each delta as it arrives instead of collecting the full text in an array or a string. Only keep what you need for logs and billing, such as counts and the final usage values. Respect backpressure so the buffer between the upstream and the socket stays small.

## 103: How does stream.pipeline help with a streaming proxy in Node.js?

`stream.pipeline` connects streams and handles errors and cleanup together. If any stage fails, it destroys the others and calls your callback once, so sockets and upstream calls are not left open. In recent Node.js versions, `stream/promises` offers a promise form that you can await. You can pass an async generator as one of the stages.

```js
import { pipeline } from "node:stream/promises";
import { Readable } from "node:stream";

async function* toSse(upstream) {
  for await (const text of upstream) {
    yield `data: ${JSON.stringify({ text })}\n\n`;
  }
}

await pipeline(Readable.from(toSse(upstream)), res);
```

## 104: How do you handle a fast producer and a slow client?

Let the write side set the pace. Check the return value of `res.write()` and await `drain` before pulling the next chunk from the upstream iterator. Because `for await` only asks for the next value after the loop body finishes, an awaited drain naturally slows the upstream read. The provider may then buffer on its side, which is acceptable.

## 105: How do you enforce per-user concurrency across several Node.js instances?

Keep the counter in a shared store such as Redis, not in process memory. Use an atomic operation, such as `INCR` with a check, or a Lua script that acquires a slot only if the count is below the limit. Release the slot in a `finally` block and set a time-to-live on the key so a crashed instance does not hold the slot forever.

## 106: How would you design a distributed rate limiter for an LLM gateway?

Put every provider call through a gateway service that owns the budgets. Track requests and estimated tokens per provider key, per tenant, and per model, in a shared store. Admit a call only if all budgets allow it, reserve the estimated tokens, and reconcile with the real usage afterward. Expose the remaining budget in headers so clients can adapt.

## 107: How do you size a token bucket from provider limits?

Take the provider's limit for the key and the model, subtract a safety margin such as 10 to 20 percent for other traffic, and split it among tenants. Set the bucket capacity to a short burst, for example 10 to 30 seconds of the rate, so that spikes are absorbed without exceeding the per-minute cap. Check the real usage on the provider dashboard before you trust the numbers.

## 108: How do you pause a shared queue across many workers when one hits a 429?

Store a global `pausedUntil` timestamp in shared state, using Redis or a single coordinator process. Every worker reads it before dispatching a job and sleeps until it passes. Extend it when another 429 arrives, and never shorten it, so the workers resume together without a thundering herd.

## 109: How do RPM and TPM interact in admission control?

A call needs room in both budgets. A request is admitted only if it adds one to the request count and its estimated tokens to the token count, without going over either limit. A very large prompt can be blocked by TPM while RPM is nearly empty, and many tiny calls can use up RPM while the token budget is idle. Track both and check both.

## 110: How do you reconcile estimated and actual tokens?

Reserve the estimate before the call, then at the end adjust the bucket by the difference between the estimate and the real `input_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens` and `output_tokens`. Refund unused reservations and add back any overage. Keep the adjustment in the same atomic step as the release, so a crash does not leak budget.

## 111: How do cache creation tokens count toward ITPM?

Tokens written to the cache count toward ITPM, and tokens read from the cache do not. A first request that writes a large prefix therefore uses more of the ITPM budget than later requests that read it. Plan the first call of a warm cache as a heavy call, and spread cache warm-ups across keys or minutes, instead of warming many prefixes at once.

## 112: How do you use Anthropic's remaining-token headers for proactive throttling?

Parse `anthropic-ratelimit-input-tokens-remaining` and the matching reset header from each response. When the remaining value is low, delay the next call until the reset time, or lower the concurrency. The token headers round the remaining value to the nearest thousand, so keep a margin for small calls.

## 113: How do spend-cap 429 errors differ from rate limit 429 errors?

A spend cap 429 has no `retry-after` header, and on the Messages API its `error.details.error_code` is `enforced_spend_limit_reached`. Retrying does not help until access resumes, so the SDK's automatic retries will keep failing. Your code should match the error code, stop the job, alert the owner, and avoid a retry loop.

## 114: How do ramp limit errors differ from normal rate limit errors?

A ramp limit error uses the `rate_limit_error` type, but its `error.details.error_code` is `ramp_limit_exceeded`, and the account is below its ITPM and OTPM caps. The fix is to grow traffic slowly, not to buy a higher tier right away. Its retry-after should be respected, and the total rate should rise in small steps per minute.

## 115: What guidance does OpenAI give for sudden traffic increases?

OpenAI's rate limit guide describes a `429` with the `rate_limit_error` type and the code `slow_down` when request rates rise too fast. It advises treating `Retry-After` as a minimum wait with a small random delay added, and ramping up gradually. For very large usage it suggests increasing the rate by no more than 50 percent every 15 minutes.

## 116: Why don't immediate resends help after a 429 in OpenAI?

OpenAI's guidance says failed requests still count toward the per-minute limit. A quick retry therefore uses up another slot in the same window and can keep you blocked. Waiting for the window to reset is the only thing that restores capacity.

## 117: Why should you not retry quota or billing errors?

A quota or billing error means the account has no more allowance, and the next call will fail the same way. Retrying wastes time and can trigger extra load alerts. Treat these errors as a stop condition, notify the owner, and let a human raise the limit or add funds.

## 118: How do you implement full jitter and decorrelated jitter?

Full jitter picks a random delay between zero and the capped exponential value. Decorrelated jitter picks a random value between the base and three times the previous delay, capped at the maximum. Both spread retries out. Full jitter is simple and works well for most cases.

```js
function fullJitter(attempt, baseMs = 500, capMs = 30_000) {
  const ceiling = Math.min(capMs, baseMs * 2 ** attempt);
  return Math.random() * ceiling;
}

function decorrelatedJitter(previousMs, baseMs = 500, capMs = 30_000) {
  const next = baseMs + Math.random() * (previousMs * 3 - baseMs);
  return Math.min(capMs, next);
}
```

## 119: How do you cap total retry time across all attempts?

Compute a deadline when the job starts, for example `Date.now() + 60_000`. Before each retry, check that the next wait still ends before the deadline. If it does not, stop and return the last error. Pass the remaining time to `AbortSignal.timeout()` for each attempt, so one slow call cannot use up the whole budget.

## 120: How do retries and the abort signal work together?

Each attempt needs a signal that combines the caller's cancel signal with the per-attempt timeout. When the caller aborts, stop the wait between attempts too, not only the current request. Use `AbortSignal.any()` for the combined signal, and make the backoff sleep reject when the signal fires.

```js
function sleep(ms, signal) {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(resolve, ms);
    signal?.addEventListener(
      "abort",
      () => {
        clearTimeout(timer);
        reject(signal.reason);
      },
      { once: true },
    );
  });
}
```

## 121: What do you do when a stream fails after partial output?

Decide between restarting and continuing. A restart means a new call that generates everything again, which costs more and may change the text. Continuing means sending the partial text back as an assistant turn and asking the model to finish, which works for prose but may not for tool calls. Many products show what was produced and offer a regenerate action.

## 122: How do you rebuild the final message from stream events?

Keep a map of content blocks keyed by `index`. On `content_block_start`, create the block. On each delta, append text, thinking, or partial JSON to that block. On `content_block_stop`, parse the JSON blocks. On `message_delta`, store the stop reason and usage, and on `message_stop`, return the assembled message. This lets you handle any event order the API sends, including pings.

## 123: How do you validate tool arguments streamed as JSON?

Parse the buffered `input_json_delta` text only after `content_block_stop`, then validate it against the tool's schema with a library such as Zod or Ajv. Reject arguments that do not match, and return an error result to the model as the tool output so it can try again. Never run the tool on unparsed or unvalidated arguments.

## 124: How do you handle parallel tool calls in one stream?

The model can stream several tool use blocks in one message, each with its own `index`. Keep one buffer per index, and run each tool once its block stops. Some blocks may finish before others, so start tools as they complete and keep the results in order when you send them back.

## 125: How should a UI handle thinking deltas?

Thinking blocks arrive as `thinking_delta` events, with a `signature_delta` before the block stops. Show them in a collapsed area, or hide them, depending on the product. Keep the signature when you send the conversation back, because the API may need the thinking blocks intact for multi-turn tool use.

## 126: How do you prevent streamed model output from injecting HTML?

Treat every delta as untrusted text. Render it as text, or pass the Markdown through a sanitizer such as DOMPurify after the Markdown parser. Do not use `innerHTML` with raw deltas, because a partial string may contain a tag that the model was tricked into writing.

## 127: How do you store streams so a client can resume on another instance?

Write each event to a Redis Stream with `XADD` and read it back with `XREAD` from the last ID the client has. The stream key is the message ID, and a TTL removes old data. Any instance can serve the reconnect, because the state is in Redis, not in the first instance's memory.

## 128: Why do sticky sessions matter for SSE?

If the reconnect reaches a different instance that has no event history, the client loses its place. Sticky sessions keep reconnects on the same instance, which helps when the stream state lives only in memory. A shared store such as Redis removes this need and is more robust during deploys.

## 129: How does HTTP/2 change SSE limits?

HTTP/2 multiplexes many streams over one TCP connection, so the browser no longer has the small per-origin cap of six connections that HTTP/1.1 has. Many open streams can share the connection. The server must still handle the number of concurrent streams it allows, which is set in the HTTP/2 settings.

## 130: What is a circuit breaker in a multi-provider setup?

A circuit breaker tracks recent failures for a provider. After a threshold of errors in a window, it opens and stops sending calls to that provider for a cooldown period. Then it lets a few trial calls through, and closes again if they succeed. This stops your system from waiting on a provider that is down.

## 131: Which errors should trigger a retry for each provider?

For Anthropic, retry 408, 409, 429, 500 and above including 529, and connection errors. Do not retry 400, 401, 403, 404, or 413, because the request itself is wrong. For a 400 spend limit message, stop and alert instead of retrying. Check the provider's error page each time you add a provider, because the codes change.

## 132: How do you detect a 400 that is a spend limit rather than a bad request?

Anthropic's spend limit errors come back as 400 with the `invalid_request_error` type, and the message starts with a fixed phrase about reaching the specified API usage limits. Match on the error code or message in one place, and mark the key as blocked. A plain 400 for a bad request should fail fast without retries.

## 133: How do you weight rate limits by model cost?

Assign each model a weight in units of the most expensive model, for example, a weight of 1 for a small model and 5 for a large one. Spend weighted units from one budget per tenant. This is a fair way to prevent one tenant from using all the large-model capacity while small-model traffic is idle.

## 134: What is a hedged request, and what does it cost?

A hedged request sends a second copy of a call to another provider or key if the first has not started streaming within a short time. The first response to start wins, and the other is aborted. This cuts tail latency, but it doubles provider spend for the calls that hedge, so use it only on latency-critical paths.

## 135: How do you add tracing to streaming calls with OpenTelemetry?

Start a span when the call begins, and add events for the first token and the stream end. Record attributes such as model, token counts, stop reason, and the retry count. Use `trace.getTracer()` from `@opentelemetry/api` and `startActiveSpan()` to wrap the call.

```js
import { trace, SpanStatusCode } from "@opentelemetry/api";

const tracer = trace.getTracer("llm-gateway");

await tracer.startActiveSpan("llm.stream", async (span) => {
  try {
    let first = true;
    for await (const event of stream) {
      if (first && event.type === "content_block_delta") {
        span.addEvent("first_token");
        first = false;
      }
    }
    span.setStatus({ code: SpanStatusCode.OK });
  } catch (err) {
    span.recordException(err);
    span.setStatus({ code: SpanStatusCode.ERROR });
    throw err;
  } finally {
    span.end();
  }
});
```

## 136: Scenario: the 429 rate jumped right after a deploy. How do you investigate?

First check the rate limit headers and the error codes. If the codes are `ramp_limit_exceeded`, the traffic jump is the cause, so roll out in steps. If the errors are plain rate limits, compare the request and token counts per key with the limits on the provider dashboard. Look for a retry loop in the new code, because retries multiply calls and can trip the limits.

## 137: Scenario: users say text arrives in big bursts. What do you check?

Check each hop in order. Look for proxy buffering in Nginx or a CDN, compression middleware that holds data, and a missing flush of the headers. Confirm the backend writes each delta, by timing the writes in logs. If the browser code collects chunks before rendering, fix that too.

## 138: Scenario: EventSource stays in the connecting state behind a CDN. What now?

The CDN may not support streaming responses for that path, or it may buffer the whole body. Check the response headers the CDN sends, and confirm the content type is `text/event-stream`. Bypass the cache for that route, disable compression and buffering, or move the stream route to a path that the CDN passes through.

## 139: Scenario: the proxy's memory grows under load. What do you look for?

Look for a string or array that collects every delta for each request, and for writes that ignore the return value of `res.write()`. A slow client makes the write buffer grow without bound. Fix both: forward deltas without accumulating, and await drain. Watch the heap size and the count of open streams during a load test.

## 140: Scenario: the server logs show a full answer, but the client shows only part of it. What could cause that?

Common causes are a client abort, a proxy idle timeout that closes the connection, or an error in the client parser that drops a message split across chunks. Check whether the client sent an abort, whether the proxy log shows a 504 or a timeout, and whether the client buffer handles partial lines. Add a final event that marks the stream as complete, so the client can tell a finished answer from a cut one.

## 141: Scenario: retries multiply the load and cause an outage. How do you fix it?

Count the total attempts per job, not per call. Add a shared retry budget, such as 10 percent of recent calls, and a circuit breaker per provider. Use jitter and respect `retry-after`. Set the SDK's `maxRetries` to zero where your own layer handles retries, so the two layers do not multiply.

## 142: Scenario: the usage totals are double counted after retries. How do you fix it?

Record usage only from the successful attempt. A failed attempt may have produced tokens that the provider billed, so keep a separate cost counter for failed attempts if you need full cost accounting. Use an idempotency key for your own job, so that a retried job writes one usage row, not two.

## 143: How would you design a multi-tenant gateway with quotas?

Model the hierarchy as provider key, then workspace, then tenant, then user. Each level has its own token bucket for requests and tokens. A call passes only if every level has room. Use one shared store for the counters, and reconcile with the real usage events from the providers. Expose the remaining quota to tenants through an API.

## 144: How do you choose between SSE, WebSocket and fetch streaming for chat?

SSE and fetch streaming are one-way from server to client, which fits LLM output well, and they work over plain HTTP with normal proxies. Use fetch streaming with a POST body when you need to send the prompt in the same request. WebSockets are two-way and suit real-time collaboration or a client that sends many messages. Pick the simplest option that covers your needs.

## 145: How do you normalize events across multiple providers?

Define an internal event shape, for example `{ type: "text", text }`, `{ type: "tool_start", id, name }`, `{ type: "tool_args", id, delta }`, and `{ type: "done", usage, stopReason }`. Write one adapter per provider that maps its SDK events to that shape. The UI and the tool runner then handle one format, and a new provider needs only a new adapter.

```js
function fromAnthropic(event) {
  if (
    event.type === "content_block_delta" &&
    event.delta.type === "text_delta"
  ) {
    return { type: "text", text: event.delta.text };
  }
  if (event.type === "message_stop") return { type: "done" };
  return null;
}
```

## 146: How do you batch bulk work without hitting real-time limits?

Use the Message Batches API for large jobs that do not need an immediate answer. Batches have their own rate limits and a queue limit for pending batch requests, so they do not compete with your streaming traffic. Keep the streaming path for user-facing requests and send background work to batches.

## 147: What are the trade-offs when a provider keeps returning 429 for a long time?

Options are to queue and accept more latency, to drop low-priority requests, or to degrade quality by using a smaller model or shorter outputs. The right choice depends on the product. Set priorities per request type, and tell users clearly when a feature is slower or unavailable. Request a limit increase if the traffic is stable and real.

## 148: How do you test rate limit handling without a real limit?

Use a mock server that returns a 429 with a `retry-after` header for a set count of calls, then a 200. Also test a 529, a spend cap 429 with no header, and a mid-stream error event. Check that the queue pauses, the retries respect the deadline, and the final result is correct.

## 149: How do you plan capacity for a feature that streams long answers?

Estimate the average input and output tokens, the peak requests per second, and the stream duration. Multiply to get tokens per minute at peak, and compare with the tier limits for the models you use, leaving a margin. Long streams hold a concurrency slot for longer, so count open streams too. Load test with realistic prompts before launch.

## 150: What is the most important rule for handling streaming and rate limits together?

Treat each provider call as a budgeted, cancellable, observable unit of work. Respect the server's signals, such as `retry-after` and the reset headers, and wait with jitter. Never retry after the user has seen output without a clear plan. Log the error codes, cancel the upstream when the client goes away, and make all budgets shared across instances.
