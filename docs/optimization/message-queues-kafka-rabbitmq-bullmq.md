# Message Queues (Kafka, RabbitMQ, BullMQ) Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions about making message queues faster, cheaper to run, and able to scale: 50 easy, 50 moderate and 50 advanced. It covers Apache Kafka 3.x and 4.x with the kafkajs client, RabbitMQ 4.x with the amqplib client, and BullMQ 5.x on Redis. All code examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a message queue and how does it help performance?](#1-what-is-a-message-queue-and-how-does-it-help-performance)
- [2: What is the difference between Kafka, RabbitMQ, and BullMQ in terms of performance?](#2-what-is-the-difference-between-kafka-rabbitmq-and-bullmq-in-terms-of-performance)
- [3: What is throughput in a message queue?](#3-what-is-throughput-in-a-message-queue)
- [4: What is latency in a message queue?](#4-what-is-latency-in-a-message-queue)
- [5: What is a producer and what is a consumer?](#5-what-is-a-producer-and-what-is-a-consumer)
- [6: What does batching mean in a message queue?](#6-what-does-batching-mean-in-a-message-queue)
- [7: How do you send several messages in one call with kafkajs?](#7-how-do-you-send-several-messages-in-one-call-with-kafkajs)
- [8: What is a partition in Kafka?](#8-what-is-a-partition-in-kafka)
- [9: What is consumer lag?](#9-what-is-consumer-lag)
- [10: What is prefetch in RabbitMQ?](#10-what-is-prefetch-in-rabbitmq)
- [11: What is an acknowledgement (ack)?](#11-what-is-an-acknowledgement-ack)
- [12: What happens if a consumer never acknowledges a message?](#12-what-happens-if-a-consumer-never-acknowledges-a-message)
- [13: What is backpressure?](#13-what-is-backpressure)
- [14: What is a retry, and why can retries hurt performance?](#14-what-is-a-retry-and-why-can-retries-hurt-performance)
- [15: What is concurrency in a BullMQ worker?](#15-what-is-concurrency-in-a-bullmq-worker)
- [16: How do you set prefetch in amqplib?](#16-how-do-you-set-prefetch-in-amqplib)
- [17: How do you add a job with retries and backoff in BullMQ?](#17-how-do-you-add-a-job-with-retries-and-backoff-in-bullmq)
- [18: Why does BullMQ depend on Redis for performance?](#18-why-does-bullmq-depend-on-redis-for-performance)
- [19: What is message compression and why does it matter in Kafka?](#19-what-is-message-compression-and-why-does-it-matter-in-kafka)
- [20: What does durable mean for a RabbitMQ queue?](#20-what-does-durable-mean-for-a-rabbitmq-queue)
- [21: What is a dead letter queue?](#21-what-is-a-dead-letter-queue)
- [22: How big should a message be?](#22-how-big-should-a-message-be)
- [23: What is the difference between at-most-once, at-least-once, and exactly-once delivery?](#23-what-is-the-difference-between-at-most-once-at-least-once-and-exactly-once-delivery)
- [24: How does removeOnComplete help BullMQ performance?](#24-how-does-removeoncomplete-help-bullmq-performance)
- [25: What is an idempotent consumer?](#25-what-is-an-idempotent-consumer)
- [26: What does acks mean in a Kafka producer?](#26-what-does-acks-mean-in-a-kafka-producer)
- [27: How does a Kafka consumer group work?](#27-how-does-a-kafka-consumer-group-work)
- [28: Why does RabbitMQ use channels inside a connection?](#28-why-does-rabbitmq-use-channels-inside-a-connection)
- [29: What is a publisher confirm in RabbitMQ?](#29-what-is-a-publisher-confirm-in-rabbitmq)
- [30: What is a BullMQ job?](#30-what-is-a-bullmq-job)
- [31: How does eachBatch work in kafkajs?](#31-how-does-eachbatch-work-in-kafkajs)
- [32: What is a quorum queue in RabbitMQ?](#32-what-is-a-quorum-queue-in-rabbitmq)
- [33: Why do many small messages cost more than fewer large messages?](#33-why-do-many-small-messages-cost-more-than-fewer-large-messages)
- [34: What is a worker process?](#34-what-is-a-worker-process)
- [35: What is the difference between push and pull consumption?](#35-what-is-the-difference-between-push-and-pull-consumption)
- [36: How do you schedule a delayed job in BullMQ?](#36-how-do-you-schedule-a-delayed-job-in-bullmq)
- [37: What is Kafka retention and why does it affect cost?](#37-what-is-kafka-retention-and-why-does-it-affect-cost)
- [38: What is message ordering and does it affect speed?](#38-what-is-message-ordering-and-does-it-affect-speed)
- [39: How do you check the number of waiting messages in a RabbitMQ queue?](#39-how-do-you-check-the-number-of-waiting-messages-in-a-rabbitmq-queue)
- [40: What is a poison message?](#40-what-is-a-poison-message)
- [41: What is a stalled job in BullMQ?](#41-what-is-a-stalled-job-in-bullmq)
- [42: Why should the consumer run close to the broker?](#42-why-should-the-consumer-run-close-to-the-broker)
- [43: What is autoCommit in kafkajs?](#43-what-is-autocommit-in-kafkajs)
- [44: What is a topic in Kafka?](#44-what-is-a-topic-in-kafka)
- [45: What is a fanout exchange in RabbitMQ?](#45-what-is-a-fanout-exchange-in-rabbitmq)
- [46: What is a rate limiter in BullMQ?](#46-what-is-a-rate-limiter-in-bullmq)
- [47: Why should you send references instead of full payloads?](#47-why-should-you-send-references-instead-of-full-payloads)
- [48: What is a connection pool and why reuse connections?](#48-what-is-a-connection-pool-and-why-reuse-connections)
- [49: What is the default concurrency for a BullMQ worker?](#49-what-is-the-default-concurrency-for-a-bullmq-worker)
- [50: What is the difference between scaling up and scaling out a consumer?](#50-what-is-the-difference-between-scaling-up-and-scaling-out-a-consumer)

### Moderate Questions (51-100)

- [51: How do you send messages to several topics in one call with kafkajs?](#51-how-do-you-send-messages-to-several-topics-in-one-call-with-kafkajs)
- [52: How do you batch messages across several send calls in kafkajs?](#52-how-do-you-batch-messages-across-several-send-calls-in-kafkajs)
- [53: What does partitionsConsumedConcurrently do in kafkajs?](#53-what-does-partitionsconsumedconcurrently-do-in-kafkajs)
- [54: How do the fetch size settings affect a kafkajs consumer?](#54-how-do-the-fetch-size-settings-affect-a-kafkajs-consumer)
- [55: What is a consumer rebalance and why does it slow throughput?](#55-what-is-a-consumer-rebalance-and-why-does-it-slow-throughput)
- [56: How do you tell if a Kafka consumer group is falling behind?](#56-how-do-you-tell-if-a-kafka-consumer-group-is-falling-behind)
- [57: What does an idempotent producer do in Kafka?](#57-what-does-an-idempotent-producer-do-in-kafka)
- [58: What is the cost of a publisher confirm in RabbitMQ, and how do you reduce it?](#58-what-is-the-cost-of-a-publisher-confirm-in-rabbitmq-and-how-do-you-reduce-it)
- [59: What does a false return from channel.publish tell you in amqplib?](#59-what-does-a-false-return-from-channelpublish-tell-you-in-amqplib)
- [60: How do you pick a good prefetch value in RabbitMQ?](#60-how-do-you-pick-a-good-prefetch-value-in-rabbitmq)
- [61: Should you use one channel or many channels for consuming in RabbitMQ?](#61-should-you-use-one-channel-or-many-channels-for-consuming-in-rabbitmq)
- [62: How do you limit the length of a RabbitMQ queue?](#62-how-do-you-limit-the-length-of-a-rabbitmq-queue)
- [63: What are classic and quorum queues for speed?](#63-what-are-classic-and-quorum-queues-for-speed)
- [64: How do you keep a BullMQ queue from using too much Redis memory?](#64-how-do-you-keep-a-bullmq-queue-from-using-too-much-redis-memory)
- [65: What is lockDuration in BullMQ and how does it affect long jobs?](#65-what-is-lockduration-in-bullmq-and-how-does-it-affect-long-jobs)
- [66: What is the role of maxStalledCount and stalledInterval in BullMQ?](#66-what-is-the-role-of-maxstalledcount-and-stalledinterval-in-bullmq)
- [67: Why must Redis use the noeviction policy for BullMQ?](#67-why-must-redis-use-the-noeviction-policy-for-bullmq)
- [68: What is the cost of QueueEvents in BullMQ?](#68-what-is-the-cost-of-queueevents-in-bullmq)
- [69: How does addBulk help BullMQ throughput?](#69-how-does-addbulk-help-bullmq-throughput)
- [70: How do you scale a BullMQ queue across machines?](#70-how-do-you-scale-a-bullmq-queue-across-machines)
- [71: How does BullMQ handle backoff, and when should you use a fixed delay?](#71-how-does-bullmq-handle-backoff-and-when-should-you-use-a-fixed-delay)
- [72: How do BullMQ flows (parent and child jobs) affect performance?](#72-how-do-bullmq-flows-parent-and-child-jobs-affect-performance)
- [73: What is batching in BullMQ, and how do you do it without Pro?](#73-what-is-batching-in-bullmq-and-how-do-you-do-it-without-pro)
- [74: What happens when a Kafka topic has more data on one partition than the others?](#74-what-happens-when-a-kafka-topic-has-more-data-on-one-partition-than-the-others)
- [75: How do you choose the number of partitions for a Kafka topic?](#75-how-do-you-choose-the-number-of-partitions-for-a-kafka-topic)
- [76: What is the difference between a retry topic and a delay in the same topic?](#76-what-is-the-difference-between-a-retry-topic-and-a-delay-in-the-same-topic)
- [77: How do you delay messages in RabbitMQ without blocking the queue?](#77-how-do-you-delay-messages-in-rabbitmq-without-blocking-the-queue)
- [78: How do you acknowledge many messages at once in amqplib?](#78-how-do-you-acknowledge-many-messages-at-once-in-amqplib)
- [79: What is the cost of nacking and requeuing a message?](#79-what-is-the-cost-of-nacking-and-requeuing-a-message)
- [80: How do you measure end-to-end latency of a queue?](#80-how-do-you-measure-end-to-end-latency-of-a-queue)
- [81: How do you compare the compression codecs in kafkajs?](#81-how-do-you-compare-the-compression-codecs-in-kafkajs)
- [82: What does consumer.pause and consumer.resume do in kafkajs?](#82-what-does-consumerpause-and-consumerresume-do-in-kafkajs)
- [83: What is the difference between consumer concurrency and more consumer processes?](#83-what-is-the-difference-between-consumer-concurrency-and-more-consumer-processes)
- [84: How do you handle CPU-heavy work inside a queue consumer?](#84-how-do-you-handle-cpu-heavy-work-inside-a-queue-consumer)
- [85: How do you make the database writes from a consumer faster?](#85-how-do-you-make-the-database-writes-from-a-consumer-faster)
- [86: Why should a consumer cache reference data?](#86-why-should-a-consumer-cache-reference-data)
- [87: How do you shut down a worker without losing throughput or work?](#87-how-do-you-shut-down-a-worker-without-losing-throughput-or-work)
- [88: What metrics should you watch for a message queue?](#88-what-metrics-should-you-watch-for-a-message-queue)
- [89: How do you load test a message queue?](#89-how-do-you-load-test-a-message-queue)
- [90: What is the difference between a RabbitMQ and a Kafka choice for high throughput?](#90-what-is-the-difference-between-a-rabbitmq-and-a-kafka-choice-for-high-throughput)
- [91: How do you choose between BullMQ and Kafka for a background job system?](#91-how-do-you-choose-between-bullmq-and-kafka-for-a-background-job-system)
- [92: How do priorities affect performance in BullMQ?](#92-how-do-priorities-affect-performance-in-bullmq)
- [93: Why do message headers matter for performance?](#93-why-do-message-headers-matter-for-performance)
- [94: What is the cost of JSON parsing in a consumer?](#94-what-is-the-cost-of-json-parsing-in-a-consumer)
- [95: How do you keep a queue from growing without limit when consumers are down?](#95-how-do-you-keep-a-queue-from-growing-without-limit-when-consumers-are-down)
- [96: What is message TTL in RabbitMQ and how does it help?](#96-what-is-message-ttl-in-rabbitmq-and-how-does-it-help)
- [97: How do you use the Kafka consumer's heartbeat to avoid rebalances?](#97-how-do-you-use-the-kafka-consumers-heartbeat-to-avoid-rebalances)
- [98: What is a poison message in a batch and how do you handle it efficiently?](#98-what-is-a-poison-message-in-a-batch-and-how-do-you-handle-it-efficiently)
- [99: Why use a queue delay instead of sleeping in the worker?](#99-why-use-a-queue-delay-instead-of-sleeping-in-the-worker)
- [100: What is a simple rule for tuning a queue's speed?](#100-what-is-a-simple-rule-for-tuning-a-queues-speed)

### Advanced Questions (101-150)

- [101: Why is Kafka fast on ordinary disks?](#101-why-is-kafka-fast-on-ordinary-disks)
- [102: How do replication factor and min.insync.replicas affect cost and speed?](#102-how-do-replication-factor-and-mininsyncreplicas-affect-cost-and-speed)
- [103: How does batch size affect latency in Kafka producers?](#103-how-does-batch-size-affect-latency-in-kafka-producers)
- [104: What is the cost of log compaction?](#104-what-is-the-cost-of-log-compaction)
- [105: What changed with KRaft in Kafka 4.0?](#105-what-changed-with-kraft-in-kafka-40)
- [106: What is tiered storage in Kafka and why does it matter for cost?](#106-what-is-tiered-storage-in-kafka-and-why-does-it-matter-for-cost)
- [107: What is a rebalance protocol and why does the protocol matter?](#107-what-is-a-rebalance-protocol-and-why-does-the-protocol-matter)
- [108: What does exactly-once mean in Kafka, and what does it cost?](#108-what-does-exactly-once-mean-in-kafka-and-what-does-it-cost)
- [109: Why do multiple consumer groups on the same topic cost more?](#109-why-do-multiple-consumer-groups-on-the-same-topic-cost-more)
- [110: How does partition leadership affect throughput?](#110-how-does-partition-leadership-affect-throughput)
- [111: How does RabbitMQ handle throughput for a single queue?](#111-how-does-rabbitmq-handle-throughput-for-a-single-queue)
- [112: What are RabbitMQ streams and when should you use them?](#112-what-are-rabbitmq-streams-and-when-should-you-use-them)
- [113: How does RabbitMQ memory and disk alarms affect publishers?](#113-how-does-rabbitmq-memory-and-disk-alarms-affect-publishers)
- [114: How does credit-based flow control in RabbitMQ work?](#114-how-does-credit-based-flow-control-in-rabbitmq-work)
- [115: Why are quorum queues slower to publish than classic queues?](#115-why-are-quorum-queues-slower-to-publish-than-classic-queues)
- [116: What happens when a Node.js consumer ignores prefetch in amqplib?](#116-what-happens-when-a-nodejs-consumer-ignores-prefetch-in-amqplib)
- [117: How does a Node.js socket's backpressure relate to a message queue client?](#117-how-does-a-nodejs-sockets-backpressure-relate-to-a-message-queue-client)
- [118: What is the transactional outbox pattern, and what does it cost?](#118-what-is-the-transactional-outbox-pattern-and-what-does-it-cost)
- [119: Polling versus change data capture for an outbox relay: which is faster?](#119-polling-versus-change-data-capture-for-an-outbox-relay-which-is-faster)
- [120: How do you size the number of consumers with Little's Law?](#120-how-do-you-size-the-number-of-consumers-with-littles-law)
- [121: How does retry storm happen, and how do you prevent it?](#121-how-does-retry-storm-happen-and-how-do-you-prevent-it)
- [122: How do you pause a Kafka consumer when a downstream service is down?](#122-how-do-you-pause-a-kafka-consumer-when-a-downstream-service-is-down)
- [123: How do you protect a database from a flood of queue consumers?](#123-how-do-you-protect-a-database-from-a-flood-of-queue-consumers)
- [124: What is a hot key problem in a queue system, and how do you spread the load?](#124-what-is-a-hot-key-problem-in-a-queue-system-and-how-do-you-spread-the-load)
- [125: How does a slow message in a partition affect the rest of the partition?](#125-how-does-a-slow-message-in-a-partition-affect-the-rest-of-the-partition)
- [126: How does BullMQ use Redis for locks, and what does that cost at scale?](#126-how-does-bullmq-use-redis-for-locks-and-what-does-that-cost-at-scale)
- [127: What should you know about Redis Cluster and BullMQ?](#127-what-should-you-know-about-redis-cluster-and-bullmq)
- [128: How do Redis persistence settings affect BullMQ durability and speed?](#128-how-do-redis-persistence-settings-affect-bullmq-durability-and-speed)
- [129: How do you find Redis memory growth in a BullMQ setup?](#129-how-do-you-find-redis-memory-growth-in-a-bullmq-setup)
- [130: How does Node.js event loop lag affect queue workers?](#130-how-does-nodejs-event-loop-lag-affect-queue-workers)
- [131: How does message format affect the cost of a consumer?](#131-how-does-message-format-affect-the-cost-of-a-consumer)
- [132: How does a schema registry affect message throughput?](#132-how-does-a-schema-registry-affect-message-throughput)
- [133: How do you cut cross-zone cost for a Kafka cluster in the cloud?](#133-how-do-you-cut-cross-zone-cost-for-a-kafka-cluster-in-the-cloud)
- [134: How do you handle multi-region replication for queues?](#134-how-do-you-handle-multi-region-replication-for-queues)
- [135: What are common causes of high CPU in a Kafka or RabbitMQ consumer?](#135-what-are-common-causes-of-high-cpu-in-a-kafka-or-rabbitmq-consumer)
- [136: Why is logging every message slow, and what should you do instead?](#136-why-is-logging-every-message-slow-and-what-should-you-do-instead)
- [137: How do you use KEDA to scale consumers?](#137-how-do-you-use-keda-to-scale-consumers)
- [138: How do you capacity plan a queue system?](#138-how-do-you-capacity-plan-a-queue-system)
- [139: How does a burst of traffic get absorbed by a queue, and when does it fail?](#139-how-does-a-burst-of-traffic-get-absorbed-by-a-queue-and-when-does-it-fail)
- [140: How do you find which consumer step is the slowest?](#140-how-do-you-find-which-consumer-step-is-the-slowest)
- [141: A Kafka consumer group's lag grows only at night. How do you start the investigation?](#141-a-kafka-consumer-groups-lag-grows-only-at-night-how-do-you-start-the-investigation)
- [142: RabbitMQ publishers suddenly block. What do you check first?](#142-rabbitmq-publishers-suddenly-block-what-do-you-check-first)
- [143: Redis memory for a BullMQ queue keeps growing. How do you debug it?](#143-redis-memory-for-a-bullmq-queue-keeps-growing-how-do-you-debug-it)
- [144: After a deploy, a Kafka group keeps rebalancing. What causes this, and how do you fix it?](#144-after-a-deploy-a-kafka-group-keeps-rebalancing-what-causes-this-and-how-do-you-fix-it)
- [145: CPU is at 100 percent but the queue consumer processes few messages. What do you look for?](#145-cpu-is-at-100-percent-but-the-queue-consumer-processes-few-messages-what-do-you-look-for)
- [146: Duplicate processing after retries overloads the system. How do you fix it?](#146-duplicate-processing-after-retries-overloads-the-system-how-do-you-fix-it)
- [147: How do you choose a batch size that meets a latency target?](#147-how-do-you-choose-a-batch-size-that-meets-a-latency-target)
- [148: How does the cost of a message change with volume?](#148-how-does-the-cost-of-a-message-change-with-volume)
- [149: What is the risk of using a queue as a database?](#149-what-is-the-risk-of-using-a-queue-as-a-database)
- [150: How would you review a message queue setup for performance before a launch?](#150-how-would-you-review-a-message-queue-setup-for-performance-before-a-launch)

---

# Easy Questions (1-50)

## 1: What is a message queue and how does it help performance?

A message queue holds work items sent by one part of a system until another part is ready to handle them. The web request that creates the work can return right away, and a worker processes the job later. This keeps slow tasks such as sending email, resizing images, or calling a third-party API out of the request path, so users wait less and the server can handle more requests per second.

## 2: What is the difference between Kafka, RabbitMQ, and BullMQ in terms of performance?

Kafka is a distributed log. It writes messages to disk in order and is built for very high throughput and replay. RabbitMQ is a broker that routes messages through exchanges into queues and is good at low-latency delivery and flexible routing. BullMQ stores jobs in Redis and fits background jobs in a Node.js app. Redis keeps everything in memory, so it is fast, but the data size is limited by RAM.

## 3: What is throughput in a message queue?

Throughput is the number of messages the system can produce, move, or process in a given time, usually written as messages per second or megabytes per second. You raise throughput by sending messages in batches, running more consumers, using more partitions or queues, and compressing payloads. Throughput and latency are different measures, so check both.

## 4: What is latency in a message queue?

Latency is the time from when a producer sends a message to when a consumer finishes handling it. It has several parts: the network trip to the broker, time spent waiting in the queue, and processing time. A queue can have high throughput and still have high latency if messages wait a long time before a consumer picks them up.

## 5: What is a producer and what is a consumer?

A producer is the code that sends messages to a queue or topic. A consumer is the code that reads and handles those messages. In kafkajs, you create a producer with `kafka.producer()` and a consumer with `kafka.consumer({ groupId })`. In amqplib, both use a channel from the same connection.

## 6: What does batching mean in a message queue?

Batching means sending or handling several messages in one network call or one database write, instead of one at a time. Each network round trip costs time, so grouping messages cuts overhead and usually raises throughput a lot. The trade-off is a little more latency, because a message may wait for the batch to fill up.

## 7: How do you send several messages in one call with kafkajs?

Pass an array of messages to `producer.send()`. Kafka groups them into batches by partition and sends them together.

```javascript
const { Kafka } = require("kafkajs");

const kafka = new Kafka({
  clientId: "orders-api",
  brokers: ["localhost:9092"],
});
const producer = kafka.producer();

async function sendOrders(orders) {
  await producer.connect();
  await producer.send({
    topic: "orders",
    messages: orders.map((order) => ({
      key: String(order.customerId),
      value: JSON.stringify(order),
    })),
  });
}
```

Avoid calling `send()` once per message in a loop, because each call adds a network round trip.

## 8: What is a partition in Kafka?

A partition is one ordered, append-only log inside a topic. A topic with 6 partitions can be read by up to 6 consumers in the same consumer group at the same time. More partitions allow more parallel work, but each partition adds some load on brokers and makes leader election slower, so do not create many more partitions than you need.

## 9: What is consumer lag?

Consumer lag is the gap between the newest offset in a partition and the last offset the consumer group has committed. A growing lag means consumers are slower than producers. It is the main signal that you need more consumers, faster processing, or bigger batches.

## 10: What is prefetch in RabbitMQ?

Prefetch sets how many unacknowledged messages RabbitMQ can send to one consumer at a time. Without a limit, a fast broker can push thousands of messages to one slow consumer and fill its memory. A small prefetch value keeps work spread evenly across consumers.

## 11: What is an acknowledgement (ack)?

An ack is a signal from the consumer to the broker that a message was handled successfully, so the broker can remove it. In RabbitMQ, you call `channel.ack(message)`. In Kafka, the consumer commits an offset instead. In BullMQ, a job is marked complete when the worker function resolves.

## 12: What happens if a consumer never acknowledges a message?

In RabbitMQ, the message stays unacknowledged and counts against the consumer's prefetch limit. If the consumer keeps running, it stops getting new messages, and the queue grows. If the connection closes, RabbitMQ requeues the message for another consumer. A consumer that holds messages without acking can slow the whole system without any error.

## 13: What is backpressure?

Backpressure is the way a slow consumer or a full queue tells the producer to slow down. Without it, the producer keeps adding messages, memory and disk usage rise, and the system can crash. Common tools are limits on prefetch, bounded concurrency, and checking whether a send call returns false.

## 14: What is a retry, and why can retries hurt performance?

A retry runs a failed job again. Retries help with temporary errors such as a timeout. But if many jobs fail at once and all retry right away, they flood the downstream service and make the outage worse. Use a delay between attempts, such as exponential backoff, and cap the number of attempts.

## 15: What is concurrency in a BullMQ worker?

Concurrency is the number of jobs a single worker processes at the same time in one Node.js process. It is set with the `concurrency` option. The default is 1. Raising it helps when jobs spend most of their time waiting for I/O, such as network calls, and hurts when jobs are CPU-heavy because Node.js runs JavaScript on one thread.

```javascript
const { Worker } = require("bullmq");

const worker = new Worker(
  "emails",
  async (job) => {
    await sendEmail(job.data);
  },
  {
    connection: { host: "localhost", port: 6379, maxRetriesPerRequest: null },
    concurrency: 10,
  },
);
```

## 16: How do you set prefetch in amqplib?

Call `channel.prefetch(count)` before you start consuming. The limit applies to each consumer on that channel.

```javascript
const amqp = require("amqplib");

async function startWorker() {
  const connection = await amqp.connect("amqp://localhost");
  const channel = await connection.createChannel();
  await channel.assertQueue("thumbnails", { durable: true });
  channel.prefetch(10);

  channel.consume("thumbnails", async (msg) => {
    if (!msg) return;
    await makeThumbnail(JSON.parse(msg.content.toString()));
    channel.ack(msg);
  });
}
```

## 17: How do you add a job with retries and backoff in BullMQ?

Pass `attempts` and `backoff` in the job options when you call `queue.add()`. The exponential backoff waits longer after each failed try, which gives the downstream service time to recover.

```javascript
const { Queue } = require("bullmq");

const connection = {
  host: "localhost",
  port: 6379,
  maxRetriesPerRequest: null,
};
const queue = new Queue("emails", { connection });

await queue.add(
  "welcome",
  { userId: 42 },
  {
    attempts: 5,
    backoff: { type: "exponential", delay: 1000 },
  },
);
```

## 18: Why does BullMQ depend on Redis for performance?

BullMQ keeps job state, queues, and locks in Redis. Redis operations are fast, often under a millisecond on a local network, so throughput can be high. But every job adds several Redis commands, so the Redis server and its network link can become the bottleneck. Keep Redis close to the workers and watch its CPU and memory.

## 19: What is message compression and why does it matter in Kafka?

Compression makes the batch smaller before it goes over the network and onto disk. Less data means less network use, less disk I/O, and lower cloud costs. kafkajs supports GZIP out of the box. Snappy and LZ4 need an extra codec package to be registered. Compression works best on large batches, because small messages compress poorly.

```javascript
const { Kafka, CompressionTypes } = require("kafkajs");

const kafka = new Kafka({ clientId: "metrics", brokers: ["localhost:9092"] });
const producer = kafka.producer();

await producer.send({
  topic: "metrics",
  compression: CompressionTypes.GZIP,
  messages: [{ value: JSON.stringify({ cpu: 0.42 }) }],
});
```

## 20: What does durable mean for a RabbitMQ queue?

A durable queue is saved to disk, so its definition survives a broker restart. Messages also need the persistent flag to survive a restart. Durable and persistent writes make each message slower to store, so use them for work you cannot afford to lose, not for every message.

## 21: What is a dead letter queue?

A dead letter queue is a place where messages go when they cannot be processed, for example after too many failed attempts or after being rejected. It keeps bad messages from blocking the main queue. Watching the dead letter queue size also tells you when something in the consumer is broken.

## 22: How big should a message be?

Small messages are better. Brokers and clients handle many small messages more efficiently, and large messages use more memory and network. A common rule is to keep messages under a few hundred kilobytes. For large files, store the file in object storage and send only its address in the message.

## 23: What is the difference between at-most-once, at-least-once, and exactly-once delivery?

At-most-once means a message is delivered zero or one times, so it can be lost but never repeated. At-least-once means it is delivered one or more times, so it is never lost but may repeat. Exactly-once means each message has one visible effect. Most systems use at-least-once because it is cheaper and simpler, and they handle duplicates in the consumer.

## 24: How does removeOnComplete help BullMQ performance?

Every finished job stays in Redis unless you remove it. Thousands of completed jobs use memory and slow down some Redis queries. Setting `removeOnComplete` keeps only the newest jobs or drops them after a time.

```javascript
await queue.add(
  "report",
  { id: 1 },
  {
    removeOnComplete: { count: 1000 },
    removeOnFail: { age: 7 * 24 * 3600 },
  },
);
```

The `age` value is in seconds.

## 25: What is an idempotent consumer?

An idempotent consumer gives the same result when it handles the same message twice. This matters because at-least-once delivery can send duplicates. A common way to do this is to store the message ID in a database table with a unique key and skip the work if the ID already exists. The check costs one extra write, but it avoids double charges or double emails.

## 26: What does acks mean in a Kafka producer?

The `acks` setting controls how many brokers must confirm a write before the producer treats it as sent. `0` does not wait for any confirmation and is the fastest but can lose data. `1` waits for the leader only. `-1` (called "all" in the Kafka docs) waits for all in-sync replicas. kafkajs uses `-1` by default. Lower values are faster, but they risk data loss if a broker fails.

## 27: How does a Kafka consumer group work?

A consumer group is a set of consumers that share a topic's partitions. Each partition goes to only one consumer in the group at a time, so the group reads the topic in parallel without duplicates inside the group. Adding consumers to the group spreads the partitions out. Two different groups each get their own full copy of the messages.

## 28: Why does RabbitMQ use channels inside a connection?

Opening a TCP connection is slow and uses resources. A channel is a light virtual connection inside one TCP connection. Your app should open one connection per process and create several channels on it, rather than opening a new connection for each task.

## 29: What is a publisher confirm in RabbitMQ?

A publisher confirm is a signal from the broker that it has received and stored a message. The producer uses a confirm channel to know when a message is safe. Without confirms, a message can be lost with no error. With confirms, you pay some latency, but you can send many messages before waiting, which keeps throughput high.

```javascript
const amqp = require("amqplib");

const connection = await amqp.connect("amqp://localhost");
const channel = await connection.createConfirmChannel();
await channel.assertQueue("invoices", { durable: true });

channel.sendToQueue(
  "invoices",
  Buffer.from('{"id":1}'),
  { persistent: true },
  (err) => {
    if (err) console.error("message was not confirmed", err);
  },
);
```

## 30: What is a BullMQ job?

A job is one unit of work stored in Redis. It has a name, a data payload, options such as attempts and delay, and a state such as waiting, active, completed, or failed. Workers pick up waiting jobs and move them through these states.

## 31: How does eachBatch work in kafkajs?

`eachBatch` lets your handler receive a whole batch of messages from one partition at a time. You process the batch in one go, such as one bulk database insert, and then resolve the offsets you finished. This is much faster than handling one message at a time when the work has a fixed cost per call.

```javascript
await consumer.run({
  eachBatch: async ({ batch, resolveOffset, heartbeat }) => {
    const rows = batch.messages.map((m) => JSON.parse(m.value.toString()));
    await insertRows(rows);

    for (const message of batch.messages) {
      resolveOffset(message.offset);
      await heartbeat();
    }
  },
});
```

## 32: What is a quorum queue in RabbitMQ?

A quorum queue is a replicated, durable queue based on the Raft consensus algorithm. It is the recommended queue type for data you care about. It is slower than a classic queue for very small messages, but it keeps data safe when a node fails. Declare one with the `x-queue-type` argument.

```javascript
await channel.assertQueue("payments", {
  durable: true,
  arguments: { "x-queue-type": "quorum" },
});
```

## 33: Why do many small messages cost more than fewer large messages?

Each message has fixed overhead: headers, broker bookkeeping, one acknowledgement, and sometimes one database write. A million tiny messages can use much more CPU and network than the same data sent as ten thousand batches. Combine small events into batches on the producer side when latency allows.

## 34: What is a worker process?

A worker process is a separate running program, often a copy of the same Node.js app, that only consumes jobs or messages. Separating workers from the web server means slow jobs cannot slow down HTTP responses. You can scale workers up or down based on queue length without touching the web tier.

## 35: What is the difference between push and pull consumption?

RabbitMQ pushes messages to consumers as soon as they are available, limited by prefetch. Kafka consumers pull messages from the broker at their own pace. Pull lets a consumer control its own load and read large batches, which helps with throughput. Push gives low latency for each single message.

## 36: How do you schedule a delayed job in BullMQ?

Use the `delay` option, in milliseconds, when you add the job. The job stays out of the waiting list until the delay passes. Delayed jobs are stored in Redis like any other job, so a very large number of them uses memory.

```javascript
await queue.add("reminder", { userId: 7 }, { delay: 60 * 60 * 1000 });
```

## 37: What is Kafka retention and why does it affect cost?

Retention is how long or how many bytes Kafka keeps messages in a topic, whether or not consumers have read them. Longer retention means more disk space and more data on the brokers to copy and back up. Set retention to the time you actually need for replay or recovery, and use a shorter time for high-volume topics.

## 38: What is message ordering and does it affect speed?

Kafka keeps order within a partition, not across the whole topic. RabbitMQ keeps order within one queue when there is one consumer. Strict ordering limits parallelism, because only one consumer can safely handle one ordered stream at a time. Use a key to group related messages into the same partition, and accept order only where it matters.

## 39: How do you check the number of waiting messages in a RabbitMQ queue?

Call `channel.checkQueue(name)`. It returns the queue's `messageCount`, which is the number of messages ready to be delivered, and `consumerCount`. Poll this value to decide when to scale workers. Note that a failed `checkQueue` closes the channel, so use a separate channel for monitoring.

```javascript
const { messageCount, consumerCount } = await channel.checkQueue("thumbnails");
console.log({ messageCount, consumerCount });
```

## 40: What is a poison message?

A poison message is one that always fails when processed, for example because the JSON is broken or the data breaks a rule. Without protection, it is retried forever and blocks or slows the consumer. Limit the retry count and send the message to a dead letter queue after the limit.

## 41: What is a stalled job in BullMQ?

A stalled job is an active job whose worker stopped renewing its lock, usually because the process crashed or the event loop was blocked too long. BullMQ detects stalled jobs and moves them back to the waiting list so another worker can run them. Long CPU-heavy work in the same process as a worker can cause stalls.

## 42: Why should the consumer run close to the broker?

Every round trip between the consumer and the broker adds latency. If the consumer runs in another region or a distant data center, each fetch, ack, or commit waits for the network. Put workers in the same region and availability zone as the broker when you can.

## 43: What is autoCommit in kafkajs?

When `autoCommit` is true, the consumer commits offsets on a timer, which the `autoCommitInterval` option sets, or after a set number of messages with `autoCommitThreshold`. Frequent commits add broker load, and rare commits mean more messages get processed again after a crash. Tune these values to match your duplicate tolerance.

## 44: What is a topic in Kafka?

A topic is a named stream of messages split into partitions. Producers write to a topic, and consumer groups read from it. Unlike a RabbitMQ queue, messages in a topic are not removed when read. Other groups can read them again, and the data stays until retention ends.

## 45: What is a fanout exchange in RabbitMQ?

A fanout exchange copies each message it receives to every queue bound to it. It is the simplest way to send one event to many consumers. Each extra queue adds a copy of the message, so the cost grows with the number of bound queues. Only bind the queues that really need the data.

## 46: What is a rate limiter in BullMQ?

A rate limiter caps how many jobs a worker starts in a time window, for example 100 jobs per second. You set it with the `limiter` option on the worker. It protects a downstream API from being overloaded and helps you stay within a vendor's rate limits.

```javascript
const worker = new Worker("sync", processSync, {
  connection,
  limiter: { max: 100, duration: 1000 },
});
```

## 47: Why should you send references instead of full payloads?

Large payloads slow down the broker, the network, and the consumer. If a message points to data stored elsewhere, such as an object storage key or a database row ID, the message stays small. The consumer reads the data it needs when it is ready. This also reduces the cost of replaying old messages.

## 48: What is a connection pool and why reuse connections?

A connection pool keeps a set of open connections ready to use. Creating a new TCP and TLS connection to a broker or database takes time and CPU on both ends. Reuse one connection per process, or use a pool when the client library supports it. Opening and closing connections for every message is a common cause of slow queues.

## 49: What is the default concurrency for a BullMQ worker?

The default concurrency is 1, so one worker process handles one job at a time unless you set `concurrency`. Raising it is the simplest way to speed up I/O-bound jobs. Check that your Redis connection and downstream services can handle the extra load before you raise it.

## 50: What is the difference between scaling up and scaling out a consumer?

Scaling up means giving one consumer more CPU, memory, or concurrency. Scaling out means running more consumer processes or machines. Scaling out works better for queues because it adds capacity without limits from one machine. In Kafka, scaling out is capped by the number of partitions, so plan partitions ahead of time.

# Moderate Questions (51-100)

## 51: How do you send messages to several topics in one call with kafkajs?

Use `producer.sendBatch()` with a `topicMessages` array. Each entry names a topic and its messages. kafkajs groups the records by broker and sends them together, which saves round trips when one service writes to many topics.

```javascript
await producer.sendBatch({
  topicMessages: [
    { topic: "orders", messages: [{ value: '{"id":1}' }] },
    { topic: "audit", messages: [{ value: '{"event":"created"}' }] },
  ],
});
```

## 52: How do you batch messages across several send calls in kafkajs?

kafkajs batches only inside one `send()` or `sendBatch()` call. If your producer gets one event at a time, put events in an in-memory buffer and flush it every few milliseconds or when it reaches a size limit. Wait for the flush to finish before you shut down, so buffered messages are not lost.

```javascript
const buffer = [];
let timer = null;

function publish(event) {
  buffer.push({ value: JSON.stringify(event) });
  if (buffer.length >= 500) return flush();
  if (!timer) timer = setTimeout(flush, 20);
}

async function flush() {
  clearTimeout(timer);
  timer = null;
  const messages = buffer.splice(0);
  if (messages.length) await producer.send({ topic: "events", messages });
}
```

## 53: What does partitionsConsumedConcurrently do in kafkajs?

It sets how many partitions a single consumer processes at the same time. The default is 1. Raising it lets one process use more CPU and I/O while keeping order inside each partition. It is a cheaper way to go faster than starting more processes when the consumer has spare resources.

```javascript
await consumer.run({
  partitionsConsumedConcurrently: 4,
  eachMessage: async ({ message }) => {
    await handle(message);
  },
});
```

## 54: How do the fetch size settings affect a kafkajs consumer?

Fetch settings control how much data the consumer asks for per request. A small size means many requests and more round trips. A very large size means more memory per fetch and slower first results. Tune the consumer's `maxBytesPerPartition` and `maxWaitTimeInMs` options against your message size and processing speed, and measure the result under real load.

## 55: What is a consumer rebalance and why does it slow throughput?

A rebalance happens when consumers join or leave a group, and Kafka reassigns partitions among the members. While it runs, the group stops consuming. Frequent rebalances, caused by slow processing that misses heartbeats or by unstable pods, can stall the whole group. Keep per-message work short, send heartbeats while processing big batches, and avoid scaling up and down in tight loops.

## 56: How do you tell if a Kafka consumer group is falling behind?

Compare the latest offset of each partition with the committed offset of the group. kafkajs provides `admin.fetchTopicOffsets()`, whose `high` field is the latest offset, and `admin.fetchOffsets()` for the group's committed offsets. The difference per partition is the lag. Offsets come back as strings, so convert them before you subtract.

```javascript
const admin = kafka.admin();
await admin.connect();

const latest = await admin.fetchTopicOffsets("orders");
const [group] = await admin.fetchOffsets({
  groupId: "orders-workers",
  topics: ["orders"],
});

const committedByPartition = new Map(
  group.partitions.map((p) => [p.partition, BigInt(p.offset)]),
);

for (const p of latest) {
  const lag = BigInt(p.high) - (committedByPartition.get(p.partition) ?? 0n);
  console.log(`partition ${p.partition} lag ${lag}`);
}
await admin.disconnect();
```

## 57: What does an idempotent producer do in Kafka?

An idempotent producer attaches a sequence number to each batch, so the broker drops duplicates that come from producer retries. It prevents duplicates within one producer session. It adds a small cost in latency and requires a few broker settings. In kafkajs, turn it on with the `idempotent` producer option.

## 58: What is the cost of a publisher confirm in RabbitMQ, and how do you reduce it?

Waiting for a confirm on every message stops the producer for one round trip each time. To reduce the wait, send a group of messages first and then call `waitForConfirms()`. This keeps many messages in flight at once.

```javascript
const channel = await connection.createConfirmChannel();

for (const job of jobs) {
  channel.sendToQueue("exports", Buffer.from(JSON.stringify(job)), {
    persistent: true,
  });
}
await channel.waitForConfirms();
```

Note that `waitForConfirms()` rejects if any message was nacked, so handle that error and resend the failed messages.

## 59: What does a false return from channel.publish tell you in amqplib?

It means the channel's outgoing buffer is full and the producer should wait. amqplib then emits a `drain` event when the buffer has room again. Ignoring the return value lets memory grow without limit when the broker is slow. Pause the producer when `publish` returns false and resume on `drain`.

```javascript
function publishAll(channel, messages) {
  return new Promise((resolve) => {
    let i = 0;
    const pump = () => {
      while (i < messages.length) {
        const ok = channel.publish("", "events", Buffer.from(messages[i++]));
        if (!ok) {
          channel.once("drain", pump);
          return;
        }
      }
      resolve();
    };
    pump();
  });
}
```

## 60: How do you pick a good prefetch value in RabbitMQ?

A prefetch that is too low leaves the consumer waiting on the network between messages. A prefetch that is too high makes one consumer hold many messages while others sit idle. Start with a value near the number of messages a consumer can process in about one network round trip, then measure. Values from 10 to 50 are common for quick jobs, and 1 to 5 for slow jobs.

## 61: Should you use one channel or many channels for consuming in RabbitMQ?

Many channels allow more parallel work, because each channel has its own prefetch and its own ack flow. But each channel uses broker memory and CPU. For most Node.js workers, one connection with a few channels is enough. Add channels when one channel's consumers cannot keep up.

## 62: How do you limit the length of a RabbitMQ queue?

Set `x-max-length` to cap the number of messages and `x-overflow` to choose what happens when the cap is hit. The default `drop-head` removes the oldest message. `reject-publish` refuses new messages, which pushes backpressure to producers. Limiting length protects broker memory, but it can lose data, so pick the policy on purpose.

```javascript
await channel.assertQueue("clicks", {
  durable: true,
  arguments: { "x-max-length": 100000, "x-overflow": "reject-publish" },
});
```

## 63: What are classic and quorum queues for speed?

Classic queues are fast for small, transient messages, but they lose data on a node failure without extra setup. Quorum queues replicate every message to a majority of nodes, which costs more disk and network. Choose quorum queues for important work and classic queues for cheap, replaceable events. Measure both with your message size.

## 64: How do you keep a BullMQ queue from using too much Redis memory?

Remove old finished and failed jobs with `removeOnComplete` and `removeOnFail`. Keep job data small, and store large payloads elsewhere. Count jobs in each state with `queue.getJobCounts()` and look for growth in the completed or failed sets. Set a Redis memory limit and monitor it.

```javascript
const counts = await queue.getJobCounts(
  "waiting",
  "active",
  "completed",
  "failed",
  "delayed",
);
console.log(counts);
```

## 65: What is lockDuration in BullMQ and how does it affect long jobs?

`lockDuration` is how long a worker holds its lock on an active job before the lock expires, in milliseconds. The default is 30 seconds. A worker renews the lock while it is alive. If a job blocks the event loop longer than this, BullMQ treats the job as stalled and may run it again. For long jobs, either split the work into steps or raise `lockDuration`, and never block the event loop.

## 66: What is the role of maxStalledCount and stalledInterval in BullMQ?

`stalledInterval` is how often the worker checks for stalled jobs. `maxStalledCount` is how many times a job can stall before BullMQ fails it for good. Short intervals find crashes quickly but add Redis load. A high stall count can loop a broken job many times and waste workers, so keep it low.

## 67: Why must Redis use the noeviction policy for BullMQ?

If Redis evicts keys to free memory, it can delete job data or lock keys while jobs are still waiting, which breaks the queue. Set `maxmemory-policy` to `noeviction`. Redis then refuses writes when memory is full, which is safer than losing jobs silently. Plan memory so the server never reaches its limit.

## 68: What is the cost of QueueEvents in BullMQ?

`QueueEvents` listens to a Redis stream for every job event, such as completed or progress. Each listener adds reads from Redis. Use it only where you need the events, such as a progress bar or a waiting HTTP request. For normal workers, the job's own return value and the Worker's `completed` and `failed` events are cheaper.

## 69: How does addBulk help BullMQ throughput?

`queue.addBulk()` adds many jobs in one call, so the Redis writes take far fewer round trips. That is much faster than calling `add()` in a loop with `await` on each call. It is the right tool for seeding a queue with a large set of jobs.

```javascript
await queue.addBulk(
  users.map((user) => ({
    name: "digest",
    data: { userId: user.id },
    opts: { removeOnComplete: true },
  })),
);
```

## 70: How do you scale a BullMQ queue across machines?

Run more worker processes on more machines, all connected to the same Redis. Each job is taken by one worker. Raise `concurrency` on each worker for I/O-bound jobs, and add processes for CPU-bound jobs. Watch the Redis CPU and network as you add workers, because Redis is shared by all of them.

## 71: How does BullMQ handle backoff, and when should you use a fixed delay?

BullMQ supports `fixed` and `exponential` backoff types. Use `fixed` when the downstream service recovers at a known time, for example a rate limit window. Use `exponential` when you do not know the recovery time, so the retries spread out. A custom backoff function can add jitter to avoid retry storms when many jobs fail together.

## 72: How do BullMQ flows (parent and child jobs) affect performance?

A FlowProducer creates a tree of jobs where the parent waits for all children. It is useful for multi-step work such as building a report from several parts. Each child adds Redis writes and state to track, so large trees add overhead. Keep trees shallow and small.

## 73: What is batching in BullMQ, and how do you do it without Pro?

The open source BullMQ worker handles one job at a time, so it does not batch by itself. You can collect jobs in a buffer inside the worker and write them in one bulk call, but then a job must not be marked complete until its batch is written. BullMQ Pro has built-in batch processing for this case.

## 74: What happens when a Kafka topic has more data on one partition than the others?

That is a hot partition. It happens when one key, such as a big customer or a default value like null, gets most of the traffic. The partition's consumer becomes the bottleneck while others sit idle, and the consumer lag grows only in that partition. Choose keys with more spread, or add a suffix to the key for very large sources.

## 75: How do you choose the number of partitions for a Kafka topic?

Start from your target consumer count and the throughput per partition. Divide the peak rate by the throughput one partition can handle, then add some room for growth. Adding partitions later changes how keys map to partitions, so ordering for existing keys can change. Plan partitions before production traffic starts.

## 76: What is the difference between a retry topic and a delay in the same topic?

A retry topic moves a failed message to another topic with a delay, so the main consumer keeps moving. Waiting inside the consumer blocks that partition, and every message behind the failed one waits too. Retry topics keep the main flow fast at the cost of more topics and more code to manage order.

## 77: How do you delay messages in RabbitMQ without blocking the queue?

A per-message TTL with a dead letter exchange has a known problem: messages expire only from the head of the queue, so a long-delay message blocks shorter ones behind it. Use one queue per delay value, or the delayed message exchange plugin, which is a community plugin and must be installed on the broker. Choose the approach that matches how many delay values you have.

## 78: How do you acknowledge many messages at once in amqplib?

Pass `true` as the second argument to `channel.ack()` to acknowledge every message up to and including the given one. This cuts the number of ack frames sent to the broker. Use it only when you process messages in order and you have finished all messages up to that point.

```javascript
let lastMessage = null;
let unacked = 0;

channel.consume("events", (msg) => {
  handle(msg);
  lastMessage = msg;
  unacked += 1;
  if (unacked === 50) {
    channel.ack(lastMessage, true);
    unacked = 0;
  }
});
```

Flush the last partial group with a timer, or the final messages will stay unacknowledged.

## 79: What is the cost of nacking and requeuing a message?

A nack with `requeue` set to true puts the message back at the front of the queue, so the same consumer often gets it right away. If the message fails again, this creates a tight loop that uses CPU and broker time. Nack with `requeue` set to false, and let a dead letter exchange handle it after a delay.

## 80: How do you measure end-to-end latency of a queue?

Add a timestamp when the producer sends the message, then compare it with the time the consumer starts or finishes work. Store the value in a header, such as a Kafka header or an AMQP `headers` property, and record the difference as a histogram. Look at the 95th or 99th percentile, not only the average, because slow outliers are what users notice.

```javascript
channel.sendToQueue("events", Buffer.from(body), {
  persistent: true,
  headers: { sentAt: Date.now() },
});
```

## 81: How do you compare the compression codecs in kafkajs?

GZIP compresses well but uses more CPU. Snappy and LZ4 are faster but compress less, and both need a codec package registered with `kafka`. Pick by bottleneck: choose a stronger codec when network or disk is the limit and a faster one when the producer CPU is the limit. Test with real messages, because JSON with repeated keys compresses much better than random bytes.

## 82: What does consumer.pause and consumer.resume do in kafkajs?

`consumer.pause()` stops fetching from the given topics and partitions, and `consumer.resume()` starts it again. Use them when a downstream system is overloaded, so the consumer stops fetching instead of holding messages in memory. This is a simple form of backpressure for Kafka.

```javascript
consumer.pause([{ topic: "orders" }]);
// later, when the database recovers
consumer.resume([{ topic: "orders" }]);
```

## 83: What is the difference between consumer concurrency and more consumer processes?

Concurrency inside one process, such as `partitionsConsumedConcurrently`, shares memory and a single Node.js event loop. More processes spread CPU work over cores and survive a crash in one process. For CPU-heavy work, run more processes, or one process per core. For network-heavy work, a little concurrency in each process is usually enough.

## 84: How do you handle CPU-heavy work inside a queue consumer?

Node.js runs JavaScript on one thread, so heavy CPU work blocks the event loop, which stalls acks, heartbeats, and lock renewals. Move the work to `worker_threads` or to a separate process, and keep the consumer loop free. Measure event loop delay with `perf_hooks.monitorEventLoopDelay()` to confirm the problem.

## 85: How do you make the database writes from a consumer faster?

Write in bulk with one multi-row insert or a batch API instead of one query per message. Use a Kafka `eachBatch` handler or a RabbitMQ prefetch that matches the bulk size. Keep the transaction short, and commit the queue ack only after the write succeeds. Watch connection pool use so that workers do not starve the rest of the app.

## 86: Why should a consumer cache reference data?

If every message needs the same lookup, such as a product price list or a feature flag, a database call per message adds latency and load. Load the reference data into memory at start, refresh it on a timer, and read from the cache. Set a time limit on stale data so the cache stays correct enough for the business.

## 87: How do you shut down a worker without losing throughput or work?

Stop accepting new work, then wait for in-flight work to finish, and only then close the connection. In BullMQ, `await worker.close()` waits for active jobs to finish. In kafkajs, call `consumer.disconnect()` after the current batch. Set a timeout, so a stuck job does not block a deploy forever, and let the stalled-job logic recover anything left behind.

## 88: What metrics should you watch for a message queue?

Watch the queue depth or consumer lag, the processing time per message, the end-to-end latency at the 95th and 99th percentile, the redelivery or retry rate, the dead letter queue size, and the consumer count. A rising lag with stable processing time means you need more consumers. A rising processing time means something downstream slowed down.

## 89: How do you load test a message queue?

Send realistic messages at increasing rates and watch throughput, latency, and lag. Use the same message size, batch sizes, and consumer count as production. Find the point where latency starts to climb and where lag stops falling, then set alerts below that point. Run the test long enough to see the effect of compaction, retention, and garbage collection.

## 90: What is the difference between a RabbitMQ and a Kafka choice for high throughput?

Kafka is built for very high write rates and long retention, and it reads by offset, so many groups can read the same data. RabbitMQ is built for routing, per-message acks, and lower latency for each message, and it is simpler to run at moderate volume. If you need replay or many independent readers, Kafka is cheaper per message at scale. If you need flexible routing and per-task control, RabbitMQ is usually cheaper to operate.

## 91: How do you choose between BullMQ and Kafka for a background job system?

BullMQ suits Node.js apps that need jobs with retries, delays, priorities, and rate limits, and the volume fits Redis memory. Kafka suits event streams with very high volume, replay, and many consumer groups. Using Kafka for simple job queues adds operations work, and using BullMQ for a huge event stream puts heavy memory use in Redis.

## 92: How do priorities affect performance in BullMQ?

BullMQ supports job priority with the `priority` option, where lower numbers run first. Priority jobs are kept in a separate structure, so using many priority levels costs more Redis work. Use a few clear levels, and keep the default for most jobs.

## 93: Why do message headers matter for performance?

Headers carry metadata such as trace IDs, schema versions, and timestamps. Each header adds bytes to every message, so large or many headers raise network and storage use. Keep headers short and send big metadata only when a consumer needs it.

## 94: What is the cost of JSON parsing in a consumer?

JSON parsing takes CPU time that grows with message size. For high-volume topics, parsing can use a large share of consumer time. Keep messages compact, avoid parsing fields you do not need, and consider a binary format such as Protocol Buffers or Avro when volume is very high. Measure before you switch formats.

## 95: How do you keep a queue from growing without limit when consumers are down?

Set limits on queue length, message TTL, or retention, and alert on queue depth. Scale the producer back with backpressure or a quota. For RabbitMQ, use `x-max-length` or message TTL. For Kafka, set retention by time or bytes. For BullMQ, use `removeOnFail` and watch the waiting count, because Redis memory is the real limit.

## 96: What is message TTL in RabbitMQ and how does it help?

Message TTL sets how long a message can wait in a queue before it expires. Expired messages are removed, or sent to a dead letter exchange if one is set. This keeps stale work from piling up, such as a notification that is useless after an hour. Use it to protect the queue from backlogs of old messages.

```javascript
await channel.assertQueue("notifications", {
  durable: true,
  arguments: { "x-message-ttl": 60 * 60 * 1000 },
});
```

## 97: How do you use the Kafka consumer's heartbeat to avoid rebalances?

In kafkajs, the consumer sends heartbeats between handler calls. Inside one long `eachBatch` callback, no heartbeat goes out until the callback returns, so call `heartbeat()` inside long loops. Keep `sessionTimeout` and `heartbeatInterval` at sensible values. A rebalance during a slow batch wastes all the work in that batch.

## 98: What is a poison message in a batch and how do you handle it efficiently?

If one bad message fails a whole batch, every good message in that batch is retried. Use a fallback that processes the batch first, and if it fails, splits it into smaller groups or handles messages one at a time to find the bad one. Send the bad message to a dead letter queue and commit the offset for the rest.

## 99: Why use a queue delay instead of sleeping in the worker?

A worker that sleeps holds its concurrency slot and its lock, so it does less work while waiting. A delayed job, retried later, frees the slot right away. Use the queue's delay or backoff feature for waits, and keep `sleep` for very short pauses only.

## 100: What is a simple rule for tuning a queue's speed?

Measure first, then change one setting at a time. Batch work to cut per-message overhead, tune concurrency and prefetch to match the bottleneck, and keep the consumer close to the broker. Watch lag and latency together, and stop when adding consumers no longer lowers lag, because the next limit is usually the database or a downstream service.

# Advanced Questions (101-150)

## 101: Why is Kafka fast on ordinary disks?

Kafka appends messages to log segments on disk in sequence, and sequential writes are much faster than random writes. It also relies on the operating system page cache, so recent messages are often read from memory. Reads of whole batches can use zero-copy transfer from the page cache to the socket, which skips copying data through the Kafka process. Together, these keep throughput high without special hardware.

## 102: How do replication factor and min.insync.replicas affect cost and speed?

A replication factor of 3 stores three copies of every partition, so disk and network cost roughly triple. The producer waits for in-sync replicas when `acks` is `-1`, so more replicas and a higher `min.insync.replicas` add write latency. Common production setups use a replication factor of 3 with `min.insync.replicas` set to 2, which keeps writes working when one broker is down.

## 103: How does batch size affect latency in Kafka producers?

Larger batches fill network packets better and cost less CPU per message, but a message can wait longer while the batch fills. The Java producer exposes `batch.size` and `linger.ms` for this trade-off. kafkajs does not have a linger setting, so you get the same effect by buffering in your code and flushing on a timer, as shown earlier. Pick the wait time from your latency budget.

## 104: What is the cost of log compaction?

Log compaction keeps only the latest value for each key in a topic, which is useful for state topics. The cleaner thread reads and rewrites old segments, which uses disk and CPU in the background. Compaction can slow the brokers if there is a lot of churn, and it is not free for topics with many unique keys. Set the cleaner settings based on the key count and churn rate.

## 105: What changed with KRaft in Kafka 4.0?

KRaft replaced ZooKeeper for cluster metadata. Metadata lives in a Raft log inside the brokers, so metadata changes are faster, and clusters can hold more partitions with less overhead. Kafka 4.0 removed ZooKeeper support entirely. For a performance review, count partitions and leader changes, because these are what the metadata layer handles.

## 106: What is tiered storage in Kafka and why does it matter for cost?

Tiered storage moves older log segments from broker disks to cheaper remote storage, such as object storage, while recent data stays local. It lets you keep long retention without buying large broker disks. The trade-off is that reads of old data are slower, so it suits replay and audit reads rather than live consumers.

## 107: What is a rebalance protocol and why does the protocol matter?

The classic protocol stops every consumer in the group while partitions are reassigned, which pauses the whole group. Cooperative rebalancing moves only the partitions that must change, so most consumers keep working. Check which protocol and assignor your client version supports before you count on cooperative behavior, and keep group membership stable during deployments.

## 108: What does exactly-once mean in Kafka, and what does it cost?

Kafka transactions let a producer write to several partitions and commit consumer offsets in the same atomic step. Consumers that read with the `read_committed` isolation level skip aborted writes. The cost is extra round trips to the transaction coordinator and blocked reads until each transaction ends. Use transactions for read-process-write pipelines inside Kafka, and do not expect them to cover side effects in an external database.

## 109: Why do multiple consumer groups on the same topic cost more?

Each consumer group reads every message on its partitions, so ten groups read the data ten times. Each group also has its own committed offsets and lag. The broker sends the data once per group, so network use rises with the number of groups. If many groups need the same result, consider one group that writes a shared output topic.

## 110: How does partition leadership affect throughput?

Each partition has one leader broker that handles all reads and writes. If leaders pile up on one broker, that broker's network and disk become the bottleneck while others sit idle. Keep leaders balanced across brokers, and check the leader count per broker after a restart or a failover. A leader election after a broker failure can also pause writes for that partition for a short time.

## 111: How does RabbitMQ handle throughput for a single queue?

Each classic queue runs in a single Erlang process, so one queue has a throughput ceiling that adding consumers does not remove. To go faster, split the load across several queues, for example with a consistent hash exchange, or use streams. Quorum queues add replication work on top of that. Measure one queue at your target rate before you design around it.

## 112: What are RabbitMQ streams and when should you use them?

Streams are append-only logs in RabbitMQ that keep messages after they are read, and consumers track their own offsets, as in Kafka. They support very high throughput and many readers of the same data, and they use a dedicated binary protocol. Use streams when you need replay or fan-out to many readers. Use classic or quorum queues when each message should be handled once and removed.

## 113: How does RabbitMQ memory and disk alarms affect publishers?

When a node passes its memory high watermark or its free disk limit, RabbitMQ blocks publishing connections until the alarm clears. The producer sees its publish calls slow down or stop, and the queue stops growing. This protects the broker, but it can freeze a whole app if producers do not handle blocked connections. Monitor the alarms and keep consumers fast enough that queues drain.

## 114: How does credit-based flow control in RabbitMQ work?

Between the broker's internal processes, RabbitMQ uses credits so that a fast sender cannot flood a slow receiver. When a queue process is busy, it stops giving credit to the channel that feeds it, and publishers on that channel slow down. You see this as rising publish latency rather than errors. The best fix is usually more consumers or a smaller prefetch.

## 115: Why are quorum queues slower to publish than classic queues?

A quorum queue writes each message to a majority of replicas and waits for a Raft commit before it confirms the publish. Each commit needs disk syncs and network round trips between nodes. Publisher confirms and batching on the producer side hide most of this cost. Classic queues confirm faster, but they do not replicate in the same way.

## 116: What happens when a Node.js consumer ignores prefetch in amqplib?

amqplib pushes messages to your callback as fast as the broker sends them, within the prefetch limit. If you start async work without waiting, and the prefetch is high or unset, many messages can be in flight at once in memory. Their work then competes for the event loop and the database connections, and the consumer slows for everyone. Keep prefetch set, and only ack after the work finishes.

## 117: How does a Node.js socket's backpressure relate to a message queue client?

The Node.js socket has an internal write buffer. When `socket.write()` returns false, the buffer is full, and the sender should wait for `drain`. amqplib and kafkajs use sockets under the hood, so a slow network or a slow broker shows up as full buffers and longer send times. Check the return value of client publish calls, and watch for growing memory in the process when publishing.

## 118: What is the transactional outbox pattern, and what does it cost?

The outbox pattern writes the event to an outbox table in the same database transaction as the business change. A separate relay reads the outbox and publishes the events to the queue. It avoids lost events without a two-phase commit. The cost is extra writes, an extra table to clean up, and a relay that must keep up with the write rate. Batch the relay reads and mark rows in bulk.

## 119: Polling versus change data capture for an outbox relay: which is faster?

Polling reads the outbox table on a timer, which is simple but adds load and delay, and it must handle rows committed out of order. Change data capture reads the database log, such as the write-ahead log, with tools such as Debezium. It adds low delay and little load on the database, but it adds more components to run. Pick polling for low volume and CDC for high volume or tight latency.

## 120: How do you size the number of consumers with Little's Law?

Little's Law says that the number of messages in the system equals the arrival rate times the average time each message spends in the system. If 500 messages arrive per second and each takes 200 ms in processing, you need about 100 messages in progress at once. Divide that by the concurrency per consumer, add headroom for spikes, and check it against downstream limits. Use the 95th percentile time for a safer estimate.

## 121: How does retry storm happen, and how do you prevent it?

A retry storm happens when many jobs fail at the same moment, such as after a database failover, and retry at the same time. The retry wave then overloads the recovering service again. Prevent it with exponential backoff, random jitter, a cap on attempts, a rate limit on consumers, and a circuit breaker that pauses the consumer while the downstream service is down.

## 122: How do you pause a Kafka consumer when a downstream service is down?

Detect the failure with a circuit breaker in the handler, then call `consumer.pause()` for the topics in use. Keep the consumer connected so it keeps its group membership, and call `consumer.resume()` once a health check passes. If you disconnect instead, the group rebalances and the work moves around, which costs time. Pausing is the cheaper choice for short outages.

## 123: How do you protect a database from a flood of queue consumers?

Set a concurrency limit on the consumer and use a connection pool with a fixed maximum size. Use a rate limiter in front of the database calls. Make writes in bulk and keep transactions short. Without these, a backlog that drains at full speed can use every connection and make the web traffic fail too.

## 124: What is a hot key problem in a queue system, and how do you spread the load?

A hot key sends most messages to one partition or one queue, such as a tenant with 80 percent of the traffic. The consumer for that key is the bottleneck, and other work waits behind it. Spread the load by sharding the key, for example by adding a random suffix from a small range, and then merge the results later. Or move the big tenant to its own topic or queue.

## 125: How does a slow message in a partition affect the rest of the partition?

Kafka processes messages in offset order within one partition, so a slow message delays every message after it in that partition. The lag grows for that partition while other partitions keep moving. Fix it by handing slow work to a retry topic or a separate queue, and keep only the fast path in the ordered consumer. The order only matters for messages that depend on each other.

## 126: How does BullMQ use Redis for locks, and what does that cost at scale?

Each active job has a lock key with a time to live. The worker renews the lock while it runs. At high concurrency, many lock renewals add Redis commands, and a slow Redis response can cause lock expiry and stalls. Keep the number of workers and concurrency within what Redis can handle, and watch Redis latency as you scale.

## 127: What should you know about Redis Cluster and BullMQ?

In Redis Cluster, each key lives on a specific hash slot. BullMQ uses several keys per queue, and its scripts touch them in one atomic operation. Those keys must land on the same slot, or the script fails. Check the BullMQ docs for your version to see how it names keys for cluster use, and test failover, because lock and job state must survive a node change.

## 128: How do Redis persistence settings affect BullMQ durability and speed?

With RDB snapshots only, a crash can lose the last few minutes of jobs. With AOF and `appendfsync everysec`, Redis writes the log once per second, which loses at most about one second of data and costs little speed. `appendfsync always` is safest but slower. Pick the setting based on how much job loss you can accept, and test the restart time, because a large AOF can take a long time to load.

## 129: How do you find Redis memory growth in a BullMQ setup?

Check `INFO memory` for used memory and fragmentation, and check the key counts for the queue's keys. Growing completed or failed sets point to missing removal options. Large job payloads or many delayed jobs also use memory. Fix the cause first, then set limits. Restarting Redis hides the problem and does not fix it.

## 130: How does Node.js event loop lag affect queue workers?

Workers renew locks, send heartbeats, and ack messages from the event loop. If the loop is blocked for seconds, those timers run late, so locks expire and the broker thinks the consumer died. Measure event loop delay with `perf_hooks.monitorEventLoopDelay()` and keep CPU work out of the main thread. Event loop lag is often the hidden cause of stalls and duplicate work.

## 131: How does message format affect the cost of a consumer?

JSON is easy to debug, but parsing and the message size cost CPU and bandwidth. Binary formats such as Protocol Buffers or Avro are smaller and faster to parse, but they need schemas. Measure the size and parse time for your real messages, because the gain depends on the field types and the number of fields. Choose the format per topic when the volumes differ a lot.

## 132: How does a schema registry affect message throughput?

A schema registry stores schema versions and gives each message a schema ID. Producers and consumers look up each ID once and cache the result. If the cache is missing, each message causes a registry call, which adds latency. Make sure your client caches schemas, and watch for cache misses during deployments.

## 133: How do you cut cross-zone cost for a Kafka cluster in the cloud?

Cloud providers charge for traffic between availability zones, and replication and consumer fetches can cross zones. Rack awareness spreads replicas across zones, which helps availability but adds cross-zone traffic. Follower fetching, which lets consumers read from a replica in their own zone, reduces that traffic. Compare the bill for cross-zone bytes before you change the layout.

## 134: How do you handle multi-region replication for queues?

Replicate topics or queues between regions with tools such as MirrorMaker 2 for Kafka, or with federation or shovel plugins for RabbitMQ. Replication adds delay and transfer cost. Only replicate the topics that other regions need, and decide whether you need active-active or active-passive. Test the failover path, because it often costs more time than the normal path.

## 135: What are common causes of high CPU in a Kafka or RabbitMQ consumer?

Common causes are JSON parsing of large messages, per-message logging at debug level, too many small database calls, regex work in the handler, and event loop blocking from synchronous file or crypto calls. Profile the consumer with `node --cpu-prof` or a flame graph tool, and fix the largest slice first. Reducing logging volume often gives an easy gain.

## 136: Why is logging every message slow, and what should you do instead?

A log line for each message adds string work, I/O, and log shipping cost. At high volume, logs can use more resources than the work itself. Log summaries, such as counts per second and error samples. Use sampling for the per-message detail, and log at a level that you can turn off in production.

## 137: How do you use KEDA to scale consumers?

KEDA is a Kubernetes event-driven autoscaler with built-in scalers for Kafka and RabbitMQ. It scales a deployment based on consumer lag or queue length, and it can scale to zero when the queue is empty. Set the target per replica, such as 500 messages per worker, and a sensible maximum that matches the partition count for Kafka. Test the scale-up time, because new pods take time to start and join the group.

## 138: How do you capacity plan a queue system?

Start from the peak messages per second, the average size, and the processing time per message. Use Little's Law to size consumers, and check the partition or queue limits. Add headroom for peak bursts and failures, such as losing one broker. Then estimate the cost of storage, retention, network, and cross-zone traffic. Recheck the plan every few months, because traffic grows.

## 139: How does a burst of traffic get absorbed by a queue, and when does it fail?

The queue acts as a buffer, so a burst raises the depth temporarily, and the consumers drain it later. It fails when the average load is above the consumer capacity, or when the buffer has a hard limit that drops messages. Compute the backlog size during the burst and the drain time afterward, and make sure the retention or the queue length limit covers both.

## 140: How do you find which consumer step is the slowest?

Add timing around each step, such as the parse, the database call, and the external API call, and record the duration as a histogram. Use tracing with a span per step to see the whole path. The slowest step is the target for the next change. Measure before and after each change to confirm the gain.

## 141: A Kafka consumer group's lag grows only at night. How do you start the investigation?

Compare the lag with the traffic, the consumer count, and the scheduled jobs that run at night. Look for a batch job that floods the topic, a nightly backup that slows the brokers, or a rebalance caused by deployments or autoscaling. Check the per-partition lag to see if one partition is hot. Then check the consumer processing time at that hour, because a slow database can cause the same symptom.

## 142: RabbitMQ publishers suddenly block. What do you check first?

Check the broker's memory and disk alarms, because a high watermark blocks publishers. Look at queue depth and whether consumers have stopped acking. A consumer that holds messages without acks can fill memory. Then check for large messages and classic queues that grew past available memory. Fix the consumer or add capacity before you raise the memory limit.

## 143: Redis memory for a BullMQ queue keeps growing. How do you debug it?

Count the keys for the queue and check the sizes of the completed, failed, and delayed sets. Check whether `removeOnComplete` and `removeOnFail` are set for every job type, including jobs added by other services. Look at job payload sizes, and check for repeated jobs that add new delayed entries. Set the memory limit and the eviction policy only after the growth is understood.

## 144: After a deploy, a Kafka group keeps rebalancing. What causes this, and how do you fix it?

Common causes are a slow `eachBatch` that misses heartbeats, a short session timeout, pods that restart in a loop, or a health check that kills the process during a long rebalance. Check the consumer logs for rebalance events and the time spent per batch. Give the consumer time to finish a batch, add `heartbeat()` calls in long loops, and set a rolling update with a slow restart pace.

## 145: CPU is at 100 percent but the queue consumer processes few messages. What do you look for?

Look for event loop blocking, such as synchronous JSON parsing of big messages, heavy regex, or crypto work in the main thread. Check for per-message logging that writes a lot of text. Check for a database driver that does serialization work in the process. Profile with a CPU profile, and move heavy work to worker threads or separate processes.

## 146: Duplicate processing after retries overloads the system. How do you fix it?

Duplicates come from retries of messages that were processed but not acked, or from a consumer that crashed after the work and before the commit. Make the handler idempotent with a unique key table or a conditional write. Use a dedupe window with a time to live, and make sure the retry delay does not add the same work again and again. Check that the ack happens after the write, not before.

## 147: How do you choose a batch size that meets a latency target?

Start with the latency target, such as 200 ms from publish to handled. Subtract the network and processing time to get the time the batch can wait. Multiply the message rate by that wait to get the largest batch that fits. Measure the throughput at a few batch sizes, then choose the smallest batch that meets the throughput goal.

## 148: How does the cost of a message change with volume?

Fixed costs, such as the cluster, the Redis server, and the monitoring, do not change much with volume. Variable costs, such as network, storage, and CPU per message, grow with the number of messages and the size. At low volume, fixed costs dominate, so a managed service may be cheaper. At high volume, per-message cost matters, and batching, compression, and smaller messages cut the bill.

## 149: What is the risk of using a queue as a database?

A queue keeps messages until they are handled, but it is not built for random lookup, updates, or long-term queries. Using it as a store leads to large backlogs, slow scans, and high memory use in Redis or the broker. Store the data in a database, and send only the event or the reference through the queue. Keep retention short and the messages small.

## 150: How would you review a message queue setup for performance before a launch?

Check the producer batching and compression, the partition or queue count, and the consumer concurrency against the target rate. Confirm the prefetch or concurrency limit, the retry and backoff settings, and the dead letter path. Check the lock time, the Redis or broker memory limits, and the retention settings. Run a load test at 2 times the expected peak, watch lag and latency, and set alerts before launch.
