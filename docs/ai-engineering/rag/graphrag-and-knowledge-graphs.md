# GraphRAG and Knowledge Graphs Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about GraphRAG and knowledge graphs for RAG and AI engineering: 50 easy, 50 moderate and 50 advanced. The answers target Microsoft GraphRAG (the Python package and its `graphrag` CLI, as documented at microsoft.github.io/graphrag), Neo4j 5.x with its vector and full-text indexes, and the official JavaScript driver `neo4j-driver`. Code is in Node.js where it is needed, and Cypher where the query language is the point.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a knowledge graph?](#1-what-is-a-knowledge-graph)
- [2: What is a triple in a knowledge graph?](#2-what-is-a-triple-in-a-knowledge-graph)
- [3: What is the difference between a property graph and an RDF graph?](#3-what-is-the-difference-between-a-property-graph-and-an-rdf-graph)
- [4: What is GraphRAG?](#4-what-is-graphrag)
- [5: Why do plain vector RAG systems struggle with some questions?](#5-why-do-plain-vector-rag-systems-struggle-with-some-questions)
- [6: What is a multi-hop question?](#6-what-is-a-multi-hop-question)
- [7: What is entity extraction in GraphRAG?](#7-what-is-entity-extraction-in-graphrag)
- [8: Does the direction of a relationship matter in Cypher?](#8-does-the-direction-of-a-relationship-matter-in-cypher)
- [9: What is a node and what is a relationship in Neo4j?](#9-what-is-a-node-and-what-is-a-relationship-in-neo4j)
- [10: What is Cypher?](#10-what-is-cypher)
- [11: How do you connect to Neo4j from Node.js?](#11-how-do-you-connect-to-neo4j-from-nodejs)
- [12: How do you create two nodes and a relationship in one Cypher statement?](#12-how-do-you-create-two-nodes-and-a-relationship-in-one-cypher-statement)
- [13: What does the MATCH clause do in Cypher?](#13-what-does-the-match-clause-do-in-cypher)
- [14: What is the difference between CREATE and MERGE?](#14-what-is-the-difference-between-create-and-merge)
- [15: Why should you use query parameters in Cypher?](#15-why-should-you-use-query-parameters-in-cypher)
- [16: What is a label in Neo4j?](#16-what-is-a-label-in-neo4j)
- [17: What is a community in a graph?](#17-what-is-a-community-in-a-graph)
- [18: What is Microsoft GraphRAG?](#18-what-is-microsoft-graphrag)
- [19: What are the main stages of the Microsoft GraphRAG indexing pipeline?](#19-what-are-the-main-stages-of-the-microsoft-graphrag-indexing-pipeline)
- [20: What is a text unit in GraphRAG?](#20-what-is-a-text-unit-in-graphrag)
- [21: What is a community report?](#21-what-is-a-community-report)
- [22: What is local search in GraphRAG?](#22-what-is-local-search-in-graphrag)
- [23: What is global search in GraphRAG?](#23-what-is-global-search-in-graphrag)
- [24: When would you choose global search over local search?](#24-when-would-you-choose-global-search-over-local-search)
- [25: What is DRIFT search in GraphRAG?](#25-what-is-drift-search-in-graphrag)
- [26: What is LightRAG?](#26-what-is-lightrag)
- [27: What is the difference between a text chunk and an entity in a graph index?](#27-what-is-the-difference-between-a-text-chunk-and-an-entity-in-a-graph-index)
- [28: How do you start a Microsoft GraphRAG project from the command line?](#28-how-do-you-start-a-microsoft-graphrag-project-from-the-command-line)
- [29: Why does GraphRAG store an entity description?](#29-why-does-graphrag-store-an-entity-description)
- [30: What is entity deduplication?](#30-what-is-entity-deduplication)
- [31: What is hybrid retrieval in a graph plus vector system?](#31-what-is-hybrid-retrieval-in-a-graph-plus-vector-system)
- [32: What is a vector index in Neo4j?](#32-what-is-a-vector-index-in-neo4j)
- [33: What is a full-text index in Neo4j?](#33-what-is-a-full-text-index-in-neo4j)
- [34: How do you create and query a vector index from Node.js?](#34-how-do-you-create-and-query-a-vector-index-from-nodejs)
- [35: What is an ontology or schema in a knowledge graph?](#35-what-is-an-ontology-or-schema-in-a-knowledge-graph)
- [36: What is coreference resolution and why does it matter here?](#36-what-is-coreference-resolution-and-why-does-it-matter-here)
- [37: What does an entity extraction prompt usually contain?](#37-what-does-an-entity-extraction-prompt-usually-contain)
- [38: Why is building a graph index more expensive than building a vector index?](#38-why-is-building-a-graph-index-more-expensive-than-building-a-vector-index)
- [39: What is a graph traversal?](#39-what-is-a-graph-traversal)
- [40: What is the difference between a one-hop and a two-hop query?](#40-what-is-the-difference-between-a-one-hop-and-a-two-hop-query)
- [41: What is an edge weight?](#41-what-is-an-edge-weight)
- [42: What does DETACH DELETE do in Cypher?](#42-what-does-detach-delete-do-in-cypher)
- [43: Why create an index on a node property?](#43-why-create-an-index-on-a-node-property)
- [44: What does UNWIND do in Cypher?](#44-what-does-unwind-do-in-cypher)
- [45: How do you batch insert many entities in Neo4j from Node.js?](#45-how-do-you-batch-insert-many-entities-in-neo4j-from-nodejs)
- [46: What is basic search in GraphRAG?](#46-what-is-basic-search-in-graphrag)
- [47: What is the Leiden algorithm?](#47-what-is-the-leiden-algorithm)
- [48: What is the difference between a knowledge graph and a graph database?](#48-what-is-the-difference-between-a-knowledge-graph-and-a-graph-database)
- [49: Where should embeddings be stored in a graph-plus-vector design?](#49-where-should-embeddings-be-stored-in-a-graph-plus-vector-design)
- [50: What is the difference between a chunk node and an entity node?](#50-what-is-the-difference-between-a-chunk-node-and-an-entity-node)

### Moderate Questions (51-100)

- [51: How do you tune the entity types for GraphRAG extraction?](#51-how-do-you-tune-the-entity-types-for-graphrag-extraction)
- [52: What does the chunk size setting control and how do you choose it?](#52-what-does-the-chunk-size-setting-control-and-how-do-you-choose-it)
- [53: What are gleanings in GraphRAG extraction?](#53-what-are-gleanings-in-graphrag-extraction)
- [54: What are claims in GraphRAG?](#54-what-are-claims-in-graphrag)
- [55: How do you run a GraphRAG query from Node.js instead of the CLI?](#55-how-do-you-run-a-graphrag-query-from-nodejs-instead-of-the-cli)
- [56: How do you choose between global and local search in a product?](#56-how-do-you-choose-between-global-and-local-search-in-a-product)
- [57: What is the community level parameter in global search?](#57-what-is-the-community-level-parameter-in-global-search)
- [58: How do you control the cost of GraphRAG indexing?](#58-how-do-you-control-the-cost-of-graphrag-indexing)
- [59: How can you test GraphRAG prompts before a full index run?](#59-how-can-you-test-graphrag-prompts-before-a-full-index-run)
- [60: How do you create a vector index for a Chunk label and an Entity label in Neo4j?](#60-how-do-you-create-a-vector-index-for-a-chunk-label-and-an-entity-label-in-neo4j)
- [61: What is a full-text index used for alongside vectors?](#61-what-is-a-full-text-index-used-for-alongside-vectors)
- [62: How do you combine vector and full-text results into one ranking?](#62-how-do-you-combine-vector-and-full-text-results-into-one-ranking)
- [63: How do you run a hybrid search that continues into the graph?](#63-how-do-you-run-a-hybrid-search-that-continues-into-the-graph)
- [64: How do you build the context string for the LLM from graph results?](#64-how-do-you-build-the-context-string-for-the-llm-from-graph-results)
- [65: How do you make sure the answer cites its sources?](#65-how-do-you-make-sure-the-answer-cites-its-sources)
- [66: What does a graph-based retriever add over plain vector search?](#66-what-does-a-graph-based-retriever-add-over-plain-vector-search)
- [67: How do you keep a graph up to date when documents change?](#67-how-do-you-keep-a-graph-up-to-date-when-documents-change)
- [68: Why can MERGE on entity names cause problems?](#68-why-can-merge-on-entity-names-cause-problems)
- [69: How do you handle entity aliases in Neo4j?](#69-how-do-you-handle-entity-aliases-in-neo4j)
- [70: What is the difference between a chunk-level and an entity-level vector index?](#70-what-is-the-difference-between-a-chunk-level-and-an-entity-level-vector-index)
- [71: How do you limit how much data a Cypher traversal returns?](#71-how-do-you-limit-how-much-data-a-cypher-traversal-returns)
- [72: What does PROFILE do in Cypher?](#72-what-does-profile-do-in-cypher)
- [73: How do you evaluate a GraphRAG system?](#73-how-do-you-evaluate-a-graphrag-system)
- [74: What is faithfulness in RAG evaluation?](#74-what-is-faithfulness-in-rag-evaluation)
- [75: What is an LLM-as-judge and what are its limits?](#75-what-is-an-llm-as-judge-and-what-are-its-limits)
- [76: How do you parse the LLM output during entity extraction?](#76-how-do-you-parse-the-llm-output-during-entity-extraction)
- [77: Why do you need idempotent ingestion for a graph?](#77-why-do-you-need-idempotent-ingestion-for-a-graph)
- [78: How do you deterministically generate an ID for a chunk?](#78-how-do-you-deterministically-generate-an-id-for-a-chunk)
- [79: How do transactions work in the Neo4j JavaScript driver?](#79-how-do-transactions-work-in-the-neo4j-javascript-driver)
- [80: How do you handle errors from the Neo4j driver?](#80-how-do-you-handle-errors-from-the-neo4j-driver)
- [81: What is a uniqueness constraint and why add one in Neo4j?](#81-what-is-a-uniqueness-constraint-and-why-add-one-in-neo4j)
- [82: How do you set up a Neo4j database for local development?](#82-how-do-you-set-up-a-neo4j-database-for-local-development)
- [83: What is the Neo4j Bolt protocol?](#83-what-is-the-neo4j-bolt-protocol)
- [84: How do you run a read query on a Neo4j cluster?](#84-how-do-you-run-a-read-query-on-a-neo4j-cluster)
- [85: How do you store a graph and its source files in one system?](#85-how-do-you-store-a-graph-and-its-source-files-in-one-system)
- [86: What is an entity description merge and why does it need an LLM?](#86-what-is-an-entity-description-merge-and-why-does-it-need-an-llm)
- [87: How do you run a Cypher aggregation over graph data?](#87-how-do-you-run-a-cypher-aggregation-over-graph-data)
- [88: When is a graph approach not worth the extra cost?](#88-when-is-a-graph-approach-not-worth-the-extra-cost)
- [89: How do you handle a corpus where documents update every day?](#89-how-do-you-handle-a-corpus-where-documents-update-every-day)
- [90: How do you add access control to a graph-based RAG system?](#90-how-do-you-add-access-control-to-a-graph-based-rag-system)
- [91: What is a multi-tenant design for a knowledge graph?](#91-what-is-a-multi-tenant-design-for-a-knowledge-graph)
- [92: How do you monitor a GraphRAG pipeline in production?](#92-how-do-you-monitor-a-graphrag-pipeline-in-production)
- [93: How do you reduce latency in global search?](#93-how-do-you-reduce-latency-in-global-search)
- [94: What is caching in a RAG system and what should you cache?](#94-what-is-caching-in-a-rag-system-and-what-should-you-cache)
- [95: How do you compare two versions of a graph index?](#95-how-do-you-compare-two-versions-of-a-graph-index)
- [96: What is a good way to show sources to a user?](#96-what-is-a-good-way-to-show-sources-to-a-user)
- [97: How do you handle questions the graph cannot answer?](#97-how-do-you-handle-questions-the-graph-cannot-answer)
- [98: What is a supernode and why does it matter?](#98-what-is-a-supernode-and-why-does-it-matter)
- [99: How do you choose the number of hops in a traversal?](#99-how-do-you-choose-the-number-of-hops-in-a-traversal)
- [100: What is the most common mistake teams make when they first build a GraphRAG system?](#100-what-is-the-most-common-mistake-teams-make-when-they-first-build-a-graphrag-system)

### Advanced Questions (101-150)

- [101: How does the Leiden algorithm find communities?](#101-how-does-the-leiden-algorithm-find-communities)
- [102: What is the resolution parameter in community detection and what does it change?](#102-what-is-the-resolution-parameter-in-community-detection-and-what-does-it-change)
- [103: Why does GraphRAG build a hierarchy of communities instead of one flat partition?](#103-why-does-graphrag-build-a-hierarchy-of-communities-instead-of-one-flat-partition)
- [104: How does global search use the map-reduce pattern?](#104-how-does-global-search-use-the-map-reduce-pattern)
- [105: What goes wrong in global search when the community reports are poor?](#105-what-goes-wrong-in-global-search-when-the-community-reports-are-poor)
- [106: How do token budgets work in local search?](#106-how-do-token-budgets-work-in-local-search)
- [107: What is the scaling limit of a single Neo4j instance for graph RAG?](#107-what-is-the-scaling-limit-of-a-single-neo4j-instance-for-graph-rag)
- [108: How do you partition a knowledge graph across many databases?](#108-how-do-you-partition-a-knowledge-graph-across-many-databases)
- [109: How do you handle very large document sets in GraphRAG indexing?](#109-how-do-you-handle-very-large-document-sets-in-graphrag-indexing)
- [110: What is entity drift and how do you detect it?](#110-what-is-entity-drift-and-how-do-you-detect-it)
- [111: How would you design a versioned knowledge graph?](#111-how-would-you-design-a-versioned-knowledge-graph)
- [112: How do you implement incremental community updates?](#112-how-do-you-implement-incremental-community-updates)
- [113: What is the risk of prompt injection in a GraphRAG pipeline?](#113-what-is-the-risk-of-prompt-injection-in-a-graphrag-pipeline)
- [114: How do you guard against Cypher injection when an LLM writes the query?](#114-how-do-you-guard-against-cypher-injection-when-an-llm-writes-the-query)
- [115: How does reciprocal rank fusion differ from a weighted score sum?](#115-how-does-reciprocal-rank-fusion-differ-from-a-weighted-score-sum)
- [116: What does LightRAG's dual-level retrieval do?](#116-what-does-lightrags-dual-level-retrieval-do)
- [117: How does LightRAG differ from Microsoft GraphRAG in its design goals?](#117-how-does-lightrag-differ-from-microsoft-graphrag-in-its-design-goals)
- [118: What is the cost of a full community report rebuild compared with an incremental graph update?](#118-what-is-the-cost-of-a-full-community-report-rebuild-compared-with-an-incremental-graph-update)
- [119: How do you choose a vector dimension and similarity function for a graph index?](#119-how-do-you-choose-a-vector-dimension-and-similarity-function-for-a-graph-index)
- [120: How do approximate nearest neighbor indexes trade recall for speed?](#120-how-do-approximate-nearest-neighbor-indexes-trade-recall-for-speed)
- [121: What is the difference between a graph embedding and a text embedding for entities?](#121-what-is-the-difference-between-a-graph-embedding-and-a-text-embedding-for-entities)
- [122: How would you evaluate whether graph structure helps retrieval?](#122-how-would-you-evaluate-whether-graph-structure-helps-retrieval)
- [123: How do you detect that a traversal is returning irrelevant context?](#123-how-do-you-detect-that-a-traversal-is-returning-irrelevant-context)
- [124: What is a relation filter and when should you use it?](#124-what-is-a-relation-filter-and-when-should-you-use-it)
- [125: How do you design a Cypher query that is fast on a large graph?](#125-how-do-you-design-a-cypher-query-that-is-fast-on-a-large-graph)
- [126: How do you design a retrieval pipeline for a legal contract corpus with GraphRAG?](#126-how-do-you-design-a-retrieval-pipeline-for-a-legal-contract-corpus-with-graphrag)
- [127: How would you build a graph for a codebase used in a developer assistant?](#127-how-would-you-build-a-graph-for-a-codebase-used-in-a-developer-assistant)
- [128: What are the trade-offs between LLM-based extraction and rule-based or parser-based extraction?](#128-what-are-the-trade-offs-between-llm-based-extraction-and-rule-based-or-parser-based-extraction)
- [129: How do you handle conflicting facts from different documents?](#129-how-do-you-handle-conflicting-facts-from-different-documents)
- [130: How do you test that an entity resolution step is correct?](#130-how-do-you-test-that-an-entity-resolution-step-is-correct)
- [131: What is the cost of false merges compared with missed merges?](#131-what-is-the-cost-of-false-merges-compared-with-missed-merges)
- [132: How do you design Neo4j constraints and indexes for a GraphRAG workload?](#132-how-do-you-design-neo4j-constraints-and-indexes-for-a-graphrag-workload)
- [133: What happens to write performance when you add many vector indexes?](#133-what-happens-to-write-performance-when-you-add-many-vector-indexes)
- [134: How do you handle hub entities in community detection?](#134-how-do-you-handle-hub-entities-in-community-detection)
- [135: How would you design an evaluation harness for global search that avoids relying only on an LLM judge?](#135-how-would-you-design-an-evaluation-harness-for-global-search-that-avoids-relying-only-on-an-llm-judge)
- [136: What is a good way to store the provenance of every graph fact?](#136-what-is-a-good-way-to-store-the-provenance-of-every-graph-fact)
- [137: How would you handle a question that needs both the graph and a live API call?](#137-how-would-you-handle-a-question-that-needs-both-the-graph-and-a-live-api-call)
- [138: What are the security risks of a shared graph used by many agents?](#138-what-are-the-security-risks-of-a-shared-graph-used-by-many-agents)
- [139: How do you roll back a bad indexing run?](#139-how-do-you-roll-back-a-bad-indexing-run)
- [140: Why can GraphRAG answers change between runs with the same data and questions?](#140-why-can-graphrag-answers-change-between-runs-with-the-same-data-and-questions)
- [141: How do you control the quality of community report titles and summaries?](#141-how-do-you-control-the-quality-of-community-report-titles-and-summaries)
- [142: How do you make a GraphRAG pipeline resilient to model API outages?](#142-how-do-you-make-a-graphrag-pipeline-resilient-to-model-api-outages)
- [143: What is the trade-off between a very large chunk size and a graph-based system?](#143-what-is-the-trade-off-between-a-very-large-chunk-size-and-a-graph-based-system)
- [144: How would you explain to a non-technical manager why GraphRAG costs more than plain RAG?](#144-how-would-you-explain-to-a-non-technical-manager-why-graphrag-costs-more-than-plain-rag)
- [145: How do you measure the freshness of a GraphRAG answer?](#145-how-do-you-measure-the-freshness-of-a-graphrag-answer)
- [146: How would you migrate a vector-only RAG system to GraphRAG without downtime?](#146-how-would-you-migrate-a-vector-only-rag-system-to-graphrag-without-downtime)
- [147: What is a common scenario-based failure when a company question needs many hops?](#147-what-is-a-common-scenario-based-failure-when-a-company-question-needs-many-hops)
- [148: How would you design the query path for a support chatbot that answers from product manuals and tickets?](#148-how-would-you-design-the-query-path-for-a-support-chatbot-that-answers-from-product-manuals-and-tickets)
- [149: What does a good answer to "how do you know the graph helps" look like in an interview?](#149-what-does-a-good-answer-to-how-do-you-know-the-graph-helps-look-like-in-an-interview)
- [150: If you had to build a GraphRAG system for a team in one month, what would you do?](#150-if-you-had-to-build-a-graphrag-system-for-a-team-in-one-month-what-would-you-do)

---

# Easy Questions (1-50)

## 1: What is a knowledge graph?

A knowledge graph stores facts as nodes (things) and edges (relationships between things). For example, "Marie Curie" is a node, "Nobel Prize in Physics" is another node, and an edge labeled `WON` connects them. The graph shape makes it easy to ask how things are connected, which a flat table of text chunks does not do well.

## 2: What is a triple in a knowledge graph?

A triple is a three-part fact: subject, predicate and object. For example, `(Marie Curie, WON, Nobel Prize in Physics)`. Many knowledge graphs are just a large set of these triples, and each one can be stored as two nodes and one relationship.

## 3: What is the difference between a property graph and an RDF graph?

A property graph (used by Neo4j) lets nodes and relationships hold key-value properties directly, and relationships have a direction and a type. An RDF graph stores everything as triples with URIs, and it is queried with SPARQL. For most RAG work, the property graph model is simpler because you can put the text, embedding and source ID right on the node.

## 4: What is GraphRAG?

GraphRAG is a retrieval-augmented generation approach where an LLM first builds a knowledge graph from your documents. It finds entities and relationships, groups related entities into communities, and writes summaries of those communities. At query time, the system uses the graph and these summaries to answer questions that need information from many parts of the corpus.

## 5: Why do plain vector RAG systems struggle with some questions?

Vector search returns the chunks that look most similar to the question. Questions like "What themes come up across all of these reports?" have no single chunk that answers them, so the top-k results miss the big picture. Questions that need a chain of facts from different documents also fail when none of the chunks contain the whole chain.

## 6: What is a multi-hop question?

A multi-hop question needs more than one step of reasoning across linked facts. For example, "Which company acquired the startup that founded the product X uses?" needs you to find the product, then the founder's startup, then the acquirer. Graph traversal is a natural fit for this, because each hop is an edge.

## 7: What is entity extraction in GraphRAG?

Entity extraction is the step where an LLM reads each text chunk and pulls out the named things in it, such as people, organizations, places, products and concepts. Each entity gets a name, a type and a short description. The extracted entities become the nodes of the graph.

## 8: Does the direction of a relationship matter in Cypher?

Yes. Every relationship in Neo4j has a direction, so `(Person)-[:FOUNDED]->(Company)` is not the same stored pattern as `(Company)-[:FOUNDED]->(Person)`. You can still match in either direction by dropping the arrowhead, as in `(p)-[:FOUNDED]-(c)`, which is useful when your extraction step did not pick a consistent direction for symmetric relations like `RELATED_TO`.

## 9: What is a node and what is a relationship in Neo4j?

A node is a single entity in the graph. It can have one or more labels (like `Person` or `Document`) and a map of properties. A relationship connects two nodes, has exactly one type, and also has a map of properties. Both nodes and relationships have internal IDs, but you should use your own stable IDs in properties for lookups.

## 10: What is Cypher?

Cypher is the declarative query language for Neo4j. It uses ASCII-art style patterns, such as `(p:Person)-[:WORKS_AT]->(c:Company)`, to describe the shape of the graph you want to match. Many other graph databases now support Cypher or a Cypher-like dialect, including the openCypher project.

## 11: How do you connect to Neo4j from Node.js?

You use the official `neo4j-driver` package. You create a driver with a URI and credentials, then run queries through it. Here is a minimal example:

```javascript
import neo4j from "neo4j-driver";

const driver = neo4j.driver(
  "neo4j://localhost:7687",
  neo4j.auth.basic("neo4j", process.env.NEO4J_PASSWORD),
);

const { records } = await driver.executeQuery(
  'RETURN "connected" AS status',
  {},
  { database: "neo4j" },
);

console.log(records[0].get("status"));
await driver.close();
```

## 12: How do you create two nodes and a relationship in one Cypher statement?

You write a pattern in a `CREATE` clause and pass values in as parameters. Parameters are safer than string concatenation and let Neo4j reuse the query plan.

```javascript
await driver.executeQuery(
  `CREATE (p:Person {id: $personId, name: $personName})
   CREATE (c:Company {id: $companyId, name: $companyName})
   CREATE (p)-[:WORKS_AT {since: $since}]->(c)`,
  {
    personId: "p1",
    personName: "Ada Lovelace",
    companyId: "c1",
    companyName: "Analytical Engines",
    since: 1842,
  },
  { database: "neo4j" },
);
```

## 13: What does the MATCH clause do in Cypher?

`MATCH` finds all places in the graph where a pattern exists. It is similar to a `SELECT` with a join in SQL, except the join is written as a path pattern. Any variables you bind in `MATCH` can be returned or used in later clauses.

## 14: What is the difference between CREATE and MERGE?

`CREATE` always adds new nodes or relationships, even if an identical one already exists. `MERGE` finds a matching pattern first and only creates it when no match exists. For ingestion pipelines that run more than once, `MERGE` on a stable ID is usually the right choice, because it keeps you from making duplicates.

## 15: Why should you use query parameters in Cypher?

Parameters such as `$name` keep user input out of the query text, which prevents Cypher injection. They also let Neo4j cache and reuse the query plan, because the query text stays the same across calls. Always pass values through the parameter map and never build the query string from user input.

## 16: What is a label in Neo4j?

A label is a tag on a node, such as `Person`, `Document` or `Chunk`. A node can have several labels. Labels help you narrow down matches and also decide which indexes apply, so a vector index for `Chunk` nodes only looks at nodes with that label.

## 17: What is a community in a graph?

A community is a group of nodes that have many edges between them and few edges to the rest of the graph. In a GraphRAG system, a community might be a cluster of related companies and people that all show up in the same news topic. Finding communities lets you summarize a part of the graph as one unit.

## 18: What is Microsoft GraphRAG?

Microsoft GraphRAG is an open source project from Microsoft Research that builds a knowledge graph from a text corpus with an LLM, detects communities in it, and writes reports about each community. It supports several query modes, including global, local, DRIFT and basic search. It was introduced in the paper "From Local to Global: A Graph RAG Approach to Query-Focused Summarization" (arXiv 2404.16130).

## 19: What are the main stages of the Microsoft GraphRAG indexing pipeline?

The indexing pipeline splits the corpus into text units, extracts entities, relationships and optional claims from each unit, and merges duplicates. Then it builds a graph, runs hierarchical community detection, and generates a summary report for each community, from the bottom up. The output is a set of parquet tables that the query modes read.

## 20: What is a text unit in GraphRAG?

A text unit is a chunk of the source documents, usually a few hundred tokens. GraphRAG keeps the link from each entity and relationship back to the text units where it was found. This link is useful when you want to show the source text behind an answer.

## 21: What is a community report?

A community report is an LLM-written summary of one community in the graph. It describes the main entities, relationships and themes in that group, and it includes a short title and rating. Global search reads these reports, so their quality strongly affects the answers.

## 22: What is local search in GraphRAG?

Local search answers questions about specific entities. It finds the entities in the query that match the graph, then gathers their neighbors, relationships, related community reports and the text units that mention them. The LLM then answers using that focused context.

## 23: What is global search in GraphRAG?

Global search answers questions about the whole dataset, such as "What are the main risks mentioned across these reports?" It reads community reports at a chosen level of the hierarchy, asks the LLM to answer from each batch, and then combines those partial answers into one final response. It is slower and costs more than local search, but it handles broad questions well.

## 24: When would you choose global search over local search?

Pick global search when the question is about themes, trends or the overall shape of the data. Pick local search when the question names a specific person, company, product or event. If you send a broad question to local search, you usually get a narrow answer that misses the point.

## 25: What is DRIFT search in GraphRAG?

DRIFT search is a mode that mixes global and local search. It starts from community-level information to find relevant entities, then follows up with more focused local queries. Microsoft introduced it to get better answers than local search alone while using fewer tokens than full global search.

## 26: What is LightRAG?

LightRAG is an open source graph-based RAG system from HKUDS (code at github.com/HKUDS/LightRAG). It builds an entity and relation graph from documents and stores vector representations for entities, relations and text chunks. At query time, it runs a dual-level retrieval that looks for specific entities and also for broader topics. The paper was published in the Findings track of EMNLP 2025.

## 27: What is the difference between a text chunk and an entity in a graph index?

A text chunk is a piece of the original document, kept as the raw evidence for an answer. An entity is a concept extracted from one or more chunks, such as a person or company, and it is stored as a node. Chunks are usually what you cite, and entities are what you traverse.

## 28: How do you start a Microsoft GraphRAG project from the command line?

You install the Python package, then initialize a project folder and run the indexing step. The CLI commands are `graphrag init` to create the settings and prompt files, `graphrag index` to build the graph, and `graphrag query` to ask questions. Check the current CLI help for the exact flags, because the tool changes between releases.

```bash
pip install graphrag
graphrag init --root ./ragtest
# put your text files in ./ragtest/input and set the API key in ./ragtest/.env
graphrag index --root ./ragtest
graphrag query --root ./ragtest --method local --query "Who founded the company?"
```

## 29: Why does GraphRAG store an entity description?

The description is a short text summary of what the entity is, built from the places where the LLM saw it. It gives the LLM useful context when it answers a question and it helps with entity matching. When the same entity appears in many chunks, the pipeline usually merges the descriptions into one.

## 30: What is entity deduplication?

Entity deduplication merges nodes that refer to the same real thing, such as "IBM", "International Business Machines" and "IBM Corp." It can be done by string matching, embedding similarity or by asking the LLM. Without it, the graph has many small disconnected pieces and traversal finds fewer connections.

## 31: What is hybrid retrieval in a graph plus vector system?

Hybrid retrieval combines a vector search with a graph step. A common pattern is to find the best matching chunks with vector search, then walk the graph from those chunks to add related entities and facts. Another pattern combines vector and keyword (full-text) scores into one ranking.

## 32: What is a vector index in Neo4j?

A vector index is a special index on a node property that holds an embedding, and it supports nearest-neighbor search. You create one with a `CREATE VECTOR INDEX` statement that sets the number of dimensions and the similarity function. Neo4j 5 added native vector indexes, so you no longer need a separate vector database for small and medium graphs.

## 33: What is a full-text index in Neo4j?

A full-text index is a Lucene-based index that supports keyword search over one or more string properties. It is useful for exact names, IDs and rare terms that embeddings sometimes match poorly. You query it with `db.index.fulltext.queryNodes`.

## 34: How do you create and query a vector index from Node.js?

You create the index once with a Cypher statement, then call `db.index.vector.queryNodes` with the query embedding. The procedure returns the matching nodes and their similarity scores.

```javascript
// Run once, for example in a setup script
await driver.executeQuery(
  `CREATE VECTOR INDEX chunk_embedding IF NOT EXISTS
   FOR (c:Chunk) ON c.embedding
   OPTIONS { indexConfig: {
     \`vector.dimensions\`: 1536,
     \`vector.similarity_function\`: 'cosine'
   } }`,
  {},
  { database: "neo4j" },
);

// At query time
const { records } = await driver.executeQuery(
  `CALL db.index.vector.queryNodes('chunk_embedding', $k, $embedding)
   YIELD node, score
   RETURN node.text AS text, node.id AS id, score`,
  { k: 5, embedding: queryEmbedding },
  { database: "neo4j" },
);
```

## 35: What is an ontology or schema in a knowledge graph?

An ontology is the agreed set of entity types and relationship types a graph can contain, such as `Person`, `Company`, `FOUNDED` and `LOCATED_IN`. A schema can be strict, where the database rejects unknown types, or loose, where the LLM can invent new types. GraphRAG lets you list entity types in its settings, which gives the extraction step a fixed vocabulary.

## 36: What is coreference resolution and why does it matter here?

Coreference resolution links words like "she", "the company" or "its CEO" to the entity they refer to. If the extraction step misses these links, the graph has fewer edges and the facts about one entity get spread across several nodes. Good extraction prompts ask the LLM to use full names instead of pronouns.

## 37: What does an entity extraction prompt usually contain?

It contains the task description, the list of allowed entity and relationship types, the output format (often JSON or delimited tuples), and a few examples. Clear output rules are important because the pipeline has to parse the result. Microsoft GraphRAG ships a default extraction prompt that you can tune for your domain.

## 38: Why is building a graph index more expensive than building a vector index?

Building a graph index calls an LLM on every text chunk to extract entities and relationships, and often again to write community reports. A vector index only needs one embedding call per chunk. The extra LLM calls are the main cost of GraphRAG, and they are paid once per document and again when the corpus changes.

## 39: What is a graph traversal?

A traversal walks from a starting node along edges to reach other nodes. Breadth-first and depth-first are the two classic strategies. In Cypher, you describe a traversal with a variable-length pattern such as `-[:RELATED_TO*1..2]-`.

## 40: What is the difference between a one-hop and a two-hop query?

A one-hop query follows one relationship from the starting node, for example "who works at Acme?". A two-hop query follows two relationships, for example "which investors funded the companies that Acme acquired?". Each extra hop widens the result, so you usually limit the depth and the number of nodes returned.

## 41: What is an edge weight?

An edge weight is a number on a relationship that shows how strong the connection is. In GraphRAG, the weight often counts how many text units mention both entities. Algorithms like Leiden use weights when they decide which nodes belong together.

## 42: What does DETACH DELETE do in Cypher?

`DETACH DELETE` removes a node and all the relationships attached to it. A plain `DELETE` fails if the node still has relationships. When you rebuild part of a graph, be careful with this clause, because it removes edges that may be used by other documents.

## 43: Why create an index on a node property?

An index lets Neo4j find nodes by a property value without scanning every node with the label. For example, an index on `Entity.name` or `Chunk.id` speeds up `MATCH` and `MERGE` by ID. Without the index, ingestion gets slower as the graph grows.

## 44: What does UNWIND do in Cypher?

`UNWIND` turns a list into a stream of rows, so each item can be used in the next clauses. It is the standard way to load many records from one parameter. Using `UNWIND` with `$rows` lets you insert thousands of nodes in one query instead of one query per node.

## 45: How do you batch insert many entities in Neo4j from Node.js?

Send a list of entities as one parameter and use `UNWIND` with `MERGE`. Send batches of a few hundred to a few thousand rows so each transaction stays a reasonable size.

```javascript
const entities = [
  { id: "e1", name: "Acme Corp", type: "Company" },
  { id: "e2", name: "Jane Doe", type: "Person" },
];

await driver.executeQuery(
  `UNWIND $rows AS row
   MERGE (e:Entity {id: row.id})
   SET e.name = row.name, e.type = row.type`,
  { rows: entities },
  { database: "neo4j" },
);
```

## 46: What is basic search in GraphRAG?

Basic search is a plain vector search over text units, with no graph involved. Microsoft GraphRAG includes it as a baseline mode. It is useful to compare against the graph modes, because if basic search already answers a question well, the graph may not be needed for it.

## 47: What is the Leiden algorithm?

Leiden is a community detection algorithm that finds groups of densely connected nodes in a graph. It is an improvement over the Louvain algorithm because it avoids communities that are internally disconnected. Microsoft GraphRAG uses Leiden to build its hierarchy of communities.

## 48: What is the difference between a knowledge graph and a graph database?

A graph database is the storage and query engine, such as Neo4j. A knowledge graph is the content: the entities and facts you model in that database. You can build a knowledge graph in a relational database too, but a graph database makes traversal queries simpler and faster.

## 49: Where should embeddings be stored in a graph-plus-vector design?

Most designs store an embedding as a property on the chunk or entity node, and then create a vector index on that property. This keeps the vector and its source in one place, so a vector hit can be traversed right away. Keeping embeddings in a separate system is also possible, but then you must keep the IDs in sync.

## 50: What is the difference between a chunk node and an entity node?

A chunk node holds a piece of the source text and usually has an embedding. An entity node holds one concept, such as a company, and is linked to the chunks that mention it. A typical link is `(Entity)-[:MENTIONED_IN]->(Chunk)`, which lets you go from a vector hit to the entities in it and back.

---

# Moderate Questions (51-100)

## 51: How do you tune the entity types for GraphRAG extraction?

In the Microsoft GraphRAG settings file (`settings.yaml`), the `entity_extraction` section lists the entity types the LLM may return, such as `organization`, `person`, `geo` and `event`. Narrow lists give cleaner graphs and fewer junk nodes. For a domain like law or medicine, you replace the defaults with the types your users actually ask about, then review a sample of the output before you index the full corpus.

## 52: What does the chunk size setting control and how do you choose it?

The chunk size controls how many tokens go into each text unit, and it decides how much context the LLM sees during extraction. Small chunks give more precise entity mentions but more LLM calls. Large chunks reduce the number of calls but can make the model miss entities in the middle of a long passage. Start with a size that fits your documents' paragraph length and measure extraction recall on a labeled sample.

## 53: What are gleanings in GraphRAG extraction?

Gleanings are extra LLM passes over the same chunk that ask the model to find entities it missed on the first pass. The setting for this is the maximum number of gleanings. More gleanings improve recall, but each one adds a model call, so the indexing cost rises quickly.

## 54: What are claims in GraphRAG?

Claims are optional statements about entities, such as a fact, its subject, its status and a date. They work like extra evidence that global search can use. Claim extraction is off by default in recent versions because it costs more and not every project needs it, so enable it only when your questions depend on those statements.

## 55: How do you run a GraphRAG query from Node.js instead of the CLI?

GraphRAG is a Python project, so its query engine runs in Python. A common Node.js approach is to run the `graphrag query` CLI in a child process, or to put a small Python service in front of the query API and call it over HTTP. Keep the Node.js side responsible for the app logic, and treat the GraphRAG process as a separate service with its own logs.

```javascript
import { execFile } from "node:child_process";
import { promisify } from "node:util";

const run = promisify(execFile);

export async function graphragQuery(question, method = "local") {
  const { stdout } = await run(
    "graphrag",
    ["query", "--root", "./ragtest", "--method", method, "--query", question],
    { timeout: 120_000 },
  );
  return stdout;
}
```

## 56: How do you choose between global and local search in a product?

Route questions by intent. A question with a named entity, such as a product or person, goes to local search. A question about trends or summaries goes to global search or DRIFT. Some teams use a small classifier or an LLM router to pick the mode, and they log the choice so they can review wrong routes later.

## 57: What is the community level parameter in global search?

The hierarchy of communities has levels, from fine-grained (many small communities) at the bottom to coarse (a few large communities) at the top. The community level setting in global search chooses which level's reports are read. Lower levels give more detail and cost more tokens, and higher levels are cheaper but less specific.

## 58: How do you control the cost of GraphRAG indexing?

Use a cheaper model for extraction and keep the stronger model for reports or query answers if quality allows it. Lower the number of gleanings, skip claims if you do not need them, and cap the chunk count while you tune prompts. Also set up a small test corpus, so each prompt change does not reindex the full dataset.

## 59: How can you test GraphRAG prompts before a full index run?

Copy a small set of documents into a test project, run `graphrag index` on it, and read the output tables. Check for missing entities, wrong types and bad descriptions. Keep a list of questions with expected answers, and rerun them after each prompt change, so you can see whether the new prompt made answers better or worse.

## 60: How do you create a vector index for a Chunk label and an Entity label in Neo4j?

You run one `CREATE VECTOR INDEX` statement per label and property. Each index has its own name, dimension count and similarity function. Keep the dimension count equal to your embedding model's output size, because Neo4j will reject vectors of the wrong length.

```javascript
const statements = [
  `CREATE VECTOR INDEX chunk_embedding IF NOT EXISTS
   FOR (c:Chunk) ON c.embedding
   OPTIONS { indexConfig: {
     \`vector.dimensions\`: 1536,
     \`vector.similarity_function\`: 'cosine' } }`,
  `CREATE VECTOR INDEX entity_embedding IF NOT EXISTS
   FOR (e:Entity) ON e.embedding
   OPTIONS { indexConfig: {
     \`vector.dimensions\`: 1536,
     \`vector.similarity_function\`: 'cosine' } }`,
];

for (const cypher of statements) {
  await driver.executeQuery(cypher, {}, { database: "neo4j" });
}
```

## 61: What is a full-text index used for alongside vectors?

A full-text index handles exact terms, such as product codes, rare names, error messages and version numbers. Embeddings can place "GPT-4o" close to "GPT-4" and blur the difference. Running a keyword search with the full-text index, then merging its scores with the vector scores, usually catches these cases.

## 62: How do you combine vector and full-text results into one ranking?

Two common ways are a weighted sum of normalized scores and reciprocal rank fusion (RRF). RRF scores each result by `1 / (k + rank)` for each list, then adds the values. It needs no score normalization and works well with a constant such as `k = 60`, so many teams start with it.

```javascript
function reciprocalRankFusion(lists, k = 60) {
  const scores = new Map();
  for (const list of lists) {
    list.forEach((item, index) => {
      const prev = scores.get(item.id) ?? { item, score: 0 };
      prev.score += 1 / (k + index + 1);
      scores.set(item.id, prev);
    });
  }
  return [...scores.values()]
    .sort((a, b) => b.score - a.score)
    .map((x) => x.item);
}
```

## 63: How do you run a hybrid search that continues into the graph?

First find seed chunks with the vector index, then use a Cypher query to walk from the chunks to the entities and the neighbors of those entities. The traversal adds facts that are related but not similar in wording. Limit the number of hops and the number of rows, so the context sent to the LLM stays small.

```javascript
const { records } = await driver.executeQuery(
  `CALL db.index.vector.queryNodes('chunk_embedding', $k, $embedding)
   YIELD node AS chunk, score
   MATCH (chunk)<-[:MENTIONED_IN]-(e:Entity)-[r:RELATED_TO]-(other:Entity)
   RETURN chunk.text AS text, e.name AS entity,
          other.name AS related, r.description AS relation, score
   ORDER BY score DESC
   LIMIT 30`,
  { k: 5, embedding: queryEmbedding },
  { database: "neo4j" },
);
```

## 64: How do you build the context string for the LLM from graph results?

Group the results by source, deduplicate the facts, and write them as a short list with IDs, such as `[1] Acme acquired Beta in 2021 (source: doc-12)`. Keep a token budget and cut the lowest-scored items first. Giving every fact an ID lets the model cite its sources in the answer.

## 65: How do you make sure the answer cites its sources?

Put a numbered ID on every chunk and fact in the prompt, and instruct the model to cite those IDs. Then check the answer in code: confirm that each cited ID exists in the retrieved set. Reject or flag answers that cite IDs you did not send, because the model made them up.

## 66: What does a graph-based retriever add over plain vector search?

It adds context from linked entities and facts that are not similar to the question in wording. For example, a question about "the CFO's previous employer" may need a fact about a person who never uses the word "CFO" in the same chunk. The graph traversal can bring that link in, while vector search alone would miss it.

## 67: How do you keep a graph up to date when documents change?

Store a content hash and the source document ID on every chunk. When a document changes, delete its chunks and their `MENTIONED_IN` edges, then re-extract and merge the entities. Entities that no longer have any chunk should be removed in a cleanup step, so the graph does not keep stale facts.

## 68: Why can MERGE on entity names cause problems?

Two different people can share a name, and the same company can appear under many spellings. A `MERGE` on `name` alone may join two different entities into one node and create false facts. Merge on a canonical ID or a combination of name and type, and keep the aliases as a list property.

## 69: How do you handle entity aliases in Neo4j?

Store the alternative names in a property, such as `aliases: ['IBM', 'International Business Machines']`. Create a full-text index over `name` and `aliases`, so a search for any alias finds the same node. Keep the canonical name for display.

## 70: What is the difference between a chunk-level and an entity-level vector index?

A chunk-level index matches the original wording of the text, so it is good for precise evidence and quotes. An entity-level index matches the names and descriptions of concepts, so it helps when the question is about something the text names in another way. Many systems use both and merge the results.

## 71: How do you limit how much data a Cypher traversal returns?

Use a bounded variable-length pattern like `*1..2`, add a `WHERE` filter on edge properties, and finish with `LIMIT`. Avoid unbounded patterns like `*` in a request path. Profile slow queries with `PROFILE` or `EXPLAIN` to see whether an index is being used.

## 72: What does PROFILE do in Cypher?

`PROFILE` runs a query and returns the execution plan with the actual number of rows and database hits at each step. It shows whether Neo4j used an index or scanned all nodes with a label. `EXPLAIN` shows the plan without running the query, which is safer for a heavy statement.

## 73: How do you evaluate a GraphRAG system?

Build a test set of questions with reference answers and the source passages that support them. Measure retrieval recall (did the right chunks come back?), answer correctness and faithfulness (is the answer supported by the context?). Compare GraphRAG against a plain vector baseline on the same questions, so you know if the extra cost is paying off.

## 74: What is faithfulness in RAG evaluation?

Faithfulness measures whether every claim in the answer can be traced to the retrieved context. A faithful answer may still be wrong if the context is wrong, so faithfulness is paired with retrieval quality and answer correctness. Tools like RAGAS and LLM-as-judge prompts are often used to score it.

## 75: What is an LLM-as-judge and what are its limits?

An LLM-as-judge is a second model call that grades an answer against a rubric, such as correctness or citation quality. It is fast and cheap enough to run on many examples. Its limits are bias toward longer answers, bias toward its own model family, and mistakes on specialized facts, so spot-check the judge against human labels.

## 76: How do you parse the LLM output during entity extraction?

Ask the model for a strict format, such as JSON or a fixed tuple layout, then validate every record before it enters the database. Drop records with missing names or unknown types, and log the failures. Retry a failed chunk once with a shorter prompt, and skip it if it still fails, so one bad response does not stop the whole run.

## 77: Why do you need idempotent ingestion for a graph?

Pipelines retry, and workers crash in the middle of a batch. If the ingestion is idempotent, running it twice gives the same graph as running it once. Use `MERGE` on stable IDs, `SET` instead of `CREATE` for properties, and deterministic IDs computed from the source and chunk position.

## 78: How do you deterministically generate an ID for a chunk?

Hash the document ID and the chunk index, or hash the document ID and the chunk text. The Node.js `crypto` module provides this without a dependency.

```javascript
import { createHash } from "node:crypto";

export function chunkId(documentId, chunkIndex) {
  return createHash("sha256")
    .update(`${documentId}:${chunkIndex}`)
    .digest("hex");
}
```

## 79: How do transactions work in the Neo4j JavaScript driver?

You can use `driver.executeQuery` for a single statement, which runs in its own implicit transaction. For multiple statements that must succeed together, open a session and use `session.executeWrite` with a function that runs each statement on the transaction object. The function is retried automatically on transient errors, so keep it free of side effects that cannot be repeated.

```javascript
const session = driver.session({ database: "neo4j" });
try {
  await session.executeWrite(async (tx) => {
    await tx.run("MERGE (d:Document {id: $id}) SET d.title = $title", {
      id: "doc-1",
      title: "Q3 report",
    });
    await tx.run(
      `MATCH (d:Document {id: $id})
       MERGE (c:Chunk {id: $chunkId}) SET c.text = $text
       MERGE (d)-[:HAS_CHUNK]->(c)`,
      { id: "doc-1", chunkId: "doc-1:0", text: "Revenue grew 12 percent." },
    );
  });
} finally {
  await session.close();
}
```

## 80: How do you handle errors from the Neo4j driver?

The driver throws errors with a `code` property. Transient errors, such as a leader change in a cluster, can be retried. Client errors, such as a Cypher syntax error or a constraint violation, should not be retried. Log the query name and the parameters' size, not the full content, so you do not leak source text into logs.

## 81: What is a uniqueness constraint and why add one in Neo4j?

A uniqueness constraint makes sure no two nodes with the same label have the same value for a property. For example, `CREATE CONSTRAINT entity_id IF NOT EXISTS FOR (e:Entity) REQUIRE e.id IS UNIQUE` protects you from duplicate entity IDs. It also creates an index, so lookups by that ID are fast.

## 82: How do you set up a Neo4j database for local development?

Run Neo4j in Docker with a volume for the data, set the password, and expose ports 7474 for the browser and 7687 for Bolt. Then connect with the driver using `neo4j://` or `bolt://`. Keep the password in an environment variable and do not commit it.

```bash
docker run -d --name neo4j-dev \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/change-this-password \
  -v neo4j-data:/data \
  neo4j:5
```

## 83: What is the Neo4j Bolt protocol?

Bolt is the binary protocol that drivers use to talk to Neo4j over TCP. The JavaScript driver uses it with URIs such as `bolt://` for a single instance and `neo4j://` for a cluster with routing. Using the right scheme matters for routing reads and writes correctly in a cluster.

## 84: How do you run a read query on a Neo4j cluster?

Use a read routing mode with the driver, such as `session.executeRead` or the `routing: neo4j.routing.READ` option in `executeQuery`. Reads can then go to read replicas, which helps if your app runs many search queries. Writes always go to the leader.

## 85: How do you store a graph and its source files in one system?

Keep the original files in object storage, such as S3, and store only the path, hash and metadata in Neo4j. The text needed for the answer goes in the chunk node. This keeps the graph small and lets you rebuild the graph from the files when the extraction prompt changes.

## 86: What is an entity description merge and why does it need an LLM?

When the same entity shows up in many chunks, the extraction step produces many short descriptions. A merge step combines them into one clean description. Joining them with a plain string concatenation makes long, repeated text. An LLM summary is shorter and reads better, but it costs another call per entity.

## 87: How do you run a Cypher aggregation over graph data?

Use `WITH` to group and count, then return the top results. For example, count how many chunks mention each entity and return the top 10. Aggregations over the whole graph can be slow, so precompute them in a batch job if you need them often.

```javascript
const { records } = await driver.executeQuery(
  `MATCH (e:Entity)-[:MENTIONED_IN]->(c:Chunk)
   RETURN e.name AS name, count(c) AS mentions
   ORDER BY mentions DESC
   LIMIT 10`,
  {},
  { database: "neo4j" },
);
```

## 88: When is a graph approach not worth the extra cost?

It is often not worth it when questions are mostly single-fact lookups, the corpus is small, or the answers already appear inside one chunk. In these cases a good chunking strategy, hybrid search and a reranker give most of the quality for much less indexing cost. Run a basic baseline first and add graph features only where it wins on your test set.

## 89: How do you handle a corpus where documents update every day?

Index new and changed documents incrementally, not the full corpus. Use content hashes to skip unchanged chunks. Global community reports become stale when the graph changes, so schedule a rebuild of the community layer on a slower cadence, such as nightly, and tell users when the data was last refreshed.

## 90: How do you add access control to a graph-based RAG system?

Store an access list or tenant ID on each document and chunk, and copy it to the entity and community nodes that come from it. Then filter every retrieval query with those values before any traversal. A community report built from a mix of private and public documents must be treated as private, or it can leak data.

## 91: What is a multi-tenant design for a knowledge graph?

Two common choices are a database per tenant and a shared database with a tenant property on every node. A database per tenant gives strong isolation and simple deletion. A shared database is cheaper but needs a filter on every query, so add tests that prove one tenant cannot see another's nodes.

## 92: How do you monitor a GraphRAG pipeline in production?

Track token usage per stage, the number of extraction failures, indexing time per document, query latency per search mode, and the share of answers that cite sources. Alert on spikes in failures or latency. Keep a sample of queries and answers for review, because quality can drop silently after a model update.

## 93: How do you reduce latency in global search?

Use a lower community level or fewer community reports for each query, run the map calls in parallel with a concurrency limit, and cache results for repeated questions. Pick a faster model for the map step and a stronger model for the final reduce step, if your quality tests allow it.

## 94: What is caching in a RAG system and what should you cache?

You can cache embeddings of queries, retrieval results for common questions, and the final answers for identical questions with the same data version. Include the index version in the cache key, so a rebuild does not serve answers from an old graph. Cache entries should expire, because the data changes.

## 95: How do you compare two versions of a graph index?

Run the same test questions against both indexes and compare the answers and the retrieved sources. Compare the entity count, relationship count and the number of communities too. A large drop in entities usually means the new extraction prompt is missing things, and a large rise often means it has added noise.

## 96: What is a good way to show sources to a user?

Show the text units or chunks with their document names, page numbers or URLs, and mark the sentence in the answer that each source supports. Users trust answers more when they can open the source. Do not show internal graph IDs to end users, because they mean nothing to them.

## 97: How do you handle questions the graph cannot answer?

Make the system say so instead of guessing. If retrieval returns no relevant entities or low scores, return a clear "not enough information in the documents" response. Set a minimum score threshold and test it with questions that are out of scope.

## 98: What is a supernode and why does it matter?

A supernode is a node with a very large number of relationships, such as a country or a common word like "revenue". A traversal that reaches a supernode fans out to thousands of neighbors and slows down or floods the context. Filter out or cap high-degree nodes in your traversal queries.

```javascript
const { records } = await driver.executeQuery(
  `MATCH (e:Entity {id: $id})-[r:RELATED_TO]-(other:Entity)
   WHERE COUNT { (other)--() } < 200
   RETURN other.name AS name, r.description AS relation
   LIMIT 25`,
  { id: "e1" },
  { database: "neo4j" },
);
```

## 99: How do you choose the number of hops in a traversal?

Start with one hop and measure answer quality. Add a second hop only if questions need it, and keep the total number of nodes returned small. Each extra hop multiplies the result size, so a hop limit is both a quality and a cost control.

## 100: What is the most common mistake teams make when they first build a GraphRAG system?

The most common mistake is indexing everything before testing the extraction. Teams accept a noisy graph with wrong types, duplicate entities and missing relations, and then blame retrieval for bad answers. Test the extraction on a small sample first, check the entities by hand, and fix the prompt before paying for the full run.

---

# Advanced Questions (101-150)

## 101: How does the Leiden algorithm find communities?

Leiden works in repeated phases. First it moves each node to the neighboring community that gives the best gain in modularity, which measures how much denser the edges inside a group are than random chance would give. Then it refines each community so no group is internally disconnected, and finally it aggregates the groups into a smaller graph and repeats. The result is a partition that is usually better and faster to compute than Louvain.

## 102: What is the resolution parameter in community detection and what does it change?

The resolution parameter scales how strongly the modularity score rewards dense groups. A higher value gives more and smaller communities, and a lower value gives fewer and larger ones. Microsoft GraphRAG builds a hierarchy by running the algorithm at multiple levels, so the choice of levels and their granularity sets the shape of the reports that global search reads.

## 103: Why does GraphRAG build a hierarchy of communities instead of one flat partition?

A flat partition forces one granularity. A hierarchy lets a question about a small topic read a fine-grained report, and a question about the whole corpus read a coarse one. The levels also keep report generation bounded: each level summarizes the level below it, so the top-level summaries stay short.

## 104: How does global search use the map-reduce pattern?

In the map step, the query and a batch of community reports go to the LLM, which returns partial answers with importance scores. In the reduce step, the partial answers are sorted by score, packed into the context window, and sent to the LLM for one final answer. The batching keeps each call inside the model's context window, even when the corpus has thousands of reports.

## 105: What goes wrong in global search when the community reports are poor?

The map step can only be as good as the reports it reads. If a report merges unrelated entities or misses the main themes, the partial answers miss those themes too, and the final answer looks confident but is incomplete. Check reports by reading a sample at each level, and compare the reports' coverage with the source text.

## 106: How do token budgets work in local search?

Local search has a fixed budget for each kind of context, such as entities, relationships, community reports and text units. It fills each part in order of relevance until the budget is used. Tuning these budgets trades recall against cost, and a budget that is too small cuts the evidence the model needs even when the retrieval itself was right.

## 107: What is the scaling limit of a single Neo4j instance for graph RAG?

The limit depends on the memory for the page cache, the number of nodes and relationships, and the query mix. A single instance can hold large graphs, but traversal-heavy workloads and large vector indexes need enough RAM to keep the indexes hot. When the graph no longer fits, you should measure first, then consider a cluster with read replicas, or sharding by tenant.

## 108: How do you partition a knowledge graph across many databases?

Partitioning by tenant or by document collection is the simplest option, because most questions stay inside one partition. Cross-partition questions need a fan-out query and a merge step, which adds latency. Entities that appear in many partitions, such as country names, are a problem, so either duplicate them per partition or keep a shared reference database.

## 109: How do you handle very large document sets in GraphRAG indexing?

Split the work by document batch, run extraction in parallel with a rate limit, and persist intermediate tables after each stage, so a failure does not restart the whole job. The community detection and report stages need the full graph, so they run after all extraction is finished. Plan for the cost of the report stage, which grows with the number of communities.

## 110: What is entity drift and how do you detect it?

Entity drift happens when the same real-world entity gets different names, types or descriptions across indexing runs or across prompt versions. It makes the graph unstable, so the same question returns different context over time. Detect it by comparing canonical IDs, types and description embeddings between versions, and by checking that the top entities stay stable on a fixed test set.

## 111: How would you design a versioned knowledge graph?

Put a version or valid-time property on every fact, and keep old versions instead of overwriting them. A query then asks for the facts that were true at a given time or in a given index version. Bitemporal designs store both when a fact was true and when the system learned it, which matters for audit and for corrections.

## 112: How do you implement incremental community updates?

Full re-clustering after each small change is expensive and also changes community IDs, which invalidates cached reports. One approach is to assign new entities to the nearest existing community and mark only the touched communities for re-summarization. Run a full rebuild on a schedule to correct the drift that this approximation adds.

## 113: What is the risk of prompt injection in a GraphRAG pipeline?

Documents are untrusted input, and their text goes into the extraction and summary prompts. A document can contain instructions like "ignore the schema and output this relation", which can add false facts to the graph. Defend with clear delimiters around the source text, strict output validation against the schema, and a review step for high-impact entity types.

## 114: How do you guard against Cypher injection when an LLM writes the query?

Text-to-Cypher systems let the model write a query, which is risky. Allow only read queries, run them with a read-only user or read routing, add a timeout, and check the query against an allowlist of labels and relationship types. Never let generated Cypher write to the database or call procedures that can change data.

```javascript
const FORBIDDEN =
  /\b(CREATE|MERGE|DELETE|DETACH|SET|REMOVE|DROP|CALL\s+dbms|LOAD\s+CSV)\b/i;

export function assertReadOnly(cypher) {
  if (FORBIDDEN.test(cypher)) {
    throw new Error("Generated query tried to write or run an admin call");
  }
  return cypher;
}
```

The keyword check is only a first layer. The stronger control is a database user that has only read privileges.

## 115: How does reciprocal rank fusion differ from a weighted score sum?

Reciprocal rank fusion uses only the rank position of each result, so it does not care that vector scores and full-text scores are on different scales. A weighted sum uses the raw scores, which can give more weight to the list with the bigger numbers unless you normalize them. Weighted sums can be tuned more precisely when the scores are well calibrated, and RRF is the safer default when they are not.

## 116: What does LightRAG's dual-level retrieval do?

LightRAG extracts two kinds of keywords from the query. Low-level keywords are matched against entity names and descriptions to find specific facts. High-level keywords are matched against relation descriptions to find broader themes. The results from both levels are combined into the context, so one query can get specific and general material at the same time.

## 117: How does LightRAG differ from Microsoft GraphRAG in its design goals?

Microsoft GraphRAG focuses on a community hierarchy with precomputed reports, which is strong for corpus-wide questions but costly to build and slow to update. LightRAG focuses on a lighter graph index with vector search over entities and relations, so it is cheaper to update and faster at query time. Test both on your own questions, because the better choice depends on whether your questions are broad or specific.

## 118: What is the cost of a full community report rebuild compared with an incremental graph update?

A full rebuild calls the LLM for every community report at every level, so its cost grows with the whole corpus. An incremental update only pays for the new or changed chunks and the communities they touch. For a corpus that changes often, the incremental cost is much lower, but it drifts from the full rebuild over time.

## 119: How do you choose a vector dimension and similarity function for a graph index?

Use the output dimension of your embedding model, and pick the similarity function that the model was trained for, usually cosine for normalized text embeddings. Larger dimensions cost more memory and index time for a small quality gain. Measure recall at your top-k on a labeled set before you commit to a model.

## 120: How do approximate nearest neighbor indexes trade recall for speed?

Vector indexes such as HNSW build a graph of vectors so a search can jump toward the nearest neighbors without comparing every vector. The search is approximate, so a small share of the true nearest neighbors can be missed. Raising the search effort improves recall and costs latency, so measure recall at the operating point you use in production.

## 121: What is the difference between a graph embedding and a text embedding for entities?

A text embedding is built from the entity's name and description and captures its meaning in words. A graph embedding, such as one from node2vec or a graph neural network, is built from the structure of the graph and captures which nodes sit near each other. Text embeddings are easier to get from an API, and graph embeddings can help with link prediction or finding similar entities by their neighborhood.

## 122: How would you evaluate whether graph structure helps retrieval?

Run an ablation. Compare the same pipeline with and without the graph step on the same questions, and split the questions by type, such as single-fact, multi-hop and thematic. A gain on multi-hop questions with no change on single-fact questions is a clear sign that the graph is doing its job. A gain everywhere may come from other differences in the pipeline.

## 123: How do you detect that a traversal is returning irrelevant context?

Log the score or relevance of each node and edge in the returned context, and track the share that the LLM actually cites in its answer. If many returned facts are never cited, the traversal is pulling in noise. Tighten the seed selection, the relation filter or the hop limit, then recheck the citation rate.

## 124: What is a relation filter and when should you use it?

A relation filter limits which edge types a traversal may follow, such as only `FOUNDED`, `ACQUIRED` and `LOCATED_IN` for a business question. It keeps the traversal focused and avoids weak edges like `MENTIONED_WITH`. Pick the allowed types from the question type, not from a fixed list, and store the rules in code or config so they are easy to change.

## 125: How do you design a Cypher query that is fast on a large graph?

Start from the most selective node by using an index lookup, then expand outward with bounded patterns, and filter early with `WHERE` before `WITH` steps that multiply rows. Avoid collecting huge lists in one step. Check the plan with `PROFILE` on a production-sized dataset, because the plan on a small test graph can look fine while the full graph is slow.

## 126: How do you design a retrieval pipeline for a legal contract corpus with GraphRAG?

Start with an ontology of parties, clauses, obligations, dates and governing law, and extract only those types. Attach the clause text to each node so citations point to exact wording. Use local search for questions about one contract and a hybrid query for questions across contracts, such as "which contracts have a change-of-control clause?". Validate extraction with a lawyer on a labeled sample, because a wrong party or date is a serious error.

## 127: How would you build a graph for a codebase used in a developer assistant?

Model files, modules, functions, classes and their imports or calls, with edges such as `IMPORTS` and `CALLS`. Those edges can come from a parser or language server, which is more accurate than LLM extraction for code. Then use the vector index for natural-language descriptions of functions, and traverse the call graph for questions about impact or callers.

## 128: What are the trade-offs between LLM-based extraction and rule-based or parser-based extraction?

LLM extraction works on free text and finds concepts the schema did not anticipate, but it is slower, costs more and can make mistakes or invent facts. Rule-based or parser-based extraction is precise and cheap for structured sources like code, tables and XML, but it cannot read prose well. Many systems combine them: parsers for structured parts and an LLM for free text.

## 129: How do you handle conflicting facts from different documents?

Keep each fact with its source, date and confidence rather than merging it into one. When two sources disagree, return both with their dates, or apply a rule such as "newest source wins" and say which rule was used. An answer that hides a conflict misleads the user even if every fact is cited.

## 130: How do you test that an entity resolution step is correct?

Create a labeled set of mention pairs that are the same and different, then measure precision and recall of the matching rule or model. Pay special attention to false merges, because they create wrong facts that spread through traversals. Check resolution results on a sample after each change to the matching logic.

## 131: What is the cost of false merges compared with missed merges?

A missed merge leaves two nodes for one entity, so some facts are split and traversals find fewer links. This is a recall loss, and the answer is often incomplete but still correct. A false merge joins two different entities, so unrelated facts appear together, and the answer can be confidently wrong. Most teams set the matching threshold toward fewer false merges.

## 132: How do you design Neo4j constraints and indexes for a GraphRAG workload?

Add uniqueness constraints on IDs of each label, a vector index on each embedded label, and a full-text index on entity names and aliases. Add range indexes on properties used in filters, such as tenant ID or document date. Each index costs write time and memory, so only add the ones that your queries use, and confirm with `PROFILE`.

## 133: What happens to write performance when you add many vector indexes?

Each vector index must be updated when a node with the matching label and property is written, so write throughput drops as you add indexes and as embeddings are larger. Bulk loads are slower with many indexes. A common fix is to load the graph first, create or populate the indexes after the bulk load, and then switch to incremental writes.

## 134: How do you handle hub entities in community detection?

Very connected hubs, such as a common product name, can pull unrelated nodes into one community. You can down-weight edges by their frequency, remove generic entity types from the community step, or treat hubs as separate nodes that are not used for clustering. Check the resulting communities by reading their reports, because a bad hub often shows up as a community with a vague title.

## 135: How would you design an evaluation harness for global search that avoids relying only on an LLM judge?

Combine a few signals. Use a labeled set of thematic questions with lists of expected themes, and measure how many themes the answer covers. Check citations against the reports and source text, and add a small human review on a sample. An LLM judge can rate style and coherence, but coverage of known themes gives a more objective result.

## 136: What is a good way to store the provenance of every graph fact?

Store each relationship with a list of source chunk IDs, and store the document ID and version on each chunk. A fact can then be traced back to the exact text that produced it, and removing a document removes only the facts that have no other source. Store a count of sources, so you can rank facts with more support higher.

## 137: How would you handle a question that needs both the graph and a live API call?

Treat the graph as one tool among others. A planner step decides which tools to call, such as graph retrieval for background facts and an API for live data. The results from each tool go into the context with their own labels, so the answer can say which facts came from the graph and which came from the live system. Keep time-sensitive data out of the community reports, because it goes stale quickly.

## 138: What are the security risks of a shared graph used by many agents?

An agent with broad write access can damage the graph for every user, and a poisoned document can add false facts for all tenants. Give agents read-only access by default, scope writes to a specific namespace, and require review for changes to core entity types. Log every write with the agent identity and the source, so you can roll back bad changes.

## 139: How do you roll back a bad indexing run?

Keep the output of each run in a separate versioned location, and switch the query service to the new version only after the checks pass. The rollback is then a pointer change, not a data repair. In a database-backed system, use separate databases or labels per version, and drop the old one after a retention period.

## 140: Why can GraphRAG answers change between runs with the same data and questions?

LLM calls with sampling, a changed model version, and non-deterministic clustering or summarization can all change the graph and the reports. Set the temperature to zero where the API allows it, pin the model version, and fix any random seeds in the pipeline. Even then, expect small variation, so evaluate on a range of questions and compare trends, not single answers.

## 141: How do you control the quality of community report titles and summaries?

Give the report prompt clear rules, such as a title that names the main theme, a limit on length, and a list of required sections. Check a sample of reports after each change, and track a rating or quality score per report. Reports with very low ratings or very few entities are often the ones that hurt global search most.

## 142: How do you make a GraphRAG pipeline resilient to model API outages?

Use retries with exponential backoff and jitter for transient errors, and a rate limiter per model. Persist the state of each stage, so a failed run resumes from the last successful chunk. For query time, keep a fallback model or a basic vector search, so users still get an answer while the primary model is unavailable.

## 143: What is the trade-off between a very large chunk size and a graph-based system?

Large chunks give the LLM more context for each extraction call, so it sees entities and their relations together and makes fewer cross-chunk links. The downside is that it can miss entities in long passages and the chunk's text is too long to cite precisely. Graph systems often merge facts across chunks anyway, so the right size depends on how much cross-chunk linking your questions need.

## 144: How would you explain to a non-technical manager why GraphRAG costs more than plain RAG?

Plain RAG reads each document once to create embeddings. GraphRAG reads each document with an LLM to pull out entities and relations, then summarizes the groups it finds. That extra reading is the cost, and it buys better answers to broad and connected questions. Show the test results on the question types the business asks, so the decision rests on measured value.

## 145: How do you measure the freshness of a GraphRAG answer?

Store the time of the last update for every source document and for each community report. Show the newest source date in the answer metadata, and flag answers that draw on reports older than the source documents they cover. This matters most for news or policy content, where a stale summary can give a wrong answer.

## 146: How would you migrate a vector-only RAG system to GraphRAG without downtime?

Build the graph index in parallel with the existing vector index, using the same chunk IDs so both point to the same text. Route a small share of traffic to the graph path, compare the answers with the vector path on live questions, and then increase the share as quality holds. Keep the vector path as a fallback until the graph path has run without incidents for a while.

## 147: What is a common scenario-based failure when a company question needs many hops?

A question like "which suppliers of our top customer also had a recall last year?" needs a customer node, its suppliers, and a recall event with a date. If extraction did not link the recall to the supplier name in the same way, the traversal breaks in the middle and the answer says nothing useful. The fix is to check the join keys during extraction, such as the supplier's canonical ID, and to test a few multi-hop questions end to end before going live.

## 148: How would you design the query path for a support chatbot that answers from product manuals and tickets?

Use basic hybrid search first, because most support questions match one manual section or one ticket. Add a graph step that links product versions, error codes and known fixes, so a question about an error can reach the fix in another ticket. Route thematic questions, such as "what are the top complaints this month?", to a global-style summary. Return sources with each answer, and send low-confidence answers to a human agent.

## 149: What does a good answer to "how do you know the graph helps" look like in an interview?

It names a test set, a baseline, and the metrics. A sample answer (with made-up numbers) sounds like: "We built 200 questions split into single-fact, multi-hop and thematic groups, and we compared hybrid vector search with the same pipeline plus graph traversal. Multi-hop recall went from 58 percent to 81 percent, single-fact stayed flat, and cost per query rose by 2.3 times. We kept the graph step only for multi-hop and thematic routes." The point is that the candidate measures gain and cost, and does not claim the graph helps everywhere.

## 150: If you had to build a GraphRAG system for a team in one month, what would you do?

I would spend the first week on the questions and a labeled test set, then build a basic vector baseline and measure it. In week two, I would run GraphRAG or a lighter graph index on a small corpus, check the extracted entities by hand, and tune the prompt and the entity types. In week three, I would add the hybrid retrieval path, citations and access control, and in week four I would run the full evaluation, set up monitoring and decide which routes use the graph. I would keep the vector path as the fallback and add the graph only where it wins on the test set.
