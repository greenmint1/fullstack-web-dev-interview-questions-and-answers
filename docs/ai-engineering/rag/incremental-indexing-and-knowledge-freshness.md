# Incremental Indexing and Knowledge Freshness Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about keeping a RAG index in sync with its source documents: 50 easy, 50 moderate and 50 advanced. Answers cover change detection, CDC with Postgres and Debezium, webhooks and polling, deletes and tombstones, re-embedding with blue/green indexes, TTL and recency, versioned documents and freshness monitoring. Code uses JavaScript and Node.js, and SQL for Postgres. The vector store examples use pgvector and Elasticsearch, and the notes are general enough to apply to other stores.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is incremental indexing in a RAG system?](#1-what-is-incremental-indexing-in-a-rag-system)
- [2: What is knowledge freshness?](#2-what-is-knowledge-freshness)
- [3: Why does a stale index cause wrong answers?](#3-why-does-a-stale-index-cause-wrong-answers)
- [4: What is the difference between a full reindex and an incremental update?](#4-what-is-the-difference-between-a-full-reindex-and-an-incremental-update)
- [5: What is a content hash and how is it used for change detection?](#5-what-is-a-content-hash-and-how-is-it-used-for-change-detection)
- [6: Which hash function should you use for change detection?](#6-which-hash-function-should-you-use-for-change-detection)
- [7: How do you hash a document in Node.js?](#7-how-do-you-hash-a-document-in-nodejs)
- [8: What is a stable chunk ID?](#8-what-is-a-stable-chunk-id)
- [9: Why should chunk IDs not be based only on array position?](#9-why-should-chunk-ids-not-be-based-only-on-array-position)
- [10: What is an upsert in a vector database?](#10-what-is-an-upsert-in-a-vector-database)
- [11: Why is a delete harder than an insert in an index?](#11-why-is-a-delete-harder-than-an-insert-in-an-index)
- [12: What is a tombstone?](#12-what-is-a-tombstone)
- [13: What is a source document ID?](#13-what-is-a-source-document-id)
- [14: When is a last modified timestamp not reliable for change detection?](#14-when-is-a-last-modified-timestamp-not-reliable-for-change-detection)
- [15: What is polling in the context of indexing?](#15-what-is-polling-in-the-context-of-indexing)
- [16: What is a webhook in the context of indexing?](#16-what-is-a-webhook-in-the-context-of-indexing)
- [17: What is change data capture (CDC)?](#17-what-is-change-data-capture-cdc)
- [18: What is a replication slot in Postgres?](#18-what-is-a-replication-slot-in-postgres)
- [19: What does wal_level set to logical mean?](#19-what-does-wal_level-set-to-logical-mean)
- [20: What is Debezium?](#20-what-is-debezium)
- [21: Why does the embedding model version matter for an index?](#21-why-does-the-embedding-model-version-matter-for-an-index)
- [22: What is re-embedding?](#22-what-is-re-embedding)
- [23: What is a blue/green index?](#23-what-is-a-bluegreen-index)
- [24: What is an index alias?](#24-what-is-an-index-alias)
- [25: What is a TTL on an indexed document?](#25-what-is-a-ttl-on-an-indexed-document)
- [26: What is recency boosting?](#26-what-is-recency-boosting)
- [27: What is a versioned document in a RAG index?](#27-what-is-a-versioned-document-in-a-rag-index)
- [28: What is a backfill?](#28-what-is-a-backfill)
- [29: What is staleness?](#29-what-is-staleness)
- [30: What is an idempotent indexing job?](#30-what-is-an-idempotent-indexing-job)
- [31: What is a dead-letter queue in an ingestion pipeline?](#31-what-is-a-dead-letter-queue-in-an-ingestion-pipeline)
- [32: What is the difference between at-least-once and exactly-once delivery for indexing?](#32-what-is-the-difference-between-at-least-once-and-exactly-once-delivery-for-indexing)
- [33: What is a manifest in an incremental indexing pipeline?](#33-what-is-a-manifest-in-an-incremental-indexing-pipeline)
- [34: What is a cursor or checkpoint in polling?](#34-what-is-a-cursor-or-checkpoint-in-polling)
- [35: Why should you store the source version on each chunk?](#35-why-should-you-store-the-source-version-on-each-chunk)
- [36: What is a namespace in a vector index?](#36-what-is-a-namespace-in-a-vector-index)
- [37: What is a soft delete compared with a hard delete?](#37-what-is-a-soft-delete-compared-with-a-hard-delete)
- [38: What is a chunking version?](#38-what-is-a-chunking-version)
- [39: What is a sync job in a RAG system?](#39-what-is-a-sync-job-in-a-rag-system)
- [40: How do you check that a webhook really came from the source?](#40-how-do-you-check-that-a-webhook-really-came-from-the-source)
- [41: What is an out-of-order event?](#41-what-is-an-out-of-order-event)
- [42: What is a dedupe key?](#42-what-is-a-dedupe-key)
- [43: What is an expires_at metadata field used for?](#43-what-is-an-expires_at-metadata-field-used-for)
- [44: Why should an answer show the date of the source?](#44-why-should-an-answer-show-the-date-of-the-source)
- [45: What is a source of truth in this context?](#45-what-is-a-source-of-truth-in-this-context)
- [46: What are the basic steps of an incremental indexing pipeline?](#46-what-are-the-basic-steps-of-an-incremental-indexing-pipeline)
- [47: Why use a canonical URL as an identifier for web content?](#47-why-use-a-canonical-url-as-an-identifier-for-web-content)
- [48: Why store the content hash next to each chunk record?](#48-why-store-the-content-hash-next-to-each-chunk-record)
- [49: Why do you need rate limits when embedding a large backfill?](#49-why-do-you-need-rate-limits-when-embedding-a-large-backfill)
- [50: How can you show users when a source was last indexed?](#50-how-can-you-show-users-when-a-source-was-last-indexed)

### Moderate Questions (51-100)

- [51: How do you detect changed files in a folder with hashes in Node.js?](#51-how-do-you-detect-changed-files-in-a-folder-with-hashes-in-nodejs)
- [52: How do you detect changes when the source is an HTTP API?](#52-how-do-you-detect-changes-when-the-source-is-an-http-api)
- [53: How do ETag and If-None-Match work for conditional fetches?](#53-how-do-etag-and-if-none-match-work-for-conditional-fetches)
- [54: How do you keep chunk IDs stable when a document is edited?](#54-how-do-you-keep-chunk-ids-stable-when-a-document-is-edited)
- [55: Why delete old chunks before upserting new ones of the same document?](#55-why-delete-old-chunks-before-upserting-new-ones-of-the-same-document)
- [56: How do you find documents whose hash changed in SQL?](#56-how-do-you-find-documents-whose-hash-changed-in-sql)
- [57: How do you compute adds, updates and deletes between two listings?](#57-how-do-you-compute-adds-updates-and-deletes-between-two-listings)
- [58: How do you make an ingestion job idempotent?](#58-how-do-you-make-an-ingestion-job-idempotent)
- [59: How can a Postgres trigger help track changes for indexing?](#59-how-can-a-postgres-trigger-help-track-changes-for-indexing)
- [60: What is the transactional outbox pattern?](#60-what-is-the-transactional-outbox-pattern)
- [61: How does logical replication differ from a trigger-based approach?](#61-how-does-logical-replication-differ-from-a-trigger-based-approach)
- [62: How do you create a publication for document tables in Postgres?](#62-how-do-you-create-a-publication-for-document-tables-in-postgres)
- [63: What is REPLICA IDENTITY and why does it matter for deletes?](#63-what-is-replica-identity-and-why-does-it-matter-for-deletes)
- [64: How do you handle a Debezium delete event?](#64-how-do-you-handle-a-debezium-delete-event)
- [65: What happens if a replication slot is not consumed?](#65-what-happens-if-a-replication-slot-is-not-consumed)
- [66: How do you check replication slot lag in Postgres?](#66-how-do-you-check-replication-slot-lag-in-postgres)
- [67: How should you design a webhook receiver?](#67-how-should-you-design-a-webhook-receiver)
- [68: How do you combine webhooks with polling?](#68-how-do-you-combine-webhooks-with-polling)
- [69: What is a reconciliation job?](#69-what-is-a-reconciliation-job)
- [70: How do you handle a document that moves or gets renamed?](#70-how-do-you-handle-a-document-that-moves-or-gets-renamed)
- [71: How do you re-embed the whole corpus when the model changes?](#71-how-do-you-re-embed-the-whole-corpus-when-the-model-changes)
- [72: How do you switch an Elasticsearch alias to a new index?](#72-how-do-you-switch-an-elasticsearch-alias-to-a-new-index)
- [73: How do you do blue/green cutover in a vector store without aliases?](#73-how-do-you-do-bluegreen-cutover-in-a-vector-store-without-aliases)
- [74: How do you implement TTL with a metadata filter in pgvector?](#74-how-do-you-implement-ttl-with-a-metadata-filter-in-pgvector)
- [75: How do you add recency boosting to a ranking score?](#75-how-do-you-add-recency-boosting-to-a-ranking-score)
- [76: Why can recency boosting hurt search results?](#76-why-can-recency-boosting-hurt-search-results)
- [77: How do you store document versions so that you can query them by date?](#77-how-do-you-store-document-versions-so-that-you-can-query-them-by-date)
- [78: How do you answer a question about what a document said on a past date?](#78-how-do-you-answer-a-question-about-what-a-document-said-on-a-past-date)
- [79: How do you avoid mixing chunks from two versions of a document in one answer?](#79-how-do-you-avoid-mixing-chunks-from-two-versions-of-a-document-in-one-answer)
- [80: How do you handle a failure halfway through indexing a document with 40 chunks?](#80-how-do-you-handle-a-failure-halfway-through-indexing-a-document-with-40-chunks)
- [81: How do you keep the source and the index consistent when the source changes during a run?](#81-how-do-you-keep-the-source-and-the-index-consistent-when-the-source-changes-during-a-run)
- [82: What is a watermark in polling?](#82-what-is-a-watermark-in-polling)
- [83: What is the watermark trap with updated_at?](#83-what-is-the-watermark-trap-with-updated_at)
- [84: How do you add a new field to the index without re-embedding everything?](#84-how-do-you-add-a-new-field-to-the-index-without-re-embedding-everything)
- [85: How do you rate limit an embedding backfill?](#85-how-do-you-rate-limit-an-embedding-backfill)
- [86: How do you measure staleness?](#86-how-do-you-measure-staleness)
- [87: Which metrics should an ingestion pipeline expose?](#87-which-metrics-should-an-ingestion-pipeline-expose)
- [88: How do you alert on a stuck pipeline?](#88-how-do-you-alert-on-a-stuck-pipeline)
- [89: How do you test an incremental indexer?](#89-how-do-you-test-an-incremental-indexer)
- [90: What happens when the embedding dimension changes?](#90-what-happens-when-the-embedding-dimension-changes)
- [91: How do you delete chunks when the vector store has no efficient delete by filter?](#91-how-do-you-delete-chunks-when-the-vector-store-has-no-efficient-delete-by-filter)
- [92: Why put a queue between the change feed and the embedding workers?](#92-why-put-a-queue-between-the-change-feed-and-the-embedding-workers)
- [93: How do you batch embedding calls to improve throughput?](#93-how-do-you-batch-embedding-calls-to-improve-throughput)
- [94: How do you handle a very large document that changes slightly?](#94-how-do-you-handle-a-very-large-document-that-changes-slightly)
- [95: How do you keep a keyword index in sync with a vector index?](#95-how-do-you-keep-a-keyword-index-in-sync-with-a-vector-index)
- [96: How do permission changes count as a freshness problem?](#96-how-do-permission-changes-count-as-a-freshness-problem)
- [97: Why keep tombstones for a while after a delete?](#97-why-keep-tombstones-for-a-while-after-a-delete)
- [98: How do you handle two workers that index the same document at the same time?](#98-how-do-you-handle-two-workers-that-index-the-same-document-at-the-same-time)
- [99: Should you re-index at the chunk level or the document level?](#99-should-you-re-index-at-the-chunk-level-or-the-document-level)
- [100: How do you handle concurrent edits to the same source document?](#100-how-do-you-handle-concurrent-edits-to-the-same-source-document)

### Advanced Questions (101-150)

- [101: How would you design an incremental indexing pipeline for 10 million documents with a 15-minute freshness target?](#101-how-would-you-design-an-incremental-indexing-pipeline-for-10-million-documents-with-a-15-minute-freshness-target)
- [102: How do you choose between CDC, webhooks and polling?](#102-how-do-you-choose-between-cdc-webhooks-and-polling)
- [103: Do you need exactly-once processing for an index?](#103-do-you-need-exactly-once-processing-for-an-index)
- [104: How would you configure a Debezium connector for Postgres?](#104-how-would-you-configure-a-debezium-connector-for-postgres)
- [105: How do you handle schema changes in a CDC stream?](#105-how-do-you-handle-schema-changes-in-a-cdc-stream)
- [106: How do you run a blue/green re-embed step by step?](#106-how-do-you-run-a-bluegreen-re-embed-step-by-step)
- [107: How do you compare two embedding models before the cutover?](#107-how-do-you-compare-two-embedding-models-before-the-cutover)
- [108: What goes wrong with dual writes to the old and new indexes?](#108-what-goes-wrong-with-dual-writes-to-the-old-and-new-indexes)
- [109: How do you handle writes that happen during a backfill?](#109-how-do-you-handle-writes-that-happen-during-a-backfill)
- [110: How do you run per-tenant backfills without starving other tenants?](#110-how-do-you-run-per-tenant-backfills-without-starving-other-tenants)
- [111: How do tombstones cause resurrection bugs at scale?](#111-how-do-tombstones-cause-resurrection-bugs-at-scale)
- [112: How do you ignore out-of-order events with a version guard?](#112-how-do-you-ignore-out-of-order-events-with-a-version-guard)
- [113: How do you write a conditional upsert with a version guard in Postgres?](#113-how-do-you-write-a-conditional-upsert-with-a-version-guard-in-postgres)
- [114: How do you handle deletes in an eventually consistent vector store?](#114-how-do-you-handle-deletes-in-an-eventually-consistent-vector-store)
- [115: How do you give a user read-your-writes freshness?](#115-how-do-you-give-a-user-read-your-writes-freshness)
- [116: How do you measure freshness in evaluations?](#116-how-do-you-measure-freshness-in-evaluations)
- [117: How would you define a freshness SLO for a RAG system?](#117-how-would-you-define-a-freshness-slo-for-a-rag-system)
- [118: How do you detect silent staleness when no event arrived?](#118-how-do-you-detect-silent-staleness-when-no-event-arrived)
- [119: How do you reconcile a large corpus efficiently?](#119-how-do-you-reconcile-a-large-corpus-efficiently)
- [120: How would you answer what a policy said on March 3 for a legal team?](#120-how-would-you-answer-what-a-policy-said-on-march-3-for-a-legal-team)
- [121: How do you choose between content-addressed and position-based chunk IDs?](#121-how-do-you-choose-between-content-addressed-and-position-based-chunk-ids)
- [122: What do you re-index when the chunking algorithm changes?](#122-what-do-you-re-index-when-the-chunking-algorithm-changes)
- [123: When is re-embedding cheaper than keeping old vectors?](#123-when-is-re-embedding-cheaper-than-keeping-old-vectors)
- [124: How do you avoid re-embedding a chunk that moved to a new position?](#124-how-do-you-avoid-re-embedding-a-chunk-that-moved-to-a-new-position)
- [125: How do you handle an embedding API outage during a CDC stream?](#125-how-do-you-handle-an-embedding-api-outage-during-a-cdc-stream)
- [126: How do you delete a document from a vector store with several million chunks?](#126-how-do-you-delete-a-document-from-a-vector-store-with-several-million-chunks)
- [127: How do semantic caches become stale, and how do you invalidate them?](#127-how-do-semantic-caches-become-stale-and-how-do-you-invalidate-them)
- [128: How do you keep a hybrid search index fresh in Elasticsearch?](#128-how-do-you-keep-a-hybrid-search-index-fresh-in-elasticsearch)
- [129: Why is a scheduled full reindex not enough for freshness?](#129-why-is-a-scheduled-full-reindex-not-enough-for-freshness)
- [130: How do you hash PDF content for change detection?](#130-how-do-you-hash-pdf-content-for-change-detection)
- [131: What should go into a canonical form before hashing?](#131-what-should-go-into-a-canonical-form-before-hashing)
- [132: A customer says the bot quotes a price from last year. How do you debug it?](#132-a-customer-says-the-bot-quotes-a-price-from-last-year-how-do-you-debug-it)
- [133: The bot answers with a page that was deleted yesterday. What do you check?](#133-the-bot-answers-with-a-page-that-was-deleted-yesterday-what-do-you-check)
- [134: Recall dropped after an embedding model upgrade. How do you diagnose it?](#134-recall-dropped-after-an-embedding-model-upgrade-how-do-you-diagnose-it)
- [135: The index is six hours behind, but the CDC lag metric shows zero. What is wrong?](#135-the-index-is-six-hours-behind-but-the-cdc-lag-metric-shows-zero-what-is-wrong)
- [136: How do you implement hard expiry for time-bounded content?](#136-how-do-you-implement-hard-expiry-for-time-bounded-content)
- [137: How would you rebuild the index: from the source or from the event log?](#137-how-would-you-rebuild-the-index-from-the-source-or-from-the-event-log)
- [138: How do you store index records so that freshness can be audited?](#138-how-do-you-store-index-records-so-that-freshness-can-be-audited)
- [139: Why can reading from a read replica produce stale snapshots during indexing?](#139-why-can-reading-from-a-read-replica-produce-stale-snapshots-during-indexing)
- [140: What is the right order for a backfill: newest first or oldest first?](#140-what-is-the-right-order-for-a-backfill-newest-first-or-oldest-first)
- [141: How do you trace one document through the pipeline?](#141-how-do-you-trace-one-document-through-the-pipeline)
- [142: How do you handle deletion requests under privacy laws like GDPR?](#142-how-do-you-handle-deletion-requests-under-privacy-laws-like-gdpr)
- [143: How do you protect against a mass delete caused by a broken source?](#143-how-do-you-protect-against-a-mass-delete-caused-by-a-broken-source)
- [144: How do you test freshness end to end in production?](#144-how-do-you-test-freshness-end-to-end-in-production)
- [145: How do you confirm that a vector store write is visible to queries?](#145-how-do-you-confirm-that-a-vector-store-write-is-visible-to-queries)
- [146: How do you run several embedding models at the same time?](#146-how-do-you-run-several-embedding-models-at-the-same-time)
- [147: How do you handle a source that sends many small changes per second?](#147-how-do-you-handle-a-source-that-sends-many-small-changes-per-second)
- [148: How do you handle chunks that are in the index but whose source is gone for a long time?](#148-how-do-you-handle-chunks-that-are-in-the-index-but-whose-source-is-gone-for-a-long-time)
- [149: What should a team do when the index and the source disagree during an incident?](#149-what-should-a-team-do-when-the-index-and-the-source-disagree-during-an-incident)
- [150: If you could add one thing to a RAG system for freshness, what would it be?](#150-if-you-could-add-one-thing-to-a-rag-system-for-freshness-what-would-it-be)

---

# Easy Questions (1-50)

## 1: What is incremental indexing in a RAG system?

Incremental indexing means you only process the documents that changed since the last run. New and edited documents are re-chunked and re-embedded, deleted documents are removed from the index, and everything else is left alone. It is much cheaper than rebuilding the whole index on every run, especially when the corpus is large and embedding calls cost money.

## 2: What is knowledge freshness?

Knowledge freshness is how closely the search index matches the current state of the source documents. A fresh index returns the latest policy, price or page. A stale index can return answers that were true last week but are wrong now. Freshness is measured as the delay between a change in the source and the moment that change is searchable.

## 3: Why does a stale index cause wrong answers?

The retriever only sees what is in the index. If a document was updated in the source but the index still holds the old chunks, the model gets old text as context and writes a confident answer based on it. The model cannot tell that the context is out of date, so the error looks like a normal answer.

## 4: What is the difference between a full reindex and an incremental update?

A full reindex reads every source document, chunks it, embeds it and writes a new index from scratch. An incremental update handles only the adds, edits and deletes since the last successful run. Full reindexes are simpler and self-healing, but they are slow and expensive. Incremental updates are fast, but they need reliable change tracking.

## 5: What is a content hash and how is it used for change detection?

A content hash is a fixed-length fingerprint of a document's text, usually SHA-256. You store the hash when you index a document. On the next run you hash the current text. If the hash is the same, the document did not change and you skip it. If the hash is different, you re-process the document.

## 6: Which hash function should you use for change detection?

Use SHA-256 for this. It is available in Node.js through the built-in crypto module, it is fast enough for text, and collisions are not a practical concern for this use. MD5 and SHA-1 still work for change detection, but SHA-256 is the normal default and avoids questions in a security review.

## 7: How do you hash a document in Node.js?

Use the crypto module from Node.js. Normalize the text first so that trivial changes such as line endings do not trigger a re-index.

```js
import { createHash } from "node:crypto";

export function contentHash(text) {
  const normalized = text.replace(/\r\n/g, "\n").trim();
  return createHash("sha256").update(normalized, "utf8").digest("hex");
}
```

## 8: What is a stable chunk ID?

A stable chunk ID is an identifier for a chunk that stays the same when the document is re-indexed, as long as the chunk's meaning is the same. It usually combines the source document ID with a section path or a position and a version scheme. Stable IDs let you upsert a chunk in place instead of deleting and re-creating it, and they keep citations and logs valid across runs.

## 9: Why should chunk IDs not be based only on array position?

If a chunk ID is just the chunk's index in the list (0, 1, 2 and so on), then inserting one paragraph near the top shifts every later chunk. Each shifted ID now points to different text, so the upsert overwrites the wrong vectors and the index quietly becomes wrong. Use an ID that is tied to the section path or to a content hash of the chunk instead.

## 10: What is an upsert in a vector database?

An upsert means insert the record if its ID does not exist, or update it if it does. For an index, you upsert each chunk by its stable ID with the new vector and metadata. This is what makes re-indexing a document safe to run more than once, since a repeated write replaces the same record instead of creating a duplicate.

## 11: Why is a delete harder than an insert in an index?

Inserts and updates come with the new content, so you know what to write. A delete only says a document is gone, so the index must know every chunk that belongs to that document. If your chunk IDs or metadata do not link chunks back to the source document, you cannot find all of them, and orphan chunks stay in the index and keep answering questions.

## 12: What is a tombstone?

A tombstone is a marker that records that something was deleted. In a log, it is a record with no value for a key, which tells consumers to remove the key. In an index, a tombstone can be a row or a flag that says the document was removed at a certain time, so that late or duplicate events do not bring it back.

## 13: What is a source document ID?

A source document ID is the stable identifier of a document in the system where it lives, such as a database primary key, a CMS entry ID or a file path. It is the key you use to link chunks back to their source. It should never change when the content changes, since the content is what changes, not the identity of the document.

## 14: When is a last modified timestamp not reliable for change detection?

A last modified timestamp can be unreliable for several reasons. Some systems only update it for certain edits and not for others, a bulk import may set it to the old value, and clocks on different machines can disagree. A transaction that commits late can also carry an older timestamp than a row you already processed. Use it as a hint, and confirm changes with a content hash when correctness matters.

## 15: What is polling in the context of indexing?

Polling means your indexer asks the source every few minutes whether anything changed since the last check, for example by calling an API with an updated_since filter. It is simple and works with almost any source. Its weaknesses are the delay between checks, the load it puts on the source, and the risk of missing changes if the filter is wrong.

## 16: What is a webhook in the context of indexing?

A webhook is an HTTP callback that the source sends to your service when something changes. It is push-based, so the update arrives within seconds and you do not have to poll. Webhooks can be lost or delivered twice, and they often arrive out of order, so the receiver must verify the request, store it and handle retries.

## 17: What is change data capture (CDC)?

Change data capture is a way to read the changes made to a database by reading its transaction log instead of querying its tables. Each insert, update and delete becomes an event with the old and new values. CDC is accurate because it sees every committed change, including deletes, and it puts little load on the query path of the database.

## 18: What is a replication slot in Postgres?

A replication slot is a server-side object that keeps track of how far a consumer has read the write-ahead log (WAL). Postgres keeps the WAL the slot still needs, so the consumer can resume without losing changes. The downside is that if the consumer stops reading, the WAL keeps growing and can fill the disk.

## 19: What does wal_level set to logical mean?

The wal_level setting controls how much information goes into the WAL. Setting it to logical adds enough row-level detail for logical decoding, which turns WAL entries into row changes that a consumer can read. You need this setting, usually with a restart, before you can create logical replication slots and publications.

## 20: What is Debezium?

Debezium is an open source platform for change data capture. It runs as a connector, often in Kafka Connect, and reads the database log for supported systems such as Postgres, MySQL and MongoDB. It turns each change into an event on a message stream, so your indexing workers can consume those events without querying the source database.

## 21: Why does the embedding model version matter for an index?

Each vector is only meaningful in the space of the model that produced it. Vectors from two different models, or from two versions of the same model, are not comparable, even when they have the same dimension. If you store the model ID with each vector, you can detect mixed indexes and plan a full re-embed when the model changes.

## 22: What is re-embedding?

Re-embedding means calling the embedding model again on text that was already indexed, and writing the new vectors. You re-embed when the model changes, when you change the chunking rules, or when the stored vectors are corrupted. It costs the same as the first embedding, so it is worth planning and batching carefully.

## 23: What is a blue/green index?

A blue/green index setup keeps two indexes side by side. The blue index serves live traffic, while the green index is built in the background with the new model or chunking. When the green index is ready and tested, traffic switches to it. The blue index stays around for a short time so you can roll back quickly if the new index has problems.

## 24: What is an index alias?

An alias is a name that points to one or more real indexes. Your application queries the alias instead of the index name. To switch versions, you move the alias from the old index to the new one, so the change takes effect for all new queries without a code change or a restart. Elasticsearch and several vector stores support aliases or similar named pointers.

## 25: What is a TTL on an indexed document?

TTL means time to live. It is the amount of time a document stays valid after it was indexed or published. When the TTL passes, the document should be removed or excluded from search. For example, a promotion that ends on Friday can carry an expires_at value so that search stops returning it after that time.

## 26: What is recency boosting?

Recency boosting raises the ranking score of newer documents so they show up first when relevance scores are close. It is useful for news, release notes and support tickets. It must be used with care, because some content, such as a reference manual or a legal definition, stays correct for years and should not be pushed down because it is old.

## 27: What is a versioned document in a RAG index?

A versioned document is a document that keeps more than one version in the index, each tagged with its version number or its effective dates. Versioning lets you answer questions about the past, such as what a policy said last March, and it also lets you remove old versions cleanly. Without versions, an edit overwrites the old text for good.

## 28: What is a backfill?

A backfill is a one-time or occasional job that processes a large set of existing records, usually to add a new field, a new model or missing data. Backfills read old records and run them through the pipeline. They need rate limits and checkpoints, because they can flood the embedding API and the database if they run without control.

## 29: What is staleness?

Staleness is the age of the indexed data compared with the source. It is often measured as the time between a source change and the moment the index reflects that change. A system where the newest document is indexed two minutes after it is saved has a staleness of about two minutes. Staleness is the main number to track for freshness.

## 30: What is an idempotent indexing job?

An idempotent job gives the same result if it runs once or many times with the same input. For indexing, this means upserting by stable ID, deleting by a known key and recording a version, so a retry after a crash does not create duplicates or lose data. Idempotency is what makes retries safe in an ingestion pipeline.

## 31: What is a dead-letter queue in an ingestion pipeline?

A dead-letter queue (DLQ) holds messages that failed too many times, so they do not block the rest of the stream. Examples include a document that the parser cannot read or an embedding request that keeps returning errors. A DLQ lets you inspect and replay failed items after fixing the cause, and it keeps a growing backlog of bad items from stopping all updates.

## 32: What is the difference between at-least-once and exactly-once delivery for indexing?

At-least-once delivery means every event arrives, but some may arrive more than once. Exactly-once delivery means each event is processed one time, which is hard to guarantee across systems. Most indexing pipelines use at-least-once delivery with idempotent writes, so a duplicate event just overwrites the same record and the final index is correct.

## 33: What is a manifest in an incremental indexing pipeline?

A manifest is a stored list of every indexed document with its source ID, content hash, version and last indexed time. The pipeline compares the current source listing with the manifest to find adds, updates and deletes. It is a simple, durable record of what the index contains, and it can live in a database table or a JSON file.

## 34: What is a cursor or checkpoint in polling?

A cursor is a saved position that says how far the polling job has read, such as the last updated_at value or a page token. The next poll starts from that position, so it does not re-read everything. The cursor must be saved only after the batch is safely processed, otherwise a crash can skip records.

## 35: Why should you store the source version on each chunk?

Storing the source version on each chunk tells you exactly which copy of the document a chunk came from. This makes it possible to delete the old version's chunks after the new version is written, to show users which revision an answer used, and to debug a wrong answer by checking the version history.

## 36: What is a namespace in a vector index?

A namespace is a partition inside a vector index that separates records, for example by tenant, language or environment. Queries only search one namespace at a time. Namespaces make it easier to re-index one partition without touching the others, and they can make deleting a whole tenant's data simpler.

## 37: What is a soft delete compared with a hard delete?

A soft delete marks a record as deleted, for example with a deleted_at timestamp, and keeps it in storage. A hard delete removes the row or the vectors for good. Soft deletes make it possible to undo a mistake and to handle late events, but the index must filter out deleted records in every query, and data still exists until a cleanup job removes it.

## 38: What is a chunking version?

A chunking version is a number stored with each chunk that says which chunking rules created it, such as chunk size, overlap and splitter type. If you change the rules, you increase the version. Then you can find all chunks made with the old rules and re-index them, instead of guessing which chunks were made with which settings.

## 39: What is a sync job in a RAG system?

A sync job is a scheduled or event-driven task that brings the index in line with the source. It finds changes, runs them through chunking and embedding, writes the results and removes deleted documents. Sync jobs are the operational core of incremental indexing, and their health is what the freshness metrics measure.

## 40: How do you check that a webhook really came from the source?

Most providers sign the request body with a shared secret using HMAC. Your receiver computes the HMAC of the raw body and compares it with the signature header using a constant-time comparison. Reject the request if the signature does not match or if the timestamp is too old, which blocks replayed requests.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifySignature(rawBody, signatureHex, secret) {
  const expected = createHmac("sha256", secret).update(rawBody).digest();
  const received = Buffer.from(signatureHex, "hex");
  return (
    received.length === expected.length && timingSafeEqual(received, expected)
  );
}
```

## 41: What is an out-of-order event?

An out-of-order event arrives after a newer event for the same document. For example, an update from 10:00 may arrive after the update from 10:05. If the worker writes whatever arrives last, the index ends up with the older content. You prevent this by comparing a version or sequence number and ignoring events that are older than the stored one.

## 42: What is a dedupe key?

A dedupe key is a value that identifies an event uniquely, such as the source ID plus the version or the Postgres log sequence number (LSN). The worker keeps a record of keys it has processed and skips any event it has seen. Dedupe keys make at-least-once delivery behave like exactly-once for the index.

## 43: What is an expires_at metadata field used for?

An expires_at field stores the time after which a chunk should no longer be returned. Queries add a filter such as expires_at greater than now, so expired content disappears from results even before a cleanup job removes it. This is the simplest way to implement TTL in a vector store that supports metadata filters.

## 44: Why should an answer show the date of the source?

A date on the answer helps the user judge whether the information is current. It is especially useful for policies, prices and API docs. The date should come from the source document's version or effective date, not from the time the index was built, since the build time says nothing about the content.

## 45: What is a source of truth in this context?

The source of truth is the system that holds the official content, such as a CMS, a database or a Git repository. The index is a derived copy. When the two disagree, the source of truth wins, and the index should be rebuilt or repaired from it. Keeping this rule clear helps the team decide what to fix first in an incident.

## 46: What are the basic steps of an incremental indexing pipeline?

A typical pipeline detects changed documents, loads their new content, extracts and cleans the text, chunks it with stable IDs, embeds the changed chunks, upserts the new chunks, deletes chunks that no longer exist and updates the manifest. It runs these steps in batches and records progress after each batch, so a failure only repeats the unfinished part.

## 47: Why use a canonical URL as an identifier for web content?

A canonical URL gives each web page one identity, even when the same page is reachable through many addresses with tracking parameters or different casing. Using it as the source ID prevents duplicate chunks for one page. When a page moves, you can map the old URL to the new one and move its record instead of creating a new document.

## 48: Why store the content hash next to each chunk record?

Storing the hash with each chunk lets you check whether a chunk changed without reading the source again. It also lets you skip re-embedding a chunk whose text is unchanged when its document is re-indexed. The hash is a cheap way to decide which work is needed, and it is useful in audits.

## 49: Why do you need rate limits when embedding a large backfill?

Embedding APIs have limits on requests per minute and tokens per minute. A backfill that sends thousands of requests at once will hit these limits, get errors and may slow down the live traffic that shares the same key. A rate limit and a concurrency cap keep the backfill steady and leave room for normal sync jobs.

## 50: How can you show users when a source was last indexed?

Store a last indexed time for each source, not only for the whole index, and show that time next to answers or in a status page. You can also show the last time the sync job ran successfully. This tells users how fresh the answer is and gives support staff a quick way to spot a stuck pipeline.

# Moderate Questions (51-100)

## 51: How do you detect changed files in a folder with hashes in Node.js?

Walk the folder, hash each file's contents, and compare the result with the manifest from the last run. Files with a new path are adds, files with a different hash are updates, and manifest entries with no matching file are deletes. Hash the bytes only after a cheap check like size and modified time, so you skip reading files that clearly did not change.

```js
import { readdir, readFile, stat } from "node:fs/promises";
import { join } from "node:path";
import { createHash } from "node:crypto";

export async function scanFolder(root) {
  const files = {};
  const walk = async (dir) => {
    for (const entry of await readdir(dir, { withFileTypes: true })) {
      const full = join(dir, entry.name);
      if (entry.isDirectory()) await walk(full);
      else if (entry.isFile()) {
        const bytes = await readFile(full);
        files[full] = createHash("sha256").update(bytes).digest("hex");
      }
    }
  };
  await walk(root);
  return files;
}
```

## 52: How do you detect changes when the source is an HTTP API?

Use the API's change feed or filter if it has one, such as updated_since or a sync token. If it does not, use HTTP caching headers. Store the ETag or Last-Modified value per document and send it back in If-None-Match or If-Modified-Since. A 304 Not Modified response means the document is unchanged, which costs almost nothing.

## 53: How do ETag and If-None-Match work for conditional fetches?

The server sends an ETag header with a response, which is a version token for that representation. Your client stores it. On the next request, the client sends it as If-None-Match. If the content has not changed, the server replies with 304 and no body. This saves bandwidth and avoids re-processing documents that did not change.

```js
async function fetchIfChanged(url, storedEtag) {
  const res = await fetch(url, {
    headers: storedEtag ? { "If-None-Match": storedEtag } : {},
  });
  if (res.status === 304) return { changed: false };
  if (!res.ok) throw new Error(`Fetch failed: ${res.status}`);
  return {
    changed: true,
    etag: res.headers.get("etag"),
    body: await res.text(),
  };
}
```

## 54: How do you keep chunk IDs stable when a document is edited?

Build the chunk ID from the source ID and a section path, such as the heading chain, plus the position of the chunk inside that section. A small edit in one paragraph then keeps most IDs the same. If you use the content hash of each chunk in the ID, any edit changes the ID, so you need to decide whether that is what you want. Many teams use the section path for the ID and the content hash as a separate field.

## 55: Why delete old chunks before upserting new ones of the same document?

If the new version of a document has fewer chunks than the old version, the extra old chunks stay in the index after the upsert. They still answer questions with old text. Deleting all chunks for the source document, or deleting the ones whose IDs are not in the new set, keeps the index equal to the new version. The delete and the upsert should run in one logical step, so queries do not see a half-written document.

## 56: How do you find documents whose hash changed in SQL?

If you keep the current hash in the source table and the indexed hash in a manifest table, join them on the source ID and filter on a difference. Rows with no manifest entry are new, and rows whose hashes differ are updated.

```sql
SELECT s.id, s.content_hash
FROM source_documents AS s
LEFT JOIN index_manifest AS m ON m.source_id = s.id
WHERE m.source_id IS NULL
   OR m.content_hash <> s.content_hash;
```

## 57: How do you compute adds, updates and deletes between two listings?

Convert both listings into maps keyed by source ID. Anything in the new map and not the old one is an add. Anything in both with different hashes is an update. Anything in the old map and not the new one is a delete. This diff step is pure logic, so it is easy to unit test and it should run before any embedding calls.

```js
export function diffManifest(previous, current) {
  const adds = [];
  const updates = [];
  const deletes = [];
  for (const [id, hash] of current) {
    if (!previous.has(id)) adds.push(id);
    else if (previous.get(id) !== hash) updates.push(id);
  }
  for (const id of previous.keys()) {
    if (!current.has(id)) deletes.push(id);
  }
  return { adds, updates, deletes };
}
```

## 58: How do you make an ingestion job idempotent?

Use stable IDs for every write, so the same input produces the same records. Upsert instead of insert. Delete by source ID before writing the new chunks, or write a new version and switch to it atomically. Record the version you processed, so a retry knows that it already did the work. A job that can run twice without harm is much easier to operate.

## 59: How can a Postgres trigger help track changes for indexing?

A trigger can write a row to an outbox table on every insert, update or delete of a source table. The indexer reads the outbox in order and processes the changes. Triggers work on any Postgres setup without logical replication, but they add write cost to every transaction and need care to avoid a second write loop when the indexer updates the source.

```sql
CREATE TABLE doc_outbox (
  id          bigserial PRIMARY KEY,
  doc_id      text        NOT NULL,
  op          text        NOT NULL,
  changed_at  timestamptz NOT NULL DEFAULT now()
);

CREATE OR REPLACE FUNCTION record_doc_change() RETURNS trigger AS $$
BEGIN
  INSERT INTO doc_outbox (doc_id, op)
  VALUES (COALESCE(NEW.id, OLD.id), TG_OP);
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER documents_outbox
AFTER INSERT OR UPDATE OR DELETE ON documents
FOR EACH ROW EXECUTE FUNCTION record_doc_change();
```

## 60: What is the transactional outbox pattern?

The transactional outbox pattern writes the change event to an outbox table in the same transaction as the business change. Either both commit or neither does, so the indexer never sees an event for a change that was rolled back, and it never misses a change that was saved. A separate relay process reads the outbox and publishes the events, then marks them as sent.

## 61: How does logical replication differ from a trigger-based approach?

Logical replication reads the WAL that the database already writes, so it adds little load to each transaction and it sees every committed change, including changes made by tools that skip triggers. Triggers run inside each transaction and add write cost. Logical replication needs server settings and a slot, and triggers need only schema changes, so the choice depends on what your hosting allows.

## 62: How do you create a publication for document tables in Postgres?

A publication lists the tables whose changes are sent to logical replication consumers. You create it once, then point the consumer at it. Keep the publication small, with only the tables the indexer needs, so unrelated writes do not produce events.

```sql
CREATE PUBLICATION doc_index_pub FOR TABLE documents, document_sections;
```

## 63: What is REPLICA IDENTITY and why does it matter for deletes?

REPLICA IDENTITY controls which old column values Postgres writes for updates and deletes. The default uses the primary key only, so a delete event carries the ID and nothing else. If the indexer needs other old values, such as the old tenant ID, set the identity to FULL, which records the whole old row at the cost of more WAL.

```sql
ALTER TABLE documents REPLICA IDENTITY FULL;
```

## 64: How do you handle a Debezium delete event?

Debezium marks each row change with an op field: c for create, u for update, r for snapshot read and d for delete. For d, the before field holds the old row, and after is null. The worker uses the ID from before to delete every chunk for that document. Debezium can also send a tombstone record with a null value after the delete, which Kafka compaction uses, so consumers should ignore records with a null value.

## 65: What happens if a replication slot is not consumed?

Postgres keeps all WAL that the slot has not confirmed. If the consumer stops, is slow or is removed without dropping the slot, the WAL grows until the disk is full. The database can then stop accepting writes. Alert on slot lag, and drop slots that are no longer used.

## 66: How do you check replication slot lag in Postgres?

Compare the current WAL position with the slot's confirmed flush position. A large and growing gap means the consumer is behind or stopped. The query below returns the lag in bytes for each slot.

```sql
SELECT slot_name,
       active,
       pg_size_pretty(
         pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)
       ) AS lag
FROM pg_replication_slots;
```

## 67: How should you design a webhook receiver?

Verify the signature, store the raw event in a durable queue or table, and return a 2xx response quickly. Do the embedding work in a background worker, not in the request. Dedupe on the event ID, since providers retry on timeouts. Return an error only when you want the provider to retry, and keep a dead-letter path for events that keep failing.

## 68: How do you combine webhooks with polling?

Use webhooks for speed and polling for safety. Webhooks give near real-time updates, while a periodic poll catches anything a webhook missed because it was lost, delivered late or sent while your service was down. The poll is cheap if it only asks for changes since the last cursor, and it gives you a second path to freshness.

## 69: What is a reconciliation job?

A reconciliation job compares the index with the source and fixes the differences. It looks for documents in the source missing from the index, index entries whose source no longer exists, and hashes that do not match. It is the safety net for lost events and bugs, and it should run on a schedule even when the event pipeline looks healthy.

## 70: How do you handle a document that moves or gets renamed?

If the source ID stays the same after a move, the update path handles it: the content hash may stay the same and only the URL metadata changes. If the source ID changes, the old record looks deleted and the new one looks added, which causes a full re-embed. Store a redirect or alias mapping from the old ID to the new one, so the pipeline can update metadata only.

## 71: How do you re-embed the whole corpus when the model changes?

Build the new index next to the old one, which is the blue/green approach. Run a backfill that reads every source document, chunks it with the current rules, embeds with the new model and writes into the new index. Keep the old index live. While the backfill runs, route new changes to both indexes. When the new index is complete and tested, switch the alias.

## 72: How do you switch an Elasticsearch alias to a new index?

Use the aliases API with an atomic actions list. Remove the alias from the old index and add it to the new one in the same call, so queries never see a moment with no alias.

```js
import { Client } from "@elastic/elasticsearch";

const client = new Client({ node: process.env.ES_URL });

export async function switchAlias(alias, oldIndex, newIndex) {
  await client.indices.updateAliases({
    actions: [
      { remove: { index: oldIndex, alias } },
      { add: { index: newIndex, alias } },
    ],
  });
}
```

## 73: How do you do blue/green cutover in a vector store without aliases?

If the store has no alias support, use two collections or namespaces with versioned names, such as docs_v2025_11 and docs_v2026_12. Keep the active name in a config table or environment setting. The application reads the name at startup or from a short-lived cache. Cutover changes the config value, and rollback changes it back.

## 74: How do you implement TTL with a metadata filter in pgvector?

Store expires_at on each chunk and add a filter in the query. Expired chunks are excluded immediately, even before a cleanup job deletes them. A partial index or a periodic delete keeps the table from filling with dead rows.

```sql
SELECT chunk_id, content, 1 - (embedding <=> $1) AS similarity
FROM doc_chunks
WHERE (expires_at IS NULL OR expires_at > now())
ORDER BY embedding <=> $1
LIMIT 10;
```

## 75: How do you add recency boosting to a ranking score?

Multiply the relevance score by a decay factor based on the age of the document. A half-life formula is easy to tune: after one half-life, the boost is half of its original value. Use a small weight so relevance still matters most.

```js
export function recencyBoost(
  relevance,
  updatedAt,
  halfLifeDays = 180,
  weight = 0.2,
) {
  const ageDays = (Date.now() - updatedAt.getTime()) / 86_400_000;
  const decay = Math.pow(0.5, ageDays / halfLifeDays);
  return relevance * (1 - weight + weight * decay);
}
```

## 76: Why can recency boosting hurt search results?

Recency favors new documents, but many useful documents do not get old in a meaningful way. A reference page for an API function or a legal definition can be correct for years, and pushing it down because of its age hides the right answer. Apply the boost per document type, and use a long half-life or no boost for evergreen content.

## 77: How do you store document versions so that you can query them by date?

Store one row per version with a validity range: valid_from and valid_to. The current version has valid_to set to infinity or null. Each chunk carries the version ID, so a query for a past date filters to the versions that were valid on that date. Close the old version's range when the new version is written.

```sql
CREATE TABLE doc_versions (
  version_id   bigserial PRIMARY KEY,
  source_id    text        NOT NULL,
  content_hash text        NOT NULL,
  valid_from   timestamptz NOT NULL,
  valid_to     timestamptz
);

SELECT version_id
FROM doc_versions
WHERE source_id = $1
  AND valid_from <= $2
  AND (valid_to IS NULL OR valid_to > $2);
```

## 78: How do you answer a question about what a document said on a past date?

Take the target date from the question, find the document versions valid on that date, and retrieve only chunks that belong to those versions. The answer should cite the version and its date. If the old version was deleted from the index, you need to keep it or restore it from the source history before the query can work.

## 79: How do you avoid mixing chunks from two versions of a document in one answer?

Include the version ID in the filter for each query, or use one version per query with a fixed current version pointer. If the index is updated while a query runs, the query can see new chunks for one part of a document and old chunks for another. Writing the new version under its own version ID and switching the pointer in one step avoids this.

## 80: How do you handle a failure halfway through indexing a document with 40 chunks?

Write the new chunks under the new version ID, so the old chunks keep serving queries. Only switch the document's current version pointer after all 40 chunks are written. If the job fails halfway, the partial new chunks are orphans that a cleanup job can remove, and the index still answers with the last complete version. Retrying the job then starts over safely.

## 81: How do you keep the source and the index consistent when the source changes during a run?

Read the source with a snapshot or a fixed watermark, so the whole run sees one consistent state. If the source keeps changing, the run sees some documents before the change and others after it. The change itself is not lost, because it appears in the next run or in the change feed. Record the watermark used, so you know exactly which state the index reflects.

## 82: What is a watermark in polling?

A watermark is the highest updated_at value that the job has processed. The next run asks for rows with updated_at greater than the watermark. The watermark is only moved forward after the batch is safely stored, so a crash does not skip rows.

## 83: What is the watermark trap with updated_at?

Two rows can commit with the same timestamp or with a timestamp older than the watermark. A transaction that started at 10:00 and committed at 10:05 can show updated_at of 10:00. If the watermark has already moved to 10:02, the job misses the change. The fix is to re-read a short overlap window, such as the last five minutes, and rely on the content hash to skip rows that did not change.

```sql
SELECT id, updated_at
FROM documents
WHERE updated_at > $1 - interval '5 minutes'
ORDER BY updated_at, id
LIMIT 500;
```

## 84: How do you add a new field to the index without re-embedding everything?

Only re-run the steps that depend on the new field. If the new field is metadata, such as a product category, write a metadata update for each chunk and leave the vector alone. If the field changes the text that gets embedded, you must re-embed. Keep a cheap update path for metadata so backfills do not spend embedding budget.

## 85: How do you rate limit an embedding backfill?

Use a concurrency cap and a token budget. Limit the number of in-flight requests, and pause when the provider returns rate limit errors, using exponential backoff with jitter. Keep the backfill on a separate queue or key from live syncs, so live freshness is not hurt.

```js
import pLimit from "p-limit";

const limit = pLimit(4);

export async function embedBatch(client, model, texts) {
  return Promise.all(
    texts.map((text) =>
      limit(() => client.embeddings.create({ model, input: text })),
    ),
  );
}
```

## 86: How do you measure staleness?

For each indexed document, compute the lag as the time between the source updated_at and the time the index was updated for that change. Report the p50, p95 and maximum lag for a time window. Also track the count of documents where the index hash differs from the source hash, which shows drift that the lag metric may miss.

## 87: Which metrics should an ingestion pipeline expose?

Track the staleness percentiles, the number of changes waiting in the queue, the age of the oldest unprocessed change, the sync job success and failure counts, the dead-letter queue size, the embedding error rate and the number of documents whose index hash does not match the source. Alert on the age of the oldest unprocessed change, since it shows the user-facing delay directly.

## 88: How do you alert on a stuck pipeline?

Alert when the sync job has not finished successfully within its expected interval, when the oldest pending change is older than the freshness target, and when the dead-letter queue grows. A job that runs but processes nothing can look healthy in the logs, so the alert should look at the output, such as the number of documents written.

## 89: How do you test an incremental indexer?

Write tests for the diff logic, the chunk ID rules and the delete path with small fixtures. Then write an end-to-end test that indexes a set of documents, changes one document, runs the sync again and checks that only that document's chunks changed. Include a test for a repeated run, which should produce no writes, and a test for a crash in the middle of a run.

## 90: What happens when the embedding dimension changes?

A vector index is created with a fixed dimension, so a new model with a different dimension needs a new index or collection. You cannot write the new vectors into the old one. Store the dimension and the model ID with the index, and check them at startup, so a mismatch fails fast instead of writing bad vectors.

## 91: How do you delete chunks when the vector store has no efficient delete by filter?

Keep a mapping from source document ID to the list of chunk IDs in your own database. To delete a document, read its chunk IDs from that mapping and delete them by ID in batches. This works even when the store charges for filtered deletes or runs them slowly.

## 92: Why put a queue between the change feed and the embedding workers?

The change feed produces events at the rate of your database writes, while embedding APIs have their own limits. A queue absorbs bursts, lets you scale workers separately and keeps the source database connection free. It also gives you retries and a dead-letter queue. Without a queue, a slow embedding call can block the replication stream and make the slot lag grow.

## 93: How do you batch embedding calls to improve throughput?

Group the chunks into batches sized by token count, not by item count, since providers limit tokens per request. Send each batch in one request when the API accepts an array of inputs. Then write the results in one bulk operation. Batching cuts request overhead, but a very large batch makes one failure cost more, so keep batches moderate.

## 94: How do you handle a very large document that changes slightly?

Chunk the new text and compare each new chunk's content hash with the stored hashes for that document. Only embed and upsert chunks with new hashes, and delete chunks that are no longer present. A one-word edit in a 300-page manual then costs one embedding call instead of a full re-embed.

## 95: How do you keep a keyword index in sync with a vector index?

Treat both indexes as derived copies of the same chunk records, and update them from the same job. If one write succeeds and the other fails, the two indexes disagree, so the job should retry the failed one using the same chunk version. A nightly reconciliation that compares chunk IDs and versions in both indexes catches drift.

## 96: How do permission changes count as a freshness problem?

If a user loses access to a document but the index still returns its chunks to that user, the system is stale in a way that matters more than wrong facts. Treat access changes as first-class events. Update the permission metadata quickly, and filter on it at query time, so a revoked user cannot see old chunks while the content is still being cleaned up.

## 97: Why keep tombstones for a while after a delete?

A late or duplicate event for an old version can arrive after the delete. Without a tombstone, the worker sees a version it does not know and writes the chunks back, which resurrects a deleted document. A tombstone with the deletion version stops that. Keep tombstones long enough to outlast the longest retry or replay window, then remove them in a cleanup job.

## 98: How do you handle two workers that index the same document at the same time?

Take a lock on the document before writing. In Postgres, a transaction-level advisory lock is a simple way to do this. The second worker either waits or gives up and retries later. The lock must be released when the transaction ends, so a crash does not leave the document locked forever.

```sql
SELECT pg_try_advisory_xact_lock(hashtext($1)) AS got_lock;
```

## 99: Should you re-index at the chunk level or the document level?

Re-index at the document level when the text changed a lot or the chunker is new, since it is simpler and avoids stale mixed chunks. Re-index at the chunk level when most of the document is the same and the document is large, since it saves embedding calls. Many systems start with document-level writes and add chunk-level diffs for large sources.

## 100: How do you handle concurrent edits to the same source document?

The source system decides the final content, so the index should follow the latest version it sees. Use the source version or updated_at to ignore older events, and never write an older version over a newer one. If the source has no version field, store the hash and treat a changed hash as a new version each time it differs.

# Advanced Questions (101-150)

## 101: How would you design an incremental indexing pipeline for 10 million documents with a 15-minute freshness target?

Use change events from the source, not full scans, and keep a periodic reconciliation for safety. Put a durable queue between the change feed and the workers, and batch embedding calls under a shared rate budget. Each document gets a stable ID, a content hash and a version. Writes are idempotent upserts, deletes use tombstones and the manifest is the source of truth for what is indexed. Measure the age of the oldest pending change and alert well before 15 minutes, since that number is what users feel.

## 102: How do you choose between CDC, webhooks and polling?

Choose by what the source gives you and what you must not miss. CDC is the most complete, since it sees every committed change including deletes, but it needs database access and operational work. Webhooks are fast and cheap, but they can be lost or duplicated and the source decides what to send. Polling is the simplest, but it adds delay and load, and it can miss changes without a reliable cursor. Most production systems use one primary path and a slower reconciliation path.

## 103: Do you need exactly-once processing for an index?

No, you need idempotent effects. The pipeline may process an event twice, but the result must be the same. Upserts by stable ID, deletes by source ID and version checks make repeats harmless. Exactly-once delivery across a queue, an embedding API and a vector store is very hard, and idempotent writes give the same final state without it.

## 104: How would you configure a Debezium connector for Postgres?

The connector needs the pgoutput plugin, a replication slot name, a publication and the list of tables to capture. The config below is a sketch that shows the main fields. Use a separate slot per consumer, and set the snapshot mode to a value that matches how you want the first load to behave.

```json
{
  "name": "docs-postgres-cdc",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "db.internal",
    "database.port": "5432",
    "database.dbname": "cms",
    "topic.prefix": "cms",
    "plugin.name": "pgoutput",
    "slot.name": "doc_index_slot",
    "publication.name": "doc_index_pub",
    "table.include.list": "public.documents,public.document_sections"
  }
}
```

## 105: How do you handle schema changes in a CDC stream?

A new column in the source shows up in the events, but the indexer may not expect it. Make the consumer tolerant of unknown fields, and version the mapping from events to chunks. A column that changes the text to embed should trigger a re-index of the affected documents, while a column used only for metadata needs a metadata update. Test schema changes in staging with real events before rolling them out.

## 106: How do you run a blue/green re-embed step by step?

Create the green index with the new model and dimension. Backfill it from the source in batches with a rate budget. During the backfill, route every new change to both indexes, so green does not fall behind. Once the backfill catches up, compare green and blue on a golden set of questions. Shift a small share of queries to green, watch quality and latency, then move the alias fully. Keep blue for a rollback window before deleting it.

## 107: How do you compare two embedding models before the cutover?

Build a golden set of real questions with the documents that should answer them. For each question, run retrieval on both indexes and measure recall at k, mean reciprocal rank and the overlap of the top results. Then check the answers on a sample using a judge or human review. Compare latency and cost too, since a better model that doubles the vector size can cost more to store and query.

## 108: What goes wrong with dual writes to the old and new indexes?

If the write to one index succeeds and the other fails, the two indexes diverge. A retry may write one of them again, which is fine for an idempotent upsert, but a missed write leaves the index wrong. Dual writes also need one place to decide the content version. Use a single change log that both indexes read from, so each index replays the same events with its own consumer and position.

## 109: How do you handle writes that happen during a backfill?

The backfill reads a snapshot at a point in time, so changes after that point are missed. Record the change feed position when the backfill starts, then replay all changes after that position into the new index once the backfill is done. Idempotent upserts with versions make the overlap between the snapshot and the replay safe, since the newer version wins.

## 110: How do you run per-tenant backfills without starving other tenants?

Use a fair queue keyed by tenant, so each tenant gets a share of the workers. Set a per-tenant concurrency limit and a global embedding rate limit. Schedule big tenants in smaller slices. Without this, one large tenant can take all the embedding budget and push live freshness for other tenants past their target.

## 111: How do tombstones cause resurrection bugs at scale?

If the tombstone is removed too early, a late event for an older version can arrive after the cleanup and write the chunks back. The document looks alive again in search, even though the source deleted it. Keep tombstones at least as long as the longest possible replay or retry window, and compare the event version with the tombstone version before writing. A reconciliation job should also check deleted IDs against the source.

## 112: How do you ignore out-of-order events with a version guard?

Store the version of the last applied event for each document, and only apply an event whose version is newer. For Postgres sources, the log sequence number (LSN) of the change works as an ordering value. For other sources, use the source's version or updated_at, with the hash as a tie breaker. The check and the write must happen in one transaction, so two workers cannot both pass the check.

## 113: How do you write a conditional upsert with a version guard in Postgres?

Use INSERT with ON CONFLICT, and add a WHERE clause that only updates when the incoming version is newer. The statement then does nothing for stale events. Do this for the manifest table, and make the vector write depend on the result, so a stale event does not write its vectors.

```sql
INSERT INTO index_manifest (source_id, source_version, content_hash, indexed_at)
VALUES ($1, $2, $3, now())
ON CONFLICT (source_id) DO UPDATE
SET source_version = EXCLUDED.source_version,
    content_hash   = EXCLUDED.content_hash,
    indexed_at     = now()
WHERE index_manifest.source_version < EXCLUDED.source_version
RETURNING source_id;
```

If the statement returns no row, the event was stale and the worker should skip the vector work.

## 114: How do you handle deletes in an eventually consistent vector store?

After a delete request, the store may still return the deleted vectors for a short time. Do not treat the delete as complete just because the call returned. Filter results against the manifest or the tombstone table at query time, so a deleted document is excluded even while the store catches up. Then run a background check that confirms the vectors are gone.

## 115: How do you give a user read-your-writes freshness?

If a user edits a document and asks a question a few seconds later, the index may not have the edit yet. One option is to fetch the user's recent edits directly from the source and add them to the context for that session. Another is to block the write path until the index confirms the upsert, which works for small edits and rare cases. Choose based on how often this happens and how much latency you can add.

## 116: How do you measure freshness in evaluations?

Build a set of questions whose answers changed recently, with the date of each change. Run the system and check whether the answer uses the new value. Track a stale answer rate, which is the share of these questions that return the old value. Run the set after each sync and after each model change, so freshness regressions show up in a test, not in a support ticket.

## 117: How would you define a freshness SLO for a RAG system?

Define it per source type, since a support article and a financial price feed need different targets. For example, 95 percent of changes to policy documents should be searchable within 15 minutes. Track the percentage of changes that meet the target over a rolling window. Set an error budget, and use it to decide when to slow feature work and fix the pipeline.

## 118: How do you detect silent staleness when no event arrived?

Some changes never produce an event, because of a bug, a bulk import that skips triggers or a missed webhook. Run a reconciliation job that compares source hashes or version numbers with the manifest. For large sources, compare bucketed checksums first, then drill into the buckets that differ. This finds drift the event path cannot see.

## 119: How do you reconcile a large corpus efficiently?

Split the source ID space into buckets, such as by a hash of the ID modulo 1024. For each bucket, compute a checksum over the IDs and hashes in the source and in the manifest. Compare the bucket checksums. Only the buckets that differ need a row-by-row comparison. This turns a full comparison of millions of rows into a small number of checks.

## 120: How would you answer what a policy said on March 3 for a legal team?

Keep every version of the policy with its valid_from and valid_to dates, as described in the versioning answer. Retrieve only chunks from the version valid on that date, and show the version ID and date in the answer. Keep the old versions in cold storage if the index drops them, and make sure the retention policy follows the legal hold rules. The audit log should record which version each answer used.

## 121: How do you choose between content-addressed and position-based chunk IDs?

A content-addressed ID is a hash of the chunk text, so the same text always has the same ID, which helps with deduplication and caching. But any edit creates a new ID, which breaks citations and makes tracking changes harder. A position-based ID stays stable across small edits but can point to different text after a large change. Many systems use a stable logical ID for citations and a content hash for change detection.

## 122: What do you re-index when the chunking algorithm changes?

A new chunker changes the boundaries of the chunks, so every document needs re-chunking and re-embedding. Store the chunker version with each chunk, run the new chunker on all documents in a blue/green index and switch when ready. A minor change that only affects one document type can be limited to that type, if the chunker version is stored per document type.

## 123: When is re-embedding cheaper than keeping old vectors?

Re-embedding costs money once, while old vectors cost storage and may have worse quality over time. If the new model gives much better recall, or if the old model is retired, re-embedding is worth it. If the new model gains little, keep the old vectors and re-embed only when the content changes. Compare the one-time cost with the monthly difference in quality or storage to decide.

## 124: How do you avoid re-embedding a chunk that moved to a new position?

Cache embeddings by a hash of the chunk text together with the model ID. When a chunk moves, its text and model are the same, so the cache returns the old vector and no API call is made. The cache key must include the model ID and the embedding settings, so a model change does not reuse old vectors by mistake.

```js
import { createHash } from "node:crypto";

export function embeddingCacheKey(modelId, text, dimensions) {
  const digest = createHash("sha256").update(text, "utf8").digest("hex");
  return `emb:${modelId}:${dimensions}:${digest}`;
}
```

## 125: How do you handle an embedding API outage during a CDC stream?

Stop consuming new events when the queue is full, so the backlog stays in the queue and the database retains WAL in the slot. Use a circuit breaker to pause calls to the embedding API and retry with backoff. Alert on the slot lag, because a long outage makes WAL grow. When the API comes back, drain the backlog at a controlled rate, so the recovery does not trigger rate limits.

## 126: How do you delete a document from a vector store with several million chunks?

Deleting by a filter can scan the whole index, which is slow and may be costly. Keep the list of chunk IDs for each document in your own table, and delete by ID in batches. Run the batches in the background and track progress, so a crash can resume. Confirm the delete by querying the IDs again after the batches finish.

## 127: How do semantic caches become stale, and how do you invalidate them?

A semantic cache returns a saved answer for a similar question. When the source changes, the saved answer may be wrong even though the question is the same. Store the source version IDs used by each cached answer. When a source version is replaced or deleted, remove every cached answer that used it. Set a short TTL on cached answers as a backstop.

## 128: How do you keep a hybrid search index fresh in Elasticsearch?

Elasticsearch makes new documents searchable after the index refreshes, which is one second by default through index.refresh_interval. For freshness, the refresh interval is a minor factor, since the sync job's queue delay is usually larger. Use the bulk API for writes, and only refresh manually when a user-facing read must see a write immediately, since frequent refreshes add load.

## 129: Why is a scheduled full reindex not enough for freshness?

A nightly full reindex means a change can wait up to 24 hours. Full reindexes also drift from the source, because the run takes hours and the source changes during the run. They are useful as a periodic rebuild that fixes drift, but they cannot be the only freshness path. Combine a fast incremental path with an occasional full rebuild.

## 130: How do you hash PDF content for change detection?

Hashing the PDF bytes can flag a change when only the file metadata changed, such as a creation date, which causes needless re-indexing. Hash the extracted text after normalization instead. The extraction step must be stable, since a change in the extraction library can change every hash. Store the extractor version with the hash, so an extraction upgrade triggers a deliberate re-index.

## 131: What should go into a canonical form before hashing?

Normalize line endings, Unicode form and trailing whitespace, and remove fields that change without a content change, such as timestamps in a footer. Decide whether metadata that affects retrieval, such as a title or a category, is part of the hash. If it is, a title change triggers re-embedding even when the body is the same. Write the rules down, since a change to them invalidates every stored hash.

## 132: A customer says the bot quotes a price from last year. How do you debug it?

Start with the answer: find the chunks it cited and their source IDs. Check the manifest for those IDs, and compare the indexed hash with the current source hash. If they differ, the update did not reach the index, so check the queue and the sync job logs for that ID. If the hashes match and the old price is still wrong, the source itself has the old value, or the chunk was never removed from an old version. Fix the cause, then run a targeted re-index and add the case to the golden set.

## 133: The bot answers with a page that was deleted yesterday. What do you check?

Check whether the delete event was received, and whether a tombstone or a soft delete exists for the document ID. Next check that every chunk for the document was removed, not only the main one. Look at whether a cache returns the old answer, and whether the alias or read replica points to an index that missed the delete. Finally check for a resurrection path, where a late event wrote the chunks back.

## 134: Recall dropped after an embedding model upgrade. How do you diagnose it?

Check that the index was built with the same model as the query encoder, since a mismatch gives poor results without an error. Confirm that the alias points to the new index and that the dimension matches. Run the golden set on both indexes to see whether the drop is in retrieval or in the answer step. If the chunker changed too, separate its effect from the model's effect by re-embedding with the old model on the new chunks.

## 135: The index is six hours behind, but the CDC lag metric shows zero. What is wrong?

The lag metric may only measure the database to queue step, not the queue to index step. Check the age of the oldest message in the queue and the time each worker last wrote successfully. A worker that is stuck, a dead-letter queue that grows, or a consumer that reads events but skips them would all produce this result. Measure freshness at the end of the pipeline, not only at the start.

## 136: How do you implement hard expiry for time-bounded content?

Filtering on expires_at in queries hides expired content, but the data still exists and a bug in the filter exposes it. For content that must disappear, run a job that deletes expired chunks and tombstones the documents. Keep the filter as a second guard, so a delay in the job does not show expired content.

## 137: How would you rebuild the index: from the source or from the event log?

Rebuilding from the source gives the current state with no dependence on old events, but it reads everything and depends on the source being complete. Rebuilding from an event log is faster for some cases, but it depends on the log being complete and on the event format never changing. Most teams rebuild from the source, and keep the event log for debugging and short replays.

## 138: How do you store index records so that freshness can be audited?

Store the source ID, chunk ID, content hash, source version, model ID, dimension, chunker version, indexed time and deletion time. The schema below is a starting point for a Postgres-backed manifest. With these fields, you can answer which version each chunk came from, when it was indexed and which model made its vector.

```sql
CREATE TABLE index_chunks (
  chunk_id        text        PRIMARY KEY,
  source_id       text        NOT NULL,
  source_version  bigint      NOT NULL,
  content_hash    text        NOT NULL,
  model_id        text        NOT NULL,
  dimensions      int         NOT NULL,
  chunker_version int         NOT NULL,
  indexed_at      timestamptz NOT NULL DEFAULT now(),
  deleted_at      timestamptz
);

CREATE INDEX index_chunks_source_idx ON index_chunks (source_id);
```

## 139: Why can reading from a read replica produce stale snapshots during indexing?

A replica lags behind the primary, so a read from it can miss recent commits. If the indexer records the replica's position as its watermark, it will skip the changes that were not yet on the replica when it read. Read the change feed from the primary, or record the replica's replay position and check that it is ahead of the watermark before advancing.

## 140: What is the right order for a backfill: newest first or oldest first?

Newest first gets the most useful content into the index early, which helps users while the backfill runs. Oldest first is simpler to resume and reason about, and it suits data with fixed sort order. For a freshness problem, newest first is usually better, since recent content is what users ask about most. Either way, record the position, so the backfill can stop and resume.

## 141: How do you trace one document through the pipeline?

Give each change a trace ID at the source, such as the outbox row ID or the LSN, and carry it through every stage. Log the trace ID with the time at each step: received, queued, embedded, written and verified. Then you can measure the time spent at each stage and find where a change stalled. Without this, the pipeline's total delay is hard to break down.

## 142: How do you handle deletion requests under privacy laws like GDPR?

A right-to-erasure request means the personal data must be removed from the index and from backups or logs, within the legal deadline. A tombstone alone is not enough, because the text still exists in storage. Hard delete the chunks and vectors, purge them from caches and derived stores, and record the request and the completion for the audit trail. Check that backups have a retention window that ends in a known time.

## 143: How do you protect against a mass delete caused by a broken source?

If the source API returns an empty list by mistake, a naive sync deletes everything. Add a guard that stops the run when the number of deletes is above a threshold, such as 20 percent of the index, and asks for a human check. Keep the previous manifest for a rollback window, so an accidental delete can be undone quickly.

## 144: How do you test freshness end to end in production?

Create canary documents that the test system updates every few minutes, with a known phrase in each version. A probe runs a query for the phrase and checks that the answer shows the newest version within the target time. The probe result feeds the freshness dashboard and the alerts. It catches problems that the internal metrics can miss, since it uses the same path as users.

## 145: How do you confirm that a vector store write is visible to queries?

Many stores are eventually consistent, so a successful upsert call may not be visible yet. After the write, poll a query by the chunk's ID or a known vector, with a short timeout, and only mark the document as indexed when the record is visible. For high-volume pipelines, do this check on a sample instead of every write, and track how long visibility takes.

## 146: How do you run several embedding models at the same time?

Put the model ID in the index name or in a field on every record, and query the index for the model that the current request uses. This allows A/B tests and gradual migration. The cost is double storage and double embedding work during the overlap, so set an end date for the old model and remove its vectors when the test ends.

## 147: How do you handle a source that sends many small changes per second?

Batch the events in short windows, such as one or two seconds, and merge the changes for the same document so only the final version is processed. This saves embedding calls, since a document edited ten times in a minute only needs one embedding. Keep the window short, so freshness stays within the target.

## 148: How do you handle chunks that are in the index but whose source is gone for a long time?

Orphan chunks come from missed deletes, failed partial writes or bugs in the chunk mapping. Run an orphan scan that finds chunks whose source ID is not in the source, using the manifest and the source listing. Delete the orphans in a batch job with a log of what was removed. Track the orphan count as a metric, since a rising count shows a bug in the delete path.

## 149: What should a team do when the index and the source disagree during an incident?

First, decide which system is the source of truth for the document, then stop the pipeline for that document if it is writing bad data. Check the last successful version in the manifest and the source's audit history. Repair the index from the source with a targeted re-index, and confirm the fix with the canary and the golden set. Write a short note on the cause and add a test for the case.

## 150: If you could add one thing to a RAG system for freshness, what would it be?

I would add an end-to-end freshness probe that measures the time from a source change to a correct answer. It uses the same path as users, so it catches failures in queues, workers, aliases and caches that internal metrics miss. The probe needs a small set of canary documents and a dashboard, and it gives the team a single number to track and to set targets for.
