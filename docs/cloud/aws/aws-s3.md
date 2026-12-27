# Amazon S3 Interview Questions and Answers

_Last updated: December 8, 2026_

150 Amazon S3 interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers reflect S3 as of late 2026, including default encryption, default data integrity checksums, conditional writes, S3 Express One Zone directory buckets and S3 Vectors. Code examples use AWS SDK for JavaScript v3 (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner` and `@aws-sdk/lib-storage`). Features AWS has closed to new customers are marked as legacy.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Amazon S3?](#1-what-is-amazon-s3)
- [2: What is a bucket, and what is an object?](#2-what-is-a-bucket-and-what-is-an-object)
- [3: What is an object key? Is a prefix a folder?](#3-what-is-an-object-key-is-a-prefix-a-folder)
- [4: What are the bucket naming rules?](#4-what-are-the-bucket-naming-rules)
- [5: What is the largest object you can store in S3?](#5-what-is-the-largest-object-you-can-store-in-s3)
- [6: How is S3 different from a file system or block storage?](#6-how-is-s3-different-from-a-file-system-or-block-storage)
- [7: How do you create a bucket with the JavaScript SDK?](#7-how-do-you-create-a-bucket-with-the-javascript-sdk)
- [8: How do you upload a small file with PutObject?](#8-how-do-you-upload-a-small-file-with-putobject)
- [9: How do you download an object with GetObject?](#9-how-do-you-download-an-object-with-getobject)
- [10: What does ListObjectsV2 do, and how does pagination work?](#10-what-does-listobjectsv2-do-and-how-does-pagination-work)
- [11: What is the difference between ListObjects and ListObjectsV2?](#11-what-is-the-difference-between-listobjects-and-listobjectsv2)
- [12: How do you delete one object or many objects?](#12-how-do-you-delete-one-object-or-many-objects)
- [13: What is object metadata?](#13-what-is-object-metadata)
- [14: Why does Content-Type matter?](#14-why-does-content-type-matter)
- [15: What are S3 durability and availability?](#15-what-are-s3-durability-and-availability)
- [16: What is strong read-after-write consistency?](#16-what-is-strong-read-after-write-consistency)
- [17: What storage classes does S3 have?](#17-what-storage-classes-does-s3-have)
- [18: What is S3 Express One Zone?](#18-what-is-s3-express-one-zone)
- [19: What is a directory bucket?](#19-what-is-a-directory-bucket)
- [20: What is S3 versioning?](#20-what-is-s3-versioning)
- [21: What happens when you delete an object in a versioned bucket?](#21-what-happens-when-you-delete-an-object-in-a-versioned-bucket)
- [22: What is MFA Delete?](#22-what-is-mfa-delete)
- [23: What is a lifecycle rule?](#23-what-is-a-lifecycle-rule)
- [24: What is Block Public Access?](#24-what-is-block-public-access)
- [25: What are the four Block Public Access settings?](#25-what-are-the-four-block-public-access-settings)
- [26: What is Object Ownership, and what is the default?](#26-what-is-object-ownership-and-what-is-the-default)
- [27: What are S3 ACLs, and why are they discouraged?](#27-what-are-s3-acls-and-why-are-they-discouraged)
- [28: What is a bucket policy?](#28-what-is-a-bucket-policy)
- [29: What is the difference between an IAM policy and a bucket policy?](#29-what-is-the-difference-between-an-iam-policy-and-a-bucket-policy)
- [30: What is a presigned URL?](#30-what-is-a-presigned-url)
- [31: How do you create a presigned download URL in JavaScript?](#31-how-do-you-create-a-presigned-download-url-in-javascript)
- [32: What is server-side encryption, and what is the default?](#32-what-is-server-side-encryption-and-what-is-the-default)
- [33: What are SSE-S3, SSE-KMS, DSSE-KMS and SSE-C?](#33-what-are-sse-s3-sse-kms-dsse-kms-and-sse-c)
- [34: Does S3 encrypt data in transit?](#34-does-s3-encrypt-data-in-transit)
- [35: What is static website hosting in S3?](#35-what-is-static-website-hosting-in-s3)
- [36: What is CORS on a bucket, and when do you need it?](#36-what-is-cors-on-a-bucket-and-when-do-you-need-it)
- [37: What is a multipart upload?](#37-what-is-a-multipart-upload)
- [38: What are the size limits for multipart upload parts?](#38-what-are-the-size-limits-for-multipart-upload-parts)
- [39: What is the lib-storage Upload helper?](#39-what-is-the-lib-storage-upload-helper)
- [40: What is S3 Transfer Acceleration?](#40-what-is-s3-transfer-acceleration)
- [41: What are S3 tags?](#41-what-are-s3-tags)
- [42: What is the minimum storage duration for the infrequent access classes?](#42-what-is-the-minimum-storage-duration-for-the-infrequent-access-classes)
- [43: How long does it take to restore an object from Glacier Deep Archive?](#43-how-long-does-it-take-to-restore-an-object-from-glacier-deep-archive)
- [44: What is an object ETag?](#44-what-is-an-object-etag)
- [45: How do you move an object in S3?](#45-how-do-you-move-an-object-in-s3)
- [46: Are folders real in S3?](#46-are-folders-real-in-s3)
- [47: What is S3 Storage Lens?](#47-what-is-s3-storage-lens)
- [48: What is S3 Inventory?](#48-what-is-s3-inventory)
- [49: What is an S3 access point?](#49-what-is-an-s3-access-point)
- [50: How do you restore an object from a Glacier storage class?](#50-how-do-you-restore-an-object-from-a-glacier-storage-class)

### Moderate Questions (51-100)

- [51: How do you generate a presigned upload URL for a specific content type?](#51-how-do-you-generate-a-presigned-upload-url-for-a-specific-content-type)
- [52: What is a presigned POST, and how is it different from a presigned PUT?](#52-what-is-a-presigned-post-and-how-is-it-different-from-a-presigned-put)
- [53: How do you choose the storage class for new objects?](#53-how-do-you-choose-the-storage-class-for-new-objects)
- [54: How does S3 Intelligent-Tiering work?](#54-how-does-s3-intelligent-tiering-work)
- [55: What is the difference between One Zone-IA and Standard-IA?](#55-what-is-the-difference-between-one-zone-ia-and-standard-ia)
- [56: How do you set a default encryption with SSE-KMS and bucket keys?](#56-how-do-you-set-a-default-encryption-with-sse-kms-and-bucket-keys)
- [57: Does the caller need KMS permissions to read an SSE-KMS object?](#57-does-the-caller-need-kms-permissions-to-read-an-sse-kms-object)
- [58: How does S3 check data integrity during upload?](#58-how-does-s3-check-data-integrity-during-upload)
- [59: What are the default data integrity protections in the JavaScript SDK?](#59-what-are-the-default-data-integrity-protections-in-the-javascript-sdk)
- [60: What is a conditional write, and why is it useful?](#60-what-is-a-conditional-write-and-why-is-it-useful)
- [61: What is versioning, and how does it affect costs?](#61-what-is-versioning-and-how-does-it-affect-costs)
- [62: How do you read or delete a specific version?](#62-how-do-you-read-or-delete-a-specific-version)
- [63: What is S3 Object Lock?](#63-what-is-s3-object-lock)
- [64: What is the difference between Object Lock governance and compliance mode?](#64-what-is-the-difference-between-object-lock-governance-and-compliance-mode)
- [65: How do you write a lifecycle rule in JavaScript?](#65-how-do-you-write-a-lifecycle-rule-in-javascript)
- [66: What is the difference between a lifecycle expiration and a transition?](#66-what-is-the-difference-between-a-lifecycle-expiration-and-a-transition)
- [67: What is S3 replication?](#67-what-is-s3-replication)
- [68: What is Replication Time Control?](#68-what-is-replication-time-control)
- [69: Does replication copy objects that already existed?](#69-does-replication-copy-objects-that-already-existed)
- [70: What is S3 Batch Operations?](#70-what-is-s3-batch-operations)
- [71: What are S3 event notifications?](#71-what-are-s3-event-notifications)
- [72: What does a Lambda function need to process S3 events?](#72-what-does-a-lambda-function-need-to-process-s3-events)
- [73: Why do S3 event notifications sometimes arrive more than once?](#73-why-do-s3-event-notifications-sometimes-arrive-more-than-once)
- [74: How do S3 request rates work per prefix?](#74-how-do-s3-request-rates-work-per-prefix)
- [75: What is S3 Select, and is it still available?](#75-what-is-s3-select-and-is-it-still-available)
- [76: What are S3 Tables?](#76-what-are-s3-tables)
- [77: What is S3 Metadata?](#77-what-is-s3-metadata)
- [78: What are S3 Vectors?](#78-what-are-s3-vectors)
- [79: How do you enforce HTTPS and encryption on uploads with a bucket policy?](#79-how-do-you-enforce-https-and-encryption-on-uploads-with-a-bucket-policy)
- [80: How do you give a CloudFront distribution access to a private bucket?](#80-how-do-you-give-a-cloudfront-distribution-access-to-a-private-bucket)
- [81: Why does a GetObject request return 403 instead of 404?](#81-why-does-a-getobject-request-return-403-instead-of-404)
- [82: What does the S3 error NoSuchKey mean?](#82-what-does-the-s3-error-nosuchkey-mean)
- [83: How do you check whether an object exists without downloading it?](#83-how-do-you-check-whether-an-object-exists-without-downloading-it)
- [84: How do you set Cache-Control and Content-Disposition on upload?](#84-how-do-you-set-cache-control-and-content-disposition-on-upload)
- [85: What is an Access Point, and what is a Multi-Region Access Point?](#85-what-is-an-access-point-and-what-is-a-multi-region-access-point)
- [86: What are the common reasons an upload fails with SignatureDoesNotMatch?](#86-what-are-the-common-reasons-an-upload-fails-with-signaturedoesnotmatch)
- [87: How do you upload from the browser to S3 with temporary credentials?](#87-how-do-you-upload-from-the-browser-to-s3-with-temporary-credentials)
- [88: What does the Expires header on an object do?](#88-what-does-the-expires-header-on-an-object-do)
- [89: How do you sync a local folder to S3?](#89-how-do-you-sync-a-local-folder-to-s3)
- [90: What is the difference between a bucket policy and an S3 access point policy?](#90-what-is-the-difference-between-a-bucket-policy-and-an-s3-access-point-policy)
- [91: What is a VPC gateway endpoint for S3?](#91-what-is-a-vpc-gateway-endpoint-for-s3)
- [92: How do you monitor S3 request metrics?](#92-how-do-you-monitor-s3-request-metrics)
- [93: What are S3 server access logs?](#93-what-are-s3-server-access-logs)
- [94: How does CloudTrail help with S3?](#94-how-does-cloudtrail-help-with-s3)
- [95: How do you rename a bucket?](#95-how-do-you-rename-a-bucket)
- [96: What happens when you delete a non-empty bucket?](#96-what-happens-when-you-delete-a-non-empty-bucket)
- [97: Why might a bucket policy change not apply right away?](#97-why-might-a-bucket-policy-change-not-apply-right-away)
- [98: What is a bucket owner condition?](#98-what-is-a-bucket-owner-condition)
- [99: How do you handle a large number of small objects in S3?](#99-how-do-you-handle-a-large-number-of-small-objects-in-s3)
- [100: How do you list all objects with a given prefix in JavaScript?](#100-how-do-you-list-all-objects-with-a-given-prefix-in-javascript)

### Advanced Questions (101-150)

- [101: How does S3 achieve strong consistency without a cache invalidation delay?](#101-how-does-s3-achieve-strong-consistency-without-a-cache-invalidation-delay)
- [102: What happens when two clients write the same key at the same time?](#102-what-happens-when-two-clients-write-the-same-key-at-the-same-time)
- [103: How would you design a safe multi-writer workflow on S3?](#103-how-would-you-design-a-safe-multi-writer-workflow-on-s3)
- [104: Explain how S3 handles multipart uploads when a part fails.](#104-explain-how-s3-handles-multipart-uploads-when-a-part-fails)
- [105: Why might a multipart upload's ETag differ from the MD5 of the file?](#105-why-might-a-multipart-uploads-etag-differ-from-the-md5-of-the-file)
- [106: How do S3 default checksums and full object checksums differ from composite checksums?](#106-how-do-s3-default-checksums-and-full-object-checksums-differ-from-composite-checksums)
- [107: How do you protect against accidental deletes in a production bucket?](#107-how-do-you-protect-against-accidental-deletes-in-a-production-bucket)
- [108: What is the best way to replicate data across accounts with a protected backup?](#108-what-is-the-best-way-to-replicate-data-across-accounts-with-a-protected-backup)
- [109: How does replication handle encrypted objects?](#109-how-does-replication-handle-encrypted-objects)
- [110: How do you monitor replication health?](#110-how-do-you-monitor-replication-health)
- [111: What are the limits of replication?](#111-what-are-the-limits-of-replication)
- [112: How do you design a bucket layout for a high-throughput ingest pipeline?](#112-how-do-you-design-a-bucket-layout-for-a-high-throughput-ingest-pipeline)
- [113: What is the SlowDown error, and how should a client handle it?](#113-what-is-the-slowdown-error-and-how-should-a-client-handle-it)
- [114: How does the S3 client in JavaScript handle retries and timeouts?](#114-how-does-the-s3-client-in-javascript-handle-retries-and-timeouts)
- [115: What is Express One Zone session-based authorization?](#115-what-is-express-one-zone-session-based-authorization)
- [116: When would you choose Express One Zone over a standard bucket?](#116-when-would-you-choose-express-one-zone-over-a-standard-bucket)
- [117: How does Object Lambda work, and what is its status now?](#117-how-does-object-lambda-work-and-what-is-its-status-now)
- [118: How does S3 Object Lambda handle the Range header?](#118-how-does-s3-object-lambda-handle-the-range-header)
- [119: What does the consistency model of S3 Lambda event triggers look like?](#119-what-does-the-consistency-model-of-s3-lambda-event-triggers-look-like)
- [120: How do you design an event-driven pipeline on S3 with EventBridge and SQS?](#120-how-do-you-design-an-event-driven-pipeline-on-s3-with-eventbridge-and-sqs)
- [121: How do you secure S3 with VPC endpoints and bucket policies together?](#121-how-do-you-secure-s3-with-vpc-endpoints-and-bucket-policies-together)
- [122: What are the risks of a public bucket policy with a wildcard principal?](#122-what-are-the-risks-of-a-public-bucket-policy-with-a-wildcard-principal)
- [123: How do you restrict uploads to a specific size and type with a presigned POST?](#123-how-do-you-restrict-uploads-to-a-specific-size-and-type-with-a-presigned-post)
- [124: How do you handle file uploads that must be scanned for malware?](#124-how-do-you-handle-file-uploads-that-must-be-scanned-for-malware)
- [125: What is the cost trade-off between SSE-S3 and SSE-KMS?](#125-what-is-the-cost-trade-off-between-sse-s3-and-sse-kms)
- [126: What is the role of the bucket key in SSE-KMS?](#126-what-is-the-role-of-the-bucket-key-in-sse-kms)
- [127: What is DSSE-KMS, and when would you use it?](#127-what-is-dsse-kms-and-when-would-you-use-it)
- [128: What is SSE-C, and what are its operational risks?](#128-what-is-sse-c-and-what-are-its-operational-risks)
- [129: How do you rotate SSE-KMS keys for existing objects?](#129-how-do-you-rotate-sse-kms-keys-for-existing-objects)
- [130: How does Object Lock interact with replication?](#130-how-does-object-lock-interact-with-replication)
- [131: How do retention locks affect a privacy deletion request?](#131-how-do-retention-locks-affect-a-privacy-deletion-request)
- [132: What are the performance differences between HTTP/1.1 and HTTP/2 for S3?](#132-what-are-the-performance-differences-between-http11-and-http2-for-s3)
- [133: How do you tune the SDK for high-throughput downloads?](#133-how-do-you-tune-the-sdk-for-high-throughput-downloads)
- [134: How do you read a large object in ranges?](#134-how-do-you-read-a-large-object-in-ranges)
- [135: What is S3 Intelligent-Tiering's effect on request costs?](#135-what-is-s3-intelligent-tierings-effect-on-request-costs)
- [136: How do you estimate the total cost of an S3 bucket?](#136-how-do-you-estimate-the-total-cost-of-an-s3-bucket)
- [137: How do you migrate a large bucket from one region to another?](#137-how-do-you-migrate-a-large-bucket-from-one-region-to-another)
- [138: What is the difference between a bucket and an access point for cross-account sharing?](#138-what-is-the-difference-between-a-bucket-and-an-access-point-for-cross-account-sharing)
- [139: How does S3 use the bucket owner enforced setting with cross-account uploads?](#139-how-does-s3-use-the-bucket-owner-enforced-setting-with-cross-account-uploads)
- [140: How do you find which IAM principal made a change to a bucket?](#140-how-do-you-find-which-iam-principal-made-a-change-to-a-bucket)
- [141: What is the S3 Multi-Region Access Point failover behavior?](#141-what-is-the-s3-multi-region-access-point-failover-behavior)
- [142: How does S3 handle very large prefixes with many objects?](#142-how-does-s3-handle-very-large-prefixes-with-many-objects)
- [143: What is the difference between a delete marker and an object with zero bytes?](#143-what-is-the-difference-between-a-delete-marker-and-an-object-with-zero-bytes)
- [144: How would you design a backup and restore plan for S3 data?](#144-how-would-you-design-a-backup-and-restore-plan-for-s3-data)
- [145: How do you find duplicate objects in a bucket?](#145-how-do-you-find-duplicate-objects-in-a-bucket)
- [146: What are the security risks of pre-signed URLs, and how do you reduce them?](#146-what-are-the-security-risks-of-pre-signed-urls-and-how-do-you-reduce-them)
- [147: How do you audit S3 access for a regulated workload?](#147-how-do-you-audit-s3-access-for-a-regulated-workload)
- [148: How do you move data from S3 to another cloud or on-premises at scale?](#148-how-do-you-move-data-from-s3-to-another-cloud-or-on-premises-at-scale)
- [149: How do you design S3 for a multi-tenant SaaS application?](#149-how-do-you-design-s3-for-a-multi-tenant-saas-application)
- [150: What trade-offs would you explain to a team choosing between S3 and a file system for a new product?](#150-what-trade-offs-would-you-explain-to-a-team-choosing-between-s3-and-a-file-system-for-a-new-product)

---

# Easy Questions (1-50)

## 1: What is Amazon S3?

Amazon S3 (Simple Storage Service) is an object storage service from AWS. You store files of any type and size in containers called buckets, and you read them back over HTTPS with a unique key. AWS runs the infrastructure, so you do not manage disks or servers.

S3 is often used for backups, static assets, data lakes, logs and user uploads.

## 2: What is a bucket, and what is an object?

A bucket is a top-level container that holds objects. Bucket names are unique across all AWS accounts and all regions, so once a name is taken, nobody else can use it.

An object is the file itself plus its metadata. An object has a key, a value (the bytes), version information if versioning is on, and metadata.

## 3: What is an object key? Is a prefix a folder?

The key is the full name of an object inside a bucket, for example `photos/2026/cat.jpg`. S3 has no real folders. The slashes are just characters in the key. The S3 console shows them as folders by grouping keys that share a prefix, but the bucket is flat.

## 4: What are the bucket naming rules?

Bucket names must be 3 to 63 characters long. They can use lowercase letters, numbers, dots and hyphens, and they must start and end with a letter or number. Underscores and uppercase letters are not allowed. Names must also be unique across all of AWS.

## 5: What is the largest object you can store in S3?

One object can be up to 5 TiB. A single PUT request can upload at most 5 GiB, so larger objects must use multipart upload.

## 6: How is S3 different from a file system or block storage?

S3 is object storage. You read and write whole objects with HTTP requests, and you cannot change a few bytes in the middle of an object without uploading the whole thing again. A file system or block device such as Amazon EBS lets the operating system change any part of a file or disk. S3 is cheaper per GB and scales to any size, but it has higher latency per request.

## 7: How do you create a bucket with the JavaScript SDK?

Create an S3Client for a region, then send a CreateBucketCommand. Outside us-east-1, you must pass a location constraint that matches the client region.

```javascript
import { S3Client, CreateBucketCommand } from "@aws-sdk/client-s3";

const region = "eu-central-1";
const client = new S3Client({ region });

await client.send(
  new CreateBucketCommand({
    Bucket: "my-app-uploads-example-123",
    CreateBucketConfiguration: { LocationConstraint: region },
  }),
);
```

## 8: How do you upload a small file with PutObject?

Use PutObjectCommand with the bucket, the key and the body. The body can be a string, a Buffer or a readable stream. Set `ContentType` so browsers and other clients know what the file is.

```javascript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { readFile } from "node:fs/promises";

const client = new S3Client({ region: "eu-central-1" });

await client.send(
  new PutObjectCommand({
    Bucket: "my-app-uploads-example-123",
    Key: "reports/summary.pdf",
    Body: await readFile("./summary.pdf"),
    ContentType: "application/pdf",
  }),
);
```

## 9: How do you download an object with GetObject?

Send a GetObjectCommand. The response `Body` is a stream. The SDK v3 stream helpers let you read it as a string, a byte array or a web stream.

```javascript
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

const response = await client.send(
  new GetObjectCommand({
    Bucket: "my-app-uploads-example-123",
    Key: "reports/summary.pdf",
  }),
);

const bytes = await response.Body.transformToByteArray();
```

## 10: What does ListObjectsV2 do, and how does pagination work?

ListObjectsV2 returns up to 1,000 keys per call. It accepts a `Prefix` to filter keys and a `Delimiter` (usually `/`) to group keys into common prefixes. If `IsTruncated` is true, pass `NextContinuationToken` as `ContinuationToken` in the next call. The SDK also gives you a paginator, `paginateListObjectsV2`, that does this for you.

## 11: What is the difference between ListObjects and ListObjectsV2?

ListObjectsV2 is the current API. It has better paging with continuation tokens and supports `StartAfter`. ListObjects (V1) still works, but AWS recommends V2 for new code. Use V2 in new code and in the SDK, since the JavaScript v3 client exposes both commands.

## 12: How do you delete one object or many objects?

Use DeleteObjectCommand for one key. Use DeleteObjectsCommand to delete up to 1,000 keys in one request. The batch call returns a list of deleted keys and any errors.

```javascript
import { S3Client, DeleteObjectsCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

const result = await client.send(
  new DeleteObjectsCommand({
    Bucket: "my-app-uploads-example-123",
    Delete: {
      Objects: [{ Key: "tmp/a.txt" }, { Key: "tmp/b.txt" }],
      Quiet: true,
    },
  }),
);

console.log(result.Errors ?? []);
```

## 13: What is object metadata?

Metadata is extra information stored with an object. There are two kinds. System metadata includes `Content-Type`, `Content-Length`, `Cache-Control`, `Content-Disposition` and the storage class. User-defined metadata uses keys you choose, and S3 stores them as `x-amz-meta-*` headers. In the SDK it is the `Metadata` option, which takes a plain object.

## 14: Why does Content-Type matter?

S3 stores the content type you send with the object and returns it as the `Content-Type` header on download. Browsers use this header to decide whether to show an image, play a video or download a file. If you upload an HTML file with the wrong type, the browser may show it as text or download it instead of rendering it.

## 15: What are S3 durability and availability?

S3 Standard is designed for 99.999999999% (eleven nines) durability. It stores data across at least three Availability Zones in a region. The availability design target for S3 Standard is 99.99%. Durability and availability are different things: durability means your data is not lost, and availability means you can reach it right now.

## 16: What is strong read-after-write consistency?

After a successful PUT, a later GET or LIST returns the new data. Overwrites and deletes are also visible right away. S3 has offered this since December 2020, so you no longer have to add delays or retries to wait for changes to show up.

## 17: What storage classes does S3 have?

The main classes for general purpose buckets are S3 Standard, S3 Intelligent-Tiering, S3 Standard-IA, S3 One Zone-IA, S3 Glacier Instant Retrieval, S3 Glacier Flexible Retrieval and S3 Glacier Deep Archive. S3 Express One Zone is a separate class that works with directory buckets. Each class trades storage price against retrieval price, minimum storage time and retrieval speed.

## 18: What is S3 Express One Zone?

Express One Zone is a storage class for low-latency work. It stores data in one Availability Zone in a directory bucket, so it costs less per request but is not replicated across zones. Use it for workloads that need very fast reads and writes, such as machine learning training, analytics or media processing, when you can recreate the data if the zone fails.

## 19: What is a directory bucket?

A directory bucket is a bucket type built for Express One Zone. Its name has a zone ID in it, for example `my-bucket--use1-az4--x-s3`. Directory buckets use a hierarchy of directories instead of flat keys, and they use session-based authorization through the CreateSession API. They do not support every feature that general purpose buckets have.

## 20: What is S3 versioning?

Versioning keeps every version of an object in a bucket. Each PUT creates a new version with its own version ID. Older versions stay until you delete them. You can turn versioning on for a bucket, and you can suspend it later, but you cannot turn it off completely once it is enabled.

```javascript
import { S3Client, PutBucketVersioningCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

await client.send(
  new PutBucketVersioningCommand({
    Bucket: "my-app-uploads-example-123",
    VersioningConfiguration: { Status: "Enabled" },
  }),
);
```

## 21: What happens when you delete an object in a versioned bucket?

S3 adds a delete marker as the newest version. The old versions are still there. A plain GET on the key returns a 404 because the current version is a delete marker. You can still read an older version by passing its `VersionId`. To remove the object for good, delete a specific version ID.

## 22: What is MFA Delete?

MFA Delete is an extra safety setting for versioned buckets. It requires an MFA code before a version can be permanently deleted or before versioning is suspended. Only the root user of the account can turn it on. Many teams use Object Lock or IAM policies instead, because they are easier to manage.

## 23: What is a lifecycle rule?

A lifecycle rule runs on a schedule and moves or removes objects. It can change the storage class after a number of days, expire current or old versions, and abort incomplete multipart uploads. Rules can filter by prefix or by tags. Lifecycle actions are not instant. S3 runs them asynchronously, usually within a day or two.

## 24: What is Block Public Access?

Block Public Access is a set of account-level and bucket-level controls that stop public access to buckets and objects. It overrides bucket policies and ACLs that would otherwise make data public. New buckets have it turned on by default. Keep it on unless you have a clear reason to host public content directly from the bucket.

## 25: What are the four Block Public Access settings?

They are `BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy` and `RestrictPublicBuckets`. The first two deal with ACLs. The last two deal with bucket policies. You can set them on a bucket or for the whole account.

```javascript
import { S3Client, PutPublicAccessBlockCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

await client.send(
  new PutPublicAccessBlockCommand({
    Bucket: "my-app-uploads-example-123",
    PublicAccessBlockConfiguration: {
      BlockPublicAcls: true,
      IgnorePublicAcls: true,
      BlockPublicPolicy: true,
      RestrictPublicBuckets: true,
    },
  }),
);
```

## 26: What is Object Ownership, and what is the default?

Object Ownership decides who owns objects uploaded to a bucket and whether ACLs are used. The default for new buckets is "Bucket owner enforced", which disables ACLs. With ACLs off, the bucket owner owns every object, and access is controlled only with IAM policies and bucket policies. This is the setting AWS recommends for almost every bucket.

## 27: What are S3 ACLs, and why are they discouraged?

ACLs are an older access model that grants read or write permission on a bucket or an object to users or groups. They are hard to reason about, because object access can depend on who uploaded the object. AWS recommends disabling them and using IAM and bucket policies. You still need ACLs only in rare cases, such as older cross-account setups.

## 28: What is a bucket policy?

A bucket policy is a JSON resource policy attached to a bucket. It says who can do what to the bucket and its objects. This example allows anyone in one account to read objects under a prefix, and it requires HTTPS.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReportsOverHttps",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:root" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-app-uploads-example-123/reports/*"
    },
    {
      "Sid": "DenyPlainHttp",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-app-uploads-example-123",
        "arn:aws:s3:::my-app-uploads-example-123/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

## 29: What is the difference between an IAM policy and a bucket policy?

An IAM policy is attached to a user, group or role and says what that identity can do. A bucket policy is attached to the bucket and says who can access it. For access within one account, either one can allow the request. For cross-account access, the bucket policy must allow the other account, and that account's IAM policy must also allow the action. An explicit deny in any policy always wins.

## 30: What is a presigned URL?

A presigned URL is a normal S3 URL with a signature in the query string. Anyone with the URL can make that one request, until it expires. The signature uses the credentials of the signer, so the request has the same permissions as the signer. Presigned URLs let browsers or mobile apps upload and download files without AWS credentials and without going through your server.

## 31: How do you create a presigned download URL in JavaScript?

Use `getSignedUrl` from `@aws-sdk/s3-request-presigner`, pass the client and a GetObjectCommand, and set `expiresIn` in seconds. The maximum with SigV4 is 7 days (604,800 seconds).

```javascript
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const client = new S3Client({ region: "eu-central-1" });

const url = await getSignedUrl(
  client,
  new GetObjectCommand({
    Bucket: "my-app-uploads-example-123",
    Key: "reports/summary.pdf",
  }),
  { expiresIn: 900 }, // 15 minutes
);
```

## 32: What is server-side encryption, and what is the default?

Server-side encryption means S3 encrypts the object on disk. Since January 2023, every new object in every bucket is encrypted with SSE-S3 by default, at no extra cost. You do not have to turn this on. You can change the default to SSE-KMS if you need key-level control and audit logs.

## 33: What are SSE-S3, SSE-KMS, DSSE-KMS and SSE-C?

SSE-S3 uses keys that S3 manages. SSE-KMS uses keys in AWS KMS, which gives you key policies, rotation and CloudTrail logs of key use. DSSE-KMS applies two layers of KMS encryption and is for compliance rules that ask for dual-layer encryption. SSE-C means you send your own key with each request, and S3 does not store it. Most teams use SSE-S3 or SSE-KMS.

## 34: Does S3 encrypt data in transit?

Yes, if the client uses HTTPS, which the SDK does by default. You can force HTTPS with a bucket policy that denies requests where `aws:SecureTransport` is false, as shown in question 28.

## 35: What is static website hosting in S3?

S3 can serve a bucket as a website. You set an index document such as `index.html` and an optional error document. Website endpoints only serve HTTP, not HTTPS, and they need the bucket to be public or to be fronted by CloudFront. For HTTPS and a custom domain, put CloudFront in front of the bucket.

## 36: What is CORS on a bucket, and when do you need it?

CORS (Cross-Origin Resource Sharing) tells the browser which other origins may call your bucket from JavaScript. You need it when a web app on one domain uploads files directly to S3 with `fetch` or XHR, or reads them from a canvas or a video element. CORS is set on the bucket as a list of rules.

```javascript
import { S3Client, PutBucketCorsCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

await client.send(
  new PutBucketCorsCommand({
    Bucket: "my-app-uploads-example-123",
    CORSConfiguration: {
      CORSRules: [
        {
          AllowedOrigins: ["https://app.example.com"],
          AllowedMethods: ["GET", "PUT"],
          AllowedHeaders: ["*"],
          MaxAgeSeconds: 3000,
        },
      ],
    },
  }),
);
```

## 37: What is a multipart upload?

A multipart upload splits a large object into parts and uploads them separately. The parts are then combined into one object. AWS recommends it for objects over 100 MB, and it is required for objects over 5 GB. Each part can be uploaded again on its own if it fails, and parts can be sent in parallel.

## 38: What are the size limits for multipart upload parts?

Each part must be between 5 MiB and 5 GiB, except the last part, which can be smaller. A multipart upload can have up to 10,000 parts. Multiply the part size by the number of parts to find the largest object you can make, which is 5 TiB.

## 39: What is the lib-storage Upload helper?

`Upload` from `@aws-sdk/lib-storage` runs a multipart upload for you. It reads a stream or a buffer, splits it into parts, uploads them in parallel and retries failed parts. Use it instead of calling the multipart commands by hand.

```javascript
import { S3Client } from "@aws-sdk/client-s3";
import { Upload } from "@aws-sdk/lib-storage";
import { createReadStream } from "node:fs";

const client = new S3Client({ region: "eu-central-1" });

const upload = new Upload({
  client,
  params: {
    Bucket: "my-app-uploads-example-123",
    Key: "backups/db.tar.gz",
    Body: createReadStream("./db.tar.gz"),
  },
  queueSize: 4,
  partSize: 16 * 1024 * 1024,
});

upload.on("httpUploadProgress", (progress) => {
  console.log(progress.loaded, progress.total);
});

await upload.done();
```

## 40: What is S3 Transfer Acceleration?

Transfer Acceleration sends uploads and downloads through the nearest CloudFront edge location, then over the AWS backbone to the bucket. It helps when clients are far from the bucket region. You turn it on at the bucket and use the `s3-accelerate` endpoint. It costs extra per GB, so test it on your own traffic first.

## 41: What are S3 tags?

Tags are key-value labels on buckets and objects. You use them for cost allocation, access control with IAM conditions, and lifecycle filters. A bucket or object can have up to 50 tags.

## 42: What is the minimum storage duration for the infrequent access classes?

S3 Standard-IA and One Zone-IA have a 30-day minimum storage duration and a 128 KB minimum billable size. Deleting an object earlier still bills you for 30 days. Glacier Flexible Retrieval has a 90-day minimum. Glacier Deep Archive has a 180-day minimum.

## 43: How long does it take to restore an object from Glacier Deep Archive?

A standard restore takes up to 12 hours. A bulk restore takes up to 48 hours and costs the least. Glacier Flexible Retrieval offers expedited (1 to 5 minutes), standard (3 to 5 hours) and bulk (5 to 12 hours) restores. Glacier Instant Retrieval returns objects in milliseconds, like Standard.

## 44: What is an object ETag?

The ETag is an identifier the server returns for each object version. For a simple PUT with no encryption using KMS, it is the MD5 of the content, but that is not always true. For multipart uploads and for objects encrypted with KMS, the ETag is not an MD5 hash. Do not use the ETag as a checksum of the file. Use the checksum features instead.

## 45: How do you move an object in S3?

S3 has no move operation. You copy the object to the new key with CopyObjectCommand, then delete the old key. Copies up to 5 GB can use CopyObject. For larger objects, use multipart copy with UploadPartCopy, which the SDK's lib-storage package does not handle for you.

```javascript
import {
  S3Client,
  CopyObjectCommand,
  DeleteObjectCommand,
} from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });
const bucket = "my-app-uploads-example-123";

await client.send(
  new CopyObjectCommand({
    Bucket: bucket,
    Key: "archive/2026/report.pdf",
    CopySource: `${bucket}/reports/report.pdf`,
  }),
);

await client.send(
  new DeleteObjectCommand({ Bucket: bucket, Key: "reports/report.pdf" }),
);
```

## 46: Are folders real in S3?

No. S3 stores keys in a flat namespace. The console shows folders by grouping keys with a common prefix and the delimiter `/`. If you create a folder in the console, S3 stores a zero-byte object whose key ends with a slash, and this is only for display.

## 47: What is S3 Storage Lens?

Storage Lens is a visibility feature that reports on storage usage and activity across the accounts and buckets of an organization. It gives metrics such as total bytes, object counts, request counts and cost-related signals. The free metrics cover the last 14 days, and advanced metrics add more data and longer retention for a fee.

## 48: What is S3 Inventory?

S3 Inventory produces a scheduled report of the objects in a bucket. The report can be daily or weekly and can be written as CSV, ORC or Parquet. It includes fields such as size, last modified date, storage class, encryption status and replication status. It is useful for audits and for finding objects to process in S3 Batch Operations.

## 49: What is an S3 access point?

An access point is a named endpoint with its own access policy for a bucket. It makes it easier to give different teams or apps different permissions on the same bucket. An access point can also be limited to requests from a single VPC. Each access point has its own ARN and hostname.

## 50: How do you restore an object from a Glacier storage class?

Glacier Flexible Retrieval and Deep Archive objects cannot be read until you restore them. Send a RestoreObjectCommand with the tier you want and the number of days the restored copy should stay available. Check the `Restore` header with HeadObject to see when the restore is done.

```javascript
import { S3Client, RestoreObjectCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

await client.send(
  new RestoreObjectCommand({
    Bucket: "my-app-uploads-example-123",
    Key: "archive/2019/logs.gz",
    RestoreRequest: {
      Days: 7,
      GlacierJobParameters: { Tier: "Standard" },
    },
  }),
);
```

# Moderate Questions (51-100)

## 51: How do you generate a presigned upload URL for a specific content type?

Pass the expected `ContentType` in the PutObjectCommand. The presigner signs that header, so the client must send the same `Content-Type` header on the PUT, or S3 rejects the request with a signature error. Set a short expiry too.

```javascript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const client = new S3Client({ region: "eu-central-1" });

const uploadUrl = await getSignedUrl(
  client,
  new PutObjectCommand({
    Bucket: "my-app-uploads-example-123",
    Key: "avatars/user-42.png",
    ContentType: "image/png",
  }),
  { expiresIn: 300 },
);
// Browser: fetch(uploadUrl, { method: "PUT", headers: { "Content-Type": "image/png" }, body: file })
```

## 52: What is a presigned POST, and how is it different from a presigned PUT?

A presigned POST is a form-based upload. The server returns a URL and a set of form fields, and the browser sends a multipart/form-data POST. You can add policy conditions such as maximum size, allowed key prefix and content type. The helper is `createPresignedPost` in the separate package `@aws-sdk/s3-presigned-post`, not in the request presigner package. A presigned PUT is simpler, but it can only check the fields you signed.

```javascript
import { S3Client } from "@aws-sdk/client-s3";
import { createPresignedPost } from "@aws-sdk/s3-presigned-post";

const client = new S3Client({ region: "eu-central-1" });

const { url, fields } = await createPresignedPost(client, {
  Bucket: "my-app-uploads-example-123",
  Key: "uploads/${filename}",
  Conditions: [
    ["content-length-range", 1, 5 * 1024 * 1024],
    ["starts-with", "$Content-Type", "image/"],
  ],
  Expires: 300,
});
```

## 53: How do you choose the storage class for new objects?

Pick the class from the access pattern. Use Standard for data you read often. Use Intelligent-Tiering when access is unpredictable. Use Standard-IA or One Zone-IA for data read about once a month. Use Glacier Instant Retrieval for archives you may need in milliseconds. Use Glacier Flexible Retrieval or Deep Archive for long-term archives where waiting for a restore is fine. Set the class on upload with `StorageClass` in PutObjectCommand.

## 54: How does S3 Intelligent-Tiering work?

Intelligent-Tiering moves each object between access tiers based on how often it is read. Frequent and Infrequent Access tiers have no retrieval fee. The Archive Instant Access tier comes after 90 days without access. You can turn on the optional Archive Access tier (90 days or more) and Deep Archive Access tier (180 days or more). It charges a small monitoring fee per object, and objects smaller than 128 KB are not monitored and stay in the Frequent tier.

## 55: What is the difference between One Zone-IA and Standard-IA?

Standard-IA stores data in at least three Availability Zones. One Zone-IA stores it in a single zone, so it is cheaper, but it is lost if that zone is destroyed. Use One Zone-IA only for data you can recreate, such as secondary copies or thumbnails.

## 56: How do you set a default encryption with SSE-KMS and bucket keys?

Set the bucket default encryption to `aws:kms` with a KMS key ID. Turn on `BucketKeyEnabled` to make S3 create a bucket-level key from KMS. This cuts the number of KMS requests, which lowers the cost of KMS charges for busy buckets.

```javascript
import { S3Client, PutBucketEncryptionCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

await client.send(
  new PutBucketEncryptionCommand({
    Bucket: "my-app-uploads-example-123",
    ServerSideEncryptionConfiguration: {
      Rules: [
        {
          ApplyServerSideEncryptionByDefault: {
            SSEAlgorithm: "aws:kms",
            KMSMasterKeyID:
              "arn:aws:kms:eu-central-1:123456789012:key/your-key-id",
          },
          BucketKeyEnabled: true,
        },
      ],
    },
  }),
);
```

## 57: Does the caller need KMS permissions to read an SSE-KMS object?

Yes. Reading an object encrypted with SSE-KMS calls KMS to decrypt it, so the caller needs `kms:Decrypt` on the key, as well as `s3:GetObject` on the object. If the key policy does not allow the caller, the GET fails with AccessDenied even when the S3 permissions are correct.

## 58: How does S3 check data integrity during upload?

You can ask S3 to verify a checksum. Set `ChecksumAlgorithm` to CRC32, CRC32C, SHA1, SHA256 or CRC64NVME. S3 computes the checksum on its side and rejects the upload if it does not match what you sent. Newer AWS SDKs also add a default CRC checksum to uploads, so you get integrity checks without code changes.

## 59: What are the default data integrity protections in the JavaScript SDK?

Since late 2024, AWS SDKs calculate CRC checksums on uploads by default. In AWS SDK for JavaScript v3, version 3.729.0 and later add a CRC32 checksum to uploads by default. To use a different algorithm, such as CRC64NVME or SHA256, set `ChecksumAlgorithm` on the command. Check the SDK data integrity guide for the exact support in your version, because the defaults differ between SDKs.

## 60: What is a conditional write, and why is it useful?

A conditional write only succeeds if a condition is met. `IfNoneMatch: "*"` on PutObject fails if the key already exists, so you can avoid overwrites. `IfMatch` with an ETag fails if the object has changed since you read it. These checks help when several writers update the same key. A failed check returns HTTP 412, and a conflict on concurrent writes can return 409.

```javascript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

try {
  await client.send(
    new PutObjectCommand({
      Bucket: "my-app-uploads-example-123",
      Key: "locks/job-17.json",
      Body: JSON.stringify({ owner: "worker-3" }),
      IfNoneMatch: "*",
    }),
  );
} catch (err) {
  if (err.$metadata?.httpStatusCode === 412) {
    console.log("Another worker already holds this key");
  } else {
    throw err;
  }
}
```

## 61: What is versioning, and how does it affect costs?

Each old version is stored as its own object and billed at storage rates, so a bucket with frequent overwrites can grow fast. Use lifecycle rules to expire noncurrent versions after a set number of days. Without that rule, old versions stay forever and cost money.

## 62: How do you read or delete a specific version?

Pass `VersionId` to GetObjectCommand or DeleteObjectCommand. Without it, GET reads the current version and DELETE adds a delete marker. Deleting with a `VersionId` removes that version permanently.

```javascript
import {
  S3Client,
  GetObjectCommand,
  DeleteObjectCommand,
} from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });
const Bucket = "my-app-uploads-example-123";
const Key = "reports/summary.pdf";

const old = await client.send(
  new GetObjectCommand({
    Bucket,
    Key,
    VersionId: "3HL4kqtJlcpXroDTDmJ-example",
  }),
);

await client.send(
  new DeleteObjectCommand({
    Bucket,
    Key,
    VersionId: "3HL4kqtJlcpXroDTDmJ-example",
  }),
);
```

## 63: What is S3 Object Lock?

Object Lock stops an object version from being deleted or overwritten for a set time or until a legal hold is removed. It needs versioning. Governance mode lets users with special permission remove the lock. Compliance mode cannot be shortened or removed by anyone, including the root user, until the retention period ends. Legal hold is a separate on-off flag with no end date.

## 64: What is the difference between Object Lock governance and compliance mode?

Governance mode protects objects, but users with the `s3:BypassGovernanceRetention` permission can remove the lock. Compliance mode is strict. Nobody can delete or change the retention period of a locked version before it expires. Use compliance mode for regulated records, and governance mode when you want a safety net that admins can override.

## 65: How do you write a lifecycle rule in JavaScript?

Call PutBucketLifecycleConfigurationCommand with a list of rules. Each rule has an ID, a filter, a status and the actions to run. This example moves logs to Glacier Instant Retrieval after 30 days, expires them after a year and cleans up failed multipart uploads.

```javascript
import {
  S3Client,
  PutBucketLifecycleConfigurationCommand,
} from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

await client.send(
  new PutBucketLifecycleConfigurationCommand({
    Bucket: "my-app-uploads-example-123",
    LifecycleConfiguration: {
      Rules: [
        {
          ID: "logs",
          Status: "Enabled",
          Filter: { Prefix: "logs/" },
          Transitions: [{ Days: 30, StorageClass: "GLACIER_IR" }],
          Expiration: { Days: 365 },
          AbortIncompleteMultipartUpload: { DaysAfterInitiation: 7 },
        },
      ],
    },
  }),
);
```

## 66: What is the difference between a lifecycle expiration and a transition?

A transition moves an object to a cheaper storage class after a number of days. An expiration deletes the object, or in a versioned bucket it adds a delete marker. Expiration of noncurrent versions is a separate action, `NoncurrentVersionExpiration`, and it removes older versions after a set number of days.

## 67: What is S3 replication?

Replication copies objects from a source bucket to a destination bucket, asynchronously. Both buckets need versioning. Cross-Region Replication (CRR) copies across regions. Same-Region Replication (SRR) copies within a region. The destination can be in another account. You can also choose whether delete markers are replicated.

## 68: What is Replication Time Control?

Replication Time Control (RTC) adds a service level. It aims to copy 99.99% of objects within 15 minutes, and it publishes replication metrics. Without RTC, replication is usually fast but has no time guarantee. RTC costs extra per GB, so use it only when you need the time limit.

## 69: Does replication copy objects that already existed?

No. Standard replication only copies objects written after the rule is in place. To copy older objects, run S3 Batch Replication. It runs a job that replicates existing objects, and you can use it to backfill a new destination.

## 70: What is S3 Batch Operations?

S3 Batch Operations runs one action on a large list of objects. The list can come from an S3 Inventory report or a CSV file. Actions include copying objects, changing tags or ACLs, restoring from Glacier, invoking a Lambda function and running Object Lock changes. You get a job report when it finishes.

## 71: What are S3 event notifications?

An event notification tells another service when something happens in a bucket, such as an object created or removed. You can send events to SNS, SQS or Lambda, or send all events to Amazon EventBridge. The EventBridge option lets you route events to many targets, filter by content, and replay events.

```javascript
import {
  S3Client,
  PutBucketNotificationConfigurationCommand,
} from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

await client.send(
  new PutBucketNotificationConfigurationCommand({
    Bucket: "my-app-uploads-example-123",
    NotificationConfiguration: {
      EventBridgeConfiguration: {},
    },
  }),
);
```

## 72: What does a Lambda function need to process S3 events?

The Lambda function needs an execution role that can read the object (`s3:GetObject`), and a resource policy that lets S3 invoke it. When you add the trigger in the console or with IaC, that permission is created for you. The event payload contains the bucket name and the key, and the key is URL-encoded, so decode it with `decodeURIComponent` before using it.

## 73: Why do S3 event notifications sometimes arrive more than once?

S3 delivers events at least once. Duplicates and out-of-order events can happen. Make your handler idempotent, for example by checking whether the work is already done, or by using the object's version ID and ETag as a key in a database.

## 74: How do S3 request rates work per prefix?

S3 scales request rates per prefix. A single prefix supports at least 3,500 PUT, COPY, POST or DELETE requests per second and 5,500 GET or HEAD requests per second. You get more throughput by spreading keys across prefixes, for example with a hash at the start of the key. Modern S3 scales automatically, so you rarely need hashed prefixes unless you hit throttling.

## 75: What is S3 Select, and is it still available?

S3 Select runs a SQL query on one object and returns only the matching rows, which cuts the data transferred. AWS closed S3 Select to new customers in 2024. Existing customers can keep using it. For new projects, use Amazon Athena, Amazon Redshift Spectrum or S3 Object Lambda with a client-side filter. S3 Object Lambda is also closed to new customers, as of November 7, 2025.

## 76: What are S3 Tables?

S3 Tables are a table bucket type for Apache Iceberg tables. S3 manages table maintenance, such as compacting small files and removing old snapshots, to keep queries fast. Engines such as Amazon Athena, Redshift and Spark read them through the Iceberg REST catalog. Use them when you want a managed data lake table format on S3.

## 77: What is S3 Metadata?

S3 Metadata keeps a queryable view of the metadata of objects in a general purpose bucket. It updates continuously and stores the results in managed Apache Iceberg tables. Use it to find objects by size, time, tags or other fields without listing the whole bucket.

## 78: What are S3 Vectors?

S3 Vectors stores and queries vector embeddings in a special bucket type, called a vector bucket. It is generally available since December 2, 2025. It works with services such as Amazon Bedrock Knowledge Bases and Amazon OpenSearch. Use it for lower-cost vector search when you do not need the lowest latency of a dedicated vector database.

## 79: How do you enforce HTTPS and encryption on uploads with a bucket policy?

Deny PutObject requests that do not send an encryption header, and deny requests that are not HTTPS. Use `s3:x-amz-server-side-encryption` in the condition to check the encryption type. Since SSE-S3 is the default, this policy is mostly a guard for SSE-KMS and SSE-C requests.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencryptedUploads",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-app-uploads-example-123/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

## 80: How do you give a CloudFront distribution access to a private bucket?

Use Origin Access Control (OAC). Create an OAC, attach it to the distribution's S3 origin, and add a bucket policy that allows the `cloudfront.amazonaws.com` service principal to call `s3:GetObject` when `AWS:SourceArn` matches the distribution. Keep Block Public Access on. Origin Access Identity (OAI) is the older method. It still works, but AWS recommends OAC for new setups.

## 81: Why does a GetObject request return 403 instead of 404?

Without `s3:ListBucket` permission, S3 returns 403 Forbidden for a missing key so the caller cannot tell which keys exist. With `s3:ListBucket`, a missing key returns 404 NoSuchKey. This is a security feature, so do not expect 404 for every missing object in a private bucket.

## 82: What does the S3 error NoSuchKey mean?

It means the key does not exist in the bucket. The HTTP status is 404. In SDK v3 it arrives as an error named `NoSuchKey`. Check the name with `err.name` or `err.Code`, not only the status code, so you can tell it apart from other errors.

## 83: How do you check whether an object exists without downloading it?

Use HeadObjectCommand. It returns the metadata, the size and the storage class without the body. Catch `NotFound` (HTTP 404) to know the object is missing.

```javascript
import { S3Client, HeadObjectCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

async function objectExists(Bucket, Key) {
  try {
    await client.send(new HeadObjectCommand({ Bucket, Key }));
    return true;
  } catch (err) {
    if (err.name === "NotFound") return false;
    throw err;
  }
}
```

## 84: How do you set Cache-Control and Content-Disposition on upload?

Pass them on PutObjectCommand. `CacheControl` controls browser and CDN caching, and `ContentDisposition` can set the file name a browser uses when it downloads the file. Set these at upload time, because changing them later means copying the object onto itself.

## 85: What is an Access Point, and what is a Multi-Region Access Point?

An Access Point is a named endpoint with its own policy for a bucket. A Multi-Region Access Point is a global endpoint that routes requests to the nearest bucket among several buckets in different regions. It can send traffic to the closest copy, and it can fail over if a bucket becomes unavailable.

## 86: What are the common reasons an upload fails with SignatureDoesNotMatch?

Common causes are a wrong secret key, a clock that is too far off, a changed `Content-Type` or header after signing, a region mismatch in the signing client, and a presigned URL that has expired. Check that the client region matches the bucket region, and that headers sent by the browser match the ones that were signed.

## 87: How do you upload from the browser to S3 with temporary credentials?

Use Amazon Cognito Identity Pools or an STS-based backend to issue short-lived credentials with a policy that allows only one prefix. The browser then signs requests with the SDK. This lets you avoid a backend proxy, but the policy must be tight, because the browser holds the credentials. Presigned URLs are often simpler for one-off uploads.

## 88: What does the Expires header on an object do?

The `Expires` header is an older way to tell caches when an object goes stale. It holds a date, not a number of seconds. Most setups use `Cache-Control: max-age` instead, because it is easier to reason about. Choose one and keep it consistent.

## 89: How do you sync a local folder to S3?

Use the AWS CLI `aws s3 sync` command for most cases. In Node.js, list the local files and upload each one with PutObject or Upload, comparing sizes or checksums to skip unchanged files. Use a concurrency limit so you do not overload the network.

## 90: What is the difference between a bucket policy and an S3 access point policy?

Both are resource policies. A bucket policy covers the whole bucket. An access point policy covers requests that come through that access point. A request through an access point must be allowed by both the access point policy and the bucket policy, and the bucket policy must delegate access to the access point.

## 91: What is a VPC gateway endpoint for S3?

A gateway endpoint lets EC2 or ECS instances in a VPC reach S3 without going through the internet or a NAT gateway. It has no hourly cost. You add a route in the route table, and you can limit it with an endpoint policy. It is a common way to cut NAT costs for S3 traffic.

## 92: How do you monitor S3 request metrics?

Storage Lens gives account-level and bucket-level metrics. CloudWatch gives request metrics such as 4xx and 5xx counts and first byte latency, if you turn on request metrics for the bucket. Server access logs and CloudTrail data events give per-request detail. Each source has its own cost, so choose what you need.

## 93: What are S3 server access logs?

Server access logs record each request to a bucket, such as who asked, the key, the status and the time. The logs are delivered as files to another bucket. They are delivered on a best-effort basis, so use CloudTrail data events when you need guaranteed records.

## 94: How does CloudTrail help with S3?

CloudTrail logs management events by default, such as creating buckets or changing policies. Data events, such as GetObject and PutObject, must be turned on separately, and they cost extra per event. Use them for audits of sensitive buckets.

## 95: How do you rename a bucket?

You cannot rename a bucket. Create a new bucket with the new name, copy the objects over with replication, Batch Operations or a sync script, update the apps to use the new name, then delete the old bucket. Plan for the copy time and for the cost of requests and data transfer.

## 96: What happens when you delete a non-empty bucket?

S3 refuses the request with BucketNotEmpty. You have to delete all objects and all versions first, including delete markers. For buckets with millions of objects, use a lifecycle rule to expire the objects, then delete the bucket once it is empty.

## 97: Why might a bucket policy change not apply right away?

IAM and S3 policy changes take a short time to propagate, usually a few seconds. Test again after a short wait, and check the policy with the IAM policy simulator if the result still looks wrong.

## 98: What is a bucket owner condition?

The expected bucket owner check is a request header, `x-amz-expected-bucket-owner`, that the SDK can send with each request. S3 rejects the request if the bucket belongs to a different account. It helps stop data from going to a bucket in another account by mistake, for example when a bucket name is reused or misspelled in config.

## 99: How do you handle a large number of small objects in S3?

Each request costs money, and small objects make the request cost a bigger share of the total. Bundle small files into larger archives when you can, and use a single prefix layout that matches your read pattern. Check the request count in Storage Lens before you change the layout.

## 100: How do you list all objects with a given prefix in JavaScript?

Use ListObjectsV2Command with a `Prefix`, or use the paginator, which calls the list command again for you until the list is done.

```javascript
import { S3Client, paginateListObjectsV2 } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

async function listKeys(Bucket, Prefix) {
  const keys = [];
  for await (const page of paginateListObjectsV2(
    { client },
    { Bucket, Prefix },
  )) {
    for (const item of page.Contents ?? []) {
      keys.push(item.Key);
    }
  }
  return keys;
}
```

# Advanced Questions (101-150)

## 101: How does S3 achieve strong consistency without a cache invalidation delay?

S3 changed its index and metadata layers in December 2020 so that reads after a successful write return the latest data. You do not need to wait for propagation. Caches, such as CloudFront, still serve stale copies until their TTL ends or you invalidate them, so the strong consistency applies to S3 itself, not to every cache in front of it.

## 102: What happens when two clients write the same key at the same time?

Without conditional writes, the last write wins. With `IfNoneMatch: "*"`, the first write that completes wins, and later attempts get 412 Precondition Failed. S3 can also return 409 Conflict for concurrent writes, and the client should retry the PutObject. For CompleteMultipartUpload, the whole multipart upload has to start again after a 409.

## 103: How would you design a safe multi-writer workflow on S3?

Write each output to a unique key, such as a UUID or a job ID, and use conditional writes for the final pointer. Read the pointer with its ETag, update it with `IfMatch`, and retry on 412. This is optimistic concurrency on top of S3 without an external lock service. For durable locks, use DynamoDB conditional writes instead.

## 104: Explain how S3 handles multipart uploads when a part fails.

Each part is an independent PUT that returns an ETag. A failed part can be retried without resending the other parts. When all parts are uploaded, CompleteMultipartUpload joins them using the part list you pass in, with each part number and ETag. Incomplete uploads still take space and cost money until you abort them, so use a lifecycle rule with `AbortIncompleteMultipartUpload`.

## 105: Why might a multipart upload's ETag differ from the MD5 of the file?

The multipart ETag is the MD5 of the concatenated binary MD5 hashes of each part, followed by a dash and the number of parts. It is not the MD5 of the whole file. Objects encrypted with SSE-KMS also do not have an MD5 ETag. If you need a whole-file checksum, use the full object checksum (for example, CRC64NVME with `FULL_OBJECT` type) and compare it with the value S3 returns.

## 106: How do S3 default checksums and full object checksums differ from composite checksums?

For multipart uploads, a composite checksum combines the checksums of the parts and gives a value with a dash and a part count. A full object checksum is computed over the whole object. Full object checksums with CRC64NVME make it easy to compare the value with a file hash computed locally. The choice depends on the algorithm and how the object was uploaded, so check the checksum type that S3 returns with HeadObject.

## 107: How do you protect against accidental deletes in a production bucket?

Turn on versioning, so deletes add delete markers. Add MFA Delete if the account allows it. Add a bucket policy that denies `s3:DeleteObject` and `s3:DeleteObjectVersion` for most principals. Use Object Lock in compliance mode for records that must not change. Keep backups in another account, and replicate with a replica that the production account cannot delete.

## 108: What is the best way to replicate data across accounts with a protected backup?

Set up cross-account replication into a backup bucket owned by a separate account, with versioning on both sides. Use an IAM role with the minimum permissions that replication needs. In the backup account, apply Object Lock with a retention period and deny deletes by the source account. This gives an independent copy that a compromised production account cannot erase.

## 109: How does replication handle encrypted objects?

Replication of SSE-KMS objects needs extra setup. The replication role must have `kms:Decrypt` on the source key and `kms:Encrypt` on the destination key, and the replication rule must opt in to replicate KMS-encrypted objects. Without this, those objects are skipped and the replication metric shows them as failed.

## 110: How do you monitor replication health?

Use the replication metrics in CloudWatch, which include bytes pending, operations pending and replication latency, when Replication Time Control is on. Batch Replication jobs report their results in a completion report. Check the replication status on each object with HeadObject, which returns PENDING, COMPLETED, FAILED or REPLICA.

## 111: What are the limits of replication?

Replication does not copy objects that were in the bucket before the rule existed, unless you run Batch Replication. It does not copy delete operations unless you enable delete marker replication. It also does not replicate version deletes by a version ID. Lifecycle actions on the source are not replicated either, so each bucket needs its own lifecycle rules.

## 112: How do you design a bucket layout for a high-throughput ingest pipeline?

Use keys that spread load across prefixes, such as a short hash or a random prefix, when a single prefix would exceed about 3,500 writes per second. Write many small objects in parallel, and use multipart upload for large objects. Batch small writes into larger files where the workload allows. Monitor 503 SlowDown responses and back off with jitter.

## 113: What is the SlowDown error, and how should a client handle it?

SlowDown (HTTP 503) means the request rate on a prefix is too high. The SDK retries these automatically with exponential backoff. If you see many retries, check the key layout, reduce the parallel requests, or spread the keys across more prefixes. Do not retry in a tight loop, because that makes the throttling worse.

## 114: How does the S3 client in JavaScript handle retries and timeouts?

SDK v3 uses a retry strategy with exponential backoff and jitter. You can change `maxAttempts` on the client, and you can set a request handler with timeouts. Large uploads need a longer socket timeout. For a slow network, reduce the part size and the queue size in Upload so there are fewer in-flight requests.

```javascript
import { S3Client } from "@aws-sdk/client-s3";
import { NodeHttpHandler } from "@smithy/node-http-handler";

const client = new S3Client({
  region: "eu-central-1",
  maxAttempts: 5,
  requestHandler: new NodeHttpHandler({
    connectionTimeout: 5000,
    socketTimeout: 60000,
  }),
});
```

## 115: What is Express One Zone session-based authorization?

Directory buckets use session tokens. A client calls the CreateSession API to get short-lived session credentials scoped to the bucket. Each data request then uses the session, which cuts the auth overhead per request. The SDK does this for you once the client has permission to call CreateSession, but it adds a round trip when the session expires.

## 116: When would you choose Express One Zone over a standard bucket?

Choose it when latency matters more than availability across zones. Typical uses are model training data, analytics that read the same files many times and temporary data for a job. Do not use it as the only copy of data that you cannot recreate, because the data lives in one Availability Zone. Check the feature list too, because some features of general purpose buckets are not available in directory buckets.

## 117: How does Object Lambda work, and what is its status now?

S3 Object Lambda puts a Lambda function in front of GetObject requests through an Object Lambda access point. The function can change the object before it returns it, for example to redact fields. AWS closed S3 Object Lambda to new customers on November 7, 2025, and it is now in maintenance. Existing customers can keep using it. For new work, use a Lambda function that reads from S3 and returns the transformed data, or a CloudFront function, or an API layer such as API Gateway.

## 118: How does S3 Object Lambda handle the Range header?

S3 Object Lambda can change the response, so range requests and content length are not always what the caller expects. The transformed object can have a different size. The Lambda function must handle the request range itself, and the caller should not assume the Content-Length of the original object.

## 119: What does the consistency model of S3 Lambda event triggers look like?

Event notifications are delivered at least once and can arrive out of order. The event itself is not a copy of the data, so the handler must read the latest object version or check the event's version ID. A handler that reads the object after a delete can get a NoSuchKey error, which the handler should treat as a normal case.

## 120: How do you design an event-driven pipeline on S3 with EventBridge and SQS?

Turn on EventBridge notifications on the bucket. Create an EventBridge rule that matches the Object Created event and the prefix or suffix you need. Send matching events to an SQS queue with a dead-letter queue, and let workers read from the queue. This gives you retries, backpressure and filters without a Lambda per event.

## 121: How do you secure S3 with VPC endpoints and bucket policies together?

Add a VPC endpoint policy that allows access only to your buckets, and add a bucket policy that denies requests unless `aws:sourceVpce` matches your endpoint. This blocks requests from outside the VPC, including requests from your own accounts. Be careful with services that need access from outside the VPC, such as CloudFront or admin tools.

## 122: What are the risks of a public bucket policy with a wildcard principal?

A policy with `Principal: "*"` and no conditions makes objects readable by anyone on the internet. Block Public Access can stop this, but only if it is on. Check the policy with IAM Access Analyzer, which reports buckets that are shared outside your account or organization. Add conditions such as `aws:SourceVpce`, `aws:SourceIp` or a referer to limit who can read.

## 123: How do you restrict uploads to a specific size and type with a presigned POST?

Use the `Conditions` array in createPresignedPost. Add `content-length-range` to cap the size and `starts-with` on `$Content-Type` to limit types. The browser must send the fields exactly as signed. S3 checks the policy and rejects the upload if any condition fails. Because the policy is signed on your side, the browser cannot change it.

## 124: How do you handle file uploads that must be scanned for malware?

Upload to a quarantine prefix with a short-lived presigned URL. Trigger a scan with an event notification and a worker. Only after the scan passes, copy the object to the final prefix. Block direct reads from the quarantine prefix with a bucket policy. Make the copy the only way content reaches users, and use a lifecycle rule to clean up rejected files.

## 125: What is the cost trade-off between SSE-S3 and SSE-KMS?

SSE-S3 has no extra charge. SSE-KMS adds KMS request charges, and each object read or write can call KMS. Bucket keys reduce those calls a lot for busy buckets. SSE-KMS gives key policies, audit logs and revocation, which SSE-S3 does not. Choose SSE-KMS when you need those controls, and measure the KMS request cost before you turn it on for hot data.

## 126: What is the role of the bucket key in SSE-KMS?

A bucket key is a short-lived data key that S3 creates from KMS and reuses for many objects in the bucket. Without it, each object needs its own KMS data key request. With it, the number of KMS calls drops by a large factor. Turning it on does not change the encryption strength for the objects.

## 127: What is DSSE-KMS, and when would you use it?

DSSE-KMS applies two layers of encryption with two KMS keys. It is for regulated workloads that need dual-layer encryption. The extra layer adds some cost and some latency, so use it only when a compliance rule asks for it.

## 128: What is SSE-C, and what are its operational risks?

With SSE-C, the client sends the encryption key with each request, and S3 does not store it. If the client loses the key, the data cannot be read. The key must be sent over HTTPS, and the SDK must compute the key MD5. Recent AWS documentation notes that S3 turns off SSE-C writes for new general purpose buckets by default, so check the current settings before you use it.

## 129: How do you rotate SSE-KMS keys for existing objects?

Automatic key rotation in KMS creates new backing key material, and old data stays readable. To re-encrypt objects under a new KMS key, copy each object onto itself with the new key, or use S3 Batch Operations with a copy job. This is an operation you run on purpose, because the copy creates a new object version if versioning is on.

## 130: How does Object Lock interact with replication?

Object Lock retention settings are replicated only when you turn on the feature for the replica rule. Both buckets need versioning and Object Lock enabled. This keeps a compliance copy locked in the destination, even if the source bucket owner tries to remove the lock.

## 131: How do retention locks affect a privacy deletion request?

An object with a compliance retention period cannot be deleted until the period ends, even for a privacy request. You need to plan for that when you design retention. Keep personal data out of locked buckets when you can, or use a separate bucket for records that must be kept.

## 132: What are the performance differences between HTTP/1.1 and HTTP/2 for S3?

The SDK for JavaScript v3 uses HTTP/1.1 with keep-alive by default in Node.js. Keep-alive reuses TCP connections across requests, which saves TLS handshakes. Set a higher `maxSockets` on the request handler when you send many parallel requests. Measure with real traffic, because the best value depends on the workload.

## 133: How do you tune the SDK for high-throughput downloads?

Reuse one S3Client for the whole process, so connections are pooled. Download in parallel with range requests, and write the chunks in order. Use `maxSockets` in the request handler to raise the number of connections. Keep the part size large enough, typically 8 MiB to 64 MiB, to limit per-request overhead.

## 134: How do you read a large object in ranges?

Pass the `Range` option with a byte range, for example `bytes=0-8388607`. Each range request returns only those bytes. This lets you resume a download or read the header of a file without fetching the whole object. Parallel range reads are a common way to speed up large downloads.

```javascript
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";

const client = new S3Client({ region: "eu-central-1" });

const response = await client.send(
  new GetObjectCommand({
    Bucket: "my-app-uploads-example-123",
    Key: "backups/db.tar.gz",
    Range: "bytes=0-8388607",
  }),
);

const firstChunk = await response.Body.transformToByteArray();
```

## 135: What is S3 Intelligent-Tiering's effect on request costs?

Intelligent-Tiering adds a monitoring fee per object and charges nothing for moving between the Frequent and Infrequent tiers. Moving between the archive tiers also has no per-object fee, but retrieving from the Archive Access or Deep Archive Access tiers costs extra and takes longer. For many small objects, the monitoring fee can outweigh the savings, so compare the total cost first.

## 136: How do you estimate the total cost of an S3 bucket?

Add up storage costs by storage class, request costs (PUT, GET, LIST and LIFECYCLE transitions), data transfer out, and retrieval fees for Glacier and Intelligent-Tiering. Use Storage Lens and Cost Explorer to find which prefixes drive cost. Note that minimum storage duration and minimum billable size can change the cost of small or short-lived objects.

## 137: How do you migrate a large bucket from one region to another?

Create the new bucket in the target region, turn on versioning and set up replication with Batch Replication for existing objects. When the copies are in sync, switch the apps to the new bucket and turn off writes to the old one. Check replication lag with the metrics before the switch, and keep the old bucket until you are sure nothing reads from it.

## 138: What is the difference between a bucket and an access point for cross-account sharing?

A bucket policy can grant another account access to the whole bucket. An access point lets you grant access to one prefix or one set of operations, and you can set a different policy for each access point. Access points keep large buckets easier to share, because each consumer gets its own endpoint and policy.

## 139: How does S3 use the bucket owner enforced setting with cross-account uploads?

With bucket owner enforced, the bucket owner owns all objects, even ones uploaded by other accounts. Uploaders do not need to set `bucket-owner-full-control` ACLs, which were needed before. Older cross-account upload patterns that relied on ACLs need to change to use bucket policies.

## 140: How do you find which IAM principal made a change to a bucket?

CloudTrail management events record bucket policy and configuration changes. Each event includes the principal, the source IP and the request parameters. Use Athena or CloudTrail Lake to query the logs. For object-level reads and writes, you need data events turned on for that bucket.

## 141: What is the S3 Multi-Region Access Point failover behavior?

A Multi-Region Access Point routes requests to the bucket that is nearest and healthy. It can send reads to a replica bucket in another region when the primary is unavailable. Writes need a plan, because replication is asynchronous and writes to a failed region can need a retry. Test the failover in a drill before you rely on it.

## 142: How does S3 handle very large prefixes with many objects?

S3 has no fixed limit on objects per prefix, but list operations get slower as the count grows. Use pagination, and use S3 Inventory or S3 Metadata when you need to query metadata for millions of objects. Avoid designs that list a whole prefix on every request.

## 143: What is the difference between a delete marker and an object with zero bytes?

A delete marker is a version with no data, and S3 creates it when you delete an object in a versioned bucket. It hides the key from a normal GET and LIST. A zero-byte object is a real object with size 0 that GET returns. Lists show the current version of a key, and a delete marker makes the key look deleted.

## 144: How would you design a backup and restore plan for S3 data?

Use versioning, replication to another account or region, and Object Lock for the backup copy. Test the restore path, because restoring from Glacier can take hours. Keep the metadata needed to find the right version, such as a manifest with keys, version IDs and checksums. Write the runbook and rehearse it at least once a year.

## 145: How do you find duplicate objects in a bucket?

Use S3 Inventory with checksums or ETags, then group objects by checksum and size. For full object checksums, use the CRC64NVME value that S3 returns. Delete or link the duplicates after a review, because some copies can be needed for versioning or retention reasons.

## 146: What are the security risks of pre-signed URLs, and how do you reduce them?

Anyone with the URL can use it until it expires, and the URL can leak in logs, referrers and browser history. Keep the expiry short, scope the signer role to the minimum permissions, and avoid signing with long-lived user keys. Use HTTPS only. Include only the fields you need in the signature, so the URL cannot be reused for another key.

## 147: How do you audit S3 access for a regulated workload?

Turn on CloudTrail data events for the buckets that hold regulated data, and send logs to a separate, locked bucket. Use Access Analyzer to find shared resources, Macie to find sensitive data and Config rules to check settings such as encryption and Block Public Access. Review the findings on a schedule.

## 148: How do you move data from S3 to another cloud or on-premises at scale?

Use a job that reads objects with parallel range requests, or use a managed transfer tool that your team already runs. Plan for network bandwidth and time, and check the data transfer out charges for each option. Verify the copy with checksums after the transfer, not only with object counts.

## 149: How do you design S3 for a multi-tenant SaaS application?

Use one bucket with tenant prefixes and IAM or bucket policies that limit each tenant to its prefix, or use one bucket per tenant for strict isolation. Use session tags with policy variables, such as `${aws:PrincipalTag/tenant}`, to scope access. Track usage per tenant with cost allocation tags and Storage Lens prefix metrics.

## 150: What trade-offs would you explain to a team choosing between S3 and a file system for a new product?

S3 scales to any size, has high durability, offers many storage classes and works from any service over HTTPS. It is object storage, so you cannot edit parts of a file in place, and each request has latency. A file system or block volume fits workloads that need POSIX semantics, file locking or low-latency random writes. Many teams use S3 for durable storage and a cache or file system for active work.
