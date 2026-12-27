# Long Context vs RAG Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers when to put whole documents into the prompt, when to retrieve only a few pieces, and how prompt caching, cost, latency and context rot affect that choice. Code examples use the Anthropic Messages API in Node.js, and model names and prices describe the state of things at the time of writing.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the difference between long context and RAG?](#1-what-is-the-difference-between-long-context-and-rag)
- [2: What does "long context" mean in model specs?](#2-what-does-long-context-mean-in-model-specs)
- [3: Is a bigger context window always better?](#3-is-a-bigger-context-window-always-better)
- [4: How do you count tokens before you send a request?](#4-how-do-you-count-tokens-before-you-send-a-request)
- [5: What is the difference between max_tokens and the context window?](#5-what-is-the-difference-between-max_tokens-and-the-context-window)
- [6: What is prompt caching?](#6-what-is-prompt-caching)
- [7: What is the difference between a cache write and a cache read?](#7-what-is-the-difference-between-a-cache-write-and-a-cache-read)
- [8: How do you turn on prompt caching in the Anthropic API?](#8-how-do-you-turn-on-prompt-caching-in-the-anthropic-api)
- [9: How long does a cache entry last?](#9-how-long-does-a-cache-entry-last)
- [10: Does prompt caching change the answer the model gives?](#10-does-prompt-caching-change-the-answer-the-model-gives)
- [11: Why does the order of content matter for prompt caching?](#11-why-does-the-order-of-content-matter-for-prompt-caching)
- [12: Is there a minimum size for a cached prefix?](#12-is-there-a-minimum-size-for-a-cached-prefix)
- [13: What is the needle in a haystack test?](#13-what-is-the-needle-in-a-haystack-test)
- [14: What is the lost in the middle effect?](#14-what-is-the-lost-in-the-middle-effect)
- [15: What is context rot?](#15-what-is-context-rot)
- [16: What is context engineering?](#16-what-is-context-engineering)
- [17: What is compaction?](#17-what-is-compaction)
- [18: What is a sliding window for chat history?](#18-what-is-a-sliding-window-for-chat-history)
- [19: What is time to first token?](#19-what-is-time-to-first-token)
- [20: Why does a longer prompt make a request slower?](#20-why-does-a-longer-prompt-make-a-request-slower)
- [21: What is cache-augmented generation?](#21-what-is-cache-augmented-generation)
- [22: How is prompt caching different from the KV cache?](#22-how-is-prompt-caching-different-from-the-kv-cache)
- [23: Why do output tokens usually cost more than input tokens?](#23-why-do-output-tokens-usually-cost-more-than-input-tokens)
- [24: How do you estimate the cost of one request?](#24-how-do-you-estimate-the-cost-of-one-request)
- [25: What is the main trade-off of putting a whole document into the prompt?](#25-what-is-the-main-trade-off-of-putting-a-whole-document-into-the-prompt)
- [26: What is a hybrid approach that mixes long context and RAG?](#26-what-is-a-hybrid-approach-that-mixes-long-context-and-rag)
- [27: What is parent document retrieval?](#27-what-is-parent-document-retrieval)
- [28: How is a needle test different from a real long-context task?](#28-how-is-a-needle-test-different-from-a-real-long-context-task)
- [29: What is multi-hop reasoning?](#29-what-is-multi-hop-reasoning)
- [30: Which parts of a request count toward the context window?](#30-which-parts-of-a-request-count-toward-the-context-window)
- [31: What is a cache hit and what is a cache miss?](#31-what-is-a-cache-hit-and-what-is-a-cache-miss)
- [32: Why can a cache miss happen even though you sent the same document?](#32-why-can-a-cache-miss-happen-even-though-you-sent-the-same-document)
- [33: What is a cache breakpoint?](#33-what-is-a-cache-breakpoint)
- [34: What does RAG cost that long context does not?](#34-what-does-rag-cost-that-long-context-does-not)
- [35: What is the difference between a retrieval miss and a model miss?](#35-what-is-the-difference-between-a-retrieval-miss-and-a-model-miss)
- [36: What can you do when a document is too long for one request?](#36-what-can-you-do-when-a-document-is-too-long-for-one-request)
- [37: What is map-reduce summarization?](#37-what-is-map-reduce-summarization)
- [38: What error do you get when the input is too long?](#38-what-error-do-you-get-when-the-input-is-too-long)
- [39: What does the model_context_window_exceeded stop reason mean?](#39-what-does-the-model_context_window_exceeded-stop-reason-mean)
- [40: What changes in practice between a 200k window and a 1M window?](#40-what-changes-in-practice-between-a-200k-window-and-a-1m-window)
- [41: Does a 1M-token window mean the input is free?](#41-does-a-1m-token-window-mean-the-input-is-free)
- [42: Does streaming reduce the cost of a long prompt?](#42-does-streaming-reduce-the-cost-of-a-long-prompt)
- [43: What is the difference between the static and dynamic parts of a prompt?](#43-what-is-the-difference-between-the-static-and-dynamic-parts-of-a-prompt)
- [44: What is a notes file in an agent?](#44-what-is-a-notes-file-in-an-agent)
- [45: Why does the context grow during an agent loop?](#45-why-does-the-context-grow-during-an-agent-loop)
- [46: Why should you test long-context behavior with your own documents?](#46-why-should-you-test-long-context-behavior-with-your-own-documents)
- [47: What does a repeated prompt cost if you do not use caching?](#47-what-does-a-repeated-prompt-cost-if-you-do-not-use-caching)
- [48: What is the write once, read many pattern?](#48-what-is-the-write-once-read-many-pattern)
- [49: What is the difference between response caching and prompt caching?](#49-what-is-the-difference-between-response-caching-and-prompt-caching)
- [50: When is RAG the better first choice?](#50-when-is-rag-the-better-first-choice)

### Moderate Questions (51-100)

- [51: How do you structure a prompt so the cache hits on every call?](#51-how-do-you-structure-a-prompt-so-the-cache-hits-on-every-call)
- [52: Does a cache entry get extended when it is read?](#52-does-a-cache-entry-get-extended-when-it-is-read)
- [53: How do you work out the break-even point for a cache write?](#53-how-do-you-work-out-the-break-even-point-for-a-cache-write)
- [54: How do you measure your cache hit rate?](#54-how-do-you-measure-your-cache-hit-rate)
- [55: When should you send all documents and when should you retrieve?](#55-when-should-you-send-all-documents-and-when-should-you-retrieve)
- [56: Does the position of the documents affect the answer?](#56-does-the-position-of-the-documents-affect-the-answer)
- [57: Why rerank before you stuff the context?](#57-why-rerank-before-you-stuff-the-context)
- [58: How do you separate several documents inside one prompt?](#58-how-do-you-separate-several-documents-inside-one-prompt)
- [59: How can you get citations from long documents?](#59-how-can-you-get-citations-from-long-documents)
- [60: How do you compact a long conversation in Node.js?](#60-how-do-you-compact-a-long-conversation-in-nodejs)
- [61: How do you plan a token budget for each turn?](#61-how-do-you-plan-a-token-budget-for-each-turn)
- [62: How do you estimate latency for a long prompt?](#62-how-do-you-estimate-latency-for-a-long-prompt)
- [63: Can you give a simple example of the cost math for a document-heavy feature?](#63-can-you-give-a-simple-example-of-the-cost-math-for-a-document-heavy-feature)
- [64: How do you build cache-augmented generation in Node.js?](#64-how-do-you-build-cache-augmented-generation-in-nodejs)
- [65: When is cache-augmented generation better than RAG?](#65-when-is-cache-augmented-generation-better-than-rag)
- [66: When is RAG better than cache-augmented generation?](#66-when-is-rag-better-than-cache-augmented-generation)
- [67: How do you combine a cached corpus with per-request retrieval?](#67-how-do-you-combine-a-cached-corpus-with-per-request-retrieval)
- [68: How do you route a request between long context and retrieval?](#68-how-do-you-route-a-request-between-long-context-and-retrieval)
- [69: What does the RULER benchmark test?](#69-what-does-the-ruler-benchmark-test)
- [70: What is NoLiMa and why is it harder than a needle test?](#70-what-is-nolima-and-why-is-it-harder-than-a-needle-test)
- [71: What do multi-round coreference tests check?](#71-what-do-multi-round-coreference-tests-check)
- [72: Why do needle tests overstate long-context ability?](#72-why-do-needle-tests-overstate-long-context-ability)
- [73: How do you measure context rot in your own app?](#73-how-do-you-measure-context-rot-in-your-own-app)
- [74: Why do similar distractors hurt more than random ones?](#74-why-do-similar-distractors-hurt-more-than-random-ones)
- [75: How does the order of distractors change results?](#75-how-does-the-order-of-distractors-change-results)
- [76: Why should you clean input before you send it?](#76-why-should-you-clean-input-before-you-send-it)
- [77: What is the difference between summarizing and extracting facts first?](#77-what-is-the-difference-between-summarizing-and-extracting-facts-first)
- [78: How do you keep state outside the context window?](#78-how-do-you-keep-state-outside-the-context-window)
- [79: What is context editing?](#79-what-is-context-editing)
- [80: Why do tool definitions matter for context cost?](#80-why-do-tool-definitions-matter-for-context-cost)
- [81: What invalidates a prompt cache?](#81-what-invalidates-a-prompt-cache)
- [82: How do you keep a cache stable for an agent?](#82-how-do-you-keep-a-cache-stable-for-an-agent)
- [83: How do multi-tenant apps share a cache safely?](#83-how-do-multi-tenant-apps-share-a-cache-safely)
- [84: How does access control work in long context and in RAG?](#84-how-does-access-control-work-in-long-context-and-in-rag)
- [85: What happens when documents change but the cache still holds the old text?](#85-what-happens-when-documents-change-but-the-cache-still-holds-the-old-text)
- [86: How do you keep traceability with long context?](#86-how-do-you-keep-traceability-with-long-context)
- [87: How do you extract structured data from a very long document?](#87-how-do-you-extract-structured-data-from-a-very-long-document)
- [88: Can agentic search replace RAG for code?](#88-can-agentic-search-replace-rag-for-code)
- [89: What is agentic retrieval?](#89-what-is-agentic-retrieval)
- [90: How do the costs of RAG and long context differ over time?](#90-how-do-the-costs-of-rag-and-long-context-differ-over-time)
- [91: How can batch processing help with long inputs?](#91-how-can-batch-processing-help-with-long-inputs)
- [92: Why can a long output hit a limit even when the input fits?](#92-why-can-a-long-output-hit-a-limit-even-when-the-input-fits)
- [93: How do rate limits interact with long prompts?](#93-how-do-rate-limits-interact-with-long-prompts)
- [94: What is the difference between prefill and decode?](#94-what-is-the-difference-between-prefill-and-decode)
- [95: What is position bias in comparisons?](#95-what-is-position-bias-in-comparisons)
- [96: How do you compare long context and RAG fairly?](#96-how-do-you-compare-long-context-and-rag-fairly)
- [97: How do you run an A/B test on the two approaches?](#97-how-do-you-run-an-ab-test-on-the-two-approaches)
- [98: What should you log for each long-context call?](#98-what-should-you-log-for-each-long-context-call)
- [99: Why can the model quote the wrong version of a document?](#99-why-can-the-model-quote-the-wrong-version-of-a-document)
- [100: How would you choose between stuffing and retrieval for a support assistant?](#100-how-would-you-choose-between-stuffing-and-retrieval-for-a-support-assistant)

### Advanced Questions (101-150)

- [101: Why does attention cost grow with input length?](#101-why-does-attention-cost-grow-with-input-length)
- [102: How does the KV cache size scale with context length?](#102-how-does-the-kv-cache-size-scale-with-context-length)
- [103: What is the difference between prefix caching in an inference engine and prompt caching in an API?](#103-what-is-the-difference-between-prefix-caching-in-an-inference-engine-and-prompt-caching-in-an-api)
- [104: How do you think about the cache write premium?](#104-how-do-you-think-about-the-cache-write-premium)
- [105: Why might a cache lifetime be too short for your traffic?](#105-why-might-a-cache-lifetime-be-too-short-for-your-traffic)
- [106: What is the risk of putting dynamic data inside a cached prefix?](#106-what-is-the-risk-of-putting-dynamic-data-inside-a-cached-prefix)
- [107: How does a cache breakpoint interact with tool definitions and the system prompt?](#107-how-does-a-cache-breakpoint-interact-with-tool-definitions-and-the-system-prompt)
- [108: Why is "lost in the middle" a property of attention and position, not only of training data?](#108-why-is-lost-in-the-middle-a-property-of-attention-and-position-not-only-of-training-data)
- [109: How do context extension methods such as position interpolation and YaRN work at a high level?](#109-how-do-context-extension-methods-such-as-position-interpolation-and-yarn-work-at-a-high-level)
- [110: What is the difference between the advertised context window and the effective context length?](#110-what-is-the-difference-between-the-advertised-context-window-and-the-effective-context-length)
- [111: How do RULER, NoLiMa and HELMET differ from each other?](#111-how-do-ruler-nolima-and-helmet-differ-from-each-other)
- [112: How would you design a long-context eval for multi-hop questions?](#112-how-would-you-design-a-long-context-eval-for-multi-hop-questions)
- [113: What is the difference between retrieval accuracy and answer accuracy?](#113-what-is-the-difference-between-retrieval-accuracy-and-answer-accuracy)
- [114: How do distractors change the shape of the degradation curve?](#114-how-do-distractors-change-the-shape-of-the-degradation-curve)
- [115: What is the role of the retriever in a hybrid system with a long-context model?](#115-what-is-the-role-of-the-retriever-in-a-hybrid-system-with-a-long-context-model)
- [116: How do you choose the unit of retrieval when the model can read large sections?](#116-how-do-you-choose-the-unit-of-retrieval-when-the-model-can-read-large-sections)
- [117: What is contextual retrieval and how does it relate to prompt caching?](#117-what-is-contextual-retrieval-and-how-does-it-relate-to-prompt-caching)
- [118: How do you handle a corpus that is too big for the window but has many small, related documents?](#118-how-do-you-handle-a-corpus-that-is-too-big-for-the-window-but-has-many-small-related-documents)
- [119: What is the difference between graph-based retrieval and long context for multi-hop questions?](#119-what-is-the-difference-between-graph-based-retrieval-and-long-context-for-multi-hop-questions)
- [120: How does prompt injection change the risk of long-context systems?](#120-how-does-prompt-injection-change-the-risk-of-long-context-systems)
- [121: Can caching leak data across users?](#121-can-caching-leak-data-across-users)
- [122: What is the trade-off between a single large call and many smaller calls for a long document?](#122-what-is-the-trade-off-between-a-single-large-call-and-many-smaller-calls-for-a-long-document)
- [123: How do you design a hierarchical summary for a document too long for one pass?](#123-how-do-you-design-a-hierarchical-summary-for-a-document-too-long-for-one-pass)
- [124: What is server-side compaction and how does it differ from client-side summarization?](#124-what-is-server-side-compaction-and-how-does-it-differ-from-client-side-summarization)
- [125: What should a compaction summary keep?](#125-what-should-a-compaction-summary-keep)
- [126: How does context editing differ from compaction?](#126-how-does-context-editing-differ-from-compaction)
- [127: How do you reduce the cost of tool results in an agent loop?](#127-how-do-you-reduce-the-cost-of-tool-results-in-an-agent-loop)
- [128: What is a context budget and how do you enforce it?](#128-what-is-a-context-budget-and-how-do-you-enforce-it)
- [129: How does the cost math change when output is long?](#129-how-does-the-cost-math-change-when-output-is-long)
- [130: How do you model latency for a streaming long-context feature?](#130-how-do-you-model-latency-for-a-streaming-long-context-feature)
- [131: How does caching affect the time to first token?](#131-how-does-caching-affect-the-time-to-first-token)
- [132: When is the batch interface a better fit than real-time calls for long documents?](#132-when-is-the-batch-interface-a-better-fit-than-real-time-calls-for-long-documents)
- [133: How do rate limits and concurrency limits shape a long-context design?](#133-how-do-rate-limits-and-concurrency-limits-shape-a-long-context-design)
- [134: How do you decide between a larger model with long context and a smaller model with retrieval?](#134-how-do-you-decide-between-a-larger-model-with-long-context-and-a-smaller-model-with-retrieval)
- [135: What is the difference between memory and retrieval for an assistant?](#135-what-is-the-difference-between-memory-and-retrieval-for-an-assistant)
- [136: How do you handle contradictions between two long documents?](#136-how-do-you-handle-contradictions-between-two-long-documents)
- [137: How do you grade long-form answers that cite a long document?](#137-how-do-you-grade-long-form-answers-that-cite-a-long-document)
- [138: What is the risk of relying on the model to judge its own long-context output?](#138-what-is-the-risk-of-relying-on-the-model-to-judge-its-own-long-context-output)
- [139: How would you migrate a RAG system to long context without losing quality?](#139-how-would-you-migrate-a-rag-system-to-long-context-without-losing-quality)
- [140: How would you explain to a manager why a 1M-token window does not remove the need for retrieval?](#140-how-would-you-explain-to-a-manager-why-a-1m-token-window-does-not-remove-the-need-for-retrieval)
- [141: What is a cold start problem for a cache-augmented system?](#141-what-is-a-cold-start-problem-for-a-cache-augmented-system)
- [142: How do you test a deploy that changes the corpus for a cache-augmented system?](#142-how-do-you-test-a-deploy-that-changes-the-corpus-for-a-cache-augmented-system)
- [143: How do you handle a model upgrade in a long-context system?](#143-how-do-you-handle-a-model-upgrade-in-a-long-context-system)
- [144: How do you choose the cache lifetime for a feature with bursty traffic?](#144-how-do-you-choose-the-cache-lifetime-for-a-feature-with-bursty-traffic)
- [145: What monitoring signals show that a long-context feature is degrading?](#145-what-monitoring-signals-show-that-a-long-context-feature-is-degrading)
- [146: How do you protect a long-context feature from unbounded input growth?](#146-how-do-you-protect-a-long-context-feature-from-unbounded-input-growth)
- [147: How would you design the context for a coding agent working on a large repository?](#147-how-would-you-design-the-context-for-a-coding-agent-working-on-a-large-repository)
- [148: How do you evaluate whether a summary of earlier turns is good enough?](#148-how-do-you-evaluate-whether-a-summary-of-earlier-turns-is-good-enough)
- [149: What architecture would you pick for a legal research assistant over a 300-document case file?](#149-what-architecture-would-you-pick-for-a-legal-research-assistant-over-a-300-document-case-file)
- [150: What would you check first if long-context answers got worse after a prompt change?](#150-what-would-you-check-first-if-long-context-answers-got-worse-after-a-prompt-change)

---

# Easy Questions (1-50)

## 1: What is the difference between long context and RAG?

Long context means you put the full source text, or a large part of it, directly into the prompt and let the model read it. RAG means you first search for the few pieces that look relevant and send only those pieces. Both give the model text at answer time. The difference is how much text you send and who decides what matters: the model with long context, or a retriever with RAG.

## 2: What does "long context" mean in model specs?

Long context refers to the size of the context window, measured in tokens. At the time of writing, some Claude models have a 1M-token window and others have a 200k-token window. Other vendors publish similar or larger numbers. Sizes change with each model release, so check the model overview page before you design around a number.

## 3: Is a bigger context window always better?

No. Accuracy and recall can drop as the input grows, even when the window still has room. Cost and latency also rise with prompt length. A large window lets you skip retrieval, but it does not guarantee the model will use every part of what you send.

## 4: How do you count tokens before you send a request?

Use the token counting endpoint. It returns the input token count without generating a reply, so you can check a request against your budget first.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const count = await client.messages.countTokens({
  model: "claude-sonnet-5-5",
  messages: [{ role: "user", content: documentText }],
});

console.log(count.input_tokens);
```

## 5: What is the difference between max_tokens and the context window?

The context window covers everything in one request: the input and the output the model generates. The max_tokens parameter only caps the output for that response. If the input already fills most of the window, there is little room left for the answer.

## 6: What is prompt caching?

Prompt caching lets the provider store the processed form of a prompt prefix so that later requests with the same prefix can reuse it. You mark the point where the cacheable part ends. A cached read is billed at a much lower rate than normal input, and it usually starts faster because the model skips work it already did.

## 7: What is the difference between a cache write and a cache read?

A cache write happens the first time a prefix is stored. It costs more than a normal input token. A cache read happens when a later request matches the stored prefix, and it costs much less. The usage object reports both counts separately as cache_creation_input_tokens and cache_read_input_tokens.

## 8: How do you turn on prompt caching in the Anthropic API?

Add a cache_control marker to the content block that ends the stable part of your prompt. Everything before the marker can be cached.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 1024,
  system: [
    {
      type: "text",
      text: refundPolicyDocument,
      cache_control: { type: "ephemeral" },
    },
  ],
  messages: [{ role: "user", content: "How long is the refund window?" }],
});

console.log(response.usage);
```

## 9: How long does a cache entry last?

The default lifetime for an Anthropic cache entry is 5 minutes, and each read refreshes it. You can ask for a 1-hour lifetime by setting a ttl value in cache_control. The 1-hour write costs more than the 5-minute write, so it pays off only when the same prefix is reused across a longer gap. Check the current pricing page for the exact rates.

## 10: Does prompt caching change the answer the model gives?

It should not change the meaning of the answer. The cache only stores the work done on the prefix, and the model still generates output from the same tokens. Normal sampling variation still applies, and caching does not add or remove any content from the prompt.

## 11: Why does the order of content matter for prompt caching?

Caching matches an exact prefix, so stable content must come first. Put tool definitions, the system prompt and long reference documents at the top, and the changing user question at the bottom. If you put a timestamp near the top, the prefix changes on every call and nothing is cached.

## 12: Is there a minimum size for a cached prefix?

Yes. Providers only cache prefixes above a minimum length, and the limit depends on the model. Short prompts are processed normally and the cache markers have no effect. Check the caching docs for the model you use, because the threshold changes over time.

## 13: What is the needle in a haystack test?

It is a test that hides one fact, the needle, at a chosen depth inside a long filler document, the haystack. The model is then asked to find that fact. Results are often shown as a grid of context length against needle depth. The test was popular in 2023, but many people now consider it too easy because the needle looks very different from the text around it.

## 14: What is the lost in the middle effect?

Liu and colleagues showed that models answer best when the relevant text sits near the start or the end of the prompt, and worse when it sits in the middle. In their tests the accuracy curve was U-shaped. The practical advice is to place the most important content at the edges of the prompt, or to send less text.

## 15: What is context rot?

Context rot is the term for the way model accuracy and reliability get worse as the input gets longer, even when the window is not full. Chroma published a 2025 report that tested 18 models and found degradation even on simple tasks. Anthropic's documentation uses the same term when it explains context management.

## 16: What is context engineering?

Context engineering is the work of choosing what goes into the context window for each model call, in what order and in what format. It covers instructions, retrieved documents, tool results, memory and examples. The term is wider than prompt writing, because the content of the whole window matters, not only the wording of one instruction.

## 17: What is compaction?

Compaction shortens a long conversation by summarizing older turns. The session can then continue past the window limit or stay cheap to run. Some APIs can do this on the server. You can also do it yourself by asking the model to summarize older messages and replacing them with that summary.

## 18: What is a sliding window for chat history?

A sliding window keeps only the last N messages, or the last N tokens, and drops anything older. It is simple and cheap. The downside is that the model forgets early facts unless you keep them somewhere else, which is often why teams combine a sliding window with a short summary of the dropped part.

## 19: What is time to first token?

Time to first token, often shortened to TTFT, is the delay between sending a request and receiving the first output token. Long prompts raise TTFT because the model has to process all the input before it can start writing. Streaming does not lower TTFT. It only lets the user see the output as soon as it starts.

## 20: Why does a longer prompt make a request slower?

The model must read every input token before it can produce output. This step scales with input length, so a 100k-token prompt takes much longer to start than a 2k-token prompt. Prompt caching helps because the provider skips most of that work for a prefix it has already processed.

## 21: What is cache-augmented generation?

Cache-augmented generation, or CAG, loads a fixed knowledge set into the prompt once, caches it, and reuses it for many questions. It skips the retrieval step entirely. It fits small and stable corpora, and the whole corpus still has to fit inside the context window.

## 22: How is prompt caching different from the KV cache?

The KV cache is an internal memory used by the inference server. It stores attention keys and values for tokens while the model generates text. Prompt caching is an API feature that lets the provider reuse that work across separate requests. You do not manage the KV cache yourself, but prompt caching depends on it.

## 23: Why do output tokens usually cost more than input tokens?

Generating each output token needs a full forward pass, and the tokens must be produced one after another. Input tokens are processed in parallel, so they are cheaper to handle. Most providers price output at several times the input rate. A long document with a short answer is mostly an input cost problem.

## 24: How do you estimate the cost of one request?

Multiply each token count by its price per million tokens, then add the parts. Include uncached input, cache writes, cache reads and output. The usage object gives you the counts.

```js
// Prices are per million tokens and come from your pricing page.
function estimateCost(usage, price) {
  return (
    (usage.input_tokens * price.input +
      usage.cache_creation_input_tokens * price.cacheWrite +
      usage.cache_read_input_tokens * price.cacheRead +
      usage.output_tokens * price.output) /
    1_000_000
  );
}
```

## 25: What is the main trade-off of putting a whole document into the prompt?

You skip building and tuning a retrieval pipeline, and the model sees the full text. The costs are that you pay for every token on every call, latency grows with length, and the model may miss details in the middle of a long input. This approach works best when the document is small enough and changes rarely.

## 26: What is a hybrid approach that mixes long context and RAG?

A hybrid approach uses retrieval to choose a small set of candidate sections, then sends those sections in full instead of tiny chunks. The model gets enough surrounding text to reason well, and the retriever still limits how much is sent. Teams often use this when chunks lose too much meaning on their own.

## 27: What is parent document retrieval?

Parent document retrieval searches over small chunks, because small chunks match queries well. When a chunk matches, the system returns its larger parent section to the model. This gives precise search and enough context for the answer.

## 28: How is a needle test different from a real long-context task?

A needle test checks whether the model can find one exact fact. A real task often needs the model to combine facts, count items, compare two places in the text or spot a contradiction. A model can pass the needle test and still fail a real task, so you should test with tasks that look like your own work.

## 29: What is multi-hop reasoning?

Multi-hop reasoning means the answer depends on linking facts from two or more places. For example, a question might need one fact from page 3 and a second fact from page 90. Models often do worse on these questions than on single lookups, especially as the input grows.

## 30: Which parts of a request count toward the context window?

Everything in the request counts: the system prompt, every message, tool definitions, tool results, images and documents. The model's output and any thinking tokens also count. Each response reports how the input was split, so you can see where the tokens went.

## 31: What is a cache hit and what is a cache miss?

A cache hit happens when the prefix of the new request matches a stored entry, so the provider bills the matching tokens as cache reads. A cache miss means the prefix did not match, so the tokens are billed as normal input, or as a new cache write if you asked for one. You can tell them apart from the cache_read_input_tokens and cache_creation_input_tokens fields.

## 32: Why can a cache miss happen even though you sent the same document?

The most common reasons are that the cache entry expired after the lifetime ended, the prefix changed by even one character, the prefix is shorter than the minimum size, or the request went to a different model. Another common cause is a timestamp or random ID placed before the cached content.

## 33: What is a cache breakpoint?

A cache breakpoint is the position in the request where a cache_control marker ends the cacheable prefix. A request can use only a small fixed number of breakpoints, four at the time of writing. Place them after parts that change at different rates, such as tools, the system prompt and the conversation history.

## 34: What does RAG cost that long context does not?

RAG needs an embedding step for every document, a vector or keyword index that must be stored and updated, and a retrieval step at query time. It also needs tuning, chunking decisions and monitoring. Long context has none of these moving parts, but it pays for more tokens on each call.

## 35: What is the difference between a retrieval miss and a model miss?

A retrieval miss means the right text never reached the prompt, so the model could not have used it. A model miss means the text was in the prompt, but the model still gave a wrong answer. Long context removes most retrieval misses because everything is sent, but it does not remove model misses.

## 36: What can you do when a document is too long for one request?

You can split the document into sections and process them one by one, you can summarize each section and combine the summaries, or you can retrieve only the sections that matter for the question. The right choice depends on whether the task needs the whole document at once or only a few parts.

## 37: What is map-reduce summarization?

Map-reduce splits a long input into parts, summarizes or extracts from each part in parallel, and then combines the results in a final call. The map step handles the length, and the reduce step merges the output. It works well for summaries and extraction, but facts that depend on several parts can be lost in the merge.

## 38: What error do you get when the input is too long?

The API returns a 400 invalid request error with a message like "prompt is too long" when the input alone is larger than the context window. This happens before any output is generated. Your code should catch it and either trim the input, retrieve less, or compact the history.

## 39: What does the model_context_window_exceeded stop reason mean?

On newer Claude models, the input can fit while input plus max_tokens does not. In that case generation stops when it reaches the window limit, and the response has a stop reason of model_context_window_exceeded. Your code should treat this as a truncated answer, not as a complete one.

## 40: What changes in practice between a 200k window and a 1M window?

A 1M window lets you send about five times as much text in one request. That removes the need for some retrieval, but each call costs more because you pay for every input token. The bigger window also makes it easier to send content that is not relevant, which can lower answer quality.

## 41: Does a 1M-token window mean the input is free?

No. Input is billed per token, so a full window costs a lot on every call. Some models also charge a higher rate once a prompt goes over a size threshold. Read the pricing notes for your model before you design a feature around a very large prompt.

## 42: Does streaming reduce the cost of a long prompt?

No. Streaming changes how the output is delivered, not how much you pay. It lowers the wait before the user sees text, because tokens appear as they are generated. The input still has to be processed in full before the first output token.

## 43: What is the difference between the static and dynamic parts of a prompt?

The static part is text that stays the same across many requests, such as the system prompt, tool definitions and shared reference material. The dynamic part changes for each request, such as the user question or fresh search results. Caching works best when the static part comes first and the dynamic part comes last.

## 44: What is a notes file in an agent?

A notes file is a file the agent writes to outside the context window, for example progress notes, decisions or a task list. When a new session starts, the agent reads the notes instead of the full history. This lets the agent keep state across sessions without filling the window.

## 45: Why does the context grow during an agent loop?

Each step adds the model's output and the tool result to the messages list, and the next request includes all of it. A loop with many tool calls can grow the input far beyond the first prompt. This is why agent loops need compaction, result trimming or a budget.

## 46: Why should you test long-context behavior with your own documents?

Public benchmarks use text that differs from your data, in style, format and density. A model can do well on a benchmark and still fail on your contracts, tickets or code. Build a small test set from real questions and real documents, and rerun it whenever you change the model or the prompt.

## 47: What does a repeated prompt cost if you do not use caching?

Every call pays the full input price for the whole prompt. If a 100k-token document is sent 50 times in an hour, you pay for 5 million input tokens. With caching, the first call pays a write cost and most later calls pay a much lower read cost, which can cut the input bill a lot.

## 48: What is the write once, read many pattern?

It is a way of using prompt caching where a large prefix is written to the cache once and read many times while it is still warm. It suits tools that answer many questions about the same document, a shared policy set or a codebase overview. The savings depend on how often the cache is read before it expires.

## 49: What is the difference between response caching and prompt caching?

Response caching stores the final answer for a question in your own application, so a repeated question skips the model call. Prompt caching only saves the processing of the input prefix, and the model still generates a new answer each time. Response caching is only safe when the same question always has the same correct answer.

## 50: When is RAG the better first choice?

RAG is usually the better first choice when the corpus is large, changes often, or must follow per-user access rules. It also helps when you need citations to specific chunks and when you cannot afford to send everything on every call. Long context is more useful for a single document or a small, stable set.

# Moderate Questions (51-100)

## 51: How do you structure a prompt so the cache hits on every call?

Put everything that does not change at the top, in a fixed order: tools, system prompt, reference documents. Then add the cache marker and the per-request content after it. The prefix must be byte-for-byte the same, so build it from constants instead of templates that include dates or request IDs.

```js
const STATIC_SYSTEM = `You answer questions about the product manual.
Quote the section number you used.`;

const manualText = await loadManual(); // same string on every call

export async function answer(question) {
  return client.messages.create({
    model: "claude-sonnet-5-5",
    max_tokens: 800,
    system: [
      { type: "text", text: STATIC_SYSTEM },
      {
        type: "text",
        text: manualText,
        cache_control: { type: "ephemeral" },
      },
    ],
    messages: [{ role: "user", content: question }],
  });
}
```

## 52: Does a cache entry get extended when it is read?

With the default 5-minute lifetime, a read resets the timer, so a prefix that is used every few minutes can stay warm for a long time. If the gap between calls is longer than the lifetime, the next call pays for a new write. Traffic that comes in bursts may need a longer lifetime, or it may need a warm-up request before the burst.

## 53: How do you work out the break-even point for a cache write?

Use the multipliers from the pricing page. Say a write costs 1.25 times the base input price and a read costs 0.1 times. Without caching, n calls cost n units. With caching, the first call costs 1.25 and each later read costs 0.1, so the total is 1.25 + 0.1 times (n - 1). For the 5-minute write, one reuse is enough to come out ahead. For a write at 2 times the base price, you need about two reuses. Confirm the multipliers for your model before you rely on them.

## 54: How do you measure your cache hit rate?

Log the usage object for each call. A simple rate is the cache read tokens divided by the total cacheable input tokens over a time window. Track it per feature, because one endpoint can be fine while another one keeps changing its prefix.

```js
function cacheStats(usages) {
  const totals = usages.reduce(
    (acc, u) => {
      acc.read += u.cache_read_input_tokens ?? 0;
      acc.written += u.cache_creation_input_tokens ?? 0;
      acc.plain += u.input_tokens ?? 0;
      return acc;
    },
    { read: 0, written: 0, plain: 0 },
  );
  const cacheable = totals.read + totals.written + totals.plain;
  return { ...totals, readRatio: cacheable ? totals.read / cacheable : 0 };
}
```

## 55: When should you send all documents and when should you retrieve?

Send everything when the total fits comfortably, the questions need several documents at once, and the set changes rarely. Retrieve when the total is far larger than the window, when most questions touch only a small part, or when you must limit what each user can see. Measure both approaches on the same questions before you choose.

## 56: Does the position of the documents affect the answer?

Yes. Position effects show up in tests, and Anthropic's guidance suggests putting long documents near the top of the prompt and the question at the end. Results vary by model and task, so treat this as a starting point. Run your own test with the same questions and the document order changed.

## 57: Why rerank before you stuff the context?

A first retrieval pass is cheap but noisy. You can pull in a larger set of candidates, rerank them with a stronger model, and keep only the best few. This keeps the prompt short and reduces distractors. The reranked order can also be used as the order in the prompt, so the strongest evidence lands where the model pays the most attention.

## 58: How do you separate several documents inside one prompt?

Wrap each document in a clear tag with a source name, so the model knows where one document ends and the next begins. XML-style tags work well with Claude models. Include metadata such as the title, the version and the date, so the model can say which source it used.

```js
function wrapDocuments(docs) {
  return docs
    .map(
      (d, i) =>
        `<document index="${i + 1}">\n<source>${d.title}</source>\n<version>${d.version}</version>\n<content>\n${d.text}\n</content>\n</document>`,
    )
    .join("\n\n");
}
```

## 59: How can you get citations from long documents?

Some APIs can return citations when you send documents as structured content blocks with citations turned on. The model then links each claim to a span in the source. If your API does not offer this, ask the model to quote the exact sentence it used, and check the quote against the source text in your code.

## 60: How do you compact a long conversation in Node.js?

Keep the most recent turns as they are, and replace older turns with one summary message. Ask the model to keep decisions, open questions, names and identifiers. Store the summary in a separate field so you can check it later.

```js
const KEEP_LAST = 10;

async function compact(messages) {
  if (messages.length <= KEEP_LAST + 2) return messages;

  const older = messages.slice(0, -KEEP_LAST);
  const recent = messages.slice(-KEEP_LAST);

  const summary = await client.messages.create({
    model: "claude-sonnet-5-5",
    max_tokens: 1000,
    messages: [
      {
        role: "user",
        content:
          "Summarize this conversation. Keep decisions, open questions, names and IDs.\n\n" +
          JSON.stringify(older),
      },
    ],
  });

  const text = summary.content.find((b) => b.type === "text")?.text ?? "";
  return [
    { role: "user", content: `Summary of earlier turns:\n${text}` },
    ...recent,
  ];
}
```

## 61: How do you plan a token budget for each turn?

Split the window into fixed parts: system prompt, tools, retrieved material, history, and room for the output. Set a limit for each part, then trim the part that is over its limit by relevance, not by age. Always keep some space for the answer, because a request that runs out of room gets cut off.

## 62: How do you estimate latency for a long prompt?

Measure time to first token at several input sizes with your own model and region, then fit a simple curve. TTFT grows with input length, while output speed depends mainly on the output tokens. Use the measured curve to decide the largest prompt that still meets your latency target.

## 63: Can you give a simple example of the cost math for a document-heavy feature?

Assume a 150k-token document, 2k tokens of new question and answer per call, and 500 calls a day. Without caching, every call pays for the 150k document. With a warm cache, the document is written once and read many times, so most of the daily cost moves from full price to read price. The exact result depends on the current prices and on how often the cache expires between calls, so run the numbers with your pricing page.

## 64: How do you build cache-augmented generation in Node.js?

Load the corpus once at startup, put it in the cached system block, and reuse the same string for every question. Keep the question out of the cached part. The first call after a cold start writes the cache and later calls read it.

```js
const corpus = await loadCorpusAsText(); // fixed for the app version

export async function askCorpus(question) {
  const response = await client.messages.create({
    model: "claude-sonnet-5-5",
    max_tokens: 700,
    system: [
      {
        type: "text",
        text: "Answer only from the corpus. Say if the answer is missing.",
      },
      { type: "text", text: corpus, cache_control: { type: "ephemeral" } },
    ],
    messages: [{ role: "user", content: question }],
  });
  return response.content.find((b) => b.type === "text")?.text;
}
```

## 65: When is cache-augmented generation better than RAG?

It is a good fit when the corpus is small and stable, the same material is used for many questions, and the team wants a simple system with no index. Answers can also be more coherent, because the model sees the whole corpus at once. It is a poor fit when the corpus changes every hour or is far larger than the window.

## 66: When is RAG better than cache-augmented generation?

RAG wins when the corpus is large, when documents change often, or when each user may see only some documents. It also keeps the per-call cost bounded, since only a few chunks are sent. The trade-off is an index to maintain and retrieval errors to debug.

## 67: How do you combine a cached corpus with per-request retrieval?

Keep the stable part, such as the instructions and a small core document, in the cached prefix. Put the retrieved passages after the cache marker, because they change for each question. This way the cache still hits on the stable part, and the retrieved text adds only its own tokens.

## 68: How do you route a request between long context and retrieval?

Count the tokens of the candidate documents, and compare the total with a threshold you chose from your own evaluation. Small inputs go straight into the prompt. Large inputs go through retrieval. Add a route for questions that need the whole document, such as "summarize the full report".

```js
const LONG_CONTEXT_LIMIT = 60_000; // tokens, tuned with evals

async function chooseRoute(docs, question) {
  const { input_tokens } = await client.messages.countTokens({
    model: "claude-sonnet-5-5",
    messages: [
      { role: "user", content: docs.map((d) => d.text).join("\n") + question },
    ],
  });
  return input_tokens <= LONG_CONTEXT_LIMIT ? "stuff" : "retrieve";
}
```

## 69: What does the RULER benchmark test?

RULER is a long-context benchmark from NVIDIA, published in 2024. It extends the needle test with several task types, including multiple needles, variable tracking, aggregation over many items and multi-hop questions. Many models score well on simple retrieval but drop as the task gets harder and the length grows. It is a better test than a single needle, but it is still synthetic.

## 70: What is NoLiMa and why is it harder than a needle test?

NoLiMa is a benchmark that removes most literal word overlap between the question and the needle. The model must infer the link through world knowledge instead of matching words. Its results show that many models drop sharply as the context gets longer, even when they pass a standard needle test. It shows that keyword matching was hiding weak long-context behavior.

## 71: What do multi-round coreference tests check?

They check whether a model can track several similar items through a long conversation or document, and answer a question about the right one. For example, the model may need to return the third of several near-identical drafts. These tests catch confusion between similar items, which is a common failure in long documents.

## 72: Why do needle tests overstate long-context ability?

The needle is usually a single unusual sentence, placed in text that is unrelated to it. Real documents have many related facts, and the question often needs a combination of them. The model can find the odd sentence through surface cues, so a high score does not show it can use a whole document.

## 73: How do you measure context rot in your own app?

Keep the task fixed and vary only the input length, adding filler or more real documents while keeping the answer the same. Plot accuracy against length for each model you use. Look for the point where accuracy drops below your target, and set your input limit below that point.

```js
async function sweepLengths(cases, lengths, grade) {
  const results = [];
  for (const target of lengths) {
    let correct = 0;
    for (const c of cases) {
      const context = padToTokens(c.relevantText, c.fillerPool, target);
      const res = await client.messages.create({
        model: "claude-sonnet-5-5",
        max_tokens: 300,
        messages: [
          { role: "user", content: `${context}\n\nQuestion: ${c.question}` },
        ],
      });
      const answer = res.content.find((b) => b.type === "text")?.text ?? "";
      if (grade(answer, c.expected)) correct++;
    }
    results.push({ target, accuracy: correct / cases.length });
  }
  return results;
}
```

The helper padToTokens is yours to write. It should put the relevant text at a chosen position and fill the rest with text from the filler pool.

## 74: Why do similar distractors hurt more than random ones?

Chroma's 2025 report found that performance fell faster when the wrong passages were semantically close to the right one. In a RAG system, the retriever often returns exactly those close passages. Random filler is less harmful than near-duplicate text, so a retriever that finds plausible but wrong chunks can hurt a long-context answer as much as it helps.

## 75: How does the order of distractors change results?

Small changes in the order of passages, or in the wording of distractors, can change the answer. That makes single test runs unreliable. Shuffle the order in your evaluation and report the spread of results, not just one number.

## 76: Why should you clean input before you send it?

Web pages, PDFs and emails often carry navigation text, footers, repeated headers and markup. These add tokens and act as distractors. Stripping boilerplate and collapsing whitespace cuts cost and helps the model focus on the content that answers the question.

## 77: What is the difference between summarizing and extracting facts first?

Summarizing keeps a short version of the text, but it can drop details the question needs. Extracting facts into a structured list keeps the details, such as dates, amounts and names, with a link to the source. Extraction is often better when the later question will need exact values.

## 78: How do you keep state outside the context window?

Store the facts that must survive, such as user preferences, decisions and open tasks, in a store outside the prompt, such as a file or a database. Load only the relevant part on each call. This keeps the window small while the agent still knows what happened earlier.

## 79: What is context editing?

Context editing removes or clears parts of the context that are no longer useful, such as old tool results or old thinking blocks, while keeping the rest of the history. It is more targeted than compaction. Anthropic's API offers context editing features for this purpose, so check the current docs for the options your model supports.

## 80: Why do tool definitions matter for context cost?

Tool definitions are sent with every request and count toward the window, so a long tool list costs input tokens on every call. They also sit near the top of the prompt, so changing them breaks the cache for everything after them. Keep the list short, and load rarely used tools only when needed.

## 81: What invalidates a prompt cache?

Any change to the prefix invalidates it. That includes editing the system prompt, changing the tool list or its order, switching models, changing images in the cached part, and adding a timestamp or request ID above the cache marker. Changes after the last cache marker do not invalidate the cached part.

## 82: How do you keep a cache stable for an agent?

Treat the message history as append-only. Do not rewrite earlier turns, reorder tools, or change formatting of old content. Serialize JSON with sorted keys so the same object always produces the same bytes. Edits to old content should be made by adding a new message rather than by changing an old one.

```js
function stableJson(value) {
  if (Array.isArray(value)) return `[${value.map(stableJson).join(",")}]`;
  if (value && typeof value === "object") {
    const keys = Object.keys(value).sort();
    return `{${keys.map((k) => `${JSON.stringify(k)}:${stableJson(value[k])}`).join(",")}}`;
  }
  return JSON.stringify(value);
}
```

## 83: How do multi-tenant apps share a cache safely?

Put content that is the same for all tenants first, such as the product manual, so all tenants share the same prefix. Put tenant-specific content after it. If a tenant's private document comes first, the prefix becomes unique to that tenant and the shared part is never reused.

## 84: How does access control work in long context and in RAG?

RAG can filter by user permissions before the model sees anything. In a long-context setup, you must do the same filtering yourself before you build the prompt. If you send a document the user should not see, the model may reveal it, so permission checks belong in your code, not in the prompt.

## 85: What happens when documents change but the cache still holds the old text?

A cache entry stores the exact text, so the model keeps answering from the old version until the prefix changes or the entry expires. Include a version or hash of the corpus in the prefix, so a change creates a new prefix, and the old cache is no longer used.

## 86: How do you keep traceability with long context?

RAG gives you chunk IDs, which you can show to the user. In long context, the source is the whole document, so you need the model to point to the section or quote used. Ask for a section ID or an exact quote, then verify it in code before showing it.

## 87: How do you extract structured data from a very long document?

Split the document into sections that fit comfortably, extract the same schema from each one, and merge the results in code. Deduplicate records that appear in overlapping sections. A final check pass can catch records that were split across a boundary.

## 88: Can agentic search replace RAG for code?

For a codebase, an agent can search with grep, list files and read ranges on demand. This often beats embedding search for exact names and symbols. It costs more tool calls and tokens per question, so it works best when the codebase is local and the questions need exact matches.

## 89: What is agentic retrieval?

Agentic retrieval gives the model search tools and lets it decide what to look up, read the results and search again. It is more flexible than a fixed pipeline, but each step adds tool results to the context. Limit the number of steps and trim each result to keep the loop under control.

## 90: How do the costs of RAG and long context differ over time?

RAG pays a fixed cost to index the corpus and a smaller cost per query. Long context pays no indexing cost but a larger cost on every call. For a corpus that many users query often, RAG can be cheaper. For a single document used briefly, long context is often simpler and cheaper overall.

## 91: How can batch processing help with long inputs?

Batch APIs process many requests asynchronously at a lower price, in exchange for a delay before results are ready. This suits offline jobs such as nightly summaries or bulk extraction over long documents. Interactive features still need the normal API.

## 92: Why can a long output hit a limit even when the input fits?

The output is capped by max_tokens and by the window. A task such as rewriting a 100k-token document needs a large output, so the request can run out of room. Set max_tokens with the output in mind, and split very long outputs into parts.

## 93: How do rate limits interact with long prompts?

Many providers limit input tokens per minute as well as requests per minute. A long prompt uses a large share of the input budget with one call. If your app sends many long prompts, you can hit the input limit before the request limit, so plan concurrency around token counts.

## 94: What is the difference between prefill and decode?

Prefill is the step where the model reads the input and builds its internal state. Decode is the step where it generates output tokens one at a time. Long context mainly makes prefill slower and more costly. Long outputs mainly make decode slower.

## 95: What is position bias in comparisons?

Position bias means a model prefers an answer because of where it appears in the prompt. In a comparison of two long documents, the first or the last one may get extra weight. Swap the order across calls and average the results, or check that the verdict does not change when the order changes.

## 96: How do you compare long context and RAG fairly?

Use the same questions, the same model and the same grader. Compare answer accuracy, cost per answer, and latency at the 50th and 95th percentile. A fair test also includes questions that only need a small part of the corpus, because those show where retrieval helps most.

## 97: How do you run an A/B test on the two approaches?

Route a small share of real traffic to each approach, and track accuracy with a feedback signal, cost and latency. Keep the test long enough to cover the normal traffic pattern, including peaks that could trigger rate limits. Log which route each answer used, so you can slice the results later.

## 98: What should you log for each long-context call?

Log the input and output token counts, the cache read and write counts, the model, the route taken, the time to first token and the total time. These let you find features where the prompt grew, where the cache stopped hitting and where latency went up.

## 99: Why can the model quote the wrong version of a document?

When a corpus holds several versions of the same policy or manual, the model may see all of them and blend them. The text looks similar, so the model cannot tell which one is current. Filter to the current version before building the prompt, and include the version number in the text each time.

## 100: How would you choose between stuffing and retrieval for a support assistant?

Start by counting the size of the help center and how often it changes. If the whole help center is small and changes weekly, a cached long-context prompt may be simple and accurate. If it is large, or the answers must respect account-specific rules, use retrieval with permission filters. In both cases, measure accuracy on real support tickets and keep the prompt under the length where accuracy holds up.

# Advanced Questions (101-150)

## 101: Why does attention cost grow with input length?

In standard self-attention, each token attends to every earlier token, so compute and memory for the attention scores grow with the square of the sequence length. Inference engines avoid recomputing old keys and values by storing them in a KV cache, so each new token costs roughly linear work. Long prompts still make prefill expensive, and the KV cache itself grows with length, which limits how many requests fit on one accelerator.

## 102: How does the KV cache size scale with context length?

For each token, the cache stores a key and a value vector per layer and per KV head. The total size is roughly the number of tokens times layers times KV heads times head dimension times two times the bytes per value. Grouped-query attention and multi-query attention reduce the KV heads, which shrinks the cache. A 1M-token request can need a large share of accelerator memory for this cache alone, so long-context serving is often limited by memory before compute.

## 103: What is the difference between prefix caching in an inference engine and prompt caching in an API?

Both reuse the KV state of a shared prefix. Engines such as vLLM hash fixed-size blocks of tokens and reuse matching blocks across requests on the same server. An API prompt cache is a managed version of the same idea, with explicit markers, a lifetime and a billing rule. The engine decides what it can keep under memory pressure, while the API promises a specific lifetime and pricing for marked prefixes.

## 104: How do you think about the cache write premium?

A write costs more than a normal input token, so caching has a fixed upfront cost. If the prefix is read k times after one write at multiplier w and read multiplier r, caching costs w + k r against k + 1 without caching. The break-even read count is (w - 1) / (1 - r). For a 1.25 write and a 0.1 read, that is about 0.28, so one reuse is enough. The formula helps you pick the cache lifetime, because a longer lifetime raises the write cost and needs more reads to pay off.

## 105: Why might a cache lifetime be too short for your traffic?

Cache entries expire after the lifetime ends without a read. If requests for one prefix arrive every 8 minutes, a 5-minute lifetime expires between them, and every call pays a write. In that case the cache costs more than no cache. Measure the inter-arrival time per prefix, then choose a lifetime that covers the typical gap, or send a keep-warm request before a known burst.

## 106: What is the risk of putting dynamic data inside a cached prefix?

Each new value creates a new prefix, so the cache never hits and you pay the write premium on every call. Worse, the cache fills with entries that nobody reads again. Keep per-request values after the last breakpoint. If a value must be early in the prompt, move it into a message after the cached block.

## 107: How does a cache breakpoint interact with tool definitions and the system prompt?

The prompt is processed in a fixed order, usually tools, then the system prompt, then messages. A breakpoint caches everything up to and including the marked block. If you put a breakpoint after the system prompt and a second one after the stable history, a change to the latest user turn only invalidates the tail. Use one breakpoint per stable layer, so changes in a lower layer do not invalidate the upper ones more than needed.

## 108: Why is "lost in the middle" a property of attention and position, not only of training data?

Positional encodings such as rotary embeddings give each token a position signal, and attention patterns learned in training tend to favor the start of the sequence and the recent tokens. Models trained on shorter sequences and then extended with position interpolation or similar methods may keep these biases. Liu and colleagues observed the U-shape across several models, which points to a general pattern and not a single bug. Data mix and instruction tuning also shape it, so the exact curve differs by model.

## 109: How do context extension methods such as position interpolation and YaRN work at a high level?

A model trained on a fixed length can handle a longer one if its position encodings are rescaled. Position interpolation compresses the positions so the longer sequence falls inside the range seen in training. YaRN changes the scaling per frequency band and adds a temperature term, which keeps the short-range behavior. Both are followed by some fine-tuning on longer data. A model with a large advertised window may have been tuned with these methods, so test the effective length yourself.

## 110: What is the difference between the advertised context window and the effective context length?

The advertised window is the maximum number of tokens the API accepts. The effective length is the longest input where the model still meets your accuracy target on your task. The gap can be large. Benchmarks such as RULER report separate scores at several lengths for this reason. In design, set your input limit at the effective length, not at the advertised one.

## 111: How do RULER, NoLiMa and HELMET differ from each other?

RULER adds several synthetic task types to the needle test, including multiple needles, tracking and aggregation, and it reports results across many lengths. NoLiMa removes literal word overlap between the question and the needle, so the model must link them through knowledge. HELMET groups many application-style tasks, such as retrieval-augmented question answering, summarization and in-context learning, and reports them across lengths. Use RULER-style tests to find the length limit, NoLiMa to check whether retrieval is only keyword matching, and HELMET-style tests to see if the model works on tasks like yours.

## 112: How would you design a long-context eval for multi-hop questions?

Build questions that need two or three facts placed far apart in the input. Place each fact at varied depths, and include related distractors that look like the right fact. Score the final answer and also the intermediate facts when you can, so you can see which hop fails. Repeat each case with shuffled order to measure variance. Report accuracy by length and by number of hops.

## 113: What is the difference between retrieval accuracy and answer accuracy?

Retrieval accuracy measures whether the right passage was in the input or returned by the retriever. Answer accuracy measures whether the final answer is right. In long context, you can measure whether the model cites the right span. A model can find the fact and still answer wrong, and a retriever can find the fact and the model can still ignore it. Track both, so you know which layer to fix.

## 114: How do distractors change the shape of the degradation curve?

Chroma's 2025 report found that degradation accelerated as the semantic similarity between the question and the distractors grew, and that adding distractors made results worse even at moderate lengths. Random filler and hard distractors produce different curves, so one filler-based test can hide the real failure. Build an eval with hard negatives drawn from your own corpus, because that is the situation a retriever creates.

## 115: What is the role of the retriever in a hybrid system with a long-context model?

The retriever acts as a filter that raises the share of relevant tokens in the window. A strong long-context model can take a larger candidate set than a small model, so you can retrieve more and rerank less aggressively. The retriever still decides what the model can ever see, so its recall caps the answer quality. Measure recall at the chunk or section level against the set the model receives.

## 116: How do you choose the unit of retrieval when the model can read large sections?

Index small units for matching, such as sentences or short chunks, then return the surrounding section to the model. This is parent document retrieval, and the parent size is the knob. Make the parent big enough to hold the answer and its local context, but small enough that the total stays below the effective length. Test several parent sizes with your evals, because the best size depends on how the source document is structured.

## 117: What is contextual retrieval and how does it relate to prompt caching?

Contextual retrieval prepends a short generated description to each chunk, such as the document title and where the chunk sits, before embedding and indexing. Anthropic described this method in 2024 and reported large drops in retrieval failures when combined with BM25. Generating a description for every chunk means sending the whole document once per chunk, so the document prefix is cached and each chunk call reads it at a low price. Without caching, the indexing cost can be very high.

## 118: How do you handle a corpus that is too big for the window but has many small, related documents?

Use a tiered design. First, retrieve candidate documents by metadata or a document-level index. Then load the full text of the top few documents into the window, and use chunk-level retrieval only for the largest ones. This keeps the long-context benefit for the material that needs it, and keeps the total prompt within the effective length.

## 119: What is the difference between graph-based retrieval and long context for multi-hop questions?

A knowledge graph stores entities and relations, so a query can follow links across documents with a fixed number of hops. Long context gives the model the text and lets it do the linking. The graph is cheaper per query and easier to audit, but it needs extraction and maintenance. Long context needs no schema but relies on the model to link facts across a large input. Teams sometimes use a graph to pick the documents and long context to reason over them.

## 120: How does prompt injection change the risk of long-context systems?

Long documents often come from users or the web, so they can carry instructions meant for the model. The more text you include, the more chances an attacker has to hide an instruction. A retriever can also return a poisoned chunk. Mitigations include separating data from instructions with clear tags, limiting what tools the model can call after reading untrusted text, and treating model output that cites untrusted sources as untrusted too.

## 121: Can caching leak data across users?

Caches are scoped by the provider's rules, and Anthropic's docs describe how cache isolation works. Check the current wording before you rely on it, because the rules have changed over time. Even so, your own design can leak data. If one tenant's private text sits in a prefix and another tenant can cause the same prefix to be read, timing or cost differences can reveal information. Keep private content after the shared prefix, and check the provider's isolation rules before you build on them.

## 122: What is the trade-off between a single large call and many smaller calls for a long document?

A single call lets the model connect facts across the whole document, but it puts all the load on one pass, and long-context accuracy can drop. Several smaller calls are easier to check and can run in parallel, but they lose cross-section links unless you add a merge step. For a task that needs global reasoning, such as finding contradictions, a single call or a hierarchical merge is often needed. For extraction, many calls with a merge step are usually better.

## 123: How do you design a hierarchical summary for a document too long for one pass?

Split the document into sections, summarize each section with its heading, then summarize groups of section summaries, and repeat until the top summary fits. Keep pointers from each summary to its source section. Answers can then start from the top summary, follow pointers down, and read the source section when the detail matters. Test that key facts survive each level, because each summary step can drop them.

## 124: What is server-side compaction and how does it differ from client-side summarization?

Server-side compaction is a provider feature where the API summarizes earlier parts of a conversation and replaces them with a compact form, so the session can continue past the window limit. Client-side summarization does the same in your code, with your prompt and your storage. Server-side keeps the logic in one place and can use the provider's own format. Client-side gives you full control over what is kept, what is logged and how the summary is checked.

## 125: What should a compaction summary keep?

Keep the goal, constraints, decisions with their reasons, open tasks, file paths and identifiers, error messages that still matter, and the last state of each tool. Drop repeated tool output, dead ends that are settled and chit-chat. Test a compaction step with a replay: run a few later questions against the compacted history and compare the answers with the full history.

## 126: How does context editing differ from compaction?

Context editing removes or clears specific parts of the history, such as old tool results or thinking blocks, while the rest stays as written. Compaction rewrites a range of turns into a summary. Editing is precise and keeps the original wording of what remains. Compaction handles long histories where many small parts add up. Many agents use editing first and compaction when editing is not enough.

## 127: How do you reduce the cost of tool results in an agent loop?

Trim each result to the fields the model needs, return a summary plus an ID for the full result, and store the full output outside the window. Put a cap on bytes per result, and mark truncated results so the model knows to ask for more. Large results that are reused should be pinned in a notes file rather than repeated in each turn.

## 128: What is a context budget and how do you enforce it?

A context budget is a fixed maximum for each part of the prompt, set from your effective length and your cost target. Enforce it in code before each call. Count tokens with the counting endpoint, and when a part is over budget, apply a rule such as drop oldest, summarize or retrieve less. Log every trim, so you can tell when the budget is too small.

## 129: How does the cost math change when output is long?

Output tokens cost more per token than input, and they are generated one at a time, so a long answer adds both cost and latency. A task that needs a 20k-token output from a 100k-token input may cost more in output than in input, even with caching. Keep the output short where you can, use structured output for data, and split very long outputs into parts that run in parallel.

## 130: How do you model latency for a streaming long-context feature?

Latency has two parts: time to first token, which grows with input length and falls with a cache hit, and output time, which depends on output length and throughput. Users notice the first part most in chat. For a feature where the user waits for the full answer, both parts matter. Measure both at the percentiles you care about, and set the input budget so that the p95 time to first token meets your target.

## 131: How does caching affect the time to first token?

A cache hit skips the prefill work for the cached prefix, so only the new tokens need processing. For a long document, this can cut the time to first token a lot. Caching does not change output speed. The benefit is largest when the cached prefix is long and the new part is short, which is the usual case for document question answering.

## 132: When is the batch interface a better fit than real-time calls for long documents?

Batch processing is a good fit for jobs where the result is not needed right away, such as indexing, bulk extraction, nightly reports and offline evals. It costs less per token and does not compete with user traffic for rate limits. It is a poor fit for chat or any step where the next action depends on the answer. Many systems use both: real-time for user requests, batch for everything else.

## 133: How do rate limits and concurrency limits shape a long-context design?

Input tokens per minute can be the binding limit, so the number of concurrent long calls is capped by the token budget, not by the request count. Use a token-aware queue, retry with backoff on rate-limit errors, and cap the length of each prompt so a single call cannot starve others. Track the cost of each queued job by its token count.

## 134: How do you decide between a larger model with long context and a smaller model with retrieval?

Compare them on the same eval, at the same cost per answer and the same latency target. The larger model may need fewer retrieval steps, but its per-token price is higher. The smaller model with a good retriever may be cheaper but miss cross-document links. Include a set of questions that need global reasoning, because this is where the two approaches diverge most.

## 135: What is the difference between memory and retrieval for an assistant?

Memory stores facts about the user or a project in a small structured store, and loads them into the prompt when relevant. Retrieval searches a large corpus per question. Memory is small, personal and updated often. Retrieval is large and mostly read-only. Mixing them up leads to bugs such as stale preferences being treated as document facts, so keep their stores and their prompt sections separate.

## 136: How do you handle contradictions between two long documents?

Long-context models may pick one source without saying so. Ask the model to list claims from each source with their locations, then to compare the claims and flag conflicts. In code, check that each claim has a valid citation. Where the documents disagree on dates or amounts, show both values to the user instead of choosing one.

## 137: How do you grade long-form answers that cite a long document?

Use a grader that checks each claim in the answer against the cited span, and checks that the span supports the claim. Exact-match grading fails for summaries and synthesis, so use a rubric with examples and check the grader against human labels. Keep the grader on a fixed model version, because changes in the grader change the scores.

## 138: What is the risk of relying on the model to judge its own long-context output?

Models tend to judge their own answers as correct, and they can be fooled by fluent but wrong text. A judge that reads the same long context can also miss the same facts the answerer missed. Use a separate judge, check its agreement with humans on a sample, and grade the cited spans with code where possible.

## 139: How would you migrate a RAG system to long context without losing quality?

Run both systems on the same eval set and compare accuracy, cost and latency at the percentiles you need. Start with the questions that retrieval gets wrong, since those are the ones long context might fix. Keep the retriever as a fallback for large corpora. Roll out by route, with a metric that alerts you when answer quality drops.

## 140: How would you explain to a manager why a 1M-token window does not remove the need for retrieval?

A large window removes the hard limit, but it does not remove the cost per call, the latency per call, or the accuracy drop as the input grows. Retrieval also gives access control, citations and the ability to update one document without changing the rest. For a small corpus, long context may be enough. For a large corpus, the window is still too small or too expensive to fill on every call.

## 141: What is a cold start problem for a cache-augmented system?

When the cache is cold, the first request writes the whole corpus at the write price, and that request is slow. If many users arrive at once after a deploy, they may all try to write the same prefix. Warm the cache with a request after each deploy, and spread traffic so the first writes do not all hit at the same moment.

## 142: How do you test a deploy that changes the corpus for a cache-augmented system?

Version the corpus with a hash and put the version in the cached prefix. Deploy the new corpus, run a warm-up request, and run the regression set against the new version. Keep the old version available until the new one passes, so a rollback is a config change and not a rebuild.

## 143: How do you handle a model upgrade in a long-context system?

A new model may have a different effective length, a different position bias and different cache rules. Re-run the length sweep, the eval set and the cost model before switching. Check the cache minimums and multipliers for the new model. Do not assume that a larger window means better answers at every length.

## 144: How do you choose the cache lifetime for a feature with bursty traffic?

Look at the distribution of gaps between calls for each prefix. If most gaps are short but some are long, the cost of the longer lifetime may pay off for a hot document and not for a cold one. You can use different lifetimes for different prefixes, based on their read rates. Recheck the choice every few weeks, because traffic patterns change.

## 145: What monitoring signals show that a long-context feature is degrading?

Watch answer quality on a sampled set with graded answers, the share of calls that hit the cache, the input token distribution, the time to first token at the p95 level, and the rate of model_context_window_exceeded or prompt-too-long errors. A rise in input length with no change in quality can signal a prompt that grew by accident. A drop in cache hits can signal a prefix change.

## 146: How do you protect a long-context feature from unbounded input growth?

Set a hard input cap in code, a token budget per part, and a per-user daily limit. Reject or summarize inputs over the cap with a clear message. Run a check in the build that fails when a prompt template grows past its budget. Growth often comes from a new field added to the prompt, so review prompt changes like code changes.

## 147: How would you design the context for a coding agent working on a large repository?

Keep the stable parts cached: the system prompt, tool definitions and a short repository map. Load files on demand through search and reads, not by stuffing the repo. Keep a notes file for decisions and progress outside the window. Compact the history when it grows, trim tool output, and keep the most recent edits and errors in full, since they matter most for the next step.

## 148: How do you evaluate whether a summary of earlier turns is good enough?

Pick a set of later questions that depend on facts from the early turns. Answer each one with the full history and with the compacted history, then compare them with a grader. Also check that decisions, names and IDs survive, because those are the first things lost. Re-run the test whenever the summary prompt changes.

## 149: What architecture would you pick for a legal research assistant over a 300-document case file?

Use a hybrid design. Build a document index with metadata such as date, parties and document type, and use it to narrow the set for each question. Load the relevant documents in full with a cached prefix for the case summary and the rules that apply, and retrieve smaller chunks only for the largest exhibits. Require citations to page and paragraph, verify them in code, and keep access rules in the retrieval layer. Evaluate with questions that need several documents and with questions that have contradictory sources.

## 150: What would you check first if long-context answers got worse after a prompt change?

Check the token count of the prompt, because a longer prompt is the most common cause. Then check whether the cache hit rate dropped, which means a prefix changed. Next, check where the key facts sit in the new prompt, since moving them to the middle can cause a position effect. Finally, rerun the length sweep and the eval set to see whether the effective length shrank. Only then tune the wording of the prompt.
