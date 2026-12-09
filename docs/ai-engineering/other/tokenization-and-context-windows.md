# Tokenization and Context Windows Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. Tokens and context windows affect cost, speed and answer quality, so they come up in almost every LLM interview. The answers describe how tokenizers and context windows work as of late 2026. Code examples use Node.js. Exact limits change between model releases, so check the provider's current docs before you rely on a number.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a token in a large language model?](#1-what-is-a-token-in-a-large-language-model)
- [2: Why do language models use tokens instead of words or characters?](#2-why-do-language-models-use-tokens-instead-of-words-or-characters)
- [3: How does byte pair encoding build a tokenizer vocabulary?](#3-how-does-byte-pair-encoding-build-a-tokenizer-vocabulary)
- [4: About how many characters are in one English token?](#4-about-how-many-characters-are-in-one-english-token)
- [5: Why does "the" use one token but "unbelievably" use several?](#5-why-does-the-use-one-token-but-unbelievably-use-several)
- [6: What is a context window?](#6-what-is-a-context-window)
- [7: What is the difference between input tokens and output tokens?](#7-what-is-the-difference-between-input-tokens-and-output-tokens)
- [8: What unit is a context window measured in?](#8-what-unit-is-a-context-window-measured-in)
- [9: Why do two models give different token counts for the same text?](#9-why-do-two-models-give-different-token-counts-for-the-same-text)
- [10: How do you count tokens for a string in Node.js with js-tiktoken?](#10-how-do-you-count-tokens-for-a-string-in-nodejs-with-js-tiktoken)
- [11: Why is string length a poor estimate of token count?](#11-why-is-string-length-a-poor-estimate-of-token-count)
- [12: What is max_tokens, and how is it different from the context window?](#12-what-is-max_tokens-and-how-is-it-different-from-the-context-window)
- [13: Does the system prompt count toward the context window?](#13-does-the-system-prompt-count-toward-the-context-window)
- [14: Do tool definitions count toward the context window?](#14-do-tool-definitions-count-toward-the-context-window)
- [15: What is a special token?](#15-what-is-a-special-token)
- [16: What is chat template overhead?](#16-what-is-chat-template-overhead)
- [17: Why do tokens matter for the cost of an LLM request?](#17-why-do-tokens-matter-for-the-cost-of-an-llm-request)
- [18: What happens when the input is larger than the context window?](#18-what-happens-when-the-input-is-larger-than-the-context-window)
- [19: How do you count tokens for a Claude request in Node.js?](#19-how-do-you-count-tokens-for-a-claude-request-in-nodejs)
- [20: Is the token count from the Anthropic count endpoint exact?](#20-is-the-token-count-from-the-anthropic-count-endpoint-exact)
- [21: What is a vocabulary size, and why does it matter?](#21-what-is-a-vocabulary-size-and-why-does-it-matter)
- [22: What do encode and decode mean for a tokenizer?](#22-what-do-encode-and-decode-mean-for-a-tokenizer)
- [23: Why can a single emoji use several tokens?](#23-why-can-a-single-emoji-use-several-tokens)
- [24: Why do leading spaces matter in tokenization?](#24-why-do-leading-spaces-matter-in-tokenization)
- [25: How are numbers tokenized?](#25-how-are-numbers-tokenized)
- [26: What is a cached input token?](#26-what-is-a-cached-input-token)
- [27: What can a large context window let you do?](#27-what-can-a-large-context-window-let-you-do)
- [28: Why is a token count different from a word count?](#28-why-is-a-token-count-different-from-a-word-count)
- [29: What is a stop token?](#29-what-is-a-stop-token)
- [30: How does streaming relate to tokens?](#30-how-does-streaming-relate-to-tokens)
- [31: Do embedding models have a token limit?](#31-do-embedding-models-have-a-token-limit)
- [32: How does conversation history increase token use?](#32-how-does-conversation-history-increase-token-use)
- [33: What is truncation in the context of LLMs?](#33-what-is-truncation-in-the-context-of-llms)
- [34: What is a sliding window of messages?](#34-what-is-a-sliding-window-of-messages)
- [35: Why does JSON use more tokens than plain text?](#35-why-does-json-use-more-tokens-than-plain-text)
- [36: How does whitespace affect code token counts?](#36-how-does-whitespace-affect-code-token-counts)
- [37: Do images use tokens?](#37-do-images-use-tokens)
- [38: What is a token budget?](#38-what-is-a-token-budget)
- [39: Why should you reserve space for the output?](#39-why-should-you-reserve-space-for-the-output)
- [40: What is a beginning of sequence token?](#40-what-is-a-beginning-of-sequence-token)
- [41: What does it mean that a tokenizer is lossless?](#41-what-does-it-mean-that-a-tokenizer-is-lossless)
- [42: What is byte fallback?](#42-what-is-byte-fallback)
- [43: How do you estimate token count without a tokenizer?](#43-how-do-you-estimate-token-count-without-a-tokenizer)
- [44: What is a token ID?](#44-what-is-a-token-id)
- [45: Why is the context window a hard limit?](#45-why-is-the-context-window-a-hard-limit)
- [46: How do chunk sizes in retrieval relate to tokens?](#46-how-do-chunk-sizes-in-retrieval-relate-to-tokens)
- [47: How do tokens affect response latency?](#47-how-do-tokens-affect-response-latency)
- [48: What is a stop sequence?](#48-what-is-a-stop-sequence)
- [49: Can a model see the tokens it has already generated?](#49-can-a-model-see-the-tokens-it-has-already-generated)
- [50: What is a bounded conversation memory?](#50-what-is-a-bounded-conversation-memory)

### Moderate Questions (51-100)

- [51: How do you count tokens before sending a request in Node.js?](#51-how-do-you-count-tokens-before-sending-a-request-in-nodejs)
- [52: How do you trim chat history to fit a token budget?](#52-how-do-you-trim-chat-history-to-fit-a-token-budget)
- [53: How do you choose a chunk size for retrieval in tokens?](#53-how-do-you-choose-a-chunk-size-for-retrieval-in-tokens)
- [54: What is chunk overlap, and how big should it be?](#54-what-is-chunk-overlap-and-how-big-should-it-be)
- [55: How do you count tokens for a request that includes tools?](#55-how-do-you-count-tokens-for-a-request-that-includes-tools)
- [56: How do you split a long text by tokens instead of characters?](#56-how-do-you-split-a-long-text-by-tokens-instead-of-characters)
- [57: How does the cost of cached input compare with fresh input?](#57-how-does-the-cost-of-cached-input-compare-with-fresh-input)
- [58: How do you use prompt caching to keep a long system prompt cheap?](#58-how-do-you-use-prompt-caching-to-keep-a-long-system-prompt-cheap)
- [59: How should an app handle a request that is too long?](#59-how-should-an-app-handle-a-request-that-is-too-long)
- [60: What is map-reduce summarization for long documents?](#60-what-is-map-reduce-summarization-for-long-documents)
- [61: How do you estimate tokens for a PDF or image input?](#61-how-do-you-estimate-tokens-for-a-pdf-or-image-input)
- [62: Why should static content come first in a prompt?](#62-why-should-static-content-come-first-in-a-prompt)
- [63: How do you budget max_tokens for a structured JSON answer?](#63-how-do-you-budget-max_tokens-for-a-structured-json-answer)
- [64: How do reasoning or thinking tokens affect cost and context?](#64-how-do-reasoning-or-thinking-tokens-affect-cost-and-context)
- [65: How does switching models affect token counts?](#65-how-does-switching-models-affect-token-counts)
- [66: How do you read token usage from an API response in Node.js?](#66-how-do-you-read-token-usage-from-an-api-response-in-nodejs)
- [67: How do you log token usage per user or per feature?](#67-how-do-you-log-token-usage-per-user-or-per-feature)
- [68: What is a token quota, and how do you enforce it?](#68-what-is-a-token-quota-and-how-do-you-enforce-it)
- [69: When should you choose truncation over summarization?](#69-when-should-you-choose-truncation-over-summarization)
- [70: How do token budgets work with multilingual text?](#70-how-do-token-budgets-work-with-multilingual-text)
- [71: Why do tool definitions and JSON schemas use up the budget?](#71-why-do-tool-definitions-and-json-schemas-use-up-the-budget)
- [72: How do you test that a prompt still fits after a template change?](#72-how-do-you-test-that-a-prompt-still-fits-after-a-template-change)
- [73: How many retrieved chunks should you include in the context?](#73-how-many-retrieved-chunks-should-you-include-in-the-context)
- [74: What is the difference between a hard limit and a soft target for context size?](#74-what-is-the-difference-between-a-hard-limit-and-a-soft-target-for-context-size)
- [75: Where should you place the user question in a long prompt?](#75-where-should-you-place-the-user-question-in-a-long-prompt)
- [76: How do you use streaming with a token budget?](#76-how-do-you-use-streaming-with-a-token-budget)
- [77: How does tokenization affect code generation?](#77-how-does-tokenization-affect-code-generation)
- [78: How do you safely truncate a string in JavaScript without breaking characters?](#78-how-do-you-safely-truncate-a-string-in-javascript-without-breaking-characters)
- [79: How do you count tokens when an app supports several models?](#79-how-do-you-count-tokens-when-an-app-supports-several-models)
- [80: How do batch APIs change the token economics?](#80-how-do-batch-apis-change-the-token-economics)
- [81: How do you keep a chat app inside the context window?](#81-how-do-you-keep-a-chat-app-inside-the-context-window)
- [82: How do you use token counts in CI to catch prompt bloat?](#82-how-do-you-use-token-counts-in-ci-to-catch-prompt-bloat)
- [83: How should a client react to a context length error?](#83-how-should-a-client-react-to-a-context-length-error)
- [84: How do you estimate output tokens for pricing?](#84-how-do-you-estimate-output-tokens-for-pricing)
- [85: Why can the same prompt cost differently across providers?](#85-why-can-the-same-prompt-cost-differently-across-providers)
- [86: How do you trim tool outputs before sending them back to the model?](#86-how-do-you-trim-tool-outputs-before-sending-them-back-to-the-model)
- [87: How do you handle a very long tool result?](#87-how-do-you-handle-a-very-long-tool-result)
- [88: When should you write a memory summary?](#88-when-should-you-write-a-memory-summary)
- [89: How do you choose the input limit for an embedding model?](#89-how-do-you-choose-the-input-limit-for-an-embedding-model)
- [90: How do you cap input size in an HTTP API route?](#90-how-do-you-cap-input-size-in-an-http-api-route)
- [91: What is a rolling window with pinned messages?](#91-what-is-a-rolling-window-with-pinned-messages)
- [92: How do you count tokens for text that arrives as a stream in Node.js?](#92-how-do-you-count-tokens-for-text-that-arrives-as-a-stream-in-nodejs)
- [93: Why should you not assume one context size for all models?](#93-why-should-you-not-assume-one-context-size-for-all-models)
- [94: What is a token-based rate limit?](#94-what-is-a-token-based-rate-limit)
- [95: How do you share token logic between a frontend and a backend?](#95-how-do-you-share-token-logic-between-a-frontend-and-a-backend)
- [96: How does whitespace formatting change token counts?](#96-how-does-whitespace-formatting-change-token-counts)
- [97: Why should you count with the real model tokenizer?](#97-why-should-you-count-with-the-real-model-tokenizer)
- [98: How do you show token usage to end users?](#98-how-do-you-show-token-usage-to-end-users)
- [99: How much safety margin should a token budget have?](#99-how-much-safety-margin-should-a-token-budget-have)
- [100: What should a test plan for token limits cover?](#100-what-should-a-test-plan-for-token-limits-cover)

### Advanced Questions (101-150)

- [101: How does attention cost scale with context length?](#101-how-does-attention-cost-scale-with-context-length)
- [102: What is the KV cache, and how does it grow with tokens?](#102-what-is-the-kv-cache-and-how-does-it-grow-with-tokens)
- [103: Why do models lose accuracy in the middle of long contexts?](#103-why-do-models-lose-accuracy-in-the-middle-of-long-contexts)
- [104: What are needle-in-a-haystack tests, and what are their limits?](#104-what-are-needle-in-a-haystack-tests-and-what-are-their-limits)
- [105: How does byte-level BPE training work in detail?](#105-how-does-byte-level-bpe-training-work-in-detail)
- [106: How do byte-level tokenizers avoid unknown tokens?](#106-how-do-byte-level-tokenizers-avoid-unknown-tokens)
- [107: What is the trade-off between vocabulary size and sequence length?](#107-what-is-the-trade-off-between-vocabulary-size-and-sequence-length)
- [108: How does pre-tokenization affect the final tokens?](#108-how-does-pre-tokenization-affect-the-final-tokens)
- [109: Why do tokenizers group digits into chunks?](#109-why-do-tokenizers-group-digits-into-chunks)
- [110: What are glitch tokens, and why do they appear?](#110-what-are-glitch-tokens-and-why-do-they-appear)
- [111: Why can a trailing space at the end of a prompt hurt the output?](#111-why-can-a-trailing-space-at-the-end-of-a-prompt-hurt-the-output)
- [112: How does positional encoding limit the context length?](#112-how-does-positional-encoding-limit-the-context-length)
- [113: How does context extension with RoPE scaling work?](#113-how-does-context-extension-with-rope-scaling-work)
- [114: What is the difference between prefill and decode, and how do tokens drive each?](#114-what-is-the-difference-between-prefill-and-decode-and-how-do-tokens-drive-each)
- [115: Why does time to first token depend on input length?](#115-why-does-time-to-first-token-depend-on-input-length)
- [116: How does prefix caching work on the server side?](#116-how-does-prefix-caching-work-on-the-server-side)
- [117: How do you design an eviction policy for a context window?](#117-how-do-you-design-an-eviction-policy-for-a-context-window)
- [118: What does context compression lose?](#118-what-does-context-compression-lose)
- [119: How do you evaluate a long-context system beyond needle tests?](#119-how-do-you-evaluate-a-long-context-system-beyond-needle-tests)
- [120: Why might a 1M-token window still be a bad default for every request?](#120-why-might-a-1m-token-window-still-be-a-bad-default-for-every-request)
- [121: How does tokenization affect multilingual fairness?](#121-how-does-tokenization-affect-multilingual-fairness)
- [122: How do you model cost per request with cached and uncached tokens?](#122-how-do-you-model-cost-per-request-with-cached-and-uncached-tokens)
- [123: What is tokenizer drift, and how do you handle it when a model updates?](#123-what-is-tokenizer-drift-and-how-do-you-handle-it-when-a-model-updates)
- [124: What causes the partial UTF-8 problem when streaming tokens?](#124-what-causes-the-partial-utf-8-problem-when-streaming-tokens)
- [125: How do you design a token budget manager for a multi-tenant service?](#125-how-do-you-design-a-token-budget-manager-for-a-multi-tenant-service)
- [126: How do reasoning tokens affect the context window over a multi-step task?](#126-how-do-reasoning-tokens-affect-the-context-window-over-a-multi-step-task)
- [127: How do you design retrieval so the context holds the right tokens?](#127-how-do-you-design-retrieval-so-the-context-holds-the-right-tokens)
- [128: How do you protect against prompt injection hidden in a long context?](#128-how-do-you-protect-against-prompt-injection-hidden-in-a-long-context)
- [129: How do you choose between a long context and RAG?](#129-how-do-you-choose-between-a-long-context-and-rag)
- [130: What is the lost-in-the-middle problem in RAG ordering?](#130-what-is-the-lost-in-the-middle-problem-in-rag-ordering)
- [131: What is the risk of summarization chains losing information?](#131-what-is-the-risk-of-summarization-chains-losing-information)
- [132: How do you measure the effective context length for your own task?](#132-how-do-you-measure-the-effective-context-length-for-your-own-task)
- [133: What are sparse and linear attention approaches, in brief?](#133-what-are-sparse-and-linear-attention-approaches-in-brief)
- [134: How do you design a conversation store for unlimited history?](#134-how-do-you-design-a-conversation-store-for-unlimited-history)
- [135: How do you handle a streamed tool call whose JSON is cut off?](#135-how-do-you-handle-a-streamed-tool-call-whose-json-is-cut-off)
- [136: How do you guard against token count mismatches between client and server?](#136-how-do-you-guard-against-token-count-mismatches-between-client-and-server)
- [137: How do max output tokens and stop sequences prevent cost blowups?](#137-how-do-max-output-tokens-and-stop-sequences-prevent-cost-blowups)
- [138: How do you benchmark tokens per second for your model?](#138-how-do-you-benchmark-tokens-per-second-for-your-model)
- [139: What is prompt compression, and how does it work?](#139-what-is-prompt-compression-and-how-does-it-work)
- [140: What is token healing, and why does it matter?](#140-what-is-token-healing-and-why-does-it-matter)
- [141: How does constrained decoding interact with tokens?](#141-how-does-constrained-decoding-interact-with-tokens)
- [142: How do you extend a tokenizer for a custom domain?](#142-how-do-you-extend-a-tokenizer-for-a-custom-domain)
- [143: Why does the tokenizer matter for code versus natural language?](#143-why-does-the-tokenizer-matter-for-code-versus-natural-language)
- [144: How do you estimate GPU memory for a long context on a self-hosted model?](#144-how-do-you-estimate-gpu-memory-for-a-long-context-on-a-self-hosted-model)
- [145: What is the cost of quadratic attention compared with linear approaches?](#145-what-is-the-cost-of-quadratic-attention-compared-with-linear-approaches)
- [146: How do you set a service level target around context length?](#146-how-do-you-set-a-service-level-target-around-context-length)
- [147: How do you order retrieved chunks to reduce position bias?](#147-how-do-you-order-retrieved-chunks-to-reduce-position-bias)
- [148: How do you check that your token counts match the billing data?](#148-how-do-you-check-that-your-token-counts-match-the-billing-data)
- [149: What can go wrong when a truncated tool result cuts JSON in half?](#149-what-can-go-wrong-when-a-truncated-tool-result-cuts-json-in-half)
- [150: A support chatbot's cost doubled after a release. How do you investigate?](#150-a-support-chatbots-cost-doubled-after-a-release-how-do-you-investigate)

---

# Easy Questions (1-50)

## 1: What is a token in a large language model?

A token is the basic unit of text that a model reads and writes. It can be a whole word, a part of a word, a number, a punctuation mark or a space. The model never sees raw characters directly. It sees a list of token IDs, and each ID maps to one entry in the tokenizer's vocabulary.

## 2: Why do language models use tokens instead of words or characters?

Words alone make the vocabulary huge and leave many unknown words. Single characters make sequences very long, which makes the model slower and less able to track meaning across a long text. Tokens sit in the middle: common words get one token, and rare words are split into smaller pieces that the model can still handle.

## 3: How does byte pair encoding build a tokenizer vocabulary?

Byte pair encoding, or BPE, starts with single bytes or characters. It counts which pair of neighboring symbols appears most often in a large training corpus, merges that pair into one new symbol, and repeats the process until the vocabulary reaches a target size. The merge rules learned during training are then used to split new text the same way.

## 4: About how many characters are in one English token?

A common rule of thumb for English text is about four characters per token, or roughly three quarters of a word. This is only an average. Short common words can be one token, while long names, code identifiers and rare words can use several tokens. Use a real tokenizer when you need an exact count.

## 5: Why does "the" use one token but "unbelievably" use several?

BPE keeps frequent strings as single entries in the vocabulary because it saw them often during training. "the" is very common, so it has its own token. "unbelievably" is rarer as a whole, so the tokenizer splits it into pieces such as "un", "believ" and "ably". The exact split depends on the tokenizer.

## 6: What is a context window?

The context window is the maximum number of tokens a model can handle in one request. It holds everything the model can attend to at once: the system prompt, the conversation history, any documents you pass in, tool definitions and the answer being generated. If the total goes past the window, the request fails or the older content has to be removed.

## 7: What is the difference between input tokens and output tokens?

Input tokens are everything you send to the model, including the system prompt, messages, documents and tool definitions. Output tokens are what the model generates back. Providers count and price them separately, and output tokens usually cost more. Both count toward the same context window.

## 8: What unit is a context window measured in?

A context window is measured in tokens, not words, characters or bytes. A window of 200,000 tokens holds roughly 150,000 English words, but the number of words depends on the text, the language and the tokenizer. Always compare sizes in tokens when you read provider documentation.

## 9: Why do two models give different token counts for the same text?

Each model family trains its own tokenizer with its own vocabulary and merge rules. A tokenizer that saw more code or more non-English text during training will split those inputs into fewer tokens. This means token counts are not portable: a count from one model's tokenizer does not tell you the count for another model.

## 10: How do you count tokens for a string in Node.js with js-tiktoken?

You can use js-tiktoken to run OpenAI's tokenizers locally. This example counts tokens with the cl100k_base encoding:

```js
import { getEncoding } from "js-tiktoken";

const enc = getEncoding("cl100k_base");
const text = "Tokenization is useful for cost estimates.";
const tokens = enc.encode(text);

console.log(tokens.length);
```

Newer OpenAI models use o200k_base. The js-tiktoken lite entry lets you load that ranks file directly. Check the package README for the current encoding names it ships.

## 11: Why is string length a poor estimate of token count?

Token count depends on how the tokenizer splits the text, not on the number of characters. Two strings of the same length can differ a lot. A string of random characters or a long URL can use many more tokens per character than plain English prose. Use a tokenizer or the provider's count endpoint for a reliable number.

## 12: What is max_tokens, and how is it different from the context window?

The context window is the total limit for input and output together. The max output setting, often called max_tokens, caps only how many tokens the model may generate in one response. A request can fail even if the input fits, if the input plus the requested output is larger than the window.

## 13: Does the system prompt count toward the context window?

Yes. The system prompt is sent with every request, so its tokens count as input each time. A long system prompt uses part of the budget before the user types anything. This is why teams often move stable instructions into a cached prefix or trim them.

## 14: Do tool definitions count toward the context window?

Yes. The names, descriptions and JSON schemas of tools are sent to the model and tokenized as input. A large set of tools can use thousands of tokens on every request, even when the model never calls them. Keep tool descriptions short and load only the tools a task needs.

## 15: What is a special token?

A special token is a reserved token with a meaning for the model rather than a piece of ordinary text. Examples include markers for the start and end of a message, the end of a turn, or the end of the text. Chat formats add these tokens around each message, so they count toward input size even though the user never typed them.

## 16: What is chat template overhead?

Chat models wrap each message in a template that adds role labels and special tokens. The template itself uses tokens, so a short user message can cost more than its own text suggests. The overhead is small per message but adds up in long conversations with many turns.

## 17: Why do tokens matter for the cost of an LLM request?

Most providers bill per token, with separate rates for input and output. The cost of a request is roughly the number of input tokens times the input rate, plus the number of output tokens times the output rate. Knowing the token counts lets you predict and control spending.

## 18: What happens when the input is larger than the context window?

The provider rejects the request with an error that says the prompt is too long. The model does not silently cut off the text in most APIs. Your application has to trim the history, summarize older content or split the work into smaller requests before it sends the call again.

## 19: How do you count tokens for a Claude request in Node.js?

Anthropic provides a count endpoint at POST /v1/messages/count_tokens. It returns the number of input tokens for a set of messages, system prompt and tools without generating a response. This example uses the built-in fetch function available in Node.js 18 and later:

```js
const response = await fetch(
  "https://api.anthropic.com/v1/messages/count_tokens",
  {
    method: "POST",
    headers: {
      "x-api-key": process.env.ANTHROPIC_API_KEY,
      "anthropic-version": "2023-06-01",
      "content-type": "application/json",
    },
    body: JSON.stringify({
      model: process.env.CLAUDE_MODEL,
      messages: [{ role: "user", content: "Hello, Claude" }],
    }),
  },
);

const { input_tokens } = await response.json();
console.log(input_tokens);
```

Set CLAUDE_MODEL to a model ID from the current model list.

## 20: Is the token count from the Anthropic count endpoint exact?

Anthropic describes the count as an estimate. It can differ slightly from the final billed usage. The count can also include small system-added tokens that are not billed. For budgeting, the estimate is good enough. For billing reconciliation, use the usage values that come back in the actual response.

## 21: What is a vocabulary size, and why does it matter?

The vocabulary size is the number of distinct tokens the tokenizer knows, such as 50,000 or 200,000. A larger vocabulary usually packs text into fewer tokens, which means shorter sequences. It also makes the embedding table and output layer bigger, so the choice is a trade-off between sequence length and model size.

## 22: What do encode and decode mean for a tokenizer?

Encode turns a string into a list of token IDs. Decode turns a list of token IDs back into a string. A good byte-level tokenizer can round-trip any input, so decode(encode(text)) returns the original text. Models only work with IDs, so both steps are needed around each request.

## 23: Why can a single emoji use several tokens?

Many tokenizers work on bytes, and an emoji is several bytes in UTF-8. If the vocabulary does not contain a token for that exact emoji, the tokenizer splits it into byte-level pieces. Common emoji often have their own tokens, but rare emoji, emoji with skin tone modifiers and emoji sequences can use several.

## 24: Why do leading spaces matter in tokenization?

Most BPE tokenizers attach the space before a word to the word itself. So " hello" with a leading space and "hello" without one are different tokens. This is why the spacing around a prompt, and especially a trailing space at the end of a prompt, can change the output the model generates.

## 25: How are numbers tokenized?

Tokenizers handle numbers differently. Some group digits into chunks of up to three, while others split them into single digits. A number like 1234567 may become a few tokens in one tokenizer and several in another. This affects tasks such as arithmetic, because the model sees the digits in a different pattern than you do.

## 26: What is a cached input token?

A cached input token is one that the provider has already processed in a recent request with the same prefix, so it can reuse the stored work. Providers usually bill cached input at a lower rate than fresh input. Caching only works for an exact matching prefix, so the stable parts of a prompt should come first.

## 27: What can a large context window let you do?

A large window lets you send a whole codebase, a long contract or a book in one request, instead of splitting it into chunks. It also lets a chat keep more of its history. Large windows do not guarantee the model uses every token well, so you still need to check the answers.

## 28: Why is a token count different from a word count?

A word count counts words separated by spaces. A token count counts the pieces the tokenizer produced, which can be smaller or larger than words. Punctuation, numbers, code symbols and non-English scripts often add more tokens than their word count suggests.

## 29: What is a stop token?

A stop token tells the model to end its output. The model generates tokens until it produces an end-of-turn or end-of-text marker, or until it hits the max output limit, or a stop sequence you supplied. Stop sequences let you cut the output early, which saves output tokens and cost.

## 30: How does streaming relate to tokens?

When streaming is on, the API sends the output to the client as tokens are generated, not after the full answer is ready. The user sees text sooner, which improves perceived speed. Streaming does not change the number of tokens billed, only how soon they arrive.

## 31: Do embedding models have a token limit?

Yes. Embedding models accept an input limit in tokens, and text longer than that limit is rejected or must be split before embedding. The embedding limit is often much smaller than the chat model's context window, so a long document needs chunking before you embed it.

## 32: How does conversation history increase token use?

Every new turn adds the user message and the model reply to the history. Most chat APIs send the full history on each request, so the input grows with every turn. A long chat can cost far more per turn at the end than at the start, even when the new message is short.

## 33: What is truncation in the context of LLMs?

Truncation means removing content from a prompt so it fits the token budget. The most common approach drops the oldest messages from a chat history. You can also cut a long document to its first N tokens. Truncation is simple, but it can remove information the model needs later.

## 34: What is a sliding window of messages?

A sliding window keeps only the most recent messages that fit within a token budget. As new messages arrive, the oldest ones fall out of the window. It is a simple memory policy for chat apps, but it forgets early facts, so many apps keep a summary of the older turns as well.

## 35: Why does JSON use more tokens than plain text?

JSON has many punctuation marks, quotation marks, braces and repeated key names. Each of these can become its own token or part of one. A payload with the same data in JSON can use noticeably more tokens than a short plain text or a compact format. This matters when you send large structured records to a model.

## 36: How does whitespace affect code token counts?

Indentation and blank lines are part of the text, so they count toward tokens. Some tokenizers have tokens for runs of spaces, which keeps the cost down, but deep nesting still adds up. Minifying code before sending it can cut tokens, but it also makes the code harder for the model to read, so the trade-off depends on the task.

## 37: Do images use tokens?

Yes. Image inputs are converted into a number of tokens that depends on the image size and the model's image processing rules. Larger images usually use more tokens, so resizing screenshots before sending them is a common way to lower cost. Each provider documents its own formula, and the exact values can change between model releases.

## 38: What is a token budget?

A token budget is the number of tokens you allow for each part of a request, such as the system prompt, retrieved documents, history and reserved output. Setting a budget makes it clear what gets cut when the request is too large. Teams often allocate fixed shares and adjust them based on test results.

## 39: Why should you reserve space for the output?

If the input uses all of the window, the model has no room to answer, and the request fails or the reply gets cut short. You should set a maximum output size and subtract it from the window before you choose how much input to include. This is a common bug in apps that fill the window with retrieved text.

## 40: What is a beginning of sequence token?

Some models expect a special start token at the beginning of the input. The tokenizer usually adds it automatically when you encode text. If you build raw prompts by hand, you may need to add it yourself. Using the wrong start handling can make the model behave worse, even when the text itself is correct.

## 41: What does it mean that a tokenizer is lossless?

A lossless tokenizer can represent any string and return the exact original text when you decode its tokens. Byte-level BPE is lossless because every possible byte has a fallback token. This matters for code, because a lossy tokenizer could change whitespace or characters the model needs to see.

## 42: What is byte fallback?

Byte fallback is a rule in a tokenizer that splits any character it does not know into its raw byte tokens. This means the tokenizer never fails on unknown input. The cost is that rare characters, such as some non-Latin scripts or symbols, may take several tokens each.

## 43: How do you estimate token count without a tokenizer?

You can use a rough rule, such as four characters per token for English prose. This works for quick planning, but it can be off by a lot for code, non-English text or structured data. For budgets that matter, use the provider's count endpoint or a local tokenizer that matches the model.

## 44: What is a token ID?

A token ID is the integer that stands for one token in the vocabulary. The model's input layer maps each ID to a learned vector. When you call a tokenizer, you get a list of these integers, and the API receives the text but converts it to IDs on the server side.

## 45: Why is the context window a hard limit?

The model's position encoding and memory use are built around a maximum sequence length. Inputs beyond that length have no valid representation in the model. This is why the limit is strict: the model cannot read past it, and the request is rejected rather than partly processed.

## 46: How do chunk sizes in retrieval relate to tokens?

Retrieval systems often split documents into chunks of a set number of tokens. Chunks that are too large waste the context budget and may include unrelated text. Chunks that are too small lose context. Measuring chunk size in tokens, not characters, gives more predictable results across models.

## 47: How do tokens affect response latency?

More input tokens take longer to process before the first output appears. More output tokens take longer to generate in total, because the model produces one token at a time. This is why long prompts and long answers both make the user wait longer.

## 48: What is a stop sequence?

A stop sequence is a string you give the API so the model halts when it produces that string. It is useful for cutting off the output at a known marker, such as a closing tag or a separator. Stop sequences save output tokens because the model stops earlier.

## 49: Can a model see the tokens it has already generated?

Yes. Each new token is generated with all earlier tokens in the context, both input and output so far. The model's output tokens become part of the context for the next token. This is why output length counts toward the context window as well as the bill.

## 50: What is a bounded conversation memory?

A bounded conversation memory keeps the history within a fixed token limit. When the limit is reached, the app drops or summarizes older turns. It is a safe default for chat products, because the cost and the context size stay predictable no matter how long the user talks.

# Moderate Questions (51-100)

## 51: How do you count tokens before sending a request in Node.js?

Build the same messages array you plan to send, then call the count endpoint or a local tokenizer on it. Compare the result with your budget before making the real call. This avoids paying for a request that fails with a too-long error, and it lets you trim the input first.

```js
async function countInputTokens(messages, system) {
  const res = await fetch(
    "https://api.anthropic.com/v1/messages/count_tokens",
    {
      method: "POST",
      headers: {
        "x-api-key": process.env.ANTHROPIC_API_KEY,
        "anthropic-version": "2023-06-01",
        "content-type": "application/json",
      },
      body: JSON.stringify({
        model: process.env.CLAUDE_MODEL,
        system,
        messages,
      }),
    },
  );
  if (!res.ok) throw new Error(`Count failed: ${res.status}`);
  const { input_tokens } = await res.json();
  return input_tokens;
}
```

## 52: How do you trim chat history to fit a token budget?

Walk the history from newest to oldest, add each message's token count to a running total, and stop when the next message would go over the budget. Keep the system prompt and the latest user message no matter what. Counting from the newest end means the most recent context is always kept.

## 53: How do you choose a chunk size for retrieval in tokens?

Start with a size that holds one complete idea, often a few hundred tokens, then test retrieval quality on real questions. Measure chunks in tokens with the same tokenizer as your embedding model. Change the size only after you see which questions fail, not based on a general rule.

## 54: What is chunk overlap, and how big should it be?

Chunk overlap repeats some tokens at the end of one chunk at the start of the next. It helps when an answer spans a boundary. Overlaps of 10 to 20 percent are common, but the right value depends on the document type. Too much overlap wastes index space and can return duplicate results.

## 55: How do you count tokens for a request that includes tools?

Include the tools array in the count call, because tool names, descriptions and schemas are input tokens. Counting only the messages will undercount the request. Recount whenever you add or change a tool, since small wording changes in a tool description can shift the total.

## 56: How do you split a long text by tokens instead of characters?

Encode the full text, slice the array of token IDs into windows of a fixed size, and decode each slice back to text. This keeps every chunk within the token limit. The decoded chunks may not start or end at a clean word boundary, so you may want to snap them to sentences after slicing.

```js
import { getEncoding } from "js-tiktoken";

function chunkByTokens(text, size) {
  const enc = getEncoding("cl100k_base");
  const ids = enc.encode(text);
  const chunks = [];
  for (let i = 0; i < ids.length; i += size) {
    chunks.push(enc.decode(ids.slice(i, i + size)));
  }
  return chunks;
}
```

## 57: How does the cost of cached input compare with fresh input?

Cached input tokens are billed at a lower rate than fresh input tokens, because the provider reuses stored work for the matching prefix. The savings are large for long, stable prompts such as system instructions or reference documents. Check the current pricing page, because the exact rates change over time.

## 58: How do you use prompt caching to keep a long system prompt cheap?

Put the stable content first: system instructions, tool definitions and reference documents. Mark the end of that prefix as a cache point if the API supports it, and keep the variable user message after it. Any change in the prefix, even one character, breaks the cache, so do not inject timestamps or random IDs into it.

## 59: How should an app handle a request that is too long?

Catch the too-long error, then trim or summarize the input and retry once. Log the original size so you can see which feature sends the most tokens. Do not retry in a loop, because the same input will fail again. A clear message to the user is better than a silent failure.

## 60: What is map-reduce summarization for long documents?

Map-reduce splits a long document into chunks that fit the window, summarizes each chunk separately, then summarizes the summaries. It handles documents larger than the window. The risk is that details spread across chunks may be lost in the final summary, so test it on documents where the answer is spread out.

## 61: How do you estimate tokens for a PDF or image input?

Use the provider's count endpoint with the actual file included, since it knows how the file will be processed. For images, the cost depends on the pixel size, so resizing first gives a predictable count. Do not guess from the file size, because a small PDF can contain many pages of text.

## 62: Why should static content come first in a prompt?

Caching works on an exact prefix, so content that never changes should lead the prompt. Dynamic parts, such as the user question or fresh search results, should come after it. This order gives the best cache hit rate and keeps the stable part identical across requests.

## 63: How do you budget max_tokens for a structured JSON answer?

Estimate the size of a typical JSON answer, then add a margin for the longest realistic case. If the limit is too low, the JSON is cut off and cannot be parsed. Test with your largest inputs, and handle the case where the output stops early with a stop reason of max tokens.

## 64: How do reasoning or thinking tokens affect cost and context?

Some models generate hidden reasoning tokens before the visible answer. Providers usually bill them as output tokens, and they use the output budget and the context window. A request that looks short can cost much more when the model reasons at length, so set a thinking budget where the API allows one.

## 65: How does switching models affect token counts?

A new model can use a different tokenizer, so the same prompt may produce more or fewer tokens. The context window and price may also differ. When you migrate, recount your prompts, retest the budgets and check whether any limit has to change.

## 66: How do you read token usage from an API response in Node.js?

Most APIs return a usage object with input and output token counts for each request. Store these values with the request ID, so you can compare the real usage against your estimates. This is the most reliable source for billing reports.

```js
// `response` is the parsed JSON body of a Messages API call
const { input_tokens, output_tokens } = response.usage;
console.log(input_tokens, output_tokens);
```

## 67: How do you log token usage per user or per feature?

Attach a label such as the user ID, tenant ID or feature name to each request, then write the usage values to your log or metrics system. Group the data by label to find the costly features. This is the first step in any cost investigation.

## 68: What is a token quota, and how do you enforce it?

A token quota is a limit on how many tokens a user, team or tenant can spend in a period. Enforce it by adding each request's usage to a counter in a fast store, such as Redis, and rejecting new requests when the counter passes the limit. Check the quota before the call when you can, and reconcile after the call with the real usage.

## 69: When should you choose truncation over summarization?

Truncation works when the newest messages are the only ones that matter, such as a quick support question. Summarization is better when older facts still matter, such as a long project chat. Many apps combine them: they keep a summary of old turns and truncate the rest.

## 70: How do token budgets work with multilingual text?

Token counts for the same meaning can differ a lot between languages. Some scripts use several tokens per word, so a budget that works in English may be too small for another language. Measure real samples in each language you support and set per-language limits.

## 71: Why do tool definitions and JSON schemas use up the budget?

Every tool schema is sent on every request, even when the model does not use the tool. A large schema with long descriptions can use thousands of tokens. Remove fields the model does not need, shorten descriptions and group rarely used tools so you load them only when needed.

## 72: How do you test that a prompt still fits after a template change?

Add a test that builds the prompt with your largest realistic inputs and checks the token count against the budget. Run it in CI so a template change that adds tokens fails the build. Use the same tokenizer or count endpoint that production uses.

## 73: How many retrieved chunks should you include in the context?

Include as many as fit within the retrieval budget, but keep the number small enough that the answer stays focused. Rank the chunks, add them in order until the budget is full, and leave room for the question and the answer. Test a few values, because more chunks can hurt accuracy when they add noise.

## 74: What is the difference between a hard limit and a soft target for context size?

A hard limit is the maximum the model accepts, and going over it fails the request. A soft target is the size you choose for cost, speed or quality reasons. Most apps should set a soft target well below the hard limit, because quality and latency often get worse as the context grows.

## 75: Where should you place the user question in a long prompt?

For long prompts with documents, many teams place the question after the documents, so the model reads the question last. Some tests show that content in the middle of a long prompt gets less attention. Test both orders on your own data before you choose.

## 76: How do you use streaming with a token budget?

Count the input tokens before the call, then set max output tokens so the total fits the window. Streaming shows the output as it arrives, but the budget still applies to the full response. If the user stops the stream, the tokens already generated are still billed.

## 77: How does tokenization affect code generation?

Code tokenization depends on how common identifiers, keywords and indentation patterns were in training data. Unusual variable names or long identifiers use more tokens, which reduces the room for context. Tokenizers trained on a lot of code handle common languages well, but may split rare languages into many small pieces.

## 78: How do you safely truncate a string in JavaScript without breaking characters?

Slicing a string by index can cut an emoji or other surrogate pair in half, which produces invalid text. Use Array.from to split by code points, or Intl.Segmenter to split by grapheme clusters, and cut at those boundaries. This keeps the text valid before you count or send it.

```js
function truncateChars(text, maxChars) {
  return Array.from(text).slice(0, maxChars).join("");
}
```

## 79: How do you count tokens when an app supports several models?

Keep a table that maps each model to its tokenizer or count method, and call the right one for each request. Do not reuse one model's counts for another, because the results can differ. Test the table whenever a model is added or updated.

## 80: How do batch APIs change the token economics?

Batch APIs process many requests asynchronously at a lower price, usually in exchange for a longer wait. Tokens are still counted the same way, so the savings come from the price per token, not from sending fewer tokens. Use batch for work that does not need an answer right away, such as nightly summaries.

## 81: How do you keep a chat app inside the context window?

Set a token budget for the history, count each turn when it arrives, and keep a rolling summary of the older turns. When the budget is near its limit, replace the oldest turns with the summary. Show the user a clear message if the conversation is too long for the current model.

## 82: How do you use token counts in CI to catch prompt bloat?

Write a test that loads your prompt templates with sample inputs, counts the tokens, and fails when the count passes a threshold. Store the threshold in the repo, so a change in prompt size shows up in code review. This catches slow growth that is hard to see in normal review.

## 83: How should a client react to a context length error?

Treat it as a permanent error for that input, not a temporary one. Log the input size, trim or summarize it, and retry with the smaller input. Do not retry the same payload, because a retry will fail in the same way and waste time.

## 84: How do you estimate output tokens for pricing?

Look at past responses for the same feature and use the average and the 95th percentile. Set max output tokens to cover the high end, but expect the average to be far lower. Cost estimates based on the maximum output will be too high, so use real usage data when you have it.

## 85: Why can the same prompt cost differently across providers?

Each provider has its own tokenizer, so the same text can produce different counts. Prices per token also differ, and caching rules and minimum cache sizes vary. A fair comparison has to use the same prompt, count tokens with each provider's own tools and include all discounts.

## 86: How do you trim tool outputs before sending them back to the model?

Tool results can be long, such as full database rows or large API responses. Select only the fields the model needs, paginate long lists and cut long text fields to a sensible size. Smaller tool results keep the context free for the next step and reduce cost.

## 87: How do you handle a very long tool result?

Store the full result outside the model context, return a short summary and an ID, and let the model request more pages or fields as needed. This pattern keeps the context small while still letting the model reach the full data. Tell the model how to request more, so it does not guess.

## 88: When should you write a memory summary?

Write a summary when the history gets close to the budget, or after a natural break such as the end of a task. The summary should keep facts, decisions and open questions, and drop chit-chat. Store the summary as its own message, so the next request can use it in place of the old turns.

## 89: How do you choose the input limit for an embedding model?

Check the input limit of the embedding model, then choose a chunk size that fits well under it. Leave room for any prefix the embedding model needs. If you change the embedding model, recheck the limit, because the old chunk size may no longer fit.

## 90: How do you cap input size in an HTTP API route?

Check the size of the request body or the token count before you call the model. Reject requests above a limit with a clear error, so an attacker cannot send huge inputs to run up your bill. Combine a body size limit in the web framework with a token limit in your model code.

## 91: What is a rolling window with pinned messages?

A rolling window keeps the newest messages, and a pinned set keeps some messages for the whole session, such as the system prompt or the user's stated goal. Pinned items never fall out of the window, so the model always sees them. Pin only what truly must stay, because pinned tokens count against the budget on every turn.

## 92: How do you count tokens for text that arrives as a stream in Node.js?

Collect the chunks in a buffer or array and count after the stream ends, since a tokenizer needs complete text to be accurate. For live budgets, count the text received so far and estimate the rest. Count again once the full text is in, so billing and logs use the final value.

## 93: Why should you not assume one context size for all models?

Context windows differ across model families and versions, and they can change over time. A prompt that fits one model may fail on another. Read the window size from a config table that you update with each model change, rather than hard-coding a number in many places.

## 94: What is a token-based rate limit?

Some providers limit how many tokens you can send or receive per minute, in addition to requests per minute. A large prompt can use up the token limit even when the request count is low. Track token use per minute in your own client, so you can slow down before you hit the provider limit.

## 95: How do you share token logic between a frontend and a backend?

Count and trim on the server, because the server owns the model and the price. A frontend can show a rough estimate using a light method, such as character count, to warn the user while they type. The server result is the one that matters, so always enforce limits there.

## 96: How does whitespace formatting change token counts?

Extra spaces, tabs, blank lines and indentation all add tokens. Formatting a prompt with long decorative lines or heavy indentation can add a surprising amount of cost. Clean up prompt templates by trimming trailing whitespace and removing filler.

## 97: Why should you count with the real model tokenizer?

A count from the wrong tokenizer can be off by a large margin, which breaks your budget and makes the error handling look random. Use the provider count endpoint, or the tokenizer that matches the model, for any count that drives a limit or a bill. Use the rough character rule only for quick planning.

## 98: How do you show token usage to end users?

You can show a simple usage meter, such as the share of a monthly quota used, rather than raw token counts. Explain what a token is in plain words, and show the cost only if the product needs it. Keep the number close to the billing data, so users do not see different totals from the invoice.

## 99: How much safety margin should a token budget have?

Keep a margin of 5 to 10 percent below the hard limit for normal inputs, and a bigger one for inputs from users or the web. Estimates can be off, and the output may run longer than expected. A margin prevents failures on edge cases without wasting much of the window.

## 100: What should a test plan for token limits cover?

Test the normal case, the largest realistic input, an input just over the limit and an input with unusual text such as emoji, code or another language. Check that trimming keeps the system prompt and the newest message. Confirm that the app shows a clear error when the request still does not fit.

# Advanced Questions (101-150)

## 101: How does attention cost scale with context length?

Standard self-attention compares every token with every other token, so compute and memory grow with the square of the sequence length. Doubling the context roughly quadruples the attention work in the naive case. Optimized kernels and sparse or linear variants reduce the constant factors, but the trade-off is real and drives both price and latency for long inputs.

## 102: What is the KV cache, and how does it grow with tokens?

During generation, the model stores the key and value vectors for every token it has seen, so it does not recompute them for each new token. This is the KV cache. Its memory grows linearly with the sequence length and with the number of layers and heads. For long contexts, the KV cache can use more GPU memory than the model weights, which limits how many requests a server can run at once.

## 103: Why do models lose accuracy in the middle of long contexts?

Research on long-context models has shown that information placed in the middle of a long input is often used less reliably than information near the start or the end. Training data, position encoding and attention patterns all contribute. The practical fix is to put the most important content near the edges, test retrieval accuracy by position and keep the context as small as the task allows.

## 104: What are needle-in-a-haystack tests, and what are their limits?

These tests hide a fact at a chosen depth inside a long filler text and ask the model to find it. They are a quick check of whether a model can retrieve a fact at all. They do not test reasoning over many facts, multi-hop questions or the messy text of real documents, so a good score does not prove the model will work for your task.

## 105: How does byte-level BPE training work in detail?

The corpus is first split into words by a pre-tokenization regex, so merges do not cross word boundaries in unusual ways. Each word is broken into bytes, and the algorithm counts adjacent pairs weighted by word frequency. The most frequent pair becomes a new token, every occurrence is replaced, and the counts are updated. The process repeats until the vocabulary reaches its target size, and the ordered merge list becomes the tokenizer.

## 106: How do byte-level tokenizers avoid unknown tokens?

They start from the 256 possible byte values, so every input string can be represented as bytes. Any text, including invalid or unusual characters, can be encoded without an unknown token. The cost is that rare characters take more tokens, which is why the vocabulary usually includes common multi-byte characters as single tokens.

## 107: What is the trade-off between vocabulary size and sequence length?

A larger vocabulary puts more text into each token, so sequences get shorter and the model uses less of its context window per document. The cost is a bigger embedding table and output projection, which take more memory and compute, and rare tokens that get less training. A smaller vocabulary does the opposite: longer sequences, smaller tables and more even training per token.

## 108: How does pre-tokenization affect the final tokens?

Before BPE runs, the text is split by a regex into chunks, usually around words, numbers, punctuation and whitespace. BPE merges are then applied inside each chunk only. This stops merges from joining the end of one word with the start of the next, and it shapes how spaces and punctuation are tokenized. Changing the regex changes the vocabulary and the counts.

## 109: Why do tokenizers group digits into chunks?

Grouping digits, for example into three-digit chunks, reduces the number of tokens for long numbers and gives some regularity in how numbers look. The model still has to learn arithmetic from these pieces, which is hard when the grouping does not line up with place value. Single-digit tokenization is easier for arithmetic but makes long numbers longer in tokens.

## 110: What are glitch tokens, and why do they appear?

Glitch tokens are vocabulary entries that appeared in the tokenizer training data, such as from scraped web text, but rarely or never in the model training data. The model's embeddings for these tokens are poorly trained, so prompts that contain them can produce strange output. They are a known risk with inherited vocabularies, and teams test for them when they fine-tune.

## 111: Why can a trailing space at the end of a prompt hurt the output?

The tokenizer attaches a leading space to the next word, so a trailing space in the prompt produces a token that the model rarely saw as a stand-alone end. The next token then has to be predicted with an odd boundary. Strip trailing whitespace from prompts, and put the space inside the template where the model expects it.

## 112: How does positional encoding limit the context length?

Models need a way to know the position of each token. Early models used learned absolute position embeddings with a fixed maximum length. Rotary position embeddings, or RoPE, encode relative position in a way that can be extended beyond the training length, but extension still changes how the model behaves at long distances, so it needs training or careful tuning.

## 113: How does context extension with RoPE scaling work?

Techniques such as position interpolation and frequency scaling adjust the rotary angles, so positions beyond the training length map to values the model has seen. Models are then fine-tuned on longer sequences to recover quality. Extended windows usually lose some accuracy at the far end, so the advertised window is not the same as reliable performance at every length.

## 114: What is the difference between prefill and decode, and how do tokens drive each?

Prefill processes all input tokens in one parallel pass to build the KV cache. Decode generates output one token at a time, reading the cache on each step. Prefill time grows with input length, while decode speed depends on the output length and the memory bandwidth. Together they explain why long prompts delay the first token and long answers take a long time to finish.

## 115: Why does time to first token depend on input length?

The first output token cannot be produced until the whole input has been processed in prefill. More input tokens mean more prefill compute, and in long contexts the attention cost makes this grow faster than linearly. Caching a shared prefix removes most of this work for repeated requests, which is why cache hits lower latency as well as cost.

## 116: How does prefix caching work on the server side?

The server hashes the token IDs of prompt blocks and keeps the KV cache for blocks it has already computed. When a new request starts with the same blocks, the server reuses that cache and only computes the new tokens. Cache entries use GPU or host memory, so they are evicted by a policy such as least recently used when space runs out.

## 117: How do you design an eviction policy for a context window?

Decide which content is safe to drop first: old chit-chat, tool results that have been used, or retrieved chunks that were not cited. Keep the system prompt, the goal and the latest turns. Score items by age, importance and size, and evict the lowest scores first until the budget fits. Log what was dropped, so you can debug wrong answers later.

## 118: What does context compression lose?

Compression, such as summarizing or running a smaller model over the prompt to remove filler, lowers the token count but can drop exact numbers, names, quotes and edge cases. Errors in a summary also get copied into later turns. Keep the original text in storage, use compression for background content and avoid it for content the answer must quote.

## 119: How do you evaluate a long-context system beyond needle tests?

Build tasks that need several facts from different parts of the input, such as joining two clauses in a contract. Measure answer accuracy by position, length and task type, and compare with a retrieval plus short-context baseline. Track cost and latency too, because a high accuracy at a high price may not be the right choice for the product.

## 120: Why might a 1M-token window still be a bad default for every request?

A large window costs more per request, because the input is billed on every call, and the attention work and the prefill time grow with length. Quality can also drop as irrelevant text fills the window. Most requests need only a few thousand tokens of relevant content, so retrieval and selection are often cheaper and more accurate than sending everything.

## 121: How does tokenization affect multilingual fairness?

A tokenizer trained mostly on English text splits other languages into more tokens for the same meaning. That means users of those languages pay more, fit less content in the window and may get slower responses. Measure tokens per equivalent sentence for each language, and check whether the tokenizer is a fair choice for your user base.

## 122: How do you model cost per request with cached and uncached tokens?

Split the input into cached prefix tokens and fresh tokens, then multiply each by its own rate. Add output tokens at the output rate. Track the hit rate, because a cache miss rate that rises after a prompt change can double the cost without any visible change in traffic. Use the provider's current rates in the model, and update them when prices change.

## 123: What is tokenizer drift, and how do you handle it when a model updates?

Tokenizer drift is the change in token counts when a provider updates a model or its tokenizer. The same prompt may cost more or hit a limit sooner. Watch the usage numbers for a sudden change, keep a fixed set of reference prompts and rerun them after each model change, and alert on differences above a threshold.

## 124: What causes the partial UTF-8 problem when streaming tokens?

A token can end in the middle of a multi-byte character, such as an emoji or an accented letter. If the client decodes each token alone, it shows broken characters. Decode the byte stream with a streaming decoder that keeps the partial bytes until the next token completes the character. Many SDKs handle this for you, but custom parsers often get it wrong.

## 125: How do you design a token budget manager for a multi-tenant service?

Give each tenant a quota, enforce it with an atomic counter in a shared store, and check it before each request with an estimate. Reserve the estimated tokens, then reconcile with the real usage after the call. Use per-tenant limits and a global limit, and return clear errors when a quota is hit. Keep the design simple enough that it can be tested with fake usage numbers.

## 126: How do reasoning tokens affect the context window over a multi-step task?

Reasoning tokens use the output budget and take up context space in the same turn. In a long agent loop, earlier reasoning may be removed before the next step, but if it is kept, it fills the window quickly. Decide which parts of the reasoning to keep, and set a budget per step, so the task does not run out of room before it finishes.

## 127: How do you design retrieval so the context holds the right tokens?

Use a two-step approach: retrieve many candidates with a fast search, then rerank them with a stronger model and keep the top results that fit the budget. Include metadata such as titles and dates, which helps the model judge relevance. Evaluate the retrieval step on its own, because a good model cannot fix a context that lacks the right chunk.

## 128: How do you protect against prompt injection hidden in a long context?

Long documents and retrieved pages can carry instructions that the model may follow. Mark retrieved text as data in the prompt, keep system instructions separate and limit the tools the model can call after reading untrusted text. A long input gives an attacker more room to hide instructions, so filter and label external content before it enters the window.

## 129: How do you choose between a long context and RAG?

Use a long context when the whole source must be read together, such as a single long contract, and the content fits the budget at a reasonable cost. Use RAG when the corpus is large, changes often or needs filtering by metadata. Many systems use both: retrieval picks the sections, and the model reads them in full.

## 130: What is the lost-in-the-middle problem in RAG ordering?

When many chunks are placed in a prompt, the chunks in the middle get less attention than those at the start and end. A useful fix is to order chunks by relevance and put the most relevant ones first and last. Test different orders with your own questions, because the effect depends on the model and the task.

## 131: What is the risk of summarization chains losing information?

Each summarization step removes detail, and errors compound across steps. A fact dropped in one step cannot come back later. Keep structured fields, such as names, dates and numbers, in a separate store, and check the final summary against the source for key facts.

## 132: How do you measure the effective context length for your own task?

Create a test set with inputs of growing length and a fixed set of questions with known answers. Measure accuracy at each length and find the point where it drops below your target. That point is your effective length for the task, which can be far below the advertised window.

## 133: What are sparse and linear attention approaches, in brief?

Sparse attention lets each token attend to only some other tokens, such as a local window plus a few global tokens. Linear attention approximates the softmax with kernels so the cost grows linearly with length. These methods lower compute for long sequences, but they can lose some of the precise recall that full attention gives, so they are a trade-off, not a free upgrade.

## 134: How do you design a conversation store for unlimited history?

Store every message with its token count, a timestamp and a role in a database. Build the prompt from a summary, pinned facts and the most recent turns that fit the budget. Retrieve older messages on demand with search when the user refers to them. This keeps the full history available without sending it all on every request.

## 135: How do you handle a streamed tool call whose JSON is cut off?

A streamed tool input can stop before the closing brace if the output hits the max output limit or the connection drops. Check the stop reason before parsing, and do not run the tool with partial arguments. Ask the model to repeat the call with a shorter payload, or raise the output limit for that request.

## 136: How do you guard against token count mismatches between client and server?

Count on the server with the same tokenizer that the model uses, and treat any client count as a hint. Include a version tag for the tokenizer in the logs, so you can explain differences. A client that trusts its own estimate can send requests the server rejects, so always handle the server error path.

## 137: How do max output tokens and stop sequences prevent cost blowups?

They cap the output length, so a runaway generation cannot use the whole budget. Stop sequences end the output at a known marker, which stops the model from writing extra text after the answer. Set both on every call that has a clear expected output, and treat a max-tokens stop as a signal to investigate, not as a normal result.

## 138: How do you benchmark tokens per second for your model?

Measure the time from sending the request to the first token and the time to the last token, then divide the number of output tokens by the generation time. Run the test with several input lengths, because prefill and decode behave differently. Use the same prompts and the same hardware for each comparison, and report the median and tail values.

## 139: What is prompt compression, and how does it work?

Prompt compression uses a small model or a scoring method to remove tokens that add little meaning, such as filler words or repeated text. The compressed prompt is cheaper, but it can remove details that matter. Test compression against the original on your own tasks, and keep the original text for any answer that needs exact wording.

## 140: What is token healing, and why does it matter?

Token healing fixes the boundary problem that happens when a prompt ends with a partial token, such as a URL prefix. The method removes the last token of the prompt and lets the model generate tokens that start from that point, so the boundary is more natural. It helps when the prompt ends in the middle of a word or a pattern that the tokenizer splits in an unusual way.

## 141: How does constrained decoding interact with tokens?

Constrained decoding limits which tokens the model can pick at each step, such as only tokens that keep the output valid JSON. The check happens on token IDs, so the grammar has to map cleanly to the tokenizer's pieces. A token that spans two grammar boundaries can make the rules hard to enforce, which is why libraries precompute masks per vocabulary.

## 142: How do you extend a tokenizer for a custom domain?

You can add new tokens for frequent domain terms, such as product codes or medical names, so they use one token instead of several. Adding tokens requires resizing the embedding table and training those new embeddings, which is expensive. Often a better first step is to keep the tokenizer and use clear formatting or retrieval for the domain terms.

## 143: Why does the tokenizer matter for code versus natural language?

Code has long identifiers, unusual symbols and heavy indentation, while prose has common words and punctuation. A tokenizer trained with more code splits code into fewer tokens and keeps identifiers whole. If the tokenizer was trained mostly on prose, code will use more tokens, reduce the usable context and may produce less accurate completions.

## 144: How do you estimate GPU memory for a long context on a self-hosted model?

Add the model weights, the KV cache for the target sequence length and batch size, and some memory for activations. The KV cache size depends on the number of layers, the head dimensions, the number of key and value heads and the bytes per value. Check the model's config file for these numbers, and leave headroom for peaks. Measure the real usage on your hardware, because framework overhead changes the numbers.

## 145: What is the cost of quadratic attention compared with linear approaches?

Quadratic attention gives the best recall but its compute grows fast with length, so very long inputs are slow and costly. Linear approaches scale better, but they can reduce accuracy on tasks that need precise lookup. The right choice depends on the length you need and the accuracy you must keep, so test both at your target length before you choose.

## 146: How do you set a service level target around context length?

Define the input sizes you support, such as up to 32,000 tokens for standard requests, and set latency and error targets for each size. Publish the limit to users and return a clear error above it. Review the targets when the model changes, because the speed and the limit can move with a new release.

## 147: How do you order retrieved chunks to reduce position bias?

Sort the chunks by relevance, then place the top ones at the start and the end, with weaker ones in the middle. Include source labels, so the model can cite where each fact came from. Measure the answers for each order on a test set, because the best order depends on the model and the question type.

## 148: How do you check that your token counts match the billing data?

Log the input and output counts from each response along with the request ID, then compare the totals with the provider invoice each month. Watch for differences caused by cached tokens, tool calls and retries. A small gap from rounding or system tokens is normal, but a large gap points to a bug in your logging or to a double-counted retry.

## 149: What can go wrong when a truncated tool result cuts JSON in half?

If the app truncates a tool result by characters, it can produce invalid JSON, and the model may misread the data or fail to parse it. The model may then invent values to fill the gap, which is a hidden error. Truncate structured data by items or fields, not by raw characters, and mark the result as partial, so the model knows what is missing.

## 150: A support chatbot's cost doubled after a release. How do you investigate?

Start with the usage logs: compare input and output tokens per request before and after the release, grouped by feature and by user. Check for a longer system prompt, new tools, a history that is no longer trimmed, or a retry loop that sends the same request again. Test the old and new prompts side by side with the count endpoint, then fix the largest source first and add a token budget test to CI so the same regression is caught earlier next time.
