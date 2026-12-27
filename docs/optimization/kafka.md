# Kafka Performance Tuning Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about tuning Apache Kafka performance: 50 easy, 50 moderate and 50 advanced. The answers target Kafka 4.x, which runs in KRaft mode only, uses the KIP-848 consumer rebalance protocol, and includes share groups (KIP-932). Node.js examples use KafkaJS and the @confluentinc/kafka-javascript client where code is needed.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does performance mean for a Kafka cluster?](#1-what-does-performance-mean-for-a-kafka-cluster)
- [2: What is a partition and why does it affect throughput?](#2-what-is-a-partition-and-why-does-it-affect-throughput)
- [3: How does the number of partitions limit consumer parallelism?](#3-how-does-the-number-of-partitions-limit-consumer-parallelism)
- [4: How do you choose a partition count for a topic?](#4-how-do-you-choose-a-partition-count-for-a-topic)
- [5: What is batch.size on the producer?](#5-what-is-batchsize-on-the-producer)
- [6: What is linger.ms and how does it work with batch.size?](#6-what-is-lingerms-and-how-does-it-work-with-batchsize)
- [7: What does compression.type do and which codec should you pick?](#7-what-does-compressiontype-do-and-which-codec-should-you-pick)
- [8: What does acks do on the producer?](#8-what-does-acks-do-on-the-producer)
- [9: What is enable.idempotence and why turn it on?](#9-what-is-enableidempotence-and-why-turn-it-on)
- [10: What is fetch.min.bytes on the consumer?](#10-what-is-fetchminbytes-on-the-consumer)
- [11: What is fetch.max.wait.ms?](#11-what-is-fetchmaxwaitms)
- [12: What is max.poll.records?](#12-what-is-maxpollrecords)
- [13: What are session.timeout.ms and heartbeat.interval.ms?](#13-what-are-sessiontimeoutms-and-heartbeatintervalms)
- [14: What is max.poll.interval.ms?](#14-what-is-maxpollintervalms)
- [15: What is a consumer group and what is a rebalance?](#15-what-is-a-consumer-group-and-what-is-a-rebalance)
- [16: What is consumer lag?](#16-what-is-consumer-lag)
- [17: How do you check consumer lag from the command line?](#17-how-do-you-check-consumer-lag-from-the-command-line)
- [18: What is the page cache and why does Kafka depend on it?](#18-what-is-the-page-cache-and-why-does-kafka-depend-on-it)
- [19: What is zero copy in Kafka?](#19-what-is-zero-copy-in-kafka)
- [20: What is a log segment?](#20-what-is-a-log-segment)
- [21: What do retention.ms and retention.bytes control?](#21-what-do-retentionms-and-retentionbytes-control)
- [22: What is a replication factor?](#22-what-is-a-replication-factor)
- [23: What is min.insync.replicas?](#23-what-is-mininsyncreplicas)
- [24: What is the ISR?](#24-what-is-the-isr)
- [25: What is KRaft?](#25-what-is-kraft)
- [26: What is log compaction?](#26-what-is-log-compaction)
- [27: What is a broker and how is load spread across brokers?](#27-what-is-a-broker-and-how-is-load-spread-across-brokers)
- [28: How do you create a topic with a set number of partitions and replicas?](#28-how-do-you-create-a-topic-with-a-set-number-of-partitions-and-replicas)
- [29: How do you create a topic from Node.js with KafkaJS?](#29-how-do-you-create-a-topic-from-nodejs-with-kafkajs)
- [30: How do you turn on compression in a KafkaJS producer?](#30-how-do-you-turn-on-compression-in-a-kafkajs-producer)
- [31: How do you send many records in one request with KafkaJS?](#31-how-do-you-send-many-records-in-one-request-with-kafkajs)
- [32: What does the default partitioner do with keys?](#32-what-does-the-default-partitioner-do-with-keys)
- [33: Why do keys matter for ordering?](#33-why-do-keys-matter-for-ordering)
- [34: What is the difference between throughput and latency?](#34-what-is-the-difference-between-throughput-and-latency)
- [35: What is end-to-end latency in Kafka?](#35-what-is-end-to-end-latency-in-kafka)
- [36: What is buffer.memory on the producer?](#36-what-is-buffermemory-on-the-producer)
- [37: What does auto.offset.reset do?](#37-what-does-autooffsetreset-do)
- [38: What is the tradeoff of enable.auto.commit?](#38-what-is-the-tradeoff-of-enableautocommit)
- [39: What is the difference between a topic and a partition for ordering?](#39-what-is-the-difference-between-a-topic-and-a-partition-for-ordering)
- [40: What is log.dirs and why spread it across disks?](#40-what-is-logdirs-and-why-spread-it-across-disks)
- [41: What is num.partitions on the broker?](#41-what-is-numpartitions-on-the-broker)
- [42: What is default.replication.factor?](#42-what-is-defaultreplicationfactor)
- [43: What is unclean.leader.election.enable?](#43-what-is-uncleanleaderelectionenable)
- [44: How does Kafka write data to disk?](#44-how-does-kafka-write-data-to-disk)
- [45: What is the high watermark?](#45-what-is-the-high-watermark)
- [46: What tool tests producer performance?](#46-what-tool-tests-producer-performance)
- [47: What is the JVM heap and why keep it moderate for brokers?](#47-what-is-the-jvm-heap-and-why-keep-it-moderate-for-brokers)
- [48: What is a topic config and how is it different from a broker config?](#48-what-is-a-topic-config-and-how-is-it-different-from-a-broker-config)
- [49: What does a high number of under-replicated partitions mean?](#49-what-does-a-high-number-of-under-replicated-partitions-mean)
- [50: Which metrics should you watch first on a Kafka cluster?](#50-which-metrics-should-you-watch-first-on-a-kafka-cluster)

### Moderate Questions (51-100)

- [51: How do you choose between gzip, snappy, lz4 and zstd?](#51-how-do-you-choose-between-gzip-snappy-lz4-and-zstd)
- [52: How does batch size change producer throughput?](#52-how-does-batch-size-change-producer-throughput)
- [53: How do you tune linger.ms for latency-sensitive and throughput-heavy workloads?](#53-how-do-you-tune-lingerms-for-latency-sensitive-and-throughput-heavy-workloads)
- [54: Why do acks=all and min.insync.replicas=2 matter for performance?](#54-why-do-acksall-and-mininsyncreplicas2-matter-for-performance)
- [55: What do idempotence and transactions cost?](#55-what-do-idempotence-and-transactions-cost)
- [56: How does read_committed affect consumers?](#56-how-does-read_committed-affect-consumers)
- [57: What is max.in.flight.requests.per.connection and how does it affect order?](#57-what-is-maxinflightrequestsperconnection-and-how-does-it-affect-order)
- [58: How do you tune retries in KafkaJS?](#58-how-do-you-tune-retries-in-kafkajs)
- [59: How do fetch.min.bytes and fetch.max.wait.ms reduce broker load?](#59-how-do-fetchminbytes-and-fetchmaxwaitms-reduce-broker-load)
- [60: What does max.partition.fetch.bytes control?](#60-what-does-maxpartitionfetchbytes-control)
- [61: How do you set consumer concurrency in KafkaJS?](#61-how-do-you-set-consumer-concurrency-in-kafkajs)
- [62: How do eachBatch and resolveOffset help throughput in KafkaJS?](#62-how-do-eachbatch-and-resolveoffset-help-throughput-in-kafkajs)
- [63: Why does the classic rebalance protocol stop consumption?](#63-why-does-the-classic-rebalance-protocol-stop-consumption)
- [64: What is the cooperative sticky assignor?](#64-what-is-the-cooperative-sticky-assignor)
- [65: What is KIP-848 and the new consumer group protocol?](#65-what-is-kip-848-and-the-new-consumer-group-protocol)
- [66: How do static group members reduce rebalances?](#66-how-do-static-group-members-reduce-rebalances)
- [67: How should you set session.timeout.ms and heartbeat.interval.ms?](#67-how-should-you-set-sessiontimeoutms-and-heartbeatintervalms)
- [68: Why do long jobs cause a consumer to leave the group?](#68-why-do-long-jobs-cause-a-consumer-to-leave-the-group)
- [69: How do you use pause and resume in KafkaJS for backpressure?](#69-how-do-you-use-pause-and-resume-in-kafkajs-for-backpressure)
- [70: How do you read consumer lag from Node.js?](#70-how-do-you-read-consumer-lag-from-nodejs)
- [71: What is the difference between the log end offset and the committed offset?](#71-what-is-the-difference-between-the-log-end-offset-and-the-committed-offset)
- [72: How do you read lag per partition with the command line?](#72-how-do-you-read-lag-per-partition-with-the-command-line)
- [73: What do num.network.threads and num.io.threads do?](#73-what-do-numnetworkthreads-and-numiothreads-do)
- [74: What does num.replica.fetchers do?](#74-what-does-numreplicafetchers-do)
- [75: Which settings tune replication throughput?](#75-which-settings-tune-replication-throughput)
- [76: What does log.segment.bytes control?](#76-what-does-logsegmentbytes-control)
- [77: What is log.retention.check.interval.ms?](#77-what-is-logretentioncheckintervalms)
- [78: How does compaction affect performance?](#78-how-does-compaction-affect-performance)
- [79: How do you change a topic config on a running cluster?](#79-how-do-you-change-a-topic-config-on-a-running-cluster)
- [80: What breaks when you increase the partition count?](#80-what-breaks-when-you-increase-the-partition-count)
- [81: How do you move partitions to new brokers?](#81-how-do-you-move-partitions-to-new-brokers)
- [82: How do you handle a hot partition from skewed keys?](#82-how-do-you-handle-a-hot-partition-from-skewed-keys)
- [83: What do socket buffer settings do?](#83-what-do-socket-buffer-settings-do)
- [84: How does JVM garbage collection affect the broker?](#84-how-does-jvm-garbage-collection-affect-the-broker)
- [85: How do you size broker disks?](#85-how-do-you-size-broker-disks)
- [86: How do you size network bandwidth for a cluster?](#86-how-do-you-size-network-bandwidth-for-a-cluster)
- [87: How does rack awareness help performance and cost?](#87-how-does-rack-awareness-help-performance-and-cost)
- [88: How do you set timeouts for KafkaJS clients?](#88-how-do-you-set-timeouts-for-kafkajs-clients)
- [89: What usually limits a Node.js producer?](#89-what-usually-limits-a-nodejs-producer)
- [90: How do minBytes and maxBytesPerPartition affect a KafkaJS consumer?](#90-how-do-minbytes-and-maxbytesperpartition-affect-a-kafkajs-consumer)
- [91: How do you check partition layout from Node.js?](#91-how-do-you-check-partition-layout-from-nodejs)
- [92: What happens when a consumer group falls behind the retention window?](#92-what-happens-when-a-consumer-group-falls-behind-the-retention-window)
- [93: How do you handle producer backpressure in Node.js?](#93-how-do-you-handle-producer-backpressure-in-nodejs)
- [94: How do you batch several records into one KafkaJS send?](#94-how-do-you-batch-several-records-into-one-kafkajs-send)
- [95: How does the Confluent JavaScript client differ in performance from KafkaJS?](#95-how-does-the-confluent-javascript-client-differ-in-performance-from-kafkajs)
- [96: How do you inspect batches on disk?](#96-how-do-you-inspect-batches-on-disk)
- [97: Why should auto.create.topics.enable be off in production?](#97-why-should-autocreatetopicsenable-be-off-in-production)
- [98: How do you export Kafka JMX metrics to Prometheus?](#98-how-do-you-export-kafka-jmx-metrics-to-prometheus)
- [99: What do the request metrics measure?](#99-what-do-the-request-metrics-measure)
- [100: How do you tell a slow consumer from a slow broker?](#100-how-do-you-tell-a-slow-consumer-from-a-slow-broker)

### Advanced Questions (101-150)

- [101: When does zero copy stop working?](#101-when-does-zero-copy-stop-working)
- [102: How does the page cache interact with retention and memory sizing?](#102-how-does-the-page-cache-interact-with-retention-and-memory-sizing)
- [103: How does the KRaft controller quorum affect performance?](#103-how-does-the-kraft-controller-quorum-affect-performance)
- [104: How does KRaft handle leader elections compared with ZooKeeper?](#104-how-does-kraft-handle-leader-elections-compared-with-zookeeper)
- [105: How does the KIP-848 server-side assignor work?](#105-how-does-the-kip-848-server-side-assignor-work)
- [106: How does KIP-848 reduce rebalance pauses?](#106-how-does-kip-848-reduce-rebalance-pauses)
- [107: How do you move an existing consumer group to the new protocol?](#107-how-do-you-move-an-existing-consumer-group-to-the-new-protocol)
- [108: How do share groups (KIP-932) differ from classic consumer groups?](#108-how-do-share-groups-kip-932-differ-from-classic-consumer-groups)
- [109: When should you use a share group instead of a consumer group?](#109-when-should-you-use-a-share-group-instead-of-a-consumer-group)
- [110: How does tiered storage change performance and retention?](#110-how-does-tiered-storage-change-performance-and-retention)
- [111: What is the status of diskless topics in Kafka?](#111-what-is-the-status-of-diskless-topics-in-kafka)
- [112: How does min.insync.replicas affect tail latency?](#112-how-does-mininsyncreplicas-affect-tail-latency)
- [113: What is the trade-off with unclean leader election?](#113-what-is-the-trade-off-with-unclean-leader-election)
- [114: How do request.timeout.ms and delivery.timeout.ms fit together?](#114-how-do-requesttimeoutms-and-deliverytimeoutms-fit-together)
- [115: How does buffer.memory interact with batching?](#115-how-does-buffermemory-interact-with-batching)
- [116: How does the idempotent producer track sequence numbers?](#116-how-does-the-idempotent-producer-track-sequence-numbers)
- [117: How do transactions use the coordinator?](#117-how-do-transactions-use-the-coordinator)
- [118: How do you build exactly-once processing in KafkaJS?](#118-how-do-you-build-exactly-once-processing-in-kafkajs)
- [119: What are incremental fetch sessions?](#119-what-are-incremental-fetch-sessions)
- [120: How do you tune the log cleaner for compacted topics?](#120-how-do-you-tune-the-log-cleaner-for-compacted-topics)
- [121: How do partition counts affect leadership balance?](#121-how-do-partition-counts-affect-leadership-balance)
- [122: What does auto.leader.rebalance.enable do?](#122-what-does-autoleaderrebalanceenable-do)
- [123: How do quotas protect a cluster?](#123-how-do-quotas-protect-a-cluster)
- [124: How do you tune compression level?](#124-how-do-you-tune-compression-level)
- [125: How do TLS and SASL affect throughput?](#125-how-do-tls-and-sasl-affect-throughput)
- [126: How do you size brokers for a target throughput?](#126-how-do-you-size-brokers-for-a-target-throughput)
- [127: Why keep disk use below a safe limit?](#127-why-keep-disk-use-below-a-safe-limit)
- [128: How do you handle large messages?](#128-how-do-you-handle-large-messages)
- [129: How does ISR flapping hurt performance?](#129-how-does-isr-flapping-hurt-performance)
- [130: How do you detect and fix under-replicated partitions?](#130-how-do-you-detect-and-fix-under-replicated-partitions)
- [131: How do you design consumers so rebalances do not cause duplicate side effects?](#131-how-do-you-design-consumers-so-rebalances-do-not-cause-duplicate-side-effects)
- [132: How do you handle I/O-heavy processing without breaking per-key order?](#132-how-do-you-handle-io-heavy-processing-without-breaking-per-key-order)
- [133: How do you handle poison messages without stalling a partition?](#133-how-do-you-handle-poison-messages-without-stalling-a-partition)
- [134: What are the trade-offs between partition-level and key-level parallelism?](#134-what-are-the-trade-offs-between-partition-level-and-key-level-parallelism)
- [135: How does a Kafka Streams state store affect performance?](#135-how-does-a-kafka-streams-state-store-affect-performance)
- [136: How do you design topic partitioning for a multi-tenant system?](#136-how-do-you-design-topic-partitioning-for-a-multi-tenant-system)
- [137: How do you measure end-to-end latency accurately?](#137-how-do-you-measure-end-to-end-latency-accurately)
- [138: How do you run a load test that matches production?](#138-how-do-you-run-a-load-test-that-matches-production)
- [139: How do you diagnose a GC pause that causes ISR loss?](#139-how-do-you-diagnose-a-gc-pause-that-causes-isr-loss)
- [140: What changes when you run Kafka on Kubernetes with an operator?](#140-what-changes-when-you-run-kafka-on-kubernetes-with-an-operator)
- [141: Why are the default flush settings usually right?](#141-why-are-the-default-flush-settings-usually-right)
- [142: What happens to producers during a controller failover?](#142-what-happens-to-producers-during-a-controller-failover)
- [143: How do you decide between many small topics and a few big topics?](#143-how-do-you-decide-between-many-small-topics-and-a-few-big-topics)
- [144: What does a high total partition count cost?](#144-what-does-a-high-total-partition-count-cost)
- [145: How does producer compression interact with the broker?](#145-how-does-producer-compression-interact-with-the-broker)
- [146: Scenario: consumer lag keeps growing while the consumers use little CPU. What do you check?](#146-scenario-consumer-lag-keeps-growing-while-the-consumers-use-little-cpu-what-do-you-check)
- [147: Scenario: throughput drops after you add brokers. What do you check?](#147-scenario-throughput-drops-after-you-add-brokers-what-do-you-check)
- [148: Scenario: a Node.js service rebalances often during deploys. How do you fix it?](#148-scenario-a-nodejs-service-rebalances-often-during-deploys-how-do-you-fix-it)
- [149: Scenario: a broker disk fills up within hours. What do you do?](#149-scenario-a-broker-disk-fills-up-within-hours-what-do-you-do)
- [150: Scenario: a team wants to move a Node.js service from KafkaJS to @confluentinc/kafka-javascript. What is the plan?](#150-scenario-a-team-wants-to-move-a-nodejs-service-from-kafkajs-to-confluentinckafka-javascript-what-is-the-plan)

---

# Easy Questions (1-50)

## 1: What does performance mean for a Kafka cluster?

Performance in Kafka usually means three things: throughput (how many messages or bytes per second the cluster moves), latency (how long a message takes from producer to consumer), and durability (how safe a write is if a broker fails). Most tuning changes move one of these at the cost of another. For example, waiting longer before sending a batch raises throughput and delays each message a little.

## 2: What is a partition and why does it affect throughput?

A partition is an ordered, append-only log that belongs to a topic. Each partition has one leader broker that handles reads and writes, so the partition is the unit of parallelism for both producers and consumers. More partitions spread the load across more brokers and more consumers, but each partition still has to be written and replicated in order.

## 3: How does the number of partitions limit consumer parallelism?

Within one consumer group, a partition is assigned to at most one consumer at a time. If a topic has 6 partitions, a group can run up to 6 active consumers that each read data. A seventh consumer in the same group sits idle until another one leaves.

## 4: How do you choose a partition count for a topic?

Start with the target throughput divided by the throughput one partition can handle in your setup, then add headroom for the number of consumers you expect to run. Measure a single partition with a load test before you pick a number, because the real limit depends on message size, acks and disk speed. Keep the count modest, since each partition adds files, memory and replication work on every broker.

## 5: What is batch.size on the producer?

The producer collects records for each partition into a batch before sending it. The batch.size setting sets the maximum size of one batch in bytes, with a default of 16384 (16 KB). Larger batches send fewer requests and usually compress better, which raises throughput.

## 6: What is linger.ms and how does it work with batch.size?

linger.ms is the time the producer waits for more records before it sends a batch that is not yet full. A batch is sent when it reaches batch.size or when linger.ms expires, whichever comes first. The Kafka 4.0 default is 5 ms, which gives a small wait for batching. Raising it to 10 to 20 ms often helps throughput further with only a small latency cost.

## 7: What does compression.type do and which codec should you pick?

compression.type controls how record batches are compressed. The options are none, gzip, snappy, lz4, zstd and producer. Use lz4 or zstd for a good balance of speed and ratio, gzip for the best ratio when CPU is cheap, and none only when the data is already compressed or CPU is the bottleneck.

## 8: What does acks do on the producer?

The acks setting says how many replicas must confirm a write before the producer gets a success response. acks=0 does not wait at all, acks=1 waits for the leader only, and acks=all (or -1) waits for every in-sync replica. In Kafka 4.x, the default is acks=all, which is the safest choice and is the default for the idempotent producer.

## 9: What is enable.idempotence and why turn it on?

Idempotence makes the producer write each record exactly once to a partition, even when a request is retried after a network error. The broker detects duplicates using a producer ID and a sequence number per partition. In Kafka 4.x, enable.idempotence is true by default, and the cost is small compared with the duplicate records it prevents.

## 10: What is fetch.min.bytes on the consumer?

fetch.min.bytes is the smallest amount of data the broker should return for a fetch request. The broker waits until it has that much data or until fetch.max.wait.ms expires. Raising it reduces the number of small fetch responses, which lowers CPU and network overhead, at the cost of some latency.

## 11: What is fetch.max.wait.ms?

fetch.max.wait.ms is the longest time the broker waits for fetch.min.bytes to be available before it returns the data it has. The default is 500 ms. If the topic is quiet, this value sets the minimum delay a consumer sees before it gets an empty response.

## 12: What is max.poll.records?

max.poll.records sets the maximum number of records that one poll() call returns, with a default of 500. It controls how much work a consumer takes on per loop. Lower it when each record is slow to process, so the consumer can commit and send heartbeats in time.

## 13: What are session.timeout.ms and heartbeat.interval.ms?

session.timeout.ms is how long the group coordinator waits for a heartbeat from a consumer before it removes that consumer and starts a rebalance. heartbeat.interval.ms is how often the consumer sends a heartbeat. Keep the heartbeat interval at about one third of the session timeout so a few lost heartbeats do not trigger a rebalance.

## 14: What is max.poll.interval.ms?

max.poll.interval.ms is the longest allowed gap between two poll() calls. If a consumer takes longer than this to process a batch and call poll() again, the consumer leaves the group. The default is 300000 ms (5 minutes), so a slow batch that goes over this limit causes a rebalance.

## 15: What is a consumer group and what is a rebalance?

A consumer group is a set of consumers that share a topic's partitions, so each message is processed once by the group. A rebalance happens when the set of members or the partitions change, and the group coordinator reassigns partitions to the current members. Rebalances pause consumption, so frequent rebalances hurt throughput.

## 16: What is consumer lag?

Consumer lag is the gap between the newest offset in a partition and the last offset the group has committed. A small, steady lag is normal, while growing lag means consumers cannot keep up with producers. It is the most useful single metric for consumer health.

## 17: How do you check consumer lag from the command line?

Use the kafka-consumer-groups.sh tool with the --describe flag and the group name. The output lists each partition with its current offset, log end offset and lag. Example:

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group billing
```

## 18: What is the page cache and why does Kafka depend on it?

The page cache is the memory the operating system uses to hold recently read and written files. Kafka writes log segments to disk through the page cache and reads recent data from it, so consumers that are close to the head of the log rarely touch the disk. Leave a large part of each broker's RAM free for the page cache instead of giving it to the JVM heap.

## 19: What is zero copy in Kafka?

Zero copy lets the broker send log data to a socket with the sendfile system call, which moves bytes from the page cache to the network card without copying them into user space. This cuts CPU use and memory copies on the read path. It works only when the data is sent as-is, so TLS encryption and some message transformations can turn it off.

## 20: What is a log segment?

A log segment is a file that holds a range of records for one partition. The broker creates a new segment when the current one reaches log.segment.bytes or log.roll.ms. Old segments are deleted or compacted as a whole, which keeps the cleanup cheap.

## 21: What do retention.ms and retention.bytes control?

retention.ms sets how long Kafka keeps records before they can be deleted, with a default of 7 days (604800000 ms). retention.bytes sets the maximum size of one partition's log. Kafka deletes whole segments that are older than the limit, so the actual retained data can be a little larger than the setting.

## 22: What is a replication factor?

The replication factor is the number of copies of each partition across brokers. A replication factor of 3 means one leader and two followers hold the same data. More copies protect data against broker failure, but each extra copy adds disk writes and network traffic on the producer path.

## 23: What is min.insync.replicas?

min.insync.replicas is the smallest number of in-sync replicas that must hold a write before the broker accepts it when the producer uses acks=all. A common setting is 2 with a replication factor of 3. If fewer replicas are in sync, the producer gets an error instead of a write that could be lost.

## 24: What is the ISR?

The ISR, or in-sync replica set, is the group of replicas that have caught up with the leader within the allowed lag time (replica.lag.time.max.ms). Only ISR members can become leader without data loss. A shrinking ISR is an early sign of a slow broker or a slow disk.

## 25: What is KRaft?

KRaft (Kafka Raft) is the built-in consensus mode that replaces ZooKeeper for storing cluster metadata. Brokers and controllers use a Raft quorum to agree on topics, partitions and leaders. Kafka 4.0 removed ZooKeeper support, so every Kafka 4.x cluster runs in KRaft mode.

## 26: What is log compaction?

Log compaction keeps only the latest record for each key in a partition, and it is set with cleanup.policy=compact on a topic. It suits changelog or state topics where the latest value matters most. The cleaner runs in the background, so compaction adds disk and CPU work on the broker.

## 27: What is a broker and how is load spread across brokers?

A broker is a Kafka server that stores partitions and serves client requests. Each partition has a leader on one broker, so leadership and replicas decide how load is shared. Spreading leaders evenly across brokers is one of the simplest ways to balance traffic.

## 28: How do you create a topic with a set number of partitions and replicas?

Use the kafka-topics.sh tool, or the Admin API in code. The command below creates a topic with 12 partitions and a replication factor of 3:

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --create \
  --topic orders --partitions 12 --replication-factor 3
```

## 29: How do you create a topic from Node.js with KafkaJS?

Create an admin client, connect it, and call createTopics. Set the partition count and replication factor explicitly so the topic does not depend on broker defaults.

```javascript
const { Kafka } = require("kafkajs");

const kafka = new Kafka({ clientId: "ops", brokers: ["localhost:9092"] });
const admin = kafka.admin();

async function createOrdersTopic() {
  await admin.connect();
  await admin.createTopics({
    topics: [{ topic: "orders", numPartitions: 12, replicationFactor: 3 }],
  });
  await admin.disconnect();
}

createOrdersTopic();
```

## 30: How do you turn on compression in a KafkaJS producer?

Pass the compression option to producer.send with a value from CompressionTypes. KafkaJS includes GZIP support out of the box. Snappy and LZ4 need a separate codec package to be registered before you can use them.

```javascript
const { Kafka, CompressionTypes } = require("kafkajs");

const kafka = new Kafka({
  clientId: "orders-api",
  brokers: ["localhost:9092"],
});
const producer = kafka.producer({ idempotent: true });

async function publish(order) {
  await producer.connect();
  await producer.send({
    topic: "orders",
    compression: CompressionTypes.GZIP,
    messages: [{ key: order.id, value: JSON.stringify(order) }],
  });
}
```

## 31: How do you send many records in one request with KafkaJS?

Put several objects in the messages array of a single producer.send call. KafkaJS groups them into the same request for the partition, which means fewer round trips. Keep the array to a size that fits within the producer's batch and request limits.

## 32: What does the default partitioner do with keys?

The default partitioner hashes the record key with murmur2 and takes the result modulo the partition count, so the same key always goes to the same partition while the count stays the same. Records without a key are spread across partitions. Changing the partition count changes the mapping for existing keys.

## 33: Why do keys matter for ordering?

Kafka keeps order only within a partition, so records that share a key must go to one partition to stay in order. A consumer that reads that partition sees them in the order they were written. Using a key for ordering is the main reason to pick one over random partitioning.

## 34: What is the difference between throughput and latency?

Throughput is the amount of data moved over time, measured in messages or bytes per second. Latency is the time one message takes to move from producer to consumer. Batching and compression raise throughput, while waiting for batches raises latency, so tuning starts with which of the two your system needs most.

## 35: What is end-to-end latency in Kafka?

End-to-end latency is the time from when the producer sends a record to when a consumer processes it. It includes producer batching, the replication wait for acks, the consumer fetch wait, and the processing time in the application. Measure each part separately to find the slowest one.

## 36: What is buffer.memory on the producer?

buffer.memory is the total memory the producer can use to hold records that are waiting to be sent, with a default of 32 MB. When the buffer is full, send() blocks for up to max.block.ms and then throws an error. A slow broker or a low buffer can make the producer stall.

## 37: What does auto.offset.reset do?

auto.offset.reset decides where a consumer starts when the group has no committed offset for a partition. earliest starts at the oldest record and latest starts at the newest one. Pick earliest when you must not skip data, because latest silently drops records that arrived before the consumer started.

## 38: What is the tradeoff of enable.auto.commit?

With auto commit, the consumer commits offsets on a timer, which is simple but can commit records before they are processed. If the consumer crashes after a commit but before processing, those records are lost. Manual commits after processing give at-least-once delivery at the cost of some extra code.

## 39: What is the difference between a topic and a partition for ordering?

A topic has no ordering guarantee across its partitions, while each partition keeps a strict order. If you need total order across a topic, use one partition, which removes parallelism. Most systems use keys to get per-entity order with many partitions.

## 40: What is log.dirs and why spread it across disks?

log.dirs is a list of directories where the broker stores partition logs. When you give it several directories on different disks, the broker places each partition on one of them, so the disks share the write load. This is a simple way to get more disk throughput without changing the cluster.

## 41: What is num.partitions on the broker?

num.partitions is the default partition count for new topics that do not set one. The default is 1, which is almost always too small for a production topic. Set it to match your normal load, or create topics with an explicit count.

## 42: What is default.replication.factor?

default.replication.factor is the replication factor that new topics get when the request does not set one. Production clusters usually set it to 3. A value of 1 means one broker failure can lose data.

## 43: What is unclean.leader.election.enable?

This setting decides whether a replica that is not in the ISR can become leader when the current leader is gone. Setting it to true keeps the partition available but can lose the records the old leader had that the new one lacks. The default is false, which favors durability over availability.

## 44: How does Kafka write data to disk?

Kafka appends records to log segments and relies on the operating system to flush dirty pages to disk. It does not call fsync for every message by default, since replication already protects data across brokers. This design gives high throughput, and the flush settings can be changed if you need stricter disk durability.

## 45: What is the high watermark?

The high watermark is the highest offset that all in-sync replicas have stored. Consumers can only read up to the high watermark, so they never see a record that could still be lost. Replication lag therefore delays what consumers see, even when the producer has already written the record.

## 46: What tool tests producer performance?

Kafka ships kafka-producer-perf-test.sh, which sends a set number of records of a given size and reports throughput and latency percentiles. Run it against a test topic with the same acks, compression and batch settings as your application. Compare the results before and after a config change.

## 47: What is the JVM heap and why keep it moderate for brokers?

The JVM heap holds broker objects such as request state and metadata caches, while the log data lives on disk and in the page cache. A very large heap makes garbage collection pauses longer and takes memory away from the page cache. A common approach is a heap of 6 to 8 GB on a broker with a lot of RAM, and then leave the rest to the OS.

## 48: What is a topic config and how is it different from a broker config?

A broker config applies to the whole server, such as num.io.threads, while a topic config applies to one topic, such as retention.ms or compression.type. Topic configs override the broker defaults for that topic only. Change topic configs with kafka-configs.sh or the Admin API.

## 49: What does a high number of under-replicated partitions mean?

An under-replicated partition has fewer in-sync replicas than its replication factor. It usually means a broker is down, slow, or overloaded. Durability is lower for those partitions until the replicas catch up.

## 50: Which metrics should you watch first on a Kafka cluster?

Start with consumer lag, under-replicated partitions, offline partitions, request latency for produce and fetch, bytes in and out per broker, and disk usage. These show whether the cluster is healthy, whether consumers keep up, and whether there is room to grow. Add JVM and network metrics once those basics are in place.

# Moderate Questions (51-100)

## 51: How do you choose between gzip, snappy, lz4 and zstd?

Pick based on where your bottleneck is. zstd usually gives the best ratio at reasonable CPU cost, lz4 is the fastest with a modest ratio, snappy sits between them, and gzip compresses hardest but costs the most CPU. Test each codec with real message samples, since JSON with repeated field names compresses very differently from binary data.

## 52: How does batch size change producer throughput?

Bigger batches mean fewer requests, fewer acks to wait for, and better compression, so throughput rises fast at first. After a point the gain flattens, and each batch holds more records that wait in memory. Watch batch-size and compression-rate metrics while you tune rather than picking a number from a blog post.

## 53: How do you tune linger.ms for latency-sensitive and throughput-heavy workloads?

For latency-sensitive paths such as user-facing events, keep linger.ms at 0 to 5 ms so records leave right away. For bulk ingestion such as log shipping, set linger.ms to 20 to 100 ms and a larger batch.size. Check the result with your own load test, because the best value depends on the record rate per partition.

## 54: Why do acks=all and min.insync.replicas=2 matter for performance?

acks=all makes the leader wait for the slowest in-sync follower, so one slow broker raises produce latency for every partition it follows. min.insync.replicas=2 with a replication factor of 3 keeps writes safe when one broker is down, and the producer gets an error instead of losing data. Plan for the tail latency from the slowest replica, not the average.

```properties
# topic-level settings for a durable topic
replication.factor=3
min.insync.replicas=2
```

## 55: What do idempotence and transactions cost?

Idempotence adds a small amount of broker work to track sequence numbers per partition. Transactions cost more, since the producer registers with a transaction coordinator, writes markers, and the consumer waits for commit markers when it uses read_committed. Use transactions only for read-process-write flows that need exactly-once results.

## 56: How does read_committed affect consumers?

With isolation.level set to read_committed, a consumer only returns records from committed transactions. It cannot read past the last stable offset, so an open transaction holds back the consumer. Long transactions therefore increase consumer lag even when the broker is healthy.

## 57: What is max.in.flight.requests.per.connection and how does it affect order?

It sets how many unacknowledged produce requests can be open on one connection. Without idempotence, a higher value combined with retries can reorder records in a partition. With enable.idempotence=true, Kafka keeps order for up to 5 in-flight requests, so you can keep the default and still get throughput.

## 58: How do you tune retries in KafkaJS?

KafkaJS takes a retry option on the client, the producer, or the consumer. You can set retries, the initial wait, and the maximum wait. Keep retries high enough to ride out a leader change, and let idempotence protect against duplicates.

```javascript
const { Kafka } = require("kafkajs");

const kafka = new Kafka({
  clientId: "orders-api",
  brokers: ["kafka-1:9092", "kafka-2:9092", "kafka-3:9092"],
  retry: { initialRetryTime: 300, retries: 8 },
});

const producer = kafka.producer({ idempotent: true });
```

## 59: How do fetch.min.bytes and fetch.max.wait.ms reduce broker load?

Together they make the broker hold a fetch until enough data is ready or the wait expires. A consumer on a quiet topic then gets fewer empty responses, which cuts request rate on the broker. Set fetch.min.bytes to a value that matches your typical batch size, such as 64 KB, and keep fetch.max.wait.ms small enough that latency still meets your target.

## 60: What does max.partition.fetch.bytes control?

It limits how many bytes a consumer can receive from one partition in a single fetch response. A consumer that reads many partitions can use a lot of memory if this value is large, because it multiplies by the partition count. Balance it against fetch.max.bytes, which caps the whole response.

## 61: How do you set consumer concurrency in KafkaJS?

Use the partitionsConsumedConcurrently option in consumer.run to process several partitions at the same time. Each partition still runs in order, so the per-key order holds. Set the value near the number of cores or the connection limit of the downstream service.

```javascript
await consumer.run({
  partitionsConsumedConcurrently: 4,
  eachMessage: async ({ topic, partition, message }) => {
    await handleOrder(JSON.parse(message.value.toString()));
  },
});
```

## 62: How do eachBatch and resolveOffset help throughput in KafkaJS?

eachBatch gives your handler a whole batch of messages, so you can write them to a database in one statement instead of one at a time. Call resolveOffset after each message you finish, so the commit only moves past work that is done. Call heartbeat inside long loops, so the consumer stays in the group.

## 63: Why does the classic rebalance protocol stop consumption?

In the classic protocol, every member of the group must stop, give up its partitions, and rejoin before any work restarts. This is called a stop-the-world rebalance. For a large group, the pause can last tens of seconds, which hurts lag and latency.

## 64: What is the cooperative sticky assignor?

It is an assignment strategy that moves only the partitions that need to change during a rebalance, and the other consumers keep working. It is set with partition.assignment.strategy=cooperative-sticky on classic consumers. It lowers the pause time a lot compared with the eager strategy.

## 65: What is KIP-848 and the new consumer group protocol?

KIP-848 moves partition assignment from the consumers to the group coordinator on the broker. Consumers send heartbeats and the coordinator computes the assignment and sends only the changes. It became generally available in Kafka 4.0. Clients opt in with group.protocol=consumer, and the rebalance pause is much shorter, so new services should prefer it when their client supports it.

## 66: How do static group members reduce rebalances?

Setting group.instance.id gives a consumer a fixed identity. When it restarts within session.timeout.ms, the coordinator gives it back the same partitions without a rebalance. This helps a lot during rolling deploys, where each restart would otherwise trigger a rebalance.

## 67: How should you set session.timeout.ms and heartbeat.interval.ms?

Set the heartbeat interval to about one third of the session timeout, such as 3 seconds and 10 to 45 seconds. A short session timeout detects dead consumers fast, but a garbage collection pause or a busy event loop can cause a false removal. Pick a value that is longer than your worst normal pause.

## 68: Why do long jobs cause a consumer to leave the group?

A consumer must call poll() within max.poll.interval.ms. If a batch takes longer than that, the consumer is treated as dead and leaves the group, which triggers a rebalance. Lower max.poll.records so each loop is shorter, or raise the interval if the work is long but healthy.

## 69: How do you use pause and resume in KafkaJS for backpressure?

Call consumer.pause with the topics and partitions you want to stop, and consumer.resume when the downstream queue has room. This lets one slow partition stop without stopping the whole consumer. Pause in code that runs before you return from the handler.

```javascript
consumer.pause([{ topic: "orders", partitions: [0, 1] }]);
// later, when the queue has room
consumer.resume([{ topic: "orders", partitions: [0, 1] }]);
```

## 70: How do you read consumer lag from Node.js?

Use an admin client. Call fetchOffsets for the group's committed offsets and fetchTopicOffsets for the latest offsets on the topic, then subtract per partition. Send the result to your metrics system on a timer so you can alert on growing lag.

```javascript
const admin = kafka.admin();
await admin.connect();

const committed = await admin.fetchOffsets({
  groupId: "billing",
  topics: ["orders"],
});
const latest = await admin.fetchTopicOffsets("orders");

const latestByPartition = new Map(
  latest.map((p) => [p.partition, Number(p.offset)]),
);
for (const topic of committed) {
  for (const p of topic.partitions) {
    const lag = latestByPartition.get(p.partition) - Number(p.offset);
    console.log({ partition: p.partition, lag });
  }
}
await admin.disconnect();
```

## 71: What is the difference between the log end offset and the committed offset?

The log end offset is the offset of the next record the leader will write, which is the newest end of the log. The committed offset is the position the group has saved as done. The gap between them is the lag, and it grows when consumers are slower than producers.

## 72: How do you read lag per partition with the command line?

The kafka-consumer-groups.sh --describe output has a LAG column for each partition. Look for partitions with a much bigger lag than the others, since that points to a skewed key or a stuck consumer. Run it repeatedly to see whether the lag is shrinking.

## 73: What do num.network.threads and num.io.threads do?

num.network.threads handles reading requests from and writing responses to client sockets. num.io.threads does the real work, such as writing logs and reading data for fetches. If request queue time is high while CPU is idle, these thread pools are often the limit, and raising them can help up to the number of cores.

## 74: What does num.replica.fetchers do?

It sets the number of threads a broker uses to copy data from leaders when it follows partitions. More fetcher threads speed up replication, which helps when a broker has to catch up after a restart. Too many threads add load on the leaders, so raise it slowly.

## 75: Which settings tune replication throughput?

replica.fetch.max.bytes limits how much data a follower fetches per partition per request. replica.fetch.wait.max.ms sets how long a follower waits for data before it asks again. Increasing these, together with num.replica.fetchers, helps a cluster catch up faster after a broker outage.

## 76: What does log.segment.bytes control?

It sets the size at which the broker rolls to a new log segment file, with a default of 1 GB. Small segments let retention delete data sooner, but they create more files for the broker to track. Very large segments make cleanup slower and can delay retention.

## 77: What is log.retention.check.interval.ms?

It is how often the broker checks for log segments that can be deleted under the retention policy, with a default of 5 minutes. A shorter interval deletes old data sooner, but it adds small background work. Most clusters keep the default.

## 78: How does compaction affect performance?

The log cleaner reads old segments, keeps the latest record per key, and writes new segments, which costs CPU, disk reads and disk writes. A dirty ratio that is too low makes cleaning run too often, and a high ratio lets logs grow large. Watch cleaner lag and disk use on compacted topics.

## 79: How do you change a topic config on a running cluster?

Use kafka-configs.sh with --entity-type topics and --alter, or call alterConfigs in the Admin API. Topic configs such as retention.ms or compression.type take effect without a restart. Check the result with --describe after the change.

```bash
bin/kafka-configs.sh --bootstrap-server localhost:9092 --entity-type topics \
  --entity-name orders --alter --add-config retention.ms=259200000
```

## 80: What breaks when you increase the partition count?

Records with the same key can move to a different partition, so ordering for that key breaks during the change. Consumers also rebalance, and any code that expects a fixed mapping has to be updated. Plan the increase during a quiet window and tell the consumers about the change.

## 81: How do you move partitions to new brokers?

Use kafka-reassign-partitions.sh with a reassignment plan, or a tool such as Cruise Control that builds one for you. Set a replication throttle first, so the copy does not take all the network bandwidth from live traffic. Remove the throttle after the reassignment finishes.

## 82: How do you handle a hot partition from skewed keys?

A hot partition happens when one key, such as a big tenant or a null key sent to one partition, gets most of the traffic. Split the hot key with a salt, use a compound key, or send that key's traffic to a dedicated topic. Check the producer partitioner first, since a custom partitioner can cause skew by itself.

## 83: What do socket buffer settings do?

socket.send.buffer.bytes and socket.receive.buffer.bytes set the TCP buffer sizes on the broker. On links with high round-trip time, such as cross-region replication, a bigger buffer lets more data be in flight. On local networks the defaults are usually fine.

## 84: How does JVM garbage collection affect the broker?

Long GC pauses can stop request threads, so a follower misses its fetch window and drops out of the ISR. Kafka 4.x uses G1 by default, which suits most brokers. Watch GC pause times and keep the heap at a moderate size so pauses stay short.

## 85: How do you size broker disks?

Multiply the write rate by the retention period and by the replication factor, then add 20 to 30 percent headroom for compaction and growth. For example, 50 MB per second for 3 days with a replication factor of 3 needs about 39 TB before headroom. Keep disk use below a safe limit so cleaning and reassignments have room.

## 86: How do you size network bandwidth for a cluster?

Count the bytes in from producers, the bytes out to consumers, and the replication traffic, which is the write rate multiplied by the replication factor minus one. Add the consumer fan-out, because each consumer group reads the full stream again. Leave room for reassignments and catch-up traffic after a failure.

## 87: How does rack awareness help performance and cost?

Setting broker.rack places replicas across racks or zones, so one zone failure does not take out all copies. With KIP-392, consumers can fetch from the closest replica by setting client.rack and the replica selector, which cuts cross-zone traffic and its cost. The trade-off is slightly more complex placement.

## 88: How do you set timeouts for KafkaJS clients?

KafkaJS has connectionTimeout and requestTimeout on the client. Set them above your normal broker response times and below the time your service can afford to wait. If a request times out while the broker is still working, the retry can create extra load, so pair the timeout with a sensible retry policy.

## 89: What usually limits a Node.js producer?

The event loop is often the limit, since serialization, compression and the send path all run in one thread. Batch records before sending, avoid JSON work on the hot path when a binary format fits, and keep one producer per process instead of creating new ones. Measure event loop lag while the producer runs.

## 90: How do minBytes and maxBytesPerPartition affect a KafkaJS consumer?

minBytes and maxWaitTimeInMs tell the broker how long to wait before answering a fetch, which works the same way as fetch.min.bytes. maxBytesPerPartition caps the data returned for one partition, so a busy partition cannot take all the memory. Tune them against your batch processing cost.

```javascript
const consumer = kafka.consumer({
  groupId: "billing",
  minBytes: 65536,
  maxWaitTimeInMs: 500,
  maxBytesPerPartition: 1048576,
});
```

## 91: How do you check partition layout from Node.js?

Call admin.fetchTopicMetadata with the topic name. It returns each partition with its leader, replicas and ISR. Use it in a health check to confirm that leaders are spread across brokers and that the ISR has all replicas.

## 92: What happens when a consumer group falls behind the retention window?

Once the oldest record is deleted, the group cannot read the missing range and jumps forward to the earliest offset that still exists, which means records are skipped. The group may also see an OffsetOutOfRange error and reset based on auto.offset.reset. Size retention to cover your worst expected lag plus recovery time.

## 93: How do you handle producer backpressure in Node.js?

Await each send call or keep a bounded number of pending sends. An unbounded loop that calls send without waiting fills the buffer and then blocks or fails. A simple queue with a limit on in-flight sends keeps memory stable.

```javascript
async function sendAll(records, limit = 100) {
  for (let i = 0; i < records.length; i += limit) {
    const chunk = records.slice(i, i + limit);
    await Promise.all(
      chunk.map((r) => producer.send({ topic: "events", messages: [r] })),
    );
  }
}
```

## 94: How do you batch several records into one KafkaJS send?

Group records that share a topic and put them in a single messages array. One call then sends them in one request, which cuts round trips. Mixing topics needs one send call per topic, so group by topic first.

## 95: How does the Confluent JavaScript client differ in performance from KafkaJS?

The @confluentinc/kafka-javascript package wraps librdkafka, the C client that Kafka tools use, so the network and batching work runs in native code. It exposes a KafkaJS-compatible API, which makes migration easier. Benchmark both with your own message sizes, because the gain depends on the workload.

## 96: How do you inspect batches on disk?

Use kafka-dump-log.sh on a segment file to see record batches, their compression type, sizes and offsets. It shows whether producers are sending small batches. Run it on a copy or a quiet segment, since it reads the file directly.

```bash
bin/kafka-dump-log.sh --files /var/lib/kafka/data/orders-0/00000000000000000000.log --print-data-log
```

## 97: Why should auto.create.topics.enable be off in production?

When it is on, a producer or consumer that asks for a missing topic creates it with the broker defaults, such as 1 partition and a replication factor that may be too low. Typos in topic names then create real topics. Create topics through a deployment step with explicit settings.

## 98: How do you export Kafka JMX metrics to Prometheus?

Run the JMX exporter as a Java agent on the broker or as a sidecar, and map the MBeans you need in its config file. Include request metrics, log flush metrics, replica manager metrics and controller metrics. Keep the rule set small, since the full JMX tree is large and slow to scrape.

## 99: What do the request metrics measure?

Each produce or fetch request has TotalTimeMs, which is split into RequestQueueTimeMs, LocalTimeMs, RemoteTimeMs and ResponseQueueTimeMs. A high queue time points to too few network or I/O threads. A high remote time points to slow followers or acks=all waiting on replicas.

## 100: How do you tell a slow consumer from a slow broker?

Check the broker's fetch and produce total time and the consumer's processing time. If broker times are low but lag grows, the consumer or its downstream services are the problem. If broker request times are high and CPU or disk is busy, fix the cluster first.

# Advanced Questions (101-150)

## 101: When does zero copy stop working?

Zero copy needs the broker to send bytes straight from the page cache to the socket. TLS encryption forces the data through user space, because the broker must encrypt it first, so the benefit disappears for encrypted listeners. Some consumers also need data that differs from what is stored, which requires a copy as well. Measure CPU on brokers with and without TLS to see the real cost.

## 102: How does the page cache interact with retention and memory sizing?

Recent segments stay in the page cache, so a consumer reading near the head avoids disk. Old data that a lagging consumer reads pushes out the cached recent data, which slows everyone. Size RAM so the working set of the hot segments, across all partitions a broker serves, fits in the cache.

## 103: How does the KRaft controller quorum affect performance?

Controllers store cluster metadata in the __cluster_metadata log and use Raft to replicate it. Every topic, partition and leader change is a metadata record, so a large partition count makes this log bigger and slows recovery. Use three or five dedicated controllers for production, and keep their disks fast because metadata commits wait on them.

```properties
# KRaft combined or dedicated roles (example for a dedicated controller)
process.roles=controller
node.id=1
controller.quorum.bootstrap.servers=ctrl-1:9093,ctrl-2:9093,ctrl-3:9093
controller.listener.names=CONTROLLER
```

## 104: How does KRaft handle leader elections compared with ZooKeeper?

In the ZooKeeper design, the controller read partition state from ZooKeeper and loaded it all after a failover. In KRaft, the active controller already has the metadata in memory and brokers apply the metadata log incrementally. Failover is faster, and clusters with many partitions recover in less time.

## 105: How does the KIP-848 server-side assignor work?

The group coordinator computes the assignment using a server-side assignor. The default is uniform, and range is also available through group.remote.assignor on the broker side. Consumers only report their state and receive their new partitions, so the coordinator can reassign just the partitions that changed.

## 106: How does KIP-848 reduce rebalance pauses?

The new protocol does not stop every member at once. The coordinator computes the target assignment and each consumer moves toward it through heartbeats, so consumers that are not affected keep processing. Rebalances end sooner, and a new member joining does not cause a full stop of the group.

## 107: How do you move an existing consumer group to the new protocol?

Change the consumer config to group.protocol=consumer and redeploy the consumers. Check that your client library supports the new protocol and that your brokers run a version that includes it. Test the switch on a staging group first, since the assignor and the protocol choice affect how partitions move during the change.

## 108: How do share groups (KIP-932) differ from classic consumer groups?

A share group lets many consumers read the same partition, and each record is delivered to one consumer that must acknowledge it. The broker tracks per-record state, so the share group does not need one consumer per partition. Share groups were production-ready in Kafka 4.2, and they give up strict per-partition ordering for queue-like throughput.

## 109: When should you use a share group instead of a consumer group?

Use a share group for work queues where records are independent, such as sending emails or resizing images, and you want more consumers than partitions. Keep classic or consumer-protocol groups for ordered stream processing, such as updating an account balance per key. The choice is about whether order per key matters.

## 110: How does tiered storage change performance and retention?

KIP-405 tiered storage moves older log segments to a remote store such as S3, while recent data stays on local disks. Reads for old data go to the remote tier, which is slower, so tail consumers stay fast and backfills take longer. Enable it per topic with remote.storage.enable=true and set local.retention.ms to keep local disk use small.

## 111: What is the status of diskless topics in Kafka?

KIP-1150 for diskless topics passed its vote in early 2026, and it stores data in object storage instead of broker disks. The detailed design in KIP-1163 and KIP-1164 was still in progress when this file was written. Do not build a production plan around diskless topics until your Kafka distribution ships them as stable.

## 112: How does min.insync.replicas affect tail latency?

With acks=all, a produce request waits until every in-sync replica has the record, so the slowest in-sync follower sets the tail latency. A bigger ISR means a bigger chance of one slow replica. Setting min.insync.replicas lower reduces the wait only by allowing fewer copies, so the durability trade-off has to be explicit.

## 113: What is the trade-off with unclean leader election?

Unclean leader election lets an out-of-sync replica become leader, which keeps the partition writable after a broker failure. Records that only the old leader had are lost, and offsets can be reused. Keep it off for data that must not be lost, and use it only where availability matters more than completeness.

## 114: How do request.timeout.ms and delivery.timeout.ms fit together?

delivery.timeout.ms is the total time allowed for a record from send to success or failure, including retries. request.timeout.ms is the time for one request. The producer requires delivery.timeout.ms to be at least linger.ms plus request.timeout.ms, so set the delivery timeout to cover several request attempts and the batch wait.

## 115: How does buffer.memory interact with batching?

The producer's accumulator holds batches for all partitions inside buffer.memory. Many partitions with small batches use a lot of the buffer without filling any batch, which blocks send() earlier than expected. Raising buffer.memory or reducing the number of partitions a producer writes to fixes this.

## 116: How does the idempotent producer track sequence numbers?

Each producer gets a producer ID from the broker, and each partition gets a sequence number that increases per batch. The broker remembers the last few sequence numbers per producer and partition, and it rejects duplicates. The cost is memory on the broker for producer state, which grows with the number of active producers.

## 117: How do transactions use the coordinator?

A transactional producer registers with a transaction coordinator, which stores state in the __transaction_state topic. Each transaction adds partition registration and commit or abort markers. The latency cost comes from these extra round trips and from consumers waiting for markers when they read committed data.

## 118: How do you build exactly-once processing in KafkaJS?

Use a transactional producer and send the outputs and the consumer offsets in the same transaction. KafkaJS exposes producer.transaction() and transaction.sendOffsets(). Set a transactionalId that is stable per instance, and handle fenced errors by stopping the old instance.

```javascript
const producer = kafka.producer({
  idempotent: true,
  transactionalId: "orders-processor-1",
  maxInFlightRequests: 1,
});

async function processBatch(batch, offsets) {
  const tx = await producer.transaction();
  try {
    await tx.send({
      topic: "invoices",
      messages: batch.map((m) => ({ value: m })),
    });
    await tx.sendOffsets({
      consumerGroupId: "orders-processor",
      topics: offsets,
    });
    await tx.commit();
  } catch (err) {
    await tx.abort();
    throw err;
  }
}
```

## 119: What are incremental fetch sessions?

KIP-227 added fetch sessions, where a consumer or follower sends the full list of partitions once and then only sends changes. The broker keeps the session state in memory. This cuts request size and CPU when a client reads many partitions, but the number of sessions must be bounded by the broker's session cache.

## 120: How do you tune the log cleaner for compacted topics?

Raise log.cleaner.threads when cleaning falls behind, and tune log.cleaner.dedupe.buffer.size and log.cleaner.io.buffer.load.factor to fit the memory budget. The min.cleanable.dirty.ratio controls how often a partition is compacted. Keep the cleaner ahead of the write rate, since a lagging cleaner makes disk use grow.

## 121: How do partition counts affect leadership balance?

Each broker should lead about the same number of partitions. A topic whose partition count is not a multiple of the broker count leaves some brokers with more leaders. Preferred leader election after a restart moves leadership back to the preferred replica, so leaders stay balanced over time.

## 122: What does auto.leader.rebalance.enable do?

When it is true, the controller periodically moves leadership back to the preferred replica if the imbalance passes leader.imbalance.per.broker.percentage. This keeps load even after failovers. Turn it off during maintenance windows to avoid leadership moves when you do not want them.

## 123: How do quotas protect a cluster?

Quotas limit byte rates per client ID, user or both. Producer and consumer quotas stop one noisy client from taking all the broker's bandwidth, and replication quotas limit reassignment traffic. Set them with kafka-configs.sh or the Admin API, and watch throttle metrics to catch clients that hit the limit.

```bash
bin/kafka-configs.sh --bootstrap-server localhost:9092 --alter \
  --entity-type clients --entity-name orders-api \
  --add-config producer_byte_rate=10485760
```

## 124: How do you tune compression level?

The codec level trades CPU for ratio. In Kafka, compression.gzip.level, compression.lz4.level and compression.zstd.level are producer settings, and the zstd level is often the best starting point. Test the level on real data, because higher levels cost CPU on the producer and can slow the batch path.

## 125: How do TLS and SASL affect throughput?

TLS adds CPU cost on every connection and removes zero copy for the encrypted path. SASL adds an authentication handshake per connection, so connection churn gets expensive. Keep connections long-lived, use a connection pool in clients, and size the broker CPU with TLS on.

## 126: How do you size brokers for a target throughput?

Start with the peak bytes in, multiply by the replication factor for disk and network writes, and add the consumer read fan-out. Divide by the throughput one broker can sustain in a load test, then add headroom for failures, so the cluster can lose one or two brokers and still run. Test with the real message sizes and TLS settings.

## 127: Why keep disk use below a safe limit?

Log cleaning, segment rolling and reassignments all need free disk space, and a nearly full disk can stop writes. Brokers that run out of space go offline, which pushes load to the rest of the cluster. Set alerts well before the limit and keep room for the largest expected reassignment.

## 128: How do you handle large messages?

Kafka is designed for small to medium records, and large records use more memory and slow replication. Compress before the send, raise message.max.bytes and max.request.size only as far as needed, and consider a claim-check pattern where the payload goes to object storage and Kafka holds a pointer. Keep the consumer fetch sizes large enough for the biggest record.

## 129: How does ISR flapping hurt performance?

ISR flapping happens when a follower repeatedly falls out of the ISR and comes back. Each change adds metadata updates and can slow acks=all produce requests for those partitions. Common causes are a slow disk, GC pauses, or a network that drops packets, so check those first.

## 130: How do you detect and fix under-replicated partitions?

Track the UnderReplicatedPartitions metric and the list from kafka-topics.sh with --under-replicated-partitions. Find the broker that is missing from the ISR, then check its disk, network, and GC logs. If the broker is gone, bring it back or reassign its replicas to healthy brokers.

## 131: How do you design consumers so rebalances do not cause duplicate side effects?

Assume a record can be delivered twice after a rebalance, because the last offset might not have been committed. Make the side effect idempotent with a unique key or a database upsert, and store the offset in the same transaction as the write when possible. Test rebalances in staging with a deliberate consumer restart.

## 132: How do you handle I/O-heavy processing without breaking per-key order?

Use partition-level concurrency to process several partitions in parallel, and keep records of one key in order within their partition. For work inside one partition, you can run a bounded pool keyed by the record key, but you must commit offsets only after the earliest unfinished record is done. Otherwise a crash can skip work.

## 133: How do you handle poison messages without stalling a partition?

Catch the error, send the record to a dead letter topic with the error details, and commit its offset so the partition moves on. Count retries per record and only send to the dead letter topic after a limit. Keep the dead letter topic on the same cluster so the records can be replayed.

## 134: What are the trade-offs between partition-level and key-level parallelism?

Partition-level parallelism is simple because each partition stays ordered, but its limit is the partition count. Key-level parallelism lets you run more work than partitions, but you must track order yourself and handle commits carefully. Most Node.js services start with partition-level concurrency and move to key-level only when a profile shows the need.

## 135: How does a Kafka Streams state store affect performance?

Kafka Streams keeps state in RocksDB by default, backed by a changelog topic. The state store cache, the RocksDB block cache and the number of standby replicas all change latency and recovery time. Tune them when a rebalance triggers a long restore from the changelog.

## 136: How do you design topic partitioning for a multi-tenant system?

Choose a key that spreads load across partitions but keeps each tenant's events in order. Use separate topics for tenants with very different volumes, so a large tenant cannot dominate shared partitions. Track per-tenant lag and throughput so you can move a big tenant before it hurts others.

## 137: How do you measure end-to-end latency accurately?

Use the record timestamp from the producer, which is CreateTime by default, and compare it with the time the consumer handles the record. Clock skew between hosts adds error, so sync clocks with NTP or PTP. For broker-side time, compare the LogAppendTime setting when the topic uses it.

## 138: How do you run a load test that matches production?

Use the same record size distribution, key pattern, acks, compression, TLS settings and partition count as production. Run the producer at the target rate, then run the consumers with the same processing cost. Watch broker CPU, disk, lag and the p99 latency, not only the average throughput.

## 139: How do you diagnose a GC pause that causes ISR loss?

Enable GC logging on brokers and line up the pause times with ISR shrink events in the broker logs. If the pauses are long, reduce the heap, check for large allocations, and move to a G1 setting that fits the heap size. Confirm the fix by watching the ISR for a full day under load.

## 140: What changes when you run Kafka on Kubernetes with an operator?

The operator, such as Strimzi, manages broker pods, storage and rolling restarts, which helps with correct configuration. Use persistent volumes with good IOPS, pin brokers to nodes with enough network bandwidth, and set pod resources so the JVM does not get throttled. Rolling restarts need a check that the ISR is healthy before the next pod stops.

## 141: Why are the default flush settings usually right?

Kafka relies on replication for durability, and it lets the OS flush pages in the background. Setting log.flush.interval.messages or log.flush.interval.ms forces frequent fsync calls, which cost a lot of disk throughput. Change these only when your durability needs go beyond replication, and measure the cost first.

## 142: What happens to producers during a controller failover?

Producers keep writing to the partition leaders, which do not depend on the controller for every write. Metadata changes such as new leaders wait for the controller, so producers may see NOT_LEADER errors until the new metadata arrives. Clients refresh metadata and retry, so the impact is short when the retry settings allow it.

## 143: How do you decide between many small topics and a few big topics?

Many topics make it easy to set per-topic retention, ACLs and quotas, but they add partitions and metadata. Few big topics keep the metadata small, but they mix traffic and make per-topic tuning harder. Group data that shares a lifecycle and access rule, and keep the total partition count within what your brokers and controllers handle well.

## 144: What does a high total partition count cost?

Each partition adds log files, index files, replica state and metadata records. Leader elections, recovery after a restart, and reassignments all scale with partition count. Keep the count per broker within the limits your load test shows, and remember that the limit is lower on small brokers.

## 145: How does producer compression interact with the broker?

If the producer compression codec differs from the topic's compression.type, the broker decompresses and recompresses each batch, which costs broker CPU. Set the topic compression.type to producer, or match it to the producer codec, so the broker stores batches as they arrive. Check the broker CPU graph after changing compression.

## 146: Scenario: consumer lag keeps growing while the consumers use little CPU. What do you check?

Low CPU with rising lag usually means the consumers are waiting, not working. Check whether processing calls a slow service or a database, and look at the time spent in each handler. Check fetch settings too, since a very high fetch.min.bytes or a low partition count can cap the throughput.

## 147: Scenario: throughput drops after you add brokers. What do you check?

Partition reassignments copy data across the network and use disk, which can take most of the cluster bandwidth. Check whether a reassignment is running and whether a replication throttle is set. Also check that the new brokers are getting leaders, since a balanced cluster needs preferred leader election after the move.

## 148: Scenario: a Node.js service rebalances often during deploys. How do you fix it?

Set group.instance.id so restarts keep their partitions, and use the new consumer protocol if the client supports it. Make sure the handler does not exceed max.poll.interval.ms during a normal batch, and that graceful shutdown commits offsets before the process exits. Test the deploy with a staging group and count rebalance events.

## 149: Scenario: a broker disk fills up within hours. What do you do?

First confirm which topics grew, usually by checking the write rate per topic against the expected rate. Lower retention on the largest topic if the data can be dropped, or add disk and move partitions to brokers with free space. Find the cause, such as a producer loop or a new topic with a high rate, so the disk does not fill again.

## 150: Scenario: a team wants to move a Node.js service from KafkaJS to @confluentinc/kafka-javascript. What is the plan?

KafkaJS has seen little active development for a while, so check its repository for the current status before you rely on it. The Confluent package offers a KafkaJS-compatible API built on librdkafka. Start by checking the import path and the config mapping in the package docs, then run the existing tests against the new client. Benchmark both clients with production message sizes, switch one service in staging first, and watch lag, rebalance counts and error rates before rolling the change out to more services.
