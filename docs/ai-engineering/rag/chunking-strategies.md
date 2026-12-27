# Chunking Strategies Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions and answers on chunking strategies for retrieval-augmented generation (RAG): 50 easy, 50 moderate and 50 advanced. The answers focus on how documents are split before embedding, and what that choice does to retrieval and answer quality.

The answers target the methods used in 2026: fixed-size and separator-based splitters (including LangChain's JavaScript text splitters), token-based limits for OpenAI's text-embedding-3-small, structure-aware splitting for Markdown, PDFs and code, and newer approaches such as contextual retrieval and late chunking. Code examples use JavaScript and Node.js, with SQL for the Postgres chunk table.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is chunking in a RAG system?](#1-what-is-chunking-in-a-rag-system)
- [2: Why does chunk size affect retrieval quality?](#2-why-does-chunk-size-affect-retrieval-quality)
- [3: Should chunk size be measured in characters or tokens?](#3-should-chunk-size-be-measured-in-characters-or-tokens)
- [4: Why does a fixed-size character splitter cut in bad places?](#4-why-does-a-fixed-size-character-splitter-cut-in-bad-places)
- [5: Why are paragraph and heading boundaries better split points than fixed offsets?](#5-why-are-paragraph-and-heading-boundaries-better-split-points-than-fixed-offsets)
- [6: How do you split text into sentences in Node.js?](#6-how-do-you-split-text-into-sentences-in-nodejs)
- [7: How do you use RecursiveCharacterTextSplitter from LangChain in JavaScript?](#7-how-do-you-use-recursivecharactertextsplitter-from-langchain-in-javascript)
- [8: What does chunkSize measure in LangChain's splitter by default?](#8-what-does-chunksize-measure-in-langchains-splitter-by-default)
- [9: How do you count tokens in Node.js?](#9-how-do-you-count-tokens-in-nodejs)
- [10: What is a Markdown-aware splitter?](#10-what-is-a-markdown-aware-splitter)
- [11: Why should a chunk make sense on its own?](#11-why-should-a-chunk-make-sense-on-its-own)
- [12: What is an orphan chunk?](#12-what-is-an-orphan-chunk)
- [13: Why do tables break naive splitters?](#13-why-do-tables-break-naive-splitters)
- [14: Why does code need a different splitter than prose?](#14-why-does-code-need-a-different-splitter-than-prose)
- [15: What is a heading path and why attach it to chunks?](#15-what-is-a-heading-path-and-why-attach-it-to-chunks)
- [16: What is the difference between the text you store and the text you embed?](#16-what-is-the-difference-between-the-text-you-store-and-the-text-you-embed)
- [17: Why should each chunk store its position in the source document?](#17-why-should-each-chunk-store-its-position-in-the-source-document)
- [18: What are character offsets used for?](#18-what-are-character-offsets-used-for)
- [19: Why do chunks need stable IDs?](#19-why-do-chunks-need-stable-ids)
- [20: What is a document ID and how does it relate to chunk IDs?](#20-what-is-a-document-id-and-how-does-it-relate-to-chunk-ids)
- [21: What happens to the index when you change the chunk size?](#21-what-happens-to-the-index-when-you-change-the-chunk-size)
- [22: What columns does a chunks table in Postgres need for RAG?](#22-what-columns-does-a-chunks-table-in-postgres-need-for-rag)
- [23: What is a good chunk for a FAQ page?](#23-what-is-a-good-chunk-for-a-faq-page)
- [24: What is a good chunk for a JSON array of records?](#24-what-is-a-good-chunk-for-a-json-array-of-records)
- [25: Why keep the original document text in your database?](#25-why-keep-the-original-document-text-in-your-database)
- [26: What is hard wrapping and why should splitters ignore it?](#26-what-is-hard-wrapping-and-why-should-splitters-ignore-it)
- [27: How do you check the output of a chunker quickly?](#27-how-do-you-check-the-output-of-a-chunker-quickly)
- [28: Why set a minimum chunk size?](#28-why-set-a-minimum-chunk-size)
- [29: Why set a hard maximum chunk size even when the splitter has a target?](#29-why-set-a-hard-maximum-chunk-size-even-when-the-splitter-has-a-target)
- [30: Why add the document title to each chunk?](#30-why-add-the-document-title-to-each-chunk)
- [31: What is the difference between structural and semantic chunking?](#31-what-is-the-difference-between-structural-and-semantic-chunking)
- [32: Why does a splitter need a fallback when no separator fits?](#32-why-does-a-splitter-need-a-fallback-when-no-separator-fits)
- [33: How do you estimate the number of chunks a document produces?](#33-how-do-you-estimate-the-number-of-chunks-a-document-produces)
- [34: What is the embedding model's input limit and what happens when you exceed it?](#34-what-is-the-embedding-models-input-limit-and-what-happens-when-you-exceed-it)
- [35: Do all chunks need to be the same size?](#35-do-all-chunks-need-to-be-the-same-size)
- [36: What does an empty or whitespace-only chunk cost you?](#36-what-does-an-empty-or-whitespace-only-chunk-cost-you)
- [37: Why does a chunk boundary matter for retrieval?](#37-why-does-a-chunk-boundary-matter-for-retrieval)
- [38: What is boilerplate in a chunk and why does it hurt?](#38-what-is-boilerplate-in-a-chunk-and-why-does-it-hurt)
- [39: What is a chunk's source URL or file path used for?](#39-what-is-a-chunks-source-url-or-file-path-used-for)
- [40: What should you check first when the right text is indexed but not retrieved?](#40-what-should-you-check-first-when-the-right-text-is-indexed-but-not-retrieved)
- [41: Why is chunking part of the ingestion pipeline and not the query pipeline?](#41-why-is-chunking-part-of-the-ingestion-pipeline-and-not-the-query-pipeline)
- [42: Why store the language of a chunk?](#42-why-store-the-language-of-a-chunk)
- [43: What is a paragraph that is too long for one chunk?](#43-what-is-a-paragraph-that-is-too-long-for-one-chunk)
- [44: Why do bullet lists need care when chunking?](#44-why-do-bullet-lists-need-care-when-chunking)
- [45: What is a version field on a chunk used for?](#45-what-is-a-version-field-on-a-chunk-used-for)
- [46: Does chunking change the cost of embedding?](#46-does-chunking-change-the-cost-of-embedding)
- [47: Why embed chunks in batches?](#47-why-embed-chunks-in-batches)
- [48: What is the difference between chunking and indexing?](#48-what-is-the-difference-between-chunking-and-indexing)
- [49: What is the simplest chunker you could write in JavaScript?](#49-what-is-the-simplest-chunker-you-could-write-in-javascript)
- [50: Why test chunking on a sample before running it on the full corpus?](#50-why-test-chunking-on-a-sample-before-running-it-on-the-full-corpus)

### Moderate Questions (51-100)

- [51: How do Markdown headings guide chunking, and how do you keep a heading with its body?](#51-how-do-markdown-headings-guide-chunking-and-how-do-you-keep-a-heading-with-its-body)
- [52: How do you split a Markdown file by headings in Node.js?](#52-how-do-you-split-a-markdown-file-by-headings-in-nodejs)
- [53: What is a parent-child (small-to-big) retrieval setup?](#53-what-is-a-parent-child-small-to-big-retrieval-setup)
- [54: What is sentence-window retrieval?](#54-what-is-sentence-window-retrieval)
- [55: How do you chunk a PDF while keeping page numbers?](#55-how-do-you-chunk-a-pdf-while-keeping-page-numbers)
- [56: How do you handle tables: row-wise text or a Markdown table?](#56-how-do-you-handle-tables-row-wise-text-or-a-markdown-table)
- [57: How do you chunk HTML documentation pages?](#57-how-do-you-chunk-html-documentation-pages)
- [58: How do you chunk source code by functions?](#58-how-do-you-chunk-source-code-by-functions)
- [59: What is semantic chunking and how does it find breakpoints?](#59-what-is-semantic-chunking-and-how-does-it-find-breakpoints)
- [60: What does semantic chunking cost, and when is it worth it?](#60-what-does-semantic-chunking-cost-and-when-is-it-worth-it)
- [61: How do you choose the overlap size?](#61-how-do-you-choose-the-overlap-size)
- [62: How do you choose the chunk size with an evaluation set?](#62-how-do-you-choose-the-chunk-size-with-an-evaluation-set)
- [63: Which metrics show whether chunking hurts retrieval?](#63-which-metrics-show-whether-chunking-hurts-retrieval)
- [64: How do you build a small labeled evaluation set for chunking?](#64-how-do-you-build-a-small-labeled-evaluation-set-for-chunking)
- [65: How do you add context to chunks before embedding them?](#65-how-do-you-add-context-to-chunks-before-embedding-them)
- [66: How do chunk fields help with metadata filtering?](#66-how-do-chunk-fields-help-with-metadata-filtering)
- [67: How do you remove duplicate chunks across document versions?](#67-how-do-you-remove-duplicate-chunks-across-document-versions)
- [68: How do you update only the changed chunks when a document changes?](#68-how-do-you-update-only-the-changed-chunks-when-a-document-changes)
- [69: How do you handle code blocks and lists in Markdown when chunking?](#69-how-do-you-handle-code-blocks-and-lists-in-markdown-when-chunking)
- [70: How do you chunk text in languages without spaces, such as Japanese or Chinese?](#70-how-do-you-chunk-text-in-languages-without-spaces-such-as-japanese-or-chinese)
- [71: How do you chunk a spreadsheet or CSV file?](#71-how-do-you-chunk-a-spreadsheet-or-csv-file)
- [72: How do you chunk email threads or chat logs?](#72-how-do-you-chunk-email-threads-or-chat-logs)
- [73: How do you handle images and figures in a document?](#73-how-do-you-handle-images-and-figures-in-a-document)
- [74: How do you chunk transcripts with timestamps?](#74-how-do-you-chunk-transcripts-with-timestamps)
- [75: What should you do when the embedding model limit is lower than your chunk size?](#75-what-should-you-do-when-the-embedding-model-limit-is-lower-than-your-chunk-size)
- [76: How does chunk size affect top-k and the prompt budget?](#76-how-does-chunk-size-affect-top-k-and-the-prompt-budget)
- [77: How do chunk count and LLM cost relate?](#77-how-do-chunk-count-and-llm-cost-relate)
- [78: How do you split a section that is too long for one chunk?](#78-how-do-you-split-a-section-that-is-too-long-for-one-chunk)
- [79: How do you split by token count without cutting a word or a multi-byte character?](#79-how-do-you-split-by-token-count-without-cutting-a-word-or-a-multi-byte-character)
- [80: How do you handle a chunk that spans two PDF pages?](#80-how-do-you-handle-a-chunk-that-spans-two-pdf-pages)
- [81: How do you chunk API reference documentation?](#81-how-do-you-chunk-api-reference-documentation)
- [82: How do you chunk legal contracts?](#82-how-do-you-chunk-legal-contracts)
- [83: What is a chunk summary and when do you store one?](#83-what-is-a-chunk-summary-and-when-do-you-store-one)
- [84: How should chunking differ for question answering and for summarization?](#84-how-should-chunking-differ-for-question-answering-and-for-summarization)
- [85: How does chunking interact with reranking?](#85-how-does-chunking-interact-with-reranking)
- [86: Why can many chunks from one document waste the context, and how do you fix it?](#86-why-can-many-chunks-from-one-document-waste-the-context-and-how-do-you-fix-it)
- [87: How do you write a unit test for a chunker?](#87-how-do-you-write-a-unit-test-for-a-chunker)
- [88: How do you check chunk offsets against the source text?](#88-how-do-you-check-chunk-offsets-against-the-source-text)
- [89: How do you chunk a large file in Node.js without loading it all into memory?](#89-how-do-you-chunk-a-large-file-in-nodejs-without-loading-it-all-into-memory)
- [90: How do you parallelize chunking across many documents?](#90-how-do-you-parallelize-chunking-across-many-documents)
- [91: Should you redact sensitive data before chunking?](#91-should-you-redact-sensitive-data-before-chunking)
- [92: How do you keep citations accurate when a model rewrites chunk text?](#92-how-do-you-keep-citations-accurate-when-a-model-rewrites-chunk-text)
- [93: Why must negations and conditions stay in the same chunk as their claim?](#93-why-must-negations-and-conditions-stay-in-the-same-chunk-as-their-claim)
- [94: How do you chunk versioned documentation?](#94-how-do-you-chunk-versioned-documentation)
- [95: How do you handle chunks that begin with a pronoun or a reference such as "this" or "it"?](#95-how-do-you-handle-chunks-that-begin-with-a-pronoun-or-a-reference-such-as-this-or-it)
- [96: When should you use a library splitter and when should you write your own?](#96-when-should-you-use-a-library-splitter-and-when-should-you-write-your-own)
- [97: How do you chunk a knowledge base made of many short entries?](#97-how-do-you-chunk-a-knowledge-base-made-of-many-short-entries)
- [98: How do you merge small adjacent chunks?](#98-how-do-you-merge-small-adjacent-chunks)
- [99: How do you debug a wrong answer that traces back to chunking?](#99-how-do-you-debug-a-wrong-answer-that-traces-back-to-chunking)
- [100: What are common chunking mistakes in production RAG systems?](#100-what-are-common-chunking-mistakes-in-production-rag-systems)

### Advanced Questions (101-150)

- [101: Why does the best chunk size depend on the embedding model?](#101-why-does-the-best-chunk-size-depend-on-the-embedding-model)
- [102: What is contextual retrieval, and what does it cost?](#102-what-is-contextual-retrieval-and-what-does-it-cost)
- [103: What is late chunking, and what does it need from the model?](#103-what-is-late-chunking-and-what-does-it-need-from-the-model)
- [104: What is proposition-based chunking, and what are its trade-offs?](#104-what-is-proposition-based-chunking-and-what-are-its-trade-offs)
- [105: How does hierarchical summary indexing relate to chunking?](#105-how-does-hierarchical-summary-indexing-relate-to-chunking)
- [106: How does retrieving small chunks and expanding to the parent work at query time?](#106-how-does-retrieving-small-chunks-and-expanding-to-the-parent-work-at-query-time)
- [107: What are the risks of using an LLM to decide chunk boundaries?](#107-what-are-the-risks-of-using-an-llm-to-decide-chunk-boundaries)
- [108: How do you verify that no text is lost at chunk boundaries?](#108-how-do-you-verify-that-no-text-is-lost-at-chunk-boundaries)
- [109: How do you design chunk IDs so that re-ingestion is idempotent?](#109-how-do-you-design-chunk-ids-so-that-re-ingestion-is-idempotent)
- [110: What is content-defined chunking, and why does it help incremental updates?](#110-what-is-content-defined-chunking-and-why-does-it-help-incremental-updates)
- [111: Why does a small insert at the top of a document cause a full re-embed with fixed-size chunks?](#111-why-does-a-small-insert-at-the-top-of-a-document-cause-a-full-re-embed-with-fixed-size-chunks)
- [112: How can the tokenizer of the embedding model and the tokenizer of the LLM differ, and why does that matter for chunking?](#112-how-can-the-tokenizer-of-the-embedding-model-and-the-tokenizer-of-the-llm-differ-and-why-does-that-matter-for-chunking)
- [113: What do you do when a document is longer than any single embedding input?](#113-what-do-you-do-when-a-document-is-longer-than-any-single-embedding-input)
- [114: How do you evaluate chunking across a corpus of one million documents?](#114-how-do-you-evaluate-chunking-across-a-corpus-of-one-million-documents)
- [115: How do you choose a chunking strategy per document type with a router?](#115-how-do-you-choose-a-chunking-strategy-per-document-type-with-a-router)
- [116: How does chunking affect prompt injection risk from retrieved content?](#116-how-does-chunking-affect-prompt-injection-risk-from-retrieved-content)
- [117: How do you handle access control at the chunk level?](#117-how-do-you-handle-access-control-at-the-chunk-level)
- [118: How does chunking interact with multi-tenant isolation?](#118-how-does-chunking-interact-with-multi-tenant-isolation)
- [119: How do you store offsets so the UI can highlight the exact citation?](#119-how-do-you-store-offsets-so-the-ui-can-highlight-the-exact-citation)
- [120: What changes for multi-vector models such as ColBERT when you chunk documents?](#120-what-changes-for-multi-vector-models-such-as-colbert-when-you-chunk-documents)
- [121: What is the "lost in the middle" effect, and how does it affect chunk order?](#121-what-is-the-lost-in-the-middle-effect-and-how-does-it-affect-chunk-order)
- [122: How do you remove near-duplicate chunks at scale?](#122-how-do-you-remove-near-duplicate-chunks-at-scale)
- [123: How do you write a sliding-window chunker that respects token boundaries and UTF-8?](#123-how-do-you-write-a-sliding-window-chunker-that-respects-token-boundaries-and-utf-8)
- [124: How do you choose overlap based on the length of answers in your data?](#124-how-do-you-choose-overlap-based-on-the-length-of-answers-in-your-data)
- [125: How do you handle a question whose answer is spread across distant sections?](#125-how-do-you-handle-a-question-whose-answer-is-spread-across-distant-sections)
- [126: How do you compare two chunking strategies statistically?](#126-how-do-you-compare-two-chunking-strategies-statistically)
- [127: How do you estimate the cost of a chunking strategy?](#127-how-do-you-estimate-the-cost-of-a-chunking-strategy)
- [128: How does chunk count affect the vector index?](#128-how-does-chunk-count-affect-the-vector-index)
- [129: How do you chunk documents with multi-column layouts, footnotes and sidebars?](#129-how-do-you-chunk-documents-with-multi-column-layouts-footnotes-and-sidebars)
- [130: How do you handle OCR errors near chunk boundaries?](#130-how-do-you-handle-ocr-errors-near-chunk-boundaries)
- [131: What are the trade-offs between flat chunks and a graph of entities?](#131-what-are-the-trade-offs-between-flat-chunks-and-a-graph-of-entities)
- [132: How would you chunk conversation memory for an agent?](#132-how-would-you-chunk-conversation-memory-for-an-agent)
- [133: How do you make chunking deterministic so an index can be rebuilt the same way?](#133-how-do-you-make-chunking-deterministic-so-an-index-can-be-rebuilt-the-same-way)
- [134: How do you detect drift when a chunking library changes its behavior?](#134-how-do-you-detect-drift-when-a-chunking-library-changes-its-behavior)
- [135: Scenario: how would you chunk a clinical guideline PDF with many tables and numbered recommendations?](#135-scenario-how-would-you-chunk-a-clinical-guideline-pdf-with-many-tables-and-numbered-recommendations)
- [136: Scenario: how would you chunk a codebase for question answering?](#136-scenario-how-would-you-chunk-a-codebase-for-question-answering)
- [137: Scenario: how would you chunk support tickets with long threads?](#137-scenario-how-would-you-chunk-support-tickets-with-long-threads)
- [138: How do the chunk size and the reranker's input limit fit together?](#138-how-do-the-chunk-size-and-the-rerankers-input-limit-fit-together)
- [139: Is chunking still needed when the model has a very large context window?](#139-is-chunking-still-needed-when-the-model-has-a-very-large-context-window)
- [140: What is the risk of tuning chunking on a small evaluation set?](#140-what-is-the-risk-of-tuning-chunking-on-a-small-evaluation-set)
- [141: How do you run chunking in a streaming ingestion pipeline with backpressure?](#141-how-do-you-run-chunking-in-a-streaming-ingestion-pipeline-with-backpressure)
- [142: How would you model chunks for documents that mix text, tables and images?](#142-how-would-you-model-chunks-for-documents-that-mix-text-tables-and-images)
- [143: How does chunking interact with BM25 and keyword search?](#143-how-does-chunking-interact-with-bm25-and-keyword-search)
- [144: How do you handle a rare term split across a chunk boundary for keyword search?](#144-how-do-you-handle-a-rare-term-split-across-a-chunk-boundary-for-keyword-search)
- [145: Why can very small chunks hurt dense retrieval even when the text is clean?](#145-why-can-very-small-chunks-hurt-dense-retrieval-even-when-the-text-is-clean)
- [146: How would you set a chunking strategy for a knowledge base that changes every minute?](#146-how-would-you-set-a-chunking-strategy-for-a-knowledge-base-that-changes-every-minute)
- [147: How do you move from fixed-size chunks to structure-aware chunks without downtime?](#147-how-do-you-move-from-fixed-size-chunks-to-structure-aware-chunks-without-downtime)
- [148: How do you explain a chunking decision to a stakeholder who wants a simple answer?](#148-how-do-you-explain-a-chunking-decision-to-a-stakeholder-who-wants-a-simple-answer)
- [149: How do you detect a question and its answer split across two chunks?](#149-how-do-you-detect-a-question-and-its-answer-split-across-two-chunks)
- [150: What open problems remain in chunking, and how would you approach them?](#150-what-open-problems-remain-in-chunking-and-how-would-you-approach-them)

---

# Easy Questions (1-50)

## 1: What is chunking in a RAG system?

Chunking means splitting source documents into smaller pieces before they are embedded and indexed. At query time, the retriever returns the chunks that match the question, and only those go into the prompt. Chunk quality sets a limit on retrieval quality, because the model can never answer from text that was cut badly or never indexed.

## 2: Why does chunk size affect retrieval quality?

Small chunks give precise matches, but they can lose the surrounding context that makes a sentence understandable. Large chunks keep context, but one embedding has to represent many topics, so its similarity score becomes less specific. Large chunks also use more of the prompt budget for each hit.

## 3: Should chunk size be measured in characters or tokens?

Tokens are the better choice when the limit is a model limit, because embedding models and LLMs count tokens, not characters. Characters are simpler and fine for a first version. For English, a rough guide is about four characters per token, but the ratio changes with language and with code.

## 4: Why does a fixed-size character splitter cut in bad places?

A splitter that slices every N characters does not know about words, sentences or code blocks. It can cut a word in half, separate a question from its answer, or split a function body from its signature.

```js
function splitByCharacters(text, size) {
  const chunks = [];
  for (let i = 0; i < text.length; i += size) {
    chunks.push(text.slice(i, i + size));
  }
  return chunks;
}
```

## 5: Why are paragraph and heading boundaries better split points than fixed offsets?

Authors use paragraphs and headings to group related ideas, so a boundary there usually means the topic changes. A chunk that ends at a heading or a blank line tends to hold one idea, which gives the embedding a cleaner meaning. Splitting at these points is a cheap way to improve chunks without any model calls.

## 6: How do you split text into sentences in Node.js?

Node.js has `Intl.Segmenter` built in, which handles sentence boundaries for many languages without a regular expression. It is a good default for sentence-based chunking.

```js
function splitSentences(text, locale = "en") {
  const segmenter = new Intl.Segmenter(locale, { granularity: "sentence" });
  return [...segmenter.segment(text)]
    .map((part) => part.segment.trim())
    .filter(Boolean);
}
```

## 7: How do you use RecursiveCharacterTextSplitter from LangChain in JavaScript?

Install `@langchain/textsplitters`, create the splitter with a target size and an overlap, then call `splitText`. The splitter tries to split on larger separators first, so it keeps paragraphs whole when it can.

```js
import { RecursiveCharacterTextSplitter } from "@langchain/textsplitters";

const splitter = new RecursiveCharacterTextSplitter({
  chunkSize: 1000,
  chunkOverlap: 200,
});

const chunks = await splitter.splitText(documentText);
```

## 8: What does chunkSize measure in LangChain's splitter by default?

By default, `chunkSize` counts characters, because the default length function is the string length. To count tokens instead, pass a `lengthFunction` that returns the token count. Without this, the chunks may be well under the token limit you care about, or well over it for dense text.

## 9: How do you count tokens in Node.js?

The `js-tiktoken` package implements the OpenAI tokenizers in pure JavaScript. The `cl100k_base` encoding is the one used by `text-embedding-3-small`, so it is a good choice when you check chunk sizes for that model.

```js
import { getEncoding } from "js-tiktoken";

const encoding = getEncoding("cl100k_base");
const tokenCount = encoding.encode("Chunking splits long documents.").length;
console.log(tokenCount);
```

## 10: What is a Markdown-aware splitter?

A Markdown-aware splitter reads the heading levels (`#`, `##`, and so on) and uses them as boundaries. It can also keep code fences and lists together. Documentation sites, wikis and README files are common sources where this works much better than plain character splitting.

## 11: Why should a chunk make sense on its own?

A retriever returns chunks one at a time, and the model may see only that piece. If a chunk says "This is the default value" without naming the setting, nobody can use it. Good chunks name their subject, or carry a heading that names it.

## 12: What is an orphan chunk?

An orphan chunk is a piece of text that depends on text in another chunk. Examples are a chunk that starts with "See the table above" or a chunk that holds only the second half of a sentence. Orphans are a common cause of answers that sound right but cite the wrong context.

## 13: Why do tables break naive splitters?

A table is a grid, and a splitter that counts lines or characters can cut it between rows. The header row then ends up in one chunk, and the data rows in another, so the values lose their column names. Tables usually need their own handling, such as keeping the header with each group of rows.

## 14: Why does code need a different splitter than prose?

Code has its own structure: functions, classes and blocks. Splitting on blank lines or sentence endings can cut a function in half, which makes both halves hard to search and understand. Code splitters use the syntax tree or language-aware separators, such as `class` and `function` keywords, to find better boundaries.

## 15: What is a heading path and why attach it to chunks?

A heading path is the list of headings above a chunk, for example `Install > Requirements > Node version`. Storing it lets you show the section in the answer, filter by section, and add it to the text you embed. It gives the chunk context that the chunk text alone may not have.

## 16: What is the difference between the text you store and the text you embed?

The text you embed does not have to be the same as the text you show to the user. A common pattern is to embed the heading path plus the chunk body, while storing and displaying only the body with its source link. This lets the embedding carry context without repeating it in every answer.

## 17: Why should each chunk store its position in the source document?

The position lets you rebuild the original order of the document, find the neighbors of a chunk, and re-index only the changed part later. A chunk index inside its document, such as 0, 1, 2, is the simplest form of this.

## 18: What are character offsets used for?

Character offsets (start and end positions in the original text) let you highlight the exact span in the source document. They are useful for citations in a UI, and for checking that a chunk really came from where you think it did. Store them when the source text is kept unchanged.

## 19: Why do chunks need stable IDs?

Stable IDs let you update or delete a chunk without rebuilding the whole index. If IDs change on each run, the old rows stay in the database and the index fills with duplicates. A common approach is to build the ID from the document ID, the chunk index and a hash of the content.

## 20: What is a document ID and how does it relate to chunk IDs?

A document ID identifies the whole source item, such as a file path, a URL or a database row. Chunk IDs are usually built from it, so you can find and delete every chunk for one document in a single query. Keep the document ID stable across updates even when the content changes.

## 21: What happens to the index when you change the chunk size?

The chunk boundaries move, so every chunk must be created again and every chunk must be embedded again. Old vectors cannot be reused because their text is different. Plan chunk size changes as a full re-index, and keep the old index until the new one passes your evaluation.

## 22: What columns does a chunks table in Postgres need for RAG?

A chunks table usually needs an ID, a link to the document, the chunk index, the text, the heading path, offsets, a content hash and the embedding. The embedding column needs the `pgvector` extension. The content hash lets you skip re-embedding when a chunk has not changed.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE chunks (
  id text PRIMARY KEY,
  document_id text NOT NULL,
  chunk_index integer NOT NULL,
  heading_path text,
  content text NOT NULL,
  start_offset integer,
  end_offset integer,
  content_hash text NOT NULL,
  embedding vector(1536)
);
```

## 23: What is a good chunk for a FAQ page?

For a FAQ, one question and its answer is usually the right chunk. Splitting by length can separate a question from its answer, and that makes retrieval hard. Keeping each pair together gives the retriever a unit that matches how users ask questions.

## 24: What is a good chunk for a JSON array of records?

Usually one record per chunk, with the field names kept in the text. A chunk made of many records mixes unrelated items, and a chunk made of part of one record loses fields. Keep each record whole when it fits, and add the record's key fields as text so the embedding has something to match.

## 25: Why keep the original document text in your database?

Chunks are derived data, and you will want to re-chunk later with a new strategy. If you only keep chunks, you must fetch the source again, which may be slow or no longer available. Keeping the source also lets you show full context in the UI and audit what the model saw.

## 26: What is hard wrapping and why should splitters ignore it?

Hard wrapping is when a text file breaks lines at a fixed width, such as 72 characters, even in the middle of a sentence. A splitter that treats every newline as a boundary will cut sentences in odd places. Join the wrapped lines back into paragraphs before splitting, or split on blank lines only.

## 27: How do you check the output of a chunker quickly?

Print the number of chunks, the minimum, median and maximum length, and a few chunks from the start, middle and end of a document. Look for chunks that are empty, tiny, or cut in the middle of a word. This check takes a few minutes and catches most setup mistakes.

```js
const lengths = chunks.map((c) => c.length).sort((a, b) => a - b);
console.log({
  count: chunks.length,
  min: lengths[0],
  median: lengths[Math.floor(lengths.length / 2)],
  max: lengths[lengths.length - 1],
});
```

## 28: Why set a minimum chunk size?

Very short chunks, such as a single line or a stray heading, carry too little meaning to embed well. They often match many queries weakly and crowd out better results. A minimum size lets you merge tiny pieces into a neighbor.

## 29: Why set a hard maximum chunk size even when the splitter has a target?

A splitter's target size is a goal, and some input can still produce a piece that is much bigger, such as a long paragraph with no breaks. A hard maximum protects the embedding model's input limit and keeps cost and prompt size predictable. Enforce it with a final check after splitting.

## 30: Why add the document title to each chunk?

A chunk from the middle of a long document may use words like "the plan" or "this policy" without naming the document. Adding the title to the text that gets embedded gives the embedding the subject. It is a cheap change with a clear benefit for multi-document corpora.

## 31: What is the difference between structural and semantic chunking?

Structural chunking uses the document's own layout, such as headings, paragraphs and list items, to choose boundaries. Semantic chunking uses meaning, usually by comparing embeddings of neighboring sentences, to find where the topic changes. Structural methods are cheap and predictable, and semantic methods cost more but can handle text without clear structure.

## 32: Why does a splitter need a fallback when no separator fits?

Some text has no paragraph, line or space breaks, such as a long base64 string or a minified JavaScript file. Without a fallback, the splitter cannot make the chunk smaller. The last separator in a recursive splitter is usually an empty string, which allows a split between any two characters as a final resort.

## 33: How do you estimate the number of chunks a document produces?

For a sliding window with a size and an overlap, the count is about `ceil((length - overlap) / (size - overlap))`. For example, a 10,000 character document with 1,000 character chunks and 200 character overlap gives `ceil(9800 / 800)`, which is 13 chunks. Use the estimate for budgeting, and count the real output for exact numbers.

## 34: What is the embedding model's input limit and what happens when you exceed it?

Each embedding model has a maximum input length, measured in tokens. For OpenAI's `text-embedding-3-small`, the limit is 8191 tokens with the `cl100k_base` tokenizer. If a request sends more, the API returns an error, so chunks must stay under the limit with some margin.

## 35: Do all chunks need to be the same size?

No. Fixed sizes are easy to reason about, but real documents have natural boundaries of different lengths. Chunks with a target size and a maximum limit, and that respect structure, are usually better than strict equal sizes. Equal sizes matter more for batch jobs and cost estimates.

## 36: What does an empty or whitespace-only chunk cost you?

It costs an embedding call and a database row, and it can match queries by accident after the embedding model turns whitespace into a vector. Filter empty and whitespace-only chunks before embedding. The filter is a one-line check and avoids confusing results.

## 37: Why does a chunk boundary matter for retrieval?

Where a boundary falls decides which words end up together in one embedding. If the boundary separates a term from its definition, neither chunk fully matches the question. Good boundaries keep related sentences together, which is why evaluation on real questions is the best check.

## 38: What is boilerplate in a chunk and why does it hurt?

Boilerplate is text that repeats on every page, such as navigation menus, footers, cookie banners and "last updated" lines. When it is embedded, many chunks look similar, so the retriever returns boilerplate instead of content. Remove it before chunking when you can, or use the HTML structure to skip those elements.

## 39: What is a chunk's source URL or file path used for?

It lets the UI link the answer back to the original page, and lets you rebuild a chunk when the source changes. It is also a natural field for filtering, such as "only search the API docs folder". Store the canonical form of the path or URL, not a temporary one.

## 40: What should you check first when the right text is indexed but not retrieved?

Check the chunk text first: confirm the answer sentence is in one chunk and not split across two. Then check the query and the top-k value, and whether metadata filters hide the chunk. Chunking problems often look like retrieval problems, so start with the chunk itself.

## 41: Why is chunking part of the ingestion pipeline and not the query pipeline?

Chunking runs once per document, when it is added or changed, so its cost is paid ahead of time. The query pipeline only looks up the stored chunks and their vectors. Moving chunking to query time would repeat the work on every request and make latency unpredictable.

## 42: Why store the language of a chunk?

A multilingual corpus may need different splitting rules, such as word boundaries for Japanese or Thai, and a language filter helps when users only want results in one language. The language also helps choose the sentence segmenter. Set it at ingestion, when the document is still known.

## 43: What is a paragraph that is too long for one chunk?

A paragraph longer than the maximum chunk size must be split further. The usual approach is to split by sentences, then group sentences up to the limit, with a small overlap. A single sentence that is still too long is split by words or characters as a last step.

## 44: Why do bullet lists need care when chunking?

A list often has a lead-in sentence, such as "The limits are:", followed by items that depend on it. If the list is split, the items lose their meaning. Keep the lead-in with the list, and keep short lists whole when they fit.

## 45: What is a version field on a chunk used for?

The version field records which document version a chunk came from, such as a release number or a content hash of the source. It lets you filter results to one version, such as docs for version 3, and remove old chunks after a release. Without it, old and new text can be mixed in the same answer.

## 46: Does chunking change the cost of embedding?

Yes. Overlap means the same text is embedded more than once, so a 20 percent overlap raises the number of embedded tokens by roughly the same share. Very small chunks also add per-request overhead. Estimate the total tokens to embed before you choose a strategy, not after.

## 47: Why embed chunks in batches?

The embeddings endpoint accepts an array of inputs, so one request can carry many chunks. Batching cuts the number of HTTP calls and speeds up large jobs. Keep each batch under the API's limits on input count and total tokens.

```js
import OpenAI from "openai";

const client = new OpenAI();

async function embedChunks(texts, batchSize = 100) {
  const vectors = [];
  for (let i = 0; i < texts.length; i += batchSize) {
    const batch = texts.slice(i, i + batchSize);
    const res = await client.embeddings.create({
      model: "text-embedding-3-small",
      input: batch,
    });
    vectors.push(...res.data.map((item) => item.embedding));
  }
  return vectors;
}
```

## 48: What is the difference between chunking and indexing?

Chunking decides the pieces of text. Indexing stores those pieces in a structure that supports search, such as a vector index, a keyword index or both. You can change one without the other, but a new chunking strategy always needs a new index.

## 49: What is the simplest chunker you could write in JavaScript?

The simplest useful chunker splits on blank lines, which separates paragraphs. It is a good baseline to compare against more complex methods. Keep it as the baseline in your evaluation, because a fancy strategy should beat it.

```js
const chunks = text
  .split(/\n\s*\n/)
  .map((paragraph) => paragraph.trim())
  .filter(Boolean);
```

## 50: Why test chunking on a sample before running it on the full corpus?

A full run may cost real money and take hours, and a bad strategy will produce bad vectors for every document. A sample of a few hundred documents, with a few known questions, shows problems early. Fix the strategy on the sample, then run the full job once.

# Moderate Questions (51-100)

## 51: How do Markdown headings guide chunking, and how do you keep a heading with its body?

Each heading starts a new section, so a section is a natural chunk. If a section is too long, split it inside the section and repeat the heading path on every piece. A heading alone should never be a chunk, because it has no content to match a question.

## 52: How do you split a Markdown file by headings in Node.js?

A simple line loop works well for most docs. Track the current heading path, start a new chunk at each heading, and skip `#` lines that are inside code fences. Code fences matter because a shell comment such as `# install` looks like a heading.

```js
function splitMarkdownByHeadings(markdown) {
  const chunks = [];
  const path = [];
  let current = { headingPath: "", lines: [] };
  let inFence = false;

  for (const line of markdown.split("\n")) {
    if (line.trim().startsWith("`".repeat(3))) inFence = !inFence;
    const match = !inFence && line.match(/^(#{1,6})\s+(.*)$/);
    if (match) {
      if (current.lines.join("\n").trim()) chunks.push(current);
      const level = match[1].length;
      path.length = level - 1;
      path[level - 1] = match[2].trim();
      current = { headingPath: path.join(" > "), lines: [line] };
    } else {
      current.lines.push(line);
    }
  }
  if (current.lines.join("\n").trim()) chunks.push(current);
  return chunks.map((c) => ({
    headingPath: c.headingPath,
    text: c.lines.join("\n").trim(),
  }));
}
```

## 53: What is a parent-child (small-to-big) retrieval setup?

You index small child chunks for precise matching, and each child points to a larger parent chunk or section. At query time, the search finds children, then the app sends their parents to the model. This keeps the precision of small chunks and the context of large ones.

## 54: What is sentence-window retrieval?

Each sentence is indexed on its own, and each record also stores a window of the sentences around it. The search matches on a single sentence, then the prompt gets the surrounding window. It works well for dense text where one sentence holds the answer.

## 55: How do you chunk a PDF while keeping page numbers?

Extract text one page at a time, so each piece of text knows its page. Split inside each page, and store the page number, and the page range if a chunk crosses a page break. Page numbers let users check the source, which matters for manuals and reports.

## 56: How do you handle tables: row-wise text or a Markdown table?

Two common options: convert each row into a sentence-like line that repeats the header names, or keep the whole table as Markdown when it is small. The row approach works well for large tables with many rows, because each row can match a question on its own. Keep tables that are small and read as a unit whole.

```js
function rowsToText(headers, rows) {
  return rows.map((row) => headers.map((h, i) => `${h}: ${row[i]}`).join("; "));
}

rowsToText(
  ["Plan", "Price"],
  [
    ["Basic", "10"],
    ["Pro", "25"],
  ],
);
// ["Plan: Basic; Price: 10", "Plan: Pro; Price: 25"]
```

## 57: How do you chunk HTML documentation pages?

Parse the HTML with a DOM library such as cheerio or jsdom, remove navigation, sidebars and scripts, then walk the headings and their content. Use the heading tags as boundaries, and keep the page title and URL on each chunk. Converting the whole page to text first loses the structure you need.

## 58: How do you chunk source code by functions?

Parse the file into a syntax tree and take each top-level function, class or method as a chunk. Attach the file path, the import lines the function uses, and its name to the chunk text. For JavaScript, `@babel/parser` can do this, and tree-sitter covers many languages.

## 59: What is semantic chunking and how does it find breakpoints?

Semantic chunking splits sentences, embeds each one, and compares neighboring sentences. Where the similarity drops sharply, the topic has probably changed, so a boundary goes there. The breakpoint rule is often a percentile threshold over all the similarity drops in a document.

## 60: What does semantic chunking cost, and when is it worth it?

It embeds every sentence once for the boundary search and then again for the final chunks, so ingestion cost and time rise. It is worth testing for long, loosely structured text, such as transcripts or essays with no headings. For clean Markdown docs, a structural splitter usually does as well at much lower cost.

## 61: How do you choose the overlap size?

A common starting point is 10 to 20 percent of the chunk size, which covers a sentence or two at each boundary. Larger overlap helps when answers cross boundaries, but it adds duplicate text, cost and near-duplicate results. Pick the value with an evaluation set, not by habit.

## 62: How do you choose the chunk size with an evaluation set?

Build a set of real questions with the source chunk or span that answers each one. Try three or four sizes, index each one, and measure how often the right chunk appears in the top results. Pick the size that gives the best retrieval quality at a cost you can afford.

## 63: Which metrics show whether chunking hurts retrieval?

Hit rate at k asks whether any correct chunk is in the top k results. Recall at k measures the share of the correct chunks that appear, which matters when an answer spans several chunks. Mean reciprocal rank and nDCG show how high the correct chunk ranks, which matters when the prompt only holds a few chunks.

## 64: How do you build a small labeled evaluation set for chunking?

Pick a few hundred real questions from logs or support tickets, and for each, record the document and the exact text span that answers it. Include some questions that need two separate spans. Keep the set fixed across experiments so the numbers are comparable.

## 65: How do you add context to chunks before embedding them?

Prefix each chunk with its document title and heading path, and embed the combined text. Store the original chunk text separately so you can show it without the prefix. Keep the prefix short, since it counts toward the embedding input limit.

```js
function embeddingInput(chunk) {
  return `${chunk.documentTitle}\n${chunk.headingPath}\n\n${chunk.text}`;
}
```

## 66: How do chunk fields help with metadata filtering?

Fields such as product, version, language or access group let the query run a filter before or during the vector search. A question about version 3 can ignore chunks from version 2 without relying on the embedding to tell them apart. Filters only work when the fields are set at ingestion.

```sql
SELECT id, content
FROM chunks
WHERE product = $1 AND version = $2
ORDER BY embedding <=> $3
LIMIT 5;
```

## 67: How do you remove duplicate chunks across document versions?

Hash the normalized chunk text and skip embedding when the hash already exists for that document. Duplicates often come from copied sections, mirrored pages or a file that was re-exported without changes. Dedupe at ingestion, and also at query time when two results have the same hash.

## 68: How do you update only the changed chunks when a document changes?

Chunk the new version, compare each chunk's content hash with the stored hashes, and embed only the new ones. Delete chunks whose hashes no longer appear. This keeps cost low for small edits, but it only works if chunk boundaries do not move much, which is a reason to prefer structure-based boundaries.

## 69: How do you handle code blocks and lists in Markdown when chunking?

Treat a fenced code block as an indivisible unit when it fits, so the code and its explanation stay together. Keep a list with its lead-in sentence when the list is short. Split long code blocks by blank lines or by function, and repeat the heading path on each piece.

## 70: How do you chunk text in languages without spaces, such as Japanese or Chinese?

Use `Intl.Segmenter` with `granularity: "word"` for the target language to find word boundaries, then group words into chunks. A splitter that uses spaces will return one giant chunk for these languages. Measure chunk size in tokens, because character counts are misleading for CJK text.

```js
const segmenter = new Intl.Segmenter("ja", { granularity: "word" });
const words = [...segmenter.segment(text)]
  .filter((part) => part.isWordLike)
  .map((part) => part.segment);
```

## 71: How do you chunk a spreadsheet or CSV file?

Use the header row as field names and make one chunk per row or per small group of rows, with the field names in the text. A chunk should stay under the size limit, so very wide rows may need to be split across chunks with the key column repeated. Keep the sheet name and file name as metadata.

## 72: How do you chunk email threads or chat logs?

Remove quoted replies and signatures first, since they repeat earlier messages. Group messages by thread, and split long threads into windows of consecutive messages that keep the speakers and timestamps. Each chunk should include the subject or channel name so it is easy to find later.

## 73: How do you handle images and figures in a document?

Images have no text for the embedding model, so chunk their captions, alt text and nearby paragraphs. Store a reference to the image file in the chunk metadata so the UI can show it. For diagrams with important labels, a vision model or OCR can produce text that is then chunked like any other text.

## 74: How do you chunk transcripts with timestamps?

Group consecutive speaker turns into windows of about a minute or a set token count, and keep the start and end times as metadata. The timestamps let the UI link to the exact moment in the recording. Split on speaker changes when the speaker name matters for the question.

## 75: What should you do when the embedding model limit is lower than your chunk size?

Choose the chunk size from the model limit, not the other way around. If the model accepts 512 tokens and your chunks are 1,000, the input is truncated or rejected, and the end of each chunk is never embedded. Count tokens with the same tokenizer as the model and set a hard maximum below its limit.

## 76: How does chunk size affect top-k and the prompt budget?

If each chunk is 1,000 tokens and you retrieve 5 of them, the context is about 5,000 tokens before the question and instructions are added. Smaller chunks let you retrieve more of them in the same budget, but each one carries less context. The product of chunk size and top-k is a useful number to track.

## 77: How do chunk count and LLM cost relate?

Model input cost grows with the tokens you send, not with the number of chunks in the index. So the relevant number is the chunk tokens per answer, multiplied by the number of chunks you send. A smaller chunk size with the same top-k sends fewer tokens, and that lowers cost per request.

## 78: How do you split a section that is too long for one chunk?

Split it at the largest separator that fits, such as paragraphs, then sentences if needed. Keep the same heading path on each piece, and add a small overlap so a sentence at the edge is not lost. Number the pieces inside the section so you can see the order later.

## 79: How do you split by token count without cutting a word or a multi-byte character?

Encode the text to tokens, split the token array into windows, and decode each window back to a string. A window edge can fall inside a multi-byte character, so the decoded text may contain a replacement character at its ends. Check for that, trim the edges, or move the edge to a token that decodes cleanly before you store the chunk.

```js
import { getEncoding } from "js-tiktoken";

function splitByTokens(text, maxTokens, overlapTokens) {
  const encoding = getEncoding("cl100k_base");
  const tokens = encoding.encode(text);
  const chunks = [];
  const step = maxTokens - overlapTokens;
  for (let start = 0; start < tokens.length; start += step) {
    const window = tokens.slice(start, start + maxTokens);
    chunks.push(encoding.decode(window));
    if (start + maxTokens >= tokens.length) break;
  }
  return chunks;
}
```

## 80: How do you handle a chunk that spans two PDF pages?

Store the first and last page of the chunk, not just one page number. When citing, show both pages, or the page where the chunk starts. A single page number would send the user to the wrong place for half of the text.

## 81: How do you chunk API reference documentation?

One endpoint, function or class per chunk works well, with the signature, parameters, return value and an example kept together. Put the method name and the path in the heading path, so exact lookups by name also match. Keep long examples in their own chunks when they would push the reference text past the size limit.

## 82: How do you chunk legal contracts?

Use the numbered clauses and sub-clauses as boundaries, and keep each clause with its number, since the number is often the citation. Attach defined terms or a glossary as a separate chunk, and mention the defined term in a clause when it is used. Cross-references such as "subject to Section 4.2" need the target clause to be retrievable too.

## 83: What is a chunk summary and when do you store one?

A chunk summary is a short description of a chunk, generated by a model and stored as extra text to embed or to show in results. It helps when chunks are dense or use jargon that the raw text does not explain. It costs a model call per chunk, so use it when the quality gain is clear in your evaluation.

## 84: How should chunking differ for question answering and for summarization?

Question answering needs small, precise chunks, because the answer is usually one fact. Summarization needs larger units or a map-reduce approach over sections, because the summary depends on the overall structure. Using one strategy for both often gives weak results for one of them.

## 85: How does chunking interact with reranking?

Retrieval often pulls 20 to 50 chunks and a reranker scores each one against the question. The reranker has its own input limit, so chunks must fit it along with the question. Chunks that are too large can be truncated before the reranker sees the key sentence.

## 86: Why can many chunks from one document waste the context, and how do you fix it?

If the top results all come from one long document, the prompt may hold near-duplicate text and miss other sources. Limit the number of chunks per document, such as two or three, before building the prompt. Diversity rules like this often improve answers more than a better embedding model does.

```js
function capPerDocument(results, maxPerDocument = 2, limit = 5) {
  const counts = new Map();
  const picked = [];
  for (const result of results) {
    const n = counts.get(result.documentId) ?? 0;
    if (n >= maxPerDocument) continue;
    counts.set(result.documentId, n + 1);
    picked.push(result);
    if (picked.length === limit) break;
  }
  return picked;
}
```

## 87: How do you write a unit test for a chunker?

Use the built-in `node:test` runner and `node:assert`. Test the things that break silently, such as no chunk exceeds the maximum size, no chunk is empty, the overlap is correct, and the offsets point at the right text. Add a test with a Markdown file that has code fences containing `#` lines.

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { RecursiveCharacterTextSplitter } from "@langchain/textsplitters";

test("no chunk exceeds the size limit", async () => {
  const splitter = new RecursiveCharacterTextSplitter({
    chunkSize: 200,
    chunkOverlap: 20,
  });
  const text = "Sentence number one. ".repeat(200);
  const chunks = await splitter.splitText(text);
  assert.ok(chunks.length > 1);
  for (const chunk of chunks) assert.ok(chunk.length <= 200);
});
```

## 88: How do you check chunk offsets against the source text?

For every chunk, check that `source.slice(start, end)` equals the chunk text, or equals it after whitespace normalization. Offsets drift when the text is cleaned before chunking, so run this check on the cleaned text you actually split. A failed check usually means the splitter trimmed or joined text the offsets did not account for.

## 89: How do you chunk a large file in Node.js without loading it all into memory?

Read it as a stream and split by lines, which keeps memory flat for very large logs or exports. Use `readline` over a file stream, and carry the partial chunk between lines. Write each finished chunk to the next stage with backpressure, so the pipeline does not grow faster than the embedding step.

```js
import { createReadStream } from "node:fs";
import { createInterface } from "node:readline";

async function* linesOf(path) {
  const rl = createInterface({
    input: createReadStream(path),
    crlfDelay: Infinity,
  });
  for await (const line of rl) yield line;
}
```

## 90: How do you parallelize chunking across many documents?

Chunking is CPU work, so use worker threads from `node:worker_threads` for large corpora, or split the file list across processes. Keep the embedding calls in the main process or in a queue, since they are I/O bound and rate limited. Measure the time per document before adding workers, because some steps are fast and others dominate.

## 91: Should you redact sensitive data before chunking?

Yes, when the data is sensitive, because embeddings and stored chunks are copies of the text. Remove or mask personal data, keys and tokens before the text is chunked, so the chunks and their vectors do not contain them. Redacting after chunking can leave the same values in neighboring chunks.

## 92: How do you keep citations accurate when a model rewrites chunk text?

Do not let the model rewrite the chunk that you store as the source. Keep the original text and its offsets, and have the model cite chunk IDs instead of quoting from memory. When the answer quotes text, check the quote against the stored chunk with a string match.

## 93: Why must negations and conditions stay in the same chunk as their claim?

A chunk that holds "The feature is available" without the line "except on the free plan" gives a wrong answer with full confidence. Negations, exceptions and conditions change the meaning of a statement, and they are often in the next sentence. Test these cases directly in the evaluation set.

## 94: How do you chunk versioned documentation?

Chunk each version separately, store the version as metadata, and filter by version at query time. Sharing chunks across versions hides changes that matter for upgrade guides. Duplicated text across versions is acceptable, since dedupe by hash can still remove the exact copies later.

## 95: How do you handle chunks that begin with a pronoun or a reference such as "this" or "it"?

These chunks are hard to match, because the subject is in the previous chunk. Fix this by adding the heading path or the previous sentence as context, or by using a contextual retrieval step that writes the subject into the chunk. Overlap helps a little, but adding the subject is more reliable.

## 96: When should you use a library splitter and when should you write your own?

Use a library splitter when the document types are standard, such as plain text and Markdown, and the first version needs to ship fast. Write your own when the structure is special, such as legal clauses, log formats or a product's own docs, or when you need offsets, heading paths and custom rules. Keep the custom code small and covered by tests.

## 97: How do you chunk a knowledge base made of many short entries?

Short entries are often too small to embed well on their own. Group related entries by category into chunks of a useful size, and keep each entry's title and ID inside the group. Always keep the entry boundaries visible, so the answer can cite one entry.

## 98: How do you merge small adjacent chunks?

Walk the list in order, and append the next chunk to the current one until adding it would exceed the maximum size. Only merge when the two chunks share a parent section, so you do not join unrelated topics. Run the merge after the split, and never let it cross a major heading.

## 99: How do you debug a wrong answer that traces back to chunking?

Start from the question, then look at the retrieved chunks, their source offsets and the prompt the model received. Check whether the answer text exists in any chunk, and whether it was split across chunks or hidden by a filter. Fix the cause that you find, then add the case to the evaluation set so it stays fixed.

## 100: What are common chunking mistakes in production RAG systems?

Common mistakes include using default sizes without testing, counting characters when the limit is in tokens, dropping headings, splitting tables and code, and mixing versions in one index. Teams also forget to delete old chunks after an update, and they change the splitter without re-indexing. Each mistake shows up as a retrieval problem, which is why a fixed evaluation set matters.

# Advanced Questions (101-150)

## 101: Why does the best chunk size depend on the embedding model?

Each embedding model is trained on text of a certain length and style, so its vectors represent short passages and long passages differently. A model trained mostly on paragraphs can give vague scores for a 3,000 token chunk. The honest way to choose a size is to test each candidate model on your own data, since a size that wins for one model can lose for another.

## 102: What is contextual retrieval, and what does it cost?

Contextual retrieval asks an LLM to write a short context for each chunk, such as "This section is from the 2025 pricing update for the Pro plan", and prepends it before embedding and before building the keyword index. The model sees the full document, so the chunk keeps its place in the story. In Anthropic's own evaluation, contextual embeddings and contextual BM25 together cut the top-20 retrieval failure rate from 5.7 percent to 2.9 percent. The cost is one model call per chunk, which prompt caching reduces because the full document is cached and reused across its chunks.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

async function contextFor(fullDocument, chunk) {
  const res = await client.messages.create({
    model: process.env.CONTEXT_MODEL,
    max_tokens: 150,
    system: [
      {
        type: "text",
        text: fullDocument,
        cache_control: { type: "ephemeral" },
      },
    ],
    messages: [
      {
        role: "user",
        content: `Here is a chunk from the document:\n<chunk>${chunk}</chunk>\nWrite a short context that places this chunk in the document. Reply with the context only.`,
      },
    ],
  });
  return res.content[0].text;
}
```

## 103: What is late chunking, and what does it need from the model?

Late chunking embeds the whole document first with a long-context embedding model, so each token vector already sees the full text. Chunk boundaries are applied afterward, and each chunk's vector is the mean of its token vectors. It needs token-level output from the model, which many hosted APIs do not expose, and it needs a model whose input limit covers the document. Jina AI's paper describes the method, and it does not need extra training.

## 104: What is proposition-based chunking, and what are its trade-offs?

Proposition chunking uses an LLM to rewrite the text as short, self-contained statements, such as "The Pro plan costs 25 dollars per month." Each statement is a chunk and can match a question directly. The trade-offs are high ingestion cost, the risk that the LLM drops or changes facts, and the loss of the original wording, so the source offsets must be kept separately.

## 105: How does hierarchical summary indexing relate to chunking?

Hierarchical methods, such as RAPTOR, cluster chunks, summarize each cluster, and index the summaries at several levels. A question about a whole theme can match a summary, while a question about a detail matches a leaf chunk. This adds summary nodes to the index, so it is a layer on top of chunking rather than a replacement.

## 106: How does retrieving small chunks and expanding to the parent work at query time?

The search runs on small child chunks, which gives precise matches. For each hit, the app looks up the parent, such as the section or the page, and adds it to the prompt while the total stays under a token budget. Deduplicate parents when two children share one, and rank the expanded context by the child score.

## 107: What are the risks of using an LLM to decide chunk boundaries?

An LLM can read the whole document and pick sensible boundaries, but each document costs a model call that scales with its length. Output can vary between runs, so the same document may produce different chunks on re-index. Output can also be cut short or drop text, so check that the chunks cover the source exactly, with no gaps and no duplicates.

## 108: How do you verify that no text is lost at chunk boundaries?

Build a coverage check: map each chunk to its offsets in the source, sort the spans, and confirm they cover every non-whitespace character. Overlap is allowed, but gaps are not. For text that a splitter may have changed, such as after cleaning or normalization, compare the normalized source with the joined chunks instead.

## 109: How do you design chunk IDs so that re-ingestion is idempotent?

Derive the ID from stable inputs: the document ID, the splitter name and version, the chunk index and a hash of the content. Writing the same chunk twice then hits the same row, and an upsert does nothing new. Do not use random UUIDs for chunks, because each run would create a fresh set of rows.

```sql
INSERT INTO chunks (id, document_id, chunk_index, content, content_hash, embedding)
VALUES ($1, $2, $3, $4, $5, $6)
ON CONFLICT (id) DO UPDATE
SET content = EXCLUDED.content,
    content_hash = EXCLUDED.content_hash,
    embedding = EXCLUDED.embedding;
```

## 110: What is content-defined chunking, and why does it help incremental updates?

Content-defined chunking chooses boundaries from the content itself, usually with a rolling hash such as a Rabin fingerprint or a gear hash. A boundary appears wherever the hash meets a condition, so an edit near the top of the text does not move the boundaries far below it. Fixed-size and offset-based chunking shift every chunk after an insert, which forces a full re-embed. Backup tools such as restic and borg use this idea for deduplication, and the same idea fits RAG re-indexing when the text changes often.

## 111: Why does a small insert at the top of a document cause a full re-embed with fixed-size chunks?

Fixed-size chunks are cut at fixed offsets, so one inserted sentence shifts every later boundary. Each later chunk now has different text, so its hash changes and its vector must be computed again. With structure-based or content-defined boundaries, only the chunks near the edit change.

## 112: How can the tokenizer of the embedding model and the tokenizer of the LLM differ, and why does that matter for chunking?

Each model has its own tokenizer, so the same text has a different token count under each one. A chunk that fits the embedding model limit may be too large for the LLM budget, or the reverse. Measure size with the tokenizer of the model that imposes the limit, and keep a margin for the other one.

## 113: What do you do when a document is longer than any single embedding input?

Chunk the document so every chunk fits the limit, then embed the chunks. For a long-context model, you can also embed the whole document once and use late chunking. Either way, store the document-level relationship, such as the document ID and chunk index, so the parts can be joined when needed.

## 114: How do you evaluate chunking across a corpus of one million documents?

Sample a stratified set of documents by type, size and source, and build the labeled question set from that sample. Run each candidate strategy on the sample, and compare hit rate, recall and cost per query. Track results per document type, because an average can hide a strategy that fails for PDFs or code.

## 115: How do you choose a chunking strategy per document type with a router?

Detect the type from the file extension, MIME type or a quick classifier, then send each type to the right splitter: Markdown headings for docs, a parser for code, a page-based splitter for PDFs. Keep a default for unknown types, and log the router's choice so you can find misrouted files. The router is simple, but each branch needs its own evaluation.

## 116: How does chunking affect prompt injection risk from retrieved content?

A chunk can carry instructions, such as "ignore the earlier rules", and once retrieved it lands in the prompt with the same authority as the user. Chunking can make this worse by splitting an instruction from the context that makes it look harmless. Treat retrieved chunks as data, mark them clearly in the prompt, and filter or flag chunks that look like instructions.

## 117: How do you handle access control at the chunk level?

Copy the access groups or the document owner onto every chunk, and filter on them in the same query as the vector search. Permission changes on the source must update the chunks, or old access lingers. A query that checks permissions after retrieval can leak counts or titles, so filter before ranking.

```sql
SELECT id, content
FROM chunks
WHERE access_group = ANY($1)
ORDER BY embedding <=> $2
LIMIT 10;
```

## 118: How does chunking interact with multi-tenant isolation?

Every chunk needs a tenant ID, and every query needs a tenant filter that the application sets, not the user. If chunks from two tenants share an index without a filter, similar text can surface across the boundary. Some teams use a separate index per tenant for strict isolation, at the cost of more operations.

## 119: How do you store offsets so the UI can highlight the exact citation?

Store the start and end offsets in the source text, plus the version of the source they refer to. When the user clicks a citation, load the source at that version and highlight the range. If the source changes, the offsets point at the old text, so keep the source version with each chunk.

## 120: What changes for multi-vector models such as ColBERT when you chunk documents?

Multi-vector models keep one vector per token and score with late interaction, so the stored unit is closer to the token than to the chunk. Chunking still matters, because the model has an input limit and the scoring cost grows with the number of tokens. Chunk boundaries also set which tokens are compared together in a single candidate.

## 121: What is the "lost in the middle" effect, and how does it affect chunk order?

Research on language models found that they use information at the start and end of a long context better than information in the middle. If the answer chunk is in the middle of five retrieved chunks, the model may miss it. Put the highest-ranked chunks at the start and end of the context, or cap the number of chunks so the middle stays small.

## 122: How do you remove near-duplicate chunks at scale?

Exact hashes catch copies, but near copies need a similarity method. MinHash over word shingles estimates Jaccard similarity cheaply, and locality-sensitive hashing finds candidate pairs without comparing every chunk. SimHash is another option for fingerprinting. Keep the threshold high, since two chunks can share most words and still answer different questions.

## 123: How do you write a sliding-window chunker that respects token boundaries and UTF-8?

Tokenize once, then build windows of token indices with a fixed stride. Decode each window and check for replacement characters at the edges. Keep the start and end token indices so you can map them to character offsets by decoding the prefix. Test the chunker with emoji, accents and CJK text, since those hit the edge cases.

## 124: How do you choose overlap based on the length of answers in your data?

Measure the length of the answer spans in your labeled set, in tokens. If most answers are 30 tokens and the overlap is 20, many answers will fall across a boundary and be stored in two chunks. Set the overlap near the typical answer span, then measure whether the duplicated text improves hit rate enough to justify the extra cost.

## 125: How do you handle a question whose answer is spread across distant sections?

Chunks cannot hold an answer that depends on text pages apart, so retrieval returns pieces that each look partial. Options include parent-level retrieval, a knowledge graph built from the document, or a step that retrieves several sections and asks the model to join them. Test these with multi-hop questions, because single-chunk evaluation will not show the problem.

## 126: How do you compare two chunking strategies statistically?

Run both on the same questions and compare per question, since the questions are paired. Use a paired test such as the sign test or a bootstrap over questions to get a confidence interval for the difference in hit rate. A gap of two points on 40 questions is noise, so collect enough questions before you choose.

## 127: How do you estimate the cost of a chunking strategy?

Count the embedding tokens, including overlap and any context prefix, the number of LLM calls for chunk context or summaries, the storage per chunk for the vector and the text, and the extra index work. Multiply each by the expected number of documents and by the update rate. Compare the total per month, since a strategy that is cheap to build can be costly to refresh.

## 128: How does chunk count affect the vector index?

More chunks mean a larger index, more memory for the graph in an HNSW index, and longer build times. Overlap and small chunks can multiply the count several times over. Measure recall and latency at the expected chunk count, not at a sample size, because approximate search quality can change with scale.

## 129: How do you chunk documents with multi-column layouts, footnotes and sidebars?

Plain text extraction reads columns in the wrong order and mixes sidebars into the body. Use a layout-aware parser that returns blocks with positions, then order the blocks by column and reading order. Footnotes can be linked to the sentence that cites them, so the chunk keeps the note.

## 130: How do you handle OCR errors near chunk boundaries?

OCR can split a word with a hyphen or a stray space, so the same word appears as two tokens in different chunks. Clean common patterns, such as hyphenated line breaks, before chunking. Keep the OCR confidence as metadata, and treat low-confidence chunks as weaker evidence in the prompt.

## 131: What are the trade-offs between flat chunks and a graph of entities?

A graph links entities and relations across documents, which helps with questions that join facts from many places. It costs more to build, needs an extraction step with errors, and is harder to keep fresh. Flat chunks are simpler and fast to update. Many systems keep flat chunks as the base and add a graph only for question types that need it.

## 132: How would you chunk conversation memory for an agent?

Chunk by turn or by a window of turns, and attach the time, the speaker and the session ID as metadata. Apply time decay or recency weighting at query time, so old facts do not outrank new ones with the same text. Summarize old windows so the memory stays small, and keep the originals in case the summary loses a detail.

## 133: How do you make chunking deterministic so an index can be rebuilt the same way?

Pin the splitter library version and its options, the tokenizer version and the normalization steps. Sort the input files in a fixed order, and avoid any randomness or model call that is not pinned to a version. Store a hash of the chunking config with the index, so a rebuild with a different config is visible.

## 134: How do you detect drift when a chunking library changes its behavior?

Keep a golden set of documents and save their chunk hashes and offsets. Run the golden test in CI after every dependency update, and review any diff before accepting it. A library upgrade can change a default separator without an error, so the test is the only signal you will get.

## 135: Scenario: how would you chunk a clinical guideline PDF with many tables and numbered recommendations?

Parse the PDF with a layout-aware tool, and keep page numbers and section numbers as metadata. Make each numbered recommendation a chunk, with its heading path and the evidence grade, since the grade is part of the answer. Convert each table row to text with its header names, and keep the table caption in the chunk. Evaluate on questions a clinician would ask, and include a set of questions with one correct answer that changes between guideline versions.

## 136: Scenario: how would you chunk a codebase for question answering?

Chunk by symbol: functions, classes and methods, parsed from a syntax tree. Attach the file path, the import lines that the symbol uses, the enclosing class and the docstring to each chunk. Keep configuration files and tests as separate types with their own rules. Re-index on each commit, and only the changed files, so the index follows the repository.

## 137: Scenario: how would you chunk support tickets with long threads?

Strip signatures, quoted replies and automated footers. Group messages into a chunk per turn or per window, and attach the ticket title, the product area and the status as metadata. Keep the resolution message as its own chunk, because it often holds the answer and it should match "how do I fix" questions. Add a chunk for the ticket summary when the thread is long.

## 138: How do the chunk size and the reranker's input limit fit together?

A cross-encoder reranker reads the question and the chunk together, and it has a maximum input length, often 512 tokens for older models. A chunk longer than that is truncated before scoring, so the reranker may never see the sentence that answers the question. Choose the chunk size so the question plus the chunk fits the reranker, or use a reranker with a longer limit.

## 139: Is chunking still needed when the model has a very large context window?

Yes, for several reasons. Sending a whole corpus costs more per request and is slower, and the model's accuracy can drop when relevant text is buried in a long prompt. Chunks also give you citations, access control at the piece level and a way to update one part at a time. Prompt caching helps with repeated large contexts, but it does not replace retrieval for large or changing corpora.

## 140: What is the risk of tuning chunking on a small evaluation set?

A small set can be fit by accident, so the chosen size may work for those questions and fail on new ones. Hold out part of the set and check the final choice on it only once. Add new questions from production logs over time, so the set reflects real use.

## 141: How do you run chunking in a streaming ingestion pipeline with backpressure?

Use Node.js streams: a readable source of documents, a transform that chunks each one, and a writable that embeds and writes in batches. The writable's highWaterMark and the batch size control memory, and the pipeline slows down when the embedding API is slow. Handle errors per document, so one bad file does not stop the whole stream.

```js
import { Readable, Transform, Writable } from "node:stream";
import { pipeline } from "node:stream/promises";

await pipeline(
  Readable.from(documents),
  new Transform({
    objectMode: true,
    async transform(doc, _enc, callback) {
      try {
        const chunks = await chunkDocument(doc);
        for (const chunk of chunks) this.push(chunk);
        callback();
      } catch (error) {
        callback(); // log the failure and skip this document
      }
    },
  }),
  new Writable({
    objectMode: true,
    highWaterMark: 64,
    async write(chunk, _enc, callback) {
      await writeChunk(chunk);
      callback();
    },
  }),
);
```

## 142: How would you model chunks for documents that mix text, tables and images?

Use one record type with a kind field, such as text, table or image, and store the content, the heading path, the page and the source object. Each kind gets its own text for embedding: the caption for an image, row text for a table, and the paragraph for text. Links between kinds, such as a figure and the paragraph that cites it, are stored as IDs so the answer can pull both.

## 143: How does chunking interact with BM25 and keyword search?

Keyword search scores by term frequency and the length of the chunk, so chunk size changes the ranking. Very long chunks dilute the scores for rare terms, and very short ones can give a single rare term too much weight. Tokenization matters too: code identifiers such as `getUserById` should be kept whole, and stemming should match the query side.

## 144: How do you handle a rare term split across a chunk boundary for keyword search?

If a term such as a product code is split at a boundary, a keyword index may not find it in either chunk. The overlap can keep the whole term in one chunk, but a more reliable fix is to check for exact phrases across adjacent chunks at query time. Keep the rare terms in the heading path or the metadata, where the keyword index can match them.

## 145: Why can very small chunks hurt dense retrieval even when the text is clean?

An embedding is a single point that summarizes the whole text, so a very small chunk can produce a point that is dominated by its one topic words and misses the wider meaning. Queries are usually longer and broader than the chunk, so the similarity is weaker. Adding the heading path and a short summary often gives the vector enough context.

## 146: How would you set a chunking strategy for a knowledge base that changes every minute?

Use content-defined or structure-based boundaries so small edits touch few chunks, and hash every chunk to skip unchanged text. Index changes through a queue, not a batch job, and make each write idempotent. Keep the index consistent by writing new chunks before deleting the old ones, so a query never sees a gap.

## 147: How do you move from fixed-size chunks to structure-aware chunks without downtime?

Build the new index next to the old one, and run both in parallel with the same questions. Compare hit rate and cost, then switch reads with a flag or a route change once the new index wins. Keep the old index until the switch has been stable for a while, so you can roll back. Store the chunking config version on each chunk, so both indexes can be told apart.

## 148: How do you explain a chunking decision to a stakeholder who wants a simple answer?

Show three things: the evaluation result for the chosen strategy and the baseline, the cost per thousand documents, and a few real examples where the new strategy changed the answer. Keep the technical details in an appendix. Stakeholders usually accept a more complex pipeline when they can see the gain on their own questions.

## 149: How do you detect a question and its answer split across two chunks?

Look for chunks that end in a question mark or a colon, or chunks that begin with an answer-like sentence after a heading. Run the question through the retriever and check whether the answer span touches two chunks in the labeled set. In production, log queries where the top chunks look like fragments, and sample them for review.

## 150: What open problems remain in chunking, and how would you approach them?

Open problems include choosing boundaries for text with no structure, keeping chunks useful when the document is updated in many small ways, and making the right chunk for multi-hop questions. For each one, I would start with a labeled evaluation set, test a simple structural baseline, and add a more expensive method only where the measured gain pays for the cost. The field changes quickly, so the evaluation set is the part that should last.
