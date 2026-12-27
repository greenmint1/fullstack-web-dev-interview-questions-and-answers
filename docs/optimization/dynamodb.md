# DynamoDB Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. Every question is about performance, speed, efficiency, cost or scaling in DynamoDB. The code uses the AWS SDK for JavaScript v3 (`@aws-sdk/client-dynamodb` and `@aws-sdk/lib-dynamodb`) on Node.js 18 or newer.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does DynamoDB performance mostly depend on?](#1-what-does-dynamodb-performance-mostly-depend-on)
- [2: What is a read capacity unit (RCU)?](#2-what-is-a-read-capacity-unit-rcu)
- [3: What is a write capacity unit (WCU)?](#3-what-is-a-write-capacity-unit-wcu)
- [4: What is the difference between on-demand and provisioned capacity mode?](#4-what-is-the-difference-between-on-demand-and-provisioned-capacity-mode)
- [5: When is provisioned capacity cheaper than on-demand?](#5-when-is-provisioned-capacity-cheaper-than-on-demand)
- [6: What does a partition key do for performance?](#6-what-does-a-partition-key-do-for-performance)
- [7: What is a hot partition?](#7-what-is-a-hot-partition)
- [8: Why should you avoid using a timestamp alone as a partition key?](#8-why-should-you-avoid-using-a-timestamp-alone-as-a-partition-key)
- [9: What is a sort key and why does it help performance?](#9-what-is-a-sort-key-and-why-does-it-help-performance)
- [10: What is the difference between GetItem and Query?](#10-what-is-the-difference-between-getitem-and-query)
- [11: Why is Scan usually slow and expensive?](#11-why-is-scan-usually-slow-and-expensive)
- [12: Does a FilterExpression reduce the read units a Query uses?](#12-does-a-filterexpression-reduce-the-read-units-a-query-uses)
- [13: What does ProjectionExpression change?](#13-what-does-projectionexpression-change)
- [14: Why should you use ProjectionExpression?](#14-why-should-you-use-projectionexpression)
- [15: What is the maximum size of one DynamoDB item?](#15-what-is-the-maximum-size-of-one-dynamodb-item)
- [16: Why do long attribute names matter?](#16-why-do-long-attribute-names-matter)
- [17: How do you read a single item in SDK v3 with the document client?](#17-how-do-you-read-a-single-item-in-sdk-v3-with-the-document-client)
- [18: Why should you create the DynamoDB client outside the function handler?](#18-why-should-you-create-the-dynamodb-client-outside-the-function-handler)
- [19: How do you ask for strongly consistent reads in SDK v3?](#19-how-do-you-ask-for-strongly-consistent-reads-in-sdk-v3)
- [20: Are reads eventually consistent by default?](#20-are-reads-eventually-consistent-by-default)
- [21: What is BatchWriteItem for?](#21-what-is-batchwriteitem-for)
- [22: What happens to items that BatchWriteItem does not write?](#22-what-happens-to-items-that-batchwriteitem-does-not-write)
- [23: What is BatchGetItem for?](#23-what-is-batchgetitem-for)
- [24: Is a batch call cheaper than separate calls?](#24-is-a-batch-call-cheaper-than-separate-calls)
- [25: How do you write a batch with the document client?](#25-how-do-you-write-a-batch-with-the-document-client)
- [26: What is a global secondary index (GSI)?](#26-what-is-a-global-secondary-index-gsi)
- [27: What is a local secondary index (LSI)?](#27-what-is-a-local-secondary-index-lsi)
- [28: Why do GSI writes cost extra?](#28-why-do-gsi-writes-cost-extra)
- [29: What is a sparse index?](#29-what-is-a-sparse-index)
- [30: What does a GSI projection setting control?](#30-what-does-a-gsi-projection-setting-control)
- [31: Are GSI reads consistent?](#31-are-gsi-reads-consistent)
- [32: How do you query a GSI with SDK v3?](#32-how-do-you-query-a-gsi-with-sdk-v3)
- [33: Why do you need ExpressionAttributeNames?](#33-why-do-you-need-expressionattributenames)
- [34: What is the page size limit of a Query?](#34-what-is-the-page-size-limit-of-a-query)
- [35: What does the Limit parameter do in a Query?](#35-what-does-the-limit-parameter-do-in-a-query)
- [36: How do you read all pages of a Query?](#36-how-do-you-read-all-pages-of-a-query)
- [37: What is a parallel scan?](#37-what-is-a-parallel-scan)
- [38: What is the ReturnConsumedCapacity parameter for?](#38-what-is-the-returnconsumedcapacity-parameter-for)
- [39: What is the difference between TTL and a scheduled delete job?](#39-what-is-the-difference-between-ttl-and-a-scheduled-delete-job)
- [40: Does TTL delete items at the exact time they expire?](#40-does-ttl-delete-items-at-the-exact-time-they-expire)
- [41: What is a transaction in DynamoDB?](#41-what-is-a-transaction-in-dynamodb)
- [42: Why are transactions more expensive?](#42-why-are-transactions-more-expensive)
- [43: What is an atomic counter in DynamoDB?](#43-what-is-an-atomic-counter-in-dynamodb)
- [44: Why is a read then write pattern slower than an update expression?](#44-why-is-a-read-then-write-pattern-slower-than-an-update-expression)
- [45: What is a ConditionExpression and does it cost extra?](#45-what-is-a-conditionexpression-and-does-it-cost-extra)
- [46: What are DynamoDB Streams?](#46-what-are-dynamodb-streams)
- [47: What is DynamoDB Accelerator (DAX)?](#47-what-is-dynamodb-accelerator-dax)
- [48: Which reads does DAX speed up?](#48-which-reads-does-dax-speed-up)
- [49: Should you cache DynamoDB reads in your app first?](#49-should-you-cache-dynamodb-reads-in-your-app-first)
- [50: How do you pick between the table and an index for a read?](#50-how-do-you-pick-between-the-table-and-an-index-for-a-read)

### Moderate Questions (51-100)

- [51: How do you find a hot partition in a live table?](#51-how-do-you-find-a-hot-partition-in-a-live-table)
- [52: What is Contributor Insights in DynamoDB?](#52-what-is-contributor-insights-in-dynamodb)
- [53: How do you spread writes for one very busy key?](#53-how-do-you-spread-writes-for-one-very-busy-key)
- [54: When is write sharding a bad idea?](#54-when-is-write-sharding-a-bad-idea)
- [55: What does adaptive capacity do?](#55-what-does-adaptive-capacity-do)
- [56: What are burst capacity and warm throughput?](#56-what-are-burst-capacity-and-warm-throughput)
- [57: How does auto scaling work for provisioned tables?](#57-how-does-auto-scaling-work-for-provisioned-tables)
- [58: Why does a table get throttled even when average usage is low?](#58-why-does-a-table-get-throttled-even-when-average-usage-is-low)
- [59: How should your app handle throttling errors?](#59-how-should-your-app-handle-throttling-errors)
- [60: Why do retries make throttling worse?](#60-why-do-retries-make-throttling-worse)
- [61: How do you reuse HTTP connections in the SDK v3 for Node.js?](#61-how-do-you-reuse-http-connections-in-the-sdk-v3-for-nodejs)
- [62: What is a projection in a GSI and how does it affect writes?](#62-what-is-a-projection-in-a-gsi-and-how-does-it-affect-writes)
- [63: How do you avoid a scan when you need to count items?](#63-how-do-you-avoid-a-scan-when-you-need-to-count-items)
- [64: What is the Select option in a Query?](#64-what-is-the-select-option-in-a-query)
- [65: How does a single-table design help performance?](#65-how-does-a-single-table-design-help-performance)
- [66: What are overloaded keys in single-table design?](#66-what-are-overloaded-keys-in-single-table-design)
- [67: How do you model a one-to-many relationship efficiently?](#67-how-do-you-model-a-one-to-many-relationship-efficiently)
- [68: What is a time-series data layout in DynamoDB?](#68-what-is-a-time-series-data-layout-in-dynamodb)
- [69: Why do very large partitions slow things down?](#69-why-do-very-large-partitions-slow-things-down)
- [70: Why is GetItem cheaper than Query for one item?](#70-why-is-getitem-cheaper-than-query-for-one-item)
- [71: What is the cost of an eventually consistent read compared with a strongly consistent read?](#71-what-is-the-cost-of-an-eventually-consistent-read-compared-with-a-strongly-consistent-read)
- [72: What is a Standard-Infrequent Access table class?](#72-what-is-a-standard-infrequent-access-table-class)
- [73: How can you reduce the size of your items?](#73-how-can-you-reduce-the-size-of-your-items)
- [74: Does compressing data in DynamoDB always help?](#74-does-compressing-data-in-dynamodb-always-help)
- [75: How do you move large attachments out of DynamoDB?](#75-how-do-you-move-large-attachments-out-of-dynamodb)
- [76: How do you choose between on-demand and provisioned for a new table?](#76-how-do-you-choose-between-on-demand-and-provisioned-for-a-new-table)
- [77: What metric tells you that provisioned capacity is too low?](#77-what-metric-tells-you-that-provisioned-capacity-is-too-low)
- [78: What metric tells you that provisioned capacity is too high?](#78-what-metric-tells-you-that-provisioned-capacity-is-too-high)
- [79: How do you load a lot of data into DynamoDB quickly?](#79-how-do-you-load-a-lot-of-data-into-dynamodb-quickly)
- [80: Why should you limit the parallelism when you bulk load?](#80-why-should-you-limit-the-parallelism-when-you-bulk-load)
- [81: What is the export to S3 feature used for?](#81-what-is-the-export-to-s3-feature-used-for)
- [82: Why is point-in-time recovery (PITR) a cost question?](#82-why-is-point-in-time-recovery-pitr-a-cost-question)
- [83: How do global tables affect cost and latency?](#83-how-do-global-tables-affect-cost-and-latency)
- [84: Why can a write to a global table take longer to show up in another Region?](#84-why-can-a-write-to-a-global-table-take-longer-to-show-up-in-another-region)
- [85: What is the best way to read data that is shared by many users?](#85-what-is-the-best-way-to-read-data-that-is-shared-by-many-users)
- [86: How does a cache in front of DynamoDB affect consistency?](#86-how-does-a-cache-in-front-of-dynamodb-affect-consistency)
- [87: How do you avoid a fan-out of many small requests?](#87-how-do-you-avoid-a-fan-out-of-many-small-requests)
- [88: What is the cost of a GetItem call on an item that does not exist?](#88-what-is-the-cost-of-a-getitem-call-on-an-item-that-does-not-exist)
- [89: Why do you pick a key that matches your access pattern?](#89-why-do-you-pick-a-key-that-matches-your-access-pattern)
- [90: How do you handle a query that needs two different sort orders?](#90-how-do-you-handle-a-query-that-needs-two-different-sort-orders)
- [91: How do you query by a range of values across many partitions?](#91-how-do-you-query-by-a-range-of-values-across-many-partitions)
- [92: What is the cost of a Query that returns no items?](#92-what-is-the-cost-of-a-query-that-returns-no-items)
- [93: What is the best way to measure the cost of a single request?](#93-what-is-the-best-way-to-measure-the-cost-of-a-single-request)
- [94: Why is the cost of a Query harder to predict than GetItem?](#94-why-is-the-cost-of-a-query-harder-to-predict-than-getitem)
- [95: What is the risk of an unbounded list in one item?](#95-what-is-the-risk-of-an-unbounded-list-in-one-item)
- [96: Why can a large Query page slow down your API?](#96-why-can-a-large-query-page-slow-down-your-api)
- [97: How do you reduce the cost of frequent updates to the same item?](#97-how-do-you-reduce-the-cost-of-frequent-updates-to-the-same-item)
- [98: What is the effect of a large number of GSIs on write speed?](#98-what-is-the-effect-of-a-large-number-of-gsis-on-write-speed)
- [99: How do you find out which queries are expensive in production?](#99-how-do-you-find-out-which-queries-are-expensive-in-production)
- [100: What is a common cause of higher DynamoDB bills than expected?](#100-what-is-a-common-cause-of-higher-dynamodb-bills-than-expected)

### Advanced Questions (101-150)

- [101: How does DynamoDB spread data across partitions?](#101-how-does-dynamodb-spread-data-across-partitions)
- [102: What happens when a partition splits?](#102-what-happens-when-a-partition-splits)
- [103: Why is a sort key with a time prefix a risk for a hot range?](#103-why-is-a-sort-key-with-a-time-prefix-a-risk-for-a-hot-range)
- [104: What is the item collection size limit with LSIs?](#104-what-is-the-item-collection-size-limit-with-lsis)
- [105: How do you avoid the 10 GB item collection limit?](#105-how-do-you-avoid-the-10-gb-item-collection-limit)
- [106: What is the trade-off between LSIs and GSIs for performance?](#106-what-is-the-trade-off-between-lsis-and-gsis-for-performance)
- [107: How does a GSI get its own capacity?](#107-how-does-a-gsi-get-its-own-capacity)
- [108: Why can a GSI fall behind during a write spike?](#108-why-can-a-gsi-fall-behind-during-a-write-spike)
- [109: How do you design a GSI to avoid hot partitions?](#109-how-do-you-design-a-gsi-to-avoid-hot-partitions)
- [110: What is the effect of a low-cardinality GSI key?](#110-what-is-the-effect-of-a-low-cardinality-gsi-key)
- [111: How do the ConsumedCapacity values differ for a Query with a filter?](#111-how-do-the-consumedcapacity-values-differ-for-a-query-with-a-filter)
- [112: What are the costs of a transaction with TransactWriteItems?](#112-what-are-the-costs-of-a-transaction-with-transactwriteitems)
- [113: How does a transaction behave under contention?](#113-how-does-a-transaction-behave-under-contention)
- [114: What is the cost of a TransactGetItems call?](#114-what-is-the-cost-of-a-transactgetitems-call)
- [115: What does a conditional write cost under high concurrency?](#115-what-does-a-conditional-write-cost-under-high-concurrency)
- [116: How do you design for optimistic locking efficiently?](#116-how-do-you-design-for-optimistic-locking-efficiently)
- [117: Why is a Scan with parallel segments not a good fit for request paths?](#117-why-is-a-scan-with-parallel-segments-not-a-good-fit-for-request-paths)
- [118: How do you process a large table in batches without hurting live traffic?](#118-how-do-you-process-a-large-table-in-batches-without-hurting-live-traffic)
- [119: What is the performance risk of a DynamoDB Streams consumer?](#119-what-is-the-performance-risk-of-a-dynamodb-streams-consumer)
- [120: How do you cut Lambda and Streams cost with batching?](#120-how-do-you-cut-lambda-and-streams-cost-with-batching)
- [121: Why is DAX not always faster for writes?](#121-why-is-dax-not-always-faster-for-writes)
- [122: How does DAX handle the item cache and the query cache?](#122-how-does-dax-handle-the-item-cache-and-the-query-cache)
- [123: Should you use DAX in front of a table with strongly consistent reads?](#123-should-you-use-dax-in-front-of-a-table-with-strongly-consistent-reads)
- [124: How do you use DAX from Node.js with SDK v3?](#124-how-do-you-use-dax-from-nodejs-with-sdk-v3)
- [125: What is a good plan for a read-heavy table with some hot items?](#125-what-is-a-good-plan-for-a-read-heavy-table-with-some-hot-items)
- [126: How do you test that a key design will scale before launch?](#126-how-do-you-test-that-a-key-design-will-scale-before-launch)
- [127: How do you test DynamoDB code locally without paying for every call?](#127-how-do-you-test-dynamodb-code-locally-without-paying-for-every-call)
- [128: How do you size a table for a known peak and a steady baseline?](#128-how-do-you-size-a-table-for-a-known-peak-and-a-steady-baseline)
- [129: What is the impact of item size on throughput?](#129-what-is-the-impact-of-item-size-on-throughput)
- [130: How does a projection in a query affect the speed of a large item?](#130-how-does-a-projection-in-a-query-affect-the-speed-of-a-large-item)
- [131: Why might splitting one item into several improve performance?](#131-why-might-splitting-one-item-into-several-improve-performance)
- [132: What is the trade-off of denormalization in DynamoDB?](#132-what-is-the-trade-off-of-denormalization-in-dynamodb)
- [133: How do you keep denormalized copies in sync cheaply?](#133-how-do-you-keep-denormalized-copies-in-sync-cheaply)
- [134: What is an inverted index pattern and when is it expensive?](#134-what-is-an-inverted-index-pattern-and-when-is-it-expensive)
- [135: How do you handle a "top N" leaderboard in DynamoDB efficiently?](#135-how-do-you-handle-a-top-n-leaderboard-in-dynamodb-efficiently)
- [136: What is the cost of a leaderboard that updates every second?](#136-what-is-the-cost-of-a-leaderboard-that-updates-every-second)
- [137: How do you paginate a large result set without deep offsets?](#137-how-do-you-paginate-a-large-result-set-without-deep-offsets)
- [138: What is the cost of a time-based cleanup with TTL on a very large table?](#138-what-is-the-cost-of-a-time-based-cleanup-with-ttl-on-a-very-large-table)
- [139: Why is the choice of region important for performance and cost?](#139-why-is-the-choice-of-region-important-for-performance-and-cost)
- [140: How do you reduce data transfer costs with DynamoDB?](#140-how-do-you-reduce-data-transfer-costs-with-dynamodb)
- [141: What are the warm-up and cold-start costs of the SDK in Lambda?](#141-what-are-the-warm-up-and-cold-start-costs-of-the-sdk-in-lambda)
- [142: How do you import only the clients you need in SDK v3?](#142-how-do-you-import-only-the-clients-you-need-in-sdk-v3)
- [143: How do you measure latency for DynamoDB calls in production?](#143-how-do-you-measure-latency-for-dynamodb-calls-in-production)
- [144: What does a p99 latency spike in DynamoDB usually point to?](#144-what-does-a-p99-latency-spike-in-dynamodb-usually-point-to)
- [145: How do you reduce retries under throttling without losing requests?](#145-how-do-you-reduce-retries-under-throttling-without-losing-requests)
- [146: What is a good way to design an order system for fast reads and writes?](#146-what-is-a-good-way-to-design-an-order-system-for-fast-reads-and-writes)
- [147: How do you choose between a single table and many tables for performance?](#147-how-do-you-choose-between-a-single-table-and-many-tables-for-performance)
- [148: What would you check if a DynamoDB bill doubled in one month?](#148-what-would-you-check-if-a-dynamodb-bill-doubled-in-one-month)
- [149: How do you design a rate limiter on DynamoDB with good performance?](#149-how-do-you-design-a-rate-limiter-on-dynamodb-with-good-performance)
- [150: How would you approach DynamoDB performance work in a new service?](#150-how-would-you-approach-dynamodb-performance-work-in-a-new-service)

---

# Easy Questions (1-50)

## 1: What does DynamoDB performance mostly depend on?

Most of it depends on how you model the data and which keys you use. DynamoDB is built to give single-digit millisecond reads and writes at any scale, but only if each request can go to a small, well-spread set of items. A good partition key and access pattern matter far more than tuning a server, because there is no server to tune.

## 2: What is a read capacity unit (RCU)?

One RCU is one strongly consistent read of an item up to 4 KB per second. An eventually consistent read of the same size costs half of that, and a transactional read costs double. Larger items use more units, rounded up to the next 4 KB for reads.

## 3: What is a write capacity unit (WCU)?

One WCU is one write of an item up to 1 KB per second. Writes to larger items round up to the next 1 KB. A standard write costs 1 WCU per KB, and a transactional write costs 2 WCU per KB.

## 4: What is the difference between on-demand and provisioned capacity mode?

On-demand mode charges per read and write request and scales without you setting any numbers. Provisioned mode lets you set a fixed number of RCUs and WCUs per second, and you pay for that capacity whether you use it or not. Provisioned mode with auto scaling is usually cheaper for steady traffic, and on-demand is simpler for traffic that is spiky or hard to predict.

## 5: When is provisioned capacity cheaper than on-demand?

Provisioned capacity is usually cheaper when traffic is steady and predictable, because you pay for a fixed amount of capacity per hour. The break-even point depends on your traffic and the current AWS price list, so compare both modes with your real numbers before you choose. Check the price list at the time you decide, because prices change.

## 6: What does a partition key do for performance?

The partition key decides which physical partition stores an item. DynamoDB hashes the key and places items with different keys across many partitions. A key with many distinct values spreads the load well, and a key with few values sends most of the traffic to a few partitions.

## 7: What is a hot partition?

A hot partition is a partition that receives much more traffic than the others. It can be throttled even when the table has plenty of total capacity left. The usual cause is a partition key with too few distinct values, or a key where most traffic goes to one value.

## 8: Why should you avoid using a timestamp alone as a partition key?

All writes that happen in the same time window share the same key value, so they land on the same partition. That creates a hot partition during peak times. A better choice is a key that spreads writes, such as a user ID or a device ID, with the timestamp in the sort key.

## 9: What is a sort key and why does it help performance?

The sort key orders items that share a partition key. It lets you read a range of related items with one Query call, such as the last 24 hours of orders for one customer. Range reads on one partition are much faster and cheaper than many separate GetItem calls.

## 10: What is the difference between GetItem and Query?

GetItem reads one item using its full primary key. Query reads all items that share one partition key value and can filter on the sort key with a condition. GetItem is the cheapest way to read one item, and Query is the right tool for reading a related group.

## 11: Why is Scan usually slow and expensive?

A Scan reads every item in the table or index, one page after another, even if you only need a few. You pay read units for everything it reads, and a FilterExpression does not lower that cost because the filter runs after the read. Use Query with the right key whenever you can.

## 12: Does a FilterExpression reduce the read units a Query uses?

No. DynamoDB applies the filter after it reads the matching items, so you still pay read units for all the items it read. A filter only reduces the data sent back to your app. To cut read cost, design the keys so that the items you need are the only ones read.

## 13: What does ProjectionExpression change?

ProjectionExpression limits the attributes returned to your app. It reduces the bytes sent over the network and the memory your app uses. It does not reduce the read units, because DynamoDB still reads the whole item to charge for it.

## 14: Why should you use ProjectionExpression?

It cuts network transfer and parsing time, especially for items with large attributes you do not need. This makes responses faster. Remember that the read cost stays the same.

## 15: What is the maximum size of one DynamoDB item?

One item can be up to 400 KB. This limit includes the attribute names and values together. Large blobs such as images or long documents should go to Amazon S3, with only the S3 key stored in DynamoDB.

## 16: Why do long attribute names matter?

Attribute names count toward the item size. Shorter names make each item smaller, which means fewer read and write units per item and less storage. This matters most for tables with millions of small items.

## 17: How do you read a single item in SDK v3 with the document client?

Create the low-level client once and wrap it with the document client. Then use GetCommand with the table name and key. The document client converts JavaScript values for you.

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export async function getUser(userId) {
  const { Item } = await client.send(
    new GetCommand({
      TableName: "Users",
      Key: { pk: `USER#${userId}`, sk: "PROFILE" },
    }),
  );
  return Item;
}
```

## 18: Why should you create the DynamoDB client outside the function handler?

Creating a client is costly, because it sets up configuration, credentials and the HTTP connection pool. If you create it once at module load, every call reuses the same connections. In AWS Lambda this also helps warm starts, since the client survives between invocations.

## 19: How do you ask for strongly consistent reads in SDK v3?

Set ConsistentRead to true on GetCommand or QueryCommand on the base table. Strongly consistent reads cost twice as much as eventually consistent reads, so use them only where your app needs the latest value. Global secondary indexes do not support them.

## 20: Are reads eventually consistent by default?

Yes. The default read is eventually consistent, which is cheaper and faster on average. It may return slightly old data just after a write.

## 21: What is BatchWriteItem for?

BatchWriteItem puts or deletes up to 25 items in one request, with a total payload limit of 16 MB. It saves network round trips compared with one request per item. It does not support update operations or condition expressions.

## 22: What happens to items that BatchWriteItem does not write?

DynamoDB may return some requests in UnprocessedItems instead of failing the whole call. Your code must send those again, with exponential backoff and jitter. Ignoring them loses data silently.

## 23: What is BatchGetItem for?

BatchGetItem reads up to 100 items by primary key, possibly from several tables, in one request. It saves round trips when you already know the keys. Like other batch calls, it can return UnprocessedKeys that you must retry.

## 24: Is a batch call cheaper than separate calls?

The read and write units are the same, because each item is still charged on its own. A batch call is faster because it uses fewer round trips. Do not expect a lower bill from batching alone.

## 25: How do you write a batch with the document client?

Use BatchWriteCommand, split your items into groups of 25, and retry any unprocessed items. Keep the retry loop small and bounded.

```javascript
import { BatchWriteCommand } from "@aws-sdk/lib-dynamodb";

export async function putAll(client, tableName, items) {
  for (let i = 0; i < items.length; i += 25) {
    let requests = items
      .slice(i, i + 25)
      .map((Item) => ({ PutRequest: { Item } }));
    let attempt = 0;
    while (requests.length > 0) {
      const res = await client.send(
        new BatchWriteCommand({ RequestItems: { [tableName]: requests } }),
      );
      requests = res.UnprocessedItems?.[tableName] ?? [];
      if (requests.length > 0) {
        attempt += 1;
        await new Promise((r) =>
          setTimeout(r, Math.min(2 ** attempt * 50, 2000)),
        );
      }
    }
  }
}
```

## 26: What is a global secondary index (GSI)?

A GSI is a second copy of some of your table's data with a different partition key and sort key. It lets you query by an attribute that is not the table key. DynamoDB keeps it updated in the background, and each GSI costs storage and write capacity.

## 27: What is a local secondary index (LSI)?

An LSI uses the same partition key as the table but a different sort key. It can only be created when the table is created. It shares the partition's throughput with the base table, so it has tighter size limits per partition key value.

## 28: Why do GSI writes cost extra?

Each write to the base table also updates every GSI that includes the item. So a table with five GSIs can cost much more to write than the same table with none. Only index attributes you really query.

## 29: What is a sparse index?

A sparse index is a GSI where only some items have the index key attributes. Items without those attributes are not copied into the index. This makes the index small and cheap, and it is a common trick for "show me the open orders" queries.

## 30: What does a GSI projection setting control?

The projection decides which attributes are copied into the index. KEYS_ONLY copies only the keys, INCLUDE copies the keys plus a list of attributes, and ALL copies the whole item. A smaller projection means less storage and cheaper writes, but a query may need an extra read on the base table if it asks for other attributes.

## 31: Are GSI reads consistent?

No. Reads from a global secondary index are always eventually consistent. Reads from a local secondary index can be strongly consistent.

## 32: How do you query a GSI with SDK v3?

Pass the index name in IndexName on QueryCommand. Use the index key attributes in KeyConditionExpression. The same rules as a table query apply.

```javascript
import { QueryCommand } from "@aws-sdk/lib-dynamodb";

export function openOrdersForStatus(client, status) {
  return client.send(
    new QueryCommand({
      TableName: "Orders",
      IndexName: "byStatus",
      KeyConditionExpression: "#s = :status",
      ExpressionAttributeNames: { "#s": "status" },
      ExpressionAttributeValues: { ":status": status },
      ProjectionExpression: "orderId, total",
    }),
  );
}
```

## 33: Why do you need ExpressionAttributeNames?

Some attribute names are reserved words in DynamoDB, such as status, name or size. Using a placeholder like #s avoids errors. It is a small fix, but it is needed to avoid failed requests.

## 34: What is the page size limit of a Query?

A Query or Scan returns at most 1 MB of data per call. If there is more, the response includes LastEvaluatedKey. You must send another request with ExclusiveStartKey to get the next page.

## 35: What does the Limit parameter do in a Query?

Limit sets the maximum number of items DynamoDB evaluates per call, before any FilterExpression is applied. Your page can come back with fewer items than Limit, even when more matching items exist. Check LastEvaluatedKey, not the item count, to know if there is more data.

## 36: How do you read all pages of a Query?

Loop while LastEvaluatedKey is present, and pass it back as ExclusiveStartKey. Stop when it is missing.

```javascript
import { QueryCommand } from "@aws-sdk/lib-dynamodb";

export async function allItemsForPartition(client, pk) {
  const items = [];
  let startKey;
  do {
    const res = await client.send(
      new QueryCommand({
        TableName: "Events",
        KeyConditionExpression: "pk = :pk",
        ExpressionAttributeValues: { ":pk": pk },
        ExclusiveStartKey: startKey,
      }),
    );
    items.push(...(res.Items ?? []));
    startKey = res.LastEvaluatedKey;
  } while (startKey);
  return items;
}
```

## 37: What is a parallel scan?

A parallel scan splits the table into segments, and each worker scans one segment with Segment and TotalSegments. It finishes faster, but it uses the same read units as one normal scan and can take up a lot of table capacity. Use it for backfills or migrations, not for hot request paths.

## 38: What is the ReturnConsumedCapacity parameter for?

It tells you how many read or write units a call used. You can set it to TOTAL or INDEXES on most calls. Use it in development or with sampled traffic to find expensive queries.

## 39: What is the difference between TTL and a scheduled delete job?

DynamoDB Time to Live (TTL) deletes items after the time in a number attribute has passed. The deletes happen in the background and do not use write capacity. A scheduled job that deletes rows one by one uses read and write units for every item.

## 40: Does TTL delete items at the exact time they expire?

No. Deletion can happen some time after the TTL value, often within a few days. Your app should filter out expired items when it reads, if an old item would cause a wrong result.

## 41: What is a transaction in DynamoDB?

A transaction groups up to 100 actions across one or more tables so that they all succeed or all fail. It is useful for consistency. It costs twice the normal read and write units, so use it only when you need the all-or-nothing rule.

## 42: Why are transactions more expensive?

DynamoDB does extra work to keep the items consistent, and each action is charged at double the normal rate. Using transactions for simple single-item updates wastes capacity. A single-item update is already atomic.

## 43: What is an atomic counter in DynamoDB?

An atomic counter is an update that adds a number to an attribute, such as ADD or SET with arithmetic. It does not need a read first. This avoids a read-modify-write cycle that can lose updates.

```javascript
import { UpdateCommand } from "@aws-sdk/lib-dynamodb";

export function incrementViews(client, videoId) {
  return client.send(
    new UpdateCommand({
      TableName: "Videos",
      Key: { pk: `VIDEO#${videoId}`, sk: "STATS" },
      UpdateExpression: "ADD #v :one",
      ExpressionAttributeNames: { "#v": "views" },
      ExpressionAttributeValues: { ":one": 1 },
    }),
  );
}
```

## 44: Why is a read then write pattern slower than an update expression?

It takes two round trips, and another writer can change the item between the read and the write. An UpdateCommand with an expression changes the item in one request on the server. It is faster and safer under load.

## 45: What is a ConditionExpression and does it cost extra?

A ConditionExpression makes a write happen only when a check passes, such as "the item does not exist". It does not add a request. But if the condition fails, the write still uses write capacity, so avoid using it to test things that you can check in a cheaper way.

## 46: What are DynamoDB Streams?

DynamoDB Streams records a time-ordered list of item changes for up to 24 hours. Consumers, often Lambda functions, read the changes and update other systems. Streams do not slow down the table, but each consumer adds cost and needs to keep up.

## 47: What is DynamoDB Accelerator (DAX)?

DAX is a managed in-memory cache placed in front of a DynamoDB table. It can return reads in microseconds for items and queries that are already cached. Your app talks to DAX with its own client, and DAX talks to the table.

## 48: Which reads does DAX speed up?

DAX speeds up eventually consistent reads. Strongly consistent reads and transactions go through to DynamoDB, so DAX does not help them. Check this before you design around it.

## 49: Should you cache DynamoDB reads in your app first?

Often yes. A small in-process cache or a Redis cache with a short time to live can remove most repeated reads for hot items. Add DAX only when you need its specific behavior or its latency gain is worth the cost.

## 50: How do you pick between the table and an index for a read?

Pick the table when you know the primary key, because it is the cheapest and most consistent path. Pick a GSI when you need a different key and can accept eventual consistency. Avoid reading from a Scan to find items that a GSI could find.

# Moderate Questions (51-100)

## 51: How do you find a hot partition in a live table?

Look at CloudWatch metrics for throttled requests and consumed capacity, and use Contributor Insights to see the most accessed keys. If a few keys take most of the traffic, the key design is the cause. Fix the key, not just the capacity.

## 52: What is Contributor Insights in DynamoDB?

It is a CloudWatch feature that ranks the most accessed and most throttled partition and sort key values over time. It helps you find hot keys without guessing. It has a cost, so turn it on for investigations rather than all the time.

## 53: How do you spread writes for one very busy key?

Write sharding adds a suffix, such as a number from 0 to 9, to the partition key. Writes spread over 10 partition key values. Reads must query all 10 values and combine the results, so the trade-off is more read work for more write capacity.

```javascript
const SHARDS = 10;

export function shardedKey(baseKey) {
  const shard = Math.floor(Math.random() * SHARDS);
  return `${baseKey}#${shard}`;
}

export function allShardKeys(baseKey) {
  return Array.from({ length: SHARDS }, (_, i) => `${baseKey}#${i}`);
}
```

## 54: When is write sharding a bad idea?

It is a bad idea when reads are frequent, because each read now becomes many queries. It is also wrong when you need the exact count right away. Try a better key, caching, or an on-demand table first.

## 55: What does adaptive capacity do?

Adaptive capacity moves hot items to their own partitions when traffic is uneven. It lets a table use its total provisioned capacity even if one partition gets more than its share. It is on by default and has no extra cost, but it cannot make a table exceed its total capacity.

## 56: What are burst capacity and warm throughput?

Burst capacity lets a table use some unused capacity for short spikes, but AWS does not guarantee it. Warm throughput on an on-demand table sets the read and write throughput that is ready at once for a spike. Use it when you know a sudden peak is coming, such as a sale.

## 57: How does auto scaling work for provisioned tables?

Auto scaling watches the consumed capacity and changes the provisioned RCUs and WCUs to match a target utilization, such as 70 percent. It reacts over minutes, not seconds, so sudden bursts can still be throttled. Set minimum and maximum values that match your real traffic.

## 58: Why does a table get throttled even when average usage is low?

Throttling depends on the rate per second and on each partition, not on the average over an hour. A short spike or one hot key can throttle requests while the table looks idle on a chart. Check the per-second and per-partition metrics.

## 59: How should your app handle throttling errors?

Retry with exponential backoff and jitter. The AWS SDK v3 retries throttling errors on its own, using the standard retry mode by default. You can set the number of attempts or switch to adaptive retry mode when the table is under heavy load.

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";

export const dynamoClient = new DynamoDBClient({
  region: process.env.AWS_REGION,
  maxAttempts: 5,
  retryMode: "adaptive",
});
```

## 60: Why do retries make throttling worse?

If many clients retry at the same time with no delay, they send a wave of new requests that hits the same limit. Jitter spreads the retries over time. Also limit the total number of attempts so that a request does not hang for minutes.

## 61: How do you reuse HTTP connections in the SDK v3 for Node.js?

Create one client and keep it for the life of the process. You can also pass a custom request handler with a keep-alive HTTPS agent and a set socket limit. This avoids the cost of a new TLS handshake on each call.

```javascript
import https from "node:https";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { NodeHttpHandler } from "@smithy/node-http-handler";

export const client = new DynamoDBClient({
  requestHandler: new NodeHttpHandler({
    httpsAgent: new https.Agent({ keepAlive: true, maxSockets: 50 }),
  }),
});
```

## 62: What is a projection in a GSI and how does it affect writes?

A projection that copies many attributes makes each write to the base table larger in the index too. That raises the WCU cost and the storage. Keep index projections small and fetch the rest from the base table only when needed.

## 63: How do you avoid a scan when you need to count items?

Keep a counter item and update it with an atomic ADD on each write. A Scan with Select COUNT still reads every item and costs read units for the whole table. Counters are slightly harder to keep correct, but they cost very little to read.

## 64: What is the Select option in a Query?

Select controls which attributes are returned. COUNT returns only the number of matching items. It still uses the same read units as a normal Query on the same data, so it saves network, not capacity.

## 65: How does a single-table design help performance?

It stores several entity types in one table with shared key patterns, so one Query can return related items together. This removes joins and round trips. It makes the access patterns harder to change later, so you design it from the queries you need.

## 66: What are overloaded keys in single-table design?

Overloaded keys mean the same attribute holds different kinds of values for different item types, such as pk values like USER#1 and ORDER#9. The key prefix tells you the type. Good prefixes let a single query return a user and their orders together.

## 67: How do you model a one-to-many relationship efficiently?

Put the parent and the children under the same partition key and give each child a sort key with a prefix. One Query then returns the parent and the first page of children. If the list gets very long, split it by time or by a bucket.

## 68: What is a time-series data layout in DynamoDB?

Use a key that combines a device or source ID with a time bucket, such as one day or one hour. The partition key is the device and the day, and the sort key is the timestamp. This keeps each partition from growing without limit and lets you query one time range quickly.

## 69: Why do very large partitions slow things down?

A single partition key value can hold up to 10 GB of data for a table with an LSI. Large item collections make queries slower and make the LSI limit a real problem. Use time buckets or splits so that no one key collects unlimited data.

## 70: Why is GetItem cheaper than Query for one item?

GetItem reads exactly one item by its full key. A Query with a key condition can read more items and has more overhead. If you know the full key, use GetItem.

## 71: What is the cost of an eventually consistent read compared with a strongly consistent read?

An eventually consistent read costs half a read unit per 4 KB. A strongly consistent read costs one read unit per 4 KB. For data that tolerates a short delay, eventual consistency halves the read bill.

## 72: What is a Standard-Infrequent Access table class?

The Standard-Infrequent Access (Standard-IA) table class lowers storage cost for tables that you read rarely. Read and write requests cost more than in the Standard class. Check the cost of your real read and write volume before you switch.

## 73: How can you reduce the size of your items?

Use short but clear attribute names, store numbers as numbers rather than strings, and avoid storing data you never read. For large text, you can compress it before storing it as binary. Smaller items mean fewer units per read and write.

## 74: Does compressing data in DynamoDB always help?

It helps when the items are large and you read them whole. It does not help small items, because the savings are too small. It also makes the data harder to query by attribute, so only store compressed fields that you never filter on.

## 75: How do you move large attachments out of DynamoDB?

Store the file in Amazon S3 with a key that matches the item, and keep only the S3 key and metadata in DynamoDB. This keeps items small and reads fast. Use a presigned URL when the browser needs to download the file.

## 76: How do you choose between on-demand and provisioned for a new table?

Start with on-demand if traffic is new or unknown. Once you have a few weeks of metrics and the traffic is steady, compare the bill with provisioned capacity and auto scaling. Switching modes is allowed, but there are limits on how often you can switch, so plan before you change it.

## 77: What metric tells you that provisioned capacity is too low?

Throttled request counts, such as ReadThrottleEvents and WriteThrottleEvents, show that requests are being rejected. Consumed capacity close to the provisioned value for a long time also shows that you need more. Check both per table and per index.

## 78: What metric tells you that provisioned capacity is too high?

Consumed capacity that stays far below the provisioned value over a long period means you pay for capacity you do not use. Lower the provisioned values or lower the auto scaling minimum. Test the change at a quiet time first.

## 79: How do you load a lot of data into DynamoDB quickly?

Use BatchWriteItem with 25 items per call, many calls in parallel with a limit, and retry the unprocessed items with backoff. Raise the write capacity for the load and lower it after. For a very large initial load, the import from Amazon S3 feature can create a table from files in S3 without using your write capacity.

## 80: Why should you limit the parallelism when you bulk load?

Too many parallel writes make the hot partitions throttle and waste retries. Set a fixed concurrency, such as 10 to 20 in-flight requests, and measure throttling. More parallel work is not always faster.

## 81: What is the export to S3 feature used for?

Point-in-time export writes a table snapshot to S3 without scanning the table. It does not use read capacity, so it is good for analytics, backups for analysis or data lakes. It is much cheaper than a full Scan for the same data.

## 82: Why is point-in-time recovery (PITR) a cost question?

PITR keeps continuous backups for 35 days and charges for the stored backup data. It does not slow down reads or writes. Turn it on for tables where you need recovery and check the storage cost on large, churning tables.

## 83: How do global tables affect cost and latency?

Global tables copy the data to other AWS Regions, so reads can be served close to users. Each replica pays for its own writes, and cross-Region data transfer adds cost. The main gain is lower read latency for users far from the main Region.

## 84: Why can a write to a global table take longer to show up in another Region?

Replication is asynchronous, so a write in one Region reaches another Region after a short delay. If a user writes in one Region and reads in another, they can see old data for a moment. Design the app so that this is acceptable or route the user's reads to the same Region.

## 85: What is the best way to read data that is shared by many users?

Cache it. A common approach is a short time to live (TTL) in the app or in a cache such as Redis, so most reads never reach DynamoDB. DAX can also help, but a cache in front of the table is often enough.

## 86: How does a cache in front of DynamoDB affect consistency?

The cache can return old data until its time to live expires. Pick a time to live that matches how fresh the data must be. For data that must be exact, such as a balance, read from the table with a strongly consistent read.

## 87: How do you avoid a fan-out of many small requests?

Store the data in the shape you read it. Use a single item for data that you always read together, or a single Query for a group of items. Fewer round trips means lower latency and lower total request count.

## 88: What is the cost of a GetItem call on an item that does not exist?

It still uses read capacity. A strongly consistent GetItem is charged at least one read unit, and an eventually consistent one at least half a unit. Missing keys are not free. If your app asks for many items that do not exist, a cache of known misses can help.

## 89: Why do you pick a key that matches your access pattern?

DynamoDB has no joins and no flexible queries, so every read must use a key or an index. If the key does not match the read, you need a Scan, which is slow and expensive. Design the keys from the list of queries first.

## 90: How do you handle a query that needs two different sort orders?

Use two GSIs with the same partition key but different sort keys. This is a normal pattern. Keep the number of GSIs low, because each one adds write cost.

## 91: How do you query by a range of values across many partitions?

A single Query works on one partition key only. To search a range across many values, you need a GSI keyed by a time bucket, or a set of queries in parallel, one for each bucket. Parallel queries should be limited in concurrency.

## 92: What is the cost of a Query that returns no items?

A Query that matches nothing still uses a small amount of read capacity for the work it did. The cost is low, but a loop of many empty queries adds up. Check whether you need that query at all.

## 93: What is the best way to measure the cost of a single request?

Set ReturnConsumedCapacity to TOTAL or INDEXES on a test call and read the ConsumedCapacity field in the response. Log it in staging and on a small sample of production traffic. This gives you real numbers instead of guesses.

```javascript
import { QueryCommand } from "@aws-sdk/lib-dynamodb";

const res = await client.send(
  new QueryCommand({
    TableName: "Orders",
    KeyConditionExpression: "pk = :pk",
    ExpressionAttributeValues: { ":pk": "CUSTOMER#42" },
    ReturnConsumedCapacity: "INDEXES",
  }),
);
console.log(res.ConsumedCapacity);
```

## 94: Why is the cost of a Query harder to predict than GetItem?

A Query reads a varying number of items, and the size of each item changes. Its cost grows with the number of items it touches, even when it returns only a few. Set a Limit and keep the sort key range narrow to control this.

## 95: What is the risk of an unbounded list in one item?

An item can hold a list that keeps growing, but the item size limit is 400 KB. Writes are charged by item size, so a big list makes every update to that item expensive, and reads of the item get slower. Store child items in separate rows under the same partition key instead.

## 96: Why can a large Query page slow down your API?

The API waits for the full response of a Query. A page of 1 MB takes more time to send and parse than a small page. Set a Limit that matches what the user sees on screen and page the rest.

## 97: How do you reduce the cost of frequent updates to the same item?

Group changes in the app and write once, or split the frequently changing fields into their own item. Updates to one item all go to the same partition, so the same key can be hot. Keep the hot counter in a separate item.

## 98: What is the effect of a large number of GSIs on write speed?

Each GSI is updated for every base table write that touches its keys, and each index write is charged write capacity. If an index is throttled, writes to the base table can be throttled too. A table with many GSIs costs more to change and needs more capacity to keep up.

## 99: How do you find out which queries are expensive in production?

Turn on logging of ConsumedCapacity for a sample of requests, and add a tag or a name for each query in your logs. CloudWatch metrics show the table totals, so per-query numbers must come from your app. Keep the logging sampled so it does not add cost.

## 100: What is a common cause of higher DynamoDB bills than expected?

Scans in a background job, unused GSIs, very large items, retries from throttling and PITR on large tables are common causes. Check the cost report by usage type, then check the request counts in the table metrics. Fix the query pattern before you change capacity.

# Advanced Questions (101-150)

## 101: How does DynamoDB spread data across partitions?

DynamoDB hashes the partition key and stores items in partitions based on that hash. As data and throughput grow, it splits partitions. A partition is limited to 3,000 RCUs and 1,000 WCUs per second, and also to a storage size, so a good key spreads both traffic and data.

## 102: What happens when a partition splits?

The keys in the old partition are divided into two partitions. The split happens in the background and is transparent to your app. Splits do not fix a hot key, because all traffic for one key stays on one partition.

## 103: Why is a sort key with a time prefix a risk for a hot range?

If the newest items always fall in the same key range, one partition takes all the new writes. This is the same hot spot as a timestamp partition key, just one level down. Put a random or hashed element in the partition key so that recent writes spread out.

## 104: What is the item collection size limit with LSIs?

A table that has one or more LSIs can hold at most 10 GB of data for each partition key value, counting the table and all its LSIs. Writes that would go over the limit are rejected. You must design the partition key so no single value grows without bound.

## 105: How do you avoid the 10 GB item collection limit?

Split the collection by time, such as one partition key per month, or by a bucket. Use GSIs rather than LSIs when you need a different sort order, since GSIs do not have this limit. Monitor the size of large collections.

## 106: What is the trade-off between LSIs and GSIs for performance?

LSIs support strongly consistent reads and share the base table's capacity, but they must be created with the table and carry the 10 GB limit. GSIs can be added later and have their own capacity, but reads are eventually consistent and each write is copied. Choose based on consistency needs and table growth.

## 107: How does a GSI get its own capacity?

In provisioned mode, each GSI has its own RCUs and WCUs, set separately from the base table. In on-demand mode, each index scales on its own. An under-provisioned GSI throttles writes to the base table, so size them together.

## 108: Why can a GSI fall behind during a write spike?

GSI updates are applied asynchronously after the base table write. If the index is throttled, the update is retried and the index lags. Reads from the index may return data that is behind the table for a short time.

## 109: How do you design a GSI to avoid hot partitions?

Give the GSI key a high-cardinality value, such as a customer ID plus a date bucket, rather than a low-cardinality attribute such as status. A status GSI with three values sends almost every write to three partitions. Use a sparse index when only a small set of items need it.

## 110: What is the effect of a low-cardinality GSI key?

It creates a hot partition in the index even when the base table is well spread. The index is then throttled and writes to the base table can fail. Check the index metrics separately from the table metrics.

## 111: How do the ConsumedCapacity values differ for a Query with a filter?

ConsumedCapacity counts the data read from the table or index before the filter is applied. A Query that reads 100 items and returns 3 is charged for all 100. Compare the read units with the returned count to find filters that read too much.

## 112: What are the costs of a transaction with TransactWriteItems?

Each item in the transaction is charged at double the normal write units, and the request payload is limited to 4 MB. DynamoDB also coordinates the items in the transaction while it runs, so conflicting transactions can fail and need a retry. Use transactions for real multi-item consistency only.

## 113: How does a transaction behave under contention?

If another write touches the same item during a transaction, one request fails with a conflict error. The app must retry the whole transaction. Keep transactions short and touch as few items as possible to reduce conflicts.

## 114: What is the cost of a TransactGetItems call?

Each item read in a transaction is charged at double the normal read units. Use it when you need a consistent snapshot of several items. For a single item, a normal strongly consistent read is cheaper.

## 115: What does a conditional write cost under high concurrency?

Failed conditional writes still consume write capacity, so retries after a conflict cost more. Under high contention, many writers keep failing and retrying, which raises cost and latency. Reduce contention with sharding, queues or by changing the write pattern.

## 116: How do you design for optimistic locking efficiently?

Store a version number and use a ConditionExpression that checks it on update. Retry with a fresh read only when the condition fails. This avoids locks and keeps reads cheap, but it works best when conflicts are rare.

## 117: Why is a Scan with parallel segments not a good fit for request paths?

It reads the whole table, uses many read units at once, and can slow down other traffic. Even with segments, the total cost is the same as one full scan. Keep scans for offline jobs and use exports for analytics.

## 118: How do you process a large table in batches without hurting live traffic?

Scan in pages with a fixed Limit and sleep between pages, or use an export to S3 and process the files. Use a rate limit that keeps the consumed read capacity below a set share of the table. Run the job at a quiet time when you can.

## 119: What is the performance risk of a DynamoDB Streams consumer?

Streams keep changes for 24 hours and deliver them in order per item. A slow consumer falls behind and can hit the 24-hour retention, which loses changes. Add more shards or batch consumers, and watch the iterator age metric.

## 120: How do you cut Lambda and Streams cost with batching?

Set a larger batch size and a batching window on the event source mapping, so each Lambda call handles many changes. Filter events you do not need with the event source filter. Fewer invocations means lower cost and less overhead.

## 121: Why is DAX not always faster for writes?

DAX is a read cache, and writes go through it to the table, so they take at least as long as a normal write plus the DAX hop. The gain comes from reads. For write-heavy workloads, look at the key design and batching first.

## 122: How does DAX handle the item cache and the query cache?

DAX keeps one cache for items fetched by key and another for query and scan results. Each has its own time to live. Results can be stale until the time to live expires, so set it to match how fresh the data must be.

## 123: Should you use DAX in front of a table with strongly consistent reads?

Usually not, because DAX does not serve strongly consistent reads from its cache. Those reads go to the table, so DAX adds a hop and no gain. Use DAX for eventually consistent read-heavy traffic.

## 124: How do you use DAX from Node.js with SDK v3?

Use the DAX SDK for Node.js v3, which is published as @amazon-dax-sdk/lib-dax. The older amazon-dax-client package does not work with SDK v3. Check the current AWS migration guide for the client setup, because it changed from SDK v2.

## 125: What is a good plan for a read-heavy table with some hot items?

Use a key design that spreads normal items, add an in-process or Redis cache for the hot items with a short time to live, and use DAX only if eventually consistent reads still pressure the table. Watch the hit rate and the throttle metrics after each change.

## 126: How do you test that a key design will scale before launch?

Load test with realistic key distributions, not with random uniform keys. Use a skewed sample that matches production, such as a few celebrity users. Watch per-partition throttling and the consumed capacity per request. A test with uniform keys hides hot spots.

## 127: How do you test DynamoDB code locally without paying for every call?

Use DynamoDB Local, which runs on your machine, to test the logic and key patterns. It does not show real throughput or throttling, so run a final load test in a real AWS account with a small table. Keep the local test for correctness and the cloud test for performance.

## 128: How do you size a table for a known peak and a steady baseline?

Use provisioned mode with auto scaling for the baseline and set the maximum to cover the peak. For a short known peak, raise the warm throughput on an on-demand table. Measure the result with a load test before the event.

## 129: What is the impact of item size on throughput?

Throughput is measured in units, so a 4 KB item uses one RCU, while a 40 KB item uses ten. Large items cut the number of items per second your table can serve. Keep hot items small.

## 130: How does a projection in a query affect the speed of a large item?

The read still costs units for the full item size. The network and parsing cost drops. For a large item used by a hot path, store the small fields in one item and the large field in a separate item.

## 131: Why might splitting one item into several improve performance?

Items that change often and items that rarely change can be split so that the frequent updates write small items. The large, stable data is read less often and does not get rewritten. Each update costs less write capacity.

## 132: What is the trade-off of denormalization in DynamoDB?

You copy data into more items so that each read is a single request. Reads get faster and cheaper, but writes must update every copy. Choose it when reads far outnumber writes and the copies can be updated together with a transaction or a stream.

## 133: How do you keep denormalized copies in sync cheaply?

Use DynamoDB Streams with a Lambda function that updates the copies after a change. This keeps the write path fast and moves the work to a background consumer. Accept that the copies can be a little behind.

## 134: What is an inverted index pattern and when is it expensive?

An inverted index stores a copy of an item keyed by another attribute, so you can look it up by that attribute. It is a GSI in effect. It becomes expensive when the attribute changes often, because each change moves the item between index keys.

## 135: How do you handle a "top N" leaderboard in DynamoDB efficiently?

Use a GSI with a score bucket or a time-based key and a sort key on the score. A Query with ScanIndexForward set to false and a Limit returns the top items in one call. Watch for a hot partition if all writes share one bucket, and spread the bucket with a suffix.

```javascript
import { QueryCommand } from "@aws-sdk/lib-dynamodb";

export function topScores(client, board, count) {
  return client.send(
    new QueryCommand({
      TableName: "Scores",
      IndexName: "byBoardScore",
      KeyConditionExpression: "board = :board",
      ExpressionAttributeValues: { ":board": board },
      ScanIndexForward: false,
      Limit: count,
    }),
  );
}
```

## 136: What is the cost of a leaderboard that updates every second?

Each score change is a write to the base table and to the GSI, so the write cost doubles and the GSI can throttle. Batch the updates, or update the leaderboard on a timer instead of on each change. Check whether users need it live.

## 137: How do you paginate a large result set without deep offsets?

DynamoDB has no offset. Use LastEvaluatedKey as a cursor that you return to the client. Deep pages cost the same as the first page, so do not try to skip ahead with a large offset in the app.

## 138: What is the cost of a time-based cleanup with TTL on a very large table?

TTL deletes do not use write capacity, but they still take time and can lag. The stream of TTL deletes can flood consumers of DynamoDB Streams. Filter TTL delete events in the consumer if you do not need them.

## 139: Why is the choice of region important for performance and cost?

Latency depends on the distance between the app and the table. Put the app and the table in the same Region. Cross-Region reads add latency and data transfer cost, so use global tables only when users are far apart.

## 140: How do you reduce data transfer costs with DynamoDB?

Keep the app in the same Region as the table, use ProjectionExpression, and avoid returning items you do not show. Compress large fields before storage. Watch the data transfer line in the bill for cross-Region traffic.

## 141: What are the warm-up and cold-start costs of the SDK in Lambda?

Creating the client, loading credentials and opening the first connection add time to a cold start. Create the client outside the handler, keep the HTTP agent alive, and avoid loading parts of the SDK you do not use. Using only the clients you need keeps the bundle small.

## 142: How do you import only the clients you need in SDK v3?

Import from the specific package and client, such as @aws-sdk/client-dynamodb and @aws-sdk/lib-dynamodb, and import only the commands you use. Modular imports keep the code bundle small, which speeds up cold starts and page loads in the browser or on the server.

## 143: How do you measure latency for DynamoDB calls in production?

Use the SuccessfulRequestLatency metric in CloudWatch for each operation, and log the total time in your app around each call. Compare the app time with the table time to find delays in your own code or in the network.

## 144: What does a p99 latency spike in DynamoDB usually point to?

It often points to throttling with retries, a hot partition, a large Query page, or a cold start in the app. Check the throttle metrics, the consumed capacity and the app logs for retries. A median that looks fine can hide a bad tail.

## 145: How do you reduce retries under throttling without losing requests?

Use adaptive retry mode, cap the attempts, and put a queue in front of bursty writes. A queue smooths the traffic so the table receives a steady rate. Send failed items to a dead-letter queue rather than dropping them.

## 146: What is a good way to design an order system for fast reads and writes?

Use one table with the customer as the partition key for order lists, and an order item keyed by order ID as a sort key prefix. Write the order and its line items in one transaction, and copy a small summary to a GSI for the admin view. Cache the order status for the public page.

## 147: How do you choose between a single table and many tables for performance?

A single table cuts round trips and keeps related data together. Many tables give separate capacity, billing and access rules per table. Use one table for closely linked data with shared access patterns, and separate tables when the workloads have different traffic or scale.

## 148: What would you check if a DynamoDB bill doubled in one month?

Check the cost report by usage type, then the request counts for reads, writes, scans and transactions. Look for new GSIs, a new Scan job, increased retries, larger items and PITR or stream costs. Fix the largest line first, and confirm the fix with the same metrics.

## 149: How do you design a rate limiter on DynamoDB with good performance?

Use a counter item with a key for the user and a time window, updated with an atomic ADD and a condition on the limit. Use TTL to remove old windows. Each check is one write, which is fast, but a very high rate on one user needs sharding or an in-memory limit in front.

## 150: How would you approach DynamoDB performance work in a new service?

Start with the list of access patterns and build the keys for them, then check the partition key spread with a skewed load test. Set the capacity mode, add auto scaling or on-demand limits, and add caching for hot reads. Measure consumed capacity, throttling and latency in production, and change one thing at a time.
