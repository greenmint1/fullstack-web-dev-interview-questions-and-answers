# Outlines and Guided Generation Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Outlines and guided generation: 50 easy, 50 moderate and 50 advanced. Answers target the Outlines 1.x Python API, and they also cover the decoding engines and tools that do the same job, such as XGrammar, llguidance, vLLM, SGLang and llama.cpp. Code examples are in Python because Outlines is a Python library, with Node.js only where a client calls an OpenAI-compatible server.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Outlines?](#1-what-is-outlines)
- [2: What is guided generation?](#2-what-is-guided-generation)
- [3: What is structured generation?](#3-what-is-structured-generation)
- [4: Why do language models need constraints for structured output?](#4-why-do-language-models-need-constraints-for-structured-output)
- [5: What is constrained decoding?](#5-what-is-constrained-decoding)
- [6: What is logit masking?](#6-what-is-logit-masking)
- [7: What is a token in this context, and why does it matter?](#7-what-is-a-token-in-this-context-and-why-does-it-matter)
- [8: How do you install Outlines?](#8-how-do-you-install-outlines)
- [9: What does the import of Outlines usually look like?](#9-what-does-the-import-of-outlines-usually-look-like)
- [10: What is outlines.Generator?](#10-what-is-outlinesgenerator)
- [11: Show a minimal Outlines 1.x example that returns a Pydantic object.](#11-show-a-minimal-outlines-1x-example-that-returns-a-pydantic-object)
- [12: What is a choice constraint in Outlines?](#12-what-is-a-choice-constraint-in-outlines)
- [13: How do you make a classifier with Outlines?](#13-how-do-you-make-a-classifier-with-outlines)
- [14: What is a regex constraint?](#14-what-is-a-regex-constraint)
- [15: What is a JSON schema in this context?](#15-what-is-a-json-schema-in-this-context)
- [16: Why use Pydantic with guided generation?](#16-why-use-pydantic-with-guided-generation)
- [17: What happens if the model output does not match the schema?](#17-what-happens-if-the-model-output-does-not-match-the-schema)
- [18: What is the difference between prompting for JSON and guided JSON?](#18-what-is-the-difference-between-prompting-for-json-and-guided-json)
- [19: Does guided generation make the answer correct?](#19-does-guided-generation-make-the-answer-correct)
- [20: What is a context-free grammar in this context?](#20-what-is-a-context-free-grammar-in-this-context)
- [21: What is GBNF?](#21-what-is-gbnf)
- [22: What is a finite state machine in guided generation?](#22-what-is-a-finite-state-machine-in-guided-generation)
- [23: What is the role of the tokenizer in guided generation?](#23-what-is-the-role-of-the-tokenizer-in-guided-generation)
- [24: How do you pass a prompt to an Outlines generator?](#24-how-do-you-pass-a-prompt-to-an-outlines-generator)
- [25: How do you limit the number of tokens generated?](#25-how-do-you-limit-the-number-of-tokens-generated)
- [26: What is the Hugging Face Transformers backend?](#26-what-is-the-hugging-face-transformers-backend)
- [27: What is the vLLM backend?](#27-what-is-the-vllm-backend)
- [28: What is the llama.cpp backend?](#28-what-is-the-llamacpp-backend)
- [29: What is a generator call returning for a Pydantic output type?](#29-what-is-a-generator-call-returning-for-a-pydantic-output-type)
- [30: What is the difference between a model and a generator in Outlines?](#30-what-is-the-difference-between-a-model-and-a-generator-in-outlines)
- [31: What are common output types in Outlines 1.x?](#31-what-are-common-output-types-in-outlines-1x)
- [32: What is a boolean constraint?](#32-what-is-a-boolean-constraint)
- [33: What is an integer constraint?](#33-what-is-an-integer-constraint)
- [34: What is the JSON output format in OpenAI-compatible APIs?](#34-what-is-the-json-output-format-in-openai-compatible-apis)
- [35: How do you call an OpenAI-compatible server with a JSON schema from Node.js?](#35-how-do-you-call-an-openai-compatible-server-with-a-json-schema-from-nodejs)
- [36: What does the strict flag mean in a JSON schema response format?](#36-what-does-the-strict-flag-mean-in-a-json-schema-response-format)
- [37: What is the difference between a JSON schema and a JSON object mode?](#37-what-is-the-difference-between-a-json-schema-and-a-json-object-mode)
- [38: Can guided generation handle nested objects and arrays?](#38-can-guided-generation-handle-nested-objects-and-arrays)
- [39: What is an enum in a schema?](#39-what-is-an-enum-in-a-schema)
- [40: How do you get a list of items with Outlines?](#40-how-do-you-get-a-list-of-items-with-outlines)
- [41: What is greedy decoding?](#41-what-is-greedy-decoding)
- [42: Why does temperature matter for structured output?](#42-why-does-temperature-matter-for-structured-output)
- [43: What is a prompt template in guided generation?](#43-what-is-a-prompt-template-in-guided-generation)
- [44: Why is it helpful to show an example of the output format in the prompt?](#44-why-is-it-helpful-to-show-an-example-of-the-output-format-in-the-prompt)
- [45: How do you use a local JSON file as a schema?](#45-how-do-you-use-a-local-json-file-as-a-schema)
- [46: What is the difference between a constraint and a validator?](#46-what-is-the-difference-between-a-constraint-and-a-validator)
- [47: What is a schema in terms of programming languages?](#47-what-is-a-schema-in-terms-of-programming-languages)
- [48: Can you use Outlines with a model served by a remote API?](#48-can-you-use-outlines-with-a-model-served-by-a-remote-api)
- [49: What do hosted providers offer for structured output?](#49-what-do-hosted-providers-offer-for-structured-output)
- [50: What is one simple rule for choosing a structured output approach?](#50-what-is-one-simple-rule-for-choosing-a-structured-output-approach)

### Moderate Questions (51-100)

- [51: How do you load a model with Outlines and vLLM offline?](#51-how-do-you-load-a-model-with-outlines-and-vllm-offline)
- [52: How do you load a llama.cpp model with Outlines?](#52-how-do-you-load-a-llamacpp-model-with-outlines)
- [53: How does batching work with a generator?](#53-how-does-batching-work-with-a-generator)
- [54: What is the cost of compiling a schema into a constraint?](#54-what-is-the-cost-of-compiling-a-schema-into-a-constraint)
- [55: Why can a regex constraint be slow to compile?](#55-why-can-a-regex-constraint-be-slow-to-compile)
- [56: How do you handle a model that stops too early?](#56-how-do-you-handle-a-model-that-stops-too-early)
- [57: How do you handle a schema with optional fields?](#57-how-do-you-handle-a-schema-with-optional-fields)
- [58: How do you handle a field with a default value?](#58-how-do-you-handle-a-field-with-a-default-value)
- [59: What is the difference between a Pydantic model and a dataclass as an output type?](#59-what-is-the-difference-between-a-pydantic-model-and-a-dataclass-as-an-output-type)
- [60: How do you parse a result that is returned as a JSON string?](#60-how-do-you-parse-a-result-that-is-returned-as-a-json-string)
- [61: How do you write a regex for a date in YYYY-MM-DD format?](#61-how-do-you-write-a-regex-for-a-date-in-yyyy-mm-dd-format)
- [62: How do you constrain a field to a string of a fixed length?](#62-how-do-you-constrain-a-field-to-a-string-of-a-fixed-length)
- [63: What is the difference between a regex and a grammar for guided generation?](#63-what-is-the-difference-between-a-regex-and-a-grammar-for-guided-generation)
- [64: How do you write a CFG for a simple arithmetic expression?](#64-how-do-you-write-a-cfg-for-a-simple-arithmetic-expression)
- [65: How do you use GBNF with llama.cpp?](#65-how-do-you-use-gbnf-with-llamacpp)
- [66: What is the json_schema option in llama.cpp?](#66-what-is-the-json_schema-option-in-llamacpp)
- [67: How do you handle Unicode in regex constraints?](#67-how-do-you-handle-unicode-in-regex-constraints)
- [68: How do you run a generator on a GPU and CPU mix?](#68-how-do-you-run-a-generator-on-a-gpu-and-cpu-mix)
- [69: How do you measure structured generation speed?](#69-how-do-you-measure-structured-generation-speed)
- [70: What is a good way to test a schema?](#70-what-is-a-good-way-to-test-a-schema)
- [71: What is a common mistake with an enum or Literal type?](#71-what-is-a-common-mistake-with-an-enum-or-literal-type)
- [72: How do you make a generator for many output types?](#72-how-do-you-make-a-generator-for-many-output-types)
- [73: How do you use Outlines with chat models?](#73-how-do-you-use-outlines-with-chat-models)
- [74: What is a system prompt's role when using guided generation?](#74-what-is-a-system-prompts-role-when-using-guided-generation)
- [75: How do you pass several inputs to extract data from one document?](#75-how-do-you-pass-several-inputs-to-extract-data-from-one-document)
- [76: How do you handle long input that does not fit the context window?](#76-how-do-you-handle-long-input-that-does-not-fit-the-context-window)
- [77: What is the difference between an Outlines generator and a plain model call?](#77-what-is-the-difference-between-an-outlines-generator-and-a-plain-model-call)
- [78: How do you retry when output still fails to parse?](#78-how-do-you-retry-when-output-still-fails-to-parse)
- [79: How do you log structured output for debugging?](#79-how-do-you-log-structured-output-for-debugging)
- [80: What is a schema version and why does it matter?](#80-what-is-a-schema-version-and-why-does-it-matter)
- [81: How does guided generation affect tool calling?](#81-how-does-guided-generation-affect-tool-calling)
- [82: How do you constrain a model to call one of several functions?](#82-how-do-you-constrain-a-model-to-call-one-of-several-functions)
- [83: What does a union type do in a schema?](#83-what-does-a-union-type-do-in-a-schema)
- [84: How do you keep a generated answer short?](#84-how-do-you-keep-a-generated-answer-short)
- [85: What are field descriptions good for in a schema?](#85-what-are-field-descriptions-good-for-in-a-schema)
- [86: How does a Pydantic validator interact with a constraint?](#86-how-does-a-pydantic-validator-interact-with-a-constraint)
- [87: How do you handle Python enums in a Pydantic model?](#87-how-do-you-handle-python-enums-in-a-pydantic-model)
- [88: How do you handle null values?](#88-how-do-you-handle-null-values)
- [89: What is the best way to check a constraint without a model?](#89-what-is-the-best-way-to-check-a-constraint-without-a-model)
- [90: How do you compare two schemas?](#90-how-do-you-compare-two-schemas)
- [91: How do you prevent extra fields in the output?](#91-how-do-you-prevent-extra-fields-in-the-output)
- [92: What is an alternative to Outlines for simple JSON?](#92-what-is-an-alternative-to-outlines-for-simple-json)
- [93: What is the role of max_new_tokens in guided generation?](#93-what-is-the-role-of-max_new_tokens-in-guided-generation)
- [94: How do you keep a generator stable across library upgrades?](#94-how-do-you-keep-a-generator-stable-across-library-upgrades)
- [95: How does Outlines differ between 0.x and 1.x?](#95-how-does-outlines-differ-between-0x-and-1x)
- [96: What is a legacy call pattern to avoid in new code?](#96-what-is-a-legacy-call-pattern-to-avoid-in-new-code)
- [97: How do you run Outlines in a web service?](#97-how-do-you-run-outlines-in-a-web-service)
- [98: How do you handle concurrency with a shared generator?](#98-how-do-you-handle-concurrency-with-a-shared-generator)
- [99: How does guided generation affect latency?](#99-how-does-guided-generation-affect-latency)
- [100: When is guided generation not the right tool?](#100-when-is-guided-generation-not-the-right-tool)

### Advanced Questions (101-150)

- [101: How does a token mask get computed for a regex at each step?](#101-how-does-a-token-mask-get-computed-for-a-regex-at-each-step)
- [102: Why is precomputing the token index important?](#102-why-is-precomputing-the-token-index-important)
- [103: What is the cost of a naive per-step vocabulary scan?](#103-what-is-the-cost-of-a-naive-per-step-vocabulary-scan)
- [104: What is a bitmask in grammar-constrained decoding?](#104-what-is-a-bitmask-in-grammar-constrained-decoding)
- [105: What is XGrammar and why is it used in serving engines?](#105-what-is-xgrammar-and-why-is-it-used-in-serving-engines)
- [106: How does the context-independent token split work?](#106-how-does-the-context-independent-token-split-work)
- [107: Why does JSON need more than a finite state machine?](#107-why-does-json-need-more-than-a-finite-state-machine)
- [108: What is llguidance?](#108-what-is-llguidance)
- [109: How does vLLM choose a structured output backend?](#109-how-does-vllm-choose-a-structured-output-backend)
- [110: What does a no-fallback setting do?](#110-what-does-a-no-fallback-setting-do)
- [111: How does SGLang handle constrained decoding?](#111-how-does-sglang-handle-constrained-decoding)
- [112: What is jump-forward decoding?](#112-what-is-jump-forward-decoding)
- [113: What is the tokenization problem with forced text?](#113-what-is-the-tokenization-problem-with-forced-text)
- [114: How does a token that spans a grammar boundary affect masking?](#114-how-does-a-token-that-spans-a-grammar-boundary-affect-masking)
- [115: What is the effect of a constraint on the output distribution?](#115-what-is-the-effect-of-a-constraint-on-the-output-distribution)
- [116: Can constrained decoding change the quality of the answer?](#116-can-constrained-decoding-change-the-quality-of-the-answer)
- [117: How does field order in a schema matter?](#117-how-does-field-order-in-a-schema-matter)
- [118: What is the problem with infinite whitespace in JSON?](#118-what-is-the-problem-with-infinite-whitespace-in-json)
- [119: What happens when the constraint has no valid next token?](#119-what-happens-when-the-constraint-has-no-valid-next-token)
- [120: How does the end-of-sequence token interact with a grammar?](#120-how-does-the-end-of-sequence-token-interact-with-a-grammar)
- [121: What are the costs of a mask on GPU memory and transfer?](#121-what-are-the-costs-of-a-mask-on-gpu-memory-and-transfer)
- [122: How does speculative decoding interact with grammars?](#122-how-does-speculative-decoding-interact-with-grammars)
- [123: How do you cache compiled grammars in a multi-tenant service?](#123-how-do-you-cache-compiled-grammars-in-a-multi-tenant-service)
- [124: What is the impact of tokenizer changes on compiled grammars?](#124-what-is-the-impact-of-tokenizer-changes-on-compiled-grammars)
- [125: What is ReDoS and does it apply to guided generation?](#125-what-is-redos-and-does-it-apply-to-guided-generation)
- [126: Is user-supplied schema safe to use with a server?](#126-is-user-supplied-schema-safe-to-use-with-a-server)
- [127: How does a constrained output help with prompt injection?](#127-how-does-a-constrained-output-help-with-prompt-injection)
- [128: What is the risk of trusting the schema for security decisions?](#128-what-is-the-risk-of-trusting-the-schema-for-security-decisions)
- [129: How do you evaluate a guided decoding setup?](#129-how-do-you-evaluate-a-guided-decoding-setup)
- [130: What is the parse rate metric?](#130-what-is-the-parse-rate-metric)
- [131: How do you debug a backend that produces wrong output?](#131-how-do-you-debug-a-backend-that-produces-wrong-output)
- [132: What are common causes of a schema compile error?](#132-what-are-common-causes-of-a-schema-compile-error)
- [133: Which regex features are hard to support in finite automata?](#133-which-regex-features-are-hard-to-support-in-finite-automata)
- [134: How do you map a JSON schema keyword that a backend does not support?](#134-how-do-you-map-a-json-schema-keyword-that-a-backend-does-not-support)
- [135: How do you choose between a JSON schema constraint and a grammar?](#135-how-do-you-choose-between-a-json-schema-constraint-and-a-grammar)
- [136: How does constrained decoding interact with reasoning models?](#136-how-does-constrained-decoding-interact-with-reasoning-models)
- [137: How do you apply structured output after a tool call?](#137-how-do-you-apply-structured-output-after-a-tool-call)
- [138: What is the difference between structured outputs and function calling in hosted APIs?](#138-what-is-the-difference-between-structured-outputs-and-function-calling-in-hosted-apis)
- [139: How do you handle partial output when streaming?](#139-how-do-you-handle-partial-output-when-streaming)
- [140: What is a streaming parser for structured output?](#140-what-is-a-streaming-parser-for-structured-output)
- [141: How does KV cache reuse interact with constraints?](#141-how-does-kv-cache-reuse-interact-with-constraints)
- [142: How do you size the GPU memory for many concurrent constrained requests?](#142-how-do-you-size-the-gpu-memory-for-many-concurrent-constrained-requests)
- [143: How do you choose a backend for a production service?](#143-how-do-you-choose-a-backend-for-a-production-service)
- [144: What is the difference between Outlines core and the Outlines library?](#144-what-is-the-difference-between-outlines-core-and-the-outlines-library)
- [145: How do you make a generator deterministic across machines?](#145-how-do-you-make-a-generator-deterministic-across-machines)
- [146: What happens when the model is quantized?](#146-what-happens-when-the-model-is-quantized)
- [147: How do you monitor a guided decoding service in production?](#147-how-do-you-monitor-a-guided-decoding-service-in-production)
- [148: What is a practical rollout plan for a new schema?](#148-what-is-a-practical-rollout-plan-for-a-new-schema)
- [149: What is the design trade-off between a strict schema and a loose one?](#149-what-is-the-design-trade-off-between-a-strict-schema-and-a-loose-one)
- [150: How would you design a structured extraction pipeline with Outlines?](#150-how-would-you-design-a-structured-extraction-pipeline-with-outlines)

---

# Easy Questions (1-50)

## 1: What is Outlines?

Outlines is an open-source Python library for structured generation. It makes a language model produce output that follows a format you define, such as a JSON schema, a regular expression, a grammar or a fixed list of choices. It is maintained by the team at .txt (dottxt-ai).

## 2: What is guided generation?

Guided generation means constraining what a language model is allowed to output while it generates text. Instead of asking the model nicely for JSON and hoping it complies, the decoding step only allows tokens that keep the output valid for the format you gave. The result is output that parses and matches the shape you asked for.

## 3: What is structured generation?

Structured generation is the broader term for getting a model to return data in a defined structure, such as an object with typed fields, a date in a fixed pattern, or one value from an enum. Guided generation is the technique that enforces that structure during decoding. Outlines is one library that does it.

## 4: Why do language models need constraints for structured output?

A model predicts tokens based on probability, so it can add stray text, miss a closing brace, or invent a field name. Prompting helps, but it does not guarantee valid output. Constraints remove invalid options at each step, so the output is valid by construction.

## 5: What is constrained decoding?

Constrained decoding is the general name for changing the sampling step of a language model so that it only chooses tokens allowed by a rule. The rule can be a regex, a context-free grammar or a JSON schema. The model still picks the most likely allowed token, so the text stays natural within the limits of the rule.

## 6: What is logit masking?

Logit masking is the core trick behind most constrained decoding. At each step the model outputs a score (a logit) for every token in its vocabulary. The constraint engine sets the score of every token that would break the rule to negative infinity, so the sampler can only choose valid tokens.

## 7: What is a token in this context, and why does it matter?

A token is a piece of text the model works with, often a word fragment, a word or a punctuation mark. Constraints work on tokens, not characters, so a rule like "the next character must be a quote" has to be translated into the set of tokens that contain or allow that quote. Tokenizer details can make constraints harder than they look.

## 8: How do you install Outlines?

Install it with pip: `pip install outlines`. You also need the backend you plan to use, for example `transformers` and `torch` for Hugging Face models, or `vllm` for an offline vLLM engine. Check the Outlines docs for the extras that match your backend.

## 9: What does the import of Outlines usually look like?

Most code starts with `import outlines`, then loads a model with a helper such as `outlines.from_transformers`, and builds a generator with `outlines.Generator`. The helper wraps your existing inference object so Outlines can access the logits.

## 10: What is outlines.Generator?

`outlines.Generator` is the Outlines 1.x class that pairs a model with an output type. You create it once with `outlines.Generator(model, output_type)`, then call it with a prompt to get output in that type. The output type can be a Pydantic model, a `Literal` of allowed strings, or a constraint type such as a regex.

## 11: Show a minimal Outlines 1.x example that returns a Pydantic object.

```python
from pydantic import BaseModel
from transformers import AutoModelForCausalLM, AutoTokenizer
import outlines

class Ticket(BaseModel):
    title: str
    priority: int

name = "Qwen/Qwen2.5-0.5B-Instruct"
hf_model = AutoModelForCausalLM.from_pretrained(name)
tokenizer = AutoTokenizer.from_pretrained(name)

model = outlines.from_transformers(hf_model, tokenizer)
generator = outlines.Generator(model, Ticket)

ticket = generator("Write a ticket for a login bug that blocks users.")
print(ticket.title, ticket.priority)
```

The output is a parsed `Ticket` object, so you can use the fields directly.

## 12: What is a choice constraint in Outlines?

A choice constraint limits the output to one of a fixed set of strings. In Outlines 1.x you pass a `Literal` type as the output type, for example `Literal["positive", "negative", "neutral"]`. This is useful for classification, because the model cannot return a label outside your list.

## 13: How do you make a classifier with Outlines?

Define the labels with `Literal`, create a generator with that type, and call it on a prompt that includes the text to classify. Because the output is restricted to the labels, you do not need to clean up extra words or handle unknown labels.

```python
from typing import Literal
import outlines

Sentiment = Literal["positive", "negative", "neutral"]
generator = outlines.Generator(model, Sentiment)
label = generator("Classify the sentiment: The checkout was fast and easy.")
```

## 14: What is a regex constraint?

A regex constraint forces the output to match a regular expression. It is useful for values with a known pattern, such as a product code, a date in `YYYY-MM-DD` form or a phone number. The model can only produce text that the pattern accepts.

## 15: What is a JSON schema in this context?

A JSON schema is a standard document that describes the shape of a JSON object: the field names, their types and which fields are required. Outlines can use a JSON schema as a constraint, so the model writes JSON that matches the schema. Pydantic models can produce JSON schemas, so you rarely write them by hand.

## 16: Why use Pydantic with guided generation?

Pydantic gives you a typed class that describes the output, and it can generate the matching JSON schema. You get validated Python objects back, with types and defaults checked. Outlines can accept the Pydantic class as the output type, so one class serves both the constraint and your code.

## 17: What happens if the model output does not match the schema?

With guided generation, the output should always match, because invalid tokens are masked during decoding. Problems can still appear at the edges. For example, the model may hit the maximum token limit before it closes the JSON, so you should set a generous limit and handle truncated output.

## 18: What is the difference between prompting for JSON and guided JSON?

Prompting for JSON asks the model to produce JSON, and it may succeed most of the time. Guided JSON constrains each token so invalid JSON cannot be produced. Prompting still helps because the constraint guarantees the shape, but it does not guarantee that the content is correct.

## 19: Does guided generation make the answer correct?

No. Guided generation guarantees the format, not the facts. A model can return a valid JSON object with a wrong value in it. You still need prompts, examples, evaluation and sometimes retrieval to get correct content.

## 20: What is a context-free grammar in this context?

A context-free grammar (CFG) describes a language with rules that can nest, such as balanced brackets, expressions or a small programming language. A regex cannot describe nesting well, so CFGs are used for things like SQL subsets or arithmetic. Outlines and other engines can accept grammars in formats such as EBNF or GBNF.

## 21: What is GBNF?

GBNF is the grammar format used by llama.cpp. It is a variant of Backus-Naur Form that describes the allowed output as named rules. llama.cpp uses it to constrain generation when you pass a grammar with the request.

## 22: What is a finite state machine in guided generation?

A finite state machine (FSM) is a model of allowed text as a set of states and transitions. Each state says which characters can come next, and each transition moves to a new state. Outlines compiles a regex or schema into an FSM, then uses the current state to decide which tokens to mask.

## 23: What is the role of the tokenizer in guided generation?

The tokenizer decides which strings each token can represent. The constraint engine needs to know, for every token in the vocabulary, whether appending it keeps the output valid. A tokenizer with unusual tokens or byte-level pieces can make this mapping more complex.

## 24: How do you pass a prompt to an Outlines generator?

You call the generator like a function and pass the prompt as a string. In 1.x you can also pass chat-style input, depending on the backend. Keep the prompt clear about the task, because the constraint only controls the form, not the reasoning.

## 25: How do you limit the number of tokens generated?

Pass a token limit when you call the generator, such as `max_new_tokens`. This protects you from runaway output, but it also means that a long structured output can be cut off before it closes. Pick a limit that fits the largest expected output.

## 26: What is the Hugging Face Transformers backend?

The Transformers backend uses models loaded with the Hugging Face `transformers` library, usually on your own GPU or CPU. In Outlines 1.x you wrap the loaded model and tokenizer with `outlines.from_transformers`. It is a good choice for local experiments and small to medium models.

## 27: What is the vLLM backend?

vLLM is a high throughput inference server. Outlines can wrap an offline vLLM engine with `outlines.from_vllm_offline`, so you can run structured generation inside your Python process. For a separate server, vLLM has its own structured output options.

## 28: What is the llama.cpp backend?

llama.cpp is a C/C++ inference engine that runs quantized GGUF models on CPUs and consumer GPUs. Outlines can wrap a llama.cpp model with `outlines.from_llamacpp`. llama.cpp also has its own GBNF grammar and JSON schema options that work without Outlines.

## 29: What is a generator call returning for a Pydantic output type?

It returns an instance of your Pydantic class, not a raw string. That means you can read fields by name, and Pydantic will validate types on creation. If you need the plain JSON string instead, you can call `model_dump_json()` on the instance.

## 30: What is the difference between a model and a generator in Outlines?

The model is the wrapped inference object that can produce logits for a prompt. The generator combines that model with an output type and handles the constraint, the decoding loop and the parsing. You create the model once, then build generators for different output types.

## 31: What are common output types in Outlines 1.x?

Common output types include Pydantic models, `Literal` choices, regex patterns and grammars. Simple Python types such as int, float and bool can also be used. Check the docs for the exact list in your version, since types change between releases.

## 32: What is a boolean constraint?

A boolean constraint restricts the output to true or false, written in the format the library expects. It is a small case of a choice constraint. You can also use a `Literal` of two strings if you want custom labels such as yes and no.

## 33: What is an integer constraint?

An integer constraint restricts the output to whole numbers. Outlines can build the constraint from a type or from a Pydantic field of type int. This is useful for scores, counts and ratings, because the model cannot return words or decimals in that position.

## 34: What is the JSON output format in OpenAI-compatible APIs?

OpenAI-style APIs use the `response_format` field in chat completions. You set its type to `json_schema` and pass the schema, and the server enforces the shape. Many OpenAI-compatible servers, including vLLM, accept this field, so your client code can stay the same.

## 35: How do you call an OpenAI-compatible server with a JSON schema from Node.js?

Send an HTTP request with `fetch` to the `/v1/chat/completions` route and include a `response_format` object with a JSON schema. The example below assumes a local vLLM server on port 8000.

```javascript
const schema = {
  type: "object",
  properties: {
    title: { type: "string" },
    priority: { type: "integer" },
  },
  required: ["title", "priority"],
  additionalProperties: false,
};

const res = await fetch("http://localhost:8000/v1/chat/completions", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "Qwen/Qwen2.5-0.5B-Instruct",
    messages: [{ role: "user", content: "Write a ticket for a login bug." }],
    response_format: {
      type: "json_schema",
      json_schema: { name: "ticket", schema, strict: true },
    },
  }),
});

const data = await res.json();
const ticket = JSON.parse(data.choices[0].message.content);
```

## 36: What does the strict flag mean in a JSON schema response format?

In OpenAI-style APIs, `strict: true` asks the server to enforce the schema exactly, so the output must match. Without it, the server may only try to follow the schema. Strict mode also usually requires `additionalProperties: false` and all fields listed as required.

## 37: What is the difference between a JSON schema and a JSON object mode?

JSON object mode only guarantees that the output is valid JSON, but it does not guarantee field names or types. A JSON schema guarantees the shape as well. For data you will parse into a typed object, a schema is almost always the better choice.

## 38: Can guided generation handle nested objects and arrays?

Yes. JSON schemas support nested objects and arrays, and Outlines can enforce them. Nesting increases the size of the constraint and the time it takes to compile, so keep schemas as small as the task allows.

## 39: What is an enum in a schema?

An enum is a list of allowed values for one field. In a JSON schema it appears as an `enum` keyword. In Pydantic it is usually a `Literal` or a Python `Enum` class. The model can only output one of the listed values.

## 40: How do you get a list of items with Outlines?

Use a Pydantic model with a `list` field, such as `items: list[str]`, or use a JSON schema with an array type. The generator then returns one object with a list inside it, which is often easier to parse than free text.

## 41: What is greedy decoding?

Greedy decoding picks the single highest scoring allowed token at each step. It is deterministic for the same model and prompt, which makes structured output more repeatable. Sampling uses randomness instead, which can produce more varied text.

## 42: Why does temperature matter for structured output?

Temperature controls how random the sampling is. Low temperature makes the output more stable and usually more accurate for extraction tasks. High temperature adds variety, which is useful for creative work but rarely needed for data formats.

## 43: What is a prompt template in guided generation?

A prompt template is a fixed text with slots that you fill with input for each call. It keeps the instructions stable between calls. Outlines does not require a special template format, so you can use plain Python f-strings or the chat template of your model.

## 44: Why is it helpful to show an example of the output format in the prompt?

An example helps the model understand the meaning of each field, even though the constraint already enforces the shape. Examples are especially useful for fields with unusual values, such as a date format or a category name. Keep examples short so they do not crowd the context.

## 45: How do you use a local JSON file as a schema?

Load the file with `json.load`, then pass the resulting dict as the schema. The format is the same JSON Schema that other tools produce. This is handy when the schema is shared with an API or a validation step.

## 46: What is the difference between a constraint and a validator?

A constraint restricts what the model can generate during decoding, so invalid output cannot happen. A validator checks the output after generation and rejects or repairs it. Guided generation uses constraints, while tools such as Pydantic validators work after the fact. Using both is common.

## 47: What is a schema in terms of programming languages?

A schema is a description of data shape, similar to a type in a programming language. JSON schemas describe objects in JSON, Pydantic models describe Python classes, and a grammar describes a language. Guided generation turns these descriptions into rules for the decoder.

## 48: Can you use Outlines with a model served by a remote API?

Outlines works by changing the sampling step, so it needs access to the logits. Most hosted APIs do not expose logits for custom masking, so Outlines is best with local or self-hosted models. For hosted models, use the provider's own structured output feature.

## 49: What do hosted providers offer for structured output?

Providers such as OpenAI and Google Gemini accept a JSON schema in the request and enforce it on their side. The exact fields and supported schema features differ by provider and model. Read the current API docs before you depend on a feature.

## 50: What is one simple rule for choosing a structured output approach?

Use a provider's structured output when you call a hosted model. Use an engine's guided decoding, such as Outlines, XGrammar or llama.cpp grammars, when you run the model yourself and need strict control. In both cases, define a small schema and test it with real inputs.

# Moderate Questions (51-100)

## 51: How do you load a model with Outlines and vLLM offline?

Create the vLLM engine with the `vllm` package, then wrap it with `outlines.from_vllm_offline`. The wrapped object works with `outlines.Generator` like any other model. This keeps batching and GPU memory handling in vLLM while Outlines does the masking.

```python
from vllm import LLM
import outlines

llm = LLM(model="Qwen/Qwen2.5-0.5B-Instruct")
model = outlines.from_vllm_offline(llm)
```

## 52: How do you load a llama.cpp model with Outlines?

Create a `llama_cpp.Llama` object from the llama-cpp-python package, then pass it to `outlines.from_llamacpp`. You need a GGUF model file. The generator then works the same way as with Transformers.

## 53: How does batching work with a generator?

Batching sends several prompts at once so the GPU does more work per step. Depending on the backend, a generator may also accept a list of prompts, so check the docs for your version. Batching changes throughput, not the format of each result.

## 54: What is the cost of compiling a schema into a constraint?

Building the constraint can take time, especially for large schemas, complex regex or grammars. Outlines caches some work, and engines such as XGrammar compile the grammar once and reuse it. Build generators once at startup instead of on every request.

## 55: Why can a regex constraint be slow to compile?

A regex is turned into an automaton, and the automaton is then mapped onto every token in the vocabulary. Large vocabularies and complicated patterns make this mapping costly. Keep patterns simple, and avoid large bounded repetitions such as `{1,5000}`.

## 56: How do you handle a model that stops too early?

First check the token limit, because a cut-off output is the most common cause of invalid JSON with a constraint. Then check the stop token and the chat template, since a template mismatch can cause the model to end the answer early. Log the raw output so you can see where it stopped.

## 57: How do you handle a schema with optional fields?

Mark the field as optional in the Pydantic model, such as `notes: str | None = None`. The schema then lists the field as not required. Be careful with optional fields that the model may skip for no good reason, because some models omit them even when they have a value.

## 58: How do you handle a field with a default value?

A default value in Pydantic becomes a default in the JSON schema, but the model may still generate the field. If the field must always contain a value, make it required. Use defaults for values you fill in your code after generation.

## 59: What is the difference between a Pydantic model and a dataclass as an output type?

Pydantic models produce JSON schemas and validate values, so they are the common choice for Outlines. A plain dataclass does not validate types, so you would need to build the schema yourself. Use Pydantic unless you have a strong reason not to.

## 60: How do you parse a result that is returned as a JSON string?

If you get a string, load it with `json.loads`, then validate it with the Pydantic model using `Model.model_validate_json(text)`. Validation adds a second check that the values have the right types, which is useful when you change the schema later.

## 61: How do you write a regex for a date in YYYY-MM-DD format?

A simple pattern is `\d{4}-\d{2}-\d{2}`. It checks the shape but not whether the month or day exists. If you need valid dates, add a validation step after generation or use a pattern for months and days that is more strict.

## 62: How do you constrain a field to a string of a fixed length?

Use a regex such as `[A-Z]{3}` for three uppercase letters, which is a common currency code pattern. The model can only generate that shape. Remember that the regex only controls characters, so it does not check that the code is a real currency.

## 63: What is the difference between a regex and a grammar for guided generation?

A regex describes flat patterns, such as dates, codes or simple lists. A grammar can describe nested and recursive structures, such as expressions or nested JSON-like data. Choose a regex when it is enough, because regex constraints are usually faster to compile and easier to read.

## 64: How do you write a CFG for a simple arithmetic expression?

Define rules for expressions, terms and factors. For example, an expression is a term followed by optional plus or minus terms, and a factor is a number or a parenthesized expression. Outlines and other engines take grammars in formats such as EBNF or GBNF, so check which one your backend expects.

## 65: How do you use GBNF with llama.cpp?

You pass a grammar string or a grammar file with the request, for example the `grammar` field on the llama-server completion endpoint. The server then masks tokens using that grammar. This works without Outlines and is a good option for llama.cpp deployments.

## 66: What is the json_schema option in llama.cpp?

llama.cpp server also accepts a JSON schema in the request and converts it into a grammar internally. This is convenient when you already have a schema. Schema support is not complete for every keyword, so test your schema against the server.

## 67: How do you handle Unicode in regex constraints?

Engines work on bytes or code points, so a character class that is simple in English may behave differently with accented letters or emoji. Test your regex with non-ASCII input, and decide whether you want to allow those characters at all. Use explicit Unicode classes where the engine supports them.

## 68: How do you run a generator on a GPU and CPU mix?

Load the model on the device you want with the backend options, such as `device_map` in Transformers or GPU layers in llama.cpp. Outlines then uses the logits from wherever the model runs. Watch memory use, because masks and caches add some overhead.

## 69: How do you measure structured generation speed?

Measure tokens per second and time per request for a fixed set of prompts, with and without the constraint. Run a warmup first so compilation and caching do not skew the numbers. Compare the same model, prompt and output length, because different schemas produce different lengths.

## 70: What is a good way to test a schema?

Write a small test set with typical inputs and some edge cases. Run the generator on each one and check the parsed output against expected values. Include inputs where the right answer is empty or unknown, because that is where schemas often cause trouble.

## 71: What is a common mistake with an enum or Literal type?

A common mistake is a Literal that uses labels the prompt never mentions, so the model has to guess. Explain the allowed labels in the prompt, and keep their names short and clear. Mismatched casing, such as "Positive" in the schema and "positive" in your code, also causes bugs.

## 72: How do you make a generator for many output types?

Build one model object and several generators, one per output type. The model can be reused, but each generator holds its own constraint. This avoids reloading weights and keeps each task's constraint separate.

## 73: How do you use Outlines with chat models?

Format the messages with the model's chat template, then pass the resulting prompt to the generator. Some Outlines versions also accept chat input objects. Chat formatting matters because the model was trained on a specific template, and a wrong template can lower quality.

## 74: What is a system prompt's role when using guided generation?

The system prompt sets the behavior, tone and task instructions. The schema controls the format, so the system prompt should focus on what to extract or decide. Avoid repeating the whole schema in text when the constraint already enforces it, unless the field meanings are unclear.

## 75: How do you pass several inputs to extract data from one document?

Include the document in the prompt, then ask for a single Pydantic object that holds all the fields you need. One call with one schema is often better than many calls, because the model can read the document once. Split long documents into chunks if they do not fit in the context window.

## 76: How do you handle long input that does not fit the context window?

Split the input into chunks that fit, run the generator on each chunk, then merge the results. Merging needs rules for conflicts, such as keeping the first value or the most common one. Keep the chunk boundaries in mind, since a field can span two chunks.

## 77: What is the difference between an Outlines generator and a plain model call?

A plain model call returns free text and needs your code to parse it. An Outlines generator constrains the decoding step and returns a parsed Python object. The generator adds a small cost per token but removes the need for retry and repair logic.

## 78: How do you retry when output still fails to parse?

Retry rarely helps with a correct constraint, but it can help when the token limit cuts off output or when a backend has a bug. Set a small retry count, log the raw text on each failure, and raise an error after the last try. Do not retry forever.

## 79: How do you log structured output for debugging?

Log the prompt, the schema version, the model name, the parameters and the raw output. Keep a hash of the schema so you can tell which version produced each result. This helps when a result is wrong after a schema change.

## 80: What is a schema version and why does it matter?

A schema version is a label for the shape of your output at a given time. When you add or rename fields, old stored data may no longer match the new schema. Store the version with the output so your code can read both versions safely.

## 81: How does guided generation affect tool calling?

Guided generation can force the arguments of a tool call to match a schema, which is a clean way to build tool calls with local models. Tool calling frameworks often use this internally. The model still chooses which tool to call, so you need a separate way to guard against wrong choices.

## 82: How do you constrain a model to call one of several functions?

Define each function's arguments as a Pydantic model, then combine them in a union or a tagged model with a name field. The output then includes the function name and its arguments. Your code dispatches on the name, which keeps the logic in plain Python.

## 83: What does a union type do in a schema?

A union lets a field accept one of several shapes, such as text or a number. In a schema it appears as `anyOf` or `oneOf`. Unions are harder for constraints than simple types, so keep them small and test them.

## 84: How do you keep a generated answer short?

Set a low token limit, ask for short values in the schema field descriptions, and add a maximum length in the schema with `maxLength` or a bounded regex. The constraint then enforces the limit. A short limit can cut off valid output, so choose it with care.

## 85: What are field descriptions good for in a schema?

Field descriptions tell the model what each field means, which can improve output quality. In Pydantic you add them with `Field(description=...)`, and they appear in the JSON schema. Write them as short instructions, such as "ISO 8601 date of the event".

## 86: How does a Pydantic validator interact with a constraint?

A constraint decides the tokens during decoding, and a Pydantic validator runs after parsing. A validator can reject values the schema cannot express, such as a start date after an end date. Use validators for cross-field rules, and constraints for the shape.

## 87: How do you handle Python enums in a Pydantic model?

Use a standard `Enum` subclass with string values, then use it as the field type. Pydantic will put the allowed values in the JSON schema. Give enum values stable names, because renaming them later changes the constraint.

## 88: How do you handle null values?

Allow null with a union with `None`, such as `str | None`. Make sure the prompt explains when null is correct. Models often avoid null, so a missing value can end up as an empty string unless you give a clear rule.

## 89: What is the best way to check a constraint without a model?

You can test a regex against sample strings with Python's `re` module, and test a schema with a validator such as `jsonschema`. These checks confirm the rule itself, not the model output. Run them in unit tests so schema bugs are caught before you call the model.

## 90: How do you compare two schemas?

Compare the JSON schema outputs from Pydantic with a diff tool, or check the field names and types in code. Look for renamed fields, changed types and removed required fields. A small schema change can break parsing in downstream code.

## 91: How do you prevent extra fields in the output?

Set `additionalProperties` to false in the schema, or set `extra="forbid"` in the Pydantic model config. Then the constraint or the validator rejects any field you did not define. This is a good default for data you store.

## 92: What is an alternative to Outlines for simple JSON?

For simple cases, you can use the built-in JSON or schema modes of your engine, such as vLLM's structured output options or llama.cpp's JSON schema support. These need less setup if you do not need the full Outlines API. Choose Outlines when you want one library across several backends.

## 93: What is the role of max_new_tokens in guided generation?

It limits how many tokens the model can generate after the prompt. For structured output, it must be large enough to fit the longest valid answer. Too small a value leads to truncated JSON, and too large a value wastes time only when the model does not stop early.

## 94: How do you keep a generator stable across library upgrades?

Pin the Outlines version and the backend versions in your lock file. Run a regression test set after each upgrade, because output details can change. Read the changelog before upgrading, since the API has changed between major releases.

## 95: How does Outlines differ between 0.x and 1.x?

The 0.x API used functions in the `outlines.generate` namespace, such as `outlines.generate.json`, and model classes in `outlines.models`. The 1.x API uses `outlines.from_<backend>` helpers and `outlines.Generator` with an output type. Code written for 0.x needs changes to run on 1.x.

## 96: What is a legacy call pattern to avoid in new code?

Older code calls `outlines.generate.json(model, Schema)` or `outlines.generate.regex(...)`. These are 0.x patterns. In new projects, use `outlines.Generator` with the output type, and check the docs for the current name of any constraint you need.

## 97: How do you run Outlines in a web service?

Load the model once at startup, build the generators, then reuse them for each request. Protect the model with a lock or a queue if the backend is not safe for concurrent calls. Put a timeout on each call so one slow request does not block the others.

## 98: How do you handle concurrency with a shared generator?

Check whether your backend supports concurrent calls. Some engines, such as vLLM's server, handle many requests at once with continuous batching. A local Transformers model in one process often needs a queue, so requests are processed one at a time.

## 99: How does guided generation affect latency?

The masking adds a small cost per token, and building the constraint adds a one-time cost. Engines like XGrammar keep this overhead low for most schemas. Measure latency for your own schema, since large or deeply nested schemas can slow things down more.

## 100: When is guided generation not the right tool?

It is not the right tool when the output is free text, when the schema is so loose that a plain prompt works, or when you call a hosted model that has no logit access and offers its own structured output. In those cases, use the simplest method and validate the result after generation.

# Advanced Questions (101-150)

## 101: How does a token mask get computed for a regex at each step?

The regex is compiled into a deterministic automaton, and the current automaton state is tracked as tokens are chosen. For each state, the engine looks up which vocabulary tokens lead to a valid next state. Those tokens form the allowed set, and every other logit is set to negative infinity before sampling.

## 102: Why is precomputing the token index important?

Checking every token against the automaton at each step would be too slow for vocabularies of 100,000 tokens or more. Outlines builds an index that maps each automaton state to its allowed tokens and next states ahead of time. At decode time the engine just looks up the row for the current state.

## 103: What is the cost of a naive per-step vocabulary scan?

It is roughly the vocabulary size times the number of steps, multiplied by the cost of one automaton transition. For long outputs and large vocabularies, this adds up quickly and dominates decoding time. Precomputed masks, or bitmasks in native code, reduce this to a few memory reads per step.

## 104: What is a bitmask in grammar-constrained decoding?

A bitmask stores one bit per vocabulary token, where a set bit means the token is allowed. Engines such as XGrammar and llguidance build these masks in native code and apply them on the GPU or CPU. A 128,000 token vocabulary needs about 16 KB per step in this form.

## 105: What is XGrammar and why is it used in serving engines?

XGrammar is an open-source grammar engine from the MLC team, written in C++ with Python bindings. It compiles JSON schemas, regex and EBNF grammars, and it splits tokens into those that are always valid and those that need a runtime check. This split makes masking fast, and it is the default guided decoding backend in several serving engines.

## 106: How does the context-independent token split work?

Many tokens are valid or invalid in a given grammar state without looking at the rest of the stack. XGrammar precomputes the masks for those tokens. Only the remaining context-dependent tokens are checked at runtime, which keeps the per-step work small.

## 107: Why does JSON need more than a finite state machine?

JSON allows nested objects and arrays, so it needs a stack to match the closing brackets. A plain finite state machine cannot count nesting depth. Engines use a pushdown automaton or an Earley-style parser to handle this, while flat regex stays with a finite state machine.

## 108: What is llguidance?

llguidance is a grammar engine written in Rust by Microsoft, used by the Guidance library and available as a guided decoding backend in some engines. It uses an Earley parser so it can handle many grammars with a low per-token cost. Its design aims to keep overhead low even for complex schemas.

## 109: How does vLLM choose a structured output backend?

Recent vLLM releases configure the backend on the server with a structured output option, and the default is auto. In auto mode vLLM picks a backend for each request, and some versions fall back to another backend when a request fails. Older versions selected the backend per request with a field such as `guided_decoding_backend`, which is now deprecated. Check the flags for the version you run.

## 110: What does a no-fallback setting do?

A no-fallback setting makes the engine fail a request when the chosen backend cannot support it, instead of silently switching to another backend. This is useful when you need predictable behavior or tests that check which backend ran. Without it, the output may come from a different engine with different edge behavior.

## 111: How does SGLang handle constrained decoding?

SGLang supports regex and JSON schema constraints through pluggable backends, with XGrammar as the usual choice. It also has a jump-forward decoding path that fills in fixed text, such as a key name, without sampling each token. This reduces the number of forward passes for schemas with many fixed tokens.

## 112: What is jump-forward decoding?

Jump-forward decoding detects that the grammar allows only one continuation, such as a fixed field name or a quote. The engine appends that text directly without running the model for each token. The text is then tokenized and added to the context, which saves time for schemas with long fixed parts.

## 113: What is the tokenization problem with forced text?

The tokens the model would normally produce for a string may differ from the tokens you get by tokenizing that string on its own. If the engine inserts forced text using a different tokenization, the model sees a sequence it rarely produced, which can hurt quality. Engines handle this by retokenizing carefully or by keeping canonical forms.

## 114: How does a token that spans a grammar boundary affect masking?

A single token may contain the end of one grammar element and the start of another, such as a closing quote followed by a comma. The mask must allow the token only if the whole token keeps the output valid. This is why the engine checks token text against the automaton, not just single characters.

## 115: What is the effect of a constraint on the output distribution?

Masking removes invalid tokens and renormalizes the rest. This is not the same as the unconstrained distribution restricted to the valid set, because the model's own probabilities of later tokens are not changed. In practice the result is close to the model's own preferences, but it can shift output for ambiguous schemas.

## 116: Can constrained decoding change the quality of the answer?

Yes. Constraints can help by removing wasted tokens, but they can also hurt when the schema forces the model to choose a value before it has reasoned about it. A field order that asks for the answer before the explanation can lower accuracy. Put reasoning fields before the final answer field when you need reasoning.

## 117: How does field order in a schema matter?

The model generates fields in the order they appear in the schema. Putting a short reasoning field first gives the model space to think before it fills a decision field. Putting the answer first commits the model before it has written any reasoning.

## 118: What is the problem with infinite whitespace in JSON?

Standard JSON allows any amount of whitespace between tokens, so a model can keep producing spaces without ever progressing. Engines and schema settings often limit whitespace, or they forbid it after a certain depth. Without a limit, a request can run until the token cap and return truncated output.

## 119: What happens when the constraint has no valid next token?

A dead end means the grammar state allows no tokens, which should not happen with a correct grammar and tokenizer. It often means the EOS token or a special token was not handled, or the tokenizer cannot produce a needed character. Engines raise an error in this case, and you should test grammars against your exact tokenizer to find these gaps.

## 120: How does the end-of-sequence token interact with a grammar?

The end-of-sequence token should only be allowed when the grammar is in an accepting state. If it is allowed too early, the output stops in the middle of a value. If it is never allowed, the model cannot stop cleanly and runs to the token limit.

## 121: What are the costs of a mask on GPU memory and transfer?

Each step needs a mask that is applied to the logits, so the mask must be built and moved to the device. Bitmask transfer is small, but building it on the CPU in Python can stall the GPU. Engines overlap mask computation with the forward pass to hide this latency.

## 122: How does speculative decoding interact with grammars?

Speculative decoding drafts several tokens and verifies them with the target model. The grammar state must advance correctly for each draft token, and rejected tokens must roll back the state. Engines that support both features must track the grammar state across the speculation window, which adds complexity.

## 123: How do you cache compiled grammars in a multi-tenant service?

Key the cache on a hash of the normalized schema or grammar text, plus the tokenizer identifier. Compiled grammars depend on the tokenizer, so the same schema compiled for two models must not share an entry. Set a size limit and evict old entries to protect memory.

## 124: What is the impact of tokenizer changes on compiled grammars?

A compiled constraint is tied to one vocabulary. If you change the tokenizer, for example by upgrading the model to a new version with a different vocabulary, cached and precompiled grammars become invalid. Rebuild the constraint with the new tokenizer and clear old cache entries.

## 125: What is ReDoS and does it apply to guided generation?

ReDoS is a denial of service attack where a regex with nested quantifiers takes exponential time on some input. In guided generation, the regex is compiled to an automaton, so matching is linear at runtime. The risk shifts to compile time, so reject user-supplied patterns or limit their size.

## 126: Is user-supplied schema safe to use with a server?

Treat schemas from users as untrusted input. A large or deeply nested schema can make compilation slow or use a lot of memory. Limit schema size, nesting depth and the number of unions, and reject patterns that are too complex.

## 127: How does a constrained output help with prompt injection?

A constraint limits the output to a fixed format, so injected text cannot add arbitrary commands to the output. It does not stop the model from choosing a harmful value inside the allowed format. Combine it with input filtering and with checks that the chosen values are allowed for the user.

## 128: What is the risk of trusting the schema for security decisions?

A schema checks shape, not truth. If a field such as "approved" is a boolean chosen by the model, an attacker who controls the input can influence it. Security decisions should be made by code with authorization rules, not by a model's structured answer.

## 129: How do you evaluate a guided decoding setup?

Build a test set with labeled outputs, then measure parse rate, field accuracy and latency for each backend and schema. Include adversarial and edge inputs. Compare against an unconstrained baseline with a validator, since the constraint may help format but hurt accuracy.

## 130: What is the parse rate metric?

Parse rate is the share of outputs that parse and validate against the schema. With a correct constraint it should be close to 100 percent, so a drop is a sign of a bug, a truncation problem or a mismatch between the schema and the backend. Track it as a health metric in production.

## 131: How do you debug a backend that produces wrong output?

Compare the raw token sequence with the mask at each step, and check whether the allowed tokens match the grammar state. Reproduce the bug with the same tokenizer and version. Try the same schema on another backend to find out whether the bug is in the engine or in your schema.

## 132: What are common causes of a schema compile error?

Common causes include unsupported JSON Schema keywords, circular references that the engine does not handle, very large enums and regex features that the automaton cannot express, such as backreferences. Simplify the schema or split it into smaller parts, then add back features one by one.

## 133: Which regex features are hard to support in finite automata?

Backreferences and lookarounds cannot be expressed as a finite automaton, so most constraint engines reject them. Lazy quantifiers and anchors need care in some engines. Write patterns with plain character classes, quantifiers and alternation for the best support.

## 134: How do you map a JSON schema keyword that a backend does not support?

Remove the keyword from the schema sent to the constraint and enforce that rule with a validator after generation. Keep a list of the keywords each backend supports, and test them. A silent drop is dangerous, so log when a keyword is removed.

## 135: How do you choose between a JSON schema constraint and a grammar?

Use a JSON schema when the output is a typed object, because the schema is easy to write and can be generated from code. Use a grammar when you need a custom language, such as a DSL or a restricted SQL subset. A grammar gives full control but needs more testing.

## 136: How does constrained decoding interact with reasoning models?

Reasoning models write thinking text before the final answer. A constraint that applies from the first token can block the thinking text, or it may allow only JSON inside the thinking span. Some engines can start the constraint only after the reasoning section, so check the backend options for reasoning support.

## 137: How do you apply structured output after a tool call?

Send the tool result back to the model with a schema for the final answer, and make the final answer the only constrained part. Keep the tool call arguments on their own schema. Mixing schemas in one step makes errors harder to trace.

## 138: What is the difference between structured outputs and function calling in hosted APIs?

Function calling asks the model to choose a function and produce arguments that match its parameter schema. Structured outputs ask for a response that matches a schema, without a function choice. Both use constrained decoding on the provider side, but the request and response shapes are different.

## 139: How do you handle partial output when streaming?

Streamed output is not valid JSON until the end, so a client cannot parse it as it arrives. Either wait for the full response, or stream a format designed for partial parsing, such as one JSON object per line. Streaming the tokens does not make the partial text valid JSON.

## 140: What is a streaming parser for structured output?

A streaming parser reads tokens as they arrive and builds a partial object, so a UI can show fields as they fill in. Libraries such as partial JSON parsers do this. The partial state is not guaranteed to match the final schema, so render it as a preview only.

## 141: How does KV cache reuse interact with constraints?

Constraints do not change the prompt, so prefix caching still works for the shared part of the prompt. The grammar state is per request, so it must be kept separate from the cache. Put the stable instructions first so the prefix cache can match across requests.

## 142: How do you size the GPU memory for many concurrent constrained requests?

Each request holds its own grammar state and mask buffers, so memory grows with concurrency. Measure the peak memory with your largest schema and your maximum batch size. Leave headroom in the KV cache budget, because the masks are small compared with the KV cache but not zero.

## 143: How do you choose a backend for a production service?

Start with the engine's default backend, which is often XGrammar. Run your schemas through each candidate and compare compile time, per-token cost, parse rate and accuracy. Choose a backend that handles your features and that has an active maintenance history.

## 144: What is the difference between Outlines core and the Outlines library?

Outlines core is a lower-level package that implements the structure and index logic, with Rust code and Python bindings. The Outlines library builds the model wrappers, generators and output types on top of it. Use the library for the high-level API, and use the core package only when you build your own integration.

## 145: How do you make a generator deterministic across machines?

Fix the model revision, tokenizer revision, backend version, dtype and sampling settings. Use greedy decoding where possible. Floating point differences across GPUs can still change the top token in rare cases, so accept small differences and test with tolerance.

## 146: What happens when the model is quantized?

Quantization changes the logits, so the model may prefer different tokens, but the mask still applies. Quantized models can be more likely to produce low-confidence fields, so run your test set on the quantized model before you ship it. Some formats, such as GGUF, also change the tokenizer path, which affects the mapping.

## 147: How do you monitor a guided decoding service in production?

Track parse rate, schema validation failures, token limit hits, compile time, cache hit rate, per-token latency and queue time. Alert when the parse rate drops or when the token limit hits rise. Log schema version and backend name with each request so you can trace problems.

## 148: What is a practical rollout plan for a new schema?

Test the schema offline on a labeled set, then run it in shadow mode next to the current system. Compare parse rate, field accuracy and latency. Roll out to a small share of traffic, and keep a fallback path to the old method until the new one proves stable.

## 149: What is the design trade-off between a strict schema and a loose one?

A strict schema reduces invalid output and makes code simpler, but it can force the model to fill fields it cannot know, which leads to made-up values. A loose schema allows nulls and free text, which gives honest answers but needs more code to handle. Choose strictness based on how costly a wrong value is.

## 150: How would you design a structured extraction pipeline with Outlines?

Define a Pydantic schema per task, use Outlines with a local backend or an engine's guided decoding, and keep the model and schema version pinned. Add a validator for cross-field rules, log parse rate and latency, and test with a labeled set before release. Keep the security checks in code outside the model, and plan for chunking and fallback on long or unusual inputs.
