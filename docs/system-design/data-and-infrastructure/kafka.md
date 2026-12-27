# System Design with Kafka Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers Kafka as a system design building block, including topics and partitions, ordering, delivery guarantees, outbox and CDC, event sourcing, stream processing, multi-region designs and failure modes. The answers target Apache Kafka 4.x, which runs in KRaft mode without ZooKeeper, and mention features from later 4.x releases where they matter. Code examples use KafkaJS for Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Apache Kafka and what problem does it solve in system design?](#1-what-is-apache-kafka-and-what-problem-does-it-solve-in-system-design)
- [2: What is the difference between a message queue and an event log?](#2-what-is-the-difference-between-a-message-queue-and-an-event-log)
- [3: What is a topic?](#3-what-is-a-topic)
- [4: What is a partition and why does Kafka split topics into partitions?](#4-what-is-a-partition-and-why-does-kafka-split-topics-into-partitions)
- [5: What is an offset?](#5-what-is-an-offset)
- [6: What is a broker?](#6-what-is-a-broker)
- [7: What is a Kafka cluster and how are brokers and partitions spread across it?](#7-what-is-a-kafka-cluster-and-how-are-brokers-and-partitions-spread-across-it)
- [8: What is a producer?](#8-what-is-a-producer)
- [9: What is a consumer and how does it read from a topic?](#9-what-is-a-consumer-and-how-does-it-read-from-a-topic)
- [10: What is a consumer group?](#10-what-is-a-consumer-group)
- [11: What is a record and what does it contain?](#11-what-is-a-record-and-what-does-it-contain)
- [12: What is a message key and what does it do?](#12-what-is-a-message-key-and-what-does-it-do)
- [13: How does Kafka choose the partition for a record?](#13-how-does-kafka-choose-the-partition-for-a-record)
- [14: Why does Kafka only guarantee order within a partition?](#14-why-does-kafka-only-guarantee-order-within-a-partition)
- [15: What is a replica and what is the leader of a partition?](#15-what-is-a-replica-and-what-is-the-leader-of-a-partition)
- [16: What is the in-sync replica set (ISR)?](#16-what-is-the-in-sync-replica-set-isr)
- [17: What does the replication factor control?](#17-what-does-the-replication-factor-control)
- [18: What does acks=all mean for a producer?](#18-what-does-acksall-mean-for-a-producer)
- [19: What is retention in Kafka?](#19-what-is-retention-in-kafka)
- [20: What is the difference between retention and log compaction?](#20-what-is-the-difference-between-retention-and-log-compaction)
- [21: What is log compaction and when would you use it?](#21-what-is-log-compaction-and-when-would-you-use-it)
- [22: What is consumer lag?](#22-what-is-consumer-lag)
- [23: How do consumers track their position, and what are committed offsets?](#23-how-do-consumers-track-their-position-and-what-are-committed-offsets)
- [24: Where does Kafka store committed offsets?](#24-where-does-kafka-store-committed-offsets)
- [25: What is a rebalance?](#25-what-is-a-rebalance)
- [26: What is the difference between publish and subscribe and a work queue in Kafka?](#26-what-is-the-difference-between-publish-and-subscribe-and-a-work-queue-in-kafka)
- [27: What role did ZooKeeper play in Kafka?](#27-what-role-did-zookeeper-play-in-kafka)
- [28: What is KRaft?](#28-what-is-kraft)
- [29: What is the controller in Kafka?](#29-what-is-the-controller-in-kafka)
- [30: What is a schema registry and why use one?](#30-what-is-a-schema-registry-and-why-use-one)
- [31: What is Kafka Connect?](#31-what-is-kafka-connect)
- [32: What is Kafka Streams?](#32-what-is-kafka-streams)
- [33: What is ksqlDB?](#33-what-is-ksqldb)
- [34: What is the difference between at-most-once, at-least-once and exactly-once delivery?](#34-what-is-the-difference-between-at-most-once-at-least-once-and-exactly-once-delivery)
- [35: Why is Kafka a good fit for event-driven architecture?](#35-why-is-kafka-a-good-fit-for-event-driven-architecture)
- [36: What is the difference between an event and a command in Kafka design?](#36-what-is-the-difference-between-an-event-and-a-command-in-kafka-design)
- [37: When would you choose Kafka over RabbitMQ or Amazon SQS?](#37-when-would-you-choose-kafka-over-rabbitmq-or-amazon-sqs)
- [38: How does Kafka store messages on disk?](#38-how-does-kafka-store-messages-on-disk)
- [39: Why is Kafka fast for sequential writes and reads?](#39-why-is-kafka-fast-for-sequential-writes-and-reads)
- [40: What is a batch and why does it matter for throughput?](#40-what-is-a-batch-and-why-does-it-matter-for-throughput)
- [41: What is compression in Kafka and which codecs exist?](#41-what-is-compression-in-kafka-and-which-codecs-exist)
- [42: What does the consumer poll loop do?](#42-what-does-the-consumer-poll-loop-do)
- [43: What does auto.offset.reset do?](#43-what-does-autooffsetreset-do)
- [44: What is a dead letter topic?](#44-what-is-a-dead-letter-topic)
- [45: What is a retry topic?](#45-what-is-a-retry-topic)
- [46: What is the bootstrap server setting?](#46-what-is-the-bootstrap-server-setting)
- [47: How does the partition count relate to the number of consumers?](#47-how-does-the-partition-count-relate-to-the-number-of-consumers)
- [48: What are record headers?](#48-what-are-record-headers)
- [49: What timestamps does a Kafka record have?](#49-what-timestamps-does-a-kafka-record-have)
- [50: What is the difference between a producer acknowledgement and a consumer commit?](#50-what-is-the-difference-between-a-producer-acknowledgement-and-a-consumer-commit)

### Moderate Questions (51-100)

- [51: How do you choose the number of partitions for a new topic?](#51-how-do-you-choose-the-number-of-partitions-for-a-new-topic)
- [52: Why is increasing partitions on an existing keyed topic risky?](#52-why-is-increasing-partitions-on-an-existing-keyed-topic-risky)
- [53: How do you pick a partition key for an order events topic?](#53-how-do-you-pick-a-partition-key-for-an-order-events-topic)
- [54: What is a hot partition and how do you fix one?](#54-what-is-a-hot-partition-and-how-do-you-fix-one)
- [55: How do you configure a producer for durable writes?](#55-how-do-you-configure-a-producer-for-durable-writes)
- [56: What does enable.idempotence protect against?](#56-what-does-enableidempotence-protect-against)
- [57: How does the idempotent producer use sequence numbers?](#57-how-does-the-idempotent-producer-use-sequence-numbers)
- [58: What does max.in.flight.requests.per.connection do to ordering?](#58-what-does-maxinflightrequestsperconnection-do-to-ordering)
- [59: How do you set up a consumer for at-least-once processing?](#59-how-do-you-set-up-a-consumer-for-at-least-once-processing)
- [60: How do you make a consumer idempotent?](#60-how-do-you-make-a-consumer-idempotent)
- [61: When should a consumer commit offsets manually?](#61-when-should-a-consumer-commit-offsets-manually)
- [62: What does enable.auto.commit do and what are its pitfalls?](#62-what-does-enableautocommit-do-and-what-are-its-pitfalls)
- [63: How does the cooperative rebalance protocol reduce disruption?](#63-how-does-the-cooperative-rebalance-protocol-reduce-disruption)
- [64: What is the KIP-848 consumer rebalance protocol?](#64-what-is-the-kip-848-consumer-rebalance-protocol)
- [65: What is static group membership?](#65-what-is-static-group-membership)
- [66: What is max.poll.interval.ms and what happens when you exceed it?](#66-what-is-maxpollintervalms-and-what-happens-when-you-exceed-it)
- [67: How do you handle a poison message?](#67-how-do-you-handle-a-poison-message)
- [68: How do you design a retry topology without blocking a partition?](#68-how-do-you-design-a-retry-topology-without-blocking-a-partition)
- [69: How do you use a transactional producer in Node.js?](#69-how-do-you-use-a-transactional-producer-in-nodejs)
- [70: How do read-process-write transactions work across topics?](#70-how-do-read-process-write-transactions-work-across-topics)
- [71: What is read_committed isolation and how does it affect consumers?](#71-what-is-read_committed-isolation-and-how-does-it-affect-consumers)
- [72: What is the outbox pattern and how does it use Kafka?](#72-what-is-the-outbox-pattern-and-how-does-it-use-kafka)
- [73: How do you publish events from a database transaction without a dual write?](#73-how-do-you-publish-events-from-a-database-transaction-without-a-dual-write)
- [74: What is the dual write problem?](#74-what-is-the-dual-write-problem)
- [75: How does Debezium use Kafka for change data capture?](#75-how-does-debezium-use-kafka-for-change-data-capture)
- [76: How do source and sink connectors run in Kafka Connect?](#76-how-do-source-and-sink-connectors-run-in-kafka-connect)
- [77: How do you use a schema registry with Avro or Protobuf?](#77-how-do-you-use-a-schema-registry-with-avro-or-protobuf)
- [78: What is schema evolution and which compatibility modes exist?](#78-what-is-schema-evolution-and-which-compatibility-modes-exist)
- [79: Which schema changes are backward compatible in Avro?](#79-which-schema-changes-are-backward-compatible-in-avro)
- [80: How do you version event contracts for consumers you do not control?](#80-how-do-you-version-event-contracts-for-consumers-you-do-not-control)
- [81: Which Kafka metrics matter most for day-to-day monitoring?](#81-which-kafka-metrics-matter-most-for-day-to-day-monitoring)
- [82: How do you diagnose growing consumer lag?](#82-how-do-you-diagnose-growing-consumer-lag)
- [83: What causes under-replicated partitions?](#83-what-causes-under-replicated-partitions)
- [84: How do you size retention for 30 days of events?](#84-how-do-you-size-retention-for-30-days-of-events)
- [85: How does tiered storage work in Kafka?](#85-how-does-tiered-storage-work-in-kafka)
- [86: Can you use delete and compact cleanup policies together?](#86-can-you-use-delete-and-compact-cleanup-policies-together)
- [87: How do you create a topic with specific settings from Node.js?](#87-how-do-you-create-a-topic-with-specific-settings-from-nodejs)
- [88: How do you set up event sourcing on top of Kafka?](#88-how-do-you-set-up-event-sourcing-on-top-of-kafka)
- [89: What is CQRS and how does Kafka help implement it?](#89-what-is-cqrs-and-how-does-kafka-help-implement-it)
- [90: How do you rebuild a read model from a topic?](#90-how-do-you-rebuild-a-read-model-from-a-topic)
- [91: How do you replay events without causing side effects?](#91-how-do-you-replay-events-without-causing-side-effects)
- [92: What are a Kafka Streams topology, KStream and KTable?](#92-what-are-a-kafka-streams-topology-kstream-and-ktable)
- [93: What is windowing in Kafka Streams?](#93-what-is-windowing-in-kafka-streams)
- [94: How do you handle late-arriving events in stream processing?](#94-how-do-you-handle-late-arriving-events-in-stream-processing)
- [95: What is a stream-table join?](#95-what-is-a-stream-table-join)
- [96: What is the default maximum message size in Kafka and how do you change it?](#96-what-is-the-default-maximum-message-size-in-kafka-and-how-do-you-change-it)
- [97: How do you replicate topics across clusters with MirrorMaker 2?](#97-how-do-you-replicate-topics-across-clusters-with-mirrormaker-2)
- [98: How does a dead letter queue differ from a retry queue in production?](#98-how-does-a-dead-letter-queue-differ-from-a-retry-queue-in-production)
- [99: How do you unit test a Kafka producer and consumer in Node.js?](#99-how-do-you-unit-test-a-kafka-producer-and-consumer-in-nodejs)
- [100: How do you secure a Kafka cluster with TLS and SASL?](#100-how-do-you-secure-a-kafka-cluster-with-tls-and-sasl)

### Advanced Questions (101-150)

- [101: How does the KRaft metadata log work at scale?](#101-how-does-the-kraft-metadata-log-work-at-scale)
- [102: What happens during a leader election, and what does unclean election risk?](#102-what-happens-during-a-leader-election-and-what-does-unclean-election-risk)
- [103: What does min.insync.replicas do with acks=all?](#103-what-does-mininsyncreplicas-do-with-acksall)
- [104: How does the high watermark work?](#104-how-does-the-high-watermark-work)
- [105: Why does Kafka rely on the operating system page cache?](#105-why-does-kafka-rely-on-the-operating-system-page-cache)
- [106: What limits the number of partitions a cluster can handle?](#106-what-limits-the-number-of-partitions-a-cluster-can-handle)
- [107: How do you design for ordering across multiple partitions?](#107-how-do-you-design-for-ordering-across-multiple-partitions)
- [108: Explain exactly-once semantics end to end and where it stops.](#108-explain-exactly-once-semantics-end-to-end-and-where-it-stops)
- [109: How do you get effectively-once writes to a relational database?](#109-how-do-you-get-effectively-once-writes-to-a-relational-database)
- [110: How do transaction coordinators and producer epochs fence old producers?](#110-how-do-transaction-coordinators-and-producer-epochs-fence-old-producers)
- [111: What is a zombie producer and how does Kafka stop it?](#111-what-is-a-zombie-producer-and-how-does-kafka-stop-it)
- [112: How does the group coordinator assign partitions?](#112-how-does-the-group-coordinator-assign-partitions)
- [113: How do you handle a network partition between brokers?](#113-how-do-you-handle-a-network-partition-between-brokers)
- [114: How would you design a multi-region Kafka deployment?](#114-how-would-you-design-a-multi-region-kafka-deployment)
- [115: What are the trade-offs between active-active and active-passive Kafka across regions?](#115-what-are-the-trade-offs-between-active-active-and-active-passive-kafka-across-regions)
- [116: How do you translate offsets during failover between clusters?](#116-how-do-you-translate-offsets-during-failover-between-clusters)
- [117: How do you design a global event pipeline with data residency rules?](#117-how-do-you-design-a-global-event-pipeline-with-data-residency-rules)
- [118: How would you design an order processing system on Kafka end to end?](#118-how-would-you-design-an-order-processing-system-on-kafka-end-to-end)
- [119: How would you design a real-time fraud detection pipeline on Kafka?](#119-how-would-you-design-a-real-time-fraud-detection-pipeline-on-kafka)
- [120: How would you design a notification system that fans out to millions of users?](#120-how-would-you-design-a-notification-system-that-fans-out-to-millions-of-users)
- [121: How would you design an activity feed with Kafka?](#121-how-would-you-design-an-activity-feed-with-kafka)
- [122: How would you design a change data capture pipeline for a large monolith's database?](#122-how-would-you-design-a-change-data-capture-pipeline-for-a-large-monoliths-database)
- [123: How would you design a payments ledger on Kafka and what can go wrong?](#123-how-would-you-design-a-payments-ledger-on-kafka-and-what-can-go-wrong)
- [124: How do you migrate from direct database writes to events without downtime?](#124-how-do-you-migrate-from-direct-database-writes-to-events-without-downtime)
- [125: How do you size a Kafka cluster for a target throughput?](#125-how-do-you-size-a-kafka-cluster-for-a-target-throughput)
- [126: How do you plan a rolling upgrade of Kafka brokers with minimal disruption?](#126-how-do-you-plan-a-rolling-upgrade-of-kafka-brokers-with-minimal-disruption)
- [127: How do you handle a breaking schema change on a long-lived topic?](#127-how-do-you-handle-a-breaking-schema-change-on-a-long-lived-topic)
- [128: How do you secure Kafka with ACLs and OAuth authentication?](#128-how-do-you-secure-kafka-with-acls-and-oauth-authentication)
- [129: How do you protect data at rest in Kafka?](#129-how-do-you-protect-data-at-rest-in-kafka)
- [130: How do you enforce multi-tenant isolation in a shared cluster?](#130-how-do-you-enforce-multi-tenant-isolation-in-a-shared-cluster)
- [131: How do client quotas work in Kafka?](#131-how-do-client-quotas-work-in-kafka)
- [132: How do you handle GDPR erasure requests in an immutable log?](#132-how-do-you-handle-gdpr-erasure-requests-in-an-immutable-log)
- [133: How does Kafka Streams keep state with changelog topics and RocksDB?](#133-how-does-kafka-streams-keep-state-with-changelog-topics-and-rocksdb)
- [134: How does Kafka Streams achieve fault tolerance and standby replicas?](#134-how-does-kafka-streams-achieve-fault-tolerance-and-standby-replicas)
- [135: How do you scale a Kafka Streams application and what limits it?](#135-how-do-you-scale-a-kafka-streams-application-and-what-limits-it)
- [136: What is the share groups feature (KIP-932) and when is it a better fit?](#136-what-is-the-share-groups-feature-kip-932-and-when-is-it-a-better-fit)
- [137: What trade-offs come with share groups for ordering?](#137-what-trade-offs-come-with-share-groups-for-ordering)
- [138: How do you run Kafka on Kubernetes with the Strimzi operator?](#138-how-do-you-run-kafka-on-kubernetes-with-the-strimzi-operator)
- [139: What causes consumer lag spikes that are not bugs in the consumer?](#139-what-causes-consumer-lag-spikes-that-are-not-bugs-in-the-consumer)
- [140: How do you find out why a message is missing from a downstream system?](#140-how-do-you-find-out-why-a-message-is-missing-from-a-downstream-system)
- [141: How do you handle large payloads with the claim check pattern?](#141-how-do-you-handle-large-payloads-with-the-claim-check-pattern)
- [142: What is backpressure in Kafka-based systems and how do you apply it?](#142-what-is-backpressure-in-kafka-based-systems-and-how-do-you-apply-it)
- [143: How do you handle a sudden tenfold traffic spike on a topic?](#143-how-do-you-handle-a-sudden-tenfold-traffic-spike-on-a-topic)
- [144: What does it cost to keep events forever compared with compaction?](#144-what-does-it-cost-to-keep-events-forever-compared-with-compaction)
- [145: How do you decide between Kafka and a database as the system of record?](#145-how-do-you-decide-between-kafka-and-a-database-as-the-system-of-record)
- [146: When would you choose Kafka Streams over a plain Node.js consumer service?](#146-when-would-you-choose-kafka-streams-over-a-plain-nodejs-consumer-service)
- [147: How would you test a Kafka pipeline for failure modes such as broker restarts and rebalances?](#147-how-would-you-test-a-kafka-pipeline-for-failure-modes-such-as-broker-restarts-and-rebalances)
- [148: What failure modes should you design for in a Kafka-based system?](#148-what-failure-modes-should-you-design-for-in-a-kafka-based-system)
- [149: What would you check first in a post-incident review of a Kafka outage?](#149-what-would-you-check-first-in-a-post-incident-review-of-a-kafka-outage)
- [150: How do you handle clock skew and event time in a global system?](#150-how-do-you-handle-clock-skew-and-event-time-in-a-global-system)

---

# Easy Questions (1-50)

## 1: What is Apache Kafka and what problem does it solve in system design?

Apache Kafka is a distributed event streaming platform. Services write events to it, and other services read those events at their own pace. In system design it decouples producers from consumers, keeps a durable history of what happened, and lets many independent systems react to the same data without point-to-point calls.

## 2: What is the difference between a message queue and an event log?

A traditional queue deletes a message once a consumer has taken it. Kafka is closer to an append-only event log: records stay on disk for a configured retention period, and each consumer keeps its own position. Several consumers can read the same data, and a new consumer can start from the beginning and replay history.

## 3: What is a topic?

A topic is a named, ordered feed of records, such as `orders` or `payments.refunds`. Producers write to a topic and consumers read from it. A topic is split into one or more partitions, and that split is what gives Kafka its parallelism and scale.

## 4: What is a partition and why does Kafka split topics into partitions?

A partition is an ordered, append-only log that holds a slice of a topic's records. Partitions let Kafka spread a topic across many brokers and let many consumers read in parallel. Order is guaranteed only within one partition, so the partition count is a design decision that affects both throughput and ordering.

## 5: What is an offset?

An offset is the sequential position of a record inside a partition, starting at 0. A consumer tracks the offset it has read up to, and the pair of topic, partition and offset uniquely identifies a record. Offsets are per partition, so there is no global ordering across a topic.

## 6: What is a broker?

A broker is a Kafka server that stores partitions and serves reads and writes from producers and consumers. Brokers do not push data to anyone; clients connect and pull or push. A typical production cluster has three or more brokers so that replicas can survive a machine failure.

## 7: What is a Kafka cluster and how are brokers and partitions spread across it?

A cluster is a set of brokers that share metadata and replicate partitions among themselves. Each partition has one leader replica and zero or more follower replicas placed on different brokers. Spreading leaders evenly across brokers balances load, and spreading replicas across racks or availability zones protects against a zone failure.

## 8: What is a producer?

A producer is any client that writes records to a topic. It chooses a partition for each record, batches records for efficiency, and waits for the broker to acknowledge them according to the `acks` setting. Producers are usually stateless apart from their in-flight buffer, so they are easy to scale horizontally.

## 9: What is a consumer and how does it read from a topic?

A consumer reads records from one or more partitions by fetching batches from the partition leader. It keeps a position per partition, processes the records, and periodically commits the offsets it has finished. A consumer pulls data at its own speed, so a slow consumer does not slow down the producer.

## 10: What is a consumer group?

A consumer group is a set of consumers that share a `group.id` and divide the partitions of a topic among themselves. Each partition is read by exactly one consumer in the group at a time. Adding consumers to a group increases parallelism up to the number of partitions, and a second group can read the same topic independently.

## 11: What is a record and what does it contain?

A record is the unit of data in Kafka. It holds an optional key, a value (the payload, often bytes encoded as JSON, Avro or Protobuf), a timestamp, optional headers, and the offset and partition it was stored under. The key and value are opaque bytes to the broker, so the broker never parses your payload.

## 12: What is a message key and what does it do?

A key is an optional field on a record that Kafka uses to pick a partition. Records with the same key always land in the same partition, which keeps them in order relative to each other. Keys also enable log compaction, where only the latest value per key is kept.

## 13: How does Kafka choose the partition for a record?

If the record has a key, the default partitioner hashes the key and maps the hash to a partition, so the same key always goes to the same partition while the partition count stays the same. If there is no key, the producer spreads records across partitions in batches. You can supply a custom partitioner when you need a different rule, such as routing by tenant.

## 14: Why does Kafka only guarantee order within a partition?

Each partition is a single log written by a single leader, so Kafka can assign offsets in one sequence. Ordering across partitions would require coordination between brokers on every write, which would destroy throughput. When you need order for a business entity, you route all of its events to one partition using a key.

## 15: What is a replica and what is the leader of a partition?

A replica is a copy of a partition stored on a broker. Exactly one replica is the leader, and it handles all reads and writes for that partition. The other replicas are followers that copy the leader's log. If the leader fails, one of the in-sync followers is promoted to leader.

## 16: What is the in-sync replica set (ISR)?

The ISR is the set of replicas that are fully caught up with the leader. A follower that falls too far behind is removed from the ISR. Kafka only treats a write as committed once it has been copied to the ISR, so the ISR determines how much data survives a leader failure.

## 17: What does the replication factor control?

The replication factor is the number of copies of each partition across the cluster. A replication factor of 3 means the data survives the loss of two brokers, assuming the replicas sit on different machines. Higher replication factors cost more disk and network but reduce the chance of data loss.

## 18: What does acks=all mean for a producer?

With `acks=all` (also written `acks=-1`), the leader waits until all in-sync replicas have the record before it acknowledges the write. Combined with a `min.insync.replicas` setting of 2 on a replication factor of 3, this means an acknowledged write survives one broker failure. Lower settings such as `acks=0` or `acks=1` trade durability for latency.

## 19: What is retention in Kafka?

Retention is the rule that decides how long a topic keeps its records before Kafka deletes them. You can set it by time (`retention.ms`) or by size (`retention.bytes`), and either limit can trigger deletion. Retention is per topic, so an audit topic can keep data for a year while a metrics topic keeps data for a day.

## 20: What is the difference between retention and log compaction?

Retention deletes whole old segments of a partition once they pass a time or size limit. Compaction keeps the latest record for each key and removes older duplicates, which leaves a snapshot of current state per key. Retention suits event history, and compaction suits tables of current state.

## 21: What is log compaction and when would you use it?

Log compaction is a cleanup policy (`cleanup.policy=compact`) where Kafka periodically removes older records that share a key with a newer record. It keeps the topic's size bounded while preserving the latest value for every key. A common use is a topic that carries the current state of user profiles or product prices, so a new consumer can rebuild the table by reading it from the start.

## 22: What is consumer lag?

Consumer lag is the difference between the newest offset in a partition and the offset the consumer group has committed. A growing lag means consumers are falling behind producers. It is the most important health signal for a consumer group, and you can read it with the `kafka-consumer-groups` tool or from broker and client metrics.

## 23: How do consumers track their position, and what are committed offsets?

A consumer records the offset of the next record it wants to read. When it saves that position to Kafka, the position becomes a committed offset for its group. On restart, or after a rebalance, the consumer resumes from the last committed offset, so committing too early can lose work and committing too late causes reprocessing.

## 24: Where does Kafka store committed offsets?

Kafka stores committed offsets in an internal compacted topic named `__consumer_offsets`, with one key per group, topic and partition. Because it is an ordinary topic, the cluster replicates it and keeps the latest offsets after brokers restart. You rarely touch it directly, but you do use the group and offset APIs that read and write it.

## 25: What is a rebalance?

A rebalance is the process of reassigning partitions among the members of a consumer group. It happens when a consumer joins, leaves, crashes or stops sending heartbeats, and when the topic's partition count changes. During an old-style eager rebalance, every consumer in the group stops reading until the new assignment is in place.

## 26: What is the difference between publish and subscribe and a work queue in Kafka?

In publish and subscribe, every subscriber group gets a full copy of the stream, so each group processes every event. A work queue spreads the messages of one stream across workers so that each message is handled once. Kafka supports both: separate consumer groups give pub/sub, and sharing one group across consumers gives queue-style work sharing.

## 27: What role did ZooKeeper play in Kafka?

Before Kafka 3.x dropped it, ZooKeeper stored cluster metadata, elected the controller, and tracked which brokers were alive. It was a separate system to deploy and operate, and it limited how many partitions a cluster could handle. Kafka 4.0 removed ZooKeeper completely, so a modern cluster runs on its own metadata quorum.

## 28: What is KRaft?

KRaft (Kafka Raft) is the built-in consensus mode in which Kafka brokers or dedicated controllers store cluster metadata in an internal Raft-replicated log. It replaces ZooKeeper, so there is one system to deploy, secure and monitor. Apache Kafka 4.x runs only in KRaft mode.

## 29: What is the controller in Kafka?

The controller is the broker, or the set of controller nodes in KRaft mode, that manages cluster metadata. It handles topic creation, partition leader elections, and changes to broker membership. Its metadata is kept in a quorum, so if the active controller fails, another controller takes over.

## 30: What is a schema registry and why use one?

A schema registry is a service that stores the schemas of your messages, such as Avro, Protobuf or JSON Schema definitions, and gives each version an ID. Producers register a schema before writing, and consumers fetch it to decode the payload. It stops producers from silently changing a message shape that breaks downstream consumers.

## 31: What is Kafka Connect?

Kafka Connect is a framework for moving data between Kafka and external systems without writing custom code. A source connector reads from a database or API and writes records to a topic, and a sink connector reads a topic and writes to a database, search index or object store. Connect runs as a separate cluster of workers and manages offsets and scaling for you.

## 32: What is Kafka Streams?

Kafka Streams is a Java library, and the Kafka project's client-side stream processing layer, for building applications that read from topics, transform or aggregate the data, and write results back. It runs inside your own application instead of a separate cluster. It stores local state with changelog topics for fault tolerance. Node.js teams usually use a consumer and producer instead, or a managed stream processor.

## 33: What is ksqlDB?

ksqlDB is a streaming database built on Kafka that lets you write SQL queries over topics. You can create streams from topics, filter and join them, and maintain materialized tables that you can query. It is useful for teams that want stream processing without writing application code, but it is a Confluent product and not part of the core Apache project.

## 34: What is the difference between at-most-once, at-least-once and exactly-once delivery?

At-most-once means a record is processed zero or one times, so it can be lost but never duplicated. At-least-once means it is processed one or more times, so duplicates are possible but loss is not. Exactly-once means its effect happens one time, which Kafka supports within Kafka itself through idempotent producers and transactions, and which you must design for when external systems are involved.

## 35: Why is Kafka a good fit for event-driven architecture?

Event-driven systems need a shared, durable record of what happened so that services can react without calling each other directly. Kafka keeps events for a retention period, lets new consumers join later, and scales to high throughput. Teams can add a new reaction to an existing event without changing the service that published it.

## 36: What is the difference between an event and a command in Kafka design?

An event records a fact that already happened, such as `OrderPlaced`, and is named in the past tense. A command asks another service to do something, such as `ChargeCard`, and expects an outcome. Kafka fits events well because many consumers can react to a fact, while commands usually fit a request and reply API or a queue with one handler.

## 37: When would you choose Kafka over RabbitMQ or Amazon SQS?

Choose Kafka when you need a replayable log, long retention, high throughput, ordering per key, or many independent consumer groups reading the same data. RabbitMQ and SQS are better for classic task queues, per-message routing and acknowledgement, and simple operations. The right choice depends on whether the messages are facts that many systems reuse or jobs that one worker should handle.

## 38: How does Kafka store messages on disk?

Each partition is stored as a set of segment files on a broker's disk. A new record is appended to the active segment, and when the segment reaches a size or age limit, Kafka rolls to a new segment. Older segments are deleted or compacted according to the topic's cleanup policy.

## 39: Why is Kafka fast for sequential writes and reads?

Kafka writes records by appending to files, which is sequential I/O and very fast on both disks and SSDs. It relies on the operating system page cache for recent data, so most consumers read from memory. It also sends batches of records with zero-copy transfer where possible, so the broker avoids copying data through user space.

## 40: What is a batch and why does it matter for throughput?

A batch is a group of records that the producer sends to one partition in a single request. Sending records in batches reduces network round trips and makes compression more effective. The producer settings `linger.ms` and `batch.size` control how long it waits to fill a batch, so you trade a little latency for much higher throughput.

## 41: What is compression in Kafka and which codecs exist?

Kafka can compress whole batches on the producer with `compression.type`, and the broker stores them compressed. Supported codecs include `gzip`, `snappy`, `lz4` and `zstd`. Zstd usually gives the best ratio for the CPU cost, and compression reduces network and disk use at the price of CPU time on both ends.

## 42: What does the consumer poll loop do?

The consumer poll loop repeatedly asks Kafka for new records, processes them, and commits offsets. Each call to poll also sends heartbeats so the broker knows the consumer is alive. A consumer that blocks inside its processing code for too long stops polling, which the broker treats as a failure and triggers a rebalance.

## 43: What does auto.offset.reset do?

`auto.offset.reset` decides where a consumer starts when its group has no committed offset for a partition, or when the committed offset has been deleted by retention. The value `earliest` starts from the oldest retained record, and `latest` starts from the end of the log. Choosing it wrongly can cause a new consumer group to skip history or replay everything.

## 44: What is a dead letter topic?

A dead letter topic, often called a DLT, is a separate topic where a consumer sends records it cannot process after its retries are used up. Keeping them there lets the main consumer continue with other records instead of getting stuck on one bad message. Someone can inspect, fix and replay the records later.

## 45: What is a retry topic?

A retry topic is a separate topic a consumer uses to reprocess a failed record after a delay. The consumer publishes the failed record to a retry topic with metadata about the attempt, and a retry consumer handles it later. This keeps the main topic moving and avoids blocking a whole partition while one record waits.

## 46: What is the bootstrap server setting?

The bootstrap server list, set as `brokers` in KafkaJS or `bootstrap.servers` in Java and librdkafka clients, is a few broker addresses the client connects to first. From any one of them, the client learns the full cluster metadata. You do not need to list every broker, but listing several protects you if one is down at startup.

## 47: How does the partition count relate to the number of consumers?

Within one consumer group, each partition is assigned to at most one consumer. If a topic has 12 partitions, up to 12 consumers in the group can work in parallel, and any extra consumers sit idle. Partition count is therefore the ceiling on parallelism for a group, so pick it with expected peak consumer counts in mind.

## 48: What are record headers?

Headers are key-value pairs attached to a record, separate from the payload. They carry metadata such as trace IDs, the schema version, or the source system, so a consumer can route or log a record without decoding the value. Kafka does not interpret headers, and they are stored as bytes like the key and value.

## 49: What timestamps does a Kafka record have?

Each record has a timestamp, and the topic setting `message.timestamp.type` decides whether it is the producer's create time (`CreateTime`) or the time the broker appended the record (`LogAppendTime`). Stream processing and retention use these timestamps, so choosing the right one matters. Event time from the producer is usually the one your business logic needs.

## 50: What is the difference between a producer acknowledgement and a consumer commit?

A producer acknowledgement tells the producer that the broker stored its record, according to the `acks` setting. A consumer commit tells the broker that a consumer group has finished processing up to a given offset. The first concerns writing durability and the second concerns read progress, and mixing them up is a common source of lost or duplicated work.

# Moderate Questions (51-100)

## 51: How do you choose the number of partitions for a new topic?

Start from the peak throughput you need, divide by what one partition can sustain for your producers and consumers, and add headroom for growth. Also count the consumers you expect in the largest group, because partitions cap that group's parallelism. Many teams pick a number such as 12 or 24 that divides well and leaves room to scale, and they measure before going higher, since more partitions add overhead to every broker.

## 52: Why is increasing partitions on an existing keyed topic risky?

Kafka maps keys to partitions with a hash of the partition count, so adding partitions changes where a key lands. Events for one entity can then be split between an old partition and a new one, which breaks per-key ordering for records written around the change. If order matters, create a new topic with the right count and migrate producers, or keep the count fixed and scale consumers another way.

## 53: How do you pick a partition key for an order events topic?

Pick a key that matches the unit of ordering your business needs, which is often the order ID or the customer ID. Every event that must be processed in sequence should share that key. Avoid keys with very few distinct values, such as a country code, because they concentrate traffic on a few partitions.

## 54: What is a hot partition and how do you fix one?

A hot partition receives far more records than its neighbours, usually because a few keys are very busy. It limits the throughput of the whole topic and makes one consumer the bottleneck. You can detect it from per-partition bytes-in metrics and consumer lag, then fix it by choosing a higher-cardinality key, salting the key for high-volume entities, or splitting the entity into finer keys.

## 55: How do you configure a producer for durable writes?

Set `acks` to all, enable idempotence, and keep the topic's `min.insync.replicas` at 2 with a replication factor of 3. Retries should stay on so transient errors do not lose records, and the idempotent producer keeps those retries from creating duplicates. Here is a KafkaJS example:

```javascript
const { Kafka, CompressionTypes } = require("kafkajs");

const kafka = new Kafka({
  clientId: "orders-api",
  brokers: ["kafka-1:9092", "kafka-2:9092"],
});
const producer = kafka.producer({ idempotent: true, maxInFlightRequests: 5 });

await producer.connect();
await producer.send({
  topic: "orders",
  acks: -1,
  compression: CompressionTypes.GZIP,
  messages: [
    { key: "order-42", value: JSON.stringify({ type: "OrderPlaced", id: 42 }) },
  ],
});
```

## 56: What does enable.idempotence protect against?

Enabling idempotence makes the producer attach a producer ID and a sequence number to each batch. If a network timeout makes the producer resend a batch the broker already stored, the broker recognises the duplicate and drops it. This gives exactly-once writes per partition for a single producer session. In recent Kafka versions it is on by default, but it is still worth setting it explicitly.

## 57: How does the idempotent producer use sequence numbers?

Each producer ID keeps a sequence number per partition, and the broker expects them in order. A batch with an already-seen sequence number is treated as a duplicate and acknowledged without being written again. A gap in the sequence means records were lost, and the broker rejects the batch with an out-of-order error.

## 58: What does max.in.flight.requests.per.connection do to ordering?

It controls how many unacknowledged requests a producer can have on one connection. Without idempotence, a value above 1 combined with retries can reorder records, because a failed first batch may be retried after a later one succeeded. With idempotence enabled, Kafka can keep ordering up to five in-flight requests, so you can raise throughput without losing order.

## 59: How do you set up a consumer for at-least-once processing?

Process each record first, then commit its offset only after the work has succeeded. In KafkaJS, set `autoCommit: false` in `consumer.run` and call `resolveOffset` and `commitOffsetsIfNecessary` yourself after each message. If the process crashes before the commit, the record is read again, so the handler must tolerate duplicates.

```javascript
const consumer = kafka.consumer({ groupId: "billing" });
await consumer.connect();
await consumer.subscribe({ topic: "orders", fromBeginning: false });

await consumer.run({
  autoCommit: false,
  eachMessage: async ({ topic, partition, message, heartbeat }) => {
    await handleOrder(JSON.parse(message.value.toString()));
    await consumer.commitOffsets([
      { topic, partition, offset: (Number(message.offset) + 1).toString() },
    ]);
  },
});
```

## 60: How do you make a consumer idempotent?

Record a unique identifier for each processed event, such as the event ID or the topic, partition and offset, in the same transaction as the side effect. Before applying the effect, check whether that identifier already exists and skip the work if so. This turns at-least-once delivery into effectively-once results for your data store.

## 61: When should a consumer commit offsets manually?

Commit manually when processing has side effects you must not repeat or lose, such as sending payments or writing to a database. Auto-commit is fine for idempotent steps like updating a cache or a metrics counter. The trade-off is that manual commits need more code and more careful error handling.

## 62: What does enable.auto.commit do and what are its pitfalls?

With auto-commit on, the consumer commits the offsets of records it has returned from poll at a regular interval, controlled by `auto.commit.interval.ms`. The commit happens whether or not your handler finished, so a crash can skip work that was never completed. Auto-commit is simple, but it fits best with processing that is safe to lose or repeat.

## 63: How does the cooperative rebalance protocol reduce disruption?

The cooperative protocol moves only the partitions that need to change owners, and the rest of the group keeps consuming. Under the older eager protocol, every consumer gave up all its partitions and waited for a new assignment, which caused a full stop-the-world pause. Cooperative rebalancing makes large groups recover much faster during deploys and scaling.

## 64: What is the KIP-848 consumer rebalance protocol?

KIP-848 is the newer consumer group protocol in which the broker computes assignments incrementally, instead of the group leader computing them on the client. You opt in with `group.protocol=consumer` in Java clients. It shortens rebalances and reduces the load of group changes, and it became generally available in Kafka 4.0. Check your client library for support before relying on it, because support varies between languages.

## 65: What is static group membership?

Static membership gives a consumer a fixed `group.instance.id`, so when it restarts quickly it gets its old partitions back without triggering a rebalance. This is useful for stateful consumers or those with slow startups, such as those that warm a cache. The consumer must return within the session timeout, or the broker removes it and reassigns its partitions.

## 66: What is max.poll.interval.ms and what happens when you exceed it?

`max.poll.interval.ms` is the longest time a consumer may go between calls to poll before the broker decides it is stuck. The default in the Java client is 5 minutes. If your handler takes longer, the consumer is removed from the group, its partitions are reassigned, and it may later try to commit offsets it no longer owns. Fix it by processing in smaller batches or moving slow work out of the poll loop.

## 67: How do you handle a poison message?

A poison message is a record that fails processing every time, so the consumer keeps retrying it and blocks its partition. Cap the number of attempts, then send the record to a dead letter topic with the error details, and commit past it so the partition keeps moving. Alert on dead letter volume so that someone looks at the bad data.

## 68: How do you design a retry topology without blocking a partition?

Use one retry topic per delay level, such as 1 minute, 10 minutes and 1 hour, and pause the partition only for short retries. For longer delays, publish the failed record to the next retry topic and commit the original offset. After the final retry, the record goes to the dead letter topic. This keeps the main topic flowing while failed work waits its turn.

## 69: How do you use a transactional producer in Node.js?

Give the producer a `transactionalId`, then wrap your sends in a transaction that commits or aborts as a whole. Transactions let you write to several topics and to the consumer offsets of a read-process-write loop atomically. The `transactionalId` must be stable for one logical producer, because Kafka uses it to fence older instances.

```javascript
const producer = kafka.producer({
  idempotent: true,
  maxInFlightRequests: 1,
  transactionalId: "payments-pipeline-1",
});
await producer.connect();

const txn = await producer.transaction();
try {
  await txn.send({
    topic: "ledger",
    messages: [{ key: "acct-7", value: '{"amount":100}' }],
  });
  await txn.send({
    topic: "audit",
    messages: [{ key: "acct-7", value: '{"event":"debit"}' }],
  });
  await txn.commit();
} catch (err) {
  await txn.abort();
  throw err;
}
```

## 70: How do read-process-write transactions work across topics?

The consumer reads input records, the producer writes results to output topics, and the consumer's offsets are sent inside the same transaction. If the transaction commits, the output and the input progress are recorded together. If it aborts, neither is visible, so a restart reprocesses the input without duplicate output. In KafkaJS, call `txn.sendOffsets` with the consumer group ID and the offsets before committing.

## 71: What is read_committed isolation and how does it affect consumers?

Consumers with `isolation.level=read_committed` only see records from committed transactions, and they skip records from aborted transactions. The default is `read_uncommitted`, which returns everything, including data that may be rolled back. If your pipeline uses transactions, every consumer that must see only final results needs read_committed.

## 72: What is the outbox pattern and how does it use Kafka?

The outbox pattern writes an event row to an `outbox` table in the same database transaction as the business change. A separate relay reads new outbox rows and publishes them to Kafka, then marks them sent. This avoids losing events when the service crashes between a database commit and a Kafka send, and it gives you one source of truth for what was published.

## 73: How do you publish events from a database transaction without a dual write?

Use the outbox pattern or change data capture instead of writing to the database and then to Kafka in separate steps. Both approaches derive events from a single committed write, so they cannot disagree. Writing to both systems directly means one can succeed while the other fails, and you have no atomic commit across the two.

## 74: What is the dual write problem?

A dual write happens when code updates a database and then publishes an event to Kafka, as two separate operations. If the second one fails, the systems disagree, and no retry in application code fully fixes it because the first write may already be visible. The fix is to make the event come from the same transaction as the state change, through an outbox or CDC.

## 75: How does Debezium use Kafka for change data capture?

Debezium is a set of Kafka Connect source connectors that read a database's transaction log, such as the PostgreSQL write-ahead log or the MySQL binlog. Each committed row change becomes a record on a topic, usually one topic per table. This gives you near real-time events without changing application code, and the connector tracks its position so restarts resume from the right point.

## 76: How do source and sink connectors run in Kafka Connect?

Connectors are configured as JSON and run as tasks on Connect workers. A source connector polls an external system and produces records to a topic, while a sink connector consumes a topic and writes to the target. Connect stores source offsets and sink progress for you, and you scale by raising `tasks.max` up to the limit the connector supports.

## 77: How do you use a schema registry with Avro or Protobuf?

The producer serialiser registers the schema with the registry, gets a schema ID, and prefixes each message with it. The consumer deserialiser reads the ID, fetches the schema, and decodes the bytes. This keeps messages compact and lets both sides evolve their schemas under rules that the registry enforces.

## 78: What is schema evolution and which compatibility modes exist?

Schema evolution is the process of changing a message schema over time without breaking producers or consumers. Common modes include backward (new readers can read old data), forward (old readers can read new data), full (both), and their transitive variants. You pick a mode per subject, and the registry rejects changes that violate it before a producer can publish them.

## 79: Which schema changes are backward compatible in Avro?

Adding a field with a default value is backward compatible, because new readers fill in the default for old records. Removing a field that has a default is also backward compatible in many setups. Renaming a field, changing its type to an incompatible one, or adding a required field without a default breaks consumers.

## 80: How do you version event contracts for consumers you do not control?

Treat each event type as a public API. Add new fields instead of changing existing ones, keep old fields for a deprecation period, and announce removals. When a change is truly breaking, publish a new event type or a new topic with a version suffix, and run both for a migration window.

## 81: Which Kafka metrics matter most for day-to-day monitoring?

Track consumer lag per group and topic, under-replicated partitions, offline partitions, request latency for produce and fetch, and broker disk usage. Also watch the rate of bytes in and out per broker, and the number of active controllers, which should always be one. Alert on trends in lag and on any non-zero offline partition count.

## 82: How do you diagnose growing consumer lag?

First check whether the lag is on all partitions or a few, because a few usually means a hot partition or a stuck consumer. Then check the consumer's processing time, its error and retry rates, and whether rebalances are happening often. Finally check the downstream dependency the consumer writes to, since a slow database is a frequent cause.

## 83: What causes under-replicated partitions?

A partition is under-replicated when one or more followers are not in the ISR, so it has fewer copies than its replication factor. Common causes are a broker that is down or overloaded, slow disks, network problems, or a long garbage collection pause. Until it recovers, the partition is at higher risk, and with `min.insync.replicas` set, producers using `acks=all` may start to fail.

## 84: How do you size retention for 30 days of events?

Multiply the average bytes per second, including the replication factor, by the number of seconds in 30 days, then add headroom for peaks and for compaction overhead. For example, 10 MB per second is about 26 TB for 30 days before replication. Measure the real compressed size from a sample topic, because compression often changes the number a lot.

## 85: How does tiered storage work in Kafka?

Tiered storage moves older log segments from broker disks to cheaper remote storage, such as object storage, and keeps recent data local for fast reads. Brokers still serve reads for old offsets, fetching from the remote tier when needed. It lets you keep long history without growing broker disks, at the cost of higher read latency for old data.

## 86: Can you use delete and compact cleanup policies together?

Yes. Setting `cleanup.policy=compact,delete` keeps the latest value per key, as compaction does, and also deletes segments older than the retention time. This suits a changelog topic where you want the current state per key but also want old state to expire eventually. Plan the retention and compaction settings together, because compaction only works on closed segments.

## 87: How do you create a topic with specific settings from Node.js?

Use the admin client to call `createTopics`, passing the partition count, replication factor and any topic-level configs. Creating a topic that already exists returns an error, so handle that case in scripts that run more than once. Here is a KafkaJS example:

```javascript
const admin = kafka.admin();
await admin.connect();

await admin.createTopics({
  waitForLeaders: true,
  topics: [
    {
      topic: "orders",
      numPartitions: 12,
      replicationFactor: 3,
      configs: [
        { name: "retention.ms", value: String(14 * 24 * 60 * 60 * 1000) },
        { name: "min.insync.replicas", value: "2" },
      ],
    },
  ],
});
await admin.disconnect();
```

## 88: How do you set up event sourcing on top of Kafka?

Store each aggregate's changes as an ordered sequence of events in a topic, keyed by the aggregate ID so that its events stay in one partition. To load the current state, a service replays that aggregate's events from the log or from a snapshot. Kafka's retention and compaction settings decide how long the history stays, and a separate event store is often used when you need per-aggregate transactions.

## 89: What is CQRS and how does Kafka help implement it?

CQRS separates the write model, which validates commands and records events, from one or more read models built for queries. Kafka carries the events between them, so each read model is a consumer that projects events into its own store, such as a search index or a denormalised table. Read models can lag slightly behind writes, and you design the UI with that in mind.

## 90: How do you rebuild a read model from a topic?

Start a new consumer group with `auto.offset.reset` set to `earliest`, have it write into a new table or index, and let it catch up to the end of the topic. When it is current, switch reads to the new store and retire the old one. Keep the topic's retention or compaction long enough to cover the full history the model needs.

## 91: How do you replay events without causing side effects?

Separate the projection logic, which only updates local state, from the side effects, such as sending email or charging a card. During a replay, run the projection and skip the side-effect handlers, or mark replayed events so the handlers ignore them. A replay flag in the event headers is a simple way to do this.

## 92: What are a Kafka Streams topology, KStream and KTable?

A topology is the graph of processors that your Kafka Streams application builds from sources, transformations and sinks. A KStream is an unbounded stream where each record is an independent event. A KTable is a changelog view where each key holds its latest value, so an update replaces the previous one.

## 93: What is windowing in Kafka Streams?

Windowing groups records by time so you can aggregate them, for example counting clicks per user in five-minute windows. Kafka Streams supports tumbling windows, hopping windows, sliding windows and session windows. Windows are keyed by time, so results for a window are emitted as the stream advances and can be refined by late records until the grace period ends.

## 94: How do you handle late-arriving events in stream processing?

Set a grace period on the window so that the aggregation keeps accepting records for a while after the window's end time. Events that arrive after the grace period are dropped or sent to a side output, which you handle separately. Choosing the grace period is a trade-off between result accuracy and how long you wait before publishing a window's result.

## 95: What is a stream-table join?

A stream-table join enriches each event in a stream with the latest value for its key from a table. For example, an order event can be joined with the current customer record. Because the table holds only the latest value, the join uses the state at the time the event is processed, not the state at the time the event happened.

## 96: What is the default maximum message size in Kafka and how do you change it?

The broker setting `message.max.bytes` defaults to about 1 MB, and the producer's `max.request.size` must be at least as large. Consumers need `fetch.max.bytes` and `max.partition.fetch.bytes` to be large enough too. Raising these limits increases memory use and slows the cluster, so for very large payloads it is better to store the data elsewhere and send a reference.

## 97: How do you replicate topics across clusters with MirrorMaker 2?

MirrorMaker 2 is built on Kafka Connect and copies topics, consumer group offsets and configs from a source cluster to a target cluster. Topics on the target are prefixed with the source cluster alias, so a topic named `orders` from the `eu` cluster appears as `eu.orders`. It is commonly used for disaster recovery and for moving data between regions.

## 98: How does a dead letter queue differ from a retry queue in production?

A retry queue holds records that may succeed later, and the consumer tries them again on a schedule. A dead letter queue holds records that have exhausted their retries and need a person or a separate process to decide what to do. Mixing them into one topic makes it hard to see which records are still in flight and which are stuck.

## 99: How do you unit test a Kafka producer and consumer in Node.js?

Keep the business logic in plain functions that take a record and return results, and test them without any broker. Wrap the KafkaJS calls in thin adapters that you can replace with fakes in tests. For integration tests, run a real broker in a container, using a tool such as Testcontainers, so that serialisation, partitioning and commits behave as they do in production.

## 100: How do you secure a Kafka cluster with TLS and SASL?

Enable TLS on the listeners so traffic between clients and brokers is encrypted, and use SASL to authenticate clients, for example with SCRAM-SHA-512 or OAUTHBEARER. Create one credential per service account and grant it only the topics and operations it needs using ACLs. Rotate credentials regularly, and keep the certificate authority and the key store out of source control.

# Advanced Questions (101-150)

## 101: How does the KRaft metadata log work at scale?

In KRaft mode, cluster metadata such as topics, partitions, leaders and configs is stored as records in an internal metadata topic. The active controller appends changes, and a quorum of controllers replicates them using Raft. Brokers read this log and apply changes locally, so recovering a broker means replaying the log from a snapshot, and large clusters benefit because metadata changes are fast and not tied to ZooKeeper's watch model.

## 102: What happens during a leader election, and what does unclean election risk?

When a leader fails, the controller picks a new leader from the ISR, which holds all committed records. With `unclean.leader.election.enable=true`, Kafka may pick an out-of-sync replica when no ISR member is available, to restore availability. That replica may be missing recent records, so those records are lost. Keep it false for data that must not be lost.

## 103: What does min.insync.replicas do with acks=all?

`min.insync.replicas` is the smallest ISR size that will accept a write when the producer uses `acks=all`. If the ISR falls below it, the broker rejects the write with `NotEnoughReplicas`. This lets you trade availability for durability: with a replication factor of 3 and a minimum of 2, the cluster stops accepting writes when two brokers are down, rather than storing data on one copy.

## 104: How does the high watermark work?

The high watermark is the offset up to which all in-sync replicas have the data. Consumers only read up to the high watermark, so they never see a record that could still be lost in a leader change. Producers with `acks=all` get their acknowledgement once the high watermark moves past their record.

## 105: Why does Kafka rely on the operating system page cache?

Kafka does not keep its own large in-memory cache of log data. It writes to files and lets the OS page cache hold recent segments, so consumers reading recent data are served from memory. It also uses `sendfile` for transfers from disk to network sockets where possible, which avoids copying bytes into the Java heap. Together these make a broker fast without a large heap, and they make the disk and memory sizing of a broker important.

## 106: What limits the number of partitions a cluster can handle?

Each partition adds memory, open file handles, replication fetchers and metadata to every broker, and controller work when leaders change. Very high partition counts slow leader elections and recovery after a broker restart. Plan partition counts per broker, typically in the low thousands per broker for KRaft clusters, and measure them rather than trusting a fixed rule.

## 107: How do you design for ordering across multiple partitions?

Kafka cannot order records across partitions, so first ask whether you really need global order. Usually you need order per entity, which a key provides. When you need an ordering across entities, consolidate them into one partition, which limits throughput, or assign sequence numbers and let consumers reorder with a buffer and a timeout.

## 108: Explain exactly-once semantics end to end and where it stops.

Inside Kafka, idempotent producers and transactions give exactly-once writes and exactly-once read-process-write pipelines when consumers use read_committed. The guarantee stops at the boundary of Kafka, because a side effect in an external database, email service or payment API is outside the transaction. Full end-to-end correctness needs idempotent effects in those external systems, usually with unique keys or dedupe tables.

## 109: How do you get effectively-once writes to a relational database?

Store the event ID, or the topic, partition and offset, in a table in the same database transaction as the business change. Use a unique constraint so a duplicate insert fails and the consumer skips the record. The database transaction makes the state change and the dedupe record commit or roll back together, which gives the same result as exactly-once for your data.

## 110: How do transaction coordinators and producer epochs fence old producers?

Each transactional ID is handled by a transaction coordinator on one broker, which tracks its state and a producer epoch. When a producer starts, it asks the coordinator to bump the epoch, which fences any older instance still running with the same transactional ID. Requests from the old epoch are rejected, so a stale producer cannot commit a transaction that conflicts with the new one.

## 111: What is a zombie producer and how does Kafka stop it?

A zombie is an old producer instance that looks dead to the orchestrator but is still running, for example after a long garbage collection pause. Without protection, it could write duplicates or conflicting transactions. Epoch fencing rejects its requests once a newer instance has registered with the same transactional ID, so the zombie cannot corrupt the output.

## 112: How does the group coordinator assign partitions?

Each consumer group has a coordinator broker that tracks membership and offsets. With the classic protocol, the coordinator picks one consumer as group leader, which computes the assignment and sends it back through the coordinator. With the KIP-848 protocol, the coordinator computes the assignment itself, which removes the client-side step and makes large groups converge faster.

## 113: How do you handle a network partition between brokers?

Kafka keeps only one leader per partition, and the controller decides leadership from the metadata quorum. A broker cut off from the quorum cannot become a leader, and followers that lose contact fall out of the ISR. With `acks=all` and a sensible `min.insync.replicas`, producers stop getting acknowledgements on the minority side, which prevents split-brain writes. You should still test this with fault injection.

## 114: How would you design a multi-region Kafka deployment?

Run a separate cluster in each region close to its producers and consumers, then replicate topics between regions with MirrorMaker 2 or a managed replicator. Keep each region's writes local where possible, and define which region owns each entity to avoid conflicts. Plan for failover by documenting how consumers switch to another cluster and how offsets are translated.

## 115: What are the trade-offs between active-active and active-passive Kafka across regions?

Active-passive is simpler: one region takes all writes, and a standby receives replicated data. Failover is manual or scripted, and some data is lost if the link lagged at the time of failure. Active-active serves writes locally in each region with lower latency, but you must handle duplicate events, ordering across regions and conflicts, which needs careful event design and idempotent consumers.

## 116: How do you translate offsets during failover between clusters?

Offsets in the source and target clusters differ, because the target writes its own log. MirrorMaker 2 emits checkpoints that map consumer group progress on the source to offsets on the target, so consumers can resume near the same point. Rely on the checkpoint translation rather than copying offset numbers by hand, and test the failover path, because checkpoints lag the source.

## 117: How do you design a global event pipeline with data residency rules?

Keep events that contain personal data in the region where the data is allowed to live, and replicate only anonymised or aggregated data across borders. Use separate clusters or topic namespaces per region, and enforce the rule in the replication configuration, not only in code. Document which topics cross regions, since a single misconfigured connector can break residency.

## 118: How would you design an order processing system on Kafka end to end?

Have the order API write the order and an `OrderPlaced` outbox row in one database transaction, and let a relay publish it to an `orders` topic keyed by order ID. Payment, inventory and shipping services consume that topic in their own consumer groups, each idempotent, and publish their results to their own topics. A saga coordinator or choreography reacts to those results, with compensating events when a step fails, and a dead letter topic and dashboards cover the failures.

## 119: How would you design a real-time fraud detection pipeline on Kafka?

Ingest card and login events into keyed topics, enrich them with customer profiles through a stream-table join or a lookup store, and compute features over sliding windows. A scoring service consumes the features, writes a decision to a topic, and blocks or flags the transaction within the latency target. Monitor lag and the end-to-end latency per decision, and keep a replayable history so models can be retrained on the same events.

## 120: How would you design a notification system that fans out to millions of users?

Publish one event per notification request to a topic, then run fan-out consumers that expand it into per-user work items on a second topic. Partition the work by user ID so that each user's notifications stay in order and the load spreads evenly. Use separate topics per channel, such as email, push and SMS, so a slow provider cannot block the others, and apply per-channel rate limits in the consumers.

## 121: How would you design an activity feed with Kafka?

Each user action becomes an event on a topic keyed by the actor or the target. A feed builder consumes these events and writes the feed entries into a per-user store, such as a sorted list in a cache or a table keyed by user and time. For celebrity accounts with huge follower counts, use a pull model at read time for those accounts instead of fanning out every event.

## 122: How would you design a change data capture pipeline for a large monolith's database?

Use Debezium on the database's transaction log to publish row changes to one topic per table, with the primary key as the record key. Snapshot the existing data first, then stream changes, and make sure the connector's offsets are persisted in Kafka Connect. Downstream consumers map the change events to their own models and tolerate duplicates after connector restarts.

## 123: How would you design a payments ledger on Kafka and what can go wrong?

Model every movement as an immutable event on a topic keyed by account, and build balances by folding the events. Use transactions for multi-account transfers and idempotency keys for each command so retries do not double-charge. The risks are duplicate events from retries, out-of-order arrival across partitions, schema changes that break the ledger reader, and reconciliation gaps with the banking partner, so add reconciliation jobs and strict schema compatibility.

## 124: How do you migrate from direct database writes to events without downtime?

Start by publishing events from the existing write path alongside the current behaviour, using the outbox or CDC, without changing what consumers see. Build the new consumers and compare their results with the old system in shadow mode. Once they match, switch reads, then remove the old path one service at a time, keeping a rollback plan at each step.

## 125: How do you size a Kafka cluster for a target throughput?

Estimate the peak bytes per second in and out, multiply writes by the replication factor, and add the cost of consumers reading from brokers. Divide the total by what one broker can sustain on your hardware, which you should measure with the producer and consumer performance tools. Add headroom for failures, so the cluster can lose a broker and still meet peak load, and check disk capacity against the retention plan.

## 126: How do you plan a rolling upgrade of Kafka brokers with minimal disruption?

Upgrade one broker at a time, wait until its partitions are fully in sync again, then move to the next. Check the upgrade notes for the version path and for any configuration or protocol version that must be bumped after all brokers run the new code. Keep client libraries compatible with both versions during the rollout, and have a rollback plan for the first broker you touch.

## 127: How do you handle a breaking schema change on a long-lived topic?

Create a new topic, such as `orders.v2`, and run a migration consumer that reads the old topic, converts each record, and writes to the new one. Producers switch to the new topic in a planned cutover, and consumers move over one group at a time. Keep the old topic until every consumer has moved and its retention has covered the replay window you need.

## 128: How do you secure Kafka with ACLs and OAuth authentication?

Authenticate each client with SASL/OAUTHBEARER so that a central identity provider issues short-lived tokens, instead of shared passwords. Authorise each principal with ACLs that grant the minimum operations on specific topics and consumer groups, such as Read on `orders` for one group. Audit denied requests and review ACLs as services change.

## 129: How do you protect data at rest in Kafka?

Use encrypted disks or volumes at the infrastructure layer, which protects the log files on brokers. For data that must stay hidden even from operators, encrypt the payload fields at the producer with a key from a key management service, so the broker only stores ciphertext. Keep key rotation and access to the key service under strict control, because losing a key makes the data unreadable.

## 130: How do you enforce multi-tenant isolation in a shared cluster?

Give each tenant its own topic prefix or naming rule, its own principal with ACLs, and its own quotas so that one tenant cannot starve the others. Monitor per-tenant lag and throughput, and put tenants with strict isolation needs on separate clusters. Namespacing alone does not isolate tenants, so pair it with quotas and access controls.

## 131: How do client quotas work in Kafka?

Quotas limit how fast a client can produce or consume bytes per second, and how much broker request handler time it can use. The broker delays responses to clients that exceed their quota, which slows them down without failing their requests. Quotas can be set per client ID, per user or per both, and they protect the cluster from a single runaway producer.

## 132: How do you handle GDPR erasure requests in an immutable log?

Avoid putting personal data in the log in plain form. Store a per-person encryption key in a separate store, encrypt the personal fields with that key, and delete the key when erasure is requested, which makes the data unreadable. Compaction can also remove old records for a key, but it only runs eventually and does not reach every replica or backup, so the key-deletion approach is more reliable.

## 133: How does Kafka Streams keep state with changelog topics and RocksDB?

Each stateful operator keeps its state in a local RocksDB store on the application instance, which makes lookups fast. Every write also goes to a changelog topic named after the application ID and the store. If an instance fails, another one rebuilds the local store by replaying that changelog, so the state is durable even though the local copy is a cache.

## 134: How does Kafka Streams achieve fault tolerance and standby replicas?

Kafka Streams restores state from changelog topics after a failure, which can take a long time for large stores. Setting `num.standby.replicas` keeps warm copies of the state on other instances, which are updated from the changelog in the background. A new owner then starts quickly after a failover, at the cost of extra disk and network use.

## 135: How do you scale a Kafka Streams application and what limits it?

Kafka Streams runs one task per input partition, so the number of partitions limits how many instances can work in parallel. You scale by starting more instances, and the library moves tasks among them. Limits come from state size, the number of partitions, and the cost of rebalancing large state, so keep stores small and set standby replicas where recovery time matters.

## 136: What is the share groups feature (KIP-932) and when is it a better fit?

Share groups let many consumers take records from the same partition, with each record delivered to one consumer at a time and acknowledged individually. This suits work queues where order does not matter and you need to scale consumers beyond the partition count. Kafka 4.2 marked share groups as production-ready, and older releases had them in preview, so check the version and client support before adopting them.

## 137: What trade-offs come with share groups for ordering?

Share groups do not preserve per-partition order for delivery, because records from one partition can go to several consumers at once. You lose the simple ordering guarantee of consumer groups, so use them only for work where each record stands alone. For order-sensitive processing, keep consumer groups with a key per entity.

## 138: How do you run Kafka on Kubernetes with the Strimzi operator?

Strimzi is a CNCF project that manages Kafka clusters, topics, users and Kafka Connect with Kubernetes custom resources. You describe the desired cluster in YAML, and the operator handles rolling restarts, certificate rotation and scaling. Keep storage on persistent volumes with the right performance class, and test that brokers can move to new nodes without losing replicas.

## 139: What causes consumer lag spikes that are not bugs in the consumer?

Common causes include a sudden burst from a producer, a partition that receives a skewed share of keys, a slow downstream database, a rebalance storm from unstable pods, and a broker under disk or network pressure. Check whether the lag grows on one partition or all of them, and compare the consumer's processing time with its downstream latency. Often the fix is outside the consumer code.

## 140: How do you find out why a message is missing from a downstream system?

Trace the record through each hop using its key, offset and headers, starting from the producer's acknowledgement. Check whether it reached the topic, whether the consumer group committed past its offset, and whether the handler logged an error or sent it to a dead letter topic. Tracing IDs in headers and structured logs make this much faster than searching by guesswork.

## 141: How do you handle large payloads with the claim check pattern?

Store the large payload in object storage, such as an S3 bucket, and send only a small event with a reference to it through Kafka. Consumers fetch the payload when they need it and check its size or checksum. This keeps the topic within message size limits and keeps brokers fast, at the cost of an extra fetch and a second storage system to secure and monitor.

## 142: What is backpressure in Kafka-based systems and how do you apply it?

Backpressure means a slow consumer tells the system to slow down rather than being overwhelmed. Kafka gives it for free, since consumers pull data and the log simply grows while they lag. The real risks are downstream systems that cannot keep up and growing storage, so limit the consumer's concurrency, pause partitions when a dependency is down, and alert on lag before retention is at risk.

## 143: How do you handle a sudden tenfold traffic spike on a topic?

Check whether the partition count and consumer count can absorb the peak, and whether the brokers have bandwidth and disk headroom. Let the log absorb the burst, since consumers can catch up later if retention is long enough and downstream systems can take the load. Protect the downstream systems with rate limits and autoscaling, and make sure lag alerts and retention alerts fire before the limit is reached.

## 144: What does it cost to keep events forever compared with compaction?

Keeping every event costs disk and replication for the whole history, and it grows without bound. Compaction keeps only the latest value per key, so the cost tracks the number of live keys instead. Decide by asking whether the history itself has business value, such as an audit trail, and whether a new consumer must replay it. Often the answer is a short retention topic plus a compacted state topic.

## 145: How do you decide between Kafka and a database as the system of record?

A database suits data that you query in many ways, change in place, and need strong transactional guarantees for. Kafka suits an immutable history of facts that many systems consume, and it is not built for ad hoc queries over current state. Many systems use both: the database holds current state for queries, and Kafka carries the events that changed it.

## 146: When would you choose Kafka Streams over a plain Node.js consumer service?

Choose Kafka Streams when you need stateful operations such as windowed aggregation, joins between streams and tables, and exactly-once processing with managed state recovery. A plain consumer service suits simple transformations or calls to external APIs that do not need local state. Kafka Streams is a Java library, so a Node.js team often uses a plain consumer or a separate stream processor instead.

## 147: How would you test a Kafka pipeline for failure modes such as broker restarts and rebalances?

Run the pipeline against a real multi-broker cluster in a test environment, then inject faults: stop a broker, kill a consumer, partition the network, and force a rebalance during a batch. Check that no records are lost, that duplicates stay within the design's limits, and that lag recovers. Repeat the tests after every change to the producer or consumer settings.

## 148: What failure modes should you design for in a Kafka-based system?

Design for broker loss, leader elections, consumer crashes during processing, rebalances that duplicate work, poison messages, schema changes that break readers, and slow downstream systems. Also design for clock skew between producers, disk filling up, and credentials that expire. For each one, decide what the system does, how it is detected, and how someone recovers it.

## 149: What would you check first in a post-incident review of a Kafka outage?

Start with the timeline: when producers first saw errors, when lag or under-replicated partitions appeared, and when the controller changed. Check whether brokers ran out of disk, memory or file handles, and whether a configuration change or upgrade came shortly before. Then review what the consumers did during the incident, such as retries and dead letter volume, and write down what alerts were missing.

## 150: How do you handle clock skew and event time in a global system?

Producers in different regions may have clocks that differ by seconds or more, so event timestamps are not a reliable global order. Record the event time from the source and add a server-assigned receive time, then use event time for business rules and processing order within a key only. Stream windows and retention depend on timestamps, so monitor the skew and set grace periods that cover it.
