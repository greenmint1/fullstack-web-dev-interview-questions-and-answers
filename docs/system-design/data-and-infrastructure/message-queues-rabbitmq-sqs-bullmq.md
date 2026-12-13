# System Design with Message Queues (RabbitMQ, SQS, BullMQ) Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It treats message queues as a system design tool, covering how to split work across services, pick a broker, and handle failures, scale and trade-offs. The technology answers target RabbitMQ 4.x with quorum queues, Amazon SQS and SNS (with the AWS SDK for JavaScript v3), and BullMQ 5.x on Redis. Code examples use Node.js with `amqplib`, `@aws-sdk/client-sqs`, `@aws-sdk/client-sns` and `bullmq`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a message queue and why do system designs use one?](#1-what-is-a-message-queue-and-why-do-system-designs-use-one)
- [2: What problems does a message queue solve between services?](#2-what-problems-does-a-message-queue-solve-between-services)
- [3: What is the difference between point-to-point and publish/subscribe messaging?](#3-what-is-the-difference-between-point-to-point-and-publishsubscribe-messaging)
- [4: What is a producer and a consumer in a message broker?](#4-what-is-a-producer-and-a-consumer-in-a-message-broker)
- [5: What is the difference between a queue and a topic?](#5-what-is-the-difference-between-a-queue-and-a-topic)
- [6: What does it mean for a consumer to acknowledge a message?](#6-what-does-it-mean-for-a-consumer-to-acknowledge-a-message)
- [7: What is at-least-once delivery and why is it the common default?](#7-what-is-at-least-once-delivery-and-why-is-it-the-common-default)
- [8: What is at-most-once delivery and when would you accept it?](#8-what-is-at-most-once-delivery-and-when-would-you-accept-it)
- [9: What is exactly-once delivery and why is it hard to guarantee end to end?](#9-what-is-exactly-once-delivery-and-why-is-it-hard-to-guarantee-end-to-end)
- [10: What is an exchange in RabbitMQ and what does it do?](#10-what-is-an-exchange-in-rabbitmq-and-what-does-it-do)
- [11: What are the main exchange types in RabbitMQ?](#11-what-are-the-main-exchange-types-in-rabbitmq)
- [12: What is a binding and a routing key in RabbitMQ?](#12-what-is-a-binding-and-a-routing-key-in-rabbitmq)
- [13: What is a quorum queue in RabbitMQ and why is it the recommended queue type?](#13-what-is-a-quorum-queue-in-rabbitmq-and-why-is-it-the-recommended-queue-type)
- [14: Why are classic mirrored queues no longer a good choice in RabbitMQ?](#14-why-are-classic-mirrored-queues-no-longer-a-good-choice-in-rabbitmq)
- [15: What is a durable queue and a persistent message in RabbitMQ?](#15-what-is-a-durable-queue-and-a-persistent-message-in-rabbitmq)
- [16: What is prefetch (QoS) in RabbitMQ and why does it matter?](#16-what-is-prefetch-qos-in-rabbitmq-and-why-does-it-matter)
- [17: What is a standard SQS queue and how does it differ from a FIFO queue?](#17-what-is-a-standard-sqs-queue-and-how-does-it-differ-from-a-fifo-queue)
- [18: What is the visibility timeout in Amazon SQS?](#18-what-is-the-visibility-timeout-in-amazon-sqs)
- [19: What is long polling in SQS and why use it?](#19-what-is-long-polling-in-sqs-and-why-use-it)
- [20: What is a dead-letter queue?](#20-what-is-a-dead-letter-queue)
- [21: What is Amazon SNS and how does it relate to SQS?](#21-what-is-amazon-sns-and-how-does-it-relate-to-sqs)
- [22: What is the fan-out pattern with SNS and SQS?](#22-what-is-the-fan-out-pattern-with-sns-and-sqs)
- [23: What is a message group ID in SQS FIFO queues?](#23-what-is-a-message-group-id-in-sqs-fifo-queues)
- [24: What is BullMQ and what backing store does it use?](#24-what-is-bullmq-and-what-backing-store-does-it-use)
- [25: What is a BullMQ job, queue and worker?](#25-what-is-a-bullmq-job-queue-and-worker)
- [26: What are the main job states in BullMQ?](#26-what-are-the-main-job-states-in-bullmq)
- [27: What is the difference between a message queue and a log such as Kafka?](#27-what-is-the-difference-between-a-message-queue-and-a-log-such-as-kafka)
- [28: What is message retention and how long does SQS keep messages?](#28-what-is-message-retention-and-how-long-does-sqs-keep-messages)
- [29: What is a message TTL in RabbitMQ and what happens to expired messages?](#29-what-is-a-message-ttl-in-rabbitmq-and-what-happens-to-expired-messages)
- [30: What is a poison message?](#30-what-is-a-poison-message)
- [31: What is idempotency and why do message consumers need it?](#31-what-is-idempotency-and-why-do-message-consumers-need-it)
- [32: What is backpressure in a queue based system?](#32-what-is-backpressure-in-a-queue-based-system)
- [33: How does a consumer group in a log differ from competing consumers on a queue?](#33-how-does-a-consumer-group-in-a-log-differ-from-competing-consumers-on-a-queue)
- [34: What are competing consumers and why do they help scale?](#34-what-are-competing-consumers-and-why-do-they-help-scale)
- [35: What is message ordering and when does it matter?](#35-what-is-message-ordering-and-when-does-it-matter)
- [36: What is a delayed message and how do you delay one in SQS?](#36-what-is-a-delayed-message-and-how-do-you-delay-one-in-sqs)
- [37: What is the message size limit in SQS, SNS and RabbitMQ?](#37-what-is-the-message-size-limit-in-sqs-sns-and-rabbitmq)
- [38: What is a correlation ID and why attach one to messages?](#38-what-is-a-correlation-id-and-why-attach-one-to-messages)
- [39: What is the difference between a connection and a channel in RabbitMQ?](#39-what-is-the-difference-between-a-connection-and-a-channel-in-rabbitmq)
- [40: What is fan-in and how does it differ from fan-out?](#40-what-is-fan-in-and-how-does-it-differ-from-fan-out)
- [41: What is a heartbeat in RabbitMQ and why does it matter?](#41-what-is-a-heartbeat-in-rabbitmq-and-why-does-it-matter)
- [42: What are message attributes in SQS and SNS?](#42-what-are-message-attributes-in-sqs-and-sns)
- [43: What are the delivery protocols an SNS topic supports?](#43-what-are-the-delivery-protocols-an-sns-topic-supports)
- [44: What is a retry in the context of queue consumers?](#44-what-is-a-retry-in-the-context-of-queue-consumers)
- [45: What is job priority in BullMQ?](#45-what-is-job-priority-in-bullmq)
- [46: What is a message's delivery count and why do brokers track it?](#46-what-is-a-messages-delivery-count-and-why-do-brokers-track-it)
- [47: What does queue depth tell you about a system?](#47-what-does-queue-depth-tell-you-about-a-system)
- [48: What is the difference between a synchronous and an asynchronous request path, and where do queues fit?](#48-what-is-the-difference-between-a-synchronous-and-an-asynchronous-request-path-and-where-do-queues-fit)
- [49: What is the difference between an SQS message ID and a receipt handle?](#49-what-is-the-difference-between-an-sqs-message-id-and-a-receipt-handle)
- [50: What is the difference between a work queue and an event?](#50-what-is-the-difference-between-a-work-queue-and-an-event)

### Moderate Questions (51-100)

- [51: How would you model the messages for an order processing flow?](#51-how-would-you-model-the-messages-for-an-order-processing-flow)
- [52: How do you choose between RabbitMQ, SQS and BullMQ for a new system?](#52-how-do-you-choose-between-rabbitmq-sqs-and-bullmq-for-a-new-system)
- [53: How do you route messages by key with a topic exchange?](#53-how-do-you-route-messages-by-key-with-a-topic-exchange)
- [54: How do you wire a fanout exchange to several consumer queues?](#54-how-do-you-wire-a-fanout-exchange-to-several-consumer-queues)
- [55: How do you use a direct exchange with routing keys for task types?](#55-how-do-you-use-a-direct-exchange-with-routing-keys-for-task-types)
- [56: How do you use a headers exchange and when is it useful?](#56-how-do-you-use-a-headers-exchange-and-when-is-it-useful)
- [57: How do you publish reliably from a database transaction?](#57-how-do-you-publish-reliably-from-a-database-transaction)
- [58: What is the transactional outbox pattern and how do you implement it with a queue?](#58-what-is-the-transactional-outbox-pattern-and-how-do-you-implement-it-with-a-queue)
- [59: How do you set up publisher confirms in amqplib?](#59-how-do-you-set-up-publisher-confirms-in-amqplib)
- [60: How do you configure a dead-letter exchange in RabbitMQ?](#60-how-do-you-configure-a-dead-letter-exchange-in-rabbitmq)
- [61: How do you set a delivery limit on a quorum queue?](#61-how-do-you-set-a-delivery-limit-on-a-quorum-queue)
- [62: How do you consume from SQS with @aws-sdk/client-sqs v3 and delete messages after processing?](#62-how-do-you-consume-from-sqs-with-aws-sdkclient-sqs-v3-and-delete-messages-after-processing)
- [63: How do you choose a visibility timeout for a consumer?](#63-how-do-you-choose-a-visibility-timeout-for-a-consumer)
- [64: How do you extend visibility for a long running job in SQS?](#64-how-do-you-extend-visibility-for-a-long-running-job-in-sqs)
- [65: How do you use batch receive and batch delete in SQS?](#65-how-do-you-use-batch-receive-and-batch-delete-in-sqs)
- [66: How do you configure a redrive policy on an SQS queue?](#66-how-do-you-configure-a-redrive-policy-on-an-sqs-queue)
- [67: How do you handle partial failures in an SQS batch?](#67-how-do-you-handle-partial-failures-in-an-sqs-batch)
- [68: How do you use SNS with SQS for fan-out and filter policies?](#68-how-do-you-use-sns-with-sqs-for-fan-out-and-filter-policies)
- [69: How do you handle retries with exponential backoff and jitter in a consumer?](#69-how-do-you-handle-retries-with-exponential-backoff-and-jitter-in-a-consumer)
- [70: How do you configure attempts and backoff in BullMQ?](#70-how-do-you-configure-attempts-and-backoff-in-bullmq)
- [71: How do you make a BullMQ worker idempotent?](#71-how-do-you-make-a-bullmq-worker-idempotent)
- [72: How do you rate limit a BullMQ queue?](#72-how-do-you-rate-limit-a-bullmq-queue)
- [73: How do you schedule a repeating job in BullMQ?](#73-how-do-you-schedule-a-repeating-job-in-bullmq)
- [74: How do you tune concurrency for BullMQ workers?](#74-how-do-you-tune-concurrency-for-bullmq-workers)
- [75: How do you split email, SMS and push notifications into separate queues?](#75-how-do-you-split-email-sms-and-push-notifications-into-separate-queues)
- [76: How do you handle a poison message in a production queue?](#76-how-do-you-handle-a-poison-message-in-a-production-queue)
- [77: How do you use a FIFO queue to process per-customer events in order?](#77-how-do-you-use-a-fifo-queue-to-process-per-customer-events-in-order)
- [78: How do you deduplicate messages in SQS FIFO with content-based deduplication versus explicit IDs?](#78-how-do-you-deduplicate-messages-in-sqs-fifo-with-content-based-deduplication-versus-explicit-ids)
- [79: How do you debug a queue that keeps growing while the consumers look healthy?](#79-how-do-you-debug-a-queue-that-keeps-growing-while-the-consumers-look-healthy)
- [80: How do you monitor a message queue?](#80-how-do-you-monitor-a-message-queue)
- [81: How do you test consumers and message flows locally?](#81-how-do-you-test-consumers-and-message-flows-locally)
- [82: How do you handle schema changes in messages?](#82-how-do-you-handle-schema-changes-in-messages)
- [83: How do you size a RabbitMQ prefetch count?](#83-how-do-you-size-a-rabbitmq-prefetch-count)
- [84: How do you handle large payloads with the claim check pattern?](#84-how-do-you-handle-large-payloads-with-the-claim-check-pattern)
- [85: How do you run a multi-step order flow as a saga with queues?](#85-how-do-you-run-a-multi-step-order-flow-as-a-saga-with-queues)
- [86: How do you implement request-reply over a queue?](#86-how-do-you-implement-request-reply-over-a-queue)
- [87: How do you shut down a consumer gracefully so it does not lose work?](#87-how-do-you-shut-down-a-consumer-gracefully-so-it-does-not-lose-work)
- [88: How do you avoid a thundering herd when a dependency recovers?](#88-how-do-you-avoid-a-thundering-herd-when-a-dependency-recovers)
- [89: How do you use BullMQ flows with parent and child jobs?](#89-how-do-you-use-bullmq-flows-with-parent-and-child-jobs)
- [90: How do you prioritize some jobs over others across queues?](#90-how-do-you-prioritize-some-jobs-over-others-across-queues)
- [91: How do you set up a dead-letter queue for BullMQ failed jobs?](#91-how-do-you-set-up-a-dead-letter-queue-for-bullmq-failed-jobs)
- [92: How do you control retention of completed and failed jobs in BullMQ?](#92-how-do-you-control-retention-of-completed-and-failed-jobs-in-bullmq)
- [93: How do you use an SNS FIFO topic with SQS FIFO queues?](#93-how-do-you-use-an-sns-fifo-topic-with-sqs-fifo-queues)
- [94: How do you handle clock skew and delayed messages?](#94-how-do-you-handle-clock-skew-and-delayed-messages)
- [95: How do you pick between push and pull consumers?](#95-how-do-you-pick-between-push-and-pull-consumers)
- [96: How do you connect RabbitMQ to a Node.js app with reconnect logic?](#96-how-do-you-connect-rabbitmq-to-a-nodejs-app-with-reconnect-logic)
- [97: How do you send messages across accounts or regions with SNS and SQS?](#97-how-do-you-send-messages-across-accounts-or-regions-with-sns-and-sqs)
- [98: What are the trade-offs of a queue in front of a database writer?](#98-what-are-the-trade-offs-of-a-queue-in-front-of-a-database-writer)
- [99: How do you throttle consumers in SQS and RabbitMQ when there is no built-in rate limit?](#99-how-do-you-throttle-consumers-in-sqs-and-rabbitmq-when-there-is-no-built-in-rate-limit)
- [100: How do you move a slow synchronous HTTP call behind a queue without breaking the client?](#100-how-do-you-move-a-slow-synchronous-http-call-behind-a-queue-without-breaking-the-client)

### Advanced Questions (101-150)

- [101: How do quorum queues replicate messages and what does Raft mean for failover?](#101-how-do-quorum-queues-replicate-messages-and-what-does-raft-mean-for-failover)
- [102: What trade-offs come with quorum queues compared to classic queues?](#102-what-trade-offs-come-with-quorum-queues-compared-to-classic-queues)
- [103: How do RabbitMQ memory and disk alarms affect publishers?](#103-how-do-rabbitmq-memory-and-disk-alarms-affect-publishers)
- [104: What are RabbitMQ streams and when do they beat classic queues?](#104-what-are-rabbitmq-streams-and-when-do-they-beat-classic-queues)
- [105: How do you scale a RabbitMQ cluster and place queue leaders?](#105-how-do-you-scale-a-rabbitmq-cluster-and-place-queue-leaders)
- [106: What causes head-of-line blocking in a queue and how do you avoid it?](#106-what-causes-head-of-line-blocking-in-a-queue-and-how-do-you-avoid-it)
- [107: How does SQS scale and what are the throughput limits of standard versus FIFO queues?](#107-how-does-sqs-scale-and-what-are-the-throughput-limits-of-standard-versus-fifo-queues)
- [108: What is SQS high throughput FIFO mode and when do you turn it on?](#108-what-is-sqs-high-throughput-fifo-mode-and-when-do-you-turn-it-on)
- [109: How does SQS deliver messages at least once and how do duplicates show up in practice?](#109-how-does-sqs-deliver-messages-at-least-once-and-how-do-duplicates-show-up-in-practice)
- [110: What happens to in-flight messages when a consumer crashes in SQS and RabbitMQ?](#110-what-happens-to-in-flight-messages-when-a-consumer-crashes-in-sqs-and-rabbitmq)
- [111: How does the SQS extended client pattern handle large payloads?](#111-how-does-the-sqs-extended-client-pattern-handle-large-payloads)
- [112: How do you secure SQS and SNS with IAM, KMS and TLS?](#112-how-do-you-secure-sqs-and-sns-with-iam-kms-and-tls)
- [113: How do you secure RabbitMQ with TLS, users, vhosts and permissions?](#113-how-do-you-secure-rabbitmq-with-tls-users-vhosts-and-permissions)
- [114: What are the failure modes of SNS to SQS delivery and how do you recover?](#114-what-are-the-failure-modes-of-sns-to-sqs-delivery-and-how-do-you-recover)
- [115: How do you design a multi-region event system with SNS and SQS?](#115-how-do-you-design-a-multi-region-event-system-with-sns-and-sqs)
- [116: How does BullMQ store state in Redis and what are the risks?](#116-how-does-bullmq-store-state-in-redis-and-what-are-the-risks)
- [117: How does BullMQ handle stalled jobs and how do you tune lockDuration?](#117-how-does-bullmq-handle-stalled-jobs-and-how-do-you-tune-lockduration)
- [118: What happens to BullMQ when Redis fails over or restarts?](#118-what-happens-to-bullmq-when-redis-fails-over-or-restarts)
- [119: How do you scale BullMQ across many worker processes and machines?](#119-how-do-you-scale-bullmq-across-many-worker-processes-and-machines)
- [120: How do you keep BullMQ Redis memory bounded?](#120-how-do-you-keep-bullmq-redis-memory-bounded)
- [121: How do you design effectively-once side effects on top of at-least-once transport?](#121-how-do-you-design-effectively-once-side-effects-on-top-of-at-least-once-transport)
- [122: How do you design an inbox pattern for consumers?](#122-how-do-you-design-an-inbox-pattern-for-consumers)
- [123: How do you handle out-of-order events in an event-driven system?](#123-how-do-you-handle-out-of-order-events-in-an-event-driven-system)
- [124: Design a notification system for 10 million users with queues.](#124-design-a-notification-system-for-10-million-users-with-queues)
- [125: Design an order processing pipeline that survives a payment provider outage.](#125-design-an-order-processing-pipeline-that-survives-a-payment-provider-outage)
- [126: Design a webhook delivery service with retries, backoff and tenant isolation.](#126-design-a-webhook-delivery-service-with-retries-backoff-and-tenant-isolation)
- [127: Design an image or video processing pipeline with a queue.](#127-design-an-image-or-video-processing-pipeline-with-a-queue)
- [128: Design a rate limited email sender that respects provider limits.](#128-design-a-rate-limited-email-sender-that-respects-provider-limits)
- [129: How do you choose between a queue such as RabbitMQ or SQS and Kafka for a given system?](#129-how-do-you-choose-between-a-queue-such-as-rabbitmq-or-sqs-and-kafka-for-a-given-system)
- [130: How do you migrate from a classic queue to quorum queues or from one broker to another?](#130-how-do-you-migrate-from-a-classic-queue-to-quorum-queues-or-from-one-broker-to-another)
- [131: How do you design queue topology for multi-tenant systems?](#131-how-do-you-design-queue-topology-for-multi-tenant-systems)
- [132: How do you drain a backlog when the consumers are slower than the producers for days?](#132-how-do-you-drain-a-backlog-when-the-consumers-are-slower-than-the-producers-for-days)
- [133: How do you calculate the cost of SQS versus running RabbitMQ yourself?](#133-how-do-you-calculate-the-cost-of-sqs-versus-running-rabbitmq-yourself)
- [134: How do you do capacity planning for a queue?](#134-how-do-you-do-capacity-planning-for-a-queue)
- [135: How do you detect a poison message pattern across a fleet of consumers?](#135-how-do-you-detect-a-poison-message-pattern-across-a-fleet-of-consumers)
- [136: How do you replay messages from a DLQ safely?](#136-how-do-you-replay-messages-from-a-dlq-safely)
- [137: How do you keep ordering across retries and DLQ redrive?](#137-how-do-you-keep-ordering-across-retries-and-dlq-redrive)
- [138: How do you measure end-to-end latency across a queue?](#138-how-do-you-measure-end-to-end-latency-across-a-queue)
- [139: How do you protect a system from retry storms and message storms?](#139-how-do-you-protect-a-system-from-retry-storms-and-message-storms)
- [140: How do you pause a consumer with a circuit breaker when the dependency is down?](#140-how-do-you-pause-a-consumer-with-a-circuit-breaker-when-the-dependency-is-down)
- [141: How do you schedule millions of delayed retries without creating a polling storm?](#141-how-do-you-schedule-millions-of-delayed-retries-without-creating-a-polling-storm)
- [142: How do you design alerts for a messaging system?](#142-how-do-you-design-alerts-for-a-messaging-system)
- [143: How do you propagate OpenTelemetry trace context through queue messages?](#143-how-do-you-propagate-opentelemetry-trace-context-through-queue-messages)
- [144: How do you propagate backpressure from consumers back to the producer?](#144-how-do-you-propagate-backpressure-from-consumers-back-to-the-producer)
- [145: How do you protect a shared broker from an abusive producer?](#145-how-do-you-protect-a-shared-broker-from-an-abusive-producer)
- [146: How do you plan disaster recovery for a regional SQS or RabbitMQ outage?](#146-how-do-you-plan-disaster-recovery-for-a-regional-sqs-or-rabbitmq-outage)
- [147: How do you test failure modes for consumers and brokers?](#147-how-do-you-test-failure-modes-for-consumers-and-brokers)
- [148: How do you version and evolve message contracts safely across many consumers?](#148-how-do-you-version-and-evolve-message-contracts-safely-across-many-consumers)
- [149: How do you handle data deletion requests such as GDPR when personal data sits in queues and logs?](#149-how-do-you-handle-data-deletion-requests-such-as-gdpr-when-personal-data-sits-in-queues-and-logs)
- [150: Scenario: a queue backlog grows tenfold during a sale. What do you do in the first hour and afterwards?](#150-scenario-a-queue-backlog-grows-tenfold-during-a-sale-what-do-you-do-in-the-first-hour-and-afterwards)

---

# Easy Questions (1-50)

## 1: What is a message queue and why do system designs use one?

A message queue is a broker that sits between a service that produces work and a service that does it. The producer writes a message and moves on. The consumer reads the message later, at its own pace. This decouples the two services in time, in load and in deployment, so one can be down or slow without stopping the other.

## 2: What problems does a message queue solve between services?

It absorbs traffic spikes, so a burst of orders does not overload a payment or email service. It lets services fail independently, because messages wait in the broker until the consumer is back. It also lets you add more consumers to process more work without changing the producer. Retries and dead-letter handling become a broker feature rather than custom code in every service.

## 3: What is the difference between point-to-point and publish/subscribe messaging?

In point-to-point messaging, each message is delivered to one consumer from a queue. Several consumers can share the queue, but each message is handled once. In publish/subscribe, a publisher sends a message to a topic and every subscriber gets its own copy. Use point-to-point for tasks such as "resize this image" and pub/sub for events such as "order was placed" that several services care about.

## 4: What is a producer and a consumer in a message broker?

A producer is the application that sends messages to the broker. A consumer is the application that receives and processes them. A service can be both: it consumes an order event and produces a payment event. The broker only stores and routes messages, so business logic lives in the producers and consumers.

## 5: What is the difference between a queue and a topic?

A queue holds messages until one consumer takes each message. A topic receives a message and copies it to every subscription attached to that topic. In SNS, the topic is the publish target and each SQS queue subscribed to it is a separate buffer. In RabbitMQ, the topic exchange routes messages to queues by routing key rather than storing them itself.

## 6: What does it mean for a consumer to acknowledge a message?

An acknowledgement (ack) tells the broker that the consumer finished the work, so the broker can remove the message. If the consumer crashes before it acks, the broker makes the message available again. Manual acks are the safe default. Auto-ack removes the message as soon as it is delivered, so a crash during processing loses the work.

## 7: What is at-least-once delivery and why is it the common default?

At-least-once delivery means every message is delivered one or more times, and a message is never silently dropped. Duplicates happen when a consumer finishes the work but crashes before the ack reaches the broker, so the broker redelivers. Most queue systems default to this guarantee, and the common fix is to make consumers idempotent rather than to pay for stronger delivery.

## 8: What is at-most-once delivery and when would you accept it?

At-most-once delivery means a message is delivered zero or one times. The broker does not retry, so a crash can lose the message. It fits data where losing a sample is acceptable, such as a metrics heartbeat or a cache hint that the next event will refresh. For business events such as payments, it is the wrong choice.

## 9: What is exactly-once delivery and why is it hard to guarantee end to end?

Exactly-once delivery means each message has one visible effect. The network and the broker cannot guarantee that alone, because the consumer can finish the work and fail before the ack arrives. Systems get close by combining at-least-once delivery with deduplication and idempotent writes. SQS FIFO has an exactly-once processing feature within a short deduplication window, but it does not cover your database write.

## 10: What is an exchange in RabbitMQ and what does it do?

An exchange is the entry point for publishers in RabbitMQ. Producers never send messages straight to a queue. They publish to an exchange with a routing key, and the exchange uses its bindings to decide which queues receive the message. This keeps the routing rules in the broker, so you can change where messages go without changing the producers.

## 11: What are the main exchange types in RabbitMQ?

The four main types are direct, fanout, topic and headers. A direct exchange routes to queues whose binding key equals the routing key. A fanout exchange copies every message to all bound queues and ignores the key. A topic exchange matches the routing key against wildcard patterns, where `*` matches one word and `#` matches zero or more. A headers exchange routes by message header values instead of the key.

## 12: What is a binding and a routing key in RabbitMQ?

A binding links an exchange to a queue and can carry a binding key. A routing key is the string a publisher attaches to a message. The exchange compares the routing key with the binding keys to pick target queues. For example, a binding with key `order.*.created` on a topic exchange receives `order.eu.created` but not `order.eu.cancelled`.

## 13: What is a quorum queue in RabbitMQ and why is it the recommended queue type?

A quorum queue is a replicated queue type that uses the Raft consensus algorithm. Each queue has a leader and followers on different nodes, and a message is confirmed only after a majority of replicas store it. It survives node failures without losing acknowledged messages. RabbitMQ recommends quorum queues for most workloads that need durability and high availability.

## 14: Why are classic mirrored queues no longer a good choice in RabbitMQ?

Classic mirrored queues copied messages to other nodes asynchronously, so a failover could lose messages that were confirmed. RabbitMQ deprecated them in favour of quorum queues, and they were removed in RabbitMQ 4.0. New designs should use quorum queues, and migrations should move off mirrored queues before upgrading.

## 15: What is a durable queue and a persistent message in RabbitMQ?

A durable queue survives a broker restart, so its definition is kept on disk. A persistent message is written to disk, so it survives a restart too. Both are needed for a message to survive a restart. Quorum queues are always durable, and a persistent delivery mode is set with `persistent: true` in amqplib publish options.

## 16: What is prefetch (QoS) in RabbitMQ and why does it matter?

Prefetch limits how many unacknowledged messages the broker sends to one consumer at a time. Without it, the broker can push thousands of messages to a single slow consumer, which then holds them in memory while other consumers sit idle. In amqplib you set it with `channel.prefetch(10)`. Tune it to match how many messages one consumer can process at once.

## 17: What is a standard SQS queue and how does it differ from a FIFO queue?

A standard SQS queue offers nearly unlimited throughput with at-least-once delivery, and messages can arrive out of order. A FIFO queue keeps messages in the order they were sent within a message group, and it removes duplicates in a five-minute window. FIFO queues have lower throughput limits than standard queues, unless you turn on high throughput mode.

## 18: What is the visibility timeout in Amazon SQS?

When a consumer receives a message, SQS hides it from other consumers for the visibility timeout. If the consumer deletes the message before the timeout ends, the work is done. If not, the message becomes visible again and another consumer can pick it up. The default is 30 seconds, and the maximum is 12 hours. Set it longer than the usual processing time.

## 19: What is long polling in SQS and why use it?

Long polling means a `ReceiveMessage` call waits up to 20 seconds for messages before it returns. Short polling returns immediately, often with empty responses, which costs requests and adds load for no gain. Set `WaitTimeSeconds` to 20 on the receive call in most applications. You can set the default on the queue with the `ReceiveMessageWaitTimeSeconds` attribute.

## 20: What is a dead-letter queue?

A dead-letter queue (DLQ) holds messages that failed processing too many times. Instead of retrying forever, the broker or the consumer moves the message to a separate queue. Engineers can inspect it, fix the bug, and replay the messages. Every serious queue setup has a DLQ, because it stops poison messages from blocking the main queue.

## 21: What is Amazon SNS and how does it relate to SQS?

Amazon SNS is a managed pub/sub service. A publisher sends a message to an SNS topic, and SNS delivers a copy to each subscriber. Subscribers can be SQS queues, Lambda functions, HTTP endpoints, email addresses or mobile push targets. SQS is the buffer, and SNS is the fan-out layer that copies messages into those buffers.

## 22: What is the fan-out pattern with SNS and SQS?

Fan-out means one event reaches several independent consumers. You publish an `OrderPlaced` event to an SNS topic and subscribe one SQS queue for email, one for analytics and one for inventory. Each queue has its own retries and its own DLQ, so a slow analytics consumer does not slow the others down.

## 23: What is a message group ID in SQS FIFO queues?

A message group ID is a tag on each message in a FIFO queue. SQS guarantees ordering only within a group, and it can deliver messages from different groups in parallel. For example, using the customer ID as the group ID keeps each customer's events in order while different customers are processed concurrently.

## 24: What is BullMQ and what backing store does it use?

BullMQ is a Node.js job and message queue library. It stores jobs and their state in Redis, so you need a running Redis server, ideally one with persistence enabled. BullMQ is a library rather than a separate broker process, so producers and workers are normal Node.js code. It suits background jobs such as sending emails, generating reports or processing uploads.

## 25: What is a BullMQ job, queue and worker?

A queue is a named list of jobs in Redis. A job is one unit of work with a name, a data payload and options such as attempts or delay. A worker is a Node.js process that takes jobs from the queue and runs a processor function on each one. You add jobs with `queue.add()` and process them with `new Worker(name, processor, { connection })`.

## 26: What are the main job states in BullMQ?

A job moves through states such as `waiting`, `active`, `completed`, `failed` and `delayed`. Jobs with a priority wait in `prioritized`, and jobs that wait on child jobs sit in `waiting-children`. A job that throws goes back to `waiting` or `delayed` while attempts remain, and to `failed` when they run out. You can read counts with `queue.getJobCounts()`.

## 27: What is the difference between a message queue and a log such as Kafka?

A queue deletes a message after a consumer acknowledges it, and the broker tracks which consumer has what. A log keeps records in order for a retention period, and each consumer group keeps its own read position (offset). You can replay a log from any offset, while a queue is best for one-time work. Kafka is a log, while RabbitMQ and SQS are queues.

## 28: What is message retention and how long does SQS keep messages?

Message retention is how long SQS keeps a message that nobody has deleted. The default is 4 days, and you can set it between 1 minute and 14 days with the `MessageRetentionPeriod` queue attribute. After that period the message is removed, even if it never succeeded. A DLQ should have a longer retention than its source queue so engineers have time to inspect failures.

## 29: What is a message TTL in RabbitMQ and what happens to expired messages?

A message TTL sets how long a message can wait in a queue before it expires. You set it per queue with the `x-message-ttl` argument or per message with the `expiration` property. Expired messages are dropped, unless the queue has a dead-letter exchange, in which case they move there. TTL is useful for time-sensitive data such as one-time codes.

## 30: What is a poison message?

A poison message is one that always fails when a consumer processes it, usually because of bad data or a bug in the handler. Without protection, the consumer keeps taking it, failing and redelivering it, which blocks or slows the rest of the queue. The fix is to limit retries and send the message to a dead-letter queue after a set number of failures.

## 31: What is idempotency and why do message consumers need it?

An operation is idempotent when running it twice has the same effect as running it once. Because most queues deliver at least once, a consumer may see the same message twice. A consumer that charges a card or sends an email must check whether it already handled that message ID before it acts. Otherwise the customer gets charged twice.

## 32: What is backpressure in a queue based system?

Backpressure is a signal that a part of the system cannot keep up, so the other parts should slow down. A queue gives you a natural buffer, but the buffer can grow without limit. When the queue depth or the consumer lag keeps rising, you need a limit on producers, more consumers, or a rate limit on the work itself. Otherwise the backlog grows until messages age out or memory runs out.

## 33: How does a consumer group in a log differ from competing consumers on a queue?

In a log, each consumer group reads the full stream, and partitions are split among the members of the group. Each group keeps its own offset, so another group can read the same events. On a queue, competing consumers share one stream of messages, and each message goes to only one of them. Use consumer groups when several different services need the same events.

## 34: What are competing consumers and why do they help scale?

Competing consumers are several worker instances that read from the same queue. The broker hands each message to one free worker, so you scale throughput by adding workers. This works best when messages are independent. If the order matters or the work touches shared state, you need to plan for it, because workers run in parallel.

## 35: What is message ordering and when does it matter?

Ordering means messages are processed in the order they were sent. Standard SQS and most competing-consumer setups do not guarantee it, because redelivery and parallel workers change the order. It matters when later events depend on earlier ones, such as "item shipped" arriving before "order paid". For those cases use a FIFO queue, a single consumer per key, or make the handler tolerate out-of-order events.

## 36: What is a delayed message and how do you delay one in SQS?

A delayed message is hidden from consumers for a set time before it becomes visible. In SQS, you can set `DelaySeconds` on a standard queue to delay all messages, or on a single message with `SendMessageCommand`. The maximum delay is 15 minutes. FIFO queues support delay for the whole queue, but not per message, so use a scheduler for longer or per message delays.

## 37: What is the message size limit in SQS, SNS and RabbitMQ?

SQS and SNS limit each message to 256 KB, including attributes. RabbitMQ allows larger messages, but the broker has a configurable maximum, and very large messages slow down the broker and its memory use. For large payloads, store the data in object storage and send a reference, a pattern called the claim check.

## 38: What is a correlation ID and why attach one to messages?

A correlation ID is a unique value that travels with a request across all the messages it causes. When an order creates a payment message, an email message and an inventory message, they all carry the same ID. You can then search logs for that ID and follow the full flow. Many teams also set a separate message ID for deduplication.

## 39: What is the difference between a connection and a channel in RabbitMQ?

A connection is a TCP connection from your application to the broker. A channel is a lightweight virtual connection inside it, and most operations happen on channels. Opening many TCP connections is expensive, so share one connection per process and use channels for parallel work. Do not share one channel across threads, because channels are not thread safe.

## 40: What is fan-in and how does it differ from fan-out?

Fan-out sends one message to many consumers. Fan-in is the reverse: many producers or many queues feed into one consumer or one queue. An example is a dozen services that all send audit events to a single audit queue. Fan-in can become a bottleneck, so you may need several queues or partitions.

## 41: What is a heartbeat in RabbitMQ and why does it matter?

A heartbeat is a small packet that the client and broker exchange on each connection to show it is still alive. The default interval is 60 seconds. Without heartbeats, a dead network path can keep a connection open and hold messages that will never be acknowledged. Set the heartbeat in the connection URL, for example `amqp://user:pass@host?heartbeat=30`.

## 42: What are message attributes in SQS and SNS?

Message attributes are typed key-value pairs sent alongside the message body. Consumers and SNS filter policies can read them without parsing the body. For example, an attribute `eventType` with the value `order.created` lets a subscriber filter events before reading the payload. Attributes count toward the 256 KB message size limit.

## 43: What are the delivery protocols an SNS topic supports?

An SNS topic can deliver to SQS queues, AWS Lambda functions, HTTP and HTTPS endpoints, email, SMS, mobile push and Amazon Data Firehose. Each subscription uses one protocol. SQS and Lambda are the most common choices for backend services, because they add buffering and retries that plain HTTP delivery does not give you.

## 44: What is a retry in the context of queue consumers?

A retry is another attempt to process a message after the first attempt failed. The consumer can retry in place, or it can leave the message unacknowledged so the broker redelivers it. Retries help with temporary errors, such as a timeout from a dependency. They do not help with bad data, so pair them with a limit and a dead-letter queue.

## 45: What is job priority in BullMQ?

Priority lets a worker take higher priority jobs before lower priority ones. You set it with the `priority` option when adding a job, and lower numbers mean higher priority. Priority jobs are handled in a separate set, so they have a small extra cost compared to normal jobs. Use it for a few classes of work, such as password reset emails before weekly digests.

## 46: What is a message's delivery count and why do brokers track it?

The delivery count is how many times the broker has handed a message to a consumer. Brokers track it so they can stop poison messages. RabbitMQ quorum queues expose a `x-delivery-count` header, and SQS exposes the `ApproximateReceiveCount` attribute. Your consumer can read it to decide whether to log, alert or send the message to a DLQ.

## 47: What does queue depth tell you about a system?

Queue depth is the number of messages waiting to be processed. A short, stable depth means consumers keep up with producers. A depth that rises for a long time means consumers are slower than producers, or a consumer is stuck. Watch the age of the oldest message as well, because a queue can have few messages that are all very old.

## 48: What is the difference between a synchronous and an asynchronous request path, and where do queues fit?

In a synchronous path, the caller waits for the full result before it responds. In an asynchronous path, the caller gets an acknowledgement and the work happens later. Queues sit on the asynchronous side, so the API can return `202 Accepted` after it stores the request and publishes a message. Use synchronous calls when the user needs the result now, such as a login check.

## 49: What is the difference between an SQS message ID and a receipt handle?

The message ID identifies the message itself, and it stays the same across every delivery. The receipt handle is a token for one specific receive of the message. You must pass the latest receipt handle to `DeleteMessage` or `ChangeMessageVisibility`. If the message was received again, an older receipt handle no longer works.

## 50: What is the difference between a work queue and an event?

A work queue carries a request to do something, such as "generate invoice 4312". A consumer must do it, and only one consumer should. An event records something that already happened, such as "invoice 4312 was paid". Several services can react to an event, and the publisher does not care who listens. Naming and routing often reflect this difference, with commands sent to queues and events published to topics.

# Moderate Questions (51-100)

## 51: How would you model the messages for an order processing flow?

Model each message as a fact that happened, with a stable ID, a type, a timestamp, a correlation ID and only the data a consumer needs. Checkout publishes `order.placed`, payment publishes `payment.captured`, and fulfilment publishes `order.shipped`. Avoid sending the whole order object every time, because every consumer then depends on the full schema. Version the type or add a `schemaVersion` field so consumers can handle changes.

## 52: How do you choose between RabbitMQ, SQS and BullMQ for a new system?

Choose SQS when you run on AWS and want a managed service with no broker to operate, and pay per request. Choose RabbitMQ when you need flexible routing with exchanges, self-hosting, or protocols such as AMQP across many languages. Choose BullMQ when the work is background jobs inside a Node.js app that already uses Redis, and you want job features such as flows, priorities and repeatable jobs. The wrong choice is usually the one that adds an operational burden your team cannot carry.

## 53: How do you route messages by key with a topic exchange?

Declare a topic exchange, then bind each queue with a pattern. Publishers set the routing key to describe the event, such as `order.eu.created`. Patterns use `*` for one word and `#` for zero or more words, so `order.#` catches every order event.

```js
import amqp from "amqplib";

const conn = await amqp.connect(process.env.AMQP_URL);
const ch = await conn.createConfirmChannel();

await ch.assertExchange("orders", "topic", { durable: true });
await ch.assertQueue("billing.eu", {
  durable: true,
  arguments: { "x-queue-type": "quorum" },
});
await ch.bindQueue("billing.eu", "orders", "order.eu.*");

ch.publish(
  "orders",
  "order.eu.created",
  Buffer.from(JSON.stringify({ id: "o_1" })),
  {
    persistent: true,
    messageId: "o_1",
    contentType: "application/json",
  },
);
await ch.waitForConfirms();
```

## 54: How do you wire a fanout exchange to several consumer queues?

Declare a fanout exchange and bind one queue per consumer. Every publish is copied to all bound queues, and the routing key is ignored. Each queue then has its own consumers, retries and dead-letter exchange, so a failure in one consumer does not affect the others.

```js
await ch.assertExchange("user.events", "fanout", { durable: true });
for (const name of ["email.welcome", "analytics.ingest", "crm.sync"]) {
  await ch.assertQueue(name, {
    durable: true,
    arguments: { "x-queue-type": "quorum" },
  });
  await ch.bindQueue(name, "user.events", "");
}
```

## 55: How do you use a direct exchange with routing keys for task types?

A direct exchange sends a message to queues whose binding key matches the routing key exactly. It works well for task routing, such as sending `pdf` jobs to a pool of heavy workers and `thumbnail` jobs to a cheaper pool. Keep the set of keys small and documented, because a typo in a key silently sends the message nowhere. Use the mandatory flag or a fallback exchange to catch unroutable messages.

## 56: How do you use a headers exchange and when is it useful?

A headers exchange routes by comparing message headers with binding arguments, using an `x-match` value of `all` or `any`. It is useful when the routing decision depends on several attributes and you do not want to encode them all in one key. It is slower than topic routing and is less common in practice, so reach for it only when the key design gets awkward.

## 57: How do you publish reliably from a database transaction?

If you write to the database and then publish to the broker, a crash between the two can lose the message or publish one that was never saved. Wrapping both in a distributed transaction is rarely practical. The usual fix is the transactional outbox: write the event to an outbox table in the same database transaction, and let a separate relay publish it. The next question covers the details.

## 58: What is the transactional outbox pattern and how do you implement it with a queue?

In the outbox pattern, the business write and an `outbox` row commit together in one local database transaction. A relay process reads unsent rows, publishes them, and marks them as sent only after the broker confirms. Because the relay can publish twice after a crash, consumers must still be idempotent.

```js
await db.transaction(async (trx) => {
  await trx("orders").insert({ id, total });
  await trx("outbox").insert({
    id: randomUUID(),
    topic: "order.created",
    payload: JSON.stringify({ orderId: id, total }),
  });
});
```

## 59: How do you set up publisher confirms in amqplib?

Use a confirm channel with `conn.createConfirmChannel()`. Each publish gets a sequence number, and the broker later acknowledges it once the message is safe in the queue. Call `await ch.waitForConfirms()` after a batch, or pass a callback to `publish` for each message. If the broker nacks a message, your code should retry it or report the error, because the publish did not succeed.

## 60: How do you configure a dead-letter exchange in RabbitMQ?

Create a dead-letter exchange and a queue for the failed messages, then set `x-dead-letter-exchange` (and optionally `x-dead-letter-routing-key`) on the main queue. A message goes to the dead-letter exchange when a consumer rejects it without requeue, when it expires, or when the queue hits its length limit. Consumers reject with `ch.nack(msg, false, false)`.

```js
await ch.assertExchange("orders.dlx", "fanout", { durable: true });
await ch.assertQueue("orders.dead", {
  durable: true,
  arguments: { "x-queue-type": "quorum" },
});
await ch.bindQueue("orders.dead", "orders.dlx", "");

await ch.assertQueue("billing.eu", {
  durable: true,
  arguments: {
    "x-queue-type": "quorum",
    "x-dead-letter-exchange": "orders.dlx",
    "x-delivery-limit": 5,
  },
});
```

## 61: How do you set a delivery limit on a quorum queue?

Set the `x-delivery-limit` argument when you declare the quorum queue. When a message has been delivered that many times without an ack or with a requeue, RabbitMQ drops it or dead-letters it, depending on whether a dead-letter exchange is configured. This is the broker-side guard against poison messages. Pair it with a dead-letter exchange so you keep the message for inspection.

## 62: How do you consume from SQS with @aws-sdk/client-sqs v3 and delete messages after processing?

Call `ReceiveMessageCommand` with long polling, process each message, and delete it only after the work succeeds. If processing throws, leave the message alone so it becomes visible again after the visibility timeout. Keep the loop alive with error handling, because a single bad message should not stop the poller.

```js
import {
  SQSClient,
  ReceiveMessageCommand,
  DeleteMessageCommand,
} from "@aws-sdk/client-sqs";

const sqs = new SQSClient({ region: process.env.AWS_REGION });
const QueueUrl = process.env.ORDERS_QUEUE_URL;

async function pollOnce(handle) {
  const { Messages = [] } = await sqs.send(
    new ReceiveMessageCommand({
      QueueUrl,
      MaxNumberOfMessages: 10,
      WaitTimeSeconds: 20,
      VisibilityTimeout: 60,
      MessageSystemAttributeNames: ["ApproximateReceiveCount"],
    }),
  );

  for (const msg of Messages) {
    try {
      await handle(JSON.parse(msg.Body));
      await sqs.send(
        new DeleteMessageCommand({
          QueueUrl,
          ReceiptHandle: msg.ReceiptHandle,
        }),
      );
    } catch (err) {
      console.error(
        "processing failed, message will reappear",
        msg.MessageId,
        err,
      );
    }
  }
}
```

## 63: How do you choose a visibility timeout for a consumer?

Set the visibility timeout to a little more than the 99th percentile of your processing time, including retries of downstream calls. If it is too short, a slow message reappears while the first consumer still works, and you get duplicate processing. If it is too long, a crashed consumer holds its message for a long time before a retry. Measure processing time and set the value per queue.

## 64: How do you extend visibility for a long running job in SQS?

Call `ChangeMessageVisibilityCommand` with the receipt handle and a new timeout while the job is still running. Do this on a timer, such as every half of the timeout, and stop it when the job ends. If the job is long, consider splitting it into smaller messages instead, because a job that runs for hours is hard to retry.

```js
import { ChangeMessageVisibilityCommand } from "@aws-sdk/client-sqs";

const timer = setInterval(() => {
  sqs
    .send(
      new ChangeMessageVisibilityCommand({
        QueueUrl,
        ReceiptHandle: msg.ReceiptHandle,
        VisibilityTimeout: 120,
      }),
    )
    .catch((err) => console.error("could not extend visibility", err));
}, 60_000);

try {
  await longJob(msg);
} finally {
  clearInterval(timer);
}
```

## 65: How do you use batch receive and batch delete in SQS?

`ReceiveMessageCommand` returns up to 10 messages in one call, which lowers request cost and latency. For deletes, `DeleteMessageBatchCommand` removes up to 10 messages in one request, each with its own `Id` and receipt handle. The response lists failed entries separately, so check it instead of assuming every delete worked.

## 66: How do you configure a redrive policy on an SQS queue?

Set a `RedrivePolicy` on the source queue with the DLQ's ARN and a `maxReceiveCount`. After a message is received that many times without being deleted, SQS moves it to the DLQ. Set the DLQ's retention longer than the source queue so you have time to investigate.

```js
import { SetQueueAttributesCommand } from "@aws-sdk/client-sqs";

await sqs.send(
  new SetQueueAttributesCommand({
    QueueUrl: ORDERS_QUEUE_URL,
    Attributes: {
      RedrivePolicy: JSON.stringify({
        deadLetterTargetArn: DLQ_ARN,
        maxReceiveCount: "5",
      }),
    },
  }),
);
```

## 67: How do you handle partial failures in an SQS batch?

Process each message in a batch on its own, and delete only the ones that succeeded. If a single failure should not hold back the others, delete the good messages as you go instead of waiting for the whole batch. With a Lambda event source mapping that has `ReportBatchItemFailures` turned on, return a `batchItemFailures` list so only the failed messages are retried. Keep handlers idempotent, because a message can still be redelivered after it was processed.

## 68: How do you use SNS with SQS for fan-out and filter policies?

Subscribe each SQS queue to the SNS topic, and give the queue a policy that allows the topic to send to it. Add a filter policy on each subscription so the queue only gets the events it needs. Use raw message delivery if the consumer should read the original body instead of the SNS envelope.

```js
import {
  SNSClient,
  SubscribeCommand,
  SetSubscriptionAttributesCommand,
} from "@aws-sdk/client-sns";

const sns = new SNSClient({ region: process.env.AWS_REGION });

const { SubscriptionArn } = await sns.send(
  new SubscribeCommand({
    TopicArn: ORDERS_TOPIC_ARN,
    Protocol: "sqs",
    Endpoint: EMAIL_QUEUE_ARN,
  }),
);
await sns.send(
  new SetSubscriptionAttributesCommand({
    SubscriptionArn,
    AttributeName: "FilterPolicy",
    AttributeValue: JSON.stringify({ eventType: ["order.created"] }),
  }),
);
```

## 69: How do you handle retries with exponential backoff and jitter in a consumer?

Retry only errors that may succeed later, such as timeouts and 503 responses. Wait a bit longer after each attempt, for example `base * 2^attempt`, capped at a maximum, and add random jitter so many consumers do not retry at the same moment. Stop after a fixed number of attempts and send the message to the DLQ.

```js
function backoffWithJitter(attempt, baseMs = 500, capMs = 60_000) {
  const exp = Math.min(capMs, baseMs * 2 ** attempt);
  return Math.floor(Math.random() * exp);
}
```

## 70: How do you configure attempts and backoff in BullMQ?

Pass `attempts` and `backoff` when adding a job. The built-in `exponential` type doubles the delay each time, and `fixed` keeps the same delay. Retries wait in the delayed state, so they do not block other jobs. Throw `UnrecoverableError` from the processor when a retry will never help, so the job fails at once.

```js
import { Queue } from "bullmq";

const emails = new Queue("email", { connection });

await emails.add(
  "welcome",
  { userId: 42 },
  {
    attempts: 5,
    backoff: { type: "exponential", delay: 2000 },
    removeOnComplete: { age: 3600 },
    removeOnFail: { count: 1000 },
  },
);
```

## 71: How do you make a BullMQ worker idempotent?

Use a deterministic `jobId` when you add jobs, so BullMQ ignores a second add with the same ID while the first job exists. Inside the processor, record the work's outcome under a key such as the job ID and check it before acting. Retries and stalled-job recovery can run a job twice, so the processor must tolerate that.

```js
await queue.add("charge", { orderId }, { jobId: `charge:${orderId}` });

new Worker(
  "charge",
  async (job) => {
    const done = await db.processed.findUnique({ where: { id: job.id } });
    if (done) return done.result;
    const result = await chargeCard(job.data);
    await db.processed.create({ data: { id: job.id, result } });
    return result;
  },
  { connection },
);
```

## 72: How do you rate limit a BullMQ queue?

Pass a `limiter` option to the `Worker` with `max` jobs per `duration` in milliseconds. The limit applies across all workers that share the queue, because the count is kept in Redis. Use it to respect a provider limit, such as 100 emails per second. Rate limits cap the rate of a worker, so they do not reorder jobs.

```js
new Worker("email", sendEmail, {
  connection,
  limiter: { max: 100, duration: 1000 },
});
```

## 73: How do you schedule a repeating job in BullMQ?

Use a job scheduler with `upsertJobScheduler`. It creates or updates one scheduled job with a cron `pattern` or a fixed `every` interval, and the scheduler survives restarts because its state is in Redis. Use a stable scheduler ID, so redeploys update the schedule rather than adding a new one.

```js
await reportQueue.upsertJobScheduler(
  "daily-revenue",
  { pattern: "0 9 * * *", tz: "Europe/Berlin" },
  { name: "revenue-report", data: { region: "eu" } },
);
```

## 74: How do you tune concurrency for BullMQ workers?

The `concurrency` option sets how many jobs one worker process runs at once. Set it by the resource each job uses, such as database connections or CPU, not by the number of queue jobs. Scale out with more worker processes for more throughput, and keep the total concurrency under the limits of the systems the jobs call.

## 75: How do you split email, SMS and push notifications into separate queues?

Give each channel its own queue, worker pool and rate limit. A slow email provider then does not delay SMS codes, and you can scale each pool to its own volume. Route by channel at the producer, or through a topic exchange or SNS filter, so one event can produce work in several queues. Each queue should also have its own DLQ.

## 76: How do you handle a poison message in a production queue?

Stop the message from being retried forever. Set a retry limit in the broker (`maxReceiveCount` for SQS, `x-delivery-limit` for RabbitMQ quorum queues) or in your consumer, and send the message to a DLQ once the limit is reached. Alert on the first few entries, because a new kind of failure usually means a bug or a bad producer. Keep the original message and its error details so you can fix the cause and replay it.

## 77: How do you use a FIFO queue to process per-customer events in order?

Set the customer ID as the `MessageGroupId`, so each customer's events stay in order while different customers run in parallel. Set a deduplication ID on each message, so SQS drops retries of the same send. The consumer must still handle a failed message by blocking that group, which is how FIFO keeps the order. A stuck message in one group holds back that group only, not the whole queue.

## 78: How do you deduplicate messages in SQS FIFO with content-based deduplication versus explicit IDs?

Content-based deduplication hashes the message body, so two identical bodies sent within five minutes are treated as one. This is simple but fails when the body contains a timestamp or a random field, because identical events then look different. An explicit `MessageDeduplicationId` is safer, because you set the ID from the business event, such as the order ID plus the event type. Use explicit IDs for any event that producers may retry.

## 79: How do you debug a queue that keeps growing while the consumers look healthy?

Check whether the consumers are actually receiving messages, because a consumer can be connected to the wrong queue, vhost or region. Look at unacknowledged counts, which show messages handed out but not finished. Check the processing time per message, since a slow downstream call can make consumers look busy while throughput stays low. Finally, check the DLQ and retry counts, because retries can silently fill the main queue.

## 80: How do you monitor a message queue?

Track queue depth, the age of the oldest message, and the rate of messages in and out. Add processing time per message, error and retry counts, DLQ depth, and the number of connected consumers. Alert on the age of the oldest message rather than only on depth, because age tells you the users are waiting. Use these numbers to decide when to add consumers.

## 81: How do you test consumers and message flows locally?

Run the real broker in Docker, such as `rabbitmq:4-management` for RabbitMQ and Redis for BullMQ. For SQS and SNS, run LocalStack so your code uses the same SDK calls it uses in production. Write integration tests that publish a message, wait for the consumer, and check the database. Mock the broker only for unit tests of pure handler logic, because mocks hide problems with acks, retries and visibility.

## 82: How do you handle schema changes in messages?

Change messages in a backward compatible way: add optional fields, never rename or remove a field that a consumer still reads, and set a `schemaVersion` on each message. Consumers should ignore fields they do not know. During a breaking change, publish the old and new versions side by side until every consumer has moved. Contract tests between the producer and each consumer catch changes that would break a consumer before deploy.

## 83: How do you size a RabbitMQ prefetch count?

Start from the work rate: the number of messages a consumer completes per second multiplied by the round trip time to the broker gives a rough number of messages that must be in flight to keep the consumer busy. For fast messages, prefetch values of tens or hundreds work well. For slow jobs that run for seconds, use a prefetch of one or a few, so a slow consumer does not hold a big batch while others sit idle. Measure throughput and adjust.

## 84: How do you handle large payloads with the claim check pattern?

The claim check pattern stores the large payload in object storage, such as S3, and puts only a reference in the message. The consumer fetches the object when it needs it. This keeps messages under the 256 KB limit and keeps the broker fast. Make sure the stored object lives at least as long as the message can be retried, or the retry will fail.

## 85: How do you run a multi-step order flow as a saga with queues?

A saga splits a business transaction into local steps, and each step has a compensating action for when a later step fails. In orchestration, a coordinator sends a command for each step and reacts to replies. In choreography, each service listens for events and publishes the next one, with no central coordinator. Orchestration is easier to follow, and choreography has fewer moving parts. Either way, every step must be idempotent and every compensation must be safe to retry.

## 86: How do you implement request-reply over a queue?

The requester sends a message with a `replyTo` queue name and a correlation ID. The responder sends its answer to the `replyTo` queue and copies the correlation ID, so the requester can match the reply to its request. In RabbitMQ, a short-lived exclusive queue works for each requester. Set a timeout on the requester side, because a responder can crash, and the reply may never come.

## 87: How do you shut down a consumer gracefully so it does not lose work?

Stop taking new messages first, then let the in-flight work finish and acknowledge it, and only then exit. In RabbitMQ, cancel the consumer with `ch.cancel(consumerTag)` and close the channel after pending acks. In SQS, stop the receive loop and wait for the current batch. BullMQ's `await worker.close()` waits for active jobs to finish before it resolves. Set a deadline, so a stuck job does not block a deployment forever.

## 88: How do you avoid a thundering herd when a dependency recovers?

When a dependency comes back, every consumer that was waiting may retry at the same moment and knock it over again. Add jitter to retry delays, so the retries spread out. Raise consumer concurrency slowly after recovery instead of all at once. A circuit breaker that reopens in steps also helps, because it lets a few requests through first.

## 89: How do you use BullMQ flows with parent and child jobs?

A flow is a tree of jobs in which a parent runs only after all its children complete. Use `FlowProducer` to add the whole tree in one atomic call, and read the children's results inside the parent's processor with `job.getChildrenValues()`. This suits steps such as "generate images, then build a PDF, then email it". Children can live in different queues, so each step can have its own workers.

```js
import { FlowProducer } from "bullmq";

const flows = new FlowProducer({ connection });

await flows.add({
  name: "send-report",
  queueName: "reports",
  data: { reportId: 7 },
  children: [
    {
      name: "render-chart",
      queueName: "charts",
      data: { reportId: 7, kind: "bar" },
    },
    { name: "fetch-data", queueName: "data", data: { reportId: 7 } },
  ],
});
```

## 90: How do you prioritize some jobs over others across queues?

Give urgent work its own queue with its own worker pool, and give that pool a share of the capacity. A shared queue with priorities works only inside one queue, so priorities do not guarantee that urgent work runs ahead of a long backlog in another queue. In BullMQ, the `priority` option orders jobs within one queue. Keep the number of priority levels small, because each one adds work for the queue.

## 91: How do you set up a dead-letter queue for BullMQ failed jobs?

BullMQ has no built-in DLQ, so build one with the `failed` event. When a job has used all its attempts, add a copy of it to a separate `dead-letters` queue with the error, and keep the original as failed for inspection. Check `job.attemptsMade` against `job.opts.attempts` so you do not copy a job that will still retry.

```js
import { Queue, Worker } from "bullmq";

const deadLetters = new Queue("dead-letters", { connection });
const worker = new Worker("email", sendEmail, { connection });

worker.on("failed", async (job, err) => {
  if (!job || job.attemptsMade < job.opts.attempts) return;
  await deadLetters.add("email-failed", {
    originalQueue: "email",
    name: job.name,
    data: job.data,
    error: err.message,
  });
});
```

## 92: How do you control retention of completed and failed jobs in BullMQ?

Completed and failed jobs stay in Redis until you remove them, and they use memory. Set `removeOnComplete` and `removeOnFail` when you add jobs, with an age limit, a count limit or both. Keep failed jobs longer than completed ones, because you need them for debugging. Do this by default at the queue level with `defaultJobOptions`, so every job gets the same policy.

## 93: How do you use an SNS FIFO topic with SQS FIFO queues?

SNS FIFO topics have names ending in `.fifo` and can deliver only to SQS FIFO queues. Each message needs a `MessageGroupId` and a `MessageDeduplicationId`, and the group ID carries through to each subscribed queue. Use this when you need ordered fan-out, such as order events that several services must see in sequence.

## 94: How do you handle clock skew and delayed messages?

Do not rely on the sender's clock to decide when a message is due. Store the due time as an absolute UTC timestamp, and compute the remaining delay on the sender side just before publishing. A broker's delay or TTL counts from the broker's clock, so skew between machines can make a delay fire early or late. Use a scheduler that checks due times, and accept small errors measured in seconds.

## 95: How do you pick between push and pull consumers?

A push consumer receives messages as the broker sends them, such as a RabbitMQ consumer with prefetch or a Lambda function behind an event source. It gives low latency with little code. A pull consumer asks for messages when it is ready, such as an SQS poller or a BullMQ worker. Pull gives the consumer full control of its rate and batch size, and it is easier to pause or drain. Choose push for low latency and pull for control over load.

## 96: How do you connect RabbitMQ to a Node.js app with reconnect logic?

Connections drop during broker restarts and network issues, so the app must rebuild its connection, channel and topology when that happens. Keep one function that connects, declares the queues and starts consuming, and call it again when the connection closes. Use a delay between attempts so a down broker does not get hammered. The sample below does this in a simple form.

```js
import amqp from "amqplib";

async function start() {
  try {
    const conn = await amqp.connect(process.env.AMQP_URL);
    conn.on("error", (err) =>
      console.error("amqp connection error", err.message),
    );
    conn.on("close", scheduleRestart);

    const ch = await conn.createChannel();
    await ch.assertQueue("billing.eu", {
      durable: true,
      arguments: { "x-queue-type": "quorum" },
    });
    await ch.prefetch(20);
    await ch.consume("billing.eu", (msg) => handle(ch, msg));
  } catch (err) {
    console.error("amqp setup failed", err.message);
    scheduleRestart();
  }
}

function scheduleRestart() {
  setTimeout(start, 5000);
}
```

In production, add a guard so only one restart is scheduled at a time, because an error and a close can both trigger one.

## 97: How do you send messages across accounts or regions with SNS and SQS?

SNS can deliver to an SQS queue in another account or region. The queue needs a policy that allows the topic's ARN to send messages, and the subscriber creates the subscription. Cross-region delivery adds latency and data transfer cost, so keep the consumer near the data it needs. Use a separate queue per account or region, so a permission problem in one does not affect the others.

## 98: What are the trade-offs of a queue in front of a database writer?

A queue smooths write spikes, so the database sees a steady rate instead of a burst. The cost is latency, because the write happens later, and the user may not see their change right away. Reads after a write may return old data, so the UI must handle that. Batch inserts in the consumer help throughput, but the queue can grow large during an outage, so watch its depth and age.

## 99: How do you throttle consumers in SQS and RabbitMQ when there is no built-in rate limit?

SQS has no rate limit on delivery, and RabbitMQ limits only in-flight messages through prefetch. Control the rate in the consumer. Use a token bucket or a concurrency limit around the downstream call, and set the number of poller or consumer instances to match the downstream capacity. Set the batch size and prefetch to small values for slow dependencies.

## 100: How do you move a slow synchronous HTTP call behind a queue without breaking the client?

Return `202 Accepted` with a job ID and a status URL as soon as the request is stored and published. The client then polls the status URL, or the service calls a webhook when the work is done. Store the job state in a database so the status endpoint can answer at any time. Document the new flow for clients, because a call that once returned the result now returns only an acknowledgement.

# Advanced Questions (101-150)

## 101: How do quorum queues replicate messages and what does Raft mean for failover?

Each quorum queue runs its own Raft group. One replica is the leader, and the others are followers. A publish is confirmed to the producer only after a majority of replicas have written it to their logs. If the leader's node fails, the remaining replicas elect a new leader from the most up-to-date followers, so confirmed messages survive. A cluster with three replicas tolerates one failure, and five replicas tolerate two.

## 102: What trade-offs come with quorum queues compared to classic queues?

Quorum queues trade speed for safety. Each publish waits for a majority, so latency is higher and throughput per queue is lower than a classic queue on one node. They also use more memory and disk, because each replica keeps a copy. Some features are missing, such as non-durable and exclusive queues, global prefetch, and some queue arguments. Choose quorum queues for data you cannot lose, and classic queues only for transient work where a loss is acceptable.

## 103: How do RabbitMQ memory and disk alarms affect publishers?

RabbitMQ watches its memory use against a high watermark, which defaults to a share of the machine's RAM, and it watches free disk space against a limit. When either is crossed, the broker raises an alarm and blocks connections that publish, so the broker stops taking new messages. Consumers keep running and drain the backlog. Monitor these alarms, and size the cluster so alarms are rare, because a blocked publisher can stall a whole service.

## 104: What are RabbitMQ streams and when do they beat classic queues?

A stream is a replicated, append-only log inside RabbitMQ. Messages stay after they are read, and each consumer chooses where to start with an offset. Streams beat queues when many consumers need the same messages, when they need to replay history, or when throughput is very high. They are a poor fit for classic task queues, where you want each message removed after one successful consumer, and for workloads that need per-message redelivery and routing features.

## 105: How do you scale a RabbitMQ cluster and place queue leaders?

Each queue lives on one node as its leader for classic queues, or on one leader plus replicas for quorum queues. A cluster does not spread a single queue across nodes, so one hot queue is limited by its leader. Spread the queues across nodes with the `queue-leader-locator` setting (for example `balanced`), and split a hot workload into several queues or streams. Add nodes to host more queues, and split hot queues by key to add throughput.

## 106: What causes head-of-line blocking in a queue and how do you avoid it?

Head-of-line blocking happens when one slow or failing message holds up everything behind it. In a strictly ordered queue, a message that keeps failing blocks the messages after it, even if they are fine. To avoid it, set a retry limit and send failing messages to a DLQ or a retry queue, so the main queue keeps moving. Use separate queues or message groups for independent keys, so one customer's stuck message does not block the rest.

## 107: How does SQS scale and what are the throughput limits of standard versus FIFO queues?

Standard SQS queues scale with almost no configuration, because SQS partitions the work across its own fleet, and throughput is effectively unlimited for most use cases. FIFO queues have lower limits: without batching, each FIFO API action is limited to a few hundred operations per second, and batching raises that. Check the current quotas for your region, because they change. Design FIFO workloads around message groups, so the parallelism comes from many groups rather than from one queue.

## 108: What is SQS high throughput FIFO mode and when do you turn it on?

High throughput FIFO mode lets a FIFO queue handle far more messages per second than the default FIFO limit, by applying the message group and deduplication scope per group rather than per queue. You turn it on when a FIFO queue has many message groups and the default limit is a bottleneck. The ordering guarantee stays per group, so check that your deduplication IDs still give the right behavior with the new scope.

## 109: How does SQS deliver messages at least once and how do duplicates show up in practice?

Standard SQS queues are at least once, so a message can be delivered more than once, even without a failure, because the service stores messages on many servers. Duplicates also appear when a consumer's delete fails or the visibility timeout expires during processing. You see them as the same message ID received twice, and `ApproximateReceiveCount` above one. The consumer must be idempotent, because the queue cannot guarantee exactly one delivery.

## 110: What happens to in-flight messages when a consumer crashes in SQS and RabbitMQ?

In SQS, a message a crashed consumer received stays hidden until its visibility timeout expires, then it becomes visible to another consumer. In RabbitMQ, the broker sees the closed connection and returns every unacknowledged message on that channel to the queue, marked as redelivered. Both give at-least-once behavior, so the cost of a crash is a duplicate attempt. Set timeouts and prefetch values so that a crash does not hold a large batch for too long.

## 111: How does the SQS extended client pattern handle large payloads?

The extended client pattern stores a large payload in S3 and sends a small pointer message to SQS. The consumer reads the pointer and fetches the object. This lets applications pass payloads much larger than the 256 KB SQS limit. The official library is Java-first, so a Node.js service usually implements the same claim check pattern itself, with a bucket lifecycle rule that keeps the objects longer than the queue retention period.

## 112: How do you secure SQS and SNS with IAM, KMS and TLS?

Grant the smallest set of IAM actions to each producer and consumer role, and scope them to specific queue and topic ARNs. Add a queue policy that denies requests without TLS by checking `aws:SecureTransport`, and limit which accounts and services can send to the queue. Turn on server-side encryption with a customer managed KMS key for sensitive data, and remember that consumers also need `kms:Decrypt` on that key. Log access with CloudTrail for audits.

## 113: How do you secure RabbitMQ with TLS, users, vhosts and permissions?

Enable TLS for client connections and for the inter-node traffic, and disable plain AMQP on public networks. Create one user per service with no default guest account, and give each user permissions limited to its vhost, queues and exchanges with regex patterns for configure, write and read. Separate environments and tenants with vhosts. Keep the management interface off the public internet, and rotate credentials and certificates on a schedule.

## 114: What are the failure modes of SNS to SQS delivery and how do you recover?

SNS retries delivery to SQS for a period, but a permission error on the queue policy or a deleted queue stops delivery, and the message is lost unless the subscription has a redrive policy. Filter mismatches look like loss because the message is never delivered to that queue. Set a DLQ on the subscription with a redrive policy, monitor the failed delivery metrics, and test the queue policy after each change to the topic or the queue.

## 115: How do you design a multi-region event system with SNS and SQS?

SNS and SQS are regional, so each region needs its own topic and queues, and events cross regions only by explicit subscription or replication. Decide which region owns each event type, and avoid two regions writing the same record without a conflict rule. Replicate only the events a region needs, and expect higher latency and cost for each cross-region hop. Test a regional outage by pointing producers at the backup region, and check that consumers drain the old queues.

## 116: How does BullMQ store state in Redis and what are the risks?

BullMQ keeps each job as a Redis hash, and each state, such as waiting or delayed, as a list or sorted set. Jobs are moved between these structures with atomic Lua scripts. The main risk is that Redis holds all the state in memory, so the queue is only as durable as Redis persistence settings. Losing Redis data can lose jobs, so enable AOF persistence, run a replica, and back up the data where losing jobs matters.

## 117: How does BullMQ handle stalled jobs and how do you tune lockDuration?

While a worker processes a job, it holds a lock on that job and renews it. If the worker dies or blocks the event loop, the lock expires, and BullMQ marks the job as stalled and moves it back to waiting so another worker can take it. `lockDuration` sets how long a lock lasts, and the default is 30 seconds. Set it above the longest time the event loop can be blocked, and keep CPU-heavy work off the main thread, or use sandboxed processors.

## 118: What happens to BullMQ when Redis fails over or restarts?

Workers and producers reconnect when Redis returns, but writes that were acknowledged only by the old primary can be lost if replication was asynchronous. Jobs that were active at the time can stall and be recovered after the lock expires, so they may run twice. Use a managed Redis with synchronous persistence where possible, keep processors idempotent, and monitor for stalled job counts after each failover.

## 119: How do you scale BullMQ across many worker processes and machines?

Run many worker processes that all connect to the same Redis and the same queue name. BullMQ shares the work among them, so you scale by adding processes. Keep concurrency per process moderate, and scale out for more throughput. Put the Redis server on a fast network, and check its CPU and command rate, because at high throughput Redis becomes the bottleneck before the workers do. For a Redis cluster, queue names must use hash tags so that all keys for one queue land on the same shard.

## 120: How do you keep BullMQ Redis memory bounded?

Set `removeOnComplete` and `removeOnFail` with age and count limits on every job, or set them as queue defaults. Set Redis `maxmemory-policy` to `noeviction`, because an eviction policy can delete queue keys and corrupt job state. Watch memory use and the number of keys, and alert before the limit. Large job payloads inflate memory too, so store big data elsewhere and pass a reference.

## 121: How do you design effectively-once side effects on top of at-least-once transport?

Combine an idempotency key with an atomic record of the effect. The key comes from the business event, and the consumer writes it to a table with a unique constraint in the same database transaction as the side effect. If the insert fails because the key exists, the consumer skips the work. For external calls such as payments, pass the same idempotency key to the provider so it does not charge twice.

## 122: How do you design an inbox pattern for consumers?

An inbox table stores the IDs of messages a consumer has handled. When a message arrives, the consumer starts a transaction, inserts the message ID into the inbox, applies the business change, and commits. A duplicate fails the insert and is ignored. The inbox is the consumer-side twin of the outbox, and it works with any broker that delivers at least once.

```js
await db.transaction(async (trx) => {
  const inserted = await trx("inbox")
    .insert({ message_id: msg.messageId, consumed_at: new Date() })
    .onConflict("message_id")
    .ignore();
  if (inserted.rowCount === 0) return;
  await trx("invoices").where({ id: msg.invoiceId }).update({ status: "paid" });
});
```

## 123: How do you handle out-of-order events in an event-driven system?

Do not assume the order of arrival matches the order of events. Put a version or sequence number on each entity's events, and apply an event only when its version is newer than the stored one. Keep events that arrive too early in a holding area until the missing one shows up, or fetch the current state from the producer. State machines help, because an illegal transition such as "shipped" before "paid" can be rejected and retried later.

## 124: Design a notification system for 10 million users with queues.

Start with an intake API that accepts a notification request and writes it to a database with an idempotency key. A fan-out worker expands the request into per-user jobs in batches, filters by the user's preferences and quiet hours, and publishes one message per channel. Each channel (email, SMS, push) has its own queue, worker pool and provider rate limit, and each message carries a notification ID. Delivery status goes back into the database, and failed sends move to a DLQ after retries with jitter. Monitor queue age per channel, provider error rates, and the cost per message.

## 125: Design an order processing pipeline that survives a payment provider outage.

Accept the order and store it as pending, so the customer gets a fast response and the order is never lost. A payment worker sends a charge with an idempotency key, and when the provider is down, it retries with exponential backoff using delayed messages, and a circuit breaker stops calls for a while. Stock is reserved in the same flow, and a timeout releases it if payment never finishes. A reconciliation job compares orders and provider records after the outage, and customers get an email if an order is still pending after a set time.

## 126: Design a webhook delivery service with retries, backoff and tenant isolation.

Store each outgoing event in a database, and create one delivery job per subscriber endpoint. Use a separate queue or worker pool per tenant tier, or a per-tenant rate limit, so one noisy customer cannot starve the others. Retry with exponential backoff and jitter for a few days, then mark the endpoint as failing and pause it. Sign each request with an HMAC secret, set a short timeout on each call, and give customers a log of attempts and a replay button.

## 127: Design an image or video processing pipeline with a queue.

Upload the original file straight to object storage with a presigned URL, and publish a message with the object key. A worker pool downloads the file, runs the transform, and writes the result back to storage, then publishes a completion event. Use separate queues for image and video work, because video jobs run far longer and need bigger machines. Set the visibility timeout or lock duration above the longest job, extend it while working, and make each step idempotent by writing outputs under deterministic keys.

## 128: Design a rate limited email sender that respects provider limits.

Put every email into a queue with a per-provider rate limit, such as a token bucket with the provider's allowed send rate. Workers take messages only when a token is available, so bursts wait in the queue rather than fail at the provider. Handle provider errors by class: a 429 or 5xx backs off and lowers the rate, while a permanent bounce marks the address and stops sending. Keep a suppression list, and send transactional email on a separate queue so marketing campaigns cannot delay password resets.

## 129: How do you choose between a queue such as RabbitMQ or SQS and Kafka for a given system?

Choose a queue when each message is a task that one worker should complete, when you need per-message retries, dead-lettering and delays, and when you do not need replay. Choose Kafka when many consumers need the same ordered event stream, when you need long retention and replay, or when you process very high volumes with stream processing. Queues scale by adding consumers, and Kafka scales by partitions, which set the maximum parallelism for a topic and can be increased but not reduced. Many systems use both, with Kafka for events and queues for tasks.

## 130: How do you migrate from a classic queue to quorum queues or from one broker to another?

For a RabbitMQ classic to quorum migration, create the new quorum queues under new names, point producers at them, and let consumers drain the old queue before they switch. Arguments such as `x-queue-type` cannot be changed on an existing queue, so a new name is required. For a move between brokers, run both in parallel behind a dual publisher, verify that consumers see the same messages, then cut over and remove the old path. Keep the old queue until its backlog is empty and its DLQ is reviewed.

## 131: How do you design queue topology for multi-tenant systems?

A queue per tenant gives strong isolation, separate limits and easy per-tenant replay, but it multiplies the number of queues the broker and your monitoring must handle. A shared queue with a tenant ID in each message is simpler and cheaper, but one large tenant can delay the rest. A common middle ground is shared queues for most tenants and dedicated queues for large or regulated ones. Add per-tenant rate limits in the consumer either way.

## 132: How do you drain a backlog when the consumers are slower than the producers for days?

First, confirm that the backlog is real work and that the consumers are not blocked. Scale consumers to the limit of the downstream services they call, not to the queue size. If the downstream cannot take more, a backlog is the correct state, so accept the delay and communicate it. Drain by adding consumers in steps, watch the age of the oldest message, and consider deferring low-value work so urgent messages go first.

## 133: How do you calculate the cost of SQS versus running RabbitMQ yourself?

For SQS, the main costs are requests (each receive, send and delete counts), data transfer and any S3 storage for large payloads. Batching and long polling cut the request count sharply. For self-hosted RabbitMQ, the costs are the instances, storage for replicas, network, and the engineering time for upgrades, monitoring and on-call. Compare the monthly request count and the message volume against the total cost of running a cluster with spare capacity for failover.

## 134: How do you do capacity planning for a queue?

Start with three numbers: messages per second at peak, average and 99th percentile message size, and processing time per message. Work out how many consumers you need as peak rate times processing time, then add headroom for spikes and for failures. Check the broker: message size times rate gives the network load, and replicas multiply the write load. Test with a load generator that matches the real message mix before you trust the numbers.

## 135: How do you detect a poison message pattern across a fleet of consumers?

Log the message ID, the consumer version and the error type for every failure, and aggregate them. A poison pattern shows up when the same error type and the same producer or schema version appear across many messages, or when one message is retried on many workers. Alert on the rate of new error types, not only on the total error count. Quarantine the pattern by pausing the producer or the consumer for that type, rather than letting it spread.

## 136: How do you replay messages from a DLQ safely?

Fix the root cause first, deploy the fix, and then replay a small sample before the full batch. Replay must be idempotent, so the consumer can handle messages that already succeeded. Rate limit the replay, so it does not flood downstream services, and keep the original DLQ until the replay is confirmed. Record who replayed what and when, because replays affect business data. A small replay tool that reads from the DLQ and republishes with the same message ID is usually enough.

## 137: How do you keep ordering across retries and DLQ redrive?

Ordering breaks when a message fails, goes to the DLQ, and is replayed after newer messages have been processed. To keep order for a key, block the key's later messages while an earlier one is in retry, or hold the later ones in a per-key queue. After a redrive, check the version or sequence number before applying the event, so an old event cannot overwrite a newer state. Accept that some flows must be reconciled rather than strictly ordered.

## 138: How do you measure end-to-end latency across a queue?

Stamp each message with the time it was created at the producer, and compare that with the time the consumer finishes. Use the difference as the end-to-end latency, and split it into queue wait time (the time between publish and receive) and processing time. Use a clock source that is synchronized across machines, and report percentiles rather than averages, because a few slow messages hide behind the mean.

## 139: How do you protect a system from retry storms and message storms?

Limit retries with backoff and jitter, and cap the total retry rate with a retry budget, for example no more than 10 percent of traffic can be retries. When a downstream service fails, stop retrying and send work to a delayed queue instead. Rate limit producers that spike, and use per-tenant limits so one client cannot fill the shared queue. Keep an emergency switch to pause a queue's consumers without losing messages.

## 140: How do you pause a consumer with a circuit breaker when the dependency is down?

Wrap the downstream call in a circuit breaker that counts recent failures. When the failure rate passes a threshold, the breaker opens and the consumer stops calling the dependency. In the open state, it does not ack or drop the messages. It either waits, or it nacks them back to the queue with a delay. After a cool-down, the breaker lets a few test calls through, and it closes again when they succeed.

## 141: How do you schedule millions of delayed retries without creating a polling storm?

Avoid a worker that polls a table every second to find due items. Use the broker's native delay: a delayed queue per backoff step, or a delayed-message feature, so messages wake up on their own. Bucket the delays, for example into one-minute slots, so the number of wake-ups stays bounded.

## 142: How do you design alerts for a messaging system?

Alert on symptoms that users feel, such as the age of the oldest message in a user-facing queue, the DLQ growth rate, and the success rate of processing. Use thresholds on the age of messages rather than on queue depth, because a deep queue can be healthy when it drains quickly. Add an alert for consumers that count zero, since a dead consumer looks like a quiet queue. Keep the runbook for each alert next to it.

## 143: How do you propagate OpenTelemetry trace context through queue messages?

Inject the current trace context into the message headers or attributes when you publish, and extract it in the consumer before starting the processing span. In RabbitMQ, pass the headers in the message options. In SQS and SNS, use message attributes, because SNS filter policies can also read them. Create a span for the publish and one for the consume, linked to each other, so the trace shows the queue wait time as a gap between them.

## 144: How do you propagate backpressure from consumers back to the producer?

The broker does not tell producers that consumers are slow, unless the broker itself is under alarm. Build the signal yourself: expose queue depth or age through an API that producers check, return `429` or a retry-after value when the backlog passes a threshold, or have producers slow down based on acknowledged publishes. RabbitMQ publisher confirms also slow a producer that waits for each confirm, which gives a natural limit.

## 145: How do you protect a shared broker from an abusive producer?

Give each producer its own credentials and permissions, so a misbehaving client cannot publish to other queues. In RabbitMQ, set per-user connection and channel limits and use policies to cap queue length and message size. In SQS, use IAM and queue policies to limit senders, and watch per-producer send metrics. Put an API gateway or a rate limiter in front of any producer that accepts traffic from the internet.

## 146: How do you plan disaster recovery for a regional SQS or RabbitMQ outage?

For SQS, a regional outage stops the queue, so the plan is to publish to a secondary region with a dual-write or a failover switch, and drain the primary once it returns. For a RabbitMQ cluster, run it across availability zones with quorum queues and keep a standby cluster with a federated or shovel-based copy for the critical queues. Test the failover on a schedule, and measure the recovery point, meaning how many messages could be lost or duplicated.

## 147: How do you test failure modes for consumers and brokers?

Inject failures on purpose: kill a consumer mid-message, drop the broker connection, make a downstream call time out, and send duplicate messages. Check that messages are redelivered, that handlers are idempotent, and that the DLQ receives the poison ones. Run these tests in a staging environment with production-like volume, and add the most important ones to a regular game day. Record the results and fix what they show.

## 148: How do you version and evolve message contracts safely across many consumers?

Treat the message schema as a public API. Keep a schema registry or a shared schema package, add only backward compatible fields, and version the schema explicitly. Before a breaking change, publish both versions, move consumers one by one, and remove the old version only when no consumer reads it. Run contract tests in each consumer's CI against the latest schema, so a breaking change fails before it reaches production.

## 149: How do you handle data deletion requests such as GDPR when personal data sits in queues and logs?

Messages and DLQs can keep personal data longer than you expect, so keep personal fields out of messages where you can, and use IDs that point to a record you can delete. Set short retention on queues and DLQs that hold personal data, and purge or replay-filter them when a deletion request arrives. Log lines and traces also need a retention rule, and the claim check objects in S3 need a lifecycle policy that matches the deletion process.

## 150: Scenario: a queue backlog grows tenfold during a sale. What do you do in the first hour and afterwards?

In the first hour, check whether the consumers are running and whether the backlog is real work or a stuck consumer, then look at the downstream services for errors. Scale consumers up if the dependencies have room, and pause low-priority queues to free capacity for checkout and payment messages. Tell the business what delay customers will see. Afterwards, add autoscaling based on queue age, measure the peak, add rate limits for the downstream, and write down what made the backlog grow.
