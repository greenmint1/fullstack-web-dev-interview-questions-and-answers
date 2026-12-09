# Haystack Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers for Haystack: 50 easy, 50 moderate and 50 advanced. The answers target Haystack 2.x (the `haystack-ai` Python package), which uses components, pipelines and typed sockets. Haystack 1.x (the `farm-haystack` package, with nodes and pipelines built on them) is marked as legacy where it comes up. Code examples are in Python.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Haystack?](#1-what-is-haystack)
- [2: How does Haystack 2.x differ from Haystack 1.x?](#2-how-does-haystack-2x-differ-from-haystack-1x)
- [3: What is a component in Haystack 2.x?](#3-what-is-a-component-in-haystack-2x)
- [4: How do you define a custom component?](#4-how-do-you-define-a-custom-component)
- [5: What is a Pipeline?](#5-what-is-a-pipeline)
- [6: How do you connect components in a Pipeline?](#6-how-do-you-connect-components-in-a-pipeline)
- [7: What is a Document?](#7-what-is-a-document)
- [8: What does a DocumentStore do?](#8-what-does-a-documentstore-do)
- [9: When would you use the InMemoryDocumentStore?](#9-when-would-you-use-the-inmemorydocumentstore)
- [10: What is a retriever?](#10-what-is-a-retriever)
- [11: What is the difference between BM25 and embedding retrieval?](#11-what-is-the-difference-between-bm25-and-embedding-retrieval)
- [12: What is an embedder?](#12-what-is-an-embedder)
- [13: What is the difference between a Generator and a ChatGenerator?](#13-what-is-the-difference-between-a-generator-and-a-chatgenerator)
- [14: What is a ChatMessage?](#14-what-is-a-chatmessage)
- [15: What is a PromptBuilder?](#15-what-is-a-promptbuilder)
- [16: How do you run a Pipeline?](#16-how-do-you-run-a-pipeline)
- [17: What does warm_up do?](#17-what-does-warm_up-do)
- [18: What is a DocumentSplitter and why is it used?](#18-what-is-a-documentsplitter-and-why-is-it-used)
- [19: What is a DocumentWriter and what is a DuplicatePolicy?](#19-what-is-a-documentwriter-and-what-is-a-duplicatepolicy)
- [20: How do you turn files into Documents?](#20-how-do-you-turn-files-into-documents)
- [21: How do you install Haystack 2.x?](#21-how-do-you-install-haystack-2x)
- [22: How should API keys be passed to components?](#22-how-should-api-keys-be-passed-to-components)
- [23: What is RAG and how does Haystack support it?](#23-what-is-rag-and-how-does-haystack-support-it)
- [24: What does DocumentCleaner do?](#24-what-does-documentcleaner-do)
- [25: What does Pipeline.run return?](#25-what-does-pipelinerun-return)
- [26: What is Document metadata used for?](#26-what-is-document-metadata-used-for)
- [27: How do you filter documents by metadata?](#27-how-do-you-filter-documents-by-metadata)
- [28: What is a Document score?](#28-what-is-a-document-score)
- [29: What is DocumentJoiner?](#29-what-is-documentjoiner)
- [30: What is a ranker in Haystack?](#30-what-is-a-ranker-in-haystack)
- [31: What is a ConditionalRouter?](#31-what-is-a-conditionalrouter)
- [32: What is an Agent in Haystack 2.x?](#32-what-is-an-agent-in-haystack-2x)
- [33: What is a Tool?](#33-what-is-a-tool)
- [34: What is ChatPromptBuilder?](#34-what-is-chatpromptbuilder)
- [35: How do you see the structure of a Pipeline?](#35-how-do-you-see-the-structure-of-a-pipeline)
- [36: How do you save and load a Pipeline?](#36-how-do-you-save-and-load-a-pipeline)
- [37: What is the difference between a component name and a component class?](#37-what-is-the-difference-between-a-component-name-and-a-component-class)
- [38: What is an input socket and an output socket?](#38-what-is-an-input-socket-and-an-output-socket)
- [39: What are optional inputs in a component?](#39-what-are-optional-inputs-in-a-component)
- [40: What does TextFileToDocument do?](#40-what-does-textfiletodocument-do)
- [41: How do you embed documents with a local model?](#41-how-do-you-embed-documents-with-a-local-model)
- [42: How do you use OpenAI embeddings?](#42-how-do-you-use-openai-embeddings)
- [43: What is a streaming callback?](#43-what-is-a-streaming-callback)
- [44: How do you count or delete documents in a store?](#44-how-do-you-count-or-delete-documents-in-a-store)
- [45: What is the role of a system prompt?](#45-what-is-the-role-of-a-system-prompt)
- [46: How do you get the answer text from a chat generator?](#46-how-do-you-get-the-answer-text-from-a-chat-generator)
- [47: What does the AnswerBuilder do?](#47-what-does-the-answerbuilder-do)
- [48: Can a pipeline run components in parallel?](#48-can-a-pipeline-run-components-in-parallel)
- [49: Why add post-processing components after retrieval?](#49-why-add-post-processing-components-after-retrieval)
- [50: What is the main difference between a pipeline and an agent?](#50-what-is-the-main-difference-between-a-pipeline-and-an-agent)

### Moderate Questions (51-100)

- [51: How do you build a basic RAG pipeline with BM25 retrieval?](#51-how-do-you-build-a-basic-rag-pipeline-with-bm25-retrieval)
- [52: How do you build an indexing pipeline?](#52-how-do-you-build-an-indexing-pipeline)
- [53: How do you do embedding retrieval at query time?](#53-how-do-you-do-embedding-retrieval-at-query-time)
- [54: How do you build hybrid retrieval in Haystack?](#54-how-do-you-build-hybrid-retrieval-in-haystack)
- [55: What join modes does DocumentJoiner support?](#55-what-join-modes-does-documentjoiner-support)
- [56: How do you add a reranker after retrieval?](#56-how-do-you-add-a-reranker-after-retrieval)
- [57: What do LostInTheMiddleRanker and MetaFieldRanker do?](#57-what-do-lostinthemiddleranker-and-metafieldranker-do)
- [58: How do you write metadata filters?](#58-how-do-you-write-metadata-filters)
- [59: How do you use a vector database like Qdrant or pgvector?](#59-how-do-you-use-a-vector-database-like-qdrant-or-pgvector)
- [60: Where do integrations live and how are they named?](#60-where-do-integrations-live-and-how-are-they-named)
- [61: How do you use a non-OpenAI model, such as Anthropic or Ollama?](#61-how-do-you-use-a-non-openai-model-such-as-anthropic-or-ollama)
- [62: How do you use Hugging Face models?](#62-how-do-you-use-hugging-face-models)
- [63: How do you create a custom component with several outputs?](#63-how-do-you-create-a-custom-component-with-several-outputs)
- [64: How do you make a custom component serializable?](#64-how-do-you-make-a-custom-component-serializable)
- [65: What is the Secret class and why use it?](#65-what-is-the-secret-class-and-why-use-it)
- [66: How do you route queries with ConditionalRouter?](#66-how-do-you-route-queries-with-conditionalrouter)
- [67: What other routers come with Haystack?](#67-what-other-routers-come-with-haystack)
- [68: How do you index many file types in one pipeline?](#68-how-do-you-index-many-file-types-in-one-pipeline)
- [69: What is BranchJoiner used for?](#69-what-is-branchjoiner-used-for)
- [70: How do you build a loop that retries until the output is valid?](#70-how-do-you-build-a-loop-that-retries-until-the-output-is-valid)
- [71: How do you get structured output from a chat generator?](#71-how-do-you-get-structured-output-from-a-chat-generator)
- [72: How do you stream tokens from a pipeline?](#72-how-do-you-stream-tokens-from-a-pipeline)
- [73: How do you create a tool from a Python function?](#73-how-do-you-create-a-tool-from-a-python-function)
- [74: What is ComponentTool?](#74-what-is-componenttool)
- [75: How do you run tools without an Agent?](#75-how-do-you-run-tools-without-an-agent)
- [76: How do you build an Agent with tools?](#76-how-do-you-build-an-agent-with-tools)
- [77: What are exit_conditions on an Agent?](#77-what-are-exit_conditions-on-an-agent)
- [78: How does Agent state work?](#78-how-does-agent-state-work)
- [79: What is a Toolset?](#79-what-is-a-toolset)
- [80: How do you connect a Haystack agent to an MCP server?](#80-how-do-you-connect-a-haystack-agent-to-an-mcp-server)
- [81: How do you keep chat history in a Haystack app?](#81-how-do-you-keep-chat-history-in-a-haystack-app)
- [82: How do you pass the same input to several components?](#82-how-do-you-pass-the-same-input-to-several-components)
- [83: How do you get outputs from components in the middle of a pipeline?](#83-how-do-you-get-outputs-from-components-in-the-middle-of-a-pipeline)
- [84: What is AsyncPipeline?](#84-what-is-asyncpipeline)
- [85: How do you add async support to a custom component?](#85-how-do-you-add-async-support-to-a-custom-component)
- [86: What is a SuperComponent?](#86-what-is-a-supercomponent)
- [87: How do you serialize a pipeline to YAML and load it back?](#87-how-do-you-serialize-a-pipeline-to-yaml-and-load-it-back)
- [88: How do you debug a pipeline that gives bad answers?](#88-how-do-you-debug-a-pipeline-that-gives-bad-answers)
- [89: How do you enable tracing in Haystack?](#89-how-do-you-enable-tracing-in-haystack)
- [90: What evaluators does Haystack provide?](#90-what-evaluators-does-haystack-provide)
- [91: How do you run an evaluation over a test set?](#91-how-do-you-run-an-evaluation-over-a-test-set)
- [92: What is Hayhooks?](#92-what-is-hayhooks)
- [93: How do you deploy a pipeline as an API without Hayhooks?](#93-how-do-you-deploy-a-pipeline-as-an-api-without-hayhooks)
- [94: How do you control how documents are split?](#94-how-do-you-control-how-documents-are-split)
- [95: How do you avoid storing duplicate documents?](#95-how-do-you-avoid-storing-duplicate-documents)
- [96: How do you update documents when the source changes?](#96-how-do-you-update-documents-when-the-source-changes)
- [97: How do you add metadata during indexing?](#97-how-do-you-add-metadata-during-indexing)
- [98: How do you cache results to skip re-indexing?](#98-how-do-you-cache-results-to-skip-re-indexing)
- [99: How do you choose between Pipeline and Agent for a feature?](#99-how-do-you-choose-between-pipeline-and-agent-for-a-feature)
- [100: How do you test a custom component?](#100-how-do-you-test-a-custom-component)

### Advanced Questions (101-150)

- [101: How does the Pipeline decide which component runs next?](#101-how-does-the-pipeline-decide-which-component-runs-next)
- [102: What is the difference between greedy and lazy variadic inputs?](#102-what-is-the-difference-between-greedy-and-lazy-variadic-inputs)
- [103: Why do loops need max_runs_per_component?](#103-why-do-loops-need-max_runs_per_component)
- [104: How are type checks done when you connect components?](#104-how-are-type-checks-done-when-you-connect-components)
- [105: How do you design a multi-tenant RAG system with Haystack?](#105-how-do-you-design-a-multi-tenant-rag-system-with-haystack)
- [106: How do you protect a Haystack agent against prompt injection from retrieved documents?](#106-how-do-you-protect-a-haystack-agent-against-prompt-injection-from-retrieved-documents)
- [107: How do you keep secrets safe when pipelines are stored as YAML?](#107-how-do-you-keep-secrets-safe-when-pipelines-are-stored-as-yaml)
- [108: How do you scale indexing to millions of documents?](#108-how-do-you-scale-indexing-to-millions-of-documents)
- [109: How do you reduce query latency in a RAG pipeline?](#109-how-do-you-reduce-query-latency-in-a-rag-pipeline)
- [110: How does Haystack handle concurrency in a web server?](#110-how-does-haystack-handle-concurrency-in-a-web-server)
- [111: How do you write a component that keeps a heavy model loaded?](#111-how-do-you-write-a-component-that-keeps-a-heavy-model-loaded)
- [112: How do you set input types at runtime in a custom component?](#112-how-do-you-set-input-types-at-runtime-in-a-custom-component)
- [113: What are pipeline breakpoints and snapshots?](#113-what-are-pipeline-breakpoints-and-snapshots)
- [114: How do you evaluate retrieval and generation separately, and why?](#114-how-do-you-evaluate-retrieval-and-generation-separately-and-why)
- [115: What are the risks of LLM-based evaluators?](#115-what-are-the-risks-of-llm-based-evaluators)
- [116: How do you build a custom LLM evaluator?](#116-how-do-you-build-a-custom-llm-evaluator)
- [117: How do you migrate a Haystack 1.x project to 2.x?](#117-how-do-you-migrate-a-haystack-1x-project-to-2x)
- [118: How do you implement query rewriting or HyDE?](#118-how-do-you-implement-query-rewriting-or-hyde)
- [119: How do you combine conversational memory with retrieval?](#119-how-do-you-combine-conversational-memory-with-retrieval)
- [120: How do you handle very long documents that don't fit the context window?](#120-how-do-you-handle-very-long-documents-that-dont-fit-the-context-window)
- [121: How do you build parent-child (auto-merging) retrieval?](#121-how-do-you-build-parent-child-auto-merging-retrieval)
- [122: How do you build a pipeline that answers only when it has enough evidence?](#122-how-do-you-build-a-pipeline-that-answers-only-when-it-has-enough-evidence)
- [123: How do you make agents reliable in production?](#123-how-do-you-make-agents-reliable-in-production)
- [124: How do you add human-in-the-loop to a Haystack agent?](#124-how-do-you-add-human-in-the-loop-to-a-haystack-agent)
- [125: How do you run several agents together?](#125-how-do-you-run-several-agents-together)
- [126: How do you choose a document store for production?](#126-how-do-you-choose-a-document-store-for-production)
- [127: Why does the embedding model choice matter so much?](#127-why-does-the-embedding-model-choice-matter-so-much)
- [128: How do you use instruction-tuned embedding models correctly?](#128-how-do-you-use-instruction-tuned-embedding-models-correctly)
- [129: How do you embed metadata along with content?](#129-how-do-you-embed-metadata-along-with-content)
- [130: How do you secure a Hayhooks or custom API deployment?](#130-how-do-you-secure-a-hayhooks-or-custom-api-deployment)
- [131: How do you handle provider errors and timeouts?](#131-how-do-you-handle-provider-errors-and-timeouts)
- [132: How would you add caching for LLM answers?](#132-how-would-you-add-caching-for-llm-answers)
- [133: How do you version pipelines safely?](#133-how-do-you-version-pipelines-safely)
- [134: How do you deal with tables and images in PDFs?](#134-how-do-you-deal-with-tables-and-images-in-pdfs)
- [135: How does Haystack support multimodal inputs?](#135-how-does-haystack-support-multimodal-inputs)
- [136: How do you trace a single request end to end?](#136-how-do-you-trace-a-single-request-end-to-end)
- [137: What logging options does Haystack have?](#137-what-logging-options-does-haystack-have)
- [138: How do you keep costs down in a Haystack app?](#138-how-do-you-keep-costs-down-in-a-haystack-app)
- [139: How do you read token usage from a reply?](#139-how-do-you-read-token-usage-from-a-reply)
- [140: When would you write your own document store?](#140-when-would-you-write-your-own-document-store)
- [141: How do you run Haystack fully offline?](#141-how-do-you-run-haystack-fully-offline)
- [142: How do you use vLLM or another OpenAI-compatible server with Haystack?](#142-how-do-you-use-vllm-or-another-openai-compatible-server-with-haystack)
- [143: What are common causes of poor RAG quality and how do you fix them?](#143-what-are-common-causes-of-poor-rag-quality-and-how-do-you-fix-them)
- [144: How do you build a pipeline that cites sources?](#144-how-do-you-build-a-pipeline-that-cites-sources)
- [145: How do you handle different languages in one index?](#145-how-do-you-handle-different-languages-in-one-index)
- [146: How would you design a support chatbot on Haystack?](#146-how-would-you-design-a-support-chatbot-on-haystack)
- [147: How do you test pipelines without calling real models?](#147-how-do-you-test-pipelines-without-calling-real-models)
- [148: How do Haystack and LangChain differ in design?](#148-how-do-haystack-and-langchain-differ-in-design)
- [149: What does the deepset AI Platform add on top of open-source Haystack?](#149-what-does-the-deepset-ai-platform-add-on-top-of-open-source-haystack)
- [150: Walk through how you would take a Haystack prototype to production.](#150-walk-through-how-you-would-take-a-haystack-prototype-to-production)

---

# Easy Questions (1-50)

## 1: What is Haystack?

Haystack is an open source Python framework from deepset for building LLM applications such as search, retrieval augmented generation (RAG), question answering and agents. You build an application by wiring together components (models, retrievers, document stores, converters, routers) into a pipeline or an agent. The core package is `haystack-ai`, and the import name is `haystack`.

## 2: How does Haystack 2.x differ from Haystack 1.x?

Haystack 2.x was a rewrite. It uses small components with typed input and output sockets, a `Pipeline` that checks socket types when you connect components, and a `Document` and `ChatMessage` model shared across the framework. Haystack 1.x (the `farm-haystack` package, now legacy) used nodes, `PromptNode`, `PromptTemplate` and pipelines that mostly passed a single dict between nodes. Imports changed too, so 1.x code does not run on 2.x without a rewrite.

## 3: What is a component in Haystack 2.x?

A component is a Python class that does one job, such as embedding text, retrieving documents or calling a model. It is marked with the `@component` decorator, declares its outputs with `@component.output_types`, and implements a `run` method. Pipelines only call components through `run`, so the same component can be reused in many pipelines.

## 4: How do you define a custom component?

Decorate a class with `@component`, declare the outputs with `@component.output_types`, and write a `run` method with typed inputs. Haystack builds the input sockets from the `run` signature.

```python
from haystack import component


@component
class Uppercaser:
    @component.output_types(text=str)
    def run(self, text: str):
        return {"text": text.upper()}
```

## 5: What is a Pipeline?

A `Pipeline` is a directed graph of components. You add components with `add_component`, connect their sockets with `connect`, and then call `run` with a dict of inputs for the components that need outside data. Haystack runs each component once its inputs are ready. Pipelines can also contain loops and branches.

## 6: How do you connect components in a Pipeline?

Use `connect` with `"component.output"` and `"component.input"` strings. If a component has only one output or one input of the matching type, you can pass just the component name and Haystack will match the sockets for you.

```python
from haystack import Pipeline

pipe = Pipeline()
pipe.add_component("upper", Uppercaser())
pipe.add_component("upper2", Uppercaser())
pipe.connect("upper.text", "upper2.text")
```

## 7: What is a Document?

A `Document` is the data class Haystack uses for a piece of content that gets indexed and retrieved. It has `content` (usually text), `meta` (a dict of metadata such as source, date or author), an `id`, and optional embedding and score fields. Retrievers return lists of `Document` objects.

## 8: What does a DocumentStore do?

A DocumentStore holds Documents and provides the operations that retrievers and writers need, such as `write_documents`, `filter_documents`, `count_documents` and `delete_documents`. Retrievers call the store to find matching Documents. The store is an interface, so you can switch from an in-memory store to a vector database without changing the rest of the pipeline.

## 9: When would you use the InMemoryDocumentStore?

`InMemoryDocumentStore` keeps everything in Python memory and is useful for prototypes, unit tests and small demos. It is not persistent, so a restart clears it, and it does not scale to large collections. For production you would use an integration such as Qdrant, pgvector or Elasticsearch.

```python
from haystack import Document
from haystack.document_stores.in_memory import InMemoryDocumentStore

store = InMemoryDocumentStore()
store.write_documents([Document(content="Haystack builds LLM apps.")])
print(store.count_documents())
```

## 10: What is a retriever?

A retriever takes a query and returns the most relevant Documents from a DocumentStore. In Haystack 2.x the in-memory retrievers are `InMemoryBM25Retriever` (keyword scoring) and `InMemoryEmbeddingRetriever` (vector similarity). Integrations provide retrievers for other stores, and they all share the same input and output shape, so you can swap them.

## 11: What is the difference between BM25 and embedding retrieval?

BM25 scores documents by how many query terms they contain, weighted by term rarity and document length. It is fast, needs no model, and works well when exact words matter, such as product codes. Embedding retrieval turns the query and the documents into vectors and ranks by similarity, so it finds passages that mean the same thing even with different words. Many systems combine both.

## 12: What is an embedder?

An embedder is a component that turns text into a vector of numbers. Text embedders (such as `OpenAITextEmbedder`) embed a single query. Document embedders (such as `OpenAIDocumentEmbedder`) embed a list of Documents and write the vectors into each Document's `embedding` field. Queries and documents must use the same embedding model, or the similarity scores are meaningless.

## 13: What is the difference between a Generator and a ChatGenerator?

A generator takes a plain prompt string and returns text replies. A ChatGenerator takes a list of `ChatMessage` objects with roles (system, user, assistant, tool) and returns chat replies. Chat models are the common choice now, so most code uses `OpenAIChatGenerator` or another chat generator from `haystack.components.generators.chat`.

## 14: What is a ChatMessage?

`ChatMessage` is the Haystack data class for one message in a chat conversation. It has a role and content, and you create it with class methods such as `ChatMessage.from_system`, `ChatMessage.from_user` and `ChatMessage.from_assistant`. Tool calls and tool results are also represented as messages.

## 15: What is a PromptBuilder?

`PromptBuilder` is a component that renders a Jinja2 template with the values it receives as inputs and outputs a prompt string. Each variable in the template becomes an input socket. It is the usual way to put retrieved documents and the user question into a prompt for a Generator.

```python
from haystack.components.builders import PromptBuilder

template = """Answer using only the context.
{% for doc in documents %}{{ doc.content }}
{% endfor %}
Question: {{ question }}"""

builder = PromptBuilder(template=template)
```

## 16: How do you run a Pipeline?

Call `pipe.run` with a dict. The outer keys are component names, and each inner dict gives values for that component's inputs. Inputs that are already connected inside the pipeline do not need to be passed. The return value is a dict keyed by component name, with each component's outputs.

```python
result = pipe.run({"upper": {"text": "hello"}})
print(result["upper2"]["text"])  # HELLO
```

## 17: What does warm_up do?

`warm_up` loads heavy resources such as local embedding or ranker models. Components that need it define a `warm_up` method, and `Pipeline.warm_up()` calls it on every component that has one. `run` also calls it lazily on the first use, so calling `warm_up` yourself mainly keeps the first request from being slow.

## 18: What is a DocumentSplitter and why is it used?

`DocumentSplitter` breaks long Documents into smaller chunks. Retrieval works better on chunks that are about one topic, and embedding models have input limits. You choose the unit with `split_by` (for example `"word"`, `"sentence"` or `"passage"`), the chunk size with `split_length`, and the overlap with `split_overlap`. Each chunk keeps metadata from the source and records where it came from.

```python
from haystack.components.preprocessors import DocumentSplitter

splitter = DocumentSplitter(split_by="word", split_length=200, split_overlap=20)
```

## 19: What is a DocumentWriter and what is a DuplicatePolicy?

`DocumentWriter` is a component that writes Documents to a DocumentStore. Its `policy` argument is a `DuplicatePolicy` that decides what happens when a Document with the same ID already exists. The common values are `NONE`, `SKIP`, `OVERWRITE` and `FAIL`. Using `OVERWRITE` or `SKIP` makes re-indexing safe to run more than once.

## 20: How do you turn files into Documents?

Haystack has converter components in `haystack.components.converters`. Examples are `TextFileToDocument`, `MarkdownToDocument`, `HTMLToDocument` and `PyPDFToDocument`. Each one takes a list of file paths or `ByteStream` objects and outputs Documents, so you can put a converter, a cleaner, a splitter and a writer into one indexing pipeline.

## 21: How do you install Haystack 2.x?

Install the `haystack-ai` package with pip. Integrations such as Qdrant or an OpenAI-compatible model are separate packages, for example `haystack-ai` plus `qdrant-haystack` or the integration package for your store. Use a virtual environment and pin the version in your project, because the framework and integrations ship on their own schedules.

```bash
pip install haystack-ai
```

## 22: How should API keys be passed to components?

Components that call hosted services take a `Secret` for their API key. `Secret.from_env_var("OPENAI_API_KEY")` reads the key from the environment when the component runs, so the key does not end up in code or in a serialized pipeline. Passing a plain string also works in some components, but `Secret` is the safer default.

```python
from haystack.utils import Secret
from haystack.components.generators.chat import OpenAIChatGenerator

generator = OpenAIChatGenerator(api_key=Secret.from_env_var("OPENAI_API_KEY"))
```

## 23: What is RAG and how does Haystack support it?

Retrieval augmented generation (RAG) means finding relevant documents for a question and passing them to a language model so it answers from that content. In Haystack this is a pipeline: a retriever (often with an embedder in front of it) feeds a PromptBuilder, which feeds a ChatGenerator. Indexing is a separate pipeline that converts, splits, embeds and writes the documents.

## 24: What does DocumentCleaner do?

`DocumentCleaner` tidies the text of Documents before indexing. It can remove extra whitespace, empty lines, repeated header and footer lines, and other noise, depending on its options. Cleaning before splitting keeps chunks readable and makes retrieval scores less noisy.

## 25: What does Pipeline.run return?

It returns a dict with one entry per component that has outputs that are not connected to anything else in the pipeline. Each entry is a dict from output name to value. Connected outputs are passed between components inside the run and do not appear in the final result.

## 26: What is Document metadata used for?

Metadata is a dict stored in `Document.meta`, for example `{"source": "faq.md", "year": 2025, "lang": "en"}`. Retrievers can filter on it, the prompt can show it, and it lets you trace an answer back to its source. Good metadata is one of the cheapest ways to improve RAG results.

## 27: How do you filter documents by metadata?

Pass a `filters` argument to a retriever or to `filter_documents`. A simple filter is a dict with `field`, `operator` and `value`, where the field is written as `meta.<name>`. Combine several conditions with an `AND` or `OR` operator and a list of `conditions`.

```python
filters = {
    "operator": "AND",
    "conditions": [
        {"field": "meta.lang", "operator": "==", "value": "en"},
        {"field": "meta.year", "operator": ">=", "value": 2024},
    ],
}
docs = store.filter_documents(filters=filters)
```

## 28: What is a Document score?

A retriever sets `Document.score` to a number that says how relevant the Document is to the query. Scores from different retrievers are not on the same scale. BM25 scores and cosine similarities cannot be compared directly, so mixing them needs a join or rank-based method.

## 29: What is DocumentJoiner?

`DocumentJoiner` merges lists of Documents from several retrievers into one list. It supports join modes such as `concatenate`, `merge` and `reciprocal_rank_fusion`. It is the usual way to combine a keyword retriever with a vector retriever in hybrid search.

## 30: What is a ranker in Haystack?

A ranker reorders a list of Documents by how well each one matches the query, usually with a cross-encoder model. `TransformersSimilarityRanker` is one example, and it takes `query` and `documents` inputs and returns the top `top_k` Documents. Rankers are slower than first-stage retrieval, so they run on a short candidate list.

## 31: What is a ConditionalRouter?

`ConditionalRouter` sends its input to one of several outputs, based on Jinja2 conditions that you write. It is used to branch a pipeline, for example to send a question to a web search when the retrieved documents are empty, or to ask the generator again when a check fails.

## 32: What is an Agent in Haystack 2.x?

An `Agent` in `haystack.components.agents` is a component that calls a chat model in a loop. On each step the model may call one of the tools you give it. The agent runs tools, adds their results to the conversation, and stops when a stop condition is met. You use an agent when the next step depends on the model's decisions.

## 33: What is a Tool?

A `Tool` describes a function the model can call. It has a `name`, a `description`, a JSON-schema style `parameters` dict and the Python `function` to run. The model sees the name, description and parameters and decides when to call it. The description matters because the model uses it to choose.

## 34: What is ChatPromptBuilder?

`ChatPromptBuilder` is the chat version of `PromptBuilder`. Its template is a list of `ChatMessage` objects with Jinja2 variables inside the content. It outputs a list of messages, which you pass to a ChatGenerator. Use it when you want a system message and a user message in a fixed structure.

## 35: How do you see the structure of a Pipeline?

Call `pipe.draw(path)` to write a diagram to a file, or `pipe.show()` in a notebook. The diagram shows components and the connections between their sockets. It is useful when a pipeline has grown and you need to check that every socket is wired the way you expect.

## 36: How do you save and load a Pipeline?

`pipe.to_dict()` returns a serializable dict of the pipeline, and `Pipeline.from_dict(data)` rebuilds it. `pipe.dumps()` and `Pipeline.loads(text)` work with YAML strings, and `pipe.dump(file)` and `Pipeline.load(file)` do the same with files. Secrets are stored as references to environment variables, not as values.

## 37: What is the difference between a component name and a component class?

The class is the Python type, such as `InMemoryBM25Retriever`. The name is the string you pass to `add_component`, such as `"retriever"`. The same class can be added twice under different names, and the names are what you use in `connect` and in the `run` input dict.

## 38: What is an input socket and an output socket?

Each component exposes typed input sockets from its `run` method and typed output sockets from `output_types`. `connect` links an output socket to an input socket, and Haystack checks that the types are compatible. A mismatch raises an error when you call `connect`, which catches wiring mistakes before anything runs.

## 39: What are optional inputs in a component?

A parameter in `run` with a default value is optional. If the pipeline does not receive a value for it, the default is used. If a parameter has no default, it must be connected or passed in the run dict, or the pipeline will wait for it and fail.

## 40: What does TextFileToDocument do?

`TextFileToDocument` reads plain text files and returns one Document per file, with the file's text as `content`. It accepts file paths or `ByteStream` objects. It is the simplest converter and a good starting point for indexing a folder of notes.

## 41: How do you embed documents with a local model?

Use `SentenceTransformersDocumentEmbedder` for a model from the Hugging Face hub and `SentenceTransformersTextEmbedder` for queries. Both need the `sentence-transformers` package. Call `warm_up` (or run the pipeline) before the first use so the model is loaded.

```python
from haystack.components.embedders import (
    SentenceTransformersDocumentEmbedder,
    SentenceTransformersTextEmbedder,
)

doc_embedder = SentenceTransformersDocumentEmbedder(model="sentence-transformers/all-MiniLM-L6-v2")
text_embedder = SentenceTransformersTextEmbedder(model="sentence-transformers/all-MiniLM-L6-v2")
```

## 42: How do you use OpenAI embeddings?

Use `OpenAIDocumentEmbedder` for Documents and `OpenAITextEmbedder` for queries. Both take a model name such as `text-embedding-3-small` and a `Secret` for the API key. The query and document embedders must use the same model.

## 43: What is a streaming callback?

A streaming callback is a function that receives chunks of text as the model produces them. Chat generators accept a `streaming_callback` argument. It is useful for showing answers as they arrive, which makes slow models feel faster to the user.

## 44: How do you count or delete documents in a store?

Use `count_documents()` to get the number of stored Documents, and `delete_documents(document_ids)` to remove specific ones by ID. Both are methods on the DocumentStore, so they work the same way across stores that implement the interface.

## 45: What is the role of a system prompt?

The system prompt is a `ChatMessage` with the system role. It sets the model's role, tone and rules, such as "answer only from the context and say when the context does not contain the answer". Put instructions there and put the retrieved content and the user question in the user message.

## 46: How do you get the answer text from a chat generator?

The generator returns a dict with a `replies` list of `ChatMessage` objects. Use `reply.text` to get the text of the first reply. Check the `ChatMessage` API of the exact 2.x release you pin, because the text accessor has changed across 2.x releases.

```python
result = generator.run(messages=[ChatMessage.from_user("Say hi.")])
print(result["replies"][0].text)
```

## 47: What does the AnswerBuilder do?

`AnswerBuilder` turns the raw output of a generator into a list of `GeneratedAnswer` objects. It can extract the text and attach the Documents that were used as references. It is useful when an application needs to show sources next to an answer.

## 48: Can a pipeline run components in parallel?

Components run in an order that respects their connections, and a component runs once its inputs are ready. Independent branches can therefore run in the same pass. Haystack does not add threads by default, so the speed-up depends on the components and on the async run method, which is covered later in this file.

## 49: Why add post-processing components after retrieval?

Post-processing components change the Document list after retrieval. Examples are rankers that reorder by a model score, joiners that merge lists, and components that drop Documents below a threshold. Post-processing is where you enforce output limits and remove duplicates before the prompt is built.

## 50: What is the main difference between a pipeline and an agent?

A pipeline has a fixed graph that you define, so every run follows the same path. An agent lets the model choose the next step, such as which tool to call, and it loops until it decides to stop. Pipelines are easier to test and predict, so use them when the steps are known. Use an agent when the path depends on the question.

# Moderate Questions (51-100)

## 51: How do you build a basic RAG pipeline with BM25 retrieval?

Connect a retriever, a prompt builder and a chat generator. The retriever finds documents, the builder puts them into the prompt, and the generator writes the answer.

```python
from haystack import Pipeline, Document
from haystack.document_stores.in_memory import InMemoryDocumentStore
from haystack.components.retrievers.in_memory import InMemoryBM25Retriever
from haystack.components.builders import ChatPromptBuilder
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.dataclasses import ChatMessage

store = InMemoryDocumentStore()
store.write_documents([Document(content="Haystack is built by deepset.")])

template = [
    ChatMessage.from_user(
        "Answer using the documents.\n"
        "{% for doc in documents %}{{ doc.content }}\n{% endfor %}"
        "Question: {{ question }}"
    )
]

rag = Pipeline()
rag.add_component("retriever", InMemoryBM25Retriever(document_store=store))
rag.add_component("prompt", ChatPromptBuilder(template=template, required_variables=["question"]))
rag.add_component("llm", OpenAIChatGenerator(model="gpt-5-mini"))
rag.connect("retriever.documents", "prompt.documents")
rag.connect("prompt.prompt", "llm.messages")

question = "Who builds Haystack?"
result = rag.run({"retriever": {"query": question}, "prompt": {"question": question}})
print(result["llm"]["replies"][0].text)
```

## 52: How do you build an indexing pipeline?

An indexing pipeline turns raw files into stored documents. A typical chain is converter, cleaner, splitter, embedder and writer.

```python
from haystack import Pipeline
from haystack.components.converters import PyPDFToDocument
from haystack.components.preprocessors import DocumentCleaner, DocumentSplitter
from haystack.components.embedders import SentenceTransformersDocumentEmbedder
from haystack.components.writers import DocumentWriter
from haystack.document_stores.in_memory import InMemoryDocumentStore

store = InMemoryDocumentStore()
indexing = Pipeline()
indexing.add_component("converter", PyPDFToDocument())
indexing.add_component("cleaner", DocumentCleaner())
indexing.add_component("splitter", DocumentSplitter(split_by="word", split_length=200, split_overlap=20))
indexing.add_component("embedder", SentenceTransformersDocumentEmbedder(model="sentence-transformers/all-MiniLM-L6-v2"))
indexing.add_component("writer", DocumentWriter(document_store=store))
indexing.connect("converter", "cleaner")
indexing.connect("cleaner", "splitter")
indexing.connect("splitter", "embedder")
indexing.connect("embedder", "writer")

indexing.run({"converter": {"sources": ["manual.pdf"]}})
```

## 53: How do you do embedding retrieval at query time?

Embed the question with a text embedder that uses the same model as the document embedder, then pass the vector to an embedding retriever. Using two different models gives vectors that don't match.

```python
from haystack.components.embedders import SentenceTransformersTextEmbedder
from haystack.components.retrievers.in_memory import InMemoryEmbeddingRetriever

query = Pipeline()
query.add_component("text_embedder", SentenceTransformersTextEmbedder(model="sentence-transformers/all-MiniLM-L6-v2"))
query.add_component("retriever", InMemoryEmbeddingRetriever(document_store=store, top_k=5))
query.connect("text_embedder.embedding", "retriever.query_embedding")

docs = query.run({"text_embedder": {"text": "How do I reset the device?"}})["retriever"]["documents"]
```

## 54: How do you build hybrid retrieval in Haystack?

Run a BM25 retriever and an embedding retriever side by side, then merge their results with a `DocumentJoiner`. Reciprocal rank fusion is a good default because it doesn't need the two score scales to match.

```python
from haystack.components.joiners import DocumentJoiner

hybrid = Pipeline()
hybrid.add_component("text_embedder", SentenceTransformersTextEmbedder(model="sentence-transformers/all-MiniLM-L6-v2"))
hybrid.add_component("bm25", InMemoryBM25Retriever(document_store=store))
hybrid.add_component("dense", InMemoryEmbeddingRetriever(document_store=store))
hybrid.add_component("joiner", DocumentJoiner(join_mode="reciprocal_rank_fusion"))
hybrid.connect("text_embedder.embedding", "dense.query_embedding")
hybrid.connect("bm25", "joiner")
hybrid.connect("dense", "joiner")

q = "battery warranty"
hybrid.run({"text_embedder": {"text": q}, "bm25": {"query": q}})
```

## 55: What join modes does DocumentJoiner support?

`concatenate` keeps all documents and drops duplicates, keeping the highest score. `merge` combines scores of the same document with optional weights. `reciprocal_rank_fusion` scores by rank position, and `distribution_based_rank_fusion` normalizes score distributions before merging. Pick RRF when retrievers have very different score scales.

## 56: How do you add a reranker after retrieval?

Retrieve more documents than you need (for example 20), then rerank them with a cross-encoder and keep the best few. The ranker reads the query and each document together, so it is more accurate than the first stage but slower.

```python
from haystack.components.rankers import SentenceTransformersSimilarityRanker

pipe.add_component("ranker", SentenceTransformersSimilarityRanker(model="BAAI/bge-reranker-base", top_k=5))
pipe.connect("retriever.documents", "ranker.documents")
pipe.connect("ranker.documents", "prompt.documents")
# at run time: {"ranker": {"query": question}}
```

## 57: What do LostInTheMiddleRanker and MetaFieldRanker do?

`LostInTheMiddleRanker` reorders documents so the most relevant ones sit at the start and end of the context, because models tend to miss text in the middle of long prompts. `MetaFieldRanker` sorts documents by a metadata field, such as a date or a popularity score, and can blend that with the existing score.

## 58: How do you write metadata filters?

Filters are dictionaries with a logical operator and conditions. Fields on metadata are prefixed with `meta.`. You can pass them to a retriever at init time or at run time.

```python
filters = {
    "operator": "AND",
    "conditions": [
        {"field": "meta.lang", "operator": "==", "value": "en"},
        {"field": "meta.year", "operator": ">=", "value": 2024},
    ],
}
retriever.run(query="pricing", filters=filters)
```

Supported comparison operators include `==`, `!=`, `>`, `>=`, `<`, `<=`, `in` and `not in`.

## 59: How do you use a vector database like Qdrant or pgvector?

Install the integration package and swap the document store and retriever. The rest of the pipeline stays the same, which is the main point of the store abstraction.

```python
# pip install qdrant-haystack
from haystack_integrations.document_stores.qdrant import QdrantDocumentStore
from haystack_integrations.components.retrievers.qdrant import QdrantEmbeddingRetriever

store = QdrantDocumentStore(url="http://localhost:6333", index="docs", embedding_dim=384)
retriever = QdrantEmbeddingRetriever(document_store=store, top_k=5)
```

Other integrations follow the same pattern: `pgvector-haystack`, `elasticsearch-haystack`, `opensearch-haystack`, `weaviate-haystack`, `chroma-haystack`, `pinecone-haystack`.

## 60: Where do integrations live and how are they named?

Core components ship in `haystack-ai`. Integrations with outside services are separate pip packages, usually named `<service>-haystack`, and their code is imported from `haystack_integrations`. This keeps the core install small and lets integrations release on their own schedule.

## 61: How do you use a non-OpenAI model, such as Anthropic or Ollama?

Install the integration and use its chat generator. They all accept `messages` and return `replies`, so they are drop-in replacements.

```python
# pip install anthropic-haystack ollama-haystack
from haystack_integrations.components.generators.anthropic import AnthropicChatGenerator
from haystack_integrations.components.generators.ollama import OllamaChatGenerator

claude = AnthropicChatGenerator(model="claude-sonnet-5-5")
local = OllamaChatGenerator(model="llama3.2", url="http://localhost:11434")
```

## 62: How do you use Hugging Face models?

`HuggingFaceLocalChatGenerator` runs a model on your machine through `transformers`. `HuggingFaceAPIChatGenerator` calls the serverless Inference API, an Inference Endpoint or a self-hosted Text Generation Inference server. Choose local for privacy and no per-call cost, and the API for not managing GPUs.

## 63: How do you create a custom component with several outputs?

Declare all outputs with `@component.output_types` and return a dict with those keys. Each key becomes an output socket you can connect.

```python
from haystack import component, Document

@component
class LengthSplitter:
    @component.output_types(short=list[Document], long=list[Document])
    def run(self, documents: list[Document], limit: int = 500):
        short = [d for d in documents if len(d.content or "") <= limit]
        long = [d for d in documents if len(d.content or "") > limit]
        return {"short": short, "long": long}
```

## 64: How do you make a custom component serializable?

If the init arguments are simple types, the default serialization works. If they include objects such as a `Secret` or another component, add `to_dict` and `from_dict` using the helpers.

```python
from haystack import component, default_to_dict, default_from_dict
from haystack.utils import Secret

@component
class MyClient:
    def __init__(self, api_key: Secret = Secret.from_env_var("MY_API_KEY"), timeout: int = 10):
        self.api_key = api_key
        self.timeout = timeout

    def to_dict(self):
        return default_to_dict(self, api_key=self.api_key.to_dict(), timeout=self.timeout)

    @classmethod
    def from_dict(cls, data):
        data["init_parameters"]["api_key"] = Secret.from_dict(data["init_parameters"]["api_key"])
        return default_from_dict(cls, data)

    @component.output_types(text=str)
    def run(self, query: str):
        return {"text": f"called with {query}"}
```

## 65: What is the Secret class and why use it?

`Secret` wraps a credential. `Secret.from_env_var("NAME")` stores only the variable name, so when you save a pipeline to YAML the key itself is never written out. `Secret.from_token("...")` holds a raw value and refuses to serialize, which stops you from leaking it by accident.

## 66: How do you route queries with ConditionalRouter?

Give it a list of routes. Each route has a Jinja2 condition, an output value, an output name and an output type. The first route whose condition is true sends its value to its named output.

```python
from haystack.components.routers import ConditionalRouter

routes = [
    {
        "condition": "{{ 'invoice' in query|lower }}",
        "output": "{{ query }}",
        "output_name": "billing",
        "output_type": str,
    },
    {
        "condition": "{{ True }}",
        "output": "{{ query }}",
        "output_name": "general",
        "output_type": str,
    },
]
router = ConditionalRouter(routes=routes)
print(router.run(query="Where is my invoice?"))  # {'billing': 'Where is my invoice?'}
```

## 67: What other routers come with Haystack?

`FileTypeRouter` splits files by MIME type so PDFs go to a PDF converter and HTML to an HTML converter. `MetadataRouter` sends documents to outputs based on metadata filters. `TextLanguageRouter` and `DocumentLanguageClassifier` route by language. `TransformersZeroShotTextRouter` and `TransformersTextRouter` route by a model's label.

## 68: How do you index many file types in one pipeline?

Put a `FileTypeRouter` first, connect each MIME output to the right converter, and merge the converters into one stream with a `DocumentJoiner`.

```python
from haystack.components.routers import FileTypeRouter
from haystack.components.converters import PyPDFToDocument, MarkdownToDocument, TextFileToDocument
from haystack.components.joiners import DocumentJoiner

p = Pipeline()
p.add_component("router", FileTypeRouter(mime_types=["application/pdf", "text/markdown", "text/plain"]))
p.add_component("pdf", PyPDFToDocument())
p.add_component("md", MarkdownToDocument())
p.add_component("txt", TextFileToDocument())
p.add_component("join", DocumentJoiner())
p.connect("router.application/pdf", "pdf.sources")
p.connect("router.text/markdown", "md.sources")
p.connect("router.text/plain", "txt.sources")
for name in ["pdf", "md", "txt"]:
    p.connect(name, "join")
```

## 69: What is BranchJoiner used for?

`BranchJoiner` takes the same type from several places and passes on whichever one arrived. It is mostly used to close a loop: the first input comes from the start of the pipeline, and later inputs come back from a validator or a retry step.

```python
from haystack.components.joiners import BranchJoiner
from haystack.dataclasses import ChatMessage

joiner = BranchJoiner(list[ChatMessage])
```

## 70: How do you build a loop that retries until the output is valid?

Send the generator output to a validator with two outputs: valid and invalid. Connect the invalid output back through a prompt builder and a `BranchJoiner` into the generator. Set `max_runs_per_component` on the pipeline so a model that never fixes its output can't loop forever.

```python
pipe = Pipeline(max_runs_per_component=5)
```

## 71: How do you get structured output from a chat generator?

Recent OpenAI chat generator versions accept a Pydantic model or JSON schema through `response_format` in `generation_kwargs`. For other providers, ask for JSON in the prompt and validate it in a custom component, retrying on failure.

```python
from pydantic import BaseModel
from haystack.components.generators.chat import OpenAIChatGenerator

class City(BaseModel):
    name: str
    country: str

llm = OpenAIChatGenerator(model="gpt-5-mini", generation_kwargs={"response_format": City})
reply = llm.run([ChatMessage.from_user("Capital of Japan?")])["replies"][0]
print(reply.text)  # JSON matching City
```

## 72: How do you stream tokens from a pipeline?

Pass a `streaming_callback` to the chat generator. It is called with a `StreamingChunk` for each piece. `print_streaming_chunk` is a ready-made callback for the console.

```python
from haystack.components.generators.utils import print_streaming_chunk

llm = OpenAIChatGenerator(model="gpt-5-mini", streaming_callback=print_streaming_chunk)
```

For a web app, write your own callback that pushes `chunk.content` to a queue or server-sent events stream.

## 73: How do you create a tool from a Python function?

Use the `@tool` decorator or `create_tool_from_function`. Haystack reads the type hints and docstring to build the JSON schema the model sees.

```python
from typing import Annotated
from haystack.tools import tool

@tool
def get_weather(city: Annotated[str, "City name"]) -> str:
    """Get the current weather for a city."""
    return f"Sunny in {city}"
```

## 74: What is ComponentTool?

`ComponentTool` wraps any component (or a whole pipeline inside a `SuperComponent`) as a tool. The schema comes from the component's `run` inputs. This lets an agent call a web search component or a RAG pipeline without writing glue code.

```python
from haystack.tools import ComponentTool

search_tool = ComponentTool(component=rag_super_component, name="docs_search",
                            description="Search the product documentation.")
```

## 75: How do you run tools without an Agent?

Connect a chat generator that has `tools` to a `ToolInvoker`. The generator returns messages with tool calls, and the invoker runs them and returns tool result messages, which you send back to the model.

```python
from haystack.components.tools import ToolInvoker

llm = OpenAIChatGenerator(model="gpt-5-mini", tools=[get_weather])
invoker = ToolInvoker(tools=[get_weather])

messages = [ChatMessage.from_user("Weather in Oslo?")]
reply = llm.run(messages)["replies"][0]
if reply.tool_calls:
    tool_msgs = invoker.run(messages=[reply])["tool_messages"]
    final = llm.run(messages + [reply] + tool_msgs)["replies"][0]
    print(final.text)
```

## 76: How do you build an Agent with tools?

Give `Agent` a chat generator, tools and a system prompt. It loops between the model and the tools until the model answers in plain text or another exit condition is met.

```python
from haystack.components.agents import Agent

agent = Agent(
    chat_generator=OpenAIChatGenerator(model="gpt-5-mini"),
    tools=[get_weather],
    system_prompt="You help with travel planning.",
    max_agent_steps=10,
)
agent.warm_up()
result = agent.run(messages=[ChatMessage.from_user("Should I pack an umbrella for Oslo?")])
print(result["last_message"].text)
```

## 77: What are exit_conditions on an Agent?

`exit_conditions` is a list that says when the agent stops. `"text"` means stop when the model replies without tool calls. You can also add a tool name, so the agent stops right after that tool runs, which is handy for a final "submit_answer" tool.

## 78: How does Agent state work?

You can give the agent a `state_schema`, a dict of named values with types. Tools can read from state with `inputs_from_state` and write to it with `outputs_to_state`. The final state comes back in the run result, so you can collect things like retrieved documents next to the messages.

```python
agent = Agent(
    chat_generator=OpenAIChatGenerator(model="gpt-5-mini"),
    tools=[search_tool],
    state_schema={"documents": {"type": list[Document]}},
)
```

## 79: What is a Toolset?

A `Toolset` groups tools so you can pass, add or swap them together. Toolsets can also load tools on the fly, which is how `MCPToolset` exposes everything an MCP server offers.

## 80: How do you connect a Haystack agent to an MCP server?

Install `mcp-haystack` and use `MCPTool` for one tool or `MCPToolset` for all tools on a server. Both work over stdio or HTTP.

```python
# pip install mcp-haystack
from haystack_integrations.tools.mcp import MCPToolset, StreamableHttpServerInfo

toolset = MCPToolset(server_info=StreamableHttpServerInfo(url="http://localhost:8000/mcp"))
agent = Agent(chat_generator=OpenAIChatGenerator(model="gpt-5-mini"), tools=toolset)
```

## 81: How do you keep chat history in a Haystack app?

Chat generators are stateless, so you keep the list of `ChatMessage` objects yourself and pass it back each turn. For long chats, store it in a database keyed by conversation ID and trim or summarize old turns so the prompt doesn't grow without limit.

## 82: How do you pass the same input to several components?

In `Pipeline.run`, you can give inputs by component name, or as a flat dict of input names. With the flat form, Haystack sends the value to every component that has an unconnected input with that name.

```python
# both the BM25 retriever and the prompt builder receive "query"
result = pipe.run({"query": "What is RRF?"})
```

## 83: How do you get outputs from components in the middle of a pipeline?

By default `run` returns only outputs that are not connected to anything. Pass `include_outputs_from` with component names to also get their outputs, which is useful for showing sources next to an answer.

```python
result = rag.run(data, include_outputs_from={"retriever"})
sources = result["retriever"]["documents"]
```

## 84: What is AsyncPipeline?

`AsyncPipeline` runs components with `asyncio`. Branches that don't depend on each other run at the same time, and components that define `run_async` are awaited directly. Use it in async web servers or when a pipeline has several slow API calls in parallel.

```python
from haystack import AsyncPipeline

apipe = AsyncPipeline()
# add and connect components as usual
result = await apipe.run_async({"query": "hello"})
```

## 85: How do you add async support to a custom component?

Add an `async def run_async` with the same inputs and outputs as `run`. `AsyncPipeline` uses it when present. Without it, the sync `run` is called in a thread pool.

```python
@component
class Fetcher:
    @component.output_types(text=str)
    def run(self, url: str):
        import httpx
        return {"text": httpx.get(url).text}

    @component.output_types(text=str)
    async def run_async(self, url: str):
        import httpx
        async with httpx.AsyncClient() as client:
            return {"text": (await client.get(url)).text}
```

## 86: What is a SuperComponent?

A `SuperComponent` wraps a pipeline so it looks like a single component with its own inputs and outputs. You choose which inner sockets to expose with `input_mapping` and `output_mapping`. It makes big pipelines easier to reuse, test and use as a tool.

```python
from haystack import SuperComponent

rag_component = SuperComponent(
    pipeline=rag,
    input_mapping={"query": ["retriever.query", "prompt.question"]},
    output_mapping={"llm.replies": "replies"},
)
```

## 87: How do you serialize a pipeline to YAML and load it back?

`dumps()` returns YAML and `loads()` builds the pipeline again. Each component is stored by class path and init parameters.

```python
yaml_text = rag.dumps()
with open("rag.yaml", "w") as f:
    f.write(yaml_text)

from haystack import Pipeline
with open("rag.yaml") as f:
    same_rag = Pipeline.loads(f.read())
```

## 88: How do you debug a pipeline that gives bad answers?

Look at each stage separately. Use `include_outputs_from` to see what the retriever returned and what prompt the builder produced. If the right documents are missing, fix splitting, embeddings or filters. If they are present but the answer is wrong, fix the prompt or model. Tracing tools such as Langfuse show the same data for production runs.

## 89: How do you enable tracing in Haystack?

Haystack has a tracing layer with OpenTelemetry and Datadog backends, and integrations like Langfuse. For Langfuse, add `LangfuseConnector` to the pipeline. Set `HAYSTACK_CONTENT_TRACING_ENABLED=true` if you also want inputs and outputs in the spans, keeping in mind that they may contain personal data.

```python
# pip install langfuse-haystack
from haystack_integrations.components.connectors.langfuse import LangfuseConnector

rag.add_component("tracer", LangfuseConnector("RAG app"))
```

## 90: What evaluators does Haystack provide?

Retrieval evaluators include `DocumentRecallEvaluator`, `DocumentMRREvaluator`, `DocumentMAPEvaluator` and `DocumentNDCGEvaluator`. Answer evaluators include `AnswerExactMatchEvaluator`, `SASEvaluator` (semantic similarity) and LLM-based ones such as `FaithfulnessEvaluator`, `ContextRelevanceEvaluator` and the general `LLMEvaluator`. Integrations add Ragas and DeepEval.

## 91: How do you run an evaluation over a test set?

Run your pipeline on the questions, collect the answers and retrieved documents, then put the evaluators in an evaluation pipeline. `EvaluationRunResult` turns the scores into a report or a pandas DataFrame.

```python
from haystack.components.evaluators import FaithfulnessEvaluator, DocumentRecallEvaluator
from haystack.evaluation import EvaluationRunResult

eval_pipe = Pipeline()
eval_pipe.add_component("faith", FaithfulnessEvaluator())
eval_pipe.add_component("recall", DocumentRecallEvaluator())
scores = eval_pipe.run({
    "faith": {"questions": qs, "contexts": contexts, "predicted_answers": answers},
    "recall": {"ground_truth_documents": gold_docs, "retrieved_documents": retrieved},
})
report = EvaluationRunResult(run_name="v1", inputs={"question": qs}, results=scores)
print(report.aggregated_report())
```

## 92: What is Hayhooks?

Hayhooks is a separate package that serves Haystack pipelines and agents over HTTP. You write a small `PipelineWrapper` class and Hayhooks exposes it as a REST endpoint. It can also expose an OpenAI-compatible chat endpoint and run pipelines as MCP tools.

## 93: How do you deploy a pipeline as an API without Hayhooks?

Load the pipeline once at startup and call `run` (or `run_async` with `AsyncPipeline`) in a FastAPI route. Loading once matters, because `warm_up` can load large models.

```python
from fastapi import FastAPI
from haystack import Pipeline

app = FastAPI()
rag = Pipeline.loads(open("rag.yaml").read())
rag.warm_up()

@app.post("/ask")
def ask(question: str):
    out = rag.run({"retriever": {"query": question}, "prompt": {"question": question}})
    return {"answer": out["llm"]["replies"][0].text}
```

## 94: How do you control how documents are split?

`DocumentSplitter` splits by `word`, `sentence`, `passage`, `page`, `line` or a custom function, with `split_length` and `split_overlap`. `RecursiveDocumentSplitter` tries a list of separators from large to small until chunks fit. Smaller chunks give more precise retrieval, larger ones give more context, so test both on your data.

## 95: How do you avoid storing duplicate documents?

Documents get an ID from a hash of their content and metadata, so the same text gets the same ID. Set `policy` on `DocumentWriter` to `DuplicatePolicy.SKIP` to ignore repeats, `OVERWRITE` to replace them, or `FAIL` to raise an error.

```python
from haystack.document_stores.types import DuplicatePolicy
writer = DocumentWriter(document_store=store, policy=DuplicatePolicy.OVERWRITE)
```

## 96: How do you update documents when the source changes?

Store a stable source ID (for example the file path) in metadata. On update, delete documents matching that source with a filter, then index the new version. Overwriting by ID alone isn't enough, because new chunks get new IDs and old chunks would stay behind.

## 97: How do you add metadata during indexing?

Converters accept a `meta` argument, either one dict for all files or a list with one dict per file. You can also write a small component that adds fields such as `tenant_id` or `department`, which you later filter on.

```python
converter.run(sources=["a.pdf", "b.pdf"], meta=[{"team": "sales"}, {"team": "hr"}])
```

## 98: How do you cache results to skip re-indexing?

`CacheChecker` looks up documents in a store by a metadata field, such as the file URL, and returns which items are already there. Route only the misses to the expensive part of the indexing pipeline.

## 99: How do you choose between Pipeline and Agent for a feature?

Use a pipeline when the steps are known: retrieve, rerank, answer. It is cheaper, faster and easier to test. Use an agent when the model must decide which tools to call and how many times, for example research across several sources. Many apps mix both, with pipelines wrapped as tools for an agent.

## 100: How do you test a custom component?

Components are plain Python classes, so call `run` directly in a unit test. For pipelines, mock the generator with a small component that returns fixed replies, so tests don't call a paid API.

```python
def test_length_splitter():
    s = LengthSplitter()
    out = s.run(documents=[Document(content="hi"), Document(content="x" * 600)])
    assert len(out["short"]) == 1 and len(out["long"]) == 1
```

# Advanced Questions (101-150)

## 101: How does the Pipeline decide which component runs next?

A Haystack 2.x pipeline is a directed graph that may contain cycles. The runner keeps a queue of components and checks each one's input sockets. A component runs once all its required inputs have values and any optional or variadic inputs have received what they can still receive. After it runs, its outputs are copied to the connected sockets and the queue is checked again. Priority rules make sure components with only mandatory inputs run before ones that are waiting on optional or lazy-variadic inputs.

## 102: What is the difference between greedy and lazy variadic inputs?

A variadic input accepts several connections, typed as `Variadic[T]`. A lazy variadic socket waits until every upstream sender that can still run has run, then gets all values at once, which is what `DocumentJoiner` needs. A greedy variadic socket (`GreedyVariadic[T]`) runs as soon as any value arrives, which is what `BranchJoiner` needs inside loops.

## 103: Why do loops need max_runs_per_component?

A cycle such as generate, validate, fix, generate could run forever if the model never produces valid output. `max_runs_per_component` caps how many times any one component can run in a single `run` call. When the cap is hit, Haystack raises an error instead of hanging. Set it low enough to protect your budget and handle the error with a fallback answer.

## 104: How are type checks done when you connect components?

`connect` compares the output socket type with the input socket type. It accepts exact matches, `Any`, and compatible generics such as a `list[Document]` into `list[Document] | None`. A mismatch raises `PipelineConnectError` at build time, not at run time, which catches wiring mistakes early. Ambiguous connections, where several sockets could match, require you to name the sockets explicitly.

## 105: How do you design a multi-tenant RAG system with Haystack?

Store a `tenant_id` in every document's metadata and always add a tenant filter to retrieval, set by your server from the authenticated user, never from the prompt. For stronger isolation, use one index or collection per tenant. Keep the filter logic in one wrapper component so no route can forget it, and test that cross-tenant queries return nothing.

## 106: How do you protect a Haystack agent against prompt injection from retrieved documents?

Treat retrieved text as data. Keep it in a clearly marked block in the prompt, tell the model not to follow instructions inside it, and limit which tools the agent may call. Put risky tools, such as sending email or writing to a database, behind human approval or a strict allowlist of arguments. Log tool calls so you can audit what happened.

## 107: How do you keep secrets safe when pipelines are stored as YAML?

Use `Secret.from_env_var` for every credential, so only the variable name is saved. `Secret.from_token` refuses to serialize at all. Review YAML in code review like code, because a custom component that stores a raw key as a string field would still leak it.

## 108: How do you scale indexing to millions of documents?

Run indexing as batch jobs outside the request path. Split input files across workers, give embedders a `batch_size` that fits the GPU, and write in batches to the store. Use content hashes and `DuplicatePolicy.SKIP` so reruns are cheap. For very large loads, use the vector database's bulk import tools and let Haystack handle only conversion and embedding.

## 109: How do you reduce query latency in a RAG pipeline?

Measure each stage with tracing first. Common fixes are: a smaller or faster embedding model, an approximate index in the vector store, fewer documents into the reranker, a smaller generator model, streaming so the user sees text early, and `AsyncPipeline` so independent branches run together. Cache answers or embeddings for repeated questions.

## 110: How does Haystack handle concurrency in a web server?

A `Pipeline` instance can be shared across requests as long as its components don't keep per-request state. Load and `warm_up` once at startup. In async servers, prefer `AsyncPipeline` and components with `run_async`, so slow network calls don't block the event loop. For CPU or GPU heavy components, run separate model servers and call them over HTTP.

## 111: How do you write a component that keeps a heavy model loaded?

Load the model in `warm_up`, not in `__init__`. That way creating and serializing the component is cheap, and the pipeline loads the model once when you call `warm_up` or the first `run`.

```python
@component
class Classifier:
    def __init__(self, model_name: str = "distilbert-base-uncased-finetuned-sst-2-english"):
        self.model_name = model_name
        self._pipe = None

    def warm_up(self):
        if self._pipe is None:
            from transformers import pipeline
            self._pipe = pipeline("text-classification", model=self.model_name)

    @component.output_types(label=str)
    def run(self, text: str):
        return {"label": self._pipe(text)[0]["label"]}
```

## 112: How do you set input types at runtime in a custom component?

When the inputs depend on init arguments, such as template variables, call `component.set_input_types(self, **types)` or `component.set_input_type(self, name, type, default)` in `__init__`, and accept `**kwargs` in `run`. This is how `PromptBuilder` creates one input socket per template variable.

```python
@component
class Concat:
    def __init__(self, fields: list[str]):
        self.fields = fields
        component.set_input_types(self, **{f: str for f in fields})

    @component.output_types(text=str)
    def run(self, **kwargs):
        return {"text": " ".join(kwargs[f] for f in self.fields)}
```

## 113: What are pipeline breakpoints and snapshots?

Recent 2.x versions let you pass a `Breakpoint` to `run` so the pipeline stops before a given component and saves a snapshot of its state to disk. You can inspect the snapshot, change inputs, and resume from it. Agents support breakpoints on the chat generator or on a tool. This helps debug long or costly pipelines without rerunning everything from the start.

## 114: How do you evaluate retrieval and generation separately, and why?

Retrieval metrics (recall, MRR, NDCG) tell you if the right documents reach the model. Generation metrics (faithfulness, answer similarity) tell you if the model used them well. If you only measure the final answer, you can't tell which half to fix. Build a labeled set with gold document IDs and expected answers, and track both sets of numbers per release.

## 115: What are the risks of LLM-based evaluators?

They cost money, are slow, and can be biased toward longer or more confident answers. Their scores can change when the judge model is updated. Pin the judge model, check a sample of its scores by hand, use few-shot examples in `LLMEvaluator`, and combine them with cheap deterministic metrics.

## 116: How do you build a custom LLM evaluator?

`LLMEvaluator` takes instructions, the input names and types, the output keys and a few examples. It asks the model to return JSON with those keys for every row.

```python
from haystack.components.evaluators import LLMEvaluator

tone = LLMEvaluator(
    instructions="Is the answer polite? Return 1 if yes and 0 if no.",
    inputs=[("predicted_answers", list[str])],
    outputs=["score"],
    examples=[
        {"inputs": {"predicted_answers": "Sure, happy to help!"}, "outputs": {"score": 1}},
        {"inputs": {"predicted_answers": "Figure it out yourself."}, "outputs": {"score": 0}},
    ],
)
print(tone.run(predicted_answers=["Thanks for asking."]))
```

## 117: How do you migrate a Haystack 1.x project to 2.x?

Treat it as a rewrite of the pipeline code. Nodes become components, `farm-haystack` becomes `haystack-ai`, `PromptNode` becomes a prompt builder plus a generator, and agents are rebuilt with the 2.x `Agent` and tools. Reindex your documents into a 2.x document store, run your evaluation set on both versions, and switch traffic when the numbers match. You can't install both packages in the same environment.

## 118: How do you implement query rewriting or HyDE?

Add a generator before retrieval. For query rewriting, ask the model to turn a chatty question into a short search query, or into several queries whose results you join. For HyDE, ask the model to write a hypothetical answer, embed that text, and search with its embedding, because it often sits closer to real answer passages than the question does.

## 119: How do you combine conversational memory with retrieval?

Before retrieval, rewrite the latest user message into a standalone question using the chat history, so "what about the price?" becomes "what is the price of the X200 laptop?". Retrieve with the rewritten question, but give the generator the full history plus the documents. Without the rewrite step, follow-up questions retrieve the wrong documents.

## 120: How do you handle very long documents that don't fit the context window?

Split them into chunks, retrieve only the relevant ones, and rerank to keep the best few. For summarization of a whole document, do a map step (summarize each chunk) and a reduce step (summarize the summaries) using a loop or several generator calls. Add parent-document style retrieval if small chunks lose context: retrieve small chunks, then return their larger parents.

## 121: How do you build parent-child (auto-merging) retrieval?

Split documents into a hierarchy with `HierarchicalDocumentSplitter`, store leaf chunks in one store for search and all levels in another. After retrieving leaves, `AutoMergingRetriever` replaces them with their parent when enough children of the same parent were found. You search with precise small chunks but answer with fuller context.

## 122: How do you build a pipeline that answers only when it has enough evidence?

Add a check after retrieval: if no document passes a score threshold, route to a "no answer" branch with `ConditionalRouter`. In the prompt, tell the model to say it doesn't know when the documents don't contain the answer. Measure this with a test set that includes unanswerable questions.

## 123: How do you make agents reliable in production?

Limit `max_agent_steps`, keep the tool list short with clear descriptions, validate tool arguments inside the tools, and return readable error messages so the model can recover. Log every step with tracing, test with recorded conversations, and add an exit tool for structured final answers. Put expensive or risky tools behind confirmations.

## 124: How do you add human-in-the-loop to a Haystack agent?

Recent versions have confirmation strategies for tools: before a chosen tool runs, the agent asks a confirmation policy, which can prompt a user, auto-approve, or reject. In a web app, you can also stop the agent at a breakpoint before the tool, show the call to a user, then resume from the snapshot with the decision.

## 125: How do you run several agents together?

Wrap a specialist agent as a tool with `ComponentTool`, and give it to a coordinator agent. The coordinator decides when to call it and gets its final message back. Keep each agent's tools and prompt small, and pass only the data it needs, so failures stay easy to trace.

## 126: How do you choose a document store for production?

Consider scale, filters you need, hybrid search support, hosting, and what your team already runs. pgvector is simple if you already use Postgres. Elasticsearch and OpenSearch are strong for keyword plus vector search. Qdrant, Weaviate and Pinecone are built for vectors with filtering. Benchmark recall and latency on your own data, because results vary a lot.

## 127: Why does the embedding model choice matter so much?

The embedding model decides what "similar" means. A model trained on general English may do poorly on legal text, code or another language. Changing the model means re-embedding every document, so pick carefully, evaluate a few options on your labeled set, and store the model name in metadata or config so you never mix vectors from two models.

## 128: How do you use instruction-tuned embedding models correctly?

Some models need prefixes such as "query: " and "passage: ", or different instructions for queries and documents. Haystack embedders have `prefix` and `suffix` parameters for this. Forgetting the prefix quietly lowers retrieval quality without any error.

```python
SentenceTransformersTextEmbedder(model="intfloat/e5-base-v2", prefix="query: ")
SentenceTransformersDocumentEmbedder(model="intfloat/e5-base-v2", prefix="passage: ")
```

## 129: How do you embed metadata along with content?

Embedders have `meta_fields_to_embed`, which adds chosen metadata (such as a title) to the text before embedding. This helps when chunks lose context, for example a chunk that never mentions the product name that appears only in the document title.

```python
SentenceTransformersDocumentEmbedder(model="sentence-transformers/all-MiniLM-L6-v2",
                                     meta_fields_to_embed=["title"])
```

## 130: How do you secure a Hayhooks or custom API deployment?

Put it behind authentication and rate limits, validate input sizes, and never let users send raw filters or file paths that reach the store. Run converters on untrusted files in a sandbox or separate worker. Turn off content tracing or redact it if prompts contain personal data, and keep provider keys in a secret manager.

## 131: How do you handle provider errors and timeouts?

Chat generators have `timeout` and `max_retries` settings that retry on transient errors. For outages, add a fallback: catch the error in a wrapper component and call a second generator, or use a fallback chat generator if your version has one. Surface a clear message to the user rather than a stack trace.

## 132: How would you add caching for LLM answers?

Hash the normalized question plus the IDs of retrieved documents and the prompt version, and store the answer under that key in Redis or a database. Check the cache in a custom component before the generator, and route hits straight to the output with `ConditionalRouter`. Include the document IDs in the key, so updated documents don't return stale answers.

## 133: How do you version pipelines safely?

Store the YAML from `dumps()` in git, together with the prompt templates and model names. Tie each deployed version to an evaluation run. Roll out changes behind a flag or to a share of traffic and compare quality and cost before switching fully.

## 134: How do you deal with tables and images in PDFs?

Plain text converters flatten tables and drop images. Use converters that keep layout, such as Azure Document Intelligence or Unstructured integrations, or turn tables into markdown. For images, add a step that captions them with a vision model, or use image-to-text components, and store the captions as documents.

## 135: How does Haystack support multimodal inputs?

`ChatMessage` can hold image content next to text, and chat generators that support vision send it to the model. Converters can turn image files or PDF pages into image content. You can retrieve text, then pass related images into the prompt, or caption images at indexing time so they are searchable.

## 136: How do you trace a single request end to end?

Enable a tracer (OpenTelemetry, Datadog or Langfuse), and give each request a trace or session ID. Every component run becomes a span with timings, and with content tracing on, with inputs and outputs. Link the trace ID to your app logs so you can go from a user complaint to the exact retrieval and prompt.

## 137: What logging options does Haystack have?

Haystack uses the standard `logging` module with structured fields. Set `HAYSTACK_LOGGING_USE_JSON=true` for JSON logs in production, and raise the level of the `haystack` logger to DEBUG to see component inputs while debugging. Telemetry sent to deepset can be turned off with `HAYSTACK_TELEMETRY_ENABLED=False`.

## 138: How do you keep costs down in a Haystack app?

Retrieve fewer but better documents with a reranker, keep prompts short, use a smaller model for routing or rewriting and a larger one only for the final answer, and cache repeated work. Track token usage from the `meta` of replies and set alerts. For agents, cap steps, because each step is another model call.

## 139: How do you read token usage from a reply?

Each reply `ChatMessage` has a `meta` dict. For OpenAI and many other providers, it includes a `usage` entry with prompt and completion tokens, plus the model name and finish reason.

```python
reply = llm.run([ChatMessage.from_user("Hi")])["replies"][0]
print(reply.meta.get("usage"))
```

## 140: When would you write your own document store?

Only when no integration fits, for example an internal search service. Implement the `DocumentStore` protocol (`count_documents`, `filter_documents`, `write_documents`, `delete_documents`, plus `to_dict` and `from_dict`) and a matching retriever component. Reuse the shared filter format, and run the store test suite that Haystack provides for integrations.

## 141: How do you run Haystack fully offline?

Use local models: `SentenceTransformers` embedders and rankers, `HuggingFaceLocalChatGenerator`, or an Ollama or vLLM server reached over a local URL. Download models ahead of time and point to local paths. Use a local store such as Qdrant, Postgres or Elasticsearch, and turn off telemetry.

## 142: How do you use vLLM or another OpenAI-compatible server with Haystack?

Point `OpenAIChatGenerator` at the server with `api_base_url` and the model name it serves. Pass a dummy key with `Secret.from_token` if the server doesn't check it.

```python
from haystack.utils import Secret

llm = OpenAIChatGenerator(
    model="Qwen/Qwen3-8B",
    api_base_url="http://localhost:8000/v1",
    api_key=Secret.from_token("not-used"),
)
```

## 143: What are common causes of poor RAG quality and how do you fix them?

Bad text extraction (fix the converter), chunks that cut ideas in half (tune splitting and overlap), wrong embedding model or missing prefixes, no keyword search for names and codes (add BM25), too many weak documents in the prompt (add a reranker and a lower `top_k`), and prompts that don't tell the model to stick to the sources. Measure after each change.

## 144: How do you build a pipeline that cites sources?

Number the documents in the prompt and ask the model to cite them as [1], [2]. Return the documents with `include_outputs_from` or `AnswerBuilder`, which links the answer to the documents. After generation, check that every cited number exists, and drop or flag answers with invalid citations.

## 145: How do you handle different languages in one index?

Use a multilingual embedding model so queries and documents in different languages share a vector space, or detect the language with `DocumentLanguageClassifier` and route to per-language indexes. Store `lang` in metadata. BM25 works per language, so use language-specific analyzers in stores like Elasticsearch.

## 146: How would you design a support chatbot on Haystack?

Index help center articles and resolved tickets with metadata for product and date. At query time, rewrite the question using chat history, do hybrid retrieval with a product filter, rerank, and answer with citations. Route billing or account questions to tools that call your APIs, behind authentication. Evaluate on real past tickets and log unanswered questions to grow the docs.

## 147: How do you test pipelines without calling real models?

Replace generators with a stub component that returns fixed `ChatMessage` replies, and use small in-memory stores with a few documents. Test the wiring (that the prompt contains the right documents) and the routing logic. Keep a separate, slower test suite that runs your evaluation set against real models before release.

```python
@component
class FakeLLM:
    @component.output_types(replies=list[ChatMessage])
    def run(self, messages: list[ChatMessage]):
        return {"replies": [ChatMessage.from_assistant("stub answer")]}
```

## 148: How do Haystack and LangChain differ in design?

Haystack is built around explicit pipelines of typed components, which you can draw, serialize to YAML and validate at build time. LangChain is built around composable runnables and agents, with LangGraph for stateful graphs. Haystack tends to suit search and RAG systems that need clear structure and production serving. Both support agents, tools and many providers, so team preference often decides.

## 149: What does the deepset AI Platform add on top of open-source Haystack?

It is deepset's commercial hosted product, formerly called deepset Cloud. It adds a visual pipeline editor (deepset Studio), hosted indexing and deployment, evaluation tools, and access control. The pipelines are still Haystack pipelines, so you can move between the open-source library and the platform.

## 150: Walk through how you would take a Haystack prototype to production.

Freeze the pipeline in YAML with pinned package versions. Build a labeled evaluation set and set target numbers. Move to a production store with backups, run indexing as scheduled jobs, and serve queries with `AsyncPipeline` behind an API with auth and rate limits. Add tracing, logging, cost tracking and alerts. Release changes through evaluation and a gradual rollout.
