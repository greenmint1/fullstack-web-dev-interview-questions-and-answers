# Agent Memory Interview Questions and Answers

_Last updated: December 9, 2026_

150 agent memory interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers are not tied to one version of a library. Where code is shown, it is JavaScript and Node.js and uses the Claude memory tool, LangGraph.js (checkpointers and stores), Postgres and Redis. Mem0 and Letta are explained at the concept level, since their SDK methods change between releases, so check their current docs before you copy a call.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why do agents need memory when the model already has a context window?](#1-why-do-agents-need-memory-when-the-model-already-has-a-context-window)
- [2: What is a thread in LangGraph.js?](#2-what-is-a-thread-in-langgraphjs)
- [3: What is a sliding window of messages?](#3-what-is-a-sliding-window-of-messages)
- [4: What is a summary buffer in conversation memory?](#4-what-is-a-summary-buffer-in-conversation-memory)
- [5: What is a session ID and where does it come from?](#5-what-is-a-session-id-and-where-does-it-come-from)
- [6: What is a memory store?](#6-what-is-a-memory-store)
- [7: What is a namespace in a memory store?](#7-what-is-a-namespace-in-a-memory-store)
- [8: What is the difference between a user ID and a thread ID?](#8-what-is-the-difference-between-a-user-id-and-a-thread-id)
- [9: What is a checkpoint?](#9-what-is-a-checkpoint)
- [10: What does a checkpointer save, and what does it not save?](#10-what-does-a-checkpointer-save-and-what-does-it-not-save)
- [11: What fields does a memory record usually have?](#11-what-fields-does-a-memory-record-usually-have)
- [12: What is memory extraction?](#12-what-is-memory-extraction)
- [13: What is memory retrieval?](#13-what-is-memory-retrieval)
- [14: What is memory injection?](#14-what-is-memory-injection)
- [15: What is entity memory?](#15-what-is-entity-memory)
- [16: What is a user profile memory?](#16-what-is-a-user-profile-memory)
- [17: What is working memory?](#17-what-is-working-memory)
- [18: What does an episode record contain?](#18-what-does-an-episode-record-contain)
- [19: What is a time-to-live (TTL) on a memory?](#19-what-is-a-time-to-live-ttl-on-a-memory)
- [20: What is memory deduplication?](#20-what-is-memory-deduplication)
- [21: Why are timestamps stored with memories?](#21-why-are-timestamps-stored-with-memories)
- [22: What is provenance for a memory?](#22-what-is-provenance-for-a-memory)
- [23: What is a confidence score on a memory?](#23-what-is-a-confidence-score-on-a-memory)
- [24: What is memory consolidation?](#24-what-is-memory-consolidation)
- [25: What is forgetting in agent memory?](#25-what-is-forgetting-in-agent-memory)
- [26: What is the difference between storing raw messages and storing facts?](#26-what-is-the-difference-between-storing-raw-messages-and-storing-facts)
- [27: What does it mean to persist agent state between runs?](#27-what-does-it-mean-to-persist-agent-state-between-runs)
- [28: How should you choose memory keys?](#28-how-should-you-choose-memory-keys)
- [29: Why do memory writes need a schema?](#29-why-do-memory-writes-need-a-schema)
- [30: What is top-k retrieval?](#30-what-is-top-k-retrieval)
- [31: What is a filter in a memory search?](#31-what-is-a-filter-in-a-memory-search)
- [32: What is recall in memory retrieval?](#32-what-is-recall-in-memory-retrieval)
- [33: What is precision in memory retrieval?](#33-what-is-precision-in-memory-retrieval)
- [34: How is a memory different from a document in RAG?](#34-how-is-a-memory-different-from-a-document-in-rag)
- [35: Is the chat history array a kind of memory?](#35-is-the-chat-history-array-a-kind-of-memory)
- [36: Why does the message role matter for memory?](#36-why-does-the-message-role-matter-for-memory)
- [37: Should tool results be stored in memory?](#37-should-tool-results-be-stored-in-memory)
- [38: What is the difference between code-controlled and model-controlled memory?](#38-what-is-the-difference-between-code-controlled-and-model-controlled-memory)
- [39: What operations does the Claude memory tool support?](#39-what-operations-does-the-claude-memory-tool-support)
- [40: How is a checkpoint different from a store in LangGraph.js?](#40-how-is-a-checkpoint-different-from-a-store-in-langgraphjs)
- [41: What is thread-scoped memory?](#41-what-is-thread-scoped-memory)
- [42: What is user-scoped memory?](#42-what-is-user-scoped-memory)
- [43: What is agent-scoped memory?](#43-what-is-agent-scoped-memory)
- [44: What is a token budget for memory?](#44-what-is-a-token-budget-for-memory)
- [45: What is memory summarization?](#45-what-is-memory-summarization)
- [46: What is a memory write policy?](#46-what-is-a-memory-write-policy)
- [47: What is a memory read policy?](#47-what-is-a-memory-read-policy)
- [48: What is a memory snapshot?](#48-what-is-a-memory-snapshot)
- [49: Why does an agent forget a fact after a restart?](#49-why-does-an-agent-forget-a-fact-after-a-restart)
- [50: What is the difference between memory and a cache?](#50-what-is-the-difference-between-memory-and-a-cache)

### Moderate Questions (51-100)

- [51: How do you keep only the last N messages without breaking tool call pairs?](#51-how-do-you-keep-only-the-last-n-messages-without-breaking-tool-call-pairs)
- [52: How do you build a summary buffer in Node.js?](#52-how-do-you-build-a-summary-buffer-in-nodejs)
- [53: How do you keep per-thread memory with MemorySaver in LangGraph.js?](#53-how-do-you-keep-per-thread-memory-with-memorysaver-in-langgraphjs)
- [54: What changes when you move from MemorySaver to a Postgres checkpointer?](#54-what-changes-when-you-move-from-memorysaver-to-a-postgres-checkpointer)
- [55: How do you share facts across threads with a store?](#55-how-do-you-share-facts-across-threads-with-a-store)
- [56: How do you make sure a user cannot read another user's memory?](#56-how-do-you-make-sure-a-user-cannot-read-another-users-memory)
- [57: How does the Claude memory tool work end to end in a Node.js app?](#57-how-does-the-claude-memory-tool-work-end-to-end-in-a-nodejs-app)
- [58: What checks should a memory tool backend run on every path?](#58-what-checks-should-a-memory-tool-backend-run-on-every-path)
- [59: Should memory be injected on every turn or fetched through a tool?](#59-should-memory-be-injected-on-every-turn-or-fetched-through-a-tool)
- [60: How do you run vector search over memories with a user filter in Postgres?](#60-how-do-you-run-vector-search-over-memories-with-a-user-filter-in-postgres)
- [61: How do you deduplicate memories on write with embeddings?](#61-how-do-you-deduplicate-memories-on-write-with-embeddings)
- [62: How do you handle a fact that changed, like a new city?](#62-how-do-you-handle-a-fact-that-changed-like-a-new-city)
- [63: How do you expire memories with a TTL in Postgres?](#63-how-do-you-expire-memories-with-a-ttl-in-postgres)
- [64: How do you define a memory record schema with Zod?](#64-how-do-you-define-a-memory-record-schema-with-zod)
- [65: What does memory cost per turn?](#65-what-does-memory-cost-per-turn)
- [66: Where should the retrieval step sit in a LangGraph.js graph?](#66-where-should-the-retrieval-step-sit-in-a-langgraphjs-graph)
- [67: How do you test the memory write path?](#67-how-do-you-test-the-memory-write-path)
- [68: How do you let users see and delete their memories?](#68-how-do-you-let-users-see-and-delete-their-memories)
- [69: How do you store memories in Postgres with JSONB?](#69-how-do-you-store-memories-in-postgres-with-jsonb)
- [70: How would you use Redis for short-term conversation memory?](#70-how-would-you-use-redis-for-short-term-conversation-memory)
- [71: Which fields of a tool result should go into memory?](#71-which-fields-of-a-tool-result-should-go-into-memory)
- [72: When should preferences be structured and when should they be free text?](#72-when-should-preferences-be-structured-and-when-should-they-be-free-text)
- [73: How should time zones be handled in memory timestamps?](#73-how-should-time-zones-be-handled-in-memory-timestamps)
- [74: How do you isolate memory between tenants in a multi-tenant app?](#74-how-do-you-isolate-memory-between-tenants-in-a-multi-tenant-app)
- [75: How do you make memory writes safe to retry?](#75-how-do-you-make-memory-writes-safe-to-retry)
- [76: How do you rank memories by recency as well as relevance?](#76-how-do-you-rank-memories-by-recency-as-well-as-relevance)
- [77: How do you combine keyword and vector search for memory?](#77-how-do-you-combine-keyword-and-vector-search-for-memory)
- [78: What is an importance score and how is it different from confidence?](#78-what-is-an-importance-score-and-how-is-it-different-from-confidence)
- [79: How do you evict memories when a user has too many?](#79-how-do-you-evict-memories-when-a-user-has-too-many)
- [80: How do you resume a LangGraph.js run after a process restart?](#80-how-do-you-resume-a-langgraphjs-run-after-a-process-restart)
- [81: How do you read the current state of a thread?](#81-how-do-you-read-the-current-state-of-a-thread)
- [82: How do you correct the saved state after a human edits it?](#82-how-do-you-correct-the-saved-state-after-a-human-edits-it)
- [83: When should memory be written in a streaming response?](#83-when-should-memory-be-written-in-a-streaming-response)
- [84: How do you handle voice or image input in memory?](#84-how-do-you-handle-voice-or-image-input-in-memory)
- [85: How do you stop memory from recording facts about other people?](#85-how-do-you-stop-memory-from-recording-facts-about-other-people)
- [86: How do you use the Claude memory tool for many users?](#86-how-do-you-use-the-claude-memory-tool-for-many-users)
- [87: How do you measure whether the memory system is working?](#87-how-do-you-measure-whether-the-memory-system-is-working)
- [88: How do you scope memory to a project instead of a user?](#88-how-do-you-scope-memory-to-a-project-instead-of-a-user)
- [89: How do you version the records in a memory store?](#89-how-do-you-version-the-records-in-a-memory-store)
- [90: How do you do keyword search over memories without a vector database?](#90-how-do-you-do-keyword-search-over-memories-without-a-vector-database)
- [91: How do you show the user which memory an answer relied on?](#91-how-do-you-show-the-user-which-memory-an-answer-relied-on)
- [92: How do you hand memory to a sub-agent?](#92-how-do-you-hand-memory-to-a-sub-agent)
- [93: How do you run memory extraction in the background?](#93-how-do-you-run-memory-extraction-in-the-background)
- [94: How many memory writes should one turn be allowed to make?](#94-how-many-memory-writes-should-one-turn-be-allowed-to-make)
- [95: How do you keep agent notes about a code repository?](#95-how-do-you-keep-agent-notes-about-a-code-repository)
- [96: How do you make repeated memory reads cheap within one request?](#96-how-do-you-make-repeated-memory-reads-cheap-within-one-request)
- [97: How do you format store items into prompt text?](#97-how-do-you-format-store-items-into-prompt-text)
- [98: How do you choose between Redis and Postgres for short-term memory?](#98-how-do-you-choose-between-redis-and-postgres-for-short-term-memory)
- [99: How do you roll out a new memory extraction prompt safely?](#99-how-do-you-roll-out-a-new-memory-extraction-prompt-safely)
- [100: How do you handle a memory write that fails halfway through a graph run?](#100-how-do-you-handle-a-memory-write-that-fails-halfway-through-a-graph-run)

### Advanced Questions (101-150)

- [101: How do you handle concurrent writes to the same user profile?](#101-how-do-you-handle-concurrent-writes-to-the-same-user-profile)
- [102: How do you share memory between several agents without conflicts?](#102-how-do-you-share-memory-between-several-agents-without-conflicts)
- [103: What are Letta's memory blocks and how do they differ from a plain store?](#103-what-are-lettas-memory-blocks-and-how-do-they-differ-from-a-plain-store)
- [104: What is paging in MemGPT-style memory?](#104-what-is-paging-in-memgpt-style-memory)
- [105: How do you schedule consolidation without losing facts?](#105-how-do-you-schedule-consolidation-without-losing-facts)
- [106: How do you design bi-temporal memory?](#106-how-do-you-design-bi-temporal-memory)
- [107: How do you keep memory retrieval under a p95 latency budget?](#107-how-do-you-keep-memory-retrieval-under-a-p95-latency-budget)
- [108: How does memory interact with prompt caching?](#108-how-does-memory-interact-with-prompt-caching)
- [109: How do you migrate stored embeddings to a new embedding model?](#109-how-do-you-migrate-stored-embeddings-to-a-new-embedding-model)
- [110: How do you erase a user's memory from backups and checkpoints?](#110-how-do-you-erase-a-users-memory-from-backups-and-checkpoints)
- [111: How do you encrypt memory at rest without losing search?](#111-how-do-you-encrypt-memory-at-rest-without-losing-search)
- [112: How do you control the growth of checkpoints in Postgres?](#112-how-do-you-control-the-growth-of-checkpoints-in-postgres)
- [113: How do you handle large data in graph state?](#113-how-do-you-handle-large-data-in-graph-state)
- [114: How do you keep checkpoints readable after a code change?](#114-how-do-you-keep-checkpoints-readable-after-a-code-change)
- [115: How do you handle a memory store outage?](#115-how-do-you-handle-a-memory-store-outage)
- [116: How do you add a reranker to memory retrieval?](#116-how-do-you-add-a-reranker-to-memory-retrieval)
- [117: How do you order memory writes from several servers?](#117-how-do-you-order-memory-writes-from-several-servers)
- [118: How do you set retention for different types of memory?](#118-how-do-you-set-retention-for-different-types-of-memory)
- [119: How do you keep memory from reinforcing bias in user profiles?](#119-how-do-you-keep-memory-from-reinforcing-bias-in-user-profiles)
- [120: How do you debug a wrong memory that the agent recalled?](#120-how-do-you-debug-a-wrong-memory-that-the-agent-recalled)
- [121: How do you replay a LangGraph.js run from an earlier checkpoint?](#121-how-do-you-replay-a-langgraphjs-run-from-an-earlier-checkpoint)
- [122: How do you get exactly-once effects from a queue of memory writes?](#122-how-do-you-get-exactly-once-effects-from-a-queue-of-memory-writes)
- [123: How do you scale a memory store to millions of users?](#123-how-do-you-scale-a-memory-store-to-millions-of-users)
- [124: How do you handle a data access request for memory under GDPR?](#124-how-do-you-handle-a-data-access-request-for-memory-under-gdpr)
- [125: How do you stop memory from one feature leaking into another feature?](#125-how-do-you-stop-memory-from-one-feature-leaking-into-another-feature)
- [126: How do you split a limited token budget across memory sources?](#126-how-do-you-split-a-limited-token-budget-across-memory-sources)
- [127: How do you design memory for an offline-first mobile agent?](#127-how-do-you-design-memory-for-an-offline-first-mobile-agent)
- [128: How do you keep time-based expiry correct when clocks differ?](#128-how-do-you-keep-time-based-expiry-correct-when-clocks-differ)
- [129: How do you tune the balance between extraction recall and write precision?](#129-how-do-you-tune-the-balance-between-extraction-recall-and-write-precision)
- [130: How do you record lessons learned from failures without letting them pile up?](#130-how-do-you-record-lessons-learned-from-failures-without-letting-them-pile-up)
- [131: How do you design hierarchical memory: working, session and archival?](#131-how-do-you-design-hierarchical-memory-working-session-and-archival)
- [132: How do you keep memory writes and checkpoints consistent?](#132-how-do-you-keep-memory-writes-and-checkpoints-consistent)
- [133: How do you choose between embedding-based and model-based relevance checks?](#133-how-do-you-choose-between-embedding-based-and-model-based-relevance-checks)
- [134: How do you plan memory for an agent that runs for weeks?](#134-how-do-you-plan-memory-for-an-agent-that-runs-for-weeks)
- [135: How do you design memory reads and writes across regions?](#135-how-do-you-design-memory-reads-and-writes-across-regions)
- [136: How do you measure whether memory is stale in production?](#136-how-do-you-measure-whether-memory-is-stale-in-production)
- [137: How do you index episodes for later recall?](#137-how-do-you-index-episodes-for-later-recall)
- [138: How do you split a long conversation for episodic indexing?](#138-how-do-you-split-a-long-conversation-for-episodic-indexing)
- [139: How do you keep memory size bounded over a long agent lifetime?](#139-how-do-you-keep-memory-size-bounded-over-a-long-agent-lifetime)
- [140: How do you control who can read a memory shared between teammates?](#140-how-do-you-control-who-can-read-a-memory-shared-between-teammates)
- [141: How do you audit memory changes?](#141-how-do-you-audit-memory-changes)
- [142: How do you honor a user's request to turn memory off?](#142-how-do-you-honor-a-users-request-to-turn-memory-off)
- [143: How do you estimate the monthly cost of a memory system per user?](#143-how-do-you-estimate-the-monthly-cost-of-a-memory-system-per-user)
- [144: How do you version the memory extraction prompt?](#144-how-do-you-version-the-memory-extraction-prompt)
- [145: How do you handle an extraction job that keeps failing on one thread?](#145-how-do-you-handle-an-extraction-job-that-keeps-failing-on-one-thread)
- [146: How do you explain a wrong answer that came from an old fact?](#146-how-do-you-explain-a-wrong-answer-that-came-from-an-old-fact)
- [147: What is the risk of a memory search that returns too much data?](#147-what-is-the-risk-of-a-memory-search-that-returns-too-much-data)
- [148: How do you run a memory migration without taking the service down?](#148-how-do-you-run-a-memory-migration-without-taking-the-service-down)
- [149: How would you design memory for a multi-agent sales system with several teams?](#149-how-would-you-design-memory-for-a-multi-agent-sales-system-with-several-teams)
- [150: Scenario: a support agent refuses to help a customer because of a refund denied last year. How do you diagnose and fix it?](#150-scenario-a-support-agent-refuses-to-help-a-customer-because-of-a-refund-denied-last-year-how-do-you-diagnose-and-fix-it)

---

# Easy Questions (1-50)

## 1: Why do agents need memory when the model already has a context window?

The context window is limited, and it is empty at the start of every request. Long tasks and returning users create more history than fits, and the model cannot see yesterday's session unless your code puts it back into the prompt. Memory is the set of rules and storage that decides what to keep and what to load again.

## 2: What is a thread in LangGraph.js?

A thread is one ongoing conversation or run, identified by a `thread_id`. The checkpointer saves the state of each thread under that ID, so the run can continue later. A thread is not the same as a user: one user can have many threads.

```js
const config = { configurable: { thread_id: "order-support-42" } };

await graph.invoke(
  { messages: [{ role: "user", content: "Where is my order?" }] },
  config,
);
```

## 3: What is a sliding window of messages?

A sliding window keeps only the last N messages, or the last N tokens, and drops older ones before each model call. It is the simplest way to cap the size of a prompt. The cost is that anything said before the window is gone unless you saved it somewhere else.

## 4: What is a summary buffer in conversation memory?

A summary buffer replaces old messages with a running summary written by the model, and keeps the recent messages as they are. The summary is updated each time more messages fall out of the recent part. It keeps the gist of a long chat at a fraction of the tokens, but exact numbers and IDs often get lost, so store those as structured facts too.

## 5: What is a session ID and where does it come from?

A session ID is an identifier your app gives to a visit, a chat or a job so that requests can be grouped and resumed. It often comes from a cookie, a login session or a job queue. Many agent apps use the session ID as the thread ID, so the checkpointer can find the saved state for that visit.

## 6: What is a memory store?

A memory store is a place outside the model where memories are saved and searched later. It can be a key-value store, a SQL table, a document database or a vector index. The agent reads from it at the start of a task and writes to it when it learns something worth keeping.

## 7: What is a namespace in a memory store?

A namespace is a path that groups related memories, such as `["users", "u_123", "preferences"]`. Namespaces keep one user's memories away from another user's, because reads are scoped to a path. In the LangGraph.js store API, a namespace is an array of strings.

## 8: What is the difference between a user ID and a thread ID?

A user ID identifies a person, and it stays the same across all their conversations. A thread ID identifies one conversation, and a new one starts each time the user opens a new chat. Checkpoints are keyed by thread, while long-term facts are usually keyed by user.

## 9: What is a checkpoint?

A checkpoint is a saved snapshot of an agent's state at one step of a run. It holds the messages, variables and the next step to run. Checkpoints let a run pause, resume after a crash, or go back to an earlier step. LangGraph.js saves one for each step of a thread when a checkpointer is attached.

## 10: What does a checkpointer save, and what does it not save?

A checkpointer saves the graph state for each thread so that the thread can be continued. It is scoped to one thread, so it does not share facts between threads on its own. Facts that should be available in every thread need a store, which is a separate piece.

## 11: What fields does a memory record usually have?

A memory record usually has an ID, the content, a user or tenant ID, a type such as preference or fact, created and updated timestamps, and a source. Optional fields include a confidence score and an expiry time. Keep the content short so it is cheap to search and inject into a prompt.

```js
const memory = {
  id: "mem_01",
  userId: "u_123",
  type: "preference",
  content: "Prefers email over phone calls",
  source: "thread:order-support-42",
  createdAt: "2026-11-02T10:15:00Z",
  expiresAt: null,
};
```

## 12: What is memory extraction?

Memory extraction is the step where facts worth keeping are pulled out of a conversation or tool output and turned into memory records. The model can do this with a prompt that asks for structured output, or rules can do it for simple fields. It usually runs after the turn or at the end of a session, so it does not slow down the reply.

## 13: What is memory retrieval?

Memory retrieval is finding the memories that are relevant to the current request. Common methods are a direct key lookup, filtering by user, keyword search and vector similarity. Retrieval quality matters more than how many memories you store.

## 14: What is memory injection?

Memory injection means placing the retrieved memories into the prompt before the model answers. They usually go into the system prompt or a clearly labeled context block. A label such as "Known facts about this user" helps the model treat them as background and not as new instructions from the user.

## 15: What is entity memory?

Entity memory is organized around the things the agent talks about, such as people, companies, products or orders. Each entity has its own record, and new facts about it are added or updated over time. This lets the agent pull everything known about "Acme Corp" from one place, instead of searching through every past message.

## 16: What is a user profile memory?

A user profile memory is one structured document per user, with fields such as name, language, time zone and preferences. It is small and read on almost every request. It is updated when the user states a change, and a schema keeps its fields consistent.

## 17: What is working memory?

Working memory is the information the agent needs for the current step: the goal, the plan and the latest tool results. It lives in the prompt or in the graph state. It is usually cleared or compressed when the step or task ends.

## 18: What does an episode record contain?

An episode record describes one past task: what the user asked, the steps taken, the tools used, the outcome and any lesson learned. The agent can search episodes to see how a similar problem was solved before. Keep episodes short and link them to the thread or task ID they came from.

## 19: What is a time-to-live (TTL) on a memory?

A TTL is the time after which a memory expires and is deleted or ignored. It suits facts that go stale quickly, such as "user is traveling this week". Many stores support expiry natively. A TTL is not a deletion guarantee for personal data, so use an explicit delete for user erasure requests.

## 20: What is memory deduplication?

Deduplication means checking whether a similar memory already exists before saving a new one, and updating it instead of adding a copy. Without it, the store fills with many versions of "likes tea", and retrieval returns the same fact several times. Matching can use a normalized key, the exact text, or embedding similarity with a threshold.

## 21: Why are timestamps stored with memories?

Timestamps show when a fact was learned and when it was last confirmed. They help rank recent facts higher, expire old facts, and settle conflicts when two memories disagree. Store them in UTC, since the user's time zone can change.

## 22: What is provenance for a memory?

Provenance is the record of where a memory came from: the thread, message, tool call or document. It lets you show the user why the agent believes something, check the fact, and delete everything that was derived from one source. Store it with each record, not in logs that may be rotated away.

## 23: What is a confidence score on a memory?

A confidence score is a number that says how sure the system is that a memory is correct. A fact the user states directly usually gets a high score, and a guess from behavior gets a lower one. It can be used for ranking, or to ask the user before using a fact. A score written by a model is not a calibrated probability, so treat it as a rough signal.

## 24: What is memory consolidation?

Consolidation is merging, rewriting and cleaning up memories over time. For example, ten small notes about one project can become one summary record, with the originals removed or linked. It runs as a background job, not while the user waits, and it keeps the store small and easier to trust.

## 25: What is forgetting in agent memory?

Forgetting means removing or down-ranking memories on purpose. It can happen through expiry, a user deletion request, consolidation, or a rule such as dropping memories that have not been used in 180 days. It limits privacy risk and stops stale facts from shaping answers.

## 26: What is the difference between storing raw messages and storing facts?

Raw messages keep the exact wording, tone and context, but they are long and noisy. Facts are short and easy to search, but they lose nuance and depend on the extraction being right. Many systems keep raw logs for audit and facts for recall, and they treat the two differently in retention rules.

## 27: What does it mean to persist agent state between runs?

Persisting state means writing it to durable storage, such as Postgres, Redis, files or a managed service, at known points, and loading it when the next run starts. Variables held in process memory disappear when the process restarts or the container is replaced. Durable storage is what lets a run survive that.

## 28: How should you choose memory keys?

A memory key should be stable and unique within its namespace. A UUID works, and so does a normalized name such as `pref:language`. Stable keys let you update a record instead of creating a new one. Avoid keys built from the wording of the fact, because the wording changes every time the model rephrases it.

## 29: Why do memory writes need a schema?

A schema defines the shape of each record: the fields, their types and the allowed values. It stops the model from saving free-form text that cannot be searched, makes filters reliable, and makes later migrations safer. Validate each record with a library such as Zod before you write it.

## 30: What is top-k retrieval?

Top-k retrieval returns only the k most relevant memories, for example 5. It caps the number of tokens added to the prompt. If k is too small, the agent misses facts; if it is too large, the prompt fills with noise. Tune k using real queries from your logs.

## 31: What is a filter in a memory search?

A filter is a condition that narrows the search, such as `userId = u_123`, `type = preference`, or "not expired". Filters enforce scope and tenant boundaries, so they must run inside the store. Relying on the prompt to ignore other users' data is not a safe boundary.

## 32: What is recall in memory retrieval?

Recall is the share of the relevant memories that retrieval actually returns. Low recall means the agent forgets things it should have used. You can measure it against a set of test questions, where you already know which memories should come back.

## 33: What is precision in memory retrieval?

Precision is the share of returned memories that are actually relevant. Low precision wastes tokens and can confuse the model with unrelated facts. Recall and precision pull against each other: a wider search finds more relevant items but also more noise.

## 34: How is a memory different from a document in RAG?

A memory is a fact about a user, a task or the agent's own history, written by the system during use. A RAG document is source material written by someone else, such as product docs or a policy. Memories change often and need updates and deletes, while documents are usually re-indexed on a schedule.

## 35: Is the chat history array a kind of memory?

The message array is the transcript of one thread, sent to the model on each call. It is short-term memory, and it is lost when the thread ends unless you save it. Memory in the wider sense is anything kept beyond that array, and it can be used in new threads.

## 36: Why does the message role matter for memory?

Each message has a role such as system, user, assistant or tool. Retrieved facts usually belong in the system prompt or a clearly labeled context block, not in a user message. If memory is placed in a user turn, the model may treat it as something the user said, which can distort answers.

## 37: Should tool results be stored in memory?

Not in full. Tool results can be long, and they may contain sensitive data. Store the parts you need as a summary or structured fact, and drop the raw payload unless you need it for audit. In the transcript, keep each tool call and its result together, so the history stays valid for the model.

## 38: What is the difference between code-controlled and model-controlled memory?

In code-controlled memory, your app decides when and what to write. This is predictable and easy to audit. In model-controlled memory, the model calls a save tool when it thinks something is worth keeping. That is flexible, but it can write too much or the wrong things. Many systems use code for profile fields and the model for notes.

## 39: What operations does the Claude memory tool support?

The Claude memory tool is a client-side tool. The model can ask for `view`, `create`, `str_replace`, `insert`, `delete` and `rename` operations on files under the `/memories` path. Your app runs those operations against storage you control, and it returns the results. Anthropic does not keep the files for you.

## 40: How is a checkpoint different from a store in LangGraph.js?

The checkpointer saves step-by-step state for each thread, so a run can pause and resume. The store holds long-term items that any thread can read, organized by namespace. Use the checkpointer to answer "where was this run?" and the store to answer "what do we know about this user?"

## 41: What is thread-scoped memory?

Thread-scoped memory exists only inside one thread, usually the message history and intermediate state. A new thread starts empty. It is the default in most frameworks, and it is the safest choice when the facts only matter for one task.

## 42: What is user-scoped memory?

User-scoped memory is shared by all of one user's threads, such as preferences or past orders. Key it by the user ID so a new conversation still knows the user. The user ID should come from your authentication layer, never from text the model produced.

## 43: What is agent-scoped memory?

Agent-scoped memory belongs to the agent itself, such as tips about a tool or a shared playbook. It is shared across users, so it must never hold one user's private data. Review its contents as part of the release process, since it affects every user.

## 44: What is a token budget for memory?

A token budget is a fixed number of tokens you allow for retrieved memory in each prompt, such as 1,000. It decides how many memories can fit. You enforce it in code by counting tokens before injection. Without a budget, the prompt grows with each user's history and every call gets slower and more expensive.

## 45: What is memory summarization?

Memory summarization rewrites a large set of memories or a long conversation into a shorter text. It saves tokens but loses detail. Keep the original records or their IDs, so you can check the source when a summary looks wrong.

## 46: What is a memory write policy?

A write policy sets the rules for what gets saved, when, and by whom. For example: save explicit user preferences, never save card numbers, and write only after the user confirms. A written policy makes the behavior testable and easier to review.

## 47: What is a memory read policy?

A read policy sets when memory is loaded and how much. For example: always load the user profile, search episodes only for tasks similar to the current one, and cap the total tokens. Read policy and write policy are separate, and the read policy often has a bigger effect on cost and answer quality.

## 48: What is a memory snapshot?

A memory snapshot is a saved copy of the memory at one point in time. Teams take one before a risky change, such as a consolidation job or a schema migration, so they can roll back. In LangGraph, the checkpoint history of a thread works as a snapshot of that thread's state.

## 49: Why does an agent forget a fact after a restart?

If memory lives only in process memory or in an in-memory checkpointer, a restart clears it. The fix is to write memory to durable storage and load it by user or thread ID on the next start. This is a storage problem, not a model problem.

## 50: What is the difference between memory and a cache?

A cache stores computed results to save time. If you lose the cache, the system can rebuild it from the source. Memory stores facts the system may not be able to rebuild, such as what a user said last month. Losing a cache costs speed, while losing memory costs information.

# Moderate Questions (51-100)

## 51: How do you keep only the last N messages without breaking tool call pairs?

Cut the array at N, then move the start index back until the first kept message is not a tool result. A tool result without the assistant message that asked for it is invalid input for most model APIs.

```js
function trimHistory(messages, maxMessages) {
  let start = Math.max(0, messages.length - maxMessages);
  // Never start the window on a tool result. Move back to the call that made it.
  while (start > 0 && messages[start].role === "tool") start--;
  return messages.slice(start);
}
```

## 52: How do you build a summary buffer in Node.js?

Keep a summary string in state and a list of recent messages. When the list passes a limit, summarize the oldest half with a model call, merge the result into the summary, and drop those messages. The model call is the only slow part, so run it after the reply is sent when you can.

```js
async function compactHistory(state, summarize, limit = 20) {
  if (state.messages.length <= limit) return state;
  const old = state.messages.slice(0, limit / 2);
  const summary = await summarize(state.summary, old); // your model call
  return { summary, messages: state.messages.slice(limit / 2) };
}
```

## 53: How do you keep per-thread memory with MemorySaver in LangGraph.js?

Create a `MemorySaver`, pass it to `compile`, and give every call the same `thread_id`. The second call sees the messages from the first one. `MemorySaver` keeps checkpoints in process memory, so it is good for tests and local work only.

```js
import { MemorySaver } from "@langchain/langgraph";

const checkpointer = new MemorySaver();
const graph = builder.compile({ checkpointer });

const config = { configurable: { thread_id: "thread-1" } };
await graph.invoke(
  { messages: [{ role: "user", content: "Hi, I'm Dana." }] },
  config,
);
await graph.invoke(
  { messages: [{ role: "user", content: "What is my name?" }] },
  config,
);
```

## 54: What changes when you move from MemorySaver to a Postgres checkpointer?

The checkpoints survive restarts and can be shared by several servers. You use a Postgres-backed package such as `@langchain/langgraph-checkpoint-postgres`, create the saver from a connection string, and run its setup once. Everything else in the graph stays the same. Check the package docs for the current class and setup method names before you deploy.

## 55: How do you share facts across threads with a store?

Compile the graph with both a checkpointer and a store. Write facts into a namespace that includes the user ID, and read from the same namespace in any thread. The store is separate from the checkpointer, so a fact saved in one thread is visible in the next one.

```js
import { InMemoryStore } from "@langchain/langgraph";

const store = new InMemoryStore();
const graph = builder.compile({ checkpointer, store });

// Inside a node, using the user ID from config
const userId = config.configurable.user_id;
await store.put(["users", userId, "facts"], "language", {
  value: "Prefers Georgian",
});
const items = await store.search(["users", userId, "facts"], { limit: 5 });
```

`InMemoryStore` loses its data on restart, so use a persistent store class for production.

## 56: How do you make sure a user cannot read another user's memory?

Set the user ID in your server code from the authenticated session, and pass it into the graph config yourself. Never let the model choose the user ID or the namespace. Then every store call uses the scope your code set, and a prompt injection cannot change it.

## 57: How does the Claude memory tool work end to end in a Node.js app?

You add a tool entry with type `memory_20250818` and name `memory` to the request. When the model returns a `tool_use` block for it, your code runs the command (view, create, str_replace, insert, delete or rename) against files you store, and it sends back a `tool_result`. The loop repeats until the model answers. Your app owns the storage, so it also owns retention and access control.

```js
const tools = [{ type: "memory_20250818", name: "memory" }];
// Pass tools with your messages. When a tool_use block comes back with name "memory",
// run the command in your storage layer and return its output as a tool_result.
```

## 58: What checks should a memory tool backend run on every path?

Resolve the path against a fixed root, and reject anything that points outside it, including `..` segments and symlinks. Check the file size and the number of files per user. Keep each user in their own folder under the root, so one user's path can never point to another user's files.

```js
import path from "node:path";
import { realpath } from "node:fs/promises";

const MEMORY_ROOT = path.resolve("./memories");

function safePath(userId, memoryPath) {
  const userRoot = path.join(MEMORY_ROOT, userId);
  const full = path.resolve(
    userRoot,
    "." + memoryPath.replace(/^\/memories/, ""),
  );
  if (full !== userRoot && !full.startsWith(userRoot + path.sep)) {
    throw new Error("Path is outside the memory directory");
  }
  return full; // also call realpath on existing files to catch symlinks
}
```

## 59: Should memory be injected on every turn or fetched through a tool?

Injection means your code retrieves memory before each model call. It is predictable and costs tokens on every turn. A memory tool lets the model decide when to search, which saves tokens, but the model may skip a search it needed. A common mix is to always load a small profile and let the model search for the rest.

## 60: How do you run vector search over memories with a user filter in Postgres?

Use pgvector, store one embedding per memory, and filter by user and expiry in the same query. The filter has to be in the SQL, so the index only returns rows the user is allowed to see. The `<=>` operator orders by cosine distance.

```js
const { rows } = await pool.query(
  `SELECT content
     FROM memories
    WHERE user_id = $1
      AND (expires_at IS NULL OR expires_at > now())
    ORDER BY embedding <=> $2
    LIMIT $3`,
  [userId, `[${queryEmbedding.join(",")}]`, 5],
);
```

## 61: How do you deduplicate memories on write with embeddings?

Before inserting, search the same user's memories for the nearest neighbor. If its similarity is above a threshold, update that record instead of inserting a new one. The threshold depends on the embedding model, so calibrate it with pairs of sentences that should and should not match.

## 62: How do you handle a fact that changed, like a new city?

Do not silently overwrite the old fact. Mark the old record as superseded with an end time, insert the new one with a start time, and keep both for history. Only the current record goes into the prompt. If the change is unclear, ask the user to confirm before you replace it.

## 63: How do you expire memories with a TTL in Postgres?

Store an `expires_at` column, filter expired rows on every read, and run a scheduled job that deletes them. The read filter is what guarantees correctness, since the job may run late.

```sql
DELETE FROM memories WHERE expires_at IS NOT NULL AND expires_at < now();
```

## 64: How do you define a memory record schema with Zod?

Define the object once, and parse every write with it. Keep `content` length-limited, use an enum for `type`, and keep `confidence` between 0 and 1. A failed parse means the write is rejected and logged, not stored in a shape nobody expects.

```js
import { z } from "zod";

const MemoryRecord = z.object({
  userId: z.string().min(1),
  type: z.enum(["preference", "fact", "episode"]),
  content: z.string().max(500),
  confidence: z.number().min(0).max(1),
  source: z.string(),
  createdAt: z.string(), // ISO 8601, UTC
});

const record = MemoryRecord.parse(candidate); // throws if the shape is wrong
```

## 65: What does memory cost per turn?

Count the tokens you add to each prompt, the cost of the search call, and the latency it adds. For example, 5 memories of about 80 tokens add 400 input tokens to every turn. Multiply by turns per day and the price per token to see the monthly cost, then decide whether the extra context is worth it.

## 66: Where should the retrieval step sit in a LangGraph.js graph?

Put it in its own node before the model node. The node reads the user ID from config, runs the search, and writes the results into state. This keeps the retrieved memories visible in traces, and the model node only formats what it receives.

## 67: How do you test the memory write path?

Use fixtures: a short conversation with the memory records you expect, and the things that must not be saved, such as card numbers or other people's details. Run the extractor on each fixture and check the output against both lists. Pin the model version in these tests, or record its output, so a model update does not break the suite without warning.

## 68: How do you let users see and delete their memories?

Expose a list endpoint and a delete endpoint that only work on the caller's own records. A delete should remove the record and anything derived from it, such as summaries or embeddings. Test it with a user account, since this is the feature people use after a privacy complaint.

```js
app.get("/me/memories", requireUser, async (req, res) => {
  const { rows } = await pool.query(
    "SELECT id, content, created_at FROM memories WHERE user_id = $1",
    [req.user.id],
  );
  res.json(rows);
});
```

## 69: How do you store memories in Postgres with JSONB?

Keep the stable columns (ID, user ID, timestamps) as normal columns, and put the flexible fields in a `JSONB` column. Add a GIN index on the JSONB column if you search inside it. Use the normal columns for filters, since they are cheaper to index and easier to read.

```sql
CREATE TABLE memories (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    text NOT NULL,
  data       jsonb NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX memories_data_idx ON memories USING gin (data);
```

## 70: How would you use Redis for short-term conversation memory?

Keep each thread's messages in a Redis list, trim it to the last N items, and set a TTL so idle threads expire. This is fast and easy to reset. Redis is not a good place for facts you need to keep for a long time, since those should go to a durable database.

```js
const key = `thread:${threadId}:messages`;
await redis.rPush(key, JSON.stringify(message));
await redis.lTrim(key, -20, -1);
await redis.expire(key, 60 * 60 * 24);
```

## 71: Which fields of a tool result should go into memory?

Keep the fields that answer a question later, such as an order ID, a status and a date. Drop large arrays, raw HTML and internal IDs that mean nothing to the user. Write the choice down as a mapping per tool, so it is reviewed and not left to the model each time.

## 72: When should preferences be structured and when should they be free text?

Structured fields, such as language or time zone, are things your app reads and acts on, so they should be typed and validated. Free text is for things only the model reads, such as "prefers short answers with examples". Use structured fields where a bug would be visible, and free text for nuance.

## 73: How should time zones be handled in memory timestamps?

Store all timestamps in UTC. Keep the user's time zone in the profile, and convert only when you show a time to the user or the model. The model should get an explicit local time when it matters, since "tomorrow" means nothing without a zone.

```js
const local = new Intl.DateTimeFormat("en-GB", {
  timeZone: profile.timeZone,
  dateStyle: "medium",
  timeStyle: "short",
}).format(new Date(record.createdAt));
```

## 74: How do you isolate memory between tenants in a multi-tenant app?

Add a `tenant_id` to every row and every namespace, and make it part of every query. In Postgres, row-level security can enforce the same rule in the database, so a missing filter in app code does not leak data. Test the isolation by writing as tenant A and reading as tenant B.

## 75: How do you make memory writes safe to retry?

Give each write a deterministic key, such as a hash of the thread ID, message ID and fact text. Use an upsert, so a retried write updates the same row instead of adding a duplicate. This is what makes queued or retried jobs safe.

```sql
INSERT INTO memories (user_id, memory_key, content)
VALUES ($1, $2, $3)
ON CONFLICT (user_id, memory_key)
DO UPDATE SET content = EXCLUDED.content, updated_at = now();
```

## 76: How do you rank memories by recency as well as relevance?

Multiply the similarity score by a decay factor that drops with age, such as `score * 0.5 ** (ageDays / halfLifeDays)`. Pick a half-life per memory type: a preference may last years, while a task status may last a day. Keep the decay in one function, so you can tune it with real data.

```js
function rankScore(similarity, createdAt, halfLifeDays = 90) {
  const ageDays = (Date.now() - new Date(createdAt).getTime()) / 86_400_000;
  return similarity * Math.pow(0.5, ageDays / halfLifeDays);
}
```

## 77: How do you combine keyword and vector search for memory?

Run both searches, then merge the two ranked lists with reciprocal rank fusion. Each item scores `1 / (60 + rank)` in each list, and the scores are added. Keyword search catches exact names and IDs that embeddings can miss, and vector search catches paraphrases.

```js
function fuse(lists, k = 60) {
  const scores = new Map();
  for (const list of lists) {
    list.forEach((item, i) => {
      scores.set(item.id, (scores.get(item.id) ?? 0) + 1 / (k + i + 1));
    });
  }
  return [...scores.entries()].sort((a, b) => b[1] - a[1]).map(([id]) => id);
}
```

## 78: What is an importance score and how is it different from confidence?

Confidence says how sure you are that a fact is true. Importance says how much the fact matters for future answers, such as a food allergy compared with a favorite color. Importance can be set by the extractor or by rules, such as explicit "remember this" requests. Use it to decide what to keep when the budget is full.

## 79: How do you evict memories when a user has too many?

Set a cap per user, then delete the lowest-scoring rows first. The score combines importance and recency, and records with a legal or safety flag are never evicted. Log every eviction, so a user who asks "where did my memory go?" gets an answer.

## 80: How do you resume a LangGraph.js run after a process restart?

With a durable checkpointer, call `invoke` with `null` as the input and the same config. The graph loads the last checkpoint for that thread and continues from there. Test this by killing the process in the middle of a run.

```js
const config = { configurable: { thread_id: "job-881" } };
const result = await graph.invoke(null, config); // continues the saved run
```

## 81: How do you read the current state of a thread?

Use `getState` with the thread config. It returns the saved values and the next node to run, which is useful for support tools and for checks in tests. It reads the state only and does not run any node.

```js
const snapshot = await graph.getState({
  configurable: { thread_id: "job-881" },
});
console.log(snapshot.values, snapshot.next);
```

## 82: How do you correct the saved state after a human edits it?

Use `updateState` with the same thread config and the fields to change. The change is saved as a new checkpoint, so the history still shows what happened before. Use it for fixing a wrong value, not as a way to hide mistakes.

```js
await graph.updateState(
  { configurable: { thread_id: "job-881" } },
  { customerTier: "gold" },
);
```

## 83: When should memory be written in a streaming response?

Write after the stream finishes, in a `finally` block, so a failed stream still saves what is known. Do not block the stream on the write. If the write fails, log it and retry it through a queue. Users should never see an error because a memory write failed.

## 84: How do you handle voice or image input in memory?

Store the transcript or a short text description, plus a link to the original file in private storage. Do not store the raw audio or image in the memory table. This keeps the memory searchable and makes deletion simpler, since you delete the link and the file together.

## 85: How do you stop memory from recording facts about other people?

Tell the extractor to save facts only about the user who is talking, and check the output with a rule, such as requiring that the subject is the user ID. Records about third parties can be stored in a separate, restricted namespace if the product needs them. Document the rule, since people may ask what the agent knows about them.

## 86: How do you use the Claude memory tool for many users?

Give each user their own folder under a root, such as `memories/<userId>`, and map the `/memories` path to that folder for every command. Never expose the whole root. If the path mapping is wrong, one user's notes are visible to another, so test it with two accounts.

## 87: How do you measure whether the memory system is working?

Track the number of memories injected per turn, the tokens they add, the search latency, the number of writes, and how often users correct or delete a memory. These numbers show cost and noise. They do not show if answers are better, so pair them with a task-level check.

## 88: How do you scope memory to a project instead of a user?

Use the project ID as part of the namespace, for example `["projects", projectId, "notes"]`. Members of the project read the same namespace, and a user's private memory stays in its own namespace. Check membership in your code before each read, since the namespace alone does not enforce access.

## 89: How do you version the records in a memory store?

Add a `schemaVersion` field to each record. When you read a record, upgrade it in code if its version is old, and write it back in the new format. This lets you change the schema without a big migration that blocks writes.

## 90: How do you do keyword search over memories without a vector database?

Use a full-text index in Postgres or SQLite. SQLite's FTS5 works well for a single-server app, and it runs inside the same process through a library such as `better-sqlite3`. It handles exact names and terms well, and it is a good first step before adding embeddings.

```js
import Database from "better-sqlite3";

const db = new Database("memory.db");
db.exec(
  `CREATE VIRTUAL TABLE IF NOT EXISTS memories_fts USING fts5(user_id, content)`,
);

const hits = db
  .prepare(
    "SELECT content FROM memories_fts WHERE user_id = ? AND memories_fts MATCH ? LIMIT 5",
  )
  .all("u_123", "Tbilisi");
```

## 91: How do you show the user which memory an answer relied on?

Return the memory IDs that were injected with the answer, and show them in the UI as "based on what you told us on March 3". This makes the agent's memory visible and gives users a way to correct it. It also helps you debug wrong answers, since the IDs point to the exact records.

## 92: How do you hand memory to a sub-agent?

Pass only the records the sub-agent needs, not the whole store. Use the same user scope, and give the sub-agent read access only. Write results back through the parent agent, so there is one place that decides what is saved.

## 93: How do you run memory extraction in the background?

Put a job on a queue when the session ends or after a set number of turns, and let a worker run the extractor. A queue such as BullMQ gives retries and rate limits. The user gets their reply without waiting for the extractor.

```js
import { Queue } from "bullmq";

const memoryQueue = new Queue("memory-extract", {
  connection: redisConnection,
});
await memoryQueue.add(
  "extract",
  { threadId, userId },
  { attempts: 3, backoff: 5000 },
);
```

## 94: How many memory writes should one turn be allowed to make?

Set a cap, such as 5 per turn, and stop the extractor when it is reached. Without a cap, a bad prompt or a long tool output can create dozens of records in one turn. Log the cases where the cap was hit, since they often show an extraction problem.

## 95: How do you keep agent notes about a code repository?

Keep a notes file in the repo, such as a short list of conventions and decisions, and load it at the start of each session. Commit it, review changes in pull requests, and keep it short. A notes file that nobody reviews turns into stale advice, so treat it like code.

## 96: How do you make repeated memory reads cheap within one request?

Load the memory once at the start of the request, store the result in the graph state or a local variable, and reuse it for each node. Avoid calling the store again in every node. If the same user is hit by many parallel requests, a short-lived cache keyed by user ID can help, with an expiry that matches how often memory changes.

## 97: How do you format store items into prompt text?

Write one line per fact, with the type, the content and the date. Keep the format identical every time, so the model learns to read it. Skip fields the model does not need, such as internal IDs, and keep the total under the token budget.

```js
function formatMemories(items) {
  return items
    .map(
      (m) =>
        `- [${m.value.type}] ${m.value.content} (${m.value.createdAt.slice(0, 10)})`,
    )
    .join("\n");
}
```

## 98: How do you choose between Redis and Postgres for short-term memory?

Redis is fast, and it handles TTLs and lists well, so it suits active threads and cache-like data. Postgres is slower but durable, and it can join with the rest of your data. Start with Postgres if you already run it, and add Redis only if latency on the hot path is a measured problem.

## 99: How do you roll out a new memory extraction prompt safely?

Run the new prompt in shadow mode on a sample of real sessions. Write its output to a separate table, compare it with the current output, and review the differences. Switch over only when the new output has fewer bad records and no loss of the facts you care about.

## 100: How do you handle a memory write that fails halfway through a graph run?

Keep the memory write in its own step with an idempotent key, so a retry is safe. Do not write memory in the middle of a node that can fail and be retried by the graph, because the write may run twice. Write after the step succeeds, and record the write as done in the same transaction if the store is the same database.

# Advanced Questions (101-150)

## 101: How do you handle concurrent writes to the same user profile?

Use optimistic locking. Keep a `version` column, and update only when the version you read is still current. If no row changes, reload the profile, merge the change, and try again. This avoids lost updates without holding a lock for the whole model call.

```sql
UPDATE profiles
   SET data = $3, version = version + 1
 WHERE user_id = $1 AND version = $2;
-- rowCount 0 means another writer got there first: reload and retry
```

## 102: How do you share memory between several agents without conflicts?

Give each agent a private namespace for its own notes, and one shared namespace for facts that many agents read. Only one owner, usually the orchestrator, writes to the shared namespace. Other agents propose changes, and the owner decides. This keeps two agents from overwriting each other's view of the user.

## 103: What are Letta's memory blocks and how do they differ from a plain store?

Letta, the project that grew out of MemGPT, keeps a few core memory blocks, such as a persona block and a human block, inside the context window. The agent can edit those blocks with tools. Older conversation is kept in recall memory, and longer-term notes go to archival memory, which the agent searches through tools. The key idea is that the agent manages its own memory. Check the current Letta docs for the exact API names.

## 104: What is paging in MemGPT-style memory?

Paging means moving data between the limited context window and a larger external store, the way an operating system moves pages between RAM and disk. The model asks for a page by calling a function, and the system loads it into the context. It lets an agent work with more history than fits, at the cost of extra tool calls and latency.

## 105: How do you schedule consolidation without losing facts?

Run it as a background job at a quiet time. Have the job write a proposed change set first, store the snapshot it started from, and apply the changes only after checks pass, such as no fact with high importance removed. Keep a log of every merge, so you can undo a bad run from the snapshot.

## 106: How do you design bi-temporal memory?

Give each fact two time ranges. The valid time is when the fact was true in the world, such as `valid_from` and `valid_to`. The transaction time is when the system recorded it. With both, you can answer "what did we believe on March 1?" and "what was true on March 1?", which matter for audits and disputes.

## 107: How do you keep memory retrieval under a p95 latency budget?

Run the vector and keyword searches in parallel, cap the candidate count, and use an HNSW index for vectors. Cache query embeddings for repeated phrases. Start the retrieval as soon as the request arrives, before any slow pre-processing, so the search runs while other work finishes.

```sql
CREATE INDEX memories_embedding_idx
  ON memories USING hnsw (embedding vector_cosine_ops);
```

## 108: How does memory interact with prompt caching?

Prompt caching reuses the same prefix of the prompt. Put the stable part first: the instructions, tool definitions and static facts. Put per-user memory after that part. If the memory block sits before the stable instructions, each user's prompt has a different prefix, and the cache hit rate drops to near zero.

## 109: How do you migrate stored embeddings to a new embedding model?

Store the model name and version with each embedding. Create a new column or table, re-embed the records in batches in the background, and read from both until the new index is complete and tested. Then switch reads to the new one and drop the old one. Mixing vectors from two models in one index gives meaningless scores.

## 110: How do you erase a user's memory from backups and checkpoints?

Use crypto-shredding. Encrypt each user's data with a per-user key, and keep the key in a key management service. To erase the user, delete the key, which makes every copy in backups unreadable. Also delete the live rows and the checkpoints, since the key does not cover data stored without encryption.

## 111: How do you encrypt memory at rest without losing search?

Encrypt the content field with a data key from a key management service, and keep searchable parts separate. Keyword search needs plain text, so you either index a derived field, such as a normalized and hashed term, or accept that the search runs after decryption in the app. Decide this before you write data, since changing it later means re-encrypting everything.

## 112: How do you control the growth of checkpoints in Postgres?

Set a retention rule per thread, such as keeping the last 50 checkpoints and deleting threads that have been idle for 30 days. Never prune a thread that has an active run. Measure table size and vacuum behavior, since checkpoints are written on every step.

## 113: How do you handle large data in graph state?

Keep big payloads, such as documents or images, in object storage, and put only an ID and a short summary in the state. The checkpointer stores the state at every step, so large values multiply the storage and slow each save. Fetch the full object only in the node that needs it.

## 114: How do you keep checkpoints readable after a code change?

Treat the state shape as a versioned schema. Pin the serializer version, add defaults for new fields, and keep a set of saved checkpoints from older versions in the test suite. Load each one in CI and run a short graph step. A checkpoint that cannot be read blocks users with old threads, so catch it before release.

## 115: How do you handle a memory store outage?

Degrade instead of failing. Answer without memory, add a note in the trace that memory was skipped, and keep the writes in a durable queue for later. Set a short timeout on each store call, so one slow dependency does not hold the whole request. Once the store recovers, replay the queue in order with idempotent writes.

## 116: How do you add a reranker to memory retrieval?

Fetch a larger candidate set, such as 50 items, with the fast search, then score each candidate against the query with a cross-encoder or a reranking model. Keep the top 5 for the prompt. The reranker is slower per item, but it runs on a small set, and it often fixes cases where similarity scores are close but wrong.

## 117: How do you order memory writes from several servers?

Wall clocks drift, so do not rely on them to decide which write came last. Use a version number per record, or a logical clock, and reject writes with an older version. Where the last write should win, the database's own transaction order is simpler than comparing timestamps from different machines.

## 118: How do you set retention for different types of memory?

Assign a rule per type. Preferences stay until the user changes them. Episodes might expire after 90 days. Raw conversation logs might expire after 30 days, or sooner if the policy says so. Write these rules in one config file, so reviewers can see every retention period in one place.

## 119: How do you keep memory from reinforcing bias in user profiles?

Limit the profile to facts the user stated or confirmed, and do not let the extractor infer sensitive attributes such as health, religion or ethnicity. Review a sample of inferred fields regularly, and let users see and remove them. Inferences drawn from behavior often reflect the most common patterns in your data, not the user.

## 120: How do you debug a wrong memory that the agent recalled?

Log the query, the filters, the scores and the IDs of the records that were injected, with the final answer. Then check the record's source, its timestamp and its confidence. Often the bug is an old record that was never superseded, so the fix is in the write path, not in retrieval.

## 121: How do you replay a LangGraph.js run from an earlier checkpoint?

Pass the thread ID and the checkpoint ID in the config. The graph continues from that saved point, so you can test a fix against the same input. This is useful for reproducing a bad answer without repeating the user's earlier steps. Note that the fork creates a new branch of history, so the original thread is not changed.

```js
const config = {
  configurable: {
    thread_id: "job-881",
    checkpoint_id: "1ef-saved-checkpoint-id",
  },
};
await graph.invoke(null, config);
```

## 122: How do you get exactly-once effects from a queue of memory writes?

Queues usually deliver at least once, so the worker will sometimes see the same job twice. Make the write idempotent with a stable key, and record each processed job ID in the same transaction as the write. The result looks like exactly once, even though the delivery is at least once.

## 123: How do you scale a memory store to millions of users?

Partition the data by user ID hash, so each user's rows are on one shard or partition. Keep hot recent memories in a fast tier and move old ones to cheaper storage. Make sure the scoping key is in every index, so queries touch one partition and not the whole table.

## 124: How do you handle a data access request for memory under GDPR?

Export the user's memories as a machine-readable file, such as JSON, with the content, timestamps and source for each record. Include derived data such as summaries, and say which records came from which source. Set a deadline for the export in your process, and log that it was done.

## 125: How do you stop memory from one feature leaking into another feature?

Give each feature its own namespace or purpose tag, and filter reads by tag. A support feature should not read marketing preferences, even though both belong to the same user. Purpose limits make privacy reviews easier, since each use of data is tied to one feature.

## 126: How do you split a limited token budget across memory sources?

Set a priority order, such as the user profile first, the current task state second, recent episodes third and documents last. Fill each source in order until the budget is reached, and cut off the rest. Log what was dropped, so you can see when a high-value source is being squeezed out.

## 127: How do you design memory for an offline-first mobile agent?

Store writes locally first, then sync to the server when the connection returns. Give each record a version and a device ID, and merge on the server. Last-writer-wins is simple but can lose edits, so use it only for low-stakes fields. Use a CRDT or a field-level merge for data the user edits from several devices.

## 128: How do you keep time-based expiry correct when clocks differ?

Compute expiry on the server with the database clock, and store it as an absolute UTC time. Do not compute it on the client, since a device clock can be wrong by hours. When you compare times, use the same clock source for both sides.

## 129: How do you tune the balance between extraction recall and write precision?

Use two passes. The first pass proposes candidate facts with a loose prompt, and the second pass checks each one against the source text and assigns a score. Only candidates above a threshold are saved. Tune the threshold with a labeled set, since the cost of a missed fact and the cost of a wrong fact are not equal.

## 130: How do you record lessons learned from failures without letting them pile up?

Store each lesson with its trigger, the fix and the date. Review new lessons before they are used, and retire lessons that no longer match the tools or the product. Limit how many lessons are injected per task, so an old and wrong lesson cannot override current instructions.

## 131: How do you design hierarchical memory: working, session and archival?

Working memory is the current step, kept in the graph state. Session memory is the thread, kept in the checkpointer and a summary. Archival memory is long-term, kept in the store and searched by the agent or by retrieval. Each level has its own size limit and retention rule, and facts move up a level only when they have been confirmed.

## 132: How do you keep memory writes and checkpoints consistent?

If the checkpointer and your memory table use the same Postgres database, write both in one transaction, so either both changes happen or neither does. If they are in different systems, write the memory first with an idempotent key, then let the checkpoint commit, and accept that a crash can leave a memory without its step. Make the second case harmless.

## 133: How do you choose between embedding-based and model-based relevance checks?

Embeddings are cheap and fast, so they are good for the first pass over thousands of records. A model-based check reads the candidate and the query together and judges relevance, which is slower and costs more. Use the model check only on the final few candidates, where the cheap score is not enough.

## 134: How do you plan memory for an agent that runs for weeks?

Keep a short status record for the goal, the open questions and the next step, and update it at each checkpoint. Summarize the completed work into episodes, and drop raw logs past the retention period. When the agent resumes, it reads the status record first, so it does not need the whole history in the prompt.

## 135: How do you design memory reads and writes across regions?

Read from a local replica for low latency, and write to the primary region. Accept that a read right after a write may not see the change yet, and design the UI around that, for example by showing the just-written item from the request itself. Measure the replication lag, since it sets the staleness users can see.

## 136: How do you measure whether memory is stale in production?

Log the age of each record when it is used in an answer, and track the rate at which users correct a remembered fact. A rising share of old records used in answers, or a rising correction rate, means that expiry or consolidation is not keeping up. Set an alert on that trend, not on single cases.

## 137: How do you index episodes for later recall?

Embed a short description of the goal and the outcome, not the full transcript. Store the thread ID, the tools used and the result as filterable fields. When a new task comes in, search episodes with the goal embedding and filter by outcome, so the agent can reuse what worked.

## 138: How do you split a long conversation for episodic indexing?

Split by task, not by a fixed number of tokens. A task boundary is a change of goal, a finished tool workflow or a long pause. Each chunk becomes one episode, with a summary and the outcome. Fixed-size chunks often cut a task in half, and the halves then match the wrong queries.

## 139: How do you keep memory size bounded over a long agent lifetime?

Use a tree of summaries. Recent events stay as raw records, older ones are folded into daily summaries, and those into monthly summaries. Each level has a fixed token cost, so the prompt stays under the budget however long the history grows. Keep links from each summary to its children, so a detail can still be found.

## 140: How do you control who can read a memory shared between teammates?

Attach an access list to each shared memory with roles such as viewer and editor. Child memories inherit the access of their parent, unless they are marked private. Check access in the store query, not only in the UI, and log every grant and revoke.

## 141: How do you audit memory changes?

Write every change as an event in an append-only table, with the actor, the time, the old value and the new value. Current memory is a view built from those events. When a user asks why the agent believes something, you can answer from the event log, not from the last state alone.

## 142: How do you honor a user's request to turn memory off?

Stop all reads and writes for that user at the entry point, not only in the prompt. Delete the stored memory when the user asks, and make sure the checkpoints and queues are cleared too. Keep a flag on the account, so the setting holds across devices and new threads.

## 143: How do you estimate the monthly cost of a memory system per user?

Add up the storage per user, the embedding calls for writes and the searches per turn, the extra prompt tokens per turn, and the extraction model calls per session. Multiply each by the expected usage. Then compare the total with what the feature brings in, since memory often costs more than the chat itself for long-lived users.

## 144: How do you version the memory extraction prompt?

Store the extractor version on every record it writes. When a new version ships, you can find every record from the old one, re-run them through the new extractor, or expire them. Without this, a bad prompt leaves behind records that nobody can trace back to their cause.

## 145: How do you handle an extraction job that keeps failing on one thread?

Set a maximum number of retries, then move the job to a dead-letter queue. Log the thread ID and the error, and keep the raw input so it can be reproduced. A single bad thread should not block the queue for other users.

## 146: How do you explain a wrong answer that came from an old fact?

Trace the answer back to the injected record, check its source and its last update, and compare it with any newer record that should have replaced it. If the newer record is missing, the write path failed. If both exist, the read path did not prefer the newer one. Each case has a different fix, so the trace is the first step.

## 147: What is the risk of a memory search that returns too much data?

A broad search can return records the user should not see, or records that push the useful facts out of the budget. Filters and a top-k cap guard against both. Also check the result count in tests, because a search that returns everything often looks correct in a demo and fails in production.

## 148: How do you run a memory migration without taking the service down?

Use expand and contract. First add the new column or table and write to both. Backfill the old rows in batches, switch reads to the new format behind a flag, and remove the old format after a safe period. Each step can be rolled back on its own.

## 149: How would you design memory for a multi-agent sales system with several teams?

Give each agent its own private notes. Put customer facts in one shared, owned namespace per account, and let only the account agent write to it. Record which team and agent wrote each fact, and apply retention and deletion from the account level down. Test that one team's agent cannot read another team's private notes.

## 150: Scenario: a support agent refuses to help a customer because of a refund denied last year. How do you diagnose and fix it?

Start with the trace. Find the injected record, its type, its date and its source. If it is an old "refund denied" fact, check whether it was an event, such as a case, or a lasting trait, such as a policy flag. Events should expire, and the agent should load them only for the matching case. Fix the write path to tag the record as an event with a TTL, fix the read path to filter by type, and correct the stored record. Add a test with this exact case so it does not return.
