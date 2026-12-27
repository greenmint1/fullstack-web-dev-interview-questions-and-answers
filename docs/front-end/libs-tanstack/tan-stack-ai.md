# TanStack AI Interview Questions and Answers

_Last updated: December 6, 2026_

TanStack AI is a TypeScript toolkit for chat, streaming, tool calling and agents. This file has 120 questions: 40 easy, 40 moderate and 40 advanced. The answers target `@tanstack/ai` 1.11.0 (the v1 line on the docs site at tanstack.com/ai) and the packages that ship with it. Check the official docs before you rely on an API in a new release.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack AI?](#1-what-is-tanstack-ai)
- [2: Which packages do you install for a basic server chat with OpenAI?](#2-which-packages-do-you-install-for-a-basic-server-chat-with-openai)
- [3: Which packages do you need for a React chat UI?](#3-which-packages-do-you-need-for-a-react-chat-ui)
- [4: What does the chat() function do?](#4-what-does-the-chat-function-do)
- [5: What does chat() return?](#5-what-does-chat-return)
- [6: What is an adapter in TanStack AI?](#6-what-is-an-adapter-in-tanstack-ai)
- [7: How do you create an OpenAI text adapter?](#7-how-do-you-create-an-openai-text-adapter)
- [8: Where does openaiText read the API key from?](#8-where-does-openaitext-read-the-api-key-from)
- [9: What does toServerSentEventsResponse do?](#9-what-does-toserversenteventsresponse-do)
- [10: What is threadId for?](#10-what-is-threadid-for)
- [11: What does a message look like in TanStack AI?](#11-what-does-a-message-look-like-in-tanstack-ai)
- [12: What is a tool in TanStack AI?](#12-what-is-a-tool-in-tanstack-ai)
- [13: What does toolDefinition() create?](#13-what-does-tooldefinition-create)
- [14: Why does the tool description matter?](#14-why-does-the-tool-description-matter)
- [15: Which schema libraries can you use for a tool input?](#15-which-schema-libraries-can-you-use-for-a-tool-input)
- [16: What does .server() do on a tool definition?](#16-what-does-server-do-on-a-tool-definition)
- [17: What does .client() do on a tool definition?](#17-what-does-client-do-on-a-tool-definition)
- [18: What is the difference between a server tool and a client tool?](#18-what-is-the-difference-between-a-server-tool-and-a-client-tool)
- [19: What is useChat?](#19-what-is-usechat)
- [20: What does useChat return?](#20-what-does-usechat-return)
- [21: What does fetchServerSentEvents() do?](#21-what-does-fetchserversentevents-do)
- [22: How do you stop an answer while it is still streaming?](#22-how-do-you-stop-an-answer-while-it-is-still-streaming)
- [23: What does isLoading mean?](#23-what-does-isloading-mean)
- [24: What is the TEXT_MESSAGE_CONTENT chunk?](#24-what-is-the-text_message_content-chunk)
- [25: What is the RUN_ERROR chunk?](#25-what-is-the-run_error-chunk)
- [26: Does the browser send the whole chat history on each request?](#26-does-the-browser-send-the-whole-chat-history-on-each-request)
- [27: What is needsApproval?](#27-what-is-needsapproval)
- [28: Which provider adapters does the monorepo include?](#28-which-provider-adapters-does-the-monorepo-include)
- [29: What does @tanstack/ai-openrouter give you?](#29-what-does-tanstackai-openrouter-give-you)
- [30: Is TanStack AI tied to React?](#30-is-tanstack-ai-tied-to-react)
- [31: Which client packages exist for other UI frameworks?](#31-which-client-packages-exist-for-other-ui-frameworks)
- [32: What license does TanStack AI use?](#32-what-license-does-tanstack-ai-use)
- [33: What does the TanStack AI docs site cover?](#33-what-does-the-tanstack-ai-docs-site-cover)
- [34: What is the difference between @tanstack/ai and @tanstack/ai-client?](#34-what-is-the-difference-between-tanstackai-and-tanstackai-client)
- [35: What is the difference between chat() on the server and useChat() in the browser?](#35-what-is-the-difference-between-chat-on-the-server-and-usechat-in-the-browser)
- [36: Why should the adapter stay on the server?](#36-why-should-the-adapter-stay-on-the-server)
- [37: What is structured output?](#37-what-is-structured-output)
- [38: Does TanStack AI cover media generation too?](#38-does-tanstack-ai-cover-media-generation-too)
- [39: What is the first thing to check when a chat endpoint returns nothing?](#39-what-is-the-first-thing-to-check-when-a-chat-endpoint-returns-nothing)
- [40: What is a good first project to build with TanStack AI?](#40-what-is-a-good-first-project-to-build-with-tanstack-ai)

### Moderate Questions (41-80)

- [41: How does the agent loop work?](#41-how-does-the-agent-loop-work)
- [42: Does chat() check the tool input before running the function?](#42-does-chat-check-the-tool-input-before-running-the-function)
- [43: What does toolExecution: 'sequential' do?](#43-what-does-toolexecution-sequential-do)
- [44: What happens when a server tool throws an error?](#44-what-happens-when-a-server-tool-throws-an-error)
- [45: What does the tool-call part look like in a message?](#45-what-does-the-tool-call-part-look-like-in-a-message)
- [46: How would you show tool activity in the chat UI?](#46-how-would-you-show-tool-activity-in-the-chat-ui)
- [47: How does needsApproval pause a run?](#47-how-does-needsapproval-pause-a-run)
- [48: What does chatParamsFromRequest() do?](#48-what-does-chatparamsfromrequest-do)
- [49: What does useChat return for approvals?](#49-what-does-usechat-return-for-approvals)
- [50: How does the user approve a tool call in the UI?](#50-how-does-the-user-approve-a-tool-call-in-the-ui)
- [51: What is resolveInterrupts() for?](#51-what-is-resolveinterrupts-for)
- [52: How do you tell that a user denied a tool call?](#52-how-do-you-tell-that-a-user-denied-a-tool-call)
- [53: What does a client tool look like in code?](#53-what-does-a-client-tool-look-like-in-code)
- [54: How does the result of a client tool get back to the model?](#54-how-does-the-result-of-a-client-tool-get-back-to-the-model)
- [55: When do you need addToolResult()?](#55-when-do-you-need-addtoolresult)
- [56: Why does the client check the tool output against outputSchema?](#56-why-does-the-client-check-the-tool-output-against-outputschema)
- [57: Why would you pass abortController to both chat() and toServerSentEventsResponse()?](#57-why-would-you-pass-abortcontroller-to-both-chat-and-toserversenteventsresponse)
- [58: What is StreamTruncatedError?](#58-what-is-streamtruncatederror)
- [59: What does the incomplete-stream error code mean?](#59-what-does-the-incomplete-stream-error-code-mean)
- [60: Does onFinish run when a stream is truncated?](#60-does-onfinish-run-when-a-stream-is-truncated)
- [61: What does withPersistence() do?](#61-what-does-withpersistence-do)
- [62: How do you load a saved chat when the page opens?](#62-how-do-you-load-a-saved-chat-when-the-page-opens)
- [63: What is memoryPersistence() good for?](#63-what-is-memorypersistence-good-for)
- [64: What is localStoragePersistence() for?](#64-what-is-localstoragepersistence-for)
- [65: What is the problem with memoryPersistence() and memoryStream() in production?](#65-what-is-the-problem-with-memorypersistence-and-memorystream-in-production)
- [66: What does ownsThread do in persistence?](#66-what-does-ownsthread-do-in-persistence)
- [67: What are resumable streams?](#67-what-are-resumable-streams)
- [68: How do you wire up memoryStream() for resumable streams?](#68-how-do-you-wire-up-memorystream-for-resumable-streams)
- [69: What does useChat do when persistence is turned on?](#69-what-does-usechat-do-when-persistence-is-turned-on)
- [70: How do you switch from OpenAI to Anthropic?](#70-how-do-you-switch-from-openai-to-anthropic)
- [71: What is a good reason to use @tanstack/ai-openrouter?](#71-what-is-a-good-reason-to-use-tanstackai-openrouter)
- [72: How do you add realtime voice?](#72-how-do-you-add-realtime-voice)
- [73: What is useRealtimeChat?](#73-what-is-userealtimechat)
- [74: What media helpers can you call from chat code?](#74-what-media-helpers-can-you-call-from-chat-code)
- [75: What is @tanstack/ai-mcp used for?](#75-what-is-tanstackai-mcp-used-for)
- [76: What does @tanstack/ai-memory provide?](#76-what-does-tanstackai-memory-provide)
- [77: What is @tanstack/ai-code-mode?](#77-what-is-tanstackai-code-mode)
- [78: What is @tanstack/ai-sandbox for?](#78-what-is-tanstackai-sandbox-for)
- [79: Why does TypeScript know the types of a tool's arguments?](#79-why-does-typescript-know-the-types-of-a-tools-arguments)
- [80: What should you keep out of a tool's return value?](#80-what-should-you-keep-out-of-a-tools-return-value)

### Advanced Questions (81-120)

- [81: How is the library layered?](#81-how-is-the-library-layered)
- [82: Why does the design use Server-Sent Events by default?](#82-why-does-the-design-use-server-sent-events-by-default)
- [83: What does the docs' note on backpressure mean for your server?](#83-what-does-the-docs-note-on-backpressure-mean-for-your-server)
- [84: How should you design abort handling end to end?](#84-how-should-you-design-abort-handling-end-to-end)
- [85: What is the risk of a long approval wait?](#85-what-is-the-risk-of-a-long-approval-wait)
- [86: How would you isolate threads between tenants?](#86-how-would-you-isolate-threads-between-tenants)
- [87: Why is the placeholder ownsThread check a security issue?](#87-why-is-the-placeholder-ownsthread-check-a-security-issue)
- [88: When would you choose a database store over localStoragePersistence?](#88-when-would-you-choose-a-database-store-over-localstoragepersistence)
- [89: Which databases and ORMs does the persistence layer support?](#89-which-databases-and-orms-does-the-persistence-layer-support)
- [90: How do you handle a tool call that the model repeats forever?](#90-how-do-you-handle-a-tool-call-that-the-model-repeats-forever)
- [91: What is the security risk of tool results?](#91-what-is-the-security-risk-of-tool-results)
- [92: Why use needsApproval for destructive actions?](#92-why-use-needsapproval-for-destructive-actions)
- [93: What risk comes with editedArgs in an approval?](#93-what-risk-comes-with-editedargs-in-an-approval)
- [94: How do you tell a denial from a failure in the UI?](#94-how-do-you-tell-a-denial-from-a-failure-in-the-ui)
- [95: Can you trust output from a client tool?](#95-can-you-trust-output-from-a-client-tool)
- [96: What do approvalSchema and the typed payload give you?](#96-what-do-approvalschema-and-the-typed-payload-give-you)
- [97: Scenario: a support bot needs to refund orders. How do you build it?](#97-scenario-a-support-bot-needs-to-refund-orders-how-do-you-build-it)
- [98: Scenario: a long answer keeps running after the user closes the tab. What do you check?](#98-scenario-a-long-answer-keeps-running-after-the-user-closes-the-tab-what-do-you-check)
- [99: Scenario: the chat works on your laptop but not on the staging server. What do you look at first?](#99-scenario-the-chat-works-on-your-laptop-but-not-on-the-staging-server-what-do-you-look-at-first)
- [100: Scenario: a user reports that a reply stops halfway on mobile. What is your plan?](#100-scenario-a-user-reports-that-a-reply-stops-halfway-on-mobile-what-is-your-plan)
- [101: Scenario: you must swap the model provider for cost reasons. What changes?](#101-scenario-you-must-swap-the-model-provider-for-cost-reasons-what-changes)
- [102: What is the trade-off of using OpenRouter as a single gateway?](#102-what-is-the-trade-off-of-using-openrouter-as-a-single-gateway)
- [103: Why does the same messages array matter across requests?](#103-why-does-the-same-messages-array-matter-across-requests)
- [104: What might @tanstack/ai-compaction be for?](#104-what-might-tanstackai-compaction-be-for)
- [105: How would you test a route that calls chat()?](#105-how-would-you-test-a-route-that-calls-chat)
- [106: How do you test a client that uses useChat?](#106-how-do-you-test-a-client-that-uses-usechat)
- [107: What do you check before calling sendMessage while isLoading is true?](#107-what-do-you-check-before-calling-sendmessage-while-isloading-is-true)
- [108: How can a heavy onChunk handler hurt the UI?](#108-how-can-a-heavy-onchunk-handler-hurt-the-ui)
- [109: How do the server and the browser agree on thread state?](#109-how-do-the-server-and-the-browser-agree-on-thread-state)
- [110: What is the risk of two tool definitions with the same name?](#110-what-is-the-risk-of-two-tool-definitions-with-the-same-name)
- [111: Why keep the tool implementation separate from the definition?](#111-why-keep-the-tool-implementation-separate-from-the-definition)
- [112: How does TanStack AI fit with TanStack Start, Router and Query?](#112-how-does-tanstack-ai-fit-with-tanstack-start-router-and-query)
- [113: Why does the core package list @opentelemetry/api as a peer dependency?](#113-why-does-the-core-package-list-opentelemetryapi-as-a-peer-dependency)
- [114: What should you check when you upgrade across @tanstack/ai packages?](#114-what-should-you-check-when-you-upgrade-across-tanstackai-packages)
- [115: How would you pick between TanStack AI and another AI SDK?](#115-how-would-you-pick-between-tanstack-ai-and-another-ai-sdk)
- [116: How do you choose between a memory backend and a database?](#116-how-do-you-choose-between-a-memory-backend-and-a-database)
- [117: What is a risk of running model-written code in your app process?](#117-what-is-a-risk-of-running-model-written-code-in-your-app-process)
- [118: Walk through what happens from a button click to the first token on screen.](#118-walk-through-what-happens-from-a-button-click-to-the-first-token-on-screen)
- [119: What would you check in a code review of a TanStack AI feature?](#119-what-would-you-check-in-a-code-review-of-a-tanstack-ai-feature)
- [120: What would you check before shipping TanStack AI to production?](#120-what-would-you-check-before-shipping-tanstack-ai-to-production)

---

# Easy Questions (1-40)

## 1: What is TanStack AI?

TanStack AI is a TypeScript library for building AI features. It gives you a chat function, provider adapters, tool calling, streaming to the browser and React hooks. It is provider-agnostic, so you can swap the model provider without rewriting your app. It is part of the TanStack family, like TanStack Query and TanStack Router.

## 2: Which packages do you install for a basic server chat with OpenAI?

Install the core package and the OpenAI adapter:

```bash
pnpm add @tanstack/ai @tanstack/ai-openai
```

The core package has `chat()` and the tool helpers. The adapter package has `openaiText()`, which connects `chat()` to OpenAI.

## 3: Which packages do you need for a React chat UI?

Add the client and React packages next to the core and an adapter:

```bash
pnpm add @tanstack/ai @tanstack/ai-client @tanstack/ai-react @tanstack/ai-openai
```

`@tanstack/ai-client` is the headless client. `@tanstack/ai-react` gives you `useChat` and the other React hooks.

## 4: What does the chat() function do?

`chat()` starts a model run. You pass it an adapter and the list of messages, and it returns a stream of events. Your server sends that stream to the browser. It is the main entry point for every chat feature in the library.

## 5: What does chat() return?

It returns a stream of chunks that you can read with `for await`. Each chunk has a `type` field. The most common one is `TEXT_MESSAGE_CONTENT`, which carries a piece of the answer in `chunk.delta`.

```ts
for await (const chunk of stream) {
  if (chunk.type === "TEXT_MESSAGE_CONTENT") {
    process.stdout.write(chunk.delta);
  }
}
```

## 6: What is an adapter in TanStack AI?

An adapter connects the library to one model provider. It hides the provider's API details, so `chat()` looks the same for every provider. You pass the adapter as the `adapter` option of `chat()`. Adapters live in their own packages, such as `@tanstack/ai-openai`.

## 7: How do you create an OpenAI text adapter?

Import `openaiText` from `@tanstack/ai-openai` and call it with a model name. The model name is a plain string.

```ts
import { openaiText } from "@tanstack/ai-openai";

const adapter = openaiText("gpt-5.2");
```

## 8: Where does openaiText read the API key from?

The short factory reads the `OPENAI_API_KEY` environment variable. Keep that variable on the server only. If you need to pass the key in code, use the `create*` variant of the factory and give it the key.

## 9: What does toServerSentEventsResponse do?

It takes the stream from `chat()` and writes it to an HTTP response as Server-Sent Events. The browser reads those events as they arrive, so the text appears token by token.

```ts
import { chat, toServerSentEventsResponse } from "@tanstack/ai";
import { openaiText } from "@tanstack/ai-openai";

export async function POST(request: Request) {
  const body = await request.json();
  const stream = chat({
    adapter: openaiText("gpt-5.2"),
    messages: body.messages,
    threadId: body.threadId,
  });
  return toServerSentEventsResponse(stream);
}
```

## 10: What is threadId for?

`threadId` identifies one conversation. The server and the client both pass it, so the library knows which messages belong together. Persistence and resumable streams use it to find the right thread later.

## 11: What does a message look like in TanStack AI?

A message is an object with a `role` and `content`. A user message looks like this:

```ts
const messages = [{ role: "user", content: "Hello!" }];
```

The `messages` array holds the full history that you send to `chat()` on each request.

## 12: What is a tool in TanStack AI?

A tool is a function the model can ask your app to run. The model reads the tool's name and description, then decides when to call it. The library checks the model's input against your schema, runs the function, and sends the result back to the model.

## 13: What does toolDefinition() create?

It creates a tool definition. A definition has a `name`, a `description`, an `inputSchema` and an `outputSchema`. The definition alone does not run anything. You add an implementation by calling `.server()` or `.client()` on it.

```ts
import { toolDefinition } from "@tanstack/ai";
import { z } from "zod";

const getWeather = toolDefinition({
  name: "get_weather",
  description: "Get the current weather for a city",
  inputSchema: z.object({ city: z.string() }),
  outputSchema: z.object({ temperature: z.number() }),
}).server(async ({ city }) => ({ temperature: 21 }));
```

## 14: Why does the tool description matter?

The model reads the description to decide whether to call the tool. A vague description leads to wrong or missing calls. Write one sentence that says what the tool does and when to use it.

## 15: Which schema libraries can you use for a tool input?

The docs say any Standard Schema library works, and a plain JSON Schema also works. The examples use Zod. You pick the library that your team already uses.

## 16: What does .server() do on a tool definition?

`.server()` attaches a function that runs on your server. When the model calls the tool, the library passes the validated input to that function. The return value goes back to the model.

## 17: What does .client() do on a tool definition?

`.client()` attaches a function that runs in the browser. Use it for work that only the browser can do, such as reading `localStorage` or updating the UI. The server knows the tool exists but does not run the code.

## 18: What is the difference between a server tool and a client tool?

A server tool runs on your backend, so it can use database credentials and private APIs. A client tool runs in the browser, so it can touch the page or the user's device. Pick the side based on what the work needs, not on what is easier to write.

## 19: What is useChat?

`useChat` is a React hook from `@tanstack/ai-react`. It connects to your chat endpoint, keeps the message list and streams the answer into the UI. You call it in your component and render the messages it returns.

## 20: What does useChat return?

It returns `messages`, `sendMessage`, `isLoading` and `stop`, among other values. `messages` is the list to render. `sendMessage` sends a new user message. `isLoading` is `true` while a run is in progress.

```tsx
const { messages, sendMessage, isLoading, stop } = useChat({
  connection: fetchServerSentEvents("/api/chat"),
  threadId: "support-chat",
});
```

## 21: What does fetchServerSentEvents() do?

It creates a connection for `useChat`. You pass it the URL of your chat route, such as `/api/chat`. It tells the hook how to read the server's Server-Sent Events stream.

## 22: How do you stop an answer while it is still streaming?

Call `stop()` from `useChat`. It aborts the request, so the browser stops reading the stream. The server then receives the cancel, if you wired up an abort controller.

## 23: What does isLoading mean?

`isLoading` is `true` while a model run is in progress. Use it to show a spinner or to disable the send button. Do not use it as a success flag. Check the messages or the error state for that.

## 24: What is the TEXT_MESSAGE_CONTENT chunk?

It is the chunk type that carries text. The text is in the `delta` field. You get one of these chunks for each small piece of the answer.

## 25: What is the RUN_ERROR chunk?

It is the chunk type that reports a failed run. Its `code` field can be `incomplete-stream` or `truncated-stream`. Handle it in your server code or in the UI so the user sees a clear message.

## 26: Does the browser send the whole chat history on each request?

Yes, with the default setup. `useChat` sends the message list to your endpoint, and the server passes it to `chat()`. That is why the server needs no database to answer a follow-up question.

## 27: What is needsApproval?

`needsApproval` is an option on a tool definition. When it is `true`, the model can ask to run the tool, but the run pauses until a user approves the call. Use it for actions with side effects, such as sending an email.

```ts
const sendEmail = toolDefinition({
  name: "send_email",
  description: "Send an email to a recipient",
  inputSchema: z.object({
    to: z.string(),
    subject: z.string(),
    body: z.string(),
  }),
  outputSchema: z.object({ sent: z.boolean() }),
  needsApproval: true,
});
```

## 28: Which provider adapters does the monorepo include?

The repo has adapters for OpenRouter, OpenAI, Anthropic, Gemini, Vertex, Ollama, Grok, Groq, ElevenLabs, Cartesia, BytePlus, fal, Cloudflare and Neon, among others. Each one is a separate package named `@tanstack/ai-<provider>`. Check the adapters docs for the current list before you commit to one.

## 29: What does @tanstack/ai-openrouter give you?

It gives you access to many model providers through one API key. You switch models by changing the model name, not the code around it. It is a good first choice when you want to try several models.

## 30: Is TanStack AI tied to React?

No. The core package `@tanstack/ai` works on the server and does not need React. The React hooks are in `@tanstack/ai-react`. There are also client packages for Solid, Vue, Svelte and Preact.

## 31: Which client packages exist for other UI frameworks?

The repo has `@tanstack/ai-solid`, `@tanstack/ai-vue`, `@tanstack/ai-svelte` and `@tanstack/ai-preact`. Each one follows the same idea as the React package. Use the one that matches your UI framework.

## 32: What license does TanStack AI use?

TanStack AI is released under the MIT license. You can use it in commercial projects. Check the repo's LICENSE file if your legal team needs the exact text.

## 33: What does the TanStack AI docs site cover?

The docs cover getting started, a basic chat tutorial, streaming, adapters, the API reference, tools, the React UI, persistence, resumable streams, Code Mode, sandboxes, memory and media generation. The docs are at tanstack.com/ai. Start with the quick start if you are new.

## 34: What is the difference between @tanstack/ai and @tanstack/ai-client?

`@tanstack/ai` holds the server side: `chat()`, `toolDefinition()` and the stream helpers. `@tanstack/ai-client` is the headless client that talks to your endpoint from the browser. You use the React package on top of it for hooks.

## 35: What is the difference between chat() on the server and useChat() in the browser?

`chat()` runs on the server. It calls the model and produces the stream. `useChat()` runs in the browser. It sends the messages, reads the stream and updates your UI state. The two sides talk through one HTTP route.

## 36: Why should the adapter stay on the server?

The adapter holds the API key and calls the provider. If you ship it to the browser, anyone can read the key from the page. Put `chat()` in a server route and let the browser call only that route.

## 37: What is structured output?

Structured output means the model returns data in a shape you define, not free text. You give the library a schema, and the answer comes back as a typed object. The docs cover this under the structured outputs section. The README lists Zod, ArkType, Valibot and JSON Schema as schema options.

## 38: Does TanStack AI cover media generation too?

Yes. The core package exports helpers such as `generateImage()`, `generateVideo()`, `generateSpeech()` and `generateTranscription()`. These are separate from chat. Read the media section of the docs for the exact options of each one.

## 39: What is the first thing to check when a chat endpoint returns nothing?

Check that the route returns `toServerSentEventsResponse(stream)` and that the browser calls the same URL you passed to `fetchServerSentEvents()`. Then check that your API key is set in the server environment. Most blank screens come from one of those three things.

## 40: What is a good first project to build with TanStack AI?

Build a simple chat page. Use one route that calls `chat()` with an OpenAI adapter, and one React page that calls `useChat()`. Once that works, add one server tool, such as a product lookup. This path touches every main piece of the library.

# Moderate Questions (41-80)

## 41: How does the agent loop work?

`chat()` sends the messages to the model. If the model answers with text, the run ends. If the model asks for a tool, `chat()` checks the input against the schema and runs the server function. It then sends the result back to the model, which either answers or asks for another tool.

## 42: Does chat() check the tool input before running the function?

Yes. The model's input must match the `inputSchema` of the tool. If it does not match, the function does not run. You do not need to write that check yourself.

## 43: What does toolExecution: 'sequential' do?

It tells `chat()` to run the server tools of one turn one at a time, in the order the model called them. The default can run them in a different order. Client tools are not affected by this option. Use it when tool calls depend on each other or touch the same resource.

## 44: What happens when a server tool throws an error?

The model receives a tool error instead of a result. The model can then explain the problem to the user or try a different step. Your app does not crash because of one failed tool call. Still, log the error on the server so you can debug it.

## 45: What does the tool-call part look like in a message?

The assistant message gets a part with type `tool-call` for each call the model makes. You can use that part to show a "looking up order" label in the UI. The result of the tool comes back as a separate part.

## 46: How would you show tool activity in the chat UI?

Loop over the message parts in your React component. Render text parts as text and tool-call parts as a status line or card. This keeps the user informed during slow tools without showing raw JSON.

## 47: How does needsApproval pause a run?

When the model calls a tool with `needsApproval: true`, `chat()` does not run the function. The run ends with an interrupt. The function runs only after the user approves in a second request. The browser sends the full message history with that answer, so no database is needed for this step.

## 48: What does chatParamsFromRequest() do?

It reads the request body and returns the values that `chat()` needs, such as the messages, the thread ID and the approval fields. Your route can pass those values straight into `chat()`. It saves you from parsing the body by hand.

## 49: What does useChat return for approvals?

It returns an `interrupts` array and a `resuming` flag. Each approval item has `kind: 'tool-approval'`, the original arguments and `canResolve`. Render a button for each one and disable it while `resuming` is `true`.

## 50: How does the user approve a tool call in the UI?

Call `resolveInterrupt(true)` on the interrupt item. Pass `false` to deny it. The approval travels to the server in a second request, and the server continues the run.

```tsx
{
  interrupts.map((interrupt) =>
    interrupt.kind === "tool-approval" ? (
      <button
        key={interrupt.id}
        disabled={!interrupt.canResolve || resuming}
        onClick={() => interrupt.resolveInterrupt(true)}
      >
        Approve
      </button>
    ) : null,
  );
}
```

## 51: What is resolveInterrupts() for?

It answers several pending approvals in one step. Use it when the model asked for more than one tool call at once and the user wants to decide on the whole group together.

## 52: How do you tell that a user denied a tool call?

Check the tool-result part for `outcome: 'denied'`. The state is `'error'` in that case, but the error text is not the right signal. Read `outcome` so your UI can show "You declined this action" instead of a generic error.

## 53: What does a client tool look like in code?

You define it once with `toolDefinition()`, then add the browser code with `.client()`. The example below saves a value to `localStorage`.

```tsx
const savePreference = savePreferenceDef.client((input) => {
  localStorage.setItem(input.key, input.value);
  return { saved: true };
});

const { messages, sendMessage } = useChat({
  connection: fetchServerSentEvents("/api/chat"),
  threadId: "support-chat",
  tools: [savePreference],
});
```

## 54: How does the result of a client tool get back to the model?

The browser sends the result to the server in a second request. The server checks it against `outputSchema`, adds it to the conversation and lets the model continue. `useChat` does these steps for you when the tool has a `.client()` function.

## 55: When do you need addToolResult()?

Use it only for a tool that has no `.client()` function, when you supply the result yourself. It also checks the output schema. You do not call it for tools that already have a `.client()` implementation.

## 56: Why does the client check the tool output against outputSchema?

The output schema makes the result predictable for the model. It also catches a bug in the browser code before a bad value reaches the model. Keep the schema tight enough that a wrong shape fails loudly.

## 57: Why would you pass abortController to both chat() and toServerSentEventsResponse()?

If the user cancels, the abort signal must reach the model run on the server. Passing the same controller to both calls stops the model when the browser disconnects. Without it, the server may keep paying for tokens that nobody reads.

## 58: What is StreamTruncatedError?

It is an error the client throws when the connection drops in the middle of a line. The partial text stays on screen. Show the user a retry button, since the answer is incomplete.

## 59: What does the incomplete-stream error code mean?

It means the stream ended without its finish signal. Some adapters send a `RUN_ERROR` chunk with this code in that case. Treat the answer as partial and let the user retry.

## 60: Does onFinish run when a stream is truncated?

No. The docs say `onFinish` is not called when the stream is incomplete. The partial text remains in `messages`. Do not rely on `onFinish` to save an answer that might be cut off.

## 61: What does withPersistence() do?

It is a middleware you add to the chat POST route. It saves the transcript, the run status and any pending approvals to a persistence store. You pass it the store you created with the persistence helpers.

## 62: How do you load a saved chat when the page opens?

Add a GET handler on the same route. Inside it, call `reconstructChat()` with the persistence store and the request. It returns the stored messages and any run that is still streaming.

## 63: What is memoryPersistence() good for?

It keeps the chat in process memory. That is fine for local development and tests. Restarting the server clears the data. Replace it with a database-backed store before you launch.

## 64: What is localStoragePersistence() for?

It keeps the chat on the user's device, in the browser. The server does not store anything. Use it for a personal tool or a demo where the chat does not need to follow the user between devices.

## 65: What is the problem with memoryPersistence() and memoryStream() in production?

Each server process has its own memory. A user who lands on a different process will not see their chat, and a resumed stream may not be found. The docs say to use a database for the store and a shared log for the stream.

## 66: What does ownsThread do in persistence?

It is your check that the current user owns the thread. The docs example returns `true` as a placeholder. Replace it with a real check. Without it, anyone who guesses a thread ID can read that thread.

## 67: What are resumable streams?

They let a client reconnect to a reply that is still being generated. The server writes the stream to a durability log. If the connection drops, the GET handler replays the log from the point the client left off.

## 68: How do you wire up memoryStream() for resumable streams?

Pass it to the POST route as the durability adapter. The docs show `durability: { adapter: memoryStream(request) }`. In the GET handler, check whether a reply is still streaming and replay it with `resumeServerSentEventsResponse()`.

## 69: What does useChat do when persistence is turned on?

With a stable `threadId` and `persistence: true`, `useChat` calls your GET route when the component mounts. The saved messages then appear without the user doing anything. Keep the thread ID the same across page loads so the server finds the right thread.

## 70: How do you switch from OpenAI to Anthropic?

Install `@tanstack/ai-anthropic`, create its adapter, and pass that adapter to `chat()`. The rest of the route stays the same. Keep the tools and the client code unchanged. Test the answers, since each model behaves a little differently.

## 71: What is a good reason to use @tanstack/ai-openrouter?

You want one key and one API for many models. It also helps when a provider has an outage, because you can change the model name and keep the same route. Compare prices and limits before you rely on it in production.

## 72: How do you add realtime voice?

The repo exposes `openaiRealtimeToken()` for the server and `RealtimeClient` for the browser. The server mints a short-lived token, and the browser uses it to open the realtime session. Do not send the main API key to the browser.

## 73: What is useRealtimeChat?

It is a React hook from `@tanstack/ai-react`. It wraps the realtime client so a component can start and stop a voice session. Check the realtime docs for the exact options.

## 74: What media helpers can you call from chat code?

The core exports include `generateImage()`, `generateVideo()`, `generateSpeech()`, `generateTranscription()` and `generateAudio()`. These run outside the chat loop. Call them from a server route and return a URL or a file to the client.

## 75: What is @tanstack/ai-mcp used for?

It is the package for connecting MCP servers to TanStack AI. The docs have a tools section on MCP. Read that page for the exact setup, since MCP details change between releases.

## 76: What does @tanstack/ai-memory provide?

It gives the model a memory of past conversations or facts. The repo lists backends for Redis, mem0, Honcho and Hindsight. Pick a backend that fits your data rules and your hosting.

## 77: What is @tanstack/ai-code-mode?

It is a package for Code Mode. The docs describe it as a way for the model to work with code. Read the Code Mode page before you use it, because it runs code that the model writes and needs careful limits.

## 78: What is @tanstack/ai-sandbox for?

It provides sandboxes, so code or tool work can run in an isolated place instead of your app process. Use it when the model needs to run code or touch files. Keep the sandbox separate from your production secrets.

## 79: Why does TypeScript know the types of a tool's arguments?

`toolDefinition()` keeps the input schema type. The `.server()` function receives the parsed input with that type. If you rename a field in the schema, the compiler flags the function that reads it.

## 80: What should you keep out of a tool's return value?

Keep secrets, raw database rows and internal IDs out of it. The result goes to the model and may appear in logs or the chat history. Return only the fields the model needs to answer the user.

# Advanced Questions (81-120)

## 81: How is the library layered?

There are three layers. The core package runs the model loop and the tools. Adapters translate that loop to each provider's API. Client and framework packages read the stream in the browser and update the UI. You can replace an adapter or a UI package without touching the other layers.

## 82: Why does the design use Server-Sent Events by default?

SSE is a one-way stream over plain HTTP. It fits chat, because the server only pushes text to the browser. It also works through most proxies and needs no custom protocol. The docs also mention an NDJSON response, so you can choose the format that suits your host.

## 83: What does the docs' note on backpressure mean for your server?

It means the server should only send as fast as the client reads. A slow phone connection should not force the server to buffer the whole answer in memory. Test long answers on a throttled connection before you ship.

## 84: How should you design abort handling end to end?

Create one `AbortController` per request on the server. Pass it to `chat()` and to `toServerSentEventsResponse()`. The client calls `stop()`, which closes the fetch. The server then stops the model run, so you do not pay for tokens nobody reads.

## 85: What is the risk of a long approval wait?

A tool that needs approval can wait for hours or days. The in-memory state is gone after a restart, and the browser may be closed. The docs say long approvals need an `interrupts` store, so the pending state survives the wait.

## 86: How would you isolate threads between tenants?

Store the owner ID with every thread. In the GET and POST handlers, check that the signed-in user owns the thread before reading or writing it. Never trust a thread ID from the request alone. This is the same rule as any multi-tenant data access.

## 87: Why is the placeholder ownsThread check a security issue?

The docs example returns `true` for every thread. If you ship it, any user who guesses a thread ID can read another user's chat. Replace it with a real ownership check tied to your session or auth system before going live.

## 88: When would you choose a database store over localStoragePersistence?

Choose a database when the chat must follow the user across devices, or when you need audit logs or admin access. Choose localStorage when the data is personal and must stay on one device. The trade-off is privacy and control against sync and backup.

## 89: Which databases and ORMs does the persistence layer support?

The docs list Postgres, MySQL, SQLite, MongoDB, Cloudflare D1, Redis, localStorage and IndexedDB as stores. They name Drizzle and Prisma as ORMs. Check the persistence docs for the exact adapter for your stack before you build one.

## 90: How do you handle a tool call that the model repeats forever?

Give each tool a clear description and a narrow output, so the model gets what it needs in one call. Use the abort controller to set a time limit on the run. Log tool calls per run so you can spot loops. Do not rely on the model to stop by itself.

## 91: What is the security risk of tool results?

Tool results go back into the model's context. If a web page or a database field contains instructions, the model may follow them. Treat tool output as untrusted input. Strip what you do not need, and keep dangerous actions behind needsApproval.

## 92: Why use needsApproval for destructive actions?

It puts a human between the model's choice and the side effect. The model can propose "delete this account", but the function runs only after a click. This is the main control for actions with money, email or data loss.

## 93: What risk comes with editedArgs in an approval?

Approval can let the user change the arguments before the tool runs. A change in the UI can make the call do something the model did not plan. Check the edited values on the server with the same schema before the function runs.

## 94: How do you tell a denial from a failure in the UI?

Check the `outcome` field. A denied call has `outcome: 'denied'`, even though its state is `'error'`. A real failure has a different outcome. Keep these two paths separate so you do not show "something went wrong" when the user said no.

## 95: Can you trust output from a client tool?

Not fully. The browser can be changed by the user or by a script. Validate the output against `outputSchema` on the server, which the library already does. Do not use the value for any decision that needs to be safe, such as a price or a permission.

## 96: What do approvalSchema and the typed payload give you?

They let the approval carry data beyond yes or no. The `approve` and `reject` keys can have their own schema, so the user can add a reason or a note. The server then reads a typed object instead of a loose string.

## 97: Scenario: a support bot needs to refund orders. How do you build it?

Make `lookupOrder` a server tool that reads the order and returns only the fields the model needs. Make `refundOrder` a server tool with `needsApproval: true`, so an agent must click approve. Persist the thread with an owner check, so one customer cannot read another customer's refund history.

## 98: Scenario: a long answer keeps running after the user closes the tab. What do you check?

Check that the route passes the abort controller to `chat()` and to `toServerSentEventsResponse()`. Check that the client actually closes the connection on unmount. Then check the logs for runs that still end after the tab closed.

## 99: Scenario: the chat works on your laptop but not on the staging server. What do you look at first?

Look at the environment variables first. `OPENAI_API_KEY` is read on the server, so a missing key on staging stops the run. Then check the URL in `fetchServerSentEvents()`, since a wrong path returns an empty stream. Check proxy settings last, because some proxies buffer SSE.

## 100: Scenario: a user reports that a reply stops halfway on mobile. What is your plan?

Look for `StreamTruncatedError` or a `RUN_ERROR` with `incomplete-stream` in your logs. If the stream is still running on the server, use resumable streams so the client can reconnect. Show the partial text and a retry button, and do not treat the reply as finished.

## 101: Scenario: you must swap the model provider for cost reasons. What changes?

Change the adapter import and the adapter call in the chat route. Keep the tool definitions, the client code and the persistence layer as they are. Then run your evals, since tool calling and answer style vary by model.

## 102: What is the trade-off of using OpenRouter as a single gateway?

You gain one key, one API and easy model switching. You also add one more hop and one more party that sees your prompts. Review the provider's data policy and the latency before you route user traffic through it.

## 103: Why does the same messages array matter across requests?

The model has no memory of its own. Each request must include the history the model needs. If you drop old messages, answers lose context. If you keep too many, cost grows. Compaction and memory packages address that trade-off.

## 104: What might @tanstack/ai-compaction be for?

From its name, it likely shortens long conversation history so requests stay small. Read its README before you use it, since the exact behavior and options are in the package docs and not in this file. Test it on long threads to check that answers stay accurate.

## 105: How would you test a route that calls chat()?

Mock the adapter at the boundary, so no real model call happens in tests. Feed a fixed set of chunks and check that your route returns the right SSE body. Add one live test in a separate suite to confirm the real provider still works.

## 106: How do you test a client that uses useChat?

Render the component with a fake connection that replays recorded chunks. Check that the messages update, that `isLoading` returns to `false` at the end and that `stop()` ends the stream. Keep these tests independent of the network.

## 107: What do you check before calling sendMessage while isLoading is true?

Decide what the UI should do with the second message. You can queue it, block it or cancel the first run. Do not assume the library handles overlap for you, since that policy belongs in your product design.

## 108: How can a heavy onChunk handler hurt the UI?

`onChunk` runs for every chunk, so a slow handler runs many times per second. It can make typing and scrolling feel slow. Keep the handler small and update state in batches if you need heavy work.

## 109: How do the server and the browser agree on thread state?

They both use `threadId`, and the browser sends the messages each time. The server rebuilds the run from that input. If the two sides disagree, for example after a stale tab, the answer may use old context. Reload the thread from the server when you see a mismatch.

## 110: What is the risk of two tool definitions with the same name?

The client looks up a `.client()` function by the tool name. A duplicate name can call the wrong function or none at all. Use clear, unique names, and keep a shared list of names in one file.

## 111: Why keep the tool implementation separate from the definition?

The definition is shared. The server needs it so the model knows the tool. The implementation can differ, with `.server()` on the server and `.client()` in the browser. Keeping the two apart stops secrets from leaking into the browser bundle.

## 112: How does TanStack AI fit with TanStack Start, Router and Query?

TanStack Start and Router can host the chat route and the page. TanStack Query can cache non-chat data that tools fetch. TanStack AI handles the model loop and the stream. The pieces are separate, so you can use only the ones you need.

## 113: Why does the core package list @opentelemetry/api as a peer dependency?

The peer range is `>=1.9.0`, so your app must install a compatible version. This lets traces from the library join your app's existing tracing. Pin the OpenTelemetry version in your app so the library and your code use the same API.

## 114: What should you check when you upgrade across @tanstack/ai packages?

Keep the core package and the adapter, client and React packages on matching versions. Read the changelog for renamed options, especially around tools, approvals and persistence. Run the chat tests, since an approval flow can break without a type error.

## 115: How would you pick between TanStack AI and another AI SDK?

Ask what your stack already uses, which providers you need, and how much you care about types across the server and client. Check the features you need against the docs, such as approvals, persistence and resumable streams. Run a small spike on your real use case before you commit.

## 116: How do you choose between a memory backend and a database?

A memory backend such as Redis or mem0 is built for recalling facts across conversations. A database is the source of truth for the transcript and business data. Use both when you need recall plus an audit trail, and keep the two stores clearly separate.

## 117: What is a risk of running model-written code in your app process?

Generated code can read files, secrets and the network. If it runs in your process, a single bad answer can leak data or crash the server. Run it in a sandbox, with no secrets and limited network access. This is why the repo offers a separate sandbox package.

## 118: Walk through what happens from a button click to the first token on screen.

The user clicks send, and `sendMessage` posts the message list to the chat route. The route calls `chat()` with an adapter, which opens a model run. The first text chunk is written as an SSE event. The browser reads it, updates `messages` and React renders the new text.

## 119: What would you check in a code review of a TanStack AI feature?

Check that adapters and API keys stay on the server. Check that every side-effect tool has `needsApproval` or a good reason not to. Check the thread ownership, the abort wiring and the handling of `StreamTruncatedError`. Check that the tool output is small and free of secrets.

## 120: What would you check before shipping TanStack AI to production?

Confirm the package versions are pinned and match. Replace the memory persistence and memory stream with shared stores. Add a real thread ownership check. Test a cancel, a dropped connection and a denied approval. Set a budget for tokens and watch the cost per run.
