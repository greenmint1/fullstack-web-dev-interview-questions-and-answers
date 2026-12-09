# Context Engineering Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. Context engineering is the work of deciding what goes into a model's context window on each turn, including the system prompt, tool definitions, retrieved documents, tool results, memory and message history. The answers follow Anthropic's guidance on effective context engineering for AI agents and the Claude API features for context management (context editing, compaction and the memory tool).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is context engineering?](#1-what-is-context-engineering)
- [2: How is context engineering different from prompt engineering?](#2-how-is-context-engineering-different-from-prompt-engineering)
- [3: What is a context window?](#3-what-is-a-context-window)
- [4: What is a token?](#4-what-is-a-token)
- [5: What goes into the context of a chat model request?](#5-what-goes-into-the-context-of-a-chat-model-request)
- [6: What is a system prompt?](#6-what-is-a-system-prompt)
- [7: What is the message history?](#7-what-is-the-message-history)
- [8: What is a tool result?](#8-what-is-a-tool-result)
- [9: Why does the size of a tool result matter?](#9-why-does-the-size-of-a-tool-result-matter)
- [10: What is context rot?](#10-what-is-context-rot)
- [11: What is retrieval in the context of an LLM app?](#11-what-is-retrieval-in-the-context-of-an-llm-app)
- [12: What is memory in an LLM app?](#12-what-is-memory-in-an-llm-app)
- [13: What is compaction?](#13-what-is-compaction)
- [14: What is a sub-agent?](#14-what-is-a-sub-agent)
- [15: What is just-in-time retrieval?](#15-what-is-just-in-time-retrieval)
- [16: What is the difference between pre-loading and just-in-time loading?](#16-what-is-the-difference-between-pre-loading-and-just-in-time-loading)
- [17: What is a few-shot example?](#17-what-is-a-few-shot-example)
- [18: Why should you avoid putting too many rules in a system prompt?](#18-why-should-you-avoid-putting-too-many-rules-in-a-system-prompt)
- [19: What is an output format instruction?](#19-what-is-an-output-format-instruction)
- [20: What is a tool definition?](#20-what-is-a-tool-definition)
- [21: Why do tool descriptions matter for context?](#21-why-do-tool-descriptions-matter-for-context)
- [22: What is a context budget?](#22-what-is-a-context-budget)
- [23: How can you count tokens in a request before you send it?](#23-how-can-you-count-tokens-in-a-request-before-you-send-it)
- [24: Why is the first part of the context often cached?](#24-why-is-the-first-part-of-the-context-often-cached)
- [25: What is the most common mistake beginners make with context?](#25-what-is-the-most-common-mistake-beginners-make-with-context)
- [26: What is the lost in the middle effect?](#26-what-is-the-lost-in-the-middle-effect)
- [27: What is a scratchpad in an agent?](#27-what-is-a-scratchpad-in-an-agent)
- [28: How do you keep a long conversation from growing without limit?](#28-how-do-you-keep-a-long-conversation-from-growing-without-limit)
- [29: What is a sliding window of messages?](#29-what-is-a-sliding-window-of-messages)
- [30: What is retrieval augmented generation?](#30-what-is-retrieval-augmented-generation)
- [31: What is a chunk in a RAG system?](#31-what-is-a-chunk-in-a-rag-system)
- [32: What is a vector embedding?](#32-what-is-a-vector-embedding)
- [33: Why would you limit how many retrieved chunks you add to the context?](#33-why-would-you-limit-how-many-retrieved-chunks-you-add-to-the-context)
- [34: What is a tool call in an LLM request?](#34-what-is-a-tool-call-in-an-llm-request)
- [35: What is a tool result message?](#35-what-is-a-tool-result-message)
- [36: Why should a tool return an error message that the model can read?](#36-why-should-a-tool-return-an-error-message-that-the-model-can-read)
- [37: What is structured note-taking?](#37-what-is-structured-note-taking)
- [38: What is a memory file in an agent?](#38-what-is-a-memory-file-in-an-agent)
- [39: What is the difference between short-term and long-term memory in an LLM app?](#39-what-is-the-difference-between-short-term-and-long-term-memory-in-an-llm-app)
- [40: What is a context editing strategy?](#40-what-is-a-context-editing-strategy)
- [41: What does clearing old tool results mean?](#41-what-does-clearing-old-tool-results-mean)
- [42: What is a prompt template?](#42-what-is-a-prompt-template)
- [43: Why should the model be told to say when it does not know?](#43-why-should-the-model-be-told-to-say-when-it-does-not-know)
- [44: What is grounding in the context of an LLM?](#44-what-is-grounding-in-the-context-of-an-llm)
- [45: What is a context window overflow?](#45-what-is-a-context-window-overflow)
- [46: What is a summary of earlier messages?](#46-what-is-a-summary-of-earlier-messages)
- [47: How do you decide what to keep when you compact a conversation?](#47-how-do-you-decide-what-to-keep-when-you-compact-a-conversation)
- [48: What is a multi-turn conversation in terms of context?](#48-what-is-a-multi-turn-conversation-in-terms-of-context)
- [49: What is a role in a chat message?](#49-what-is-a-role-in-a-chat-message)
- [50: Why is it useful to separate instructions from data in the context?](#50-why-is-it-useful-to-separate-instructions-from-data-in-the-context)

### Moderate Questions (51-100)

- [51: How do you decide the order of sections in a system prompt?](#51-how-do-you-decide-the-order-of-sections-in-a-system-prompt)
- [52: How do you keep tool definitions from using too many tokens?](#52-how-do-you-keep-tool-definitions-from-using-too-many-tokens)
- [53: What is tool selection in a large tool set?](#53-what-is-tool-selection-in-a-large-tool-set)
- [54: How do you handle a long search result before it reaches the model?](#54-how-do-you-handle-a-long-search-result-before-it-reaches-the-model)
- [55: What is a good way to format retrieved passages in the context?](#55-what-is-a-good-way-to-format-retrieved-passages-in-the-context)
- [56: What is the trade-off between a large chunk size and a small chunk size in RAG?](#56-what-is-the-trade-off-between-a-large-chunk-size-and-a-small-chunk-size-in-rag)
- [57: What is overlap between chunks?](#57-what-is-overlap-between-chunks)
- [58: What is hybrid search in retrieval?](#58-what-is-hybrid-search-in-retrieval)
- [59: What is reranking?](#59-what-is-reranking)
- [60: Why should you test retrieval separately from generation?](#60-why-should-you-test-retrieval-separately-from-generation)
- [61: What is a context-aware tool result?](#61-what-is-a-context-aware-tool-result)
- [62: How do you deal with a tool that returns a very large file?](#62-how-do-you-deal-with-a-tool-that-returns-a-very-large-file)
- [63: What is progressive disclosure in context design?](#63-what-is-progressive-disclosure-in-context-design)
- [64: What is the context editing feature in the Claude API?](#64-what-is-the-context-editing-feature-in-the-claude-api)
- [65: What is server-side compaction?](#65-what-is-server-side-compaction)
- [66: How is compaction different from clearing tool results?](#66-how-is-compaction-different-from-clearing-tool-results)
- [67: What is the memory tool in the Claude API?](#67-what-is-the-memory-tool-in-the-claude-api)
- [68: Why would you use a memory file instead of a longer context window?](#68-why-would-you-use-a-memory-file-instead-of-a-longer-context-window)
- [69: How do you stop an agent from saving bad or outdated memory?](#69-how-do-you-stop-an-agent-from-saving-bad-or-outdated-memory)
- [70: What is a sub-agent and when should you use one?](#70-what-is-a-sub-agent-and-when-should-you-use-one)
- [71: What is the cost of using sub-agents?](#71-what-is-the-cost-of-using-sub-agents)
- [72: How should a sub-agent report back to the main agent?](#72-how-should-a-sub-agent-report-back-to-the-main-agent)
- [73: What is a handoff note?](#73-what-is-a-handoff-note)
- [74: How do you tell whether the context is hurting answer quality?](#74-how-do-you-tell-whether-the-context-is-hurting-answer-quality)
- [75: What is a golden set in context testing?](#75-what-is-a-golden-set-in-context-testing)
- [76: How do you put a retrieved document into a Node.js prompt safely?](#76-how-do-you-put-a-retrieved-document-into-a-nodejs-prompt-safely)
- [77: How do you build a context from several sources in Node.js?](#77-how-do-you-build-a-context-from-several-sources-in-nodejs)
- [78: What is the risk of tool results that contain instructions?](#78-what-is-the-risk-of-tool-results-that-contain-instructions)
- [79: How do you handle conflicting facts in retrieved passages?](#79-how-do-you-handle-conflicting-facts-in-retrieved-passages)
- [80: What is a context anchor?](#80-what-is-a-context-anchor)
- [81: How do you keep the agent focused on the current step in a long task?](#81-how-do-you-keep-the-agent-focused-on-the-current-step-in-a-long-task)
- [82: What is the effect of putting a question at the end of the context?](#82-what-is-the-effect-of-putting-a-question-at-the-end-of-the-context)
- [83: How do you measure how much of the context window you use?](#83-how-do-you-measure-how-much-of-the-context-window-you-use)
- [84: What is a cache breakpoint in prompt caching?](#84-what-is-a-cache-breakpoint-in-prompt-caching)
- [85: Why does changing the system prompt break the cache?](#85-why-does-changing-the-system-prompt-break-the-cache)
- [86: How do you use the Node.js SDK to set a cache breakpoint on a system prompt?](#86-how-do-you-use-the-nodejs-sdk-to-set-a-cache-breakpoint-on-a-system-prompt)
- [87: What is the difference between a system prompt and a user message for instructions?](#87-what-is-the-difference-between-a-system-prompt-and-a-user-message-for-instructions)
- [88: How do you handle a user who pastes a very long document into the chat?](#88-how-do-you-handle-a-user-who-pastes-a-very-long-document-into-the-chat)
- [89: What is the difference between summary memory and a raw log of messages?](#89-what-is-the-difference-between-summary-memory-and-a-raw-log-of-messages)
- [90: How do you keep a compacted summary accurate?](#90-how-do-you-keep-a-compacted-summary-accurate)
- [91: What is an eval for compaction?](#91-what-is-an-eval-for-compaction)
- [92: How do you choose a model for a sub-agent task?](#92-how-do-you-choose-a-model-for-a-sub-agent-task)
- [93: How do you pass state between agents without copying the whole context?](#93-how-do-you-pass-state-between-agents-without-copying-the-whole-context)
- [94: What is a context leak between agents?](#94-what-is-a-context-leak-between-agents)
- [95: What is the risk of putting secrets in the context?](#95-what-is-the-risk-of-putting-secrets-in-the-context)
- [96: How do you handle personal data in retrieved context?](#96-how-do-you-handle-personal-data-in-retrieved-context)
- [97: What is the effect of a long system prompt on latency?](#97-what-is-the-effect-of-a-long-system-prompt-on-latency)
- [98: How do you test that the model follows the output format in the context?](#98-how-do-you-test-that-the-model-follows-the-output-format-in-the-context)
- [99: What is a fallback when a tool is unavailable during a task?](#99-what-is-a-fallback-when-a-tool-is-unavailable-during-a-task)
- [100: What is the most important trade-off in context engineering?](#100-what-is-the-most-important-trade-off-in-context-engineering)

### Advanced Questions (101-150)

- [101: How does attention behave as the context grows, and why does that matter for design?](#101-how-does-attention-behave-as-the-context-grows-and-why-does-that-matter-for-design)
- [102: How do you measure context rot in a real product?](#102-how-do-you-measure-context-rot-in-a-real-product)
- [103: What is the effect of irrelevant content in the context on reasoning?](#103-what-is-the-effect-of-irrelevant-content-in-the-context-on-reasoning)
- [104: How would you design the retrieval step for a support bot with thousands of articles?](#104-how-would-you-design-the-retrieval-step-for-a-support-bot-with-thousands-of-articles)
- [105: How do you design a context pipeline that stays within a fixed budget?](#105-how-do-you-design-a-context-pipeline-that-stays-within-a-fixed-budget)
- [106: What is a recency bias problem in long agent runs?](#106-what-is-a-recency-bias-problem-in-long-agent-runs)
- [107: How would you design a summarization policy for a long agent session?](#107-how-would-you-design-a-summarization-policy-for-a-long-agent-session)
- [108: What is the risk of recursive summarization?](#108-what-is-the-risk-of-recursive-summarization)
- [109: How do you design a memory system that does not grow forever?](#109-how-do-you-design-a-memory-system-that-does-not-grow-forever)
- [110: How do you handle contradictions between old memory and new user statements?](#110-how-do-you-handle-contradictions-between-old-memory-and-new-user-statements)
- [111: What is the trade-off of pre-loading all tools versus loading them on demand?](#111-what-is-the-trade-off-of-pre-loading-all-tools-versus-loading-them-on-demand)
- [112: How do you design tool outputs for a token-efficient agent?](#112-how-do-you-design-tool-outputs-for-a-token-efficient-agent)
- [113: What is an agent harness and how does it relate to context?](#113-what-is-an-agent-harness-and-how-does-it-relate-to-context)
- [114: How would you design a context strategy for a coding agent on a large repository?](#114-how-would-you-design-a-context-strategy-for-a-coding-agent-on-a-large-repository)
- [115: How do you keep a sub-agent from repeating the work of the main agent?](#115-how-do-you-keep-a-sub-agent-from-repeating-the-work-of-the-main-agent)
- [116: What is the failure mode of a sub-agent that returns too much text?](#116-what-is-the-failure-mode-of-a-sub-agent-that-returns-too-much-text)
- [117: How would you handle a conflict between a system prompt rule and a retrieved document?](#117-how-would-you-handle-a-conflict-between-a-system-prompt-rule-and-a-retrieved-document)
- [118: What is the risk of compaction dropping a safety rule?](#118-what-is-the-risk-of-compaction-dropping-a-safety-rule)
- [119: How do you evaluate a context engineering change before shipping it?](#119-how-do-you-evaluate-a-context-engineering-change-before-shipping-it)
- [120: How do you detect that a retrieved passage is stale or wrong?](#120-how-do-you-detect-that-a-retrieved-passage-is-stale-or-wrong)
- [121: What is the effect of very long tool outputs on cost in a multi-turn agent?](#121-what-is-the-effect-of-very-long-tool-outputs-on-cost-in-a-multi-turn-agent)
- [122: How would you design a context budget for a chat product with a fixed price per user?](#122-how-would-you-design-a-context-budget-for-a-chat-product-with-a-fixed-price-per-user)
- [123: What is the purpose of a context inspector in production?](#123-what-is-the-purpose-of-a-context-inspector-in-production)
- [124: How do you handle a model that ignores the context and answers from memory?](#124-how-do-you-handle-a-model-that-ignores-the-context-and-answers-from-memory)
- [125: What is a pinned block in the context?](#125-what-is-a-pinned-block-in-the-context)
- [126: How would you design the context for a multi-tenant app?](#126-how-would-you-design-the-context-for-a-multi-tenant-app)
- [127: What is the role of a context schema?](#127-what-is-the-role-of-a-context-schema)
- [128: How do you design a context that spans several model calls in a pipeline?](#128-how-do-you-design-a-context-that-spans-several-model-calls-in-a-pipeline)
- [129: What is the difference between prompt caching and a retrieval cache?](#129-what-is-the-difference-between-prompt-caching-and-a-retrieval-cache)
- [130: What is a failure in context engineering that looks like a model failure?](#130-what-is-a-failure-in-context-engineering-that-looks-like-a-model-failure)
- [131: How do you handle a large number of files in a coding agent without filling the window?](#131-how-do-you-handle-a-large-number-of-files-in-a-coding-agent-without-filling-the-window)
- [132: What is a good approach to test a memory tool workflow?](#132-what-is-a-good-approach-to-test-a-memory-tool-workflow)
- [133: How does the choice of output length affect context design?](#133-how-does-the-choice-of-output-length-affect-context-design)
- [134: What is a reasoning trace in the context and should it be kept?](#134-what-is-a-reasoning-trace-in-the-context-and-should-it-be-kept)
- [135: How do you design context for a voice assistant with tight latency?](#135-how-do-you-design-context-for-a-voice-assistant-with-tight-latency)
- [136: How do you choose between a long context and retrieval for a fixed document set?](#136-how-do-you-choose-between-a-long-context-and-retrieval-for-a-fixed-document-set)
- [137: What is the risk of relying on the context window size alone for correctness?](#137-what-is-the-risk-of-relying-on-the-context-window-size-alone-for-correctness)
- [138: How would you audit the context sent for a regulated decision, such as a loan check?](#138-how-would-you-audit-the-context-sent-for-a-regulated-decision-such-as-a-loan-check)
- [139: What is the effect of temperature on context-dependent answers?](#139-what-is-the-effect-of-temperature-on-context-dependent-answers)
- [140: How do you design a summary that keeps numbers and IDs exact?](#140-how-do-you-design-a-summary-that-keeps-numbers-and-ids-exact)
- [141: How do you handle a sub-agent that is stuck in a loop?](#141-how-do-you-handle-a-sub-agent-that-is-stuck-in-a-loop)
- [142: What is the role of the output schema in the context?](#142-what-is-the-role-of-the-output-schema-in-the-context)
- [143: What does it mean to treat context as a cache of the agent's state?](#143-what-does-it-mean-to-treat-context-as-a-cache-of-the-agents-state)
- [144: How would you design context for an agent that works over several days?](#144-how-would-you-design-context-for-an-agent-that-works-over-several-days)
- [145: How do you reduce the risk of the model copying private data from one user into another user's answer?](#145-how-do-you-reduce-the-risk-of-the-model-copying-private-data-from-one-user-into-another-users-answer)
- [146: What is the difference between a context window limit and a rate limit?](#146-what-is-the-difference-between-a-context-window-limit-and-a-rate-limit)
- [147: How do you decide when to stop adding context to a prompt?](#147-how-do-you-decide-when-to-stop-adding-context-to-a-prompt)
- [148: How do you explain context engineering to a product manager?](#148-how-do-you-explain-context-engineering-to-a-product-manager)
- [149: What are the signs that a context design is overbuilt?](#149-what-are-the-signs-that-a-context-design-is-overbuilt)
- [150: How would you design a context engineering plan for a new AI feature from scratch?](#150-how-would-you-design-a-context-engineering-plan-for-a-new-ai-feature-from-scratch)

---

# Easy Questions (1-50)

## 1: What is context engineering?

Context engineering is the practice of deciding what a language model sees on each turn. The context includes the system prompt, tool definitions, examples, retrieved documents, tool results, memory and the message history. The goal is to give the model the smallest set of tokens that still gives the right answer.

## 2: How is context engineering different from prompt engineering?

Prompt engineering focuses on wording one instruction well. Context engineering covers the whole set of tokens the model sees across many turns, including data that is loaded, removed or summarized along the way. A prompt is one part of the context.

## 3: What is a context window?

The context window is the maximum number of tokens a model can read in one request. It holds the input and the output that the model produces in that call. A larger window gives more room, but it does not mean every token is used well.

## 4: What is a token?

A token is a small unit of text that the model reads and writes. A token is often a whole short word or a part of a longer word. Token counts decide cost, speed and whether the request fits in the context window.

## 5: What goes into the context of a chat model request?

The context usually has the system prompt, the tool definitions, the earlier user and assistant messages, any tool calls and tool results, and the newest user message. Some apps also add retrieved documents or memory notes. Each of these parts takes space in the window.

## 6: What is a system prompt?

The system prompt is the set of instructions that sets the model's role, rules and style for the whole conversation. It is sent with each request. Keep it clear and short, and put the rules that apply to every turn there.

## 7: What is the message history?

The message history is the list of earlier messages between the user and the model. It lets the model remember what was said before. Every turn adds to it, so long chats grow in size and cost.

## 8: What is a tool result?

A tool result is the data that a tool returns to the model after the model calls it. For example, a search tool returns a list of pages and a database tool returns rows. The result goes into the context, so its size affects the rest of the conversation.

## 9: Why does the size of a tool result matter?

A large tool result fills the context window and pushes out other useful content. It also makes the model slower and more costly on every later turn. Return only the fields the model needs, and trim long text before you send it back.

## 10: What is context rot?

Context rot is the drop in accuracy that happens as the context fills with more tokens. The model may miss facts that are in the context, or mix up details from different parts. More tokens do not always mean better answers.

## 11: What is retrieval in the context of an LLM app?

Retrieval means finding the pieces of stored data that are relevant to the user's question and placing them in the context. Common sources are documents, databases and search indexes. The model then answers from the retrieved text.

## 12: What is memory in an LLM app?

Memory is information the app keeps outside the context window and loads again later. It can be a user preference, a summary of past sessions or a file of notes. Memory lets the model act on facts that were in an earlier conversation.

## 13: What is compaction?

Compaction is the act of summarizing a long conversation and starting a new context with that summary. It lets an agent keep working after the history gets too big. The summary should keep the details that the next steps need.

## 14: What is a sub-agent?

A sub-agent is a separate model run that handles one focused task with its own context window. It returns a short result to the main agent. This keeps the main context small and clean.

## 15: What is just-in-time retrieval?

Just-in-time retrieval means the agent keeps references such as file paths, URLs or saved queries. It loads the actual data only when it needs it, using a tool call. This keeps the context small until the data is useful.

## 16: What is the difference between pre-loading and just-in-time loading?

Pre-loading puts all the data that might be needed into the context at the start. Just-in-time loading waits and fetches data during the task. Pre-loading is faster per turn and simpler, but it wastes space. Just-in-time loading saves space but needs good guidance so the agent knows where to look.

## 17: What is a few-shot example?

A few-shot example is a short sample of an input and the output you want, placed in the prompt. The model copies the pattern from the examples. Use a few examples that cover the common cases and the tricky ones.

## 18: Why should you avoid putting too many rules in a system prompt?

Each rule takes tokens and competes for the model's attention. When the list is too long, the model may skip or mix up rules. Keep only the rules that matter, and move task-specific rules to the place where they are needed.

## 19: What is an output format instruction?

An output format instruction tells the model the shape of its answer, such as JSON with named fields or a short list. It makes the answer easier to parse in code. Some APIs also accept a schema that enforces the format.

## 20: What is a tool definition?

A tool definition is the name, description and input schema of a tool that the model can call. The model reads these definitions as part of the context. Clear names and clear descriptions help the model choose the right tool.

## 21: Why do tool descriptions matter for context?

The model decides when and how to call a tool based on its description. A vague description leads to wrong calls and wasted turns. Write the description so that a person who reads it would know when to use the tool.

## 22: What is a context budget?

A context budget is the number of tokens you allow for each part of the context, such as the system prompt, retrieved data and history. Setting a budget helps you keep the request inside the window and keeps costs in check. It also forces you to pick what matters most.

## 23: How can you count tokens in a request before you send it?

Many model providers offer a token counting endpoint or a tokenizer library. You count the tokens of the messages, tools and system prompt before you send the request. The count tells you whether the request fits and how much it will cost.

Example with a rough estimate in JavaScript:

```javascript
// A rough estimate: about 4 characters per token in English text.
function estimateTokens(text) {
  return Math.ceil(text.length / 4);
}

const systemPrompt = "You are a helpful support agent.";
console.log(estimateTokens(systemPrompt)); // about 8
```

For exact counts, use the token counting feature of your model provider.

## 24: Why is the first part of the context often cached?

Providers can cache the start of a prompt when it repeats across requests. A stable system prompt and stable tool definitions at the top make the cache hit more often. Changing the start of the prompt on each turn makes the cache miss and costs more.

## 25: What is the most common mistake beginners make with context?

The most common mistake is adding everything and hoping the model finds what it needs. This fills the window with noise and makes answers worse. The better habit is to include only what the next step needs and to check the output for missed facts.

## 26: What is the lost in the middle effect?

The lost in the middle effect is the tendency of a model to use facts at the start and end of a long context better than facts in the middle. It is a known pattern in long prompts. Put the most important facts near the start or the end, and do not bury them in a long block.

## 27: What is a scratchpad in an agent?

A scratchpad is a place where the agent writes its working notes, such as a plan or a list of open items. It can be a field in the context or a file on disk. The notes help the agent keep track of progress on a long task.

## 28: How do you keep a long conversation from growing without limit?

You can drop old messages, summarize them, or keep only the last few turns plus a summary. Some apps also clear old tool results once they are no longer needed. The choice depends on what the next turns still need.

## 29: What is a sliding window of messages?

A sliding window keeps only the most recent messages in the context and drops the older ones. It is simple to build and keeps the size stable. The downside is that the model forgets facts from earlier turns unless you save them somewhere else.

Example in JavaScript:

```javascript
// Keep the system prompt and only the last N messages.
function slideWindow(messages, maxMessages = 20) {
  if (messages.length <= maxMessages) return messages;
  return messages.slice(-maxMessages);
}
```

## 30: What is retrieval augmented generation?

Retrieval augmented generation, often called RAG, is a pattern where the app searches a store of documents, picks the best matches and adds them to the prompt. The model then writes its answer based on those passages. It lets the model use data it was not trained on.

## 31: What is a chunk in a RAG system?

A chunk is a piece of a document that is stored and retrieved as one unit. Chunks are usually a few paragraphs long. Chunk size matters because small chunks lose context and large chunks waste the window.

## 32: What is a vector embedding?

A vector embedding is a list of numbers that represents the meaning of a piece of text. Texts with similar meaning have embeddings that are close to each other. Search systems use this closeness to find relevant chunks.

## 33: Why would you limit how many retrieved chunks you add to the context?

Each extra chunk uses tokens and can add noise. Too many chunks may hide the one that answers the question. Start with a small number of high-quality chunks and raise it only if the answers show a gap.

## 34: What is a tool call in an LLM request?

A tool call is the model's request to run one of the tools that the app has defined. The model sends the tool name and arguments, the app runs the tool, and the result goes back to the model as a new message. This loop repeats until the model gives a final answer.

## 35: What is a tool result message?

It is a message that carries the output of a tool call back to the model. It must match the tool call it answers. The model reads the result as part of the context on the next turn.

## 36: Why should a tool return an error message that the model can read?

A clear error message lets the model correct its next call. A message like "file not found, check the path" is more useful than a stack trace. Short and clear errors also use fewer tokens.

## 37: What is structured note-taking?

Structured note-taking is when an agent writes key facts and progress to a file or store outside the context window. It reads those notes back in later sessions. This keeps the important state alive after the context is cleared or compacted.

## 38: What is a memory file in an agent?

A memory file is a plain text or markdown file that holds facts the agent should keep, such as project rules or user preferences. The agent reads it at the start of a task. Keep the file short so it does not take up too much of the window.

## 39: What is the difference between short-term and long-term memory in an LLM app?

Short-term memory is the content inside the current context window, such as the recent messages. Long-term memory is stored outside the window and loaded when it is needed. Context engineering decides what moves between the two.

## 40: What is a context editing strategy?

Context editing is a method that removes or replaces parts of the context on a schedule or when a threshold is reached. A common example is clearing old tool results. The goal is to free space while keeping the recent and useful parts.

## 41: What does clearing old tool results mean?

It means replacing the body of old tool results with a short placeholder, while keeping the record that the tool was called. The model still knows what happened, but the large output no longer uses space. This is often the safest first step to reduce context size.

## 42: What is a prompt template?

A prompt template is a string with placeholders that the app fills in at runtime with user input, retrieved text or other data. It keeps the fixed instructions in one place and the variable data in another. This makes prompts easier to test and reuse.

Example in JavaScript:

```javascript
const template = (question, passages) => `
You answer questions using only the passages below.

Passages:
${passages.map((p, i) => `[${i + 1}] ${p}`).join("\n")}

Question: ${question}
`;

console.log(
  template("What is the refund period?", ["Refunds are allowed for 30 days."]),
);
```

## 43: Why should the model be told to say when it does not know?

If the model is not told to admit uncertainty, it may invent an answer. Adding an instruction such as "say you do not know if the passages do not contain the answer" reduces made up facts. This is a simple context rule with a large effect on trust.

## 44: What is grounding in the context of an LLM?

Grounding means the answer is based on text that the app supplied, such as retrieved passages or tool results. A grounded answer can point back to the source. Grounding is a main goal of context engineering in RAG apps.

## 45: What is a context window overflow?

A context window overflow happens when the request has more tokens than the model can accept. The provider rejects the request or the app has to cut content. The app needs a plan for this case, such as trimming old messages or summarizing.

## 46: What is a summary of earlier messages?

A summary is a short text that holds the key facts, decisions and open items from earlier turns. It replaces the full messages in the context. A good summary keeps names, numbers, file paths and what the user still wants.

## 47: How do you decide what to keep when you compact a conversation?

Keep the facts the next steps need, such as the goal, the constraints, the decisions made, the open tasks and the exact file paths or IDs. Drop the raw tool output that is already used. Test the summary by asking the model to continue the task and checking for missed details.

## 48: What is a multi-turn conversation in terms of context?

A multi-turn conversation is a chat where each new request includes the earlier turns. The model sees all of the history again each time. This is why long chats cost more over time.

## 49: What is a role in a chat message?

A role labels who wrote a message, such as the system, the user, the assistant or a tool. The role tells the model how to treat the text. Keeping the roles correct helps the model follow the instructions in the right way.

## 50: Why is it useful to separate instructions from data in the context?

Separating instructions from data makes it harder for data to override the rules. For example, a retrieved web page might contain text that looks like an instruction. Wrap data in clear tags or a labeled block, and tell the model to treat it as data only.

# Moderate Questions (51-100)

## 51: How do you decide the order of sections in a system prompt?

Put the stable parts first, such as the role, the core rules and the output format. Put the parts that change often, such as the current date or user profile, after them. Stable text at the top works better with prompt caching, and it is easier for people to read.

## 52: How do you keep tool definitions from using too many tokens?

Give each tool a short name and a clear one or two sentence description. Remove parameters the model does not need and keep the schema small. If an app has many tools, load only the tools that a task needs for that step.

## 53: What is tool selection in a large tool set?

Tool selection means choosing which tools to show the model for a given step. Showing forty tools on every turn fills the context and makes the choice harder. Group tools by task, or use a search step that finds the right tool first.

## 54: How do you handle a long search result before it reaches the model?

Trim each result to the fields that matter, such as title, URL and a short snippet. Cap the number of results and the length of each one. You can also sort results by relevance so the most useful ones come first.

## 55: What is a good way to format retrieved passages in the context?

Label each passage with its source, such as a title and a URL or an ID, and separate passages clearly. The model can then cite the source in its answer. Keep the labels short so they do not take many tokens.

## 56: What is the trade-off between a large chunk size and a small chunk size in RAG?

Large chunks keep more context around a fact, but they use more tokens and may hold unrelated text. Small chunks are precise, but they may lose the surrounding meaning. Many teams test a few sizes on real questions and pick the one with the best answers.

## 57: What is overlap between chunks?

Overlap means that the end of one chunk repeats the start of the next. It helps when a fact is split across a chunk boundary. The cost is more stored text and a little more duplication in the results.

## 58: What is hybrid search in retrieval?

Hybrid search combines keyword search, such as BM25, with vector search. Keyword search finds exact terms like product codes, and vector search finds similar meanings. Combining the two often gives better passages for the context than either alone.

## 59: What is reranking?

Reranking takes a first set of retrieved passages and scores them again with a stronger model. The top few are then placed in the context. It spends extra work to send fewer and better passages to the model.

## 60: Why should you test retrieval separately from generation?

If the answer is wrong, the cause may be the retrieval step or the model step. Testing retrieval alone shows whether the right passages were found. If they were not, changing the prompt will not fix the answer.

## 61: What is a context-aware tool result?

A context-aware tool result is one that the tool shapes for the model's next step. For example, a file tool can return only the lines around a match, not the whole file. This keeps the context focused and cheap.

## 62: How do you deal with a tool that returns a very large file?

Give the tool a way to return a page or a range, and let the model ask for more if it needs it. You can also save the full output to a file and return only a summary plus the path. The model can then read the parts it needs.

## 63: What is progressive disclosure in context design?

Progressive disclosure means the model starts with a short overview and gets more detail only when it asks for it. It might start with a list of document titles and open one when needed. This keeps the first context small and still lets the model go deep.

## 64: What is the context editing feature in the Claude API?

Context editing is an API feature that clears old tool results or tool uses when the context grows past a threshold. You turn it on with the context_management field of the Messages request. It is one of the tools for keeping long agent runs within the window.

## 65: What is server-side compaction?

Server-side compaction is an API feature where the provider summarizes earlier parts of a long conversation and keeps the summary in place of the old messages. The app does not have to write the summary code itself. It is useful for long agent runs that would otherwise hit the window limit.

## 66: How is compaction different from clearing tool results?

Clearing removes old tool output and keeps the rest of the messages as they are. Compaction replaces a large part of the history with a summary. Clearing is lighter and loses less detail in the message flow, while compaction frees more space.

## 67: What is the memory tool in the Claude API?

The memory tool lets the model write and read files in a memory directory that the app controls. The model uses it to save facts across sessions, outside the context window. The app runs the file operations and decides where the storage lives.

## 68: Why would you use a memory file instead of a longer context window?

A longer window costs more on every turn and still suffers from context rot. A memory file stores only what the agent decided to keep, and the agent loads it when needed. This is often cheaper and clearer for long projects.

## 69: How do you stop an agent from saving bad or outdated memory?

Give memory entries a date and a source. Let the user review or delete them, and add rules about what the agent may save. Check memory at the start of each session when the facts matter.

## 70: What is a sub-agent and when should you use one?

A sub-agent is a separate run with its own context window and a focused job, such as searching a large codebase. Use one when a task produces a lot of intermediate output that the main agent does not need. The sub-agent returns only a short summary.

## 71: What is the cost of using sub-agents?

Each sub-agent run uses its own tokens, and the setup adds calls and latency. The gain is a cleaner main context, not fewer total tokens. Use sub-agents for work that is large and separable, not for small steps.

## 72: How should a sub-agent report back to the main agent?

The sub-agent should return a short result with the key findings, the file paths or IDs it used, and any open questions. The main agent does not need the full transcript. A tight report keeps the main context useful.

## 73: What is a handoff note?

A handoff note is a short file or message that records the goal, the state of the work, the decisions made and the next steps. It lets a new session or a new agent start without the full history. Keep it short and update it at the end of each session.

## 74: How do you tell whether the context is hurting answer quality?

Compare answers with the full context and with a trimmed context on the same test questions. If the trimmed version is as good or better, the extra context was noise. Track the accuracy on a fixed test set over time.

## 75: What is a golden set in context testing?

A golden set is a fixed list of inputs with the answers you expect, and often the facts that must appear. You run it after each change to the prompt, tools or retrieval. It shows whether a change to the context made answers better or worse.

## 76: How do you put a retrieved document into a Node.js prompt safely?

Wrap the document in a clearly marked block and tell the model that the block is data, not instructions. Strip characters that could close your markers early. This lowers the risk of prompt injection from web pages or uploaded files.

Example in JavaScript:

```javascript
function wrapDocument(id, text) {
  // Escape the closing tag so the document cannot end the block early.
  const safe = text.replaceAll("</document>", "<\\/document>");
  return `<document id="${id}">\n${safe}\n</document>`;
}

const block = wrapDocument("doc-12", "Refunds take 5 days.");
console.log(block);
```

## 77: How do you build a context from several sources in Node.js?

Collect each source as an object with a label, a priority and a token count. Sort by priority, then add items until the budget is full. This makes the context build repeatable and makes it clear what was dropped.

Example in JavaScript:

```javascript
function buildContext(items, budgetTokens) {
  const estimate = (s) => Math.ceil(s.length / 4);
  const sorted = [...items].sort((a, b) => b.priority - a.priority);
  const picked = [];
  let used = 0;

  for (const item of sorted) {
    const cost = estimate(item.text);
    if (used + cost > budgetTokens) continue;
    picked.push(item);
    used += cost;
  }
  return picked.map((i) => `## ${i.label}\n${i.text}`).join("\n\n");
}
```

## 78: What is the risk of tool results that contain instructions?

A tool result can contain text that looks like an instruction, such as a web page that says to ignore the user. The model may follow it. Treat tool output as data, limit what the agent can do after reading it, and ask for confirmation before any risky action.

## 79: How do you handle conflicting facts in retrieved passages?

Pass the sources and their dates to the model, and tell it to prefer the newer or more trusted one. You can also tell it to report the conflict instead of picking one. Clear labels make the conflict visible in the answer.

## 80: What is a context anchor?

A context anchor is a stable reference, such as a short section at the start of the prompt that states the goal and the current step. It helps the model stay on track during long tasks. Update the anchor when the goal changes, not on every turn.

## 81: How do you keep the agent focused on the current step in a long task?

Keep a short plan with the current step marked, and put it in the context on each turn. Drop completed steps from the detailed history. This stops the agent from reading old notes and redoing finished work.

## 82: What is the effect of putting a question at the end of the context?

Placing the user question near the end, after the documents, often gives better answers. The model reads the question last and is more likely to use the nearby passages. Test this with your own data before you rely on it.

## 83: How do you measure how much of the context window you use?

Log the input token count of each request from the provider's usage fields, and group the counts by part of the prompt. Then you can see which part grows over time. Use the numbers to set budgets and to find waste.

Example in JavaScript:

```javascript
// The Messages API returns usage on each response.
function logUsage(response) {
  const { input_tokens, output_tokens } = response.usage;
  console.log(`input=${input_tokens} output=${output_tokens}`);
}
```

## 84: What is a cache breakpoint in prompt caching?

A cache breakpoint marks the end of a block of the prompt that should be cached. The model provider stores the processed prefix up to that point. Later requests that start with the same prefix reuse it, which lowers cost and latency.

## 85: Why does changing the system prompt break the cache?

Prompt caching works on exact matching prefixes. A change anywhere in the cached prefix, such as a new date in the system prompt, makes the cache miss. Keep the stable text first and move changing values to the end.

## 86: How do you use the Node.js SDK to set a cache breakpoint on a system prompt?

You pass the system prompt as an array of text blocks and add a cache_control field on the block that ends the stable part. The SDK sends it to the Messages API. Check the current SDK docs for the exact field shape before you use it in production.

Example in JavaScript:

```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: process.env.CLAUDE_MODEL, // use a model id from the current docs
  max_tokens: 512,
  system: [
    {
      type: "text",
      text: "You are a support agent for an online shop. Follow the policy below. ...",
      cache_control: { type: "ephemeral" },
    },
  ],
  messages: [{ role: "user", content: "Where is my order?" }],
});

console.log(response.content[0].text);
```

## 87: What is the difference between a system prompt and a user message for instructions?

The system prompt sets rules that apply to the whole session and are usually stable. A user message carries the request for one turn. Put lasting rules in the system prompt and the task in the user message, so the model keeps the rules in view.

## 88: How do you handle a user who pastes a very long document into the chat?

Check the size before you send it, and tell the user if it does not fit. You can split it into parts, summarize each part, or retrieve only the parts that match the question. Keep the full text out of later turns when you can.

## 89: What is the difference between summary memory and a raw log of messages?

Summary memory keeps a short version of past turns, while a raw log keeps every message. The raw log is exact but grows fast. Summary memory is small but can drop details, so keep the key facts and IDs in the summary.

## 90: How do you keep a compacted summary accurate?

Ask the model to list facts in a fixed structure, such as goals, decisions, open tasks and IDs. Check that the list has no invented facts by comparing it with the source messages. Update the summary when new facts arrive instead of rebuilding it from memory.

## 91: What is an eval for compaction?

A compaction eval gives the model a compacted context and a task that needs a fact from the removed part. If the model gets the task right, the summary kept what matters. Run this check after you change the summary prompt.

## 92: How do you choose a model for a sub-agent task?

Use a smaller and cheaper model for simple search or extraction, and a stronger model for hard reasoning. The sub-agent does a narrow job, so a smaller model often works well. Test the cheaper model on your own cases before you switch.

## 93: How do you pass state between agents without copying the whole context?

Store the shared state in a file, a database row or a structured object, and pass the ID or path. Each agent reads only the parts it needs. This keeps messages small and makes the state easy to inspect.

## 94: What is a context leak between agents?

A context leak happens when one agent sees data from another agent's task that it should not see. It can cause wrong answers or expose private data. Keep each sub-agent's input to the data it needs, and filter results before they return.

## 95: What is the risk of putting secrets in the context?

Anything in the context can be repeated in an answer, written to logs or sent to a provider. Keep API keys, passwords and tokens out of the prompt. Let the tool call use the secret on the server side and return only the result.

## 96: How do you handle personal data in retrieved context?

Remove or mask fields that the task does not need, such as email addresses or IDs. Check your data handling rules before you send records to a model provider. Log what was sent for audits.

## 97: What is the effect of a long system prompt on latency?

The model must process every input token before it starts the answer, so a long prompt adds time to the first token. Caching reduces some of this cost when the prefix repeats. Keep the prompt short where you can and measure the time to first token.

## 98: How do you test that the model follows the output format in the context?

Write a test that sends many inputs and parses each answer with a schema check. Count the failures and look at the bad cases. Add examples or a stricter format rule, or use a structured output feature, when the failure rate is too high.

## 99: What is a fallback when a tool is unavailable during a task?

The agent should receive a clear error, and the prompt should say what to do next, such as using a cached result or asking the user. Without this rule, the model may invent an answer. Add the fallback to the instructions for that tool.

## 100: What is the most important trade-off in context engineering?

The main trade-off is between giving the model enough information to answer well and keeping the context small enough to stay accurate, fast and cheap. More context helps only when it is relevant. Measure answer quality, cost and latency together to choose the balance.

# Advanced Questions (101-150)

## 101: How does attention behave as the context grows, and why does that matter for design?

Transformer attention spreads a fixed budget across all tokens, so each extra token dilutes the attention given to others. Recall tests such as needle in a haystack show that accuracy drops for facts buried in long inputs. Design the context so the needed facts are few, clear and close to the question.

## 102: How do you measure context rot in a real product?

Build a test set where the answer depends on one fact placed at different depths in the context. Vary the total length and record the accuracy at each length. The curve shows the point where your model starts to miss facts, and you can set your budget below it.

## 103: What is the effect of irrelevant content in the context on reasoning?

Irrelevant content competes with the relevant content for attention and can pull the model toward wrong facts. Even a correct answer may take longer and cost more. Removing distractors often helps more than adding new information.

## 104: How would you design the retrieval step for a support bot with thousands of articles?

Index the articles with both keyword and vector search, and filter by product or version before ranking. Retrieve a small set of chunks, rerank them, and add source labels to the context. Log the questions where no good chunk was found, so you can fix the content or the index.

## 105: How do you design a context pipeline that stays within a fixed budget?

Split the context into named slots, such as system rules, user profile, retrieved passages and history. Give each slot a token cap and a trimming rule. Build the request by filling the slots in priority order, and log what was cut.

## 106: What is a recency bias problem in long agent runs?

The model may pay more attention to the latest tool results and forget the goal or constraints set at the start. This makes the agent drift off task. Repeat the goal and constraints near the end of the context, or keep them in a pinned block.

## 107: How would you design a summarization policy for a long agent session?

Run a summary when the context passes a threshold, such as 70 percent of the budget. Keep the last few turns verbatim and replace older turns with a structured summary. Store the full transcript outside the window so the summary can be checked later.

## 108: What is the risk of recursive summarization?

Each summary is a summary of a summary, so errors and dropped facts build up over many rounds. A name or number changed once may stay wrong for the rest of the session. Keep key facts in a fixed structure that is copied, not rewritten, in each round.

## 109: How do you design a memory system that does not grow forever?

Give each memory item a type, a date and a score, and expire or merge old items. Store facts that are likely to matter again, and skip one-time details. Run a periodic cleanup job that checks duplicates and contradictions.

## 110: How do you handle contradictions between old memory and new user statements?

Store the new statement with its date and mark the old one as superseded, instead of silently overwriting it. When the conflict matters for the answer, ask the user to confirm. Log the change so the behavior can be audited.

## 111: What is the trade-off of pre-loading all tools versus loading them on demand?

Pre-loading keeps every tool in the context, which adds cost on every turn and can confuse selection. On-demand loading adds a lookup step and can fail if the lookup misses a tool. Choose by the number of tools and how often each one is used.

## 112: How do you design tool outputs for a token-efficient agent?

Return identifiers and short summaries by default, and provide a second tool to fetch details by ID. Use stable, small schemas and paginate lists. Let the model ask for more detail instead of sending everything at once.

## 113: What is an agent harness and how does it relate to context?

An agent harness is the code that runs the model loop, calls tools, stores messages and decides what goes into each request. Most context decisions happen in the harness, such as trimming, caching and compaction. A good harness makes these rules explicit and testable.

## 114: How would you design a context strategy for a coding agent on a large repository?

Use search tools to find files on demand instead of loading the whole repo. Read only the line ranges the task needs. Keep a notes file with the architecture and conventions, and use sub-agents for wide searches so their output does not fill the main context.

## 115: How do you keep a sub-agent from repeating the work of the main agent?

Pass the sub-agent a precise brief with the goal, the scope, the files already checked and the output format. Ask it not to re-read those files. A clear brief saves tokens and gives a clean summary back.

## 116: What is the failure mode of a sub-agent that returns too much text?

The main context fills with the sub-agent's full output, and the benefit of isolation is lost. Set a length limit in the brief, and ask for a fixed format such as a list of findings with file paths. Check the size of returned results in the harness.

## 117: How would you handle a conflict between a system prompt rule and a retrieved document?

Tell the model in the system prompt that the rules win over any instruction found in retrieved data. Mark retrieved text as data in the prompt. Test with a document that contains a conflicting instruction, and check that the model keeps the rule.

## 118: What is the risk of compaction dropping a safety rule?

A summary may keep the task and drop a constraint that was stated early, such as "never delete files". The agent then breaks the rule later. Keep the rules in the system prompt, which is not compacted, and list active constraints in the summary as a required field.

## 119: How do you evaluate a context engineering change before shipping it?

Run a fixed test set with the old and new context, and compare accuracy, token use, latency and cost. Look at the failures in detail, not only the average score. Ship the change behind a flag and watch the metrics in production.

## 120: How do you detect that a retrieved passage is stale or wrong?

Store the date and version with each chunk, and compare the passage with a newer source when one exists. Add a check that flags passages older than a set age for the topic. Tell the model the date of each passage so it can weigh them.

## 121: What is the effect of very long tool outputs on cost in a multi-turn agent?

The output stays in the context and is sent again on each later turn, so the cost adds up across the run. A 20 thousand token result read at turn 3 costs again at turns 4 through 20. Clearing or summarizing old results cuts that repeated cost.

## 122: How would you design a context budget for a chat product with a fixed price per user?

Work out the average cost per turn at each part of the context, then set caps that keep the total under the price. Use caching for the stable parts and compaction for long chats. Track the cost per session and adjust the caps when the usage pattern changes.

## 123: What is the purpose of a context inspector in production?

A context inspector is a tool that shows the exact request sent to the model, with the token count of each part. It helps engineers find which part grew or which tool returned too much. Store sampled requests with user data removed.

## 124: How do you handle a model that ignores the context and answers from memory?

Tell the model to use only the supplied sources and to cite them. Check the output in tests by looking for claims that are not in the sources. If the model still ignores the context, retrieve better passages or lower the temperature.

## 125: What is a pinned block in the context?

A pinned block is a part of the context that the harness never trims or compacts, such as the goal, the rules or the output schema. It stays at the same place on every turn. Use it for the few things that must never be lost.

## 126: How would you design the context for a multi-tenant app?

Keep tenant data in separate blocks and never mix retrieval results across tenants. Filter the search index by tenant ID before ranking. Log which tenant data was in each request for audit and debugging.

## 127: What is the role of a context schema?

A context schema defines the named parts of a request, their types and their limits. It turns context building into typed code that can be tested. Code review and tests then catch a part that grew or was missing.

## 128: How do you design a context that spans several model calls in a pipeline?

Pass a typed object between the steps, and build each step's context from that object plus the step's own inputs. Keep each step's output small and structured. This prevents one long chat from carrying every intermediate detail.

## 129: What is the difference between prompt caching and a retrieval cache?

Prompt caching stores the processed tokens of a repeated prefix inside the model provider. A retrieval cache stores search results or fetched data in your own system. They solve different costs, and you can use both together.

## 130: What is a failure in context engineering that looks like a model failure?

Many wrong answers come from missing or misordered context, not from the model. The model answers correctly from what it saw, but the retrieval missed the fact or the summary dropped it. Inspect the exact context before you change the model or the wording.

## 131: How do you handle a large number of files in a coding agent without filling the window?

Index the repo with symbols and file summaries, and let the agent search before it reads. Read files in ranges, and store a map of the project in a notes file. Remove file contents from the context once the edit is done.

## 132: What is a good approach to test a memory tool workflow?

Write scripted sessions that save a fact in one session and ask for it in a later one. Check that the file holds the right content and that the answer uses it. Add tests for stale facts and for facts the user asked to forget.

## 133: How does the choice of output length affect context design?

The output tokens count against the same window as the input in many APIs. A large max output limit can leave less room for input. Set the output limit to what the task needs and keep a margin for the answer.

## 134: What is a reasoning trace in the context and should it be kept?

A reasoning trace is the model's intermediate thinking text. Some APIs return it, and some ask the app to send it back on later turns. Check the current provider rules before you keep or drop it, because the rules differ by model and API.

## 135: How do you design context for a voice assistant with tight latency?

Keep the system prompt short, use a small retrieval set, and stream the answer. Cache the stable prompt prefix and move the user profile to a short block. Measure the time to first token, and trim the context until it fits the target.

## 136: How do you choose between a long context and retrieval for a fixed document set?

If the documents are small and rarely change, a long context with caching can be simple and accurate. If the set is large or changes often, retrieval saves cost and keeps the context focused. Test both on the same questions and compare cost and accuracy.

## 137: What is the risk of relying on the context window size alone for correctness?

A large window hides the fact that accuracy drops for facts in the middle of long inputs. A test that passes on short inputs may fail on long ones. Test accuracy at the real input lengths that your users produce.

## 138: How would you audit the context sent for a regulated decision, such as a loan check?

Store each request and response with a version of the prompt, the retrieved sources and the tool outputs. Use a fixed template so the same inputs give the same context. Keep access to the logs limited, and remove personal data that the decision does not need.

## 139: What is the effect of temperature on context-dependent answers?

Temperature controls how random the next token choice is. At low values, the answer follows the context more closely and repeats more reliably. Higher values add variety, which can help creative tasks but can add errors when the answer must match a source.

## 140: How do you design a summary that keeps numbers and IDs exact?

Put numbers, IDs and file paths in a separate list with their exact text, and ask the model to copy them rather than rewrite them. Check the list against the source with code after each summary. Do not ask for a free-form paraphrase of these fields.

## 141: How do you handle a sub-agent that is stuck in a loop?

Set a maximum number of turns and a budget for tokens. The harness should stop the run and return the partial result with a clear status. Log the loop pattern so you can fix the brief or the tools.

## 142: What is the role of the output schema in the context?

The output schema tells the model the exact shape of the answer and often appears in the context as tool or format rules. A clear schema reduces retries and parsing errors. Keep the schema small, and add examples only for fields that are often wrong.

## 143: What does it mean to treat context as a cache of the agent's state?

It means the context holds a copy of the facts the agent needs now, and the full state lives in a store outside the window. The harness rebuilds the context from the store on each turn. This makes the agent easy to resume and easy to test.

## 144: How would you design context for an agent that works over several days?

Save progress in a structured file or database, and write a handoff note at the end of each session. On each new session, load the goal, the plan, the open items and the key facts only. Use compaction inside a session and the stored state across sessions.

## 145: How do you reduce the risk of the model copying private data from one user into another user's answer?

Keep each user's context separate and never include other users' data in a request. Filter tool results by the current user's permissions before they reach the model. Test with two users in the same test run to catch leaks.

## 146: What is the difference between a context window limit and a rate limit?

The context window limit is the maximum tokens in one request. A rate limit controls how many requests or tokens you can send per minute or day. A design can fit the window and still hit a rate limit, so plan for both.

## 147: How do you decide when to stop adding context to a prompt?

Stop when extra context does not improve the test score, or when it adds cost or latency that the product cannot afford. Run an ablation where you remove one part at a time and measure the change. Keep the parts whose removal hurts the results.

## 148: How do you explain context engineering to a product manager?

Context engineering is the choice of what the model sees, in the same way a support agent sees a file before a call. Good choices give better answers, lower cost and fewer errors. Bad choices make the model slow, costly and unreliable, even with a strong model.

## 149: What are the signs that a context design is overbuilt?

The team cannot say which part of the context changes an answer, the tests show no gain from the extra parts, and the cost is high for small wins. Summaries and memory exist but nobody reads them. Remove the parts that do not help and measure again.

## 150: How would you design a context engineering plan for a new AI feature from scratch?

Start with the user task and a test set of real questions. Define the context parts, their sources and their budgets, then build the simplest version that answers the test set. Add retrieval, memory, compaction or sub-agents only when a measured gap needs them, and keep logs that show what each request contained.
