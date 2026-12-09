# Document Parsing and Ingestion Pipelines Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about getting text out of real documents and into a retrieval system: PDF, HTML and Office parsing, OCR, layout and table extraction, cleaning, deduplication, queues, retries and observability. There are 50 easy, 50 moderate and 50 advanced questions. The answers describe how these parts fit together today, with tools such as Unstructured, LlamaParse, Docling, Azure Document Intelligence, AWS Textract and vision language models. Code examples use Node.js with the AWS SDK for JavaScript v3 and BullMQ, and use Python only for Docling, which is a Python-first library. Check each product's current docs before you pin a version, because parser APIs and pricing change often.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a document ingestion pipeline in a RAG system?](#1-what-is-a-document-ingestion-pipeline-in-a-rag-system)
- [2: What does parsing mean in this context?](#2-what-does-parsing-mean-in-this-context)
- [3: Why is a PDF hard to parse compared with HTML?](#3-why-is-a-pdf-hard-to-parse-compared-with-html)
- [4: What is OCR and when do you need it?](#4-what-is-ocr-and-when-do-you-need-it)
- [5: What is a text layer in a PDF?](#5-what-is-a-text-layer-in-a-pdf)
- [6: What is Unstructured?](#6-what-is-unstructured)
- [7: What is LlamaParse?](#7-what-is-llamaparse)
- [8: What is Docling?](#8-what-is-docling)
- [9: How do you convert a PDF to Markdown with Docling in Python?](#9-how-do-you-convert-a-pdf-to-markdown-with-docling-in-python)
- [10: What is Azure Document Intelligence?](#10-what-is-azure-document-intelligence)
- [11: What is AWS Textract?](#11-what-is-aws-textract)
- [12: How do you call Textract from Node.js?](#12-how-do-you-call-textract-from-nodejs)
- [13: What is a vision language model used for in parsing?](#13-what-is-a-vision-language-model-used-for-in-parsing)
- [14: What is layout analysis?](#14-what-is-layout-analysis)
- [15: What is table extraction?](#15-what-is-table-extraction)
- [16: Why keep tables as Markdown or HTML instead of plain text?](#16-why-keep-tables-as-markdown-or-html-instead-of-plain-text)
- [17: What is HTML cleaning in ingestion?](#17-what-is-html-cleaning-in-ingestion)
- [18: How do you extract the main text from HTML in Node.js?](#18-how-do-you-extract-the-main-text-from-html-in-nodejs)
- [19: How do you read a DOCX file in Node.js?](#19-how-do-you-read-a-docx-file-in-nodejs)
- [20: How do you read a PDF text layer in Node.js?](#20-how-do-you-read-a-pdf-text-layer-in-nodejs)
- [21: What is a chunk in the ingestion pipeline?](#21-what-is-a-chunk-in-the-ingestion-pipeline)
- [22: What metadata should you store with each chunk?](#22-what-metadata-should-you-store-with-each-chunk)
- [23: What is deduplication in ingestion?](#23-what-is-deduplication-in-ingestion)
- [24: How do you hash a file for exact duplicate detection in Node.js?](#24-how-do-you-hash-a-file-for-exact-duplicate-detection-in-nodejs)
- [25: What is a queue in an ingestion system and why use one?](#25-what-is-a-queue-in-an-ingestion-system-and-why-use-one)
- [26: What is a retry and why do ingestion jobs need one?](#26-what-is-a-retry-and-why-do-ingestion-jobs-need-one)
- [27: What is idempotency and why does it matter for ingestion?](#27-what-is-idempotency-and-why-does-it-matter-for-ingestion)
- [28: How do you make a chunk write idempotent?](#28-how-do-you-make-a-chunk-write-idempotent)
- [29: What is a dead letter queue?](#29-what-is-a-dead-letter-queue)
- [30: What is BullMQ?](#30-what-is-bullmq)
- [31: How do you add a retrying ingestion job with BullMQ?](#31-how-do-you-add-a-retrying-ingestion-job-with-bullmq)
- [32: What is exponential backoff with jitter?](#32-what-is-exponential-backoff-with-jitter)
- [33: What is a worker in this context?](#33-what-is-a-worker-in-this-context)
- [34: What is a checksum and how is it used in ingestion?](#34-what-is-a-checksum-and-how-is-it-used-in-ingestion)
- [35: What is OCR confidence?](#35-what-is-ocr-confidence)
- [36: What is Tesseract and when would you use it?](#36-what-is-tesseract-and-when-would-you-use-it)
- [37: How do you run OCR on an image in Node.js with tesseract.js?](#37-how-do-you-run-ocr-on-an-image-in-nodejs-with-tesseractjs)
- [38: What is a page image and why would you store it?](#38-what-is-a-page-image-and-why-would-you-store-it)
- [39: What is HTML normalization?](#39-what-is-html-normalization)
- [40: What does String.prototype.normalize do?](#40-what-does-stringprototypenormalize-do)
- [41: What is boilerplate text?](#41-what-is-boilerplate-text)
- [42: How do you remove repeated headers and footers from a PDF?](#42-how-do-you-remove-repeated-headers-and-footers-from-a-pdf)
- [43: What is a content hash and how is it different from a document ID?](#43-what-is-a-content-hash-and-how-is-it-different-from-a-document-id)
- [44: How do you decide if a document needs to be re-ingested?](#44-how-do-you-decide-if-a-document-needs-to-be-re-ingested)
- [45: What is chunking by structure?](#45-what-is-chunking-by-structure)
- [46: What is a parser version and why store it?](#46-what-is-a-parser-version-and-why-store-it)
- [47: What is the difference between push and pull ingestion?](#47-what-is-the-difference-between-push-and-pull-ingestion)
- [48: What is a file size limit and why does it matter for parsing?](#48-what-is-a-file-size-limit-and-why-does-it-matter-for-parsing)
- [49: What should an ingestion job log?](#49-what-should-an-ingestion-job-log)
- [50: What is a status field for documents?](#50-what-is-a-status-field-for-documents)

### Moderate Questions (51-100)

- [51: How do you choose between a local parser and a managed parsing API?](#51-how-do-you-choose-between-a-local-parser-and-a-managed-parsing-api)
- [52: How would you evaluate two parsers for your documents?](#52-how-would-you-evaluate-two-parsers-for-your-documents)
- [53: How does Azure Document Intelligence return layout data?](#53-how-does-azure-document-intelligence-return-layout-data)
- [54: Why does a table in a PDF sometimes break when split into chunks?](#54-why-does-a-table-in-a-pdf-sometimes-break-when-split-into-chunks)
- [55: How do you handle multi-column PDFs?](#55-how-do-you-handle-multi-column-pdfs)
- [56: What is reading order and why is it hard?](#56-what-is-reading-order-and-why-is-it-hard)
- [57: How would you extract text from a scanned invoice set with AWS Textract in Node.js?](#57-how-would-you-extract-text-from-a-scanned-invoice-set-with-aws-textract-in-nodejs)
- [58: How do you rebuild tables from Textract blocks?](#58-how-do-you-rebuild-tables-from-textract-blocks)
- [59: What is key-value extraction?](#59-what-is-key-value-extraction)
- [60: How would you use a vision language model for parsing a page?](#60-how-would-you-use-a-vision-language-model-for-parsing-a-page)
- [61: What are the risks of using a VLM for parsing?](#61-what-are-the-risks-of-using-a-vlm-for-parsing)
- [62: How do you control the cost of a managed parsing API?](#62-how-do-you-control-the-cost-of-a-managed-parsing-api)
- [63: What is a hybrid parsing strategy?](#63-what-is-a-hybrid-parsing-strategy)
- [64: How do you handle images inside a document?](#64-how-do-you-handle-images-inside-a-document)
- [65: How do you extract text from a PowerPoint file?](#65-how-do-you-extract-text-from-a-powerpoint-file)
- [66: How do you parse an Excel workbook for RAG?](#66-how-do-you-parse-an-excel-workbook-for-rag)
- [67: What is a sitemap and how can it feed an ingestion pipeline?](#67-what-is-a-sitemap-and-how-can-it-feed-an-ingestion-pipeline)
- [68: How do you respect robots.txt in a crawler?](#68-how-do-you-respect-robotstxt-in-a-crawler)
- [69: How do you fetch web pages politely in Node.js?](#69-how-do-you-fetch-web-pages-politely-in-nodejs)
- [70: How do you detect the language of a document?](#70-how-do-you-detect-the-language-of-a-document)
- [71: What is text encoding trouble and how do you handle it?](#71-what-is-text-encoding-trouble-and-how-do-you-handle-it)
- [72: What is a parse quality score and how would you build one?](#72-what-is-a-parse-quality-score-and-how-would-you-build-one)
- [73: What does the replacement character tell you?](#73-what-does-the-replacement-character-tell-you)
- [74: How do you deal with footnotes and endnotes?](#74-how-do-you-deal-with-footnotes-and-endnotes)
- [75: How do you handle equations in PDFs?](#75-how-do-you-handle-equations-in-pdfs)
- [76: How do you split a document into chunks after parsing?](#76-how-do-you-split-a-document-into-chunks-after-parsing)
- [77: Why use overlap between chunks?](#77-why-use-overlap-between-chunks)
- [78: How do you write a Markdown-aware chunker in JavaScript?](#78-how-do-you-write-a-markdown-aware-chunker-in-javascript)
- [79: What is a token-aware chunk limit and why use it instead of characters?](#79-what-is-a-token-aware-chunk-limit-and-why-use-it-instead-of-characters)
- [80: How do you keep page numbers across chunks?](#80-how-do-you-keep-page-numbers-across-chunks)
- [81: What is a parent-child chunking strategy?](#81-what-is-a-parent-child-chunking-strategy)
- [82: How do you update an index when only one section of a document changed?](#82-how-do-you-update-an-index-when-only-one-section-of-a-document-changed)
- [83: How do you delete a document from the index properly?](#83-how-do-you-delete-a-document-from-the-index-properly)
- [84: How do you run embeddings in batches?](#84-how-do-you-run-embeddings-in-batches)
- [85: Why store the raw parser output?](#85-why-store-the-raw-parser-output)
- [86: How do you store a document's structure for later use?](#86-how-do-you-store-a-documents-structure-for-later-use)
- [87: What is a bounding box and why store it?](#87-what-is-a-bounding-box-and-why-store-it)
- [88: How do you keep ingestion from blocking the user upload request?](#88-how-do-you-keep-ingestion-from-blocking-the-user-upload-request)
- [89: How do you upload a large file safely to object storage from Node.js?](#89-how-do-you-upload-a-large-file-safely-to-object-storage-from-nodejs)
- [90: How do you prevent malicious files from harming the parser?](#90-how-do-you-prevent-malicious-files-from-harming-the-parser)
- [91: What is a poison message?](#91-what-is-a-poison-message)
- [92: How do you enforce a timeout on a parsing step?](#92-how-do-you-enforce-a-timeout-on-a-parsing-step)
- [93: What is backpressure in an ingestion pipeline?](#93-what-is-backpressure-in-an-ingestion-pipeline)
- [94: How do you make a multi-step ingestion job resumable?](#94-how-do-you-make-a-multi-step-ingestion-job-resumable)
- [95: How would you handle a rate limit from an external parsing API?](#95-how-would-you-handle-a-rate-limit-from-an-external-parsing-api)
- [96: What is a circuit breaker?](#96-what-is-a-circuit-breaker)
- [97: How do you test an ingestion pipeline?](#97-how-do-you-test-an-ingestion-pipeline)
- [98: What metrics should you track for an ingestion pipeline?](#98-what-metrics-should-you-track-for-an-ingestion-pipeline)
- [99: How do you trace a document through the pipeline?](#99-how-do-you-trace-a-document-through-the-pipeline)
- [100: What does a good error message for a failed document look like?](#100-what-does-a-good-error-message-for-a-failed-document-look-like)

### Advanced Questions (101-150)

- [101: How would you design an ingestion pipeline for ten million PDFs?](#101-how-would-you-design-an-ingestion-pipeline-for-ten-million-pdfs)
- [102: How do you choose a partition key for a job queue?](#102-how-do-you-choose-a-partition-key-for-a-job-queue)
- [103: How do you guarantee that a document is processed exactly once?](#103-how-do-you-guarantee-that-a-document-is-processed-exactly-once)
- [104: How do you handle a crash between the index write and the status update?](#104-how-do-you-handle-a-crash-between-the-index-write-and-the-status-update)
- [105: What is the outbox pattern and does it apply here?](#105-what-is-the-outbox-pattern-and-does-it-apply-here)
- [106: How does Textract handle asynchronous jobs at scale?](#106-how-does-textract-handle-asynchronous-jobs-at-scale)
- [107: How would you reconcile Textract or Azure results with a page image for citations?](#107-how-would-you-reconcile-textract-or-azure-results-with-a-page-image-for-citations)
- [108: How do you handle documents with mixed page orientations?](#108-how-do-you-handle-documents-with-mixed-page-orientations)
- [109: How would you design a parser router that picks an engine per page?](#109-how-would-you-design-a-parser-router-that-picks-an-engine-per-page)
- [110: What is the trade-off between a VLM and a layout parser for tables?](#110-what-is-the-trade-off-between-a-vlm-and-a-layout-parser-for-tables)
- [111: How do you verify numbers extracted from a table?](#111-how-do-you-verify-numbers-extracted-from-a-table)
- [112: How do you design a cleaning step that does not destroy information?](#112-how-do-you-design-a-cleaning-step-that-does-not-destroy-information)
- [113: What is near-duplicate detection and how does MinHash work?](#113-what-is-near-duplicate-detection-and-how-does-minhash-work)
- [114: How would you implement MinHash in Node.js for a few million chunks?](#114-how-would-you-implement-minhash-in-nodejs-for-a-few-million-chunks)
- [115: How do you choose between exact dedup and near dedup for RAG?](#115-how-do-you-choose-between-exact-dedup-and-near-dedup-for-rag)
- [116: How do you handle deletions and right-to-be-forgotten requests?](#116-how-do-you-handle-deletions-and-right-to-be-forgotten-requests)
- [117: How do you protect sensitive data during ingestion?](#117-how-do-you-protect-sensitive-data-during-ingestion)
- [118: How do you make access control work in a vector index?](#118-how-do-you-make-access-control-work-in-a-vector-index)
- [119: How would you handle a source system that sends changes as a stream?](#119-how-would-you-handle-a-source-system-that-sends-changes-as-a-stream)
- [120: What is a schema for the ingestion job payload and why version it?](#120-what-is-a-schema-for-the-ingestion-job-payload-and-why-version-it)
- [121: How do you run a large parser upgrade without downtime?](#121-how-do-you-run-a-large-parser-upgrade-without-downtime)
- [122: How do you size a worker pool for OCR and parsing?](#122-how-do-you-size-a-worker-pool-for-ocr-and-parsing)
- [123: What does the Docling pipeline options object control?](#123-what-does-the-docling-pipeline-options-object-control)
- [124: How would you expose ingestion status to users without leaking internal errors?](#124-how-would-you-expose-ingestion-status-to-users-without-leaking-internal-errors)
- [125: What is a semantic chunking approach and what are its costs?](#125-what-is-a-semantic-chunking-approach-and-what-are-its-costs)
- [126: How do you evaluate chunking choices?](#126-how-do-you-evaluate-chunking-choices)
- [127: How do you recover from partial parses of very large documents?](#127-how-do-you-recover-from-partial-parses-of-very-large-documents)
- [128: How do you handle tables that span pages?](#128-how-do-you-handle-tables-that-span-pages)
- [129: How do you deal with scanned documents that have skewed or noisy pages?](#129-how-do-you-deal-with-scanned-documents-that-have-skewed-or-noisy-pages)
- [130: What is the cost of a VLM pass compared with OCR, and how do you reason about it?](#130-what-is-the-cost-of-a-vlm-pass-compared-with-ocr-and-how-do-you-reason-about-it)
- [131: How do you set up a fallback chain of parsers?](#131-how-do-you-set-up-a-fallback-chain-of-parsers)
- [132: What causes text order problems in Azure Document Intelligence results, and how do you fix them?](#132-what-causes-text-order-problems-in-azure-document-intelligence-results-and-how-do-you-fix-them)
- [133: How do you choose the chunk boundary inside a table?](#133-how-do-you-choose-the-chunk-boundary-inside-a-table)
- [134: What is metadata enrichment and where does it happen?](#134-what-is-metadata-enrichment-and-where-does-it-happen)
- [135: How do you use a language model for chunk summaries without hurting retrieval?](#135-how-do-you-use-a-language-model-for-chunk-summaries-without-hurting-retrieval)
- [136: How do you handle updates to the embedding model?](#136-how-do-you-handle-updates-to-the-embedding-model)
- [137: How do you avoid rebuilding the whole index for a chunker change?](#137-how-do-you-avoid-rebuilding-the-whole-index-for-a-chunker-change)
- [138: How do you detect silent failures in the pipeline?](#138-how-do-you-detect-silent-failures-in-the-pipeline)
- [139: What is a golden dataset for ingestion and how do you keep it up to date?](#139-what-is-a-golden-dataset-for-ingestion-and-how-do-you-keep-it-up-to-date)
- [140: How do you compare two parser outputs for regression testing?](#140-how-do-you-compare-two-parser-outputs-for-regression-testing)
- [141: How do you apply backpressure across a multi-region pipeline?](#141-how-do-you-apply-backpressure-across-a-multi-region-pipeline)
- [142: What is a saga and when would you use one in ingestion?](#142-what-is-a-saga-and-when-would-you-use-one-in-ingestion)
- [143: How do you test retries and backoff behavior in CI?](#143-how-do-you-test-retries-and-backoff-behavior-in-ci)
- [144: How do you monitor cost per document in production?](#144-how-do-you-monitor-cost-per-document-in-production)
- [145: How would you handle an ingestion pipeline that must be auditable for regulators?](#145-how-would-you-handle-an-ingestion-pipeline-that-must-be-auditable-for-regulators)
- [146: How do you handle concurrent edits to the same source document?](#146-how-do-you-handle-concurrent-edits-to-the-same-source-document)
- [147: What is a document graph and how does it help retrieval?](#147-what-is-a-document-graph-and-how-does-it-help-retrieval)
- [148: How do you think about the trade-off between parsing fidelity and freshness?](#148-how-do-you-think-about-the-trade-off-between-parsing-fidelity-and-freshness)
- [149: How would you design the ingestion pipeline for a product that accepts customer uploads in fifty file formats?](#149-how-would-you-design-the-ingestion-pipeline-for-a-product-that-accepts-customer-uploads-in-fifty-file-formats)
- [150: What would you check first when a customer says that answers from their documents are wrong?](#150-what-would-you-check-first-when-a-customer-says-that-answers-from-their-documents-are-wrong)

---

# Easy Questions (1-50)

## 1: What is a document ingestion pipeline in a RAG system?

It is the part of the system that takes raw files, such as PDFs, web pages, Word files or spreadsheets, and turns them into clean text, chunks and vectors that a retrieval step can search. It usually covers fetching the file, parsing it, cleaning the text, splitting it into chunks, adding metadata, creating embeddings and writing everything to a search index.

The quality of answers from a RAG system depends heavily on this stage. If the parser loses table rows or merges two columns, no amount of prompt tuning will bring the lost content back.

## 2: What does parsing mean in this context?

Parsing means reading a file format and producing a structured representation of its content. For a plain text file this is trivial. For a PDF, the parser has to figure out which characters belong together, what order to read them in, which text is a heading, and where tables and images sit.

The output is often Markdown, plain text or a JSON tree of elements such as titles, paragraphs, tables and list items.

## 3: Why is a PDF hard to parse compared with HTML?

HTML has a tree of tags that describes structure. A PDF is closer to a set of drawing instructions: it places glyphs at x and y coordinates on a page. The file does not say that a group of words is a paragraph or that a row of numbers is a table.

Because of this, PDF parsers need to infer reading order, columns, headers and footers from positions and font sizes.

## 4: What is OCR and when do you need it?

OCR (optical character recognition) turns pixels into text. You need it for scanned PDFs, photos of documents and images that contain text, where there is no text layer to read.

Many PDFs have both a text layer and page images. A good pipeline checks for a text layer first and runs OCR only on pages that lack one, because OCR is slower and can introduce mistakes.

## 5: What is a text layer in a PDF?

A text layer is the searchable text that sits behind or inside the page drawing. Tools such as pdftotext or pdf.js can read it directly. If a PDF was made by scanning paper, it has no text layer, and the only way to get text is OCR.

## 6: What is Unstructured?

Unstructured is an open source library and a hosted platform that partitions documents into typed elements such as Title, NarrativeText, ListItem and Table. It supports many formats, including PDF, HTML, DOCX, PPTX, EML and images. You can use it as a Python library or call its API, and it can chunk the elements for RAG use.

The Node.js side usually calls the hosted or self-hosted HTTP API, since the core library is written in Python.

## 7: What is LlamaParse?

LlamaParse is a document parsing service from LlamaIndex, offered through LlamaCloud. You send a file and get back Markdown or structured output. It is known for handling complex PDFs with tables and charts. Its v2 API asks you to choose a tier, such as Fast, Cost-effective, Agentic or Agentic Plus, and each tier has its own price per page.

## 8: What is Docling?

Docling is an open source document conversion toolkit from IBM Research and its project partners. It reads PDF, DOCX, PPTX, HTML, images and other formats, and converts them to a unified document model that can be exported as Markdown or JSON. It includes layout analysis and table structure recognition.

The main library is Python. You can run it locally with `DocumentConverter` or run Docling Serve, its REST server, and call that from Node.js.

## 9: How do you convert a PDF to Markdown with Docling in Python?

Here is a minimal example using the Docling Python package:

```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("report.pdf")
markdown = result.document.export_to_markdown()
print(markdown[:500])
```

The converter accepts a local path or a URL. The result object holds a structured document, so you can also export to JSON for chunking later.

## 10: What is Azure Document Intelligence?

Azure Document Intelligence, now also described as Azure Document Intelligence in Foundry Tools, is a managed Azure service that extracts text, tables, key-value pairs and fields from documents. Its prebuilt-layout model returns text, selection marks, tables and paragraphs with their positions. Other prebuilt models cover invoices, receipts and IDs.

## 11: What is AWS Textract?

Amazon Textract is an AWS service that extracts text and structure from scanned documents and images. It can detect printed and handwritten text and can return tables, forms (key-value pairs), signatures and layout elements. You call it through the AWS SDK or the console.

## 12: How do you call Textract from Node.js?

Use the AWS SDK for JavaScript v3 client for Textract. For single page images or PDFs, `AnalyzeDocument` is the synchronous call:

```javascript
import {
  TextractClient,
  AnalyzeDocumentCommand,
} from "@aws-sdk/client-textract";
import { readFile } from "node:fs/promises";

const client = new TextractClient({ region: "us-east-1" });

const bytes = await readFile("invoice.png");
const response = await client.send(
  new AnalyzeDocumentCommand({
    Document: { Bytes: bytes },
    FeatureTypes: ["TABLES", "LAYOUT"],
  }),
);

const lines = response.Blocks.filter((b) => b.BlockType === "LINE").map(
  (b) => b.Text,
);
console.log(lines.join("\n"));
```

For multi-page PDFs stored in S3, use the asynchronous operations (`StartDocumentAnalysis` and then `GetDocumentAnalysis`) instead.

## 13: What is a vision language model used for in parsing?

A vision language model (VLM) reads an image of a page and writes out its content, often as Markdown. It can handle odd layouts, charts and handwriting better than classic OCR in some cases. The trade-offs are cost per page, latency, and the risk that the model invents or rewrites text. Many teams use a VLM only for pages that a cheaper parser handles badly.

## 14: What is layout analysis?

Layout analysis finds the regions on a page and labels them, for example title, paragraph, table, figure, caption, header or footer. It answers the question "what kind of block is this?" and gives the reading order of the blocks. Parsers that skip this step tend to mix captions into body text or print page numbers in the middle of sentences.

## 15: What is table extraction?

Table extraction finds a table on a page and recovers its rows, columns and cell values. A good result keeps merged cells, header rows and units. Simple text extraction often turns a table into a line of numbers with no structure, which makes the numbers hard to match with their labels.

## 16: Why keep tables as Markdown or HTML instead of plain text?

Markdown tables and HTML tables keep rows and columns visible to the language model. A row such as "Revenue | 2025 | 4.2M" stays aligned with its header. Plain text loses those links, and the model may answer with a value from the wrong column. For very large tables, some pipelines store a summary of the table next to the raw table.

## 17: What is HTML cleaning in ingestion?

HTML cleaning removes parts of a web page that do not help answer questions, such as navigation, scripts, cookie banners, ads and footers. The goal is to keep the main article or documentation content. Tools like Mozilla Readability, Cheerio or a headless browser are common choices. The cleaned output is then converted to Markdown or plain text.

## 18: How do you extract the main text from HTML in Node.js?

A common approach uses jsdom with Mozilla Readability and Turndown for Markdown:

```javascript
import { JSDOM } from "jsdom";
import { Readability } from "@mozilla/readability";
import TurndownService from "turndown";

export function htmlToMarkdown(html, url) {
  const dom = new JSDOM(html, { url });
  const article = new Readability(dom.window.document).parse();
  if (!article) return null;
  return new TurndownService().turndown(article.content);
}
```

The function returns null when Readability cannot find an article, so the caller can fall back to another method.

## 19: How do you read a DOCX file in Node.js?

The mammoth package converts DOCX to HTML or raw text. It ignores most styling and keeps headings, lists and tables. A minimal example:

```javascript
import mammoth from "mammoth";

const { value: text, messages } = await mammoth.extractRawText({
  path: "contract.docx",
});
console.log(messages); // warnings, such as unsupported elements
```

Use `convertToHtml` instead when you want heading levels and table structure preserved.

## 20: How do you read a PDF text layer in Node.js?

The pdfjs-dist library (the Mozilla pdf.js build) can read text items with their positions. It works in Node.js and gives you the raw items, so you must join them into lines and paragraphs yourself. Libraries such as pdf-parse offer a simpler one-call API but provide less layout information. Either way, check the page count and whether the text is empty before you decide to run OCR.

## 21: What is a chunk in the ingestion pipeline?

A chunk is a piece of a document that gets its own embedding and search record. Chunks need to be small enough to fit the embedding model and specific enough to answer a question. Each chunk should carry metadata, such as source file, page number, section heading and a content hash, so answers can cite the right place.

## 22: What metadata should you store with each chunk?

At minimum store the document ID, source URI, title, page or section, chunk index, content hash, parser name and version, and ingestion timestamp. This lets you find and delete all chunks from one source, check if a document changed, cite pages in answers and debug bad parses later.

## 23: What is deduplication in ingestion?

Deduplication removes or skips content that is already in the index. The same file can arrive from several sources, or a crawler can fetch the same page under two URLs. There are two levels to consider: exact duplicates, found by comparing hashes of the file bytes or normalized text, and near duplicates, found by comparing shingles, MinHash or embeddings.

## 24: How do you hash a file for exact duplicate detection in Node.js?

Use the built-in crypto module and stream the file so large PDFs do not need to fit in memory:

```javascript
import { createHash } from "node:crypto";
import { createReadStream } from "node:fs";

export async function sha256File(path) {
  const hash = createHash("sha256");
  for await (const chunk of createReadStream(path)) {
    hash.update(chunk);
  }
  return hash.digest("hex");
}
```

Hash the extracted text as well, because two different PDF files can contain the same words.

## 25: What is a queue in an ingestion system and why use one?

A queue holds ingestion jobs so that uploads or crawl results do not wait for slow parsing and embedding work. A worker pulls jobs from the queue, processes them and marks them done. Queues let you scale workers separately from the web server, absorb bursts of uploads and retry failed jobs without blocking users.

## 26: What is a retry and why do ingestion jobs need one?

A retry runs a failed job again after a short wait. Ingestion calls many outside services, such as parsers, OCR APIs, embedding APIs and vector databases, and these fail from time to time with timeouts, rate limits or server errors. Retrying the transient failures lets most jobs finish without a human looking at them.

Only retry errors that might go away. A corrupt PDF will fail the same way every time, so it should go to a failed state after one attempt.

## 27: What is idempotency and why does it matter for ingestion?

An operation is idempotent when running it twice has the same result as running it once. Ingestion jobs get retried and sometimes run twice because of worker crashes or duplicate messages. If the job inserts chunks without checking, the index fills up with copies of the same text. An idempotent job uses a stable ID for each chunk, so a second run overwrites the same records.

## 28: How do you make a chunk write idempotent?

Derive the chunk ID from the document ID, the parser version and the chunk index, or from a hash of its content. Then use an upsert instead of an insert. For example, the ID could be `sha256(docId + ":" + parserVersion + ":" + chunkIndex)`. If the document is re-parsed with a new parser version, the IDs change, so the old chunks must be deleted in the same job.

## 29: What is a dead letter queue?

A dead letter queue (DLQ) collects jobs that failed after all retries. Someone or some tool can look at these jobs later, fix the cause and replay them. Without a DLQ, failed jobs disappear or keep retrying forever. Most queue systems, including Amazon SQS and BullMQ, support a dead letter setup.

## 30: What is BullMQ?

BullMQ is a Node.js job queue library backed by Redis. You add jobs to a named queue and run one or more workers that process them. It has built-in retries with backoff, delayed jobs, rate limits, job progress and events. It is a common choice for Node.js ingestion workers.

## 31: How do you add a retrying ingestion job with BullMQ?

This example adds a job with a fixed job ID and exponential backoff:

```javascript
import { Queue } from "bullmq";

const connection = { host: "127.0.0.1", port: 6379 };
export const ingestQueue = new Queue("ingest", { connection });

await ingestQueue.add(
  "parse-document",
  { documentId: "doc-42", sourceUri: "s3://bucket/report.pdf" },
  {
    jobId: "parse-doc-42-v3",
    attempts: 5,
    backoff: { type: "exponential", delay: 2000 },
    removeOnComplete: true,
  },
);
```

BullMQ ignores a second `add` call with the same `jobId` while a job with that ID exists, which gives you a simple guard against double enqueueing.

## 32: What is exponential backoff with jitter?

Exponential backoff waits longer after each failed attempt, for example 1 second, then 2, then 4. Jitter adds a random amount to each wait. Without jitter, many workers that failed at the same time all retry at the same moment and overload the service again. The full jitter version picks a random wait between zero and the exponential cap.

## 33: What is a worker in this context?

A worker is a process that takes jobs from a queue and runs the ingestion steps for each one. Workers should be stateless, so you can add more of them to handle a backlog. They also need to handle shutdown cleanly, finishing or returning the current job before the process exits.

## 34: What is a checksum and how is it used in ingestion?

A checksum is a fixed-size value computed from the bytes of a file, such as a SHA-256 hash. Storing it lets you detect when a file changed, skip work when a file is the same as last time, and verify a download was complete. Compare the stored hash with the new one before parsing.

## 35: What is OCR confidence?

OCR engines return a confidence score for each word or line, usually between 0 and 1. Low scores often mean a bad scan, a rotated page or an unusual font. Pipelines can use these scores to flag pages for review, to send them to a stronger parser, or to store the score in metadata so retrieval can rank them lower.

## 36: What is Tesseract and when would you use it?

Tesseract is an open source OCR engine, originally from HP and now maintained by the community. It runs locally, works offline and supports many languages. In Node.js you can use tesseract.js, which runs the engine in WebAssembly. It is a good free option for simple scanned pages, but it is usually less accurate on complex layouts than cloud services or VLMs.

## 37: How do you run OCR on an image in Node.js with tesseract.js?

```javascript
import { createWorker } from "tesseract.js";

const worker = await createWorker("eng");
const { data } = await worker.recognize("scan-page-1.png");
console.log(data.text);
console.log("confidence:", data.confidence);
await worker.terminate();
```

Create the worker once and reuse it for many pages, because loading the language data is slow.

## 38: What is a page image and why would you store it?

A page image is a rendered picture of one page of a document. You store it so that users can see the source page next to an answer, so a VLM can read the page later, and so you can re-run OCR with a better model without downloading the original again. Store the image with the document ID and page number as the key.

## 39: What is HTML normalization?

Normalization turns text into one consistent form before hashing or comparing it. Typical steps are Unicode normalization (NFC), collapsing whitespace, lowercasing if case does not matter, removing soft hyphens and fixing line breaks. Normalized text gives more reliable duplicate checks, because small formatting differences no longer produce different hashes.

## 40: What does String.prototype.normalize do?

It converts a string to a Unicode normalization form. The default is NFC, which combines characters such as "e" followed by a combining accent into one character. This matters because the same visible text can be stored in different byte sequences:

```javascript
const a = "café"; // precomposed e with acute
const b = "café"; // e followed by combining acute
console.log(a === b); // false
console.log(a.normalize("NFC") === b.normalize("NFC")); // true
```

## 41: What is boilerplate text?

Boilerplate is text that repeats on many pages, such as headers, footers, page numbers, legal notices and navigation labels. It adds noise to search results and can match many queries for the wrong reasons. A common fix is to find lines that repeat across many pages of the same document and remove them before chunking.

## 42: How do you remove repeated headers and footers from a PDF?

Parse each page into lines with their positions. Lines that appear at the same place (top or bottom margin) on most pages, after you replace digits with a placeholder, are likely headers or footers. Remove them, and keep a count of what you removed in the parse log. Parsers with layout analysis, such as Docling or Unstructured, can also tag these blocks directly.

## 43: What is a content hash and how is it different from a document ID?

A document ID is an identifier you assign, such as a database key or a UUID. It stays the same when the content changes. A content hash is computed from the content itself, so it changes when the content changes. Use the ID to link records and the hash to decide whether to re-ingest.

## 44: How do you decide if a document needs to be re-ingested?

Compare the new content hash with the stored one. If they match and the parser and chunking versions also match, skip the job. If the hash changed, delete the old chunks for that document ID and ingest again. Keeping the parser version in the comparison matters, because a better parser should reprocess old files even when they did not change.

## 45: What is chunking by structure?

Structure-aware chunking splits text at the boundaries the parser found, such as headings, paragraphs, list items and table ends. It keeps related text together and records the heading path as metadata. Fixed-size chunking cuts text by token count, which can split a sentence or a table in half. Many pipelines use structure first and then split long sections by size.

## 46: What is a parser version and why store it?

A parser version is the name and version of the parser and its settings, for example "docling-2.x fast-table-mode" or "textract-analyze-v1". You store it with each chunk so you know which parser made the text. When you upgrade the parser or change its options, you can find all documents processed by the old version and decide whether to re-run them.

## 47: What is the difference between push and pull ingestion?

With push ingestion, the source sends documents to your system, such as a webhook, an upload form or an email forwarder. With pull ingestion, your system polls or crawls the source on a schedule and fetches new or changed items. Push gives fast updates but needs a reliable endpoint. Pull is simpler to control but can be slow to notice changes.

## 48: What is a file size limit and why does it matter for parsing?

Parsing services and workers have limits on file size, page count and processing time. Large files can exhaust memory if you read them fully into a string or buffer. Check size on upload, split very long PDFs into page ranges, and stream big files to storage instead of holding them in memory. Respond to users with a clear error when a file is too large.

## 49: What should an ingestion job log?

Log the document ID, source, job ID, attempt number, parser name and version, page count, number of chunks created, time spent in each step and the error code and message if it failed. Do not log the full document text, since it can hold private data. These logs make it possible to find slow or failing sources and to measure cost per document.

## 50: What is a status field for documents?

A status field tracks where a document is in the pipeline, such as queued, parsing, parsed, embedding, indexed, failed or deleted. The status gives users and operators a way to see progress and find stuck items. Update the status at each step, and store the error and the attempt count when a job fails.

# Moderate Questions (51-100)

## 51: How do you choose between a local parser and a managed parsing API?

Local parsers such as Docling, Unstructured open source or pdfjs-dist keep documents inside your network, have no per-page fee and can be tuned, but you must run and scale them yourself. Managed APIs such as LlamaParse, Azure Document Intelligence and Textract give better accuracy on hard layouts with little setup, but they cost money per page and send documents to a third party. Compliance rules, document volume, layout difficulty and team skills usually decide it.

## 52: How would you evaluate two parsers for your documents?

Build a small set of about 50 to 100 representative pages, including the hard ones: multi-column text, merged table cells, scans, footnotes and charts. Write the expected output or key facts for each page. Run every parser on the same set, then score text accuracy (for example, character error rate), table cell accuracy and the answer quality of a RAG run on test questions. Record cost and latency too, because a parser that is 2 percent better but ten times more expensive may not be the right choice.

## 53: How does Azure Document Intelligence return layout data?

The analyze call returns an operation you poll until it finishes. The result has pages, paragraphs with roles such as title or sectionHeading, tables with row and column indexes, and words or lines with polygons. Each element carries page numbers and spans into the content string. Use the spans to map each paragraph or table back to its page, which makes page citations simpler.

## 54: Why does a table in a PDF sometimes break when split into chunks?

A table is one unit of meaning, so splitting it by characters or tokens separates the header row from the data rows. The rest of the chunk then contains numbers with no labels. The fix is to treat each table as an atomic element, or to repeat the header row in every chunk that holds part of the table. Very large tables can be stored as a row group with the header copied in.

## 55: How do you handle multi-column PDFs?

The parser has to find the columns, and then read each column top to bottom before moving to the next. Layout-aware parsers do this with block positions. A simple text extractor often reads straight across both columns, which mixes sentences from two topics. When you test a parser, use pages with two columns first, because the errors are easy to miss in a quick skim.

## 56: What is reading order and why is it hard?

Reading order is the sequence in which a human would read the blocks on a page. It is hard because it depends on columns, sidebars, floating figures, captions and footnotes. The wrong order gives chunks that start in the middle of a sentence or place a caption before its figure. Good layout models predict reading order, but they still fail on unusual pages.

## 57: How would you extract text from a scanned invoice set with AWS Textract in Node.js?

For a batch of PDFs in S3, start an asynchronous analysis job for each file and process the results when the job completes. The completion notification can go to SNS and then to a queue:

```javascript
import {
  TextractClient,
  StartDocumentAnalysisCommand,
  GetDocumentAnalysisCommand,
} from "@aws-sdk/client-textract";

const textract = new TextractClient({ region: "us-east-1" });

export async function startAnalysis(bucket, key, snsTopicArn, roleArn) {
  const { JobId } = await textract.send(
    new StartDocumentAnalysisCommand({
      DocumentLocation: { S3Object: { Bucket: bucket, Name: key } },
      FeatureTypes: ["TABLES", "LAYOUT"],
      NotificationChannel: { SNSTopicArn: snsTopicArn, RoleArn: roleArn },
    }),
  );
  return JobId;
}

export async function fetchAllBlocks(jobId) {
  const blocks = [];
  let nextToken;
  do {
    const page = await textract.send(
      new GetDocumentAnalysisCommand({ JobId: jobId, NextToken: nextToken }),
    );
    blocks.push(...(page.Blocks ?? []));
    nextToken = page.NextToken;
  } while (nextToken);
  return blocks;
}
```

Textract paginates results, so the loop with `NextToken` is required.

## 58: How do you rebuild tables from Textract blocks?

Textract returns TABLE blocks that point to CELL blocks through CHILD relationships. Each CELL has RowIndex, ColumnIndex and its own child WORD blocks. You build a grid keyed by row and column, read the text of each cell from its child words, and write the grid as a Markdown table. Merged cells have RowSpan and ColumnSpan values that you should copy into the grid.

## 59: What is key-value extraction?

Key-value extraction pulls label and value pairs from forms, such as "Invoice number: 10432". Textract returns KEY_VALUE_SET blocks with EntityTypes KEY or VALUE, linked to each other. Azure Document Intelligence has its own form models that return named fields. Key-value data is useful as structured metadata for filters, so you can ask for invoices over a certain amount without relying on a language model to read the text.

## 60: How would you use a vision language model for parsing a page?

Render the page as an image at a readable resolution, often 150 to 200 DPI, and send it with a prompt that asks for Markdown, tables as HTML or Markdown, and no added commentary. Ask the model to mark unclear text instead of guessing. Store the raw model output along with the page image, the model name and the prompt version so you can audit or redo the step later.

## 61: What are the risks of using a VLM for parsing?

The model can paraphrase, skip small text, invent a number that looks plausible or merge two rows of a table. It may also refuse or add a summary the page does not contain. Mitigations include lower temperature, a strict output schema, comparing numbers with a second parser, checking that the output length is close to the OCR text length and flagging pages with low agreement.

## 62: How do you control the cost of a managed parsing API?

Check whether a page has a text layer before calling the API, and send only pages that need OCR or complex layout handling. Pick the cheapest tier that gives the accuracy you need, and test the tiers on your own files. Cache results by content hash so re-runs cost nothing. Also set a page limit per document and track spend per source so one large upload cannot use up the budget.

## 63: What is a hybrid parsing strategy?

A hybrid strategy uses several parsers and picks the best output per page or per element. For example, use a fast text-layer extractor for most pages, Docling or Textract for scanned pages, and a VLM for pages with charts. The router decides which parser to call based on page features such as text density, image area and table detection. The router's own rules need tests, because a wrong route can quietly lower quality.

## 64: How do you handle images inside a document?

You can drop images, store them and link them, or describe them. For RAG, a short caption or a generated description is often indexed with the image's page number, and the image file is stored in object storage for display. Charts can be converted to a table of values when the source contains the data. Always keep the image's position in the reading order so the description appears near the text that refers to it.

## 65: How do you extract text from a PowerPoint file?

Use a library that reads the Open XML package, such as officeparser or pptx-parser in Node.js, or convert the file to PDF with LibreOffice in a container and parse the PDF. Slide text, speaker notes and alt text sit in different parts of the file. Decide which ones matter for your search. Slide titles and notes often carry the key message, so keep them as metadata for each slide.

## 66: How do you parse an Excel workbook for RAG?

Read each sheet as rows, keep the header row, and turn each row into a record with named fields, for example "Product: Widget A; Q3 sales: 4,200". Include the sheet name and row number as metadata. Formulas should be read as their computed values, and merged header cells need special handling. Very large sheets often work better as structured data in a database, with the language model querying it, than as chunks of text.

## 67: What is a sitemap and how can it feed an ingestion pipeline?

A sitemap is an XML file that lists the URLs of a website, often with a last modified date. An ingestion job can read the sitemap, compare each lastmod value with the stored fetch time and enqueue only pages that changed. This is cheaper than crawling the whole site. Sitemaps are not always complete or accurate, so combine them with a link crawl from the home page for full coverage.

## 68: How do you respect robots.txt in a crawler?

Fetch and parse the robots.txt file for each host before you fetch other URLs on that host. Check the rules for your user agent and skip disallowed paths. Cache the file for a period, and honor the Crawl-delay if the site sets one. Crawling against robots rules can be a legal and ethical problem, so it is a policy decision for the team as well as a technical one.

## 69: How do you fetch web pages politely in Node.js?

Set a clear user agent that names your service and a contact address, limit concurrency per host, add a delay between requests, and use conditional requests with If-None-Match or If-Modified-Since to skip pages that did not change. Respond to 429 and 503 status codes by backing off. Here is a small fetch helper with a timeout:

```javascript
export async function fetchPage(url, { etag } = {}) {
  const headers = { "User-Agent": "docs-indexer/1.0 (ops@example.com)" };
  if (etag) headers["If-None-Match"] = etag;

  const res = await fetch(url, {
    headers,
    signal: AbortSignal.timeout(15_000),
  });
  if (res.status === 304) return { changed: false };
  if (!res.ok) throw new Error(`HTTP ${res.status} for ${url}`);
  return {
    changed: true,
    body: await res.text(),
    etag: res.headers.get("etag"),
  };
}
```

## 70: How do you detect the language of a document?

Use the text of the first few pages and a language detector, such as the cld3 bindings or the franc package in Node.js. Store the language code as metadata. Language matters for chunking (some languages have no spaces between words), for choosing the embedding model and for OCR settings. Mixed-language documents need language detection per block, not per file.

## 71: What is text encoding trouble and how do you handle it?

Files may use UTF-8, UTF-16, Windows-1252 or a legacy encoding, and a wrong guess turns text into mojibake, such as "cafÃ©". Check the byte order mark and the HTTP Content-Type charset first. For uploads, detect the encoding with a library and convert to UTF-8 before parsing. Store the original encoding in logs so bad files can be found.

## 72: What is a parse quality score and how would you build one?

A parse quality score is a number that tells you how trustworthy a parsed page is. Useful signals include the ratio of letters to symbols, the share of replacement characters (U+FFFD), the average word length, the OCR confidence, the number of words compared with the page area and whether the text ends in mid-word. Combine them into a simple rule. Pages below a threshold go to a stronger parser or to a review queue.

## 73: What does the replacement character tell you?

The Unicode replacement character (U+FFFD) appears when a decoder cannot map a byte sequence to a character. A high count usually means the wrong encoding was used or the PDF uses fonts without a proper Unicode map. Search for it during parse checks. Many PDFs with broken fonts output garbage characters that look like text, so a count of zero does not prove the parse is good.

## 74: How do you deal with footnotes and endnotes?

Footnotes are often placed at the bottom of a page, or at the end of a section, and they may be referenced by a superscript number in the body. A parser that reads by position may place footnote text in the middle of a paragraph. Options are to keep footnotes as separate chunks linked by page and number, or to inline them after the paragraph that cites them. Choose one approach and test it on real documents.

## 75: How do you handle equations in PDFs?

Equations are usually stored as many small text objects with special fonts, so plain text extraction produces broken symbols. For better output, use a parser that recognizes math, such as Nougat-style models or Docling's formula enrichment, which can output LaTeX. If the equations are only needed for display, keep the page image and the extracted text together, so a user can see the original.

## 76: How do you split a document into chunks after parsing?

Start with the structured elements or Markdown headings, then pack consecutive blocks into chunks until a token limit is reached. Keep the heading path with each chunk. If one block is larger than the limit, split it by sentences with a small overlap. Test the chunk size against the embedding model and the answer model, since the best size depends on both.

## 77: Why use overlap between chunks?

Overlap repeats a few sentences or tokens at the boundary between two chunks, so an idea that crosses the boundary still appears whole in one of them. Typical overlap is 10 to 20 percent of the chunk size. Too much overlap wastes storage and can return near-duplicate results, so measure retrieval quality when you change it.

## 78: How do you write a Markdown-aware chunker in JavaScript?

A simple version splits on headings and then packs sections by character count. This is a teaching example, and production code usually uses a splitter from LangChain.js or a similar library:

```javascript
export function chunkMarkdown(markdown, maxChars = 1500) {
  const sections = markdown.split(/\n(?=#{1,3} )/); // split before headings
  const chunks = [];
  let current = "";

  for (const section of sections) {
    if ((current + section).length > maxChars && current) {
      chunks.push(current.trim());
      current = "";
    }
    current += section + "\n";
  }
  if (current.trim()) chunks.push(current.trim());
  return chunks;
}
```

A section larger than `maxChars` still becomes one oversized chunk here, so a real chunker also splits long sections.

## 79: What is a token-aware chunk limit and why use it instead of characters?

Embedding and language models count tokens, not characters, and the count depends on the tokenizer. Two strings with the same length in characters can differ a lot in tokens, especially for code, non-English text or tables full of numbers. Count tokens with the tokenizer your model uses, or leave a safety margin when you use characters as an estimate.

## 80: How do you keep page numbers across chunks?

When the parser returns page-level blocks, store the page number on each block. When you merge blocks into a chunk, record the minimum and maximum page numbers. A chunk that spans pages 4 to 5 gets both numbers in its metadata. Citations can then show "page 4 to 5" and link to the right page image.

## 81: What is a parent-child chunking strategy?

You index small child chunks for precise matching and keep a larger parent chunk, such as a whole section, in a separate store. Retrieval finds the child, then returns its parent to the model so it has more context. This works well with structured documents. The parent ID is stored in each child's metadata, so you can join them at query time.

## 82: How do you update an index when only one section of a document changed?

Compare the new chunks with the old ones by content hash. Delete the chunks whose hashes disappeared, and insert the chunks that are new. Keep the chunk IDs stable when the content is the same, so unchanged chunks are not re-embedded. Without this step, a small edit can cost a full re-embedding of a large document.

## 83: How do you delete a document from the index properly?

Delete by document ID, not by a query on text. Remove the chunks from the vector store, the keyword index, the stored page images and the cache entries, and mark the document as deleted in your metadata table. Check that the delete is idempotent, so a retry after a timeout does not fail. Also handle the case where the source file was deleted but the index still has it, which is a common data drift problem.

## 84: How do you run embeddings in batches?

Group chunks into batches that fit the embedding API limits for item count and total tokens. Call the API with each batch, store the vectors, and retry only the failed batches. Respect rate limits by using a token bucket or the retry-after header. For a large document, write chunks in batches as they are embedded, so a crash in the middle does not lose all the work.

## 85: Why store the raw parser output?

The raw output, such as the Docling JSON, the Textract blocks or the VLM response, lets you re-chunk the document without parsing it again. Parsing is often the most expensive step. Storing the raw output in object storage keyed by document ID and parser version also gives you evidence when a user asks why an answer cited a certain page.

## 86: How do you store a document's structure for later use?

Save a tree of elements with type, text, page, bounding box, parent ID and order. This tree can produce chunks, citations, table views and debugging tools. A flat list of strings loses the parent relation, which makes parent-child chunking and heading paths hard to build later.

## 87: What is a bounding box and why store it?

A bounding box gives the position of an element on a page, usually as x, y, width and height, or as four corners called a polygon. It lets a user interface highlight the source text on the page image. Azure Document Intelligence and Textract return positions for words and lines, and Docling returns them in its document model. Store the page size too, since coordinates depend on it.

## 88: How do you keep ingestion from blocking the user upload request?

Return a 202 Accepted response right after the file is saved to object storage and the job is queued. Give the client a document ID and a status URL, or send a webhook or a server-sent event when the job finishes. Do not parse or embed inside the HTTP request, because parsing can take minutes and holds connections open.

## 89: How do you upload a large file safely to object storage from Node.js?

Use a presigned URL so the client uploads directly to storage. The server creates the URL with a short expiry and a size limit, and the client sends the file. After the upload, a storage event or a confirm call enqueues the job. In Node.js, the AWS SDK v3 `getSignedUrl` helper from `@aws-sdk/s3-request-presigner` creates the URL, and the server should check the object's size and content type before parsing.

## 90: How do you prevent malicious files from harming the parser?

Treat every upload as untrusted. Check the file type by its magic bytes, not the extension. Limit the size and page count, and set a time limit for each parse. Run the parser in a container or sandbox with no network access and limited memory. PDFs can contain JavaScript and embedded files, and some parsers have had security bugs, so keep parser libraries up to date.

## 91: What is a poison message?

A poison message is a job that always crashes or hangs the worker, for example a PDF that makes the parser run out of memory. Without protection, the job is retried again and again and blocks other work. Fix it by limiting attempts, timing out the parse, recording the job as failed after a crash and sending it to the dead letter queue.

## 92: How do you enforce a timeout on a parsing step?

Use an AbortController with a timer for network calls. For CPU-heavy local work, a timeout in the same process cannot stop the job safely, so run the parser in a child process or worker thread and kill it when time runs out. Record the timeout as a failure type so you can see how many documents hit it.

```javascript
import { spawn } from "node:child_process";

export function runWithTimeout(cmd, args, timeoutMs) {
  return new Promise((resolve, reject) => {
    const child = spawn(cmd, args);
    const timer = setTimeout(() => {
      child.kill("SIGKILL");
      reject(new Error(`timed out after ${timeoutMs} ms`));
    }, timeoutMs);
    child.on("close", (code) => {
      clearTimeout(timer);
      code === 0 ? resolve() : reject(new Error(`exit code ${code}`));
    });
  });
}
```

## 93: What is backpressure in an ingestion pipeline?

Backpressure happens when a stage produces work faster than the next stage can handle it. If crawlers add jobs faster than the embedding workers finish them, the queue grows without limit and memory or cost goes up. Limit the number of in-flight jobs, pause producers when the queue is long, and set queue size alerts. Streams in Node.js do this through `pipeline` and highWaterMark settings.

## 94: How do you make a multi-step ingestion job resumable?

Split the job into named stages, such as fetch, parse, clean, chunk, embed and index. Save the output of each stage in storage, and record which stages finished. On retry, skip the finished stages and continue from the failed one. This avoids paying for a second OCR call just because the vector database timed out.

## 95: How would you handle a rate limit from an external parsing API?

Read the response headers and the status code 429. Wait for the retry-after time if it is given, or use exponential backoff with jitter. Limit the number of concurrent calls to that service with a shared limiter, so all workers together stay under the limit. BullMQ supports group or queue-level rate limits, which helps when several workers call the same API.

## 96: What is a circuit breaker?

A circuit breaker stops calls to a service that keeps failing. After a number of errors in a time window, the breaker opens and calls fail fast or go to a fallback. After a cool-down period, it lets a few trial calls through. In ingestion, a breaker around the OCR service stops the workers from hitting an outage with thousands of retries, and the jobs can wait in the queue until it recovers.

## 97: How do you test an ingestion pipeline?

Use a set of fixture files with known expected outputs, including broken and unusual files. Run the pipeline on the fixtures in CI and compare the chunks and metadata with stored snapshots. Test idempotency by running a job twice and checking the index count. Test retries by injecting failures in the parser and the vector store. Keep a small set of real documents for end-to-end checks.

## 98: What metrics should you track for an ingestion pipeline?

Track queue depth, job wait time, job duration per step, success and failure counts by error type, pages per minute, cost per page, number of chunks per document, parse quality scores and the age of the oldest unprocessed document. Also track freshness: how long it takes from a source change to a searchable chunk. These numbers show bottlenecks and cost problems early.

## 99: How do you trace a document through the pipeline?

Give each document a trace ID at ingestion, and pass it into every job, log line and external API call. Use OpenTelemetry spans for each stage with attributes such as document ID, parser name and page count. Then you can open one trace and see where time went and which step failed. Avoid putting document text in span attributes, because it can leak private data.

## 100: What does a good error message for a failed document look like?

It names the stage that failed, the error code, a short reason a human can act on and the document ID. For example, "parse failed: encrypted PDF, password required, doc 8812". Users see a simple version, and operators get the full stack trace in logs. Store the message on the document record so the status page and support team can show the same explanation.

# Advanced Questions (101-150)

## 101: How would you design an ingestion pipeline for ten million PDFs?

Start with a source registry that records every file, its hash, size and status, stored in a database that can handle millions of rows. Put raw files in object storage and send only IDs through the queue. Use separate queues for cheap steps (download, text-layer extraction) and expensive steps (OCR, VLM, embedding), so each pool scales on its own. Batch embedding calls, partition the index by tenant or collection, and track cost per page. Plan for re-processing, because parser upgrades will force a full run.

## 102: How do you choose a partition key for a job queue?

Choose a key that spreads load and keeps related work ordered. Jobs for the same document should not run in parallel, so use the document ID as a group or lock key. Jobs for a large customer should not starve others, so add a tenant-based fairness rule or separate queues per tier. A single global FIFO queue is simple but lets one big upload block everyone else.

## 103: How do you guarantee that a document is processed exactly once?

Exactly once is not possible across a network with failures, so aim for at-least-once delivery with idempotent effects. Make each step produce the same result when repeated, use stable chunk IDs and upserts, and record a processing key (document ID, content hash, parser version) in a table with a unique constraint. The second worker to claim the key sees the conflict and skips the work. The table write and the index write need a clear order, so a crash leaves a state you can repair.

## 104: How do you handle a crash between the index write and the status update?

Make the status update part of a recovery path rather than a single atomic step across systems. Write chunks with stable IDs first, then update the status to indexed. On restart, a reconciler finds documents stuck in embedding or indexing and re-runs the upsert, which is safe because it is idempotent. A periodic reconciliation job that compares the source registry with the vector store catches drift that no single job can see.

## 105: What is the outbox pattern and does it apply here?

The outbox pattern writes an event to a table in the same database transaction as the business change, and a separate process publishes the event to the queue. It stops the case where the database row is saved but the job is never queued, or the job is queued but the row rolls back. It fits ingestion well: insert the document record and an outbox row in one transaction, then have a relay publish the job.

## 106: How does Textract handle asynchronous jobs at scale?

Textract's asynchronous operations take an S3 object and a notification channel, then send a completion message to SNS. The results are fetched with paginated calls using NextToken. Large documents produce many result pages, so the consumer should stream or write them to storage rather than hold them all in memory. Account and region quotas for concurrent jobs limit throughput, so a scheduler should submit jobs gradually.

## 107: How would you reconcile Textract or Azure results with a page image for citations?

Store the page image and the coordinates of each block. For Textract, the geometry gives a bounding box relative to the page, with values from 0 to 1. For Azure, polygons are in units tied to the page size, usually inches for PDFs. Convert both to a common coordinate system, such as normalized page coordinates, before drawing highlights. Test the mapping on rotated pages, since a rotated scan can flip the axes.

## 108: How do you handle documents with mixed page orientations?

Detect the orientation of each page, either from the parser's rotation output, from Tesseract's OSD mode or from a rule based on text direction. Rotate the page image before OCR, and store the rotation with the page metadata. Mixed orientation within one document is common in scanned contracts and technical drawings. If the parser cannot handle rotation, fix it before the layout step, because layout models depend on upright text.

## 109: How would you design a parser router that picks an engine per page?

The router reads cheap features from each page: the text layer length, the number of image objects, the image area, the presence of table lines and the OCR score from a quick pass. A small decision table or a trained classifier sends each page to a route, such as text-only, layout parser, OCR, VLM or manual review. Log the route with each page so you can compare routes later. Review the router against the evaluation set after every change, because a small rule change can move many pages to a worse route.

## 110: What is the trade-off between a VLM and a layout parser for tables?

Layout parsers such as Docling or Textract's table feature are deterministic for a given input and return cell coordinates, which helps verification. A VLM handles unusual tables and tables with merged cells or text inside charts, but it is not deterministic and can change numbers. A common design is to use a layout parser for the structure and a VLM only to fill or check cells that the parser marked as unclear, then compare the two results for numeric cells.

## 111: How do you verify numbers extracted from a table?

Check row and column totals when the table has them. Compare numeric values with a second extractor and flag disagreements. Check units and signs, such as parentheses for negative values and currency symbols. Store both values with the flag, so a human reviewer can pick the right one. For financial or medical use, do not let a language model answer from an unverified number without showing the source cell.

## 112: How do you design a cleaning step that does not destroy information?

Keep the raw text and apply cleaning as a series of named transforms, each with its own version and input and output. Log what each transform removed, with counts and examples. Avoid aggressive rules such as dropping all lines with numbers, which removes tables. Make cleaning reversible by storing the raw output, so a bad rule can be fixed and the pipeline re-run without a new parse.

## 113: What is near-duplicate detection and how does MinHash work?

Near-duplicate detection finds documents that share most of their content, such as two versions of a policy with one clause changed. MinHash turns the set of shingles (for example, 5-word sequences) of a document into a short signature, where the chance that two documents share a signature value equals their Jaccard similarity. Locality-sensitive hashing groups signatures into buckets so you compare only likely pairs. The result is a cluster of near duplicates from which you keep one version or link them.

## 114: How would you implement MinHash in Node.js for a few million chunks?

Use a library such as the minhash or datasketch-style packages, or write the core in a worker thread. Pick a fixed number of hash functions, often 128, and compute them with a fast hash such as a 32-bit MurmurHash or xxHash. Store the signatures in a compact form, such as a typed array per document, and use LSH bands to find candidates. Run the job as a batch, not inline, since the work is CPU-heavy and not tied to a user request.

## 115: How do you choose between exact dedup and near dedup for RAG?

Exact dedup is cheap and safe, so do it first on file hashes and then on normalized text hashes. Near dedup is useful when many versions of similar content flood the results, such as the same article on several sites. It can also remove useful differences, such as a changed date or price, so use a threshold high enough to keep those changes or store the versions with a version field. Test the effect on retrieval before you turn it on for all content.

## 116: How do you handle deletions and right-to-be-forgotten requests?

Track the document's source and all derived records: raw files, page images, parser output, chunks, vectors, keyword entries, caches and backups. A deletion request triggers a job that removes each item and writes an audit record. Backups have their own retention rules, so document how long deleted data can stay there. Caches must be invalidated too, or old answers can still show the deleted text.

## 117: How do you protect sensitive data during ingestion?

Detect personal data and secrets early, with a rule set and a classifier, and store the result as metadata for access control. Apply access filters at retrieval time, so a user never gets chunks from documents they cannot read. Encrypt raw files and derived data at rest, and avoid sending sensitive pages to a third-party parser unless the contract allows it. Redact logs and traces, because they often outlive the data they describe.

## 118: How do you make access control work in a vector index?

Store the document's access labels, such as tenant ID, group IDs or a permission hash, in each chunk's metadata. At query time, add a filter for the user's groups to the vector search. Filters must run inside the search, not after it, or the top results may be empty for a user who sees few documents. Permission changes in the source system need a sync job that updates the metadata, and the job needs its own monitoring because a stale permission is a security bug.

## 119: How would you handle a source system that sends changes as a stream?

Consume the change feed, such as a database change log or a webhook stream, and convert each event into an ingestion job keyed by document ID. Order matters: apply events for one document in sequence, for example by partitioning the queue by document ID. Store a cursor or offset so a restart resumes from the last committed event. Handle deletes and out-of-order events by comparing version numbers rather than trusting arrival order.

## 120: What is a schema for the ingestion job payload and why version it?

The payload is the contract between the producer and the worker. It should include a schema version, document ID, source reference, content hash, requested parser and an idempotency key. Versioning lets you add fields without breaking older workers during a rolling deploy. Validate the payload on entry with a schema library such as zod, and send invalid messages to the dead letter queue with the validation errors.

## 121: How do you run a large parser upgrade without downtime?

Run the new parser version in shadow mode on a sample of documents, and compare outputs with the old version using the evaluation set. Then write the new chunks under a new parser version key, with the old version still serving queries. Switch the query alias from the old to the new version when the results are good, and delete the old chunks in a later job. Keep the old version available for rollback until the switch is stable.

## 122: How do you size a worker pool for OCR and parsing?

Measure the time per page and the memory per job for each parser, under realistic documents. CPU-bound parsers need about one worker per core, and memory-heavy parsers may need one worker per container with a set memory limit. Include the time for downloads and uploads, which can dominate for small files. Use the queue backlog and the arrival rate to set autoscaling, and leave headroom for retries and bursts.

## 123: What does the Docling pipeline options object control?

In the Python Docling library, pipeline options control which models run, such as the layout model, table structure model, OCR engine and whether pictures are described or formulas are enriched. Turning off OCR for born-digital PDFs saves a lot of time. Table structure mode can trade accuracy for speed. Set the options once for a converter instance and reuse the instance, because loading models is slow. Record the option values with the parser version, since they change the output.

## 124: How would you expose ingestion status to users without leaking internal errors?

Return a small, stable set of states, such as queued, processing, ready and failed, and a user-safe message for failures. Keep the stack trace and the internal error codes in logs. Give support staff a view with the full details, limited by their role. Send webhooks or events with the same states, so clients can update their UI without polling.

## 125: What is a semantic chunking approach and what are its costs?

Semantic chunking splits text where the meaning changes, found by comparing the embeddings of neighboring sentences and cutting at large drops in similarity. It can keep topics together better than fixed sizes. The costs are an embedding call per sentence, more variance in chunk size and harder debugging. Use it only after a simpler structure-aware chunker has been measured and found lacking.

## 126: How do you evaluate chunking choices?

Build a test set of questions with the source passages that should answer them. Measure recall at k for retrieval, and measure answer quality with a judge model or human review. Compare chunk sizes, overlap values and structure rules on the same set. Track the number of chunks and the index size too, since a setting that wins by two points but triples storage may not be worth it.

## 127: How do you recover from partial parses of very large documents?

Split the document into page ranges before parsing, such as 50 pages per job, and track each range as a child job. A failed range retries alone, and the successful ranges stay. When all ranges finish, a merge step stitches the output, fixes page numbers and handles content that crosses range boundaries, such as a table split between two ranges. Without this design, one bad page can force a full re-parse of a 2,000-page file.

## 128: How do you handle tables that span pages?

The parser may output two table blocks, one at the bottom of page 4 and one at the top of page 5, with the header repeated or missing. Detect continuation by matching column counts and the position of the blocks at the page edges. Merge them into one logical table, keep both page numbers in the metadata and store the header once. Test this on financial reports, where long tables are common.

## 129: How do you deal with scanned documents that have skewed or noisy pages?

Preprocess the images before OCR: deskew, despeckle, binarize with an adaptive threshold and crop borders. Use a resolution of at least 300 DPI for OCR of small text. Libraries such as sharp can do many of these steps in Node.js, and OpenCV bindings can do more. Check that preprocessing helps on your test set, because some steps, such as hard thresholding, remove light text in faded scans.

## 130: What is the cost of a VLM pass compared with OCR, and how do you reason about it?

Cost per page includes the image tokens, the output tokens and retries. A VLM pass can cost many times more than a classic OCR call, and output tokens often cost more than input tokens. Estimate the cost by sampling pages, measuring the token counts and multiplying by the expected page volume. Include the cost of human review for the failures. Use this to decide which page types get a VLM and which do not.

## 131: How do you set up a fallback chain of parsers?

Order the parsers from cheapest to most capable, and send a page to the next one only when the quality score of the previous result is below a threshold. Record every attempt, so you can see how often each parser is used and how often the fallback helps. Avoid a chain that always falls through to the most expensive parser, because that is the same as always paying for the expensive one.

## 132: What causes text order problems in Azure Document Intelligence results, and how do you fix them?

The result lists paragraphs in an order that is usually close to reading order but can be wrong for complex pages, such as sidebars or floating boxes. Use the paragraph roles and polygon positions to re-sort blocks inside each column. Treat page furniture such as pageHeader and pageFooter roles separately, and drop or tag them. Keep the original order in metadata, so you can diagnose wrong re-sorts later.

## 133: How do you choose the chunk boundary inside a table?

Tables should usually stay whole if they fit the limit. For big tables, split between rows, never inside a cell, and copy the header row into each chunk. Add a caption or the table title to each part. Store the row range in the metadata, so a citation can say "rows 40 to 80". Store the total row count too, so the model knows the table continues.

## 134: What is metadata enrichment and where does it happen?

Metadata enrichment adds fields to a document or chunk after parsing, such as a summary, a category, entities, dates, a language code or a quality score. It can run with a rule-based step, a small classifier or a language model. Keep enrichment separate from the parse and record the model name and prompt version. Enrichment output is an input to filters and ranking, so an error there can hide documents from search.

## 135: How do you use a language model for chunk summaries without hurting retrieval?

Generate a short summary or a set of questions for each chunk, and embed that text alongside the original chunk or in a separate index. Retrieval can match the questions, while the answer uses the original text, which keeps citations exact. Limit the cost by generating summaries only for long documents, and keep the summary prompt and model version in metadata. Test whether the summaries help, since they can add noise.

## 136: How do you handle updates to the embedding model?

Changing the embedding model means every vector must be recomputed, because vectors from different models are not comparable. Create a new index or a new vector field, backfill it in the background from stored chunks, and switch the query path when the backfill is complete. Store the model name in each record. Do not keep mixing two models in one index, since the similarity scores would not mean the same thing.

## 137: How do you avoid rebuilding the whole index for a chunker change?

Store the parsed structure, not only the chunks, so a new chunker can run from the stored tree. Keep the chunker version in the record, and run the new chunker over stored parses. The vector step still runs again for new chunks, but parsing and OCR, which are the slowest and most expensive steps, are skipped. Use chunk IDs derived from content hashes, so unchanged chunks keep their vectors.

## 138: How do you detect silent failures in the pipeline?

Silent failures produce output that looks fine but is wrong, such as a parser that returns only the first page, an empty table or a missing column. Add checks on counts: pages parsed compared with the page count of the file, text length per page compared with expected ranges, the number of tables compared with the number of table-like regions, and sample reviews. Alert when a parser's average quality score drops after a deploy.

## 139: What is a golden dataset for ingestion and how do you keep it up to date?

A golden dataset is a fixed set of source files with the expected parsed output or key facts, reviewed by people. It catches regressions when a parser, library or setting changes. Keep it small and varied, and add new cases when production shows a failure. Version the dataset, and store the expected outputs in a format that diffs cleanly, such as JSON with sorted keys.

## 140: How do you compare two parser outputs for regression testing?

Normalize both outputs first, for example by collapsing whitespace and applying the same Unicode normalization. Compare the text with an edit distance metric such as normalized Levenshtein distance per page, and compare table cells by their row and column keys. Report changes as a list with page numbers, and review the big ones by hand. Small diffs from whitespace or ordering are noise and should not fail the test.

## 141: How do you apply backpressure across a multi-region pipeline?

Each region has its own queue and workers, and the global producer checks each queue's depth before it sends jobs. A region with a long queue receives fewer jobs or sends them to another region with spare capacity, if data rules allow it. Monitor the queue age rather than only its size, because a short queue of slow jobs can still mean trouble. Keep the vector index writes close to the query region to reduce latency.

## 142: What is a saga and when would you use one in ingestion?

A saga is a sequence of local steps, each with a compensating action that undoes it if a later step fails. In ingestion, a saga might store a file, parse it, write chunks, write vectors and register the document. If vector writing fails, the compensating actions delete the chunks and the stored parse, and mark the document failed. Sagas suit long multi-service flows where a single transaction is not possible.

## 143: How do you test retries and backoff behavior in CI?

Use fake clocks to advance time without waiting, such as the sinon fake timers or the Vitest timer helpers. Inject errors from a fake parser with a set sequence, such as fail, fail, succeed. Check that the number of attempts, the delays and the final status match the policy. Also test that non-retryable errors skip retries. These tests prevent regressions that cause retry storms.

## 144: How do you monitor cost per document in production?

Tag each external call with the document ID, tenant and step. Multiply the units, such as pages, tokens or seconds of compute, by the unit price, and store the cost in a table. Add a dashboard for cost per page by parser and route. Alert when the average cost rises, since a changed document type or a broken router often shows up as a cost spike before it shows up as a quality problem.

## 145: How would you handle an ingestion pipeline that must be auditable for regulators?

Keep an immutable record of each document version, the hash, the parser version and settings, the output hash and the time of each step. Store logs in append-only storage with access controls. Make it possible to replay the pipeline for a past version and get the same chunks, given the same parser version. Document the process so an auditor can see who deleted what and when.

## 146: How do you handle concurrent edits to the same source document?

Two edits can arrive close together, and the second one may finish first. Use a version number or a timestamp from the source, and ignore any job whose version is older than the one already indexed. Lock the document ID during the write step, or use a compare-and-set update on the document record. Without this, an old version can overwrite a new one in the index.

## 147: What is a document graph and how does it help retrieval?

A document graph links chunks, sections, documents and entities with typed edges, such as "belongs to section", "cites" or "same table continues on page 5". Retrieval can follow edges to add context, such as the section heading or the next table part. It also helps with citations and with deleting all related records. Build it during ingestion from the structure tree and the metadata, and keep the edges in a table or a graph database.

## 148: How do you think about the trade-off between parsing fidelity and freshness?

A slow, high-fidelity parse can take minutes per document, while a fast text extraction takes seconds but loses structure. For news or chat logs, freshness may matter more, so index the fast version first and re-parse later in the background. For contracts or policies, the accuracy matters more than a few minutes of delay. Expose the state to users, so they know when a document is still being improved.

## 149: How would you design the ingestion pipeline for a product that accepts customer uploads in fifty file formats?

Start with a supported formats list and a clear rejection message for the rest. Detect the type by content, not extension. Route each format to a parser group, such as text, office, PDF, image or archive, and set limits per group. Unpack archives in a sandbox with limits on the number of files and the total size, to prevent zip bombs. Build a test suite with one or more sample files per format, and add the format to the list only when the tests pass.

## 150: What would you check first when a customer says that answers from their documents are wrong?

First find the document in the registry and check its status, parser version, last ingestion time and error history. Open the stored page image and the parsed output for the cited pages, and compare them. If the parsed text is wrong, the problem is in parsing, so check the parser route and quality score. If the parse is right but the answer is wrong, check the retrieval results and the chunk metadata, such as page numbers, heading paths and access filters. Keep a runbook for each step, so the next person can repeat the investigation.
