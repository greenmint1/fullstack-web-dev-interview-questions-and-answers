# Instructor Interview Questions and Answers

_Last updated: December 9, 2026_

Instructor is a Python library for getting typed, validated data out of large language models. This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target Instructor 1.18 (Python), with notes on the TypeScript port (`@instructor-ai/instructor`, which uses Zod).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Instructor?](#1-what-is-instructor)
- [2: What problem does Instructor solve?](#2-what-problem-does-instructor-solve)
- [3: What is a response_model?](#3-what-is-a-response_model)
- [4: What does the return value of create() look like when response_model is set?](#4-what-does-the-return-value-of-create-look-like-when-response_model-is-set)
- [5: What is Pydantic and why does Instructor use it?](#5-what-is-pydantic-and-why-does-instructor-use-it)
- [6: How do you install Instructor?](#6-how-do-you-install-instructor)
- [7: Which Python version does Instructor 1.18 need?](#7-which-python-version-does-instructor-118-need)
- [8: What is instructor.from_provider?](#8-what-is-instructorfrom_provider)
- [9: What is instructor.from_openai?](#9-what-is-instructorfrom_openai)
- [10: What is instructor.from_anthropic?](#10-what-is-instructorfrom_anthropic)
- [11: Does Instructor work with providers other than OpenAI and Anthropic?](#11-does-instructor-work-with-providers-other-than-openai-and-anthropic)
- [12: What does response_model=User do under the hood?](#12-what-does-response_modeluser-do-under-the-hood)
- [13: What does max_retries do?](#13-what-does-max_retries-do)
- [14: Does max_retries also retry network errors?](#14-does-max_retries-also-retry-network-errors)
- [15: What is a validation error in Instructor?](#15-what-is-a-validation-error-in-instructor)
- [16: How do you make a field optional in a response model?](#16-how-do-you-make-a-field-optional-in-a-response-model)
- [17: How do you add descriptions to fields?](#17-how-do-you-add-descriptions-to-fields)
- [18: How do you restrict a field to a fixed set of values?](#18-how-do-you-restrict-a-field-to-a-fixed-set-of-values)
- [19: Can a response model contain nested models?](#19-can-a-response-model-contain-nested-models)
- [20: What is the difference between a list field and a streamed list?](#20-what-is-the-difference-between-a-list-field-and-a-streamed-list)
- [21: How do you extract a list of records from one text?](#21-how-do-you-extract-a-list-of-records-from-one-text)
- [22: What does Partial[Model] do?](#22-what-does-partialmodel-do)
- [23: What is the difference between Partial and Iterable?](#23-what-is-the-difference-between-partial-and-iterable)
- [24: Does Instructor support async code?](#24-does-instructor-support-async-code)
- [25: What do you need to set before calling a hosted model?](#25-what-do-you-need-to-set-before-calling-a-hosted-model)
- [26: What is a Mode in Instructor?](#26-what-is-a-mode-in-instructor)
- [27: Why would you change the Mode?](#27-why-would-you-change-the-mode)
- [28: What is the messages argument?](#28-what-is-the-messages-argument)
- [29: Should the schema description go in the system prompt?](#29-should-the-schema-description-go-in-the-system-prompt)
- [30: What is a class docstring used for in a response model?](#30-what-is-a-class-docstring-used-for-in-a-response-model)
- [31: How do you return an enum value from the model?](#31-how-do-you-return-an-enum-value-from-the-model)
- [32: How can you use Instructor for classification?](#32-how-can-you-use-instructor-for-classification)
- [33: What does create_with_completion return?](#33-what-does-create_with_completion-return)
- [34: How do you get token usage with Instructor?](#34-how-do-you-get-token-usage-with-instructor)
- [35: What is the purpose of the validation_context argument?](#35-what-is-the-purpose-of-the-validation_context-argument)
- [36: How do you write a field validator in Pydantic v2?](#36-how-do-you-write-a-field-validator-in-pydantic-v2)
- [37: What is a model validator?](#37-what-is-a-model-validator)
- [38: Can a validator normalize data instead of rejecting it?](#38-can-a-validator-normalize-data-instead-of-rejecting-it)
- [39: How does Instructor handle a reply that is not valid JSON?](#39-how-does-instructor-handle-a-reply-that-is-not-valid-json)
- [40: How do you see what Instructor sends to the model?](#40-how-do-you-see-what-instructor-sends-to-the-model)
- [41: What are hooks in Instructor?](#41-what-are-hooks-in-instructor)
- [42: What is a parse error event?](#42-what-is-a-parse-error-event)
- [43: How do you pass a system message with Instructor?](#43-how-do-you-pass-a-system-message-with-instructor)
- [44: Can you use an image or a PDF as input?](#44-can-you-use-an-image-or-a-pdf-as-input)
- [45: What does the stream=True argument do?](#45-what-does-the-streamtrue-argument-do)
- [46: What is the default for max_retries?](#46-what-is-the-default-for-max_retries)
- [47: Does Instructor store or cache responses?](#47-does-instructor-store-or-cache-responses)
- [48: Is Instructor a replacement for JSON mode or function calling?](#48-is-instructor-a-replacement-for-json-mode-or-function-calling)
- [49: What is the TypeScript version of Instructor?](#49-what-is-the-typescript-version-of-instructor)
- [50: Why would you choose Instructor over a general agent framework?](#50-why-would-you-choose-instructor-over-a-general-agent-framework)

### Moderate Questions (51-100)

- [51: How do you extract data from a PDF or long document?](#51-how-do-you-extract-data-from-a-pdf-or-long-document)
- [52: How do you extract from a text that is too long for one call?](#52-how-do-you-extract-from-a-text-that-is-too-long-for-one-call)
- [53: How do you combine Instructor with FastAPI?](#53-how-do-you-combine-instructor-with-fastapi)
- [54: Should you create a new Instructor client for each request?](#54-should-you-create-a-new-instructor-client-for-each-request)
- [55: How do you use Instructor with a local model through Ollama?](#55-how-do-you-use-instructor-with-a-local-model-through-ollama)
- [56: How do you test code that calls Instructor?](#56-how-do-you-test-code-that-calls-instructor)
- [57: How do you unit test a response model?](#57-how-do-you-unit-test-a-response-model)
- [58: How do you handle an empty or missing value from the model?](#58-how-do-you-handle-an-empty-or-missing-value-from-the-model)
- [59: What is a good way to extract dates?](#59-what-is-a-good-way-to-extract-dates)
- [60: How do you pass the current date to the model?](#60-how-do-you-pass-the-current-date-to-the-model)
- [61: How do you extract money amounts safely?](#61-how-do-you-extract-money-amounts-safely)
- [62: How do you extract a list of unique items?](#62-how-do-you-extract-a-list-of-unique-items)
- [63: How do you make the model return only fields that are present in the text?](#63-how-do-you-make-the-model-return-only-fields-that-are-present-in-the-text)
- [64: What is grounding in extraction?](#64-what-is-grounding-in-extraction)
- [65: How do you use Instructor for summarization with structure?](#65-how-do-you-use-instructor-for-summarization-with-structure)
- [66: How do you limit the number of list items?](#66-how-do-you-limit-the-number-of-list-items)
- [67: What is the difference between a string field and a Literal field for categories?](#67-what-is-the-difference-between-a-string-field-and-a-literal-field-for-categories)
- [68: How do you handle a new category that is not in your Literal list?](#68-how-do-you-handle-a-new-category-that-is-not-in-your-literal-list)
- [69: How do you extract structured data from an image?](#69-how-do-you-extract-structured-data-from-an-image)
- [70: How do you handle a provider rate limit error?](#70-how-do-you-handle-a-provider-rate-limit-error)
- [71: How do you set a timeout for Instructor calls?](#71-how-do-you-set-a-timeout-for-instructor-calls)
- [72: How do you log token usage and cost per request?](#72-how-do-you-log-token-usage-and-cost-per-request)
- [73: How do you use a different model for retries?](#73-how-do-you-use-a-different-model-for-retries)
- [74: How do you write a prompt for an extraction task?](#74-how-do-you-write-a-prompt-for-an-extraction-task)
- [75: What are few-shot examples and where do they go?](#75-what-are-few-shot-examples-and-where-do-they-go)
- [76: How does Instructor work with Anthropic models?](#76-how-does-instructor-work-with-anthropic-models)
- [77: Are there provider differences you should know about?](#77-are-there-provider-differences-you-should-know-about)
- [78: Why does a schema work on one provider and fail on another?](#78-why-does-a-schema-work-on-one-provider-and-fail-on-another)
- [79: What is a discriminated union and how do you use it with Instructor?](#79-what-is-a-discriminated-union-and-how-do-you-use-it-with-instructor)
- [80: Can the response model be a union at the top level?](#80-can-the-response-model-be-a-union-at-the-top-level)
- [81: How do you give the model a choice between answering and returning a tool call?](#81-how-do-you-give-the-model-a-choice-between-answering-and-returning-a-tool-call)
- [82: What does the extra setting do in a Pydantic model?](#82-what-does-the-extra-setting-do-in-a-pydantic-model)
- [83: How do field aliases work with Instructor?](#83-how-do-field-aliases-work-with-instructor)
- [84: How do you handle a field name that is a Python keyword?](#84-how-do-you-handle-a-field-name-that-is-a-python-keyword)
- [85: What is Pydantic's JSON schema and how can you see it?](#85-what-is-pydantics-json-schema-and-how-can-you-see-it)
- [86: How do you use Instructor with LangChain?](#86-how-do-you-use-instructor-with-langchain)
- [87: How do you use Instructor with LiteLLM?](#87-how-do-you-use-instructor-with-litellm)
- [88: Which Instructor helper should you use for Google Gemini?](#88-which-instructor-helper-should-you-use-for-google-gemini)
- [89: How do you choose between from_provider and from_openai?](#89-how-do-you-choose-between-from_provider-and-from_openai)
- [90: How do you point an OpenAI-compatible client at another server?](#90-how-do-you-point-an-openai-compatible-client-at-another-server)
- [91: How do you use Instructor with a streamed response and show a progress bar?](#91-how-do-you-use-instructor-with-a-streamed-response-and-show-a-progress-bar)
- [92: Why might the last streamed item not be fully valid?](#92-why-might-the-last-streamed-item-not-be-fully-valid)
- [93: How do you convert a Partial result into the full model?](#93-how-do-you-convert-a-partial-result-into-the-full-model)
- [94: How do you stop a stream early?](#94-how-do-you-stop-a-stream-early)
- [95: What is a structured output for a multi-turn chat?](#95-what-is-a-structured-output-for-a-multi-turn-chat)
- [96: How do you keep prompt and schema changes in sync?](#96-how-do-you-keep-prompt-and-schema-changes-in-sync)
- [97: How do you version a response model?](#97-how-do-you-version-a-response-model)
- [98: How do you get the reasoning from the model in addition to the answer?](#98-how-do-you-get-the-reasoning-from-the-model-in-addition-to-the-answer)
- [99: Does field order matter in the response model?](#99-does-field-order-matter-in-the-response-model)
- [100: What is a common mistake when first using Instructor?](#100-what-is-a-common-mistake-when-first-using-instructor)

### Advanced Questions (101-150)

- [101: How does Instructor turn a Pydantic model into a request?](#101-how-does-instructor-turn-a-pydantic-model-into-a-request)
- [102: What happens during a retry internally?](#102-what-happens-during-a-retry-internally)
- [103: Why do retries sometimes make the output worse?](#103-why-do-retries-sometimes-make-the-output-worse)
- [104: How does Instructor's streaming differ from a normal streamed completion?](#104-how-does-instructors-streaming-differ-from-a-normal-streamed-completion)
- [105: How does Instructor parse incomplete JSON during streaming?](#105-how-does-instructor-parse-incomplete-json-during-streaming)
- [106: What is the cost of Partial streaming for long outputs?](#106-what-is-the-cost-of-partial-streaming-for-long-outputs)
- [107: How do you guard against prompt injection in extraction?](#107-how-do-you-guard-against-prompt-injection-in-extraction)
- [108: Can a malicious document change the schema or the output shape?](#108-can-a-malicious-document-change-the-schema-or-the-output-shape)
- [109: How do you protect against oversized outputs?](#109-how-do-you-protect-against-oversized-outputs)
- [110: What happens when the model stops early because of a token limit?](#110-what-happens-when-the-model-stops-early-because-of-a-token-limit)
- [111: How do you make extraction deterministic?](#111-how-do-you-make-extraction-deterministic)
- [112: Does Instructor make an LLM output deterministic enough for a database write?](#112-does-instructor-make-an-llm-output-deterministic-enough-for-a-database-write)
- [113: How do you design a response model for evaluation?](#113-how-do-you-design-a-response-model-for-evaluation)
- [114: What is the cost impact of adding many fields to the response model?](#114-what-is-the-cost-impact-of-adding-many-fields-to-the-response-model)
- [115: How do you split a large schema into several calls?](#115-how-do-you-split-a-large-schema-into-several-calls)
- [116: How does caching work with Instructor?](#116-how-does-caching-work-with-instructor)
- [117: How do you run Instructor calls at high throughput?](#117-how-do-you-run-instructor-calls-at-high-throughput)
- [118: How do you scale extraction to millions of documents?](#118-how-do-you-scale-extraction-to-millions-of-documents)
- [119: What are the trade-offs of tool calling versus JSON mode for extraction?](#119-what-are-the-trade-offs-of-tool-calling-versus-json-mode-for-extraction)
- [120: How do you reduce validation failures in production?](#120-how-do-you-reduce-validation-failures-in-production)
- [121: How does Instructor interact with Pydantic's strict mode?](#121-how-does-instructor-interact-with-pydantics-strict-mode)
- [122: How do you handle dates and times that come back in different formats?](#122-how-do-you-handle-dates-and-times-that-come-back-in-different-formats)
- [123: How do you keep response models in a shared library across services?](#123-how-do-you-keep-response-models-in-a-shared-library-across-services)
- [124: How do you test that a prompt change did not reduce accuracy?](#124-how-do-you-test-that-a-prompt-change-did-not-reduce-accuracy)
- [125: How does Instructor fit into an observability stack?](#125-how-does-instructor-fit-into-an-observability-stack)
- [126: How do you handle PII in extracted data?](#126-how-do-you-handle-pii-in-extracted-data)
- [127: What security checks should wrap an extraction pipeline?](#127-what-security-checks-should-wrap-an-extraction-pipeline)
- [128: How do you handle a provider outage during a batch job?](#128-how-do-you-handle-a-provider-outage-during-a-batch-job)
- [129: What does a failed batch item look like in storage?](#129-what-does-a-failed-batch-item-look-like-in-storage)
- [130: How do you migrate from a hand-written JSON parser to Instructor?](#130-how-do-you-migrate-from-a-hand-written-json-parser-to-instructor)
- [131: How do you migrate from the legacy patch function?](#131-how-do-you-migrate-from-the-legacy-patch-function)
- [132: What is the difference between a model class and a schema for a provider?](#132-what-is-the-difference-between-a-model-class-and-a-schema-for-a-provider)
- [133: Why might you want a custom base model?](#133-why-might-you-want-a-custom-base-model)
- [134: How do you handle timeouts in a streaming call?](#134-how-do-you-handle-timeouts-in-a-streaming-call)
- [135: How do you design the retry policy for extraction?](#135-how-do-you-design-the-retry-policy-for-extraction)
- [136: What is the risk of high max_retries with an expensive model?](#136-what-is-the-risk-of-high-max_retries-with-an-expensive-model)
- [137: How do you choose a model for an extraction task?](#137-how-do-you-choose-a-model-for-an-extraction-task)
- [138: Scenario: a support team wants tickets tagged with product area and urgency. How do you build it?](#138-scenario-a-support-team-wants-tickets-tagged-with-product-area-and-urgency-how-do-you-build-it)
- [139: Scenario: a finance team extracts invoice totals, and a wrong total causes a payment error. What do you change?](#139-scenario-a-finance-team-extracts-invoice-totals-and-a-wrong-total-causes-a-payment-error-what-do-you-change)
- [140: Scenario: extraction works in testing but fails in production for some users. How do you debug it?](#140-scenario-extraction-works-in-testing-but-fails-in-production-for-some-users-how-do-you-debug-it)
- [141: Scenario: you need to extract from scanned forms with handwriting. Is Instructor enough?](#141-scenario-you-need-to-extract-from-scanned-forms-with-handwriting-is-instructor-enough)
- [142: How does Instructor compare to native structured output features in provider SDKs?](#142-how-does-instructor-compare-to-native-structured-output-features-in-provider-sdks)
- [143: How does Instructor compare to PydanticAI?](#143-how-does-instructor-compare-to-pydanticai)
- [144: What is the role of the TypeScript port in a mixed stack?](#144-what-is-the-role-of-the-typescript-port-in-a-mixed-stack)
- [145: How do you keep Zod and Pydantic schemas in sync across Python and Node.js?](#145-how-do-you-keep-zod-and-pydantic-schemas-in-sync-across-python-and-nodejs)
- [146: How do you evaluate whether a schema change breaks downstream consumers?](#146-how-do-you-evaluate-whether-a-schema-change-breaks-downstream-consumers)
- [147: How do you handle very large documents that exceed the context window?](#147-how-do-you-handle-very-large-documents-that-exceed-the-context-window)
- [148: Scenario: a model keeps returning a string where your field expects an integer. What do you check?](#148-scenario-a-model-keeps-returning-a-string-where-your-field-expects-an-integer-what-do-you-check)
- [149: What is the architectural role of Instructor in a RAG pipeline?](#149-what-is-the-architectural-role-of-instructor-in-a-rag-pipeline)
- [150: What would you check before you put an Instructor-based extraction feature into production?](#150-what-would-you-check-before-you-put-an-instructor-based-extraction-feature-into-production)

---

# Easy Questions (1-50)

## 1: What is Instructor?

Instructor is an open source Python library, maintained by the 567-labs team and started by Jason Liu (jxnl). You describe the data you want as a Pydantic model, and Instructor asks the LLM for that shape, validates the reply, and returns a typed Python object. It works on top of the provider SDKs and does not replace them.

## 2: What problem does Instructor solve?

Raw LLM calls return free text or loosely shaped JSON. Without help you have to write a JSON schema, parse the reply, check the fields, and retry when the model gets something wrong. Instructor does those steps for you, so you get a model instance you can use directly.

## 3: What is a response_model?

`response_model` is the argument you pass to `create()` to say what shape the output should have. It is usually a Pydantic `BaseModel` subclass.

```python
import instructor
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int

client = instructor.from_provider("openai/gpt-4o-mini")
user = client.chat.completions.create(
    response_model=User,
    messages=[{"role": "user", "content": "John is 25 years old"}],
)
print(user)  # User(name='John', age=25)
```

## 4: What does the return value of create() look like when response_model is set?

It is an instance of the `response_model` class, not the raw provider response. You access fields with attribute syntax, such as `user.name`. If you also need the raw completion object (for token usage, for example), use `create_with_completion()`, which returns a tuple of the parsed model and the raw response.

## 5: What is Pydantic and why does Instructor use it?

Pydantic is a Python library for data validation that uses type hints. Instructor uses Pydantic models for three jobs: it builds the JSON schema sent to the model, it parses the reply, and it runs validation rules on the result. Current Instructor versions expect Pydantic v2.

## 6: How do you install Instructor?

Use pip, uv or Poetry. The package name is `instructor`.

```bash
pip install instructor
# or
uv add instructor
```

You also need the SDK for the provider you use (for example `openai` or `anthropic`), and an API key set in your environment.

## 7: Which Python version does Instructor 1.18 need?

Instructor 1.18 requires Python 3.10 or newer, based on the package metadata on PyPI. Check the PyPI page before you pin a version, because the minimum can change between releases.

## 8: What is instructor.from_provider?

`from_provider` creates a client from a single string that holds the provider and the model name, separated by a slash. The provider SDK is created for you and read from the environment.

```python
import instructor

client = instructor.from_provider("anthropic/claude-haiku-4-5")
```

It is the shortest way to start. When you need to set options on the SDK client yourself, use the provider-specific helper instead.

## 9: What is instructor.from_openai?

`from_openai` wraps an existing OpenAI SDK client so it accepts `response_model`. You create the SDK client yourself, which gives you control over base URLs, timeouts and retries at the SDK level.

```python
import instructor
from openai import OpenAI

client = instructor.from_openai(OpenAI())
```

## 10: What is instructor.from_anthropic?

It is the same idea as `from_openai`, but for the Anthropic SDK. You pass an `anthropic.Anthropic()` instance and then call `client.messages.create(...)` with a `response_model` argument.

```python
import instructor
from anthropic import Anthropic

client = instructor.from_anthropic(Anthropic())
```

## 11: Does Instructor work with providers other than OpenAI and Anthropic?

Yes. Instructor has wrappers for several SDKs, including Google's GenAI SDK (`from_genai`) and LiteLLM (`from_litellm`), which covers many more providers through one interface. Ollama and Groq are also reachable through `from_provider` strings. The exact list changes over time, so check the provider page in the docs.

## 12: What does response_model=User do under the hood?

Instructor converts the Pydantic model into a JSON schema, sends it to the model as a tool or as a structured output request (depending on the provider and mode), reads the reply, and calls `User.model_validate()` on it. If validation fails, it can ask the model to try again.

## 13: What does max_retries do?

`max_retries` tells Instructor how many extra attempts to make when the reply fails validation. On each retry, the validation error message is added to the conversation so the model can correct its answer.

```python
user = client.chat.completions.create(
    response_model=User,
    messages=[{"role": "user", "content": "John is 25"}],
    max_retries=3,
)
```

## 14: Does max_retries also retry network errors?

No. `max_retries` is for validation failures in Instructor. Network and rate limit errors are handled by the provider SDK, which has its own retry settings, such as `max_retries` on the OpenAI or Anthropic client.

## 15: What is a validation error in Instructor?

It is a Pydantic `ValidationError` raised when the model's reply does not match the response model. If the retries run out, Instructor raises the error to your code. You can catch it and log the details.

## 16: How do you make a field optional in a response model?

Use `Optional[str]` with a default of `None`, or `str | None = None` on Python 3.10 and newer. Optional fields make the schema less strict, so the model can leave them out when the text does not contain the data.

```python
class Contact(BaseModel):
    name: str
    email: str | None = None
```

## 17: How do you add descriptions to fields?

Use `Field(description=...)` from Pydantic. The description is sent in the JSON schema, so it tells the model what each field means. Good descriptions often improve extraction more than prompt wording does.

```python
from pydantic import BaseModel, Field

class Invoice(BaseModel):
    total: float = Field(description="Final amount in USD, including tax")
```

## 18: How do you restrict a field to a fixed set of values?

Use `Literal` from `typing` or a Python `Enum`. The schema then lists the allowed values, and the model has to pick one of them.

```python
from typing import Literal

class Ticket(BaseModel):
    priority: Literal["low", "medium", "high"]
```

## 19: Can a response model contain nested models?

Yes. A field can use another Pydantic model, or a list of models. Instructor builds the nested schema and validates each level.

```python
class Address(BaseModel):
    city: str
    country: str

class Customer(BaseModel):
    name: str
    addresses: list[Address]
```

## 20: What is the difference between a list field and a streamed list?

A list field such as `list[Address]` gives you one complete response with all items. A streamed list, using `Iterable[Model]` with `stream=True`, yields one item at a time as each item is complete, so your code can start working before the whole reply arrives.

## 21: How do you extract a list of records from one text?

You can use a model with a list field, or the `Iterable` pattern for streaming. A list field is simpler for small outputs. For long lists, stream them so you do not wait for the full reply.

```python
from typing import Iterable

for person in client.chat.completions.create(
    response_model=Iterable[User],
    stream=True,
    messages=[{"role": "user", "content": text}],
):
    print(person)
```

## 22: What does Partial[Model] do?

`Partial[Model]` creates a version of the model where every field is optional, so Instructor can yield objects while they are still being filled in. Each yielded object has the fields that have arrived so far, and the rest are `None`.

```python
from instructor import Partial

for partial_user in client.chat.completions.create(
    response_model=Partial[User],
    stream=True,
    messages=[{"role": "user", "content": "John is 25 years old"}],
):
    print(partial_user)
```

## 23: What is the difference between Partial and Iterable?

`Partial[Model]` streams one object that gets filled in step by step. `Iterable[Model]` streams several separate complete objects, one after another. Use `Partial` for one record that you want to show as it builds, and `Iterable` for a list of records.

## 24: Does Instructor support async code?

Yes. Wrap an async SDK client, such as `AsyncOpenAI()`, with `instructor.from_openai()`, then `await` the `create()` call.

```python
import asyncio
import instructor
from openai import AsyncOpenAI

client = instructor.from_openai(AsyncOpenAI())

async def main():
    user = await client.chat.completions.create(
        response_model=User,
        messages=[{"role": "user", "content": "John is 25"}],
    )
    print(user)

asyncio.run(main())
```

## 25: What do you need to set before calling a hosted model?

Set the provider API key in an environment variable, such as `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`, or pass it to the SDK client. Never put keys in source code or in version control.

## 26: What is a Mode in Instructor?

`Mode` is an enum that tells Instructor how to ask the provider for structured data. Common choices are tool calling (`Mode.TOOLS`) and JSON output (`Mode.JSON`). Most of the time the default is right, and you only change it when a provider or model does not support the default well.

## 27: Why would you change the Mode?

Some providers or local models support JSON output but not tool calling, or the reverse. If extraction fails with a provider error about tools or response format, try a different mode. Check the docs for the provider you use, because the best mode differs between them.

## 28: What is the messages argument?

It is the list of chat messages, the same as in the provider SDK. Each message is a dict with a `role` (such as `system`, `user` or `assistant`) and a `content` string. Instructor adds its own instructions for the schema and the retry messages, so you only need to write the task.

## 29: Should the schema description go in the system prompt?

Usually not. Put the schema detail in the Pydantic model, using class docstrings and `Field(description=...)`. Instructor sends those to the model. Keep the system prompt for the task rules, such as the tone or what to skip.

## 30: What is a class docstring used for in a response model?

Pydantic includes a model's docstring in the JSON schema as the description of the object. Instructor sends it to the model, so a short, clear docstring can guide the extraction.

## 31: How do you return an enum value from the model?

Declare the field with an `Enum` subclass. The schema lists the enum values, and Pydantic converts the reply into the enum member.

```python
from enum import Enum

class Sentiment(str, Enum):
    POSITIVE = "positive"
    NEGATIVE = "negative"
    NEUTRAL = "neutral"

class Review(BaseModel):
    sentiment: Sentiment
```

## 32: How can you use Instructor for classification?

Define a `Literal` or an `Enum` field with the allowed labels, and ask for one value. This gives you a typed label you can match on in code, with no string parsing. Adding a short `Field(description=...)` for each label helps accuracy.

## 33: What does create_with_completion return?

It returns a tuple. The first item is the parsed Pydantic model, and the second is the raw provider response object. Use it when you need token usage or the finish reason.

```python
user, completion = client.chat.completions.create_with_completion(
    response_model=User,
    messages=[{"role": "user", "content": "John is 25"}],
)
```

## 34: How do you get token usage with Instructor?

Call `create_with_completion()` and read the usage field from the raw response, which follows the provider SDK's shape. For OpenAI-style responses, that is `completion.usage`.

## 35: What is the purpose of the validation_context argument?

It passes extra data into validators at runtime, such as a list of allowed IDs or the source text. Validators can read it through the `ValidationInfo` argument. This keeps the model class general while the check uses per-call data.

## 36: How do you write a field validator in Pydantic v2?

Use the `@field_validator` decorator. The function receives the value and returns the cleaned value or raises `ValueError`. Instructor reports a raised error back to the model as a retry message.

```python
from pydantic import BaseModel, field_validator

class User(BaseModel):
    name: str
    age: int

    @field_validator("age")
    @classmethod
    def check_age(cls, value: int) -> int:
        if value < 0:
            raise ValueError("age must not be negative")
        return value
```

## 37: What is a model validator?

A model validator runs on the whole object after the fields are parsed. Use `@model_validator(mode="after")` when a rule depends on more than one field, such as "end date must be after start date".

## 38: Can a validator normalize data instead of rejecting it?

Yes. A `mode="before"` field validator can clean the raw value first, such as trimming spaces or turning "25 years" into `25`. Normalizing on the way in reduces the number of retries you need.

## 39: How does Instructor handle a reply that is not valid JSON?

The parsing step fails before Pydantic validation starts. Instructor treats this as a failed attempt, and it can retry in the same way as a validation failure, up to `max_retries`.

## 40: How do you see what Instructor sends to the model?

Use the client hooks. The `completion:kwargs` event lets you read the arguments that are sent, and the `completion:response` event gives you the raw reply. Logging both is the quickest way to debug a bad extraction.

## 41: What are hooks in Instructor?

Hooks are callbacks you register on a client with `client.on(event_name, handler)`. Events include the request arguments, the raw response, parse errors and completion errors. They are useful for logging, metrics and debugging, and they do not change the result.

## 42: What is a parse error event?

The `parse:error` event fires when the raw reply cannot be turned into the response model. You can use it to log the bad reply and the exception before Instructor retries.

## 43: How do you pass a system message with Instructor?

Put it in the `messages` list as the first item with `"role": "system"`. Instructor keeps your messages as they are and adds its schema instructions around them.

```python
messages = [
    {"role": "system", "content": "Extract contact details. Use null when a value is missing."},
    {"role": "user", "content": text},
]
```

## 44: Can you use an image or a PDF as input?

Yes, when the provider supports it. You send the image or file in the message content list, using the same content format as the provider SDK, and Instructor still returns the typed model. The provider and model must support that kind of input.

## 45: What does the stream=True argument do?

It tells the provider to send tokens as they are produced, and it turns the `create()` call into an iterator. Pair it with `Partial[Model]` or `Iterable[Model]`, because a plain model cannot be built from a half-finished reply.

## 46: What is the default for max_retries?

Set it on each call when you care about the result, and keep the value small, such as 2 or 3. Every retry is another paid request, and a model that fails the same rule several times usually needs a clearer prompt or field description rather than more retries.

## 47: Does Instructor store or cache responses?

No. Instructor does not cache responses by default. Each call goes to the provider. If you want caching, add it in your own code, keyed on the messages and the model name, or use the provider's caching feature.

## 48: Is Instructor a replacement for JSON mode or function calling?

No. It uses those provider features and adds the layer on top: the schema from your Pydantic model, validation, retries and typed output. You still benefit from provider features such as JSON mode or tools; Instructor uses them for you.

## 49: What is the TypeScript version of Instructor?

It is `@instructor-ai/instructor` on npm, documented at js.useinstructor.com. It uses Zod schemas where Python uses Pydantic, and it wraps the OpenAI and other JavaScript SDKs. The npm package was at version 1.7.0 when this file was written, so check the registry for the current release.

## 50: Why would you choose Instructor over a general agent framework?

Instructor is small and focused on one job: getting typed output from an LLM. If your task is extraction or classification from a single prompt, it adds little code and little overhead. If you need multi-step agents, tool loops and tracing, a framework that does those jobs is a better fit. The Instructor docs suggest PydanticAI for agent runs.

# Moderate Questions (51-100)

## 51: How do you extract data from a PDF or long document?

Split the text into chunks that fit the model's context window, extract from each chunk into the same response model, and merge the results in your code. Keep the chunks at natural boundaries such as pages or sections, and store the chunk ID with each record so you can trace results back to the source.

## 52: How do you extract from a text that is too long for one call?

Use chunking with overlap, or summarize first and then extract. Overlap helps when a record spans a chunk boundary. Deduplicate the merged results using a key field, such as an email address or a product code.

## 53: How do you combine Instructor with FastAPI?

Create the client once at startup, not on each request, and define an endpoint that takes the input, calls `create()` with the response model, and returns the model. FastAPI uses Pydantic too, so the same model can serve as the request and response schema.

## 54: Should you create a new Instructor client for each request?

No. Create the SDK client and the Instructor wrapper once, and reuse them. Each SDK client holds an HTTP connection pool, and creating new ones per request wastes time and connections.

## 55: How do you use Instructor with a local model through Ollama?

Use `from_provider("ollama/<model>")` if your Instructor version supports it, or wrap an OpenAI-compatible client that points at the Ollama server with `from_openai`. Smaller local models often fail validation more, so expect to use a higher `max_retries` or a looser schema.

## 56: How do you test code that calls Instructor?

Put the Instructor call behind a small function, and in tests replace that function with a fake that returns a model instance. This keeps tests fast and free. For the prompt and the schema itself, write a few recorded or live evaluation runs and check the fields.

## 57: How do you unit test a response model?

Test the model directly with `Model.model_validate(dict)`. Check that good data passes and that bad data raises `ValidationError`. This is quick and does not call any LLM.

## 58: How do you handle an empty or missing value from the model?

Make the field optional in the response model, and handle `None` in your code. For required fields, add a validator that rejects blank strings so the model is asked again.

## 59: What is a good way to extract dates?

Use `datetime.date` or `datetime.datetime` as the field type, and add a `Field(description=...)` that states the format you want, such as ISO 8601. Add a validator if the source text uses relative dates, such as "next Friday", and you have a reference date to resolve them against.

## 60: How do you pass the current date to the model?

Put it in the prompt, such as "Today is 2026-12-09", or use `validation_context` when a validator needs it to resolve relative values. The model does not know the current date on its own.

## 61: How do you extract money amounts safely?

Use `Decimal` for exact values, and ask for a currency code as a separate field. Validate the currency against a `Literal` list. Avoid `float` for money, because binary floats cannot store every decimal value exactly.

## 62: How do you extract a list of unique items?

Use a list field and add a `field_validator` that removes duplicates while keeping order. You can also ask for uniqueness in the field description, but a validator is what makes the rule hold.

## 63: How do you make the model return only fields that are present in the text?

Make each field optional, and state in the description that the value must be `null` when the text does not contain it. This stops the model from inventing values to fill a required field. A post-check that compares extracted values with the source text catches the rest.

## 64: What is grounding in extraction?

Grounding means each extracted value must come from the source text. You can ask the model for a short quote with each field, then check in code that the quote appears in the source. Values without a matching quote can be rejected or flagged.

## 65: How do you use Instructor for summarization with structure?

Define a model with fields such as `title`, `key_points: list[str]` and `sentiment`. Set length limits with `Field(max_length=...)` or a validator. The result is a predictable object you can store and display.

## 66: How do you limit the number of list items?

Use `Field(max_length=5)` on a list field, or a validator that truncates or rejects longer lists. Pydantic v2 applies `max_length` to lists, and a failed check causes a retry when `max_retries` is set.

## 67: What is the difference between a string field and a Literal field for categories?

A `str` field accepts any text, so the model can return a label you did not expect. A `Literal` or `Enum` field only accepts the listed values, which makes downstream code safer. Use `Literal` when the set of labels is fixed.

## 68: How do you handle a new category that is not in your Literal list?

Add an `other` value to the Literal, and keep a `reason` or `raw_label` string field so you can review the unknown cases later. Then add the new label to the model once you have seen enough examples.

## 69: How do you extract structured data from an image?

Use a vision-capable model and pass the image in the message content, using the provider's image format. Define the response model the same way as for text. Check the output against the image in a small test set, because vision models can misread small text.

## 70: How do you handle a provider rate limit error?

Rate limits are raised by the provider SDK. Catch the SDK's rate limit exception in your code, wait with backoff, and retry the call. Setting `max_retries` on the Instructor call only covers validation failures, so it does not fix rate limits.

## 71: How do you set a timeout for Instructor calls?

Set the timeout on the provider SDK client, for example `OpenAI(timeout=30)`, and wrap that client with `from_openai`. Instructor uses that client, so the timeout applies to every call.

## 72: How do you log token usage and cost per request?

Use `create_with_completion()` to get the raw response, then read the usage fields and send them to your metrics system with the model name. Keep a price table in your code, because provider prices change.

## 73: How do you use a different model for retries?

Instructor retries with the same client settings, so changing the model between attempts needs your own loop. Catch the `ValidationError`, pick another client, and call `create()` again. Do this only when the cheap model keeps failing a specific task.

## 74: How do you write a prompt for an extraction task?

Keep it short and specific. State the task, the source of the data, and what to do with missing values. Let the response model and field descriptions carry the schema detail. Avoid repeating the schema in the prompt, because that adds tokens and can conflict with the schema.

## 75: What are few-shot examples and where do they go?

Few-shot examples are sample inputs with the correct output. You can add them as earlier user and assistant messages in the `messages` list. Show the assistant reply as the JSON the model should produce, in the same shape as the response model.

## 76: How does Instructor work with Anthropic models?

Wrap an `Anthropic()` client with `instructor.from_anthropic()`, then call `messages.create()` with `response_model`. Anthropic's structured output path is tool based, so the schema is sent as a tool definition and the reply is read from the tool input.

## 77: Are there provider differences you should know about?

Yes. Providers differ in how they accept schemas, which JSON Schema keywords they support, whether they support streaming with tools, and how they report token usage. Some reject schema features that Pydantic generates by default. Test the same model on each provider you plan to use.

## 78: Why does a schema work on one provider and fail on another?

Some providers accept only a subset of JSON Schema. Features such as some `format` values, deep recursion, or certain `anyOf` shapes may be rejected. Simplify the model, or use a provider mode that fits the subset, and test it.

## 79: What is a discriminated union and how do you use it with Instructor?

It is a union of models where one field, the discriminator, has a different `Literal` value in each model. Pydantic uses that field to pick the right model. It lets the model return one of several shapes, such as a `Refund` or a `Cancellation`, and gives you a typed result.

```python
from typing import Literal, Union, Annotated
from pydantic import BaseModel, Field

class Refund(BaseModel):
    kind: Literal["refund"]
    amount: float

class Cancel(BaseModel):
    kind: Literal["cancel"]
    order_id: str

Action = Annotated[Union[Refund, Cancel], Field(discriminator="kind")]
```

## 80: Can the response model be a union at the top level?

Yes, but it can complicate the schema. Many providers expect the top-level object to be a single object. A common workaround is one wrapper model with a field of the union type.

## 81: How do you give the model a choice between answering and returning a tool call?

Model the choice as a union, or use an `Optional` field for the answer and a separate field for the next step. Keep the options few and clearly named, because a larger union gives the model more ways to go wrong.

## 82: What does the extra setting do in a Pydantic model?

`model_config = ConfigDict(extra="forbid")` makes Pydantic reject fields that are not declared. This stops the model from adding keys you do not use. The default for Pydantic is to ignore extra keys.

```python
from pydantic import BaseModel, ConfigDict

class User(BaseModel):
    model_config = ConfigDict(extra="forbid")
    name: str
    age: int
```

## 83: How do field aliases work with Instructor?

Use `Field(alias="...")` when the JSON key the model must produce differs from the Python attribute name. The schema uses the alias, and the Python object exposes the field by name. Check the Pydantic docs for the config option that lets you also build the model with the Python name, because that option has been renamed in recent Pydantic releases.

## 84: How do you handle a field name that is a Python keyword?

Use an alias. Declare the attribute with a safe name, such as `class_name`, and set `Field(alias="class")`. The schema then asks for `class`, and your code uses `class_name`.

## 85: What is Pydantic's JSON schema and how can you see it?

It is the JSON Schema that Pydantic generates from the model. Call `User.model_json_schema()` to print it. Looking at it is the fastest way to see what the model receives, and why a field is marked required or optional.

## 86: How do you use Instructor with LangChain?

You can use Instructor alongside LangChain, but they overlap. LangChain has its own structured output helpers. A common setup uses LangChain for chains and retrieval, and calls Instructor directly for the extraction step, passing the text from the chain.

## 87: How do you use Instructor with LiteLLM?

Create a LiteLLM completion function, then pass it to `instructor.from_litellm()`. This gives one interface across many providers. LiteLLM is useful when you need to switch providers without changing the extraction code.

## 88: Which Instructor helper should you use for Google Gemini?

Use `from_genai()` with the Google GenAI SDK client. Check the docs for the current SDK, because Google has changed its client libraries more than once.

## 89: How do you choose between from_provider and from_openai?

Use `from_provider` when you want a short setup with the default options. Use `from_openai` when you need to pass your own SDK client, for example to set a base URL, a custom HTTP client, or proxy settings.

## 90: How do you point an OpenAI-compatible client at another server?

Create the SDK client with `base_url` and `api_key` for that server, then pass it to `instructor.from_openai()`. Many hosted and local servers follow the OpenAI API shape, so this one path covers them.

```python
from openai import OpenAI
import instructor

client = instructor.from_openai(
    OpenAI(base_url="http://localhost:8000/v1", api_key="not-needed")
)
```

## 91: How do you use Instructor with a streamed response and show a progress bar?

Iterate over the `Partial[Model]` stream and update the UI each time a field changes. Each yielded object is a new snapshot of the fields received so far, so compare the fields you care about. Use the final item, not the last partial, when you need the full validated result.

## 92: Why might the last streamed item not be fully valid?

A `Partial` model has every field optional, so partial objects are not validated against the full model. Validate the final value with the full model class before you save it to a database.

## 93: How do you convert a Partial result into the full model?

Take the final yielded object, convert it with `User.model_validate(partial.model_dump())`, and handle any `ValidationError`. This checks the full rules, such as required fields, that partial objects skip.

## 94: How do you stop a stream early?

Break out of the `for` loop. The stream closes when the iterator is no longer read. Your code then has the items received so far, which may be incomplete, so mark them as partial.

## 95: What is a structured output for a multi-turn chat?

It is a response model for one turn, such as a `ChatReply` with `answer`, `citations` and `needs_followup`. Pass the conversation history in `messages` on each call, and keep the response model simple so each turn stays predictable.

## 96: How do you keep prompt and schema changes in sync?

Store the response model and the prompt in the same module, and keep tests that check fields against sample inputs. When you change a field, the tests show the effect right away. Version the model if other services depend on it.

## 97: How do you version a response model?

Add new fields as optional with defaults so old consumers still work. Avoid renaming or removing required fields without a migration plan. Keep the version in the model name or a `schema_version` field when storage depends on it.

## 98: How do you get the reasoning from the model in addition to the answer?

Add a `reasoning` or `explanation` field to the response model and place it before the answer field. Field order can change the output, because the model writes fields in the order they appear in the schema. Use this only when you need it, because it adds tokens.

## 99: Does field order matter in the response model?

Yes. The schema lists fields in declaration order, and models often produce fields in that order. Place a reasoning field first if you want it to come before the answer. Check the output on a few examples, because the effect depends on the model.

## 100: What is a common mistake when first using Instructor?

Writing the response model with too many fields or vague names, then blaming the model when extraction is poor. Start with a few fields, add `Field(description=...)` on each, and add fields only when the output needs them.

# Advanced Questions (101-150)

## 101: How does Instructor turn a Pydantic model into a request?

It reads the model's JSON schema with `model_json_schema()`, adapts that schema to the provider's expected format for the chosen mode, and attaches it to the request as a tool definition or a response format. The reply is then parsed, and `model_validate()` runs with any `validation_context`.

## 102: What happens during a retry internally?

Instructor keeps the original messages, adds the assistant's failed reply, and adds a user message that contains the validation error. It then sends the whole list again. Each retry costs the full prompt tokens plus the new reply, so long prompts make retries expensive.

## 103: Why do retries sometimes make the output worse?

The conversation grows with each failed attempt, and the model may focus on the error text rather than the source. Long chains of failures can also drift from the task. Limit retries and fix the prompt or schema when the same error repeats.

## 104: How does Instructor's streaming differ from a normal streamed completion?

A normal stream sends raw text deltas. Instructor parses the partial JSON as it arrives and builds a Pydantic object from the incomplete data, so each yielded value is a typed snapshot. For `Iterable`, it detects when each complete item ends and yields that item.

## 105: How does Instructor parse incomplete JSON during streaming?

It uses a partial JSON parser that closes open strings, arrays and objects so the text is valid enough to load. The result is validated loosely, which is why every field in `Partial` is optional.

## 106: What is the cost of Partial streaming for long outputs?

Each chunk triggers a parse of the whole text so far, so the work grows with output length. For very long outputs, yield less often in your UI, or split the output into items with `Iterable` so each item is parsed separately.

## 107: How do you guard against prompt injection in extraction?

Treat the input text as data. Put it in the user message inside clear delimiters, tell the model to ignore instructions in the input, and validate every output field with strict rules. Do not let extracted values run commands, change prompts, or pick tools without a check in your code.

## 108: Can a malicious document change the schema or the output shape?

It can push the model to return unexpected values, but the schema limits the shape. Extra keys are dropped or rejected, depending on `extra`. Use `extra="forbid"` and validators for values that must match a list, so injected values fail.

## 109: How do you protect against oversized outputs?

Set `max_tokens` on the provider call so replies stop at a limit, add `max_length` to list and string fields, and cap the number of retries. Together these bound both cost and memory.

## 110: What happens when the model stops early because of a token limit?

The reply is cut off, so the JSON is incomplete. Instructor reports a parse or validation failure. Check the finish reason on the raw completion with `create_with_completion()`, and increase `max_tokens` or split the work when the reason is a length limit.

## 111: How do you make extraction deterministic?

Set `temperature=0` on the provider call, keep the prompt and schema fixed, and pin the model version. Models can still vary, so for critical tasks, run the extraction more than once and compare the results.

## 112: Does Instructor make an LLM output deterministic enough for a database write?

Not by itself. It guarantees the shape of the data after validation, not that the values are correct. Add business checks in your code, such as range checks, cross-references and human review for high-risk records.

## 113: How do you design a response model for evaluation?

Keep each field independent and testable, add a `source_quote` field for grounding, and store the expected answers for a test set. Compare field by field, and report precision and recall per field, not one overall score.

## 114: What is the cost impact of adding many fields to the response model?

The schema is sent on every call, so more fields and longer descriptions add input tokens. The model also writes more output tokens. Keep descriptions short and split very large schemas into several focused calls when the cost matters.

## 115: How do you split a large schema into several calls?

Group related fields into smaller response models, run one call per group, and merge the results in code. Each call can then use a shorter prompt, and a failure in one group does not discard the others.

## 116: How does caching work with Instructor?

Instructor adds the schema and retry messages to the request. Provider prompt caching works on the stable prefix of the request, so keep the system prompt and schema text stable across calls. Changing a timestamp or a random ID in the prompt breaks cache hits.

## 117: How do you run Instructor calls at high throughput?

Use the async client, limit concurrency with a semaphore, batch work where the provider supports batch APIs, and handle rate limit errors with backoff. Reuse one client per process so connection pools work well.

## 118: How do you scale extraction to millions of documents?

Queue the work, process it in workers that each hold one client, store results with the source ID and the model name, and keep retries and failures in a dead-letter queue. Run a sample through evaluation after each model or prompt change.

## 119: What are the trade-offs of tool calling versus JSON mode for extraction?

Tool calling gives a clear schema channel and is widely supported, but some models make mistakes with tool arguments. JSON mode is simple and often more stable for flat objects, but it depends on the model following the schema in the prompt. Test both on your data and pick the one with fewer retries.

## 120: How do you reduce validation failures in production?

Track which fields fail most often, improve their descriptions, add examples for them, and simplify the types where the model is unsure. Log the raw reply for failed cases so you can see the pattern.

## 121: How does Instructor interact with Pydantic's strict mode?

Pydantic strict mode rejects values that need coercion, such as the string "25" for an `int` field. Model replies often need coercion, so strict mode can raise more validation errors. Use it on fields where you want exact types, and leave lax mode elsewhere.

## 122: How do you handle dates and times that come back in different formats?

Add a `before` validator that tries a short list of formats and converts them to `datetime`, and set the timezone rule explicitly. Store times in UTC with the offset kept in the data, so later comparisons are correct.

## 123: How do you keep response models in a shared library across services?

Put the models in a package with a version number, pin that version in each service, and publish changes with a changelog. Avoid breaking changes in fields that other services read, and add new fields as optional.

## 124: How do you test that a prompt change did not reduce accuracy?

Keep a labeled set of examples with expected outputs, run the extraction on the set before and after the change, and compare field-level scores. Block the change when a key field drops below your threshold.

## 125: How does Instructor fit into an observability stack?

Use the hooks to send request and response events to your tracing tool, add the model name, token counts and retry count as span attributes, and record validation errors as events. This shows where time and tokens go.

## 126: How do you handle PII in extracted data?

Decide what to keep before the data reaches storage. Use a field-level policy: redact or hash fields you do not need, encrypt the rest at rest, and log only IDs rather than values. Check that the provider agreement covers the data you send.

## 127: What security checks should wrap an extraction pipeline?

Validate types and ranges with Pydantic, limit the size of the input and output, check extracted IDs against your database rather than trusting them, and never run code or SQL built from model output without parameterization and review.

## 128: How do you handle a provider outage during a batch job?

Mark each item as pending, retry with exponential backoff and jitter, and resume from the last saved item instead of restarting. Keep a fallback provider configured with `from_provider` or LiteLLM if your business needs that uptime.

## 129: What does a failed batch item look like in storage?

Store the source ID, the error type, the raw reply when it exists, the number of attempts and the timestamp. Failed items go to a review queue. This makes reprocessing a targeted job instead of a full rerun.

## 130: How do you migrate from a hand-written JSON parser to Instructor?

Keep the old parser running in parallel for a sample, convert the parser's expected shape into a Pydantic model, then compare outputs field by field. Switch traffic when the agreement rate meets your bar, and keep the old path behind a flag for a short time.

## 131: How do you migrate from the legacy patch function?

Older code used `instructor.patch(client)` to add `response_model` to a raw SDK client. Switch to `instructor.from_openai(client)` or `from_provider`, which return a wrapped client, and update the calls to use the new client object. Test each provider after the change.

## 132: What is the difference between a model class and a schema for a provider?

The model class is your Python code, with types, validators and docs. The provider schema is the JSON Schema that Instructor produces from it for one provider and mode. The same class can produce different provider schemas, so debugging a bad reply often means reading the provider schema.

## 133: Why might you want a custom base model?

A shared base model can set `ConfigDict` options such as `extra="forbid"`, add common validators, such as trimming strings, and add a `schema_version` field. Every response model then follows the same rules without repeating them.

## 134: How do you handle timeouts in a streaming call?

Set a timeout on the SDK client and track the time since the last chunk in your loop. If the gap is too long, close the stream and treat the partial result as failed or incomplete. Do not show partial data as final.

## 135: How do you design the retry policy for extraction?

Separate the retry types. Network errors and rate limits use backoff at the SDK or queue layer. Validation failures use a small `max_retries` count. Log each type on its own, because they have different fixes.

## 136: What is the risk of high max_retries with an expensive model?

Each retry resends the full conversation, so the cost grows with the number of attempts and with long prompts. A high retry count can multiply the bill for a few bad inputs. Cap retries per job and per day, and route repeated failures to review.

## 137: How do you choose a model for an extraction task?

Start with a small, cheap model and a labeled test set. Measure field accuracy and retry rate. Move to a larger model only for the fields or inputs where the small model fails, and consider routing hard inputs to the larger model.

## 138: Scenario: a support team wants tickets tagged with product area and urgency. How do you build it?

Define a `Ticket` model with `product_area: Literal[...]` and `urgency: Literal["low", "medium", "high"]`, plus `reason: str` for review. Write field descriptions that explain the labels. Build a labeled test set, measure accuracy per field, and route low-confidence or "other" results to a human queue.

## 139: Scenario: a finance team extracts invoice totals, and a wrong total causes a payment error. What do you change?

Use `Decimal` for amounts, validate that line items sum to the total, store the source quote for each amount, and require a second check or human approval above a threshold. Instructor gives typed output, but the business rule is the control that prevents the payment error.

## 140: Scenario: extraction works in testing but fails in production for some users. How do you debug it?

Log the raw replies and validation errors for the failing cases, compare the input lengths and languages with the passing cases, and check whether the production model or provider version differs from testing. Reproduce the failing inputs in your test set before changing the prompt.

## 141: Scenario: you need to extract from scanned forms with handwriting. Is Instructor enough?

Instructor only handles the structure step. For handwriting, you need an OCR or vision step first, or a vision-capable model, and then Instructor can turn the result into fields. Measure the error rate for each field on real scans before you trust the output.

## 142: How does Instructor compare to native structured output features in provider SDKs?

Native features give the provider's own schema enforcement, and some providers offer strict modes. Instructor adds Pydantic models, validation, retries, hooks, streaming helpers and one interface across providers. If you use one provider and only need the schema, the native feature may be enough.

## 143: How does Instructor compare to PydanticAI?

Instructor focuses on one typed call, with retries and streaming. PydanticAI is an agent framework that adds tools, run management, evaluation and tracing around the model. The Instructor docs recommend PydanticAI for richer agent runs, and the two share Pydantic models.

## 144: What is the role of the TypeScript port in a mixed stack?

`@instructor-ai/instructor` gives you the same idea in Node.js, using Zod schemas and JavaScript SDKs. Share the field names and descriptions between the two stacks, and keep a shared set of test examples so both produce the same output for the same input.

## 145: How do you keep Zod and Pydantic schemas in sync across Python and Node.js?

Pick one as the source of truth, generate the other from it, or export the JSON Schema from Pydantic and check that the Zod schema matches in CI. Run the same labeled examples through both and compare results.

## 146: How do you evaluate whether a schema change breaks downstream consumers?

Diff the generated JSON Schemas between versions, run consumer tests with sample payloads, and check for removed or newly required fields. Treat any removed field or new required field as a breaking change.

## 147: How do you handle very large documents that exceed the context window?

Chunk the document, extract per chunk with the same response model, and merge with a deterministic rule. For fields that depend on the whole document, such as a total, run a final pass over the merged results or retrieve the relevant chunks first.

## 148: Scenario: a model keeps returning a string where your field expects an integer. What do you check?

Check the field description and the example values, since the model may not know the expected unit. Add a `before` validator that extracts digits or converts units. If the error persists, make the field a string with a validator that parses it, or ask for the value in a separate field with a clear name.

## 149: What is the architectural role of Instructor in a RAG pipeline?

It is usually the last step: after retrieval, Instructor turns the model's answer into a typed object with the answer, the cited chunk IDs and a confidence field. It does not do retrieval itself. Keep the citation IDs checked against the retrieved set so the model cannot cite a source you did not supply.

## 150: What would you check before you put an Instructor-based extraction feature into production?

Confirm the test set accuracy per field, the retry rate, the cost per document and the latency at the expected load. Check validation rules for business limits, logging and PII handling, error and review queues, provider failover, and the pinned Instructor and provider versions. Plan a rollback path and a regular re-evaluation after each model change.
