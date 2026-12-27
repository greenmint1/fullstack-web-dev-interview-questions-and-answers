# MongoDB Aggregation Pipeline Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target MongoDB 8.x and the official Node.js driver (6.x). Code examples use JavaScript with the `mongodb` package and the `aggregate()` method.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the aggregation pipeline in MongoDB?](#1-what-is-the-aggregation-pipeline-in-mongodb)
- [2: How do you run an aggregation pipeline with the Node.js driver?](#2-how-do-you-run-an-aggregation-pipeline-with-the-nodejs-driver)
- [3: What does the $match stage do?](#3-what-does-the-match-stage-do)
- [4: What does the $project stage do?](#4-what-does-the-project-stage-do)
- [5: What does the $group stage do?](#5-what-does-the-group-stage-do)
- [6: What is the difference between $match and $project?](#6-what-is-the-difference-between-match-and-project)
- [7: What does the $sort stage do?](#7-what-does-the-sort-stage-do)
- [8: What does the $limit stage do?](#8-what-does-the-limit-stage-do)
- [9: What does the $skip stage do?](#9-what-does-the-skip-stage-do)
- [10: What does the $count stage do?](#10-what-does-the-count-stage-do)
- [11: What does the $unwind stage do?](#11-what-does-the-unwind-stage-do)
- [12: What does the $lookup stage do?](#12-what-does-the-lookup-stage-do)
- [13: What is the difference between $lookup and a join in SQL?](#13-what-is-the-difference-between-lookup-and-a-join-in-sql)
- [14: What does the $addFields stage do?](#14-what-does-the-addfields-stage-do)
- [15: What does the $replaceRoot stage do?](#15-what-does-the-replaceroot-stage-do)
- [16: What does the $out stage do?](#16-what-does-the-out-stage-do)
- [17: What does the $merge stage do?](#17-what-does-the-merge-stage-do)
- [18: What does the $facet stage do?](#18-what-does-the-facet-stage-do)
- [19: What is the difference between find() and aggregate()?](#19-what-is-the-difference-between-find-and-aggregate)
- [20: Does the order of stages in a pipeline matter?](#20-does-the-order-of-stages-in-a-pipeline-matter)
- [21: How do you filter a grouped result, like finding groups with a total above 100?](#21-how-do-you-filter-a-grouped-result-like-finding-groups-with-a-total-above-100)
- [22: What does the $sum accumulator do when used as a stage value?](#22-what-does-the-sum-accumulator-do-when-used-as-a-stage-value)
- [23: How do you count documents per category with an aggregation?](#23-how-do-you-count-documents-per-category-with-an-aggregation)
- [24: What is the $avg accumulator used for?](#24-what-is-the-avg-accumulator-used-for)
- [25: What do the $min and $max accumulators do?](#25-what-do-the-min-and-max-accumulators-do)
- [26: What does the $push accumulator do?](#26-what-does-the-push-accumulator-do)
- [27: What does the $first accumulator do in a $group stage?](#27-what-does-the-first-accumulator-do-in-a-group-stage)
- [28: What is the $addToSet accumulator?](#28-what-is-the-addtoset-accumulator)
- [29: How do you find the number of unique values in a field?](#29-how-do-you-find-the-number-of-unique-values-in-a-field)
- [30: What does the $sortByCount stage do?](#30-what-does-the-sortbycount-stage-do)
- [31: What does the $bucket stage do?](#31-what-does-the-bucket-stage-do)
- [32: How is $bucketAuto different from $bucket?](#32-how-is-bucketauto-different-from-bucket)
- [33: What does the $sample stage do?](#33-what-does-the-sample-stage-do)
- [34: What does the $unionWith stage do?](#34-what-does-the-unionwith-stage-do)
- [35: What is the $set stage in an aggregation?](#35-what-is-the-set-stage-in-an-aggregation)
- [36: What is the $unset stage in an aggregation?](#36-what-is-the-unset-stage-in-an-aggregation)
- [37: What is the $cond operator?](#37-what-is-the-cond-operator)
- [38: What is the $ifNull operator?](#38-what-is-the-ifnull-operator)
- [39: What is the $switch operator?](#39-what-is-the-switch-operator)
- [40: What is the $concat operator used for?](#40-what-is-the-concat-operator-used-for)
- [41: What is the $toUpper and $toLower operator?](#41-what-is-the-toupper-and-tolower-operator)
- [42: How do you work with dates in an aggregation?](#42-how-do-you-work-with-dates-in-an-aggregation)
- [43: What does the $size operator do?](#43-what-does-the-size-operator-do)
- [44: What is the $filter operator?](#44-what-is-the-filter-operator)
- [45: What is the $map operator?](#45-what-is-the-map-operator)
- [46: What is the $arrayElemAt operator?](#46-what-is-the-arrayelemat-operator)
- [47: What is the difference between $project and $addFields?](#47-what-is-the-difference-between-project-and-addfields)
- [48: How do you sort results by two fields?](#48-how-do-you-sort-results-by-two-fields)
- [49: What does the $group stage return when there are no input documents?](#49-what-does-the-group-stage-return-when-there-are-no-input-documents)
- [50: How do you check the result of an aggregation in a test or script?](#50-how-do-you-check-the-result-of-an-aggregation-in-a-test-or-script)

### Moderate Questions (51-100)

- [51: How does $lookup with a pipeline differ from the localField and foreignField form?](#51-how-does-lookup-with-a-pipeline-differ-from-the-localfield-and-foreignfield-form)
- [52: Why do you need $expr inside a $lookup pipeline?](#52-why-do-you-need-expr-inside-a-lookup-pipeline)
- [53: What is the difference between $group and $bucket?](#53-what-is-the-difference-between-group-and-bucket)
- [54: How do you calculate a running total in MongoDB?](#54-how-do-you-calculate-a-running-total-in-mongodb)
- [55: What is the $setWindowFields stage used for?](#55-what-is-the-setwindowfields-stage-used-for)
- [56: What is the difference between $group and $setWindowFields?](#56-what-is-the-difference-between-group-and-setwindowfields)
- [57: What does the $densify stage do?](#57-what-does-the-densify-stage-do)
- [58: What does the $fill stage do?](#58-what-does-the-fill-stage-do)
- [59: How do you group documents by a date period such as a week?](#59-how-do-you-group-documents-by-a-date-period-such-as-a-week)
- [60: What does the $graphLookup stage do?](#60-what-does-the-graphlookup-stage-do)
- [61: What is the $replaceWith stage used for in a real query?](#61-what-is-the-replacewith-stage-used-for-in-a-real-query)
- [62: What is the $geoNear stage?](#62-what-is-the-geonear-stage)
- [63: How do you use $unwind with $group to count values in an array?](#63-how-do-you-use-unwind-with-group-to-count-values-in-an-array)
- [64: What is the $reduce operator?](#64-what-is-the-reduce-operator)
- [65: What does the $zip operator do?](#65-what-does-the-zip-operator-do)
- [66: What is the $mergeObjects operator?](#66-what-is-the-mergeobjects-operator)
- [67: What does the $arrayToObject operator do?](#67-what-does-the-arraytoobject-operator-do)
- [68: What does the $getField operator do?](#68-what-does-the-getfield-operator-do)
- [69: What is the $let operator?](#69-what-is-the-let-operator)
- [70: How do you convert types inside an aggregation?](#70-how-do-you-convert-types-inside-an-aggregation)
- [71: What is the $dateDiff operator?](#71-what-is-the-datediff-operator)
- [72: What is the $dateAdd operator?](#72-what-is-the-dateadd-operator)
- [73: How do you find the top N items per group?](#73-how-do-you-find-the-top-n-items-per-group)
- [74: What does the $slice operator do?](#74-what-does-the-slice-operator-do)
- [75: What does the $range operator do?](#75-what-does-the-range-operator-do)
- [76: How do you use $lookup with an array field in the local collection?](#76-how-do-you-use-lookup-with-an-array-field-in-the-local-collection)
- [77: What is the $indexStats stage?](#77-what-is-the-indexstats-stage)
- [78: What is the $collStats stage?](#78-what-is-the-collstats-stage)
- [79: What does the $documents stage do?](#79-what-does-the-documents-stage-do)
- [80: How do you run an aggregation that writes to a collection with the Node.js driver?](#80-how-do-you-run-an-aggregation-that-writes-to-a-collection-with-the-nodejs-driver)
- [81: What is the allowDiskUse option?](#81-what-is-the-allowdiskuse-option)
- [82: How do you set a time limit for an aggregation?](#82-how-do-you-set-a-time-limit-for-an-aggregation)
- [83: What is the batchSize option in aggregate?](#83-what-is-the-batchsize-option-in-aggregate)
- [84: What is the hint option in an aggregation?](#84-what-is-the-hint-option-in-an-aggregation)
- [85: How do you use variables from the application in a pipeline?](#85-how-do-you-use-variables-from-the-application-in-a-pipeline)
- [86: What is the $expr operator in a $match stage?](#86-what-is-the-expr-operator-in-a-match-stage)
- [87: How does the $match stage use indexes?](#87-how-does-the-match-stage-use-indexes)
- [88: What is a covered query in an aggregation?](#88-what-is-a-covered-query-in-an-aggregation)
- [89: Why can a $sort after $group be slow?](#89-why-can-a-sort-after-group-be-slow)
- [90: How do you join more than two collections?](#90-how-do-you-join-more-than-two-collections)
- [91: What does the $toObjectId operator do?](#91-what-does-the-toobjectid-operator-do)
- [92: How do you count documents without using $count?](#92-how-do-you-count-documents-without-using-count)
- [93: What is the $searchMeta stage in Atlas?](#93-what-is-the-searchmeta-stage-in-atlas)
- [94: What is the $search stage?](#94-what-is-the-search-stage)
- [95: What is the $vectorSearch stage?](#95-what-is-the-vectorsearch-stage)
- [96: What is the $rankFusion stage?](#96-what-is-the-rankfusion-stage)
- [97: What is the $scoreFusion stage?](#97-what-is-the-scorefusion-stage)
- [98: How does $unionWith differ from $lookup?](#98-how-does-unionwith-differ-from-lookup)
- [99: How do you check whether an aggregation uses an index?](#99-how-do-you-check-whether-an-aggregation-uses-an-index)
- [100: What is a common mistake with $unwind on large arrays?](#100-what-is-a-common-mistake-with-unwind-on-large-arrays)

### Advanced Questions (101-150)

- [101: How does MongoDB optimize an aggregation pipeline?](#101-how-does-mongodb-optimize-an-aggregation-pipeline)
- [102: What is the 16 MB document limit and how does it affect aggregations?](#102-what-is-the-16-mb-document-limit-and-how-does-it-affect-aggregations)
- [103: What is the memory limit for an aggregation stage?](#103-what-is-the-memory-limit-for-an-aggregation-stage)
- [104: How do you choose between $lookup and embedding documents?](#104-how-do-you-choose-between-lookup-and-embedding-documents)
- [105: Why must the foreignField in a $lookup be indexed?](#105-why-must-the-foreignfield-in-a-lookup-be-indexed)
- [106: How does sharding affect an aggregation?](#106-how-does-sharding-affect-an-aggregation)
- [107: What is the shard key effect on $lookup and $graphLookup?](#107-what-is-the-shard-key-effect-on-lookup-and-graphlookup)
- [108: How does $merge handle concurrent writes?](#108-how-does-merge-handle-concurrent-writes)
- [109: What does the whenMatched pipeline option in $merge do?](#109-what-does-the-whenmatched-pipeline-option-in-merge-do)
- [110: How do you build a materialized view with an aggregation?](#110-how-do-you-build-a-materialized-view-with-an-aggregation)
- [111: What is an on-demand materialized view?](#111-what-is-an-on-demand-materialized-view)
- [112: How does $facet affect performance?](#112-how-does-facet-affect-performance)
- [113: What is the output limit of a $facet stage?](#113-what-is-the-output-limit-of-a-facet-stage)
- [114: How do you implement pagination for a large aggregation?](#114-how-do-you-implement-pagination-for-a-large-aggregation)
- [115: How do you handle time zones in date grouping?](#115-how-do-you-handle-time-zones-in-date-grouping)
- [116: What is a potential problem when you use $unwind and $group on the same array twice?](#116-what-is-a-potential-problem-when-you-use-unwind-and-group-on-the-same-array-twice)
- [117: How does $group handle missing fields in the _id expression?](#117-how-does-group-handle-missing-fields-in-the-_id-expression)
- [118: How do you compute a median or a percentile in an aggregation?](#118-how-do-you-compute-a-median-or-a-percentile-in-an-aggregation)
- [119: How does the Node.js driver handle the cursor of an aggregation?](#119-how-does-the-nodejs-driver-handle-the-cursor-of-an-aggregation)
- [120: What is the difference between toArray() and for await on an aggregation cursor?](#120-what-is-the-difference-between-toarray-and-for-await-on-an-aggregation-cursor)
- [121: How do you retry a failed aggregation with a transaction?](#121-how-do-you-retry-a-failed-aggregation-with-a-transaction)
- [122: How do you read from a secondary node with an aggregation?](#122-how-do-you-read-from-a-secondary-node-with-an-aggregation)
- [123: What is read concern and how does it apply to aggregations?](#123-what-is-read-concern-and-how-does-it-apply-to-aggregations)
- [124: How does a $lookup in a pipeline affect the consistency of a read?](#124-how-does-a-lookup-in-a-pipeline-affect-the-consistency-of-a-read)
- [125: How do you control the size of documents returned by an aggregation?](#125-how-do-you-control-the-size-of-documents-returned-by-an-aggregation)
- [126: What is the role of the $sort index in a $group stage?](#126-what-is-the-role-of-the-sort-index-in-a-group-stage)
- [127: How do you make a pipeline that uses user input safe?](#127-how-do-you-make-a-pipeline-that-uses-user-input-safe)
- [128: What is the risk of a $where or $function operator in an aggregation?](#128-what-is-the-risk-of-a-where-or-function-operator-in-an-aggregation)
- [129: How do you use $redact in an aggregation?](#129-how-do-you-use-redact-in-an-aggregation)
- [130: What is the $queryStats stage?](#130-what-is-the-querystats-stage)
- [131: What is the $changeStream stage?](#131-what-is-the-changestream-stage)
- [132: How do you filter change events with an aggregation pipeline?](#132-how-do-you-filter-change-events-with-an-aggregation-pipeline)
- [133: What is the difference between $group with _id null and $count for a large collection?](#133-what-is-the-difference-between-group-with-_id-null-and-count-for-a-large-collection)
- [134: How do you avoid a slow $lookup in a deep pipeline?](#134-how-do-you-avoid-a-slow-lookup-in-a-deep-pipeline)
- [135: How do you handle schema differences between documents in an aggregation?](#135-how-do-you-handle-schema-differences-between-documents-in-an-aggregation)
- [136: What does the $rank window operator do and how is it different from $denseRank?](#136-what-does-the-rank-window-operator-do-and-how-is-it-different-from-denserank)
- [137: How do you calculate a moving average in MongoDB?](#137-how-do-you-calculate-a-moving-average-in-mongodb)
- [138: What is partitionBy in $setWindowFields?](#138-what-is-partitionby-in-setwindowfields)
- [139: How do you design an aggregation for a large report that runs every night?](#139-how-do-you-design-an-aggregation-for-a-large-report-that-runs-every-night)
- [140: How do you test an aggregation pipeline?](#140-how-do-you-test-an-aggregation-pipeline)
- [141: What is the role of ObjectId in $group and $sort performance?](#141-what-is-the-role-of-objectid-in-group-and-sort-performance)
- [142: How do you use $sample safely in a production query?](#142-how-do-you-use-sample-safely-in-a-production-query)
- [143: What is the purpose of the $out stage on a sharded cluster?](#143-what-is-the-purpose-of-the-out-stage-on-a-sharded-cluster)
- [144: What does the $setUnion operator do?](#144-what-does-the-setunion-operator-do)
- [145: How do you test if a field exists in an aggregation?](#145-how-do-you-test-if-a-field-exists-in-an-aggregation)
- [146: What is a possible issue when using $unwind with $lookup in the same pipeline?](#146-what-is-a-possible-issue-when-using-unwind-with-lookup-in-the-same-pipeline)
- [147: How do you keep an aggregation readable when it has many stages?](#147-how-do-you-keep-an-aggregation-readable-when-it-has-many-stages)
- [148: When should you not use the aggregation pipeline?](#148-when-should-you-not-use-the-aggregation-pipeline)
- [149: How do you debug a slow pipeline in production?](#149-how-do-you-debug-a-slow-pipeline-in-production)
- [150: What is the main lesson for designing a good aggregation pipeline?](#150-what-is-the-main-lesson-for-designing-a-good-aggregation-pipeline)

---

# Easy Questions (1-50)

## 1: What is the aggregation pipeline in MongoDB?

The aggregation pipeline is a way to process documents in a collection with a series of stages. Each stage takes the documents from the previous stage, changes them in some way, and passes the result to the next stage. You can filter, group, reshape, sort and join data this way. You run a pipeline with the `aggregate()` method.

## 2: How do you run an aggregation pipeline with the Node.js driver?

Call `aggregate()` on a collection with an array of stages, then read the results with `toArray()` or by iterating the cursor.

```javascript
const { MongoClient } = require("mongodb");

async function main() {
  const client = new MongoClient("mongodb://127.0.0.1:27017");
  await client.connect();

  const orders = client.db("shop").collection("orders");

  const results = await orders
    .aggregate([
      { $match: { status: "paid" } },
      { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
      { $sort: { total: -1 } },
    ])
    .toArray();

  console.log(results);
  await client.close();
}

main();
```

## 3: What does the $match stage do?

The `$match` stage filters documents. Only the documents that match the query go on to the next stage. It uses the same query syntax as `find()`. You should put `$match` as early in the pipeline as you can, because it lowers the number of documents the later stages must handle.

## 4: What does the $project stage do?

The `$project` stage chooses which fields to keep, which to drop, and which new fields to add. You can rename fields and compute values. Use `1` to include a field and `0` to exclude it. You can also use `$addFields` (or its alias `$set`, from MongoDB 4.2) to add fields without removing the others, and `$unset` (from MongoDB 4.2) to remove fields.

```javascript
{ $project: { _id: 0, name: 1, totalWithTax: { $multiply: ['$total', 1.2] } } }
```

## 5: What does the $group stage do?

The `$group` stage combines documents that share the same value for the `_id` expression. You use accumulator operators such as `$sum`, `$avg`, `$min`, `$max`, `$first`, `$last` and `$push` inside `$group` to calculate a value for each group. If you set `_id` to `null`, all the documents go into one group.

## 6: What is the difference between $match and $project?

`$match` filters documents, so it decides which documents continue through the pipeline. `$project` changes the shape of each document, so it decides which fields each document keeps. `$match` does not change the fields, and `$project` does not remove documents.

## 7: What does the $sort stage do?

The `$sort` stage orders documents by one or more fields. Use `1` for ascending order and `-1` for descending order. If the sort can use an index, MongoDB uses it. Large sorts can fail in memory, so you may need `allowDiskUse: true` in the options.

## 8: What does the $limit stage do?

The `$limit` stage keeps only the first N documents it gets from the previous stage. It takes a number, for example `{ $limit: 10 }`. When you put `$sort` before `$limit`, MongoDB can keep only the top results in memory, which is faster.

## 9: What does the $skip stage do?

The `$skip` stage drops the first N documents from the stream. You often use it with `$limit` for paging, for example `{ $skip: 20 }` followed by `{ $limit: 10 }` to get page 3 when the page size is 10. For deep pages, a range filter on an indexed field is faster than a large `$skip`.

## 10: What does the $count stage do?

The `$count` stage returns one document with the number of documents that reached that stage. You give it a field name, such as `{ $count: 'total' }`. If no documents reach the stage, it returns no document at all, not a document with a count of zero.

## 11: What does the $unwind stage do?

The `$unwind` stage makes one output document for each item in an array field. If a document has an array with three items, the stage returns three documents. Each output has the same fields as the input, but the array field holds one item. Documents where the array is empty or missing are dropped unless you set `preserveNullAndEmptyArrays: true`.

```javascript
{ $unwind: { path: '$tags', preserveNullAndEmptyArrays: true } }
```

## 12: What does the $lookup stage do?

The `$lookup` stage joins documents from another collection in the same database. It adds an array field with the matching documents. The basic form uses `localField`, `foreignField` and `as`. A more flexible form uses `let` and a `pipeline`, so you can join on any condition and filter the joined documents.

```javascript
{
  $lookup: {
    from: 'customers',
    localField: 'customerId',
    foreignField: '_id',
    as: 'customer',
  },
}
```

## 13: What is the difference between $lookup and a join in SQL?

Both combine data from two sets. A SQL join works on tables that have fixed columns. `$lookup` adds an array of matching documents to each document, and the documents in the two collections can have different shapes. `$lookup` is also a left outer join in effect, since documents with no match still come out with an empty array in the `as` field.

## 14: What does the $addFields stage do?

The `$addFields` stage adds new fields to each document and keeps all the existing fields. It is the same as `$set`. It is often used to compute a new value from existing fields. If you give it a field name that already exists, the value is replaced.

## 15: What does the $replaceRoot stage do?

The `$replaceRoot` stage makes an embedded document the new top level document. You pass an expression, such as `{ $replaceRoot: { newRoot: '$profile' } }`. Every other field in the current document is removed. The newer `$replaceWith` stage does the same thing with a shorter form: `{ $replaceWith: '$profile' }`.

## 16: What does the $out stage do?

The `$out` stage writes the output of the pipeline to a collection. If the target collection exists, `$out` replaces all of its data. It must be the last stage. For newer code, `$merge` is usually better, because it can add to or update an existing collection instead of replacing it.

## 17: What does the $merge stage do?

The `$merge` stage writes the pipeline output into a collection, a view or a stream. You can control what happens when a document with the same `_id` exists by setting `whenMatched` and `whenNotMatched`. For example, you can merge the fields, replace the document, keep the old document or fail. It is the normal way to build summary collections.

## 18: What does the $facet stage do?

The `$facet` stage runs several sub-pipelines on the same input documents at the same time. Each sub-pipeline output goes into its own array field in one result document. It is common for search pages, where you need a list of results and also counts by category or price range.

## 19: What is the difference between find() and aggregate()?

`find()` runs a query and returns matching documents, with optional sort, skip and limit. `aggregate()` runs a pipeline of stages, so it can group, join, reshape and compute values. For a simple filter, `find()` is simpler. When you need grouping or joins, you use `aggregate()`.

## 20: Does the order of stages in a pipeline matter?

Yes. The order changes both the result and the speed. For example, `$match` before `$group` means you group fewer documents. `$sort` followed by `$limit` can use a smaller sort. Stages such as `$unwind` before `$match` can make the result set much larger. MongoDB's optimizer changes some orders for you, but you should still put filters early.

## 21: How do you filter a grouped result, like finding groups with a total above 100?

Add a `$match` stage after the `$group` stage. It works on the output of the group, so you use the group field names. This is the same as the SQL HAVING clause.

```javascript
[
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
  { $match: { total: { $gt: 100 } } },
];
```

## 22: What does the $sum accumulator do when used as a stage value?

Inside `$group`, `$sum` adds the numbers for each group. If you give it the number `1`, such as `{ $sum: 1 }`, it counts the documents in each group. If you give it a field path, it adds the values in that field. Non-numeric values are ignored.

## 23: How do you count documents per category with an aggregation?

Group by the category field and use `$sum: 1` as the count.

```javascript
const counts = await products
  .aggregate([
    { $group: { _id: "$category", count: { $sum: 1 } } },
    { $sort: { count: -1 } },
  ])
  .toArray();
```

## 24: What is the $avg accumulator used for?

`$avg` returns the average of numeric values in each group. Values that are not numbers are ignored. If a group has no numeric values, the result is `null`. You can also use `$avg` inside `$project` on arrays to get the average of the numbers in one document.

## 25: What do the $min and $max accumulators do?

`$min` returns the smallest value in each group and `$max` returns the largest. They work with numbers, dates and strings. Inside a `$project` stage, they work on an array of values in one document, for example `{ $max: '$scores' }`.

## 26: What does the $push accumulator do?

`$push` adds a value from each document in a group into an array. The result keeps duplicates. If you want unique values, use `$addToSet`. Be careful with `$push` on large groups, because the array can grow past the document size limit of 16 MB.

## 27: What does the $first accumulator do in a $group stage?

`$first` returns the value of an expression from the first document in each group. The result depends on the order of the documents, so you should put a `$sort` stage before the `$group` stage if the order matters.

## 28: What is the $addToSet accumulator?

`$addToSet` builds an array of unique values for each group. Each value appears only once in the result. It works like a Set, and the order of the values in the array is not guaranteed.

## 29: How do you find the number of unique values in a field?

Group by the field, then count the groups, or use `$addToSet` and `$size`. Two common ways to do it are shown below.

```javascript
// Option 1: count the groups
[
  { $group: { _id: '$country' } },
  { $count: 'uniqueCountries' },
]

// Option 2: collect the values, then count them
[
  { $group: { _id: null, countries: { $addToSet: '$country' } } },
  { $project: { _id: 0, uniqueCountries: { $size: '$countries' } } },
]
```

## 30: What does the $sortByCount stage do?

The `$sortByCount` stage groups documents by an expression and counts each group, then sorts the result by count in descending order. It is a short way to write a `$group` with `$sum: 1` followed by a `$sort`.

```javascript
{
  $sortByCount: "$status";
}
```

## 31: What does the $bucket stage do?

The `$bucket` stage groups documents into ranges that you set yourself. You give it a `groupBy` expression, an array of boundaries, and an optional `default` value for documents that fall outside the ranges. For example, you can group people into age ranges of 0 to 18, 18 to 35, and so on.

## 32: How is $bucketAuto different from $bucket?

`$bucketAuto` picks the boundaries for you, so each bucket has about the same number of documents. You only set the number of buckets. `$bucket` uses the boundaries you give it.

## 33: What does the $sample stage do?

The `$sample` stage returns a random set of documents from the input. You give it a size, for example `{ $sample: { size: 5 } }`. It is useful for testing and for showing random items in a demo. It should be the first stage when possible, since MongoDB can then use a faster method.

## 34: What does the $unionWith stage do?

The `$unionWith` stage adds the documents from another collection, or from a pipeline on another collection, to the current stream. It is like a SQL UNION ALL. Duplicate documents are kept.

```javascript
{
  $unionWith: {
    coll: "archivedOrders";
  }
}
```

## 35: What is the $set stage in an aggregation?

`$set` is an alias of `$addFields`. It adds or changes fields in each document and keeps the others. The name is shorter and matches the `$set` update operator used in other places in MongoDB.

## 36: What is the $unset stage in an aggregation?

`$unset` removes one or more fields from each document. You can give one field name or an array of field names. It is the same as using `$project` with `0` for each field you want to remove, but it reads more clearly.

```javascript
{
  $unset: ["password", "internalNotes"];
}
```

## 37: What is the $cond operator?

`$cond` is a conditional operator, similar to a ternary expression. You give it an `if`, a `then` and an `else`. The short form takes an array of three values. The long form uses named fields, which is easier to read.

```javascript
{
  $project: {
    name: 1,
    tier: {
      $cond: { if: { $gte: ['$points', 100] }, then: 'gold', else: 'silver' },
    },
  },
}
```

## 38: What is the $ifNull operator?

`$ifNull` returns a value when an expression is `null` or missing. For example, `{ $ifNull: ['$nickname', 'Guest'] }` returns `Guest` when the field `nickname` is missing or null. You can use it to set defaults in `$project` or `$group` stages.

## 39: What is the $switch operator?

`$switch` runs a list of cases and returns the value of the first case that is true. It has a `default` value for when no case matches. It is useful for mapping codes to labels, such as turning a status code into a text status.

## 40: What is the $concat operator used for?

`$concat` joins strings into one string. It returns `null` if any of the values is `null` or missing. For example, `{ $concat: ['$firstName', ' ', '$lastName'] }` builds a full name. Use `$concat` only for strings. If a value can be missing, wrap it in `$ifNull`.

## 41: What is the $toUpper and $toLower operator?

`$toUpper` converts a string to uppercase and `$toLower` converts it to lowercase. They are useful when you want to group or compare values without case differences. For example, you can group emails by their lowercase value.

## 42: How do you work with dates in an aggregation?

You can use date operators such as `$year`, `$month`, `$dayOfMonth`, and `$dateToString`. A common pattern is to group by month with `$dateToString`, using a format such as `%Y-%m`.

```javascript
[
  {
    $group: {
      _id: { $dateToString: { format: "%Y-%m", date: "$createdAt" } },
      orders: { $sum: 1 },
    },
  },
  { $sort: { _id: 1 } },
];
```

## 43: What does the $size operator do?

`$size` returns the number of items in an array. It only works with arrays. If you pass a value that is not an array, the aggregation fails with an error. You can check the type with `$isArray` first.

## 44: What is the $filter operator?

`$filter` returns only the array items that match a condition. It takes an `input` array, an `as` variable name and a `cond` expression. It works inside `$project` or `$addFields` and does not remove documents.

```javascript
{
  $project: {
    activeItems: {
      $filter: { input: '$items', as: 'item', cond: { $eq: ['$$item.active', true] } },
    },
  },
}
```

## 45: What is the $map operator?

`$map` changes each item in an array and returns a new array with the same length. It takes an `input`, an `as` name and an `in` expression. For example, you can multiply every price in an array by 1.2.

## 46: What is the $arrayElemAt operator?

`$arrayElemAt` returns the item at a given index in an array. Use `0` for the first item and `-1` for the last item. It returns missing if the index is outside the array. It is often used with `$lookup` when you know there is only one matching document.

## 47: What is the difference between $project and $addFields?

`$project` decides which fields to keep. If you do not list a field, it is removed, unless it is `_id`. `$addFields` keeps all the existing fields and only adds or changes the fields you list. Use `$addFields` when you only want to add a value.

## 48: How do you sort results by two fields?

Give `$sort` an object with two keys in the order you want. Each key has its own direction. The first key is used first, and the second key breaks ties.

```javascript
{ $sort: { city: 1, age: -1 } }
```

## 49: What does the $group stage return when there are no input documents?

If the pipeline has no documents at the `$group` stage, the result is an empty array. An aggregation with `_id: null` also returns nothing when no documents reach the group stage. A `$count` stage returns no document at all in this case, so code that reads `result[0].total` must check for `undefined`.

## 50: How do you check the result of an aggregation in a test or script?

Run the pipeline with `toArray()` and compare the output with the expected array. In tests, use a small set of seed documents. You can also run `explain('executionStats')` to see how many documents each stage reads.

```javascript
const plan = await orders
  .aggregate([{ $match: { status: "paid" } }])
  .explain("executionStats");
console.log(plan);
```

# Moderate Questions (51-100)

## 51: How does $lookup with a pipeline differ from the localField and foreignField form?

The simple form only matches on equal values of two fields. The `pipeline` form runs a full pipeline on the joined collection, so you can use any condition, sort the joined documents, limit them, or project fields. You pass values from the outer document with `let`, and read them in the inner pipeline with `$$` variables.

```javascript
{
  $lookup: {
    from: 'orders',
    let: { customerId: '$_id' },
    pipeline: [
      { $match: { $expr: { $eq: ['$customerId', '$$customerId'] } } },
      { $sort: { createdAt: -1 } },
      { $limit: 3 },
      { $project: { _id: 0, amount: 1, createdAt: 1 } },
    ],
    as: 'recentOrders',
  },
}
```

## 52: Why do you need $expr inside a $lookup pipeline?

Inside the `pipeline`, a plain `$match` compares fields of the joined collection with fixed values. To compare a field of the joined document with a variable from `let`, you must wrap the comparison in `$expr`. Without `$expr`, the variable is not evaluated.

## 53: What is the difference between $group and $bucket?

Both group documents, but `$group` makes one group for each distinct value of the `_id` expression. `$bucket` makes groups from ranges that you set. Use `$group` for exact values, such as a country code. Use `$bucket` for numeric or date ranges, such as order amounts from 0 to 50, 50 to 100 and so on.

## 54: How do you calculate a running total in MongoDB?

Use the `$setWindowFields` stage with `$sum` and a `window` option. Use `documents: ['unbounded', 'current']` to sum from the first row to the current row. This stage was added in MongoDB 5.0.

```javascript
[
  { $sort: { date: 1 } },
  {
    $setWindowFields: {
      sortBy: { date: 1 },
      output: {
        runningTotal: {
          $sum: "$amount",
          window: { documents: ["unbounded", "current"] },
        },
      },
    },
  },
];
```

## 55: What is the $setWindowFields stage used for?

`$setWindowFields` runs a calculation over a window of documents without collapsing them into groups. Each document keeps its own fields and gets a new field with the result. Window functions include running totals, moving averages, ranks such as `$rank` and `$denseRank`, and values from other rows such as `$shift`. It is like a SQL window function with an OVER clause.

## 56: What is the difference between $group and $setWindowFields?

`$group` returns one document for each group, so it reduces the number of documents. `$setWindowFields` keeps every input document and adds a computed field to each one. Use `$group` for totals per group, and `$setWindowFields` when each row needs its own value based on nearby rows.

## 57: What does the $densify stage do?

`$densify` adds missing documents so a field has values at regular steps. For example, if you have sales for days 1, 2 and 5, it can add documents for days 3 and 4 with a value you choose. It is useful for time series charts where gaps matter. The `$fill` stage can then set values for the new fields.

## 58: What does the $fill stage do?

`$fill` sets values for null or missing fields in the documents. You can use a fixed value, or use `linear` interpolation or `locf` (last observation carried forward) for time series data. It is often used after `$densify` or `$setWindowFields`.

## 59: How do you group documents by a date period such as a week?

Use the `$dateTrunc` operator to round each date down to a unit, such as `week`, `month` or `day`. Then group by the result. This gives a clean value for each period, which is better than building strings with `$dateToString` when you need to sort by date later.

```javascript
[
  {
    $group: {
      _id: { $dateTrunc: { date: "$createdAt", unit: "week" } },
      revenue: { $sum: "$amount" },
    },
  },
  { $sort: { _id: 1 } },
];
```

## 60: What does the $graphLookup stage do?

`$graphLookup` follows links between documents in one collection, or between collections, and returns all the connected documents. It is used for tree and graph data, such as a list of employees and their managers, or a category tree. You set the `startWith`, `connectFromField`, `connectToField` and `as` options. You can also set `maxDepth` to stop after a number of levels.

## 61: What is the $replaceWith stage used for in a real query?

It is often used after `$lookup` or `$facet` to move the joined or nested data to the top level. For example, if a `$lookup` returns one matching document in an array, you can use `$arrayElemAt` and then `$replaceWith` to return that document as the result.

## 62: What is the $geoNear stage?

`$geoNear` returns documents sorted by distance from a point. It must be the first stage in the pipeline. It needs a geospatial index, such as a `2dsphere` index on a GeoJSON field. The result adds a distance field, which you name with the `distanceField` option. You can also use `query`, `maxDistance` and `spherical` options.

```javascript
[
  {
    $geoNear: {
      near: { type: "Point", coordinates: [13.4, 52.5] },
      distanceField: "distanceMeters",
      maxDistance: 2000,
      spherical: true,
      query: { type: "cafe" },
    },
  },
];
```

## 63: How do you use $unwind with $group to count values in an array?

Use `$unwind` to create one document for each array item, then group by the item value and count. Without `$unwind`, you would group by the whole array, which is not what you usually want.

```javascript
[
  { $unwind: "$tags" },
  { $group: { _id: "$tags", count: { $sum: 1 } } },
  { $sort: { count: -1 } },
];
```

## 64: What is the $reduce operator?

`$reduce` combines the items of an array into one value. It takes an `input` array, an `initialValue` and an `in` expression. In the `in` expression, `$$value` is the running result and `$$this` is the current item. It is useful for building a sum or a string from array items inside one document.

## 65: What does the $zip operator do?

`$zip` combines arrays item by item, so the first item of each array goes together, then the second, and so on. The result is an array of arrays. It is useful when you have parallel arrays, such as dates and values, and want to pair them.

## 66: What is the $mergeObjects operator?

`$mergeObjects` combines several documents into one. When two documents have the same field, the value from the later document wins. It is often used inside `$group` to merge the fields of each document in a group, or to combine a base object with overrides.

## 67: What does the $arrayToObject operator do?

`$arrayToObject` turns an array of key and value pairs into a document. The pairs can be written as `{ k: 'name', v: 'Ann' }` or as two item arrays. The reverse operator is `$objectToArray`, which turns a document into an array of `k` and `v` pairs.

## 68: What does the $getField operator do?

`$getField` reads a field whose name is not a simple word. Field names with dots, dollar signs or spaces cannot be read with dot notation in an expression. `$getField` takes a field name and returns its value. Use `$setField` to set a field with such a name.

## 69: What is the $let operator?

`$let` defines variables that you use in a single expression. You list the variables in `vars` and write the expression in `in`. It helps to avoid calculating the same value twice, and it makes long expressions easier to read.

## 70: How do you convert types inside an aggregation?

Use `$toInt`, `$toDouble`, `$toDecimal`, `$toString`, `$toDate`, `$toObjectId` or the general `$convert` operator. With `$convert` you can set `onError` and `onNull` values, so a bad value does not stop the whole pipeline. This is useful when data comes from older imports with mixed types.

```javascript
{
  $project: {
    price: {
      $convert: { input: '$priceText', to: 'decimal', onError: null, onNull: null },
    },
  },
}
```

## 71: What is the $dateDiff operator?

`$dateDiff` returns the number of units between two dates, such as days or hours. You give it a `startDate`, an `endDate` and a `unit`. You can also set `timezone` and `startOfWeek`. It was added in MongoDB 5.0.

## 72: What is the $dateAdd operator?

`$dateAdd` adds an amount of time to a date. You set the `startDate`, the `unit` and the `amount`. It was added in MongoDB 5.0, and it is the way to do date arithmetic in an aggregation without writing custom code.

## 73: How do you find the top N items per group?

In MongoDB 5.2 and later, use the `$topN` or `$firstN` accumulators inside `$group`. They keep the top items by a sort order. Before that version, you had to sort, group with `$push`, and then slice the array with `$slice`.

```javascript
[
  { $sort: { score: -1 } },
  {
    $group: {
      _id: "$teamId",
      topPlayers: { $topN: { n: 3, sortBy: { score: -1 }, output: "$name" } },
    },
  },
];
```

## 74: What does the $slice operator do?

`$slice` returns part of an array. Give a number to get the first N items, or a negative number to get the last items. You can also give two numbers, a position and a count, to get a range. It is used to limit array size in results.

## 75: What does the $range operator do?

`$range` creates an array of numbers from a start value up to, but not including, an end value. You can set a step. It is useful to generate numbers or time slots inside a pipeline, for example with `$densify` alternatives or when joining with a range of dates.

## 76: How do you use $lookup with an array field in the local collection?

If the `localField` is an array, `$lookup` matches each item in the array against the `foreignField`. The output contains all the documents that match any item. This is a common way to get all the users for a list of user ids stored in one document.

## 77: What is the $indexStats stage?

`$indexStats` returns usage information for each index on a collection. It shows how many times each index was used and since when. It must be the first stage of the pipeline. Use it to find unused indexes you can remove.

## 78: What is the $collStats stage?

`$collStats` returns statistics about a collection, such as its storage size, document count and index sizes. It must be the first stage. Use `latencyStats` or `storageStats` in the stage to choose which values you want.

## 79: What does the $documents stage do?

The `$documents` stage starts a pipeline from documents you give it inline, instead of reading a collection. It must be the first stage. You can use it to test a pipeline or to build example data inside a query. It was added in MongoDB 5.1.

```javascript
const result = await client
  .db("test")
  .collection("ignored")
  .aggregate([
    { $documents: [{ a: 1 }, { a: 2 }] },
    { $project: { doubled: { $multiply: ["$a", 2] } } },
  ])
  .toArray();
```

## 80: How do you run an aggregation that writes to a collection with the Node.js driver?

Add a `$merge` or `$out` stage as the last stage, then call `toArray()`. The stage writes the documents, and the cursor returns no documents.

```javascript
await orders
  .aggregate([
    { $match: { status: "paid" } },
    { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
    {
      $merge: {
        into: "customerTotals",
        on: "_id",
        whenMatched: "replace",
        whenNotMatched: "insert",
      },
    },
  ])
  .toArray();
```

## 81: What is the allowDiskUse option?

`allowDiskUse` lets some stages, such as `$group` and `$sort`, write temporary files to disk when they use more memory than the limit of 100 MB per stage. Without it, large stages fail with an error. Set it in the options: `collection.aggregate(pipeline, { allowDiskUse: true })`. Disk use is slower, so you should first try to reduce the data with `$match` and `$project`.

## 82: How do you set a time limit for an aggregation?

Use the `maxTimeMS` option. The server stops the operation after the time you set in milliseconds and returns an error. In the Node.js driver, pass it in the options object: `aggregate(pipeline, { maxTimeMS: 5000 })`.

## 83: What is the batchSize option in aggregate?

`batchSize` sets how many documents the server sends in each batch of the cursor. It does not limit the total result. A smaller batch size can lower memory use on the client, and a larger one can reduce round trips. You can set it with `aggregate(pipeline, { cursor: { batchSize: 500 } })`.

## 84: What is the hint option in an aggregation?

`hint` tells the query planner which index to use for the first `$match` or `$sort`. You can pass an index name or an index key pattern. Use it only when you know the planner chooses a poor index, since a wrong hint can make the query slower.

## 85: How do you use variables from the application in a pipeline?

Use the `let` option in the aggregate options. The values are available in the pipeline as `$$name` variables, but only inside some stages, such as `$lookup` and `$merge`, and inside `$expr`. Do not put user input directly in the stage text, because it can change the pipeline.

```javascript
collection.aggregate(
  [{ $match: { $expr: { $gte: ["$total", "$$minTotal"] } } }],
  { let: { minTotal: 100 } },
);
```

## 86: What is the $expr operator in a $match stage?

`$expr` lets you use aggregation expressions inside a query. This allows a comparison between two fields in the same document, such as `{ $expr: { $gt: ['$actual', '$planned'] } }`. Without `$expr`, a `$match` query can only compare a field with a fixed value.

## 87: How does the $match stage use indexes?

A `$match` at the start of the pipeline can use indexes, like a `find()` query. A `$match` after stages that change the documents, such as `$project` or `$group`, usually cannot use indexes. Keep the filter at the start, and use `explain()` to check.

## 88: What is a covered query in an aggregation?

A covered query is one where the index contains all the fields that the query needs, so MongoDB does not read the documents. In an aggregation, this happens when the first stage is a `$match` and a `$project` uses only indexed fields. The `explain()` output shows `totalDocsExamined: 0` for a covered query.

## 89: Why can a $sort after $group be slow?

After `$group`, the documents have new fields and there is no index that matches the sort. MongoDB must sort in memory, which may need `allowDiskUse`. If the groups are many, a large sort can be slow. Using `$limit` directly after the sort helps, because MongoDB can keep only the top results.

## 90: How do you join more than two collections?

Use several `$lookup` stages one after another. Each `$lookup` adds a new array field to the document. Use `$unwind` or `$arrayElemAt` after each one when you need a single object instead of an array. Keep the chain short, since each join adds work.

## 91: What does the $toObjectId operator do?

`$toObjectId` converts a string to an ObjectId. It is useful when ids were stored as strings, for example after an import, and you want to join them with `_id` values in another collection. If the string is not a valid ObjectId, the operator returns an error, so you can use `$convert` with `onError` instead.

## 92: How do you count documents without using $count?

You can group all the documents with `_id: null` and use `$sum: 1`. The result is the same as `$count`, but it returns zero for an empty input in the `$group` form. `$count` returns no document for empty input.

## 93: What is the $searchMeta stage in Atlas?

`$searchMeta` is part of Atlas Search. It returns metadata about a search, such as the total count of matches, instead of the documents themselves. It can only be used on Atlas clusters. For normal MongoDB deployments, you use the standard `$match` and `$group` stages.

## 94: What is the $search stage?

`$search` is an Atlas Search stage. It runs full text search on fields that have an Atlas Search index, and it adds a relevance score. It must be the first stage of the pipeline. It can only be used on MongoDB Atlas, not on a self-managed server.

## 95: What is the $vectorSearch stage?

`$vectorSearch` runs a nearest neighbor search on vector fields, which is used for semantic search and retrieval for AI apps. You give it an index name, a path to the vector field, a query vector and a `limit`. It must be the first stage in the pipeline. It is available on Atlas, and on some self-managed Enterprise deployments.

```javascript
const docs = await articles
  .aggregate([
    {
      $vectorSearch: {
        index: "article_vectors",
        path: "embedding",
        queryVector: queryEmbedding,
        numCandidates: 200,
        limit: 10,
      },
    },
    { $project: { _id: 0, title: 1, score: { $meta: "vectorSearchScore" } } },
  ])
  .toArray();
```

## 96: What is the $rankFusion stage?

`$rankFusion` combines the results of several search pipelines, such as a full text search and a vector search, into one ranked list. It uses reciprocal rank fusion, so you do not have to mix raw scores from different methods. It is used for hybrid search. It was added in MongoDB 8.0.

## 97: What is the $scoreFusion stage?

`$scoreFusion` is the second hybrid search stage, like `$rankFusion`. It combines the scores of several search pipelines instead of their ranks. You can set a weight for each input. It was added as a preview feature in MongoDB 8.2, so check the current release notes before you use it in production.

## 98: How does $unionWith differ from $lookup?

`$unionWith` stacks the documents of two collections, so the output has more documents. `$lookup` adds matching documents from another collection as an array to each document, so the number of documents stays the same. Use `$unionWith` to combine lists, and `$lookup` to join related data.

## 99: How do you check whether an aggregation uses an index?

Run `explain('queryPlanner')` or `explain('executionStats')` on the aggregate cursor. Look for `IXSCAN` in the winning plan and check `totalDocsExamined` and `nReturned`. If you see `COLLSCAN` on a large collection, add an index that matches the first `$match` or `$sort`.

## 100: What is a common mistake with $unwind on large arrays?

`$unwind` multiplies the documents. A document with 1,000 array items becomes 1,000 documents, and later stages run on all of them. The common fix is to filter the array with `$filter` first, or to filter the documents with `$match` before `$unwind`. Also check that the grouping stage is necessary after the unwind.

# Advanced Questions (101-150)

## 101: How does MongoDB optimize an aggregation pipeline?

The query planner moves some stages to make the pipeline faster. For example, a `$match` after a `$sort` can move before the sort, and a `$project` can be trimmed to only the fields needed later. A `$sort` followed by `$limit` is combined into a top-k sort. The optimizer does not change the result, but it can only use an index for stages at the start of the pipeline, so you should check the plan with `explain()`.

## 102: What is the 16 MB document limit and how does it affect aggregations?

Each document in a collection can be at most 16 MB. The result of each document in an aggregation output must also fit this limit. A `$group` with `$push` can create a document that is too large, so the pipeline fails. Limit the array size with `$slice` or use `$topN`, or write the items to separate documents with `$unwind` instead.

## 103: What is the memory limit for an aggregation stage?

By default each blocking stage, such as `$group` or `$sort`, can use up to 100 MB of RAM. Stages that stream documents, such as `$match` and `$project`, do not have this limit. If you set `allowDiskUse: true`, the stage writes temporary files instead of failing. The disk use adds I/O cost, so you should treat it as a fallback and not a design goal.

## 104: How do you choose between $lookup and embedding documents?

Embed data when you always read it together and the embedded part stays small and bounded. Use `$lookup` when the related data is large, shared by many documents or changes often. An embedded array that grows without limit can hit the 16 MB limit. A `$lookup` costs more per query, so keep joins to the data you need and index the `foreignField`.

## 105: Why must the foreignField in a $lookup be indexed?

Without an index on the `foreignField`, MongoDB scans the whole foreign collection for each input document. This gives a quadratic cost for large data sets. Add an index on the field, or on the fields in the `$match` inside the `pipeline` form, so each lookup is a quick index lookup.

## 106: How does sharding affect an aggregation?

On a sharded cluster, the `mongos` router sends the early stages, such as `$match`, `$project` and a partial `$group`, to each shard. Then the router or one shard runs the remaining stages on the merged results. If the shard key is part of the `$match`, the query goes to only one or a few shards. A `$group` by a field that is not the shard key forces more data to move through the router.

## 107: What is the shard key effect on $lookup and $graphLookup?

In older versions, a `$lookup` to a sharded collection had restrictions, and the foreign collection had to be unsharded in some cases. Newer versions allow more cases, but the join still costs more when the foreign collection is sharded and the join field is not the shard key. Check the server version documentation before you design a join on a sharded cluster.

## 108: How does $merge handle concurrent writes?

`$merge` writes documents in batches and matches them by the `on` fields, which must have a unique index. If two pipelines write the same keys at the same time, the results can overwrite each other in an unexpected order. Use a `whenMatched` value that fits your data, such as `keepExisting`, `merge` or a `pipeline`, and make the aggregation idempotent so a retry gives the same result.

## 109: What does the whenMatched pipeline option in $merge do?

With `whenMatched: [ ... ]` you give a pipeline that runs on the existing document and the new document. The pipeline can compute new values using `$$new` and the existing fields. It lets you add counters or keep the greater value without a separate update step.

```javascript
{
  $merge: {
    into: 'productStats',
    on: '_id',
    whenMatched: [{ $set: { views: { $add: ['$views', '$$new.views'] } } }],
    whenNotMatched: 'insert',
  },
}
```

## 110: How do you build a materialized view with an aggregation?

Run an aggregation with `$merge` as the last stage, on a schedule or after a change. The target collection holds the precomputed results, so reads are fast. Add an `updatedAt` field so you can see when each value was last computed, and use a unique index on the `on` fields. For real time data, you need to think about how often to refresh.

## 111: What is an on-demand materialized view?

An on-demand materialized view is a collection that holds the result of an aggregation. You refresh it by running the pipeline again with a `$merge` stage, instead of keeping it up to date on every write. Choose a refresh schedule that matches how fresh the data must be.

## 112: How does $facet affect performance?

Each sub-pipeline in `$facet` gets the same input documents, so the input is read once, but each branch does its own work. `$facet` cannot use indexes in its sub-pipelines, and the documents must fit the memory limit for the stage. Keep each branch small, and use `$match` before `$facet` so the input is as small as possible.

## 113: What is the output limit of a $facet stage?

The output of a `$facet` stage is one document, so all the results must fit in one document of up to 16 MB. Each sub-pipeline output is an array field in that document. For large result sets, use separate queries instead, or limit each branch with `$limit`.

## 114: How do you implement pagination for a large aggregation?

Use keyset pagination instead of `$skip` when you can. Sort by a unique field such as `_id` or a pair of fields, then filter with the last value seen, for example `{ $match: { _id: { $gt: lastId } } }`, followed by `$limit`. Skip has to read and throw away all the skipped documents, so it gets slower on deep pages.

## 115: How do you handle time zones in date grouping?

Pass a `timezone` option to date operators such as `$dateTrunc`, `$dateToString` and `$dateDiff`. Without it, MongoDB uses UTC. Use a named time zone such as `America/New_York` to match the local business day. Be careful with daylight saving changes when you group by day or week.

## 116: What is a potential problem when you use $unwind and $group on the same array twice?

If one document has two arrays and you unwind both, the result is the product of the two array sizes for each document. A document with 10 tags and 10 categories becomes 100 documents. This can make the counts wrong for the second group. The fix is to group the first array before unwinding the second, or use `$setUnion` and `$filter` on the arrays.

## 117: How does $group handle missing fields in the _id expression?

If the `_id` expression refers to a missing field, MongoDB groups all those documents under the `_id` value `null`. This is a common surprise when data is not complete. Use `$ifNull` to set a clear value, such as `'unknown'`, so these documents are visible in the results.

## 118: How do you compute a median or a percentile in an aggregation?

MongoDB 7.0 added the `$median` and `$percentile` accumulators, which you can use in `$group` and `$setWindowFields`. In older versions you had to sort the values and pick the middle one with `$arrayElemAt`. Check the server version before you use the newer operators in a shared codebase.

## 119: How does the Node.js driver handle the cursor of an aggregation?

`aggregate()` returns an `AggregationCursor`. The cursor fetches the results in batches from the server. You can use `for await...of` to read documents one at a time, which keeps the memory use low, or `toArray()` to load all of them. Always close the cursor or read it to the end, so the server frees the resources.

```javascript
const cursor = orders.aggregate([{ $match: { status: "paid" } }]);

for await (const doc of cursor) {
  await processOrder(doc);
}
```

## 120: What is the difference between toArray() and for await on an aggregation cursor?

`toArray()` loads all the results into memory before it returns. `for await` reads one batch at a time, so the memory use depends on the batch size, not the total result. For big results, use `for await`. For small results where you need the array, `toArray()` is simpler.

## 121: How do you retry a failed aggregation with a transaction?

Aggregations can run inside a transaction. Pass the `session` in the options, and use `withTransaction()` from the driver so transient errors are retried. The `$out` and `$merge` stages are not allowed inside a transaction, so use them outside it. Keep transactions short.

```javascript
const session = client.startSession();
try {
  await session.withTransaction(async () => {
    await orders
      .aggregate([{ $match: { status: "new" } }], { session })
      .toArray();
  });
} finally {
  await session.endSession();
}
```

## 122: How do you read from a secondary node with an aggregation?

Set the `readPreference` option to `secondaryPreferred` or `secondary`. Analytical queries can run on secondaries, which lowers the load on the primary. The data on a secondary can be a little behind the primary, so the results may not show the latest writes. Do not use secondaries for reads that must see the latest data.

## 123: What is read concern and how does it apply to aggregations?

Read concern sets how up to date and durable the data must be before a read returns. `local` is the default and returns the data on the node, `majority` returns data that is acknowledged by a majority, and `snapshot` gives a consistent view inside transactions. Use `majority` for reports that must not show data that might roll back.

## 124: How does a $lookup in a pipeline affect the consistency of a read?

A `$lookup` runs on the same node and reads the foreign collection at the time it runs. It does not lock the two collections together, so a write that happens between the reads can change the result. For a consistent result, use a transaction or a snapshot read concern.

## 125: How do you control the size of documents returned by an aggregation?

Use `$project` at the end of the pipeline to keep only the fields the caller needs. Fewer fields means less data on the wire and lower memory use on the client. If the caller only needs a count or a few values, return those instead of the full documents.

## 126: What is the role of the $sort index in a $group stage?

If the input to `$group` is already sorted on the `_id` field, the server can use a streaming group that needs little memory. This works when a `$sort` on the group key comes right before the `$group`, and the index supports that sort. Without this, the group uses a hash table in memory, which needs more RAM.

## 127: How do you make a pipeline that uses user input safe?

Do not build the pipeline by joining strings or by putting raw user input into field names or operators. Build stage objects in code, and put user values only in the values of `$match` or in `let` variables. Validate the field names against an allowed list, and reject keys that start with `$` from user input.

## 128: What is the risk of a $where or $function operator in an aggregation?

`$function` runs JavaScript on the server for each document. It is slow, it blocks the server for that time, and it can be a security risk if the code takes user input. Use the built-in operators first. Treat it as a last resort.

## 129: How do you use $redact in an aggregation?

`$redact` goes through a document and keeps or removes fields at each level, based on a condition that uses `$$DESCEND`, `$$PRUNE` and `$$KEEP`. It is useful for field-level access rules. It can be slow on deep documents, so many teams use `$project` with conditions instead.

## 130: What is the $queryStats stage?

`$queryStats` returns statistics about the queries that run on the server, such as how often they ran and how long they took. It is an admin stage that needs special privileges. It is useful when you tune queries, but it should be run only by users who are allowed to see query details.

## 131: What is the $changeStream stage?

`$changeStream` is the first stage of a change stream pipeline. It opens a stream of change events for a collection, a database or a deployment. You can add `$match` stages after it to filter events, such as only inserts. In the Node.js driver, `collection.watch()` is the usual method, and it uses this stage internally.

## 132: How do you filter change events with an aggregation pipeline?

Pass a pipeline to `watch()` with a `$match` on the event fields. Only the events that match the pipeline are sent. For example, you can watch only update events on one field, which reduces the data sent to your app.

```javascript
const stream = orders.watch([
  {
    $match: {
      operationType: "update",
      "updateDescription.updatedFields.status": { $exists: true },
    },
  },
]);

stream.on("change", (event) => console.log(event.fullDocument));
```

## 133: What is the difference between $group with _id null and $count for a large collection?

Both need to read all the matching documents. `$count` is a simple stage, and it can use a count from an index in some cases when the query has no other stages. `$group` with `_id: null` does more work in general, so `$count` is usually the better choice for a plain total.

## 134: How do you avoid a slow $lookup in a deep pipeline?

Filter the local documents first with `$match`, and use `$limit` before the `$lookup` when you only need some results. Use the `pipeline` form with a `$match` that uses an indexed field, and project only the fields you need in the inner pipeline. Measure with `explain()` after each change.

## 135: How do you handle schema differences between documents in an aggregation?

Some documents can have a field with a different type, or the field can be missing. Use `$type` or `$isNumber` checks, `$convert` with `onError`, and `$ifNull` for defaults. Group the unknown values together so you can find the bad data, and do not let one bad value stop the whole pipeline.

## 136: What does the $rank window operator do and how is it different from $denseRank?

`$rank` gives the same rank to tied values and skips the next ranks, so the ranks can be 1, 1, 3. `$denseRank` gives tied values the same rank without skipping, so the ranks are 1, 1, 2. Both are used in `$setWindowFields` with a `sortBy` option.

## 137: How do you calculate a moving average in MongoDB?

Use `$setWindowFields` with `$avg` and a `window` that uses a number of documents or a range of values. For example, `documents: [-2, 0]` averages the current row and the two before it. Set `sortBy` so the window follows the time order.

```javascript
[
  {
    $setWindowFields: {
      partitionBy: "$sensorId",
      sortBy: { ts: 1 },
      output: {
        movingAvg: {
          $avg: "$value",
          window: { documents: [-2, 0] },
        },
      },
    },
  },
];
```

## 138: What is partitionBy in $setWindowFields?

`partitionBy` splits the documents into separate groups, and each group gets its own window calculation. It is like PARTITION BY in SQL window functions. Without it, all the documents are one partition.

## 139: How do you design an aggregation for a large report that runs every night?

Run it on a secondary or an analytics node, use `$match` with a date range and an index, and write the output with `$merge` to a summary collection. Use `allowDiskUse: true` for large sorts, and set `maxTimeMS` so the job stops if it hangs. Add a log of the run time and the number of documents, and make the job safe to rerun.

## 140: How do you test an aggregation pipeline?

Write the pipeline as a function that takes the collection and the parameters, so you can call it from a test. Use an in-memory server such as `mongodb-memory-server` for tests, seed a small set of documents, and check the output array. You can also test a pipeline without a collection with `$documents` in MongoDB 5.1 and later.

## 141: What is the role of ObjectId in $group and $sort performance?

An ObjectId starts with a timestamp, so sorting by `_id` is close to sorting by creation time. This is useful for paging and for grouping by time range. However, you should not depend on the order of `_id` for business rules, because the value is generated by the driver or the server.

## 142: How do you use $sample safely in a production query?

`$sample` can return different documents on each call, so it is not a good fit when you need the same results twice. If you use it for a random page, store the seed or the ids you picked. On a large collection, `$sample` can still do a full scan in some cases, so check the plan.

## 143: What is the purpose of the $out stage on a sharded cluster?

`$out` writes the output to a collection in the same database. Check the docs for the rules on sharded targets before you use it. Prefer `$merge` in new code, because it adds to or updates an existing collection instead of replacing it.

## 144: What does the $setUnion operator do?

`$setUnion` returns the unique items that appear in any of the arrays you give it. The order of the items is not guaranteed. It is useful to combine tags or permissions from different fields in one document.

## 145: How do you test if a field exists in an aggregation?

Use `$type` or `$ifNull` to check values, or use `$match` with `$exists` in a standard query. Inside an expression, a missing field returns `missing`, which you can compare with `$ifNull`. Be careful, since a field set to `null` and a missing field behave differently in some stages.

## 146: What is a possible issue when using $unwind with $lookup in the same pipeline?

After `$lookup`, the joined array can be empty. A `$unwind` without `preserveNullAndEmptyArrays` removes the document, so the main record disappears from the results. Set `preserveNullAndEmptyArrays: true` when you still need the main document, or join with `$lookup` and read the first item with `$arrayElemAt`.

## 147: How do you keep an aggregation readable when it has many stages?

Split the pipeline into named arrays in your code, each with one purpose, such as filter, join, compute and shape. Put each array in a function or a file, then join them with the spread operator. This makes it easy to test each part and to see which stage causes a slow query.

```javascript
const filterPaid = [{ $match: { status: "paid" } }];
const joinCustomer = [
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customer",
    },
  },
];
const shape = [
  { $project: { _id: 0, amount: 1, customerName: "$customer.name" } },
];

const pipeline = [...filterPaid, ...joinCustomer, ...shape];
```

## 148: When should you not use the aggregation pipeline?

Avoid it for simple lookups by id or for a single filter with a sort and limit, since `find()` is simpler and often faster. Avoid long pipelines that join many large collections on each request. In those cases, a precomputed collection updated with `$merge`, or a change to the data model, is usually better.

## 149: How do you debug a slow pipeline in production?

Use the database profiler or the slow query log to find the pipeline. Run `explain('executionStats')` on the same pipeline in the same environment. Check the `docsExamined`, `keysExamined` and the time of each stage. Then test a change, such as a new index or a `$match` earlier in the pipeline, and compare the numbers.

## 150: What is the main lesson for designing a good aggregation pipeline?

Reduce the data as early as you can, use indexes for the first stages, join only the fields you need, and keep the results small. Test each change with `explain()` and real data sizes. A correct pipeline that is slow on production data is still a bug, so measure before and after each change.
