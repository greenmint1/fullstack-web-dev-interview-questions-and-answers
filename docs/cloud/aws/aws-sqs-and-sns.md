# AWS SQS and SNS Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The questions cover Amazon Simple Queue Service (SQS) and Amazon Simple Notification Service (SNS), including standard and FIFO queues, visibility timeouts, dead-letter queues, topics, subscriptions, filter policies and the fan-out pattern. The answers follow the AWS documentation as of December 2026, and code examples use JavaScript, Node.js and AWS SDK for JavaScript v3 (`@aws-sdk/client-sqs` and `@aws-sdk/client-sns`).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Amazon SQS?](#1-what-is-amazon-sqs)
- [2: What is Amazon SNS?](#2-what-is-amazon-sns)
- [3: What is the difference between a queue and a topic?](#3-what-is-the-difference-between-a-queue-and-a-topic)
- [4: What is the difference between SQS standard and FIFO queues?](#4-what-is-the-difference-between-sqs-standard-and-fifo-queues)
- [5: What does at-least-once delivery mean?](#5-what-does-at-least-once-delivery-mean)
- [6: What is the size limit of an SQS message?](#6-what-is-the-size-limit-of-an-sqs-message)
- [7: What is the visibility timeout?](#7-what-is-the-visibility-timeout)
- [8: How do you delete a message after processing it?](#8-how-do-you-delete-a-message-after-processing-it)
- [9: What is long polling, and how is it different from short polling?](#9-what-is-long-polling-and-how-is-it-different-from-short-polling)
- [10: How do you turn on long polling?](#10-how-do-you-turn-on-long-polling)
- [11: How many messages can one receive call return?](#11-how-many-messages-can-one-receive-call-return)
- [12: How many messages can you send in one batch?](#12-how-many-messages-can-you-send-in-one-batch)
- [13: What is message retention?](#13-what-is-message-retention)
- [14: What is a delay queue?](#14-what-is-a-delay-queue)
- [15: What is a dead-letter queue?](#15-what-is-a-dead-letter-queue)
- [16: What is maxReceiveCount?](#16-what-is-maxreceivecount)
- [17: What is SNS fan-out?](#17-what-is-sns-fan-out)
- [18: How do you subscribe an SQS queue to an SNS topic?](#18-how-do-you-subscribe-an-sqs-queue-to-an-sns-topic)
- [19: What is raw message delivery?](#19-what-is-raw-message-delivery)
- [20: What are message attributes?](#20-what-are-message-attributes)
- [21: Can a Lambda function read messages from an SQS queue?](#21-can-a-lambda-function-read-messages-from-an-sqs-queue)
- [22: What is the size limit of an SNS message?](#22-what-is-the-size-limit-of-an-sns-message)
- [23: What is the SQS Extended Client Library?](#23-what-is-the-sqs-extended-client-library)
- [24: How is SQS billed?](#24-how-is-sqs-billed)
- [25: What is the difference between deleting a message and purging a queue?](#25-what-is-the-difference-between-deleting-a-message-and-purging-a-queue)
- [26: How does SQS encrypt stored messages?](#26-how-does-sqs-encrypt-stored-messages)
- [27: What is an SQS queue policy?](#27-what-is-an-sqs-queue-policy)
- [28: What is MessageGroupId on a FIFO queue?](#28-what-is-messagegroupid-on-a-fifo-queue)
- [29: What is MessageDeduplicationId?](#29-what-is-messagededuplicationid)
- [30: What is content-based deduplication?](#30-what-is-content-based-deduplication)
- [31: How do you create a FIFO queue with the Node.js SDK?](#31-how-do-you-create-a-fifo-queue-with-the-nodejs-sdk)
- [32: How do you send a message with the Node.js SDK?](#32-how-do-you-send-a-message-with-the-nodejs-sdk)
- [33: Can an SNS standard topic send messages to a FIFO queue?](#33-can-an-sns-standard-topic-send-messages-to-a-fifo-queue)
- [34: What is an SNS FIFO topic?](#34-what-is-an-sns-fifo-topic)
- [35: What is the difference between SNS standard and FIFO topics?](#35-what-is-the-difference-between-sns-standard-and-fifo-topics)
- [36: What happens to messages if a consumer crashes?](#36-what-happens-to-messages-if-a-consumer-crashes)
- [37: What is the default visibility timeout, and what is the maximum?](#37-what-is-the-default-visibility-timeout-and-what-is-the-maximum)
- [38: How do you extend the visibility timeout during a long job?](#38-how-do-you-extend-the-visibility-timeout-during-a-long-job)
- [39: What is the difference between SQS and SNS?](#39-what-is-the-difference-between-sqs-and-sns)
- [40: What is an SNS subscription filter policy?](#40-what-is-an-sns-subscription-filter-policy)
- [41: What happens if a subscription has no filter policy?](#41-what-happens-if-a-subscription-has-no-filter-policy)
- [42: Which protocols does SNS support?](#42-which-protocols-does-sns-support)
- [43: What is a topic ARN?](#43-what-is-a-topic-arn)
- [44: How do you publish a message to SNS with the Node.js SDK?](#44-how-do-you-publish-a-message-to-sns-with-the-nodejs-sdk)
- [45: What is the HTTP subscription confirmation?](#45-what-is-the-http-subscription-confirmation)
- [46: Can SNS send failed deliveries to a dead-letter queue?](#46-can-sns-send-failed-deliveries-to-a-dead-letter-queue)
- [47: What is the MessageId in SQS?](#47-what-is-the-messageid-in-sqs)
- [48: What are system attributes such as ApproximateReceiveCount?](#48-what-are-system-attributes-such-as-approximatereceivecount)
- [49: How do you check how many messages are waiting in a queue?](#49-how-do-you-check-how-many-messages-are-waiting-in-a-queue)
- [50: What is a common beginner mistake with SQS?](#50-what-is-a-common-beginner-mistake-with-sqs)

### Moderate Questions (51-100)

- [51: How do SNS filter policies match messages, and which operators exist?](#51-how-do-sns-filter-policies-match-messages-and-which-operators-exist)
- [52: What is FilterPolicyScope?](#52-what-is-filterpolicyscope)
- [53: Why does a subscription receive no messages after you add a filter policy?](#53-why-does-a-subscription-receive-no-messages-after-you-add-a-filter-policy)
- [54: How do you handle partial batch failures when Lambda reads from SQS?](#54-how-do-you-handle-partial-batch-failures-when-lambda-reads-from-sqs)
- [55: How should the SQS visibility timeout relate to the Lambda function timeout?](#55-how-should-the-sqs-visibility-timeout-relate-to-the-lambda-function-timeout)
- [56: How do you limit how many Lambda invocations read from one queue at the same time?](#56-how-do-you-limit-how-many-lambda-invocations-read-from-one-queue-at-the-same-time)
- [57: What do BatchSize and MaximumBatchingWindowInSeconds do on an SQS event source mapping?](#57-what-do-batchsize-and-maximumbatchingwindowinseconds-do-on-an-sqs-event-source-mapping)
- [58: How do you make a consumer idempotent with DynamoDB?](#58-how-do-you-make-a-consumer-idempotent-with-dynamodb)
- [59: How do you handle a poison message?](#59-how-do-you-handle-a-poison-message)
- [60: How do you move messages from a dead-letter queue back to the source queue?](#60-how-do-you-move-messages-from-a-dead-letter-queue-back-to-the-source-queue)
- [61: What is a redrive allow policy?](#61-what-is-a-redrive-allow-policy)
- [62: How long should a dead-letter queue keep messages?](#62-how-long-should-a-dead-letter-queue-keep-messages)
- [63: What are SQS fair queues?](#63-what-are-sqs-fair-queues)
- [64: What happens to other messages in a FIFO group when one message keeps failing?](#64-what-happens-to-other-messages-in-a-fifo-group-when-one-message-keeps-failing)
- [65: What are the throughput limits of a FIFO queue?](#65-what-are-the-throughput-limits-of-a-fifo-queue)
- [66: How do you turn on high throughput mode for a FIFO queue?](#66-how-do-you-turn-on-high-throughput-mode-for-a-fifo-queue)
- [67: How does Lambda handle a FIFO queue?](#67-how-does-lambda-handle-a-fifo-queue)
- [68: How do you let SNS and SQS use a KMS key for encryption?](#68-how-do-you-let-sns-and-sqs-use-a-kms-key-for-encryption)
- [69: When would you put an SQS queue between an API and its workers?](#69-when-would-you-put-an-sqs-queue-between-an-api-and-its-workers)
- [70: How do you let another AWS account send messages to your queue?](#70-how-do-you-let-another-aws-account-send-messages-to-your-queue)
- [71: How do you let an EventBridge rule send events to an SQS queue?](#71-how-do-you-let-an-eventbridge-rule-send-events-to-an-sqs-queue)
- [72: How do you set retries and timeouts in the AWS SDK v3 for Node.js?](#72-how-do-you-set-retries-and-timeouts-in-the-aws-sdk-v3-for-nodejs)
- [73: Which CloudWatch metrics should you watch for an SQS queue?](#73-which-cloudwatch-metrics-should-you-watch-for-an-sqs-queue)
- [74: Which metrics and logs show SNS delivery problems?](#74-which-metrics-and-logs-show-sns-delivery-problems)
- [75: How do you control retries when SNS delivers to an HTTP endpoint?](#75-how-do-you-control-retries-when-sns-delivers-to-an-http-endpoint)
- [76: How do you publish to an SNS FIFO topic with the Node.js SDK?](#76-how-do-you-publish-to-an-sns-fifo-topic-with-the-nodejs-sdk)
- [77: When would you choose EventBridge over SNS for fan-out?](#77-when-would-you-choose-eventbridge-over-sns-for-fan-out)
- [78: When would you choose SQS over Kinesis?](#78-when-would-you-choose-sqs-over-kinesis)
- [79: How do you build request and reply with SQS?](#79-how-do-you-build-request-and-reply-with-sqs)
- [80: How do you shut down a Node.js SQS worker without losing messages?](#80-how-do-you-shut-down-a-nodejs-sqs-worker-without-losing-messages)
- [81: How do you delete many messages in one call?](#81-how-do-you-delete-many-messages-in-one-call)
- [82: What does it mean when the backlog keeps growing?](#82-what-does-it-mean-when-the-backlog-keeps-growing)
- [83: How do you test SQS and SNS code without calling AWS?](#83-how-do-you-test-sqs-and-sns-code-without-calling-aws)
- [84: How do you handle message schema changes?](#84-how-do-you-handle-message-schema-changes)
- [85: How do you retry with increasing delays on SQS?](#85-how-do-you-retry-with-increasing-delays-on-sqs)
- [86: What can go wrong if the consumer processes a message but fails to delete it?](#86-what-can-go-wrong-if-the-consumer-processes-a-message-but-fails-to-delete-it)
- [87: What does an SNS topic access policy control?](#87-what-does-an-sns-topic-access-policy-control)
- [88: Can API Gateway send messages to SQS without a Lambda function?](#88-can-api-gateway-send-messages-to-sqs-without-a-lambda-function)
- [89: How do you scale ECS workers based on an SQS queue?](#89-how-do-you-scale-ecs-workers-based-on-an-sqs-queue)
- [90: How do you size a consumer fleet for a queue?](#90-how-do-you-size-a-consumer-fleet-for-a-queue)
- [91: How can you measure end-to-end latency for a message?](#91-how-can-you-measure-end-to-end-latency-for-a-message)
- [92: How do you handle payloads larger than 1 MiB on SQS in Node.js?](#92-how-do-you-handle-payloads-larger-than-1-mib-on-sqs-in-nodejs)
- [93: How do you send different message bodies to different protocols?](#93-how-do-you-send-different-message-bodies-to-different-protocols)
- [94: How do you subscribe a Lambda function to an SNS topic?](#94-how-do-you-subscribe-a-lambda-function-to-an-sns-topic)
- [95: What do you do when messages on a standard queue arrive out of order?](#95-what-do-you-do-when-messages-on-a-standard-queue-arrive-out-of-order)
- [96: What happens to in-flight messages when you change the queue's visibility timeout?](#96-what-happens-to-in-flight-messages-when-you-change-the-queues-visibility-timeout)
- [97: How do you manage queues and topics in infrastructure as code?](#97-how-do-you-manage-queues-and-topics-in-infrastructure-as-code)
- [98: How do you name queues and topics across several environments?](#98-how-do-you-name-queues-and-topics-across-several-environments)
- [99: How do you know when a dead-letter queue has messages?](#99-how-do-you-know-when-a-dead-letter-queue-has-messages)
- [100: How would you design notifications for email, SMS and mobile push?](#100-how-would-you-design-notifications-for-email-sms-and-mobile-push)

### Advanced Questions (101-150)

- [101: How does a standard SQS queue work inside?](#101-how-does-a-standard-sqs-queue-work-inside)
- [102: How does SQS keep order on a FIFO queue?](#102-how-does-sqs-keep-order-on-a-fifo-queue)
- [103: What are the edge cases of the FIFO deduplication window?](#103-what-are-the-edge-cases-of-the-fifo-deduplication-window)
- [104: Does SQS FIFO guarantee exactly-once processing?](#104-does-sqs-fifo-guarantee-exactly-once-processing)
- [105: What is the transactional outbox pattern, and how does it fit with SNS or SQS?](#105-what-is-the-transactional-outbox-pattern-and-how-does-it-fit-with-sns-or-sqs)
- [106: How do you run an outbox relay with an SNS FIFO topic safely?](#106-how-do-you-run-an-outbox-relay-with-an-sns-fifo-topic-safely)
- [107: How do sagas work with SQS and SNS?](#107-how-do-sagas-work-with-sqs-and-sns)
- [108: Why is a long Lambda timeout risky for a batch read from SQS?](#108-why-is-a-long-lambda-timeout-risky-for-a-batch-read-from-sqs)
- [109: How does backpressure work when a queue is the buffer between services?](#109-how-does-backpressure-work-when-a-queue-is-the-buffer-between-services)
- [110: How should a consumer behave when a downstream service is down?](#110-how-should-a-consumer-behave-when-a-downstream-service-is-down)
- [111: Why can an outage fill a DLQ, and how do you recover?](#111-why-can-an-outage-fill-a-dlq-and-how-do-you-recover)
- [112: How do you keep ordering across several topics and queues?](#112-how-do-you-keep-ordering-across-several-topics-and-queues)
- [113: How do you deliver events to several AWS Regions?](#113-how-do-you-deliver-events-to-several-aws-regions)
- [114: How do you fail over a queue-based consumer to another Region?](#114-how-do-you-fail-over-a-queue-based-consumer-to-another-region)
- [115: What is the confused deputy problem for SNS and SQS policies, and how do you prevent it?](#115-what-is-the-confused-deputy-problem-for-sns-and-sqs-policies-and-how-do-you-prevent-it)
- [116: How do you keep SQS and SNS traffic inside a VPC?](#116-how-do-you-keep-sqs-and-sns-traffic-inside-a-vpc)
- [117: How do you audit who sent or read messages?](#117-how-do-you-audit-who-sent-or-read-messages)
- [118: How do you handle personal data in SQS and SNS messages?](#118-how-do-you-handle-personal-data-in-sqs-and-sns-messages)
- [119: How do you choose between one topic and many topics?](#119-how-do-you-choose-between-one-topic-and-many-topics)
- [120: How do you version events shared by many consumers?](#120-how-do-you-version-events-shared-by-many-consumers)
- [121: How do you handle a job that runs longer than the maximum visibility timeout?](#121-how-do-you-handle-a-job-that-runs-longer-than-the-maximum-visibility-timeout)
- [122: What is the trade-off of a very short visibility timeout?](#122-what-is-the-trade-off-of-a-very-short-visibility-timeout)
- [123: How do you measure the cost of an SQS design?](#123-how-do-you-measure-the-cost-of-an-sqs-design)
- [124: How do you control the cost of a fan-out with thousands of subscribers?](#124-how-do-you-control-the-cost-of-a-fan-out-with-thousands-of-subscribers)
- [125: How do you rate-limit publishers when a topic gets too many requests?](#125-how-do-you-rate-limit-publishers-when-a-topic-gets-too-many-requests)
- [126: What happens when SQS throttles your requests, and how should you handle it?](#126-what-happens-when-sqs-throttles-your-requests-and-how-should-you-handle-it)
- [127: How do several workers share a FIFO queue without breaking order?](#127-how-do-several-workers-share-a-fifo-queue-without-breaking-order)
- [128: What is message group locking, and why can a worker get no messages?](#128-what-is-message-group-locking-and-why-can-a-worker-get-no-messages)
- [129: How do you implement message priority with SQS?](#129-how-do-you-implement-message-priority-with-sqs)
- [130: How do you send a message after more than 15 minutes?](#130-how-do-you-send-a-message-after-more-than-15-minutes)
- [131: How do you avoid processing the same event twice across an SNS standard topic and SQS?](#131-how-do-you-avoid-processing-the-same-event-twice-across-an-sns-standard-topic-and-sqs)
- [132: How do you set up dead-letter queues for a fan-out?](#132-how-do-you-set-up-dead-letter-queues-for-a-fan-out)
- [133: How do you test duplicates, reordering and timeouts?](#133-how-do-you-test-duplicates-reordering-and-timeouts)
- [134: How do you process very large messages without loading them all into memory?](#134-how-do-you-process-very-large-messages-without-loading-them-all-into-memory)
- [135: How do you handle message expiry in the consumer?](#135-how-do-you-handle-message-expiry-in-the-consumer)
- [136: When does ReceiveMessage return fewer messages than you asked for?](#136-when-does-receivemessage-return-fewer-messages-than-you-asked-for)
- [137: How do you trace a request across SNS, SQS and Lambda?](#137-how-do-you-trace-a-request-across-sns-sqs-and-lambda)
- [138: How do you change the URL of an HTTP subscription without losing messages?](#138-how-do-you-change-the-url-of-an-http-subscription-without-losing-messages)
- [139: What is the risk when a write to SQS fails with no response?](#139-what-is-the-risk-when-a-write-to-sqs-fails-with-no-response)
- [140: What happens if a consumer is offline longer than the retention period?](#140-what-happens-if-a-consumer-is-offline-longer-than-the-retention-period)
- [141: How do you archive every message from a topic?](#141-how-do-you-archive-every-message-from-a-topic)
- [142: What does setting reserved concurrency to zero do to an SQS consumer?](#142-what-does-setting-reserved-concurrency-to-zero-do-to-an-sqs-consumer)
- [143: How do you move from a standard queue to a FIFO queue with no downtime?](#143-how-do-you-move-from-a-standard-queue-to-a-fifo-queue-with-no-downtime)
- [144: How do you rate-limit a downstream API that accepts one request per second?](#144-how-do-you-rate-limit-a-downstream-api-that-accepts-one-request-per-second)
- [145: Design an order flow where billing, inventory and email each react to one order event.](#145-design-an-order-flow-where-billing-inventory-and-email-each-react-to-one-order-event)
- [146: The consumers fall behind during a sale. What do you do?](#146-the-consumers-fall-behind-during-a-sale-what-do-you-do)
- [147: A message makes the Lambda consumer crash every time. What happens?](#147-a-message-makes-the-lambda-consumer-crash-every-time-what-happens)
- [148: How do you feed a legacy system that accepts only a few requests per second?](#148-how-do-you-feed-a-legacy-system-that-accepts-only-a-few-requests-per-second)
- [149: How do you choose between SQS standard and FIFO for analytics events?](#149-how-do-you-choose-between-sqs-standard-and-fifo-for-analytics-events)
- [150: When would you use an EventBridge Pipe between SQS and another service?](#150-when-would-you-use-an-eventbridge-pipe-between-sqs-and-another-service)

---

# Easy Questions (1-50)

## 1: What is Amazon SQS?

SQS is a managed message queue service from AWS. A producer sends a message to a queue, and a consumer reads it later and deletes it when the work is done. The two sides do not have to run at the same time, and AWS runs the queue for you, so there are no brokers or servers to manage.

## 2: What is Amazon SNS?

SNS is a managed publish and subscribe service. You publish a message to a topic, and SNS sends a copy to every subscriber of that topic. Subscribers can be SQS queues, Lambda functions, HTTP endpoints, email addresses, mobile push endpoints and SMS numbers, among others.

## 3: What is the difference between a queue and a topic?

A queue holds messages until one consumer reads and deletes them. A topic sends each message to all of its subscribers. Use a queue when one worker should handle each job, and a topic when several systems need to react to the same event.

## 4: What is the difference between SQS standard and FIFO queues?

Standard queues have nearly unlimited throughput and at-least-once delivery, but messages can arrive out of order and sometimes more than once. FIFO queues keep messages in the order they were sent, remove duplicates within a deduplication window, and have lower throughput limits. The name of a FIFO queue must end in `.fifo`.

## 5: What does at-least-once delivery mean?

It means SQS can deliver the same message more than one time, so your consumer must handle duplicates. The usual way is to make the work idempotent, which means running it twice gives the same result as running it once. For example, you can record the order ID in a database and skip orders you have already handled.

## 6: What is the size limit of an SQS message?

A message can be up to 1 MiB, which is 1,048,576 bytes, including its body and message attributes. The body must be text, so encode binary data, for example in base64, or store the file in S3 and send only a pointer. Older queues created before August 2025 may still have a 256 KiB limit, so check the queue's maximum message size setting.

## 7: What is the visibility timeout?

When a consumer receives a message, SQS hides it from other consumers for the length of the visibility timeout. If the consumer deletes the message before the timeout ends, the message is gone for good. If it does not, the message becomes visible again and another consumer can receive it. The default is 30 seconds.

## 8: How do you delete a message after processing it?

Each received message comes with a receipt handle. Pass that handle to DeleteMessage. If you do not delete the message, it comes back after the visibility timeout and gets processed again.

```js
import {
  SQSClient,
  ReceiveMessageCommand,
  DeleteMessageCommand,
} from "@aws-sdk/client-sqs";

const sqs = new SQSClient({ region: "eu-west-1" });

const { Messages = [] } = await sqs.send(
  new ReceiveMessageCommand({
    QueueUrl: queueUrl,
    MaxNumberOfMessages: 1,
    WaitTimeSeconds: 20,
  }),
);

for (const message of Messages) {
  await handleJob(JSON.parse(message.Body));
  await sqs.send(
    new DeleteMessageCommand({
      QueueUrl: queueUrl,
      ReceiptHandle: message.ReceiptHandle,
    }),
  );
}
```

## 9: What is long polling, and how is it different from short polling?

Short polling returns right away, even when the queue is empty, so you pay for many empty responses. Long polling waits up to the wait time you set, which can be up to 20 seconds, for a message to arrive before it returns. Long polling costs less and is the better default for most consumers.

## 10: How do you turn on long polling?

Set ReceiveMessageWaitTimeSeconds on the queue, so every receive call waits, or pass WaitTimeSeconds on a single ReceiveMessage call. A value above zero turns long polling on. Setting it on the queue is the usual choice because every consumer then gets the same behavior.

## 11: How many messages can one receive call return?

ReceiveMessage returns up to 10 messages per call, set with MaxNumberOfMessages. Pulling several messages at once cuts the number of requests and the cost.

## 12: How many messages can you send in one batch?

SendMessageBatch accepts up to 10 entries per call. The total size of the batch must stay within the message size limit. Each entry gets its own result, so some entries can succeed while others fail, and you have to check the failed list.

## 13: What is message retention?

Retention is how long SQS keeps a message that nobody has deleted. The default is 4 days and the maximum is 14 days. After that period, SQS removes the message on its own. You set retention per queue.

## 14: What is a delay queue?

A delay queue hides new messages for a set time before any consumer can see them. You set DelaySeconds on the queue as a default, with a maximum of 15 minutes. On standard queues you can also set a delay on each message. FIFO queues support the queue-level delay but not a per-message delay.

## 15: What is a dead-letter queue?

A dead-letter queue, or DLQ, is a separate queue where SQS moves messages that failed too many times. You attach it to a source queue with a redrive policy. Its main job is to keep poison messages, which always fail, out of the main queue so they do not block or waste work.

## 16: What is maxReceiveCount?

It is the number of times a message can be received before SQS moves it to the dead-letter queue. It is set in the redrive policy of the source queue. Once a message has been received more than maxReceiveCount times without being deleted, SQS moves it to the DLQ.

## 17: What is SNS fan-out?

Fan-out means one published message goes to many subscribers. A common setup is one SNS topic with several SQS queues subscribed to it. Each queue gets its own copy, and each service processes it at its own pace. You can add a new consumer later without changing the publisher.

## 18: How do you subscribe an SQS queue to an SNS topic?

Call Subscribe with the protocol set to sqs and the queue ARN as the endpoint. The queue's access policy must also allow sns.amazonaws.com to send messages to it. Add an aws:SourceArn condition with the topic ARN so that only your topic can write to the queue.

```js
import { SNSClient, SubscribeCommand } from "@aws-sdk/client-sns";

const sns = new SNSClient({ region: "eu-west-1" });

await sns.send(
  new SubscribeCommand({
    TopicArn: "arn:aws:sns:eu-west-1:123456789012:orders",
    Protocol: "sqs",
    Endpoint: "arn:aws:sqs:eu-west-1:123456789012:billing-queue",
  }),
);
```

## 19: What is raw message delivery?

By default, SNS wraps the message in a JSON envelope with fields such as Type, MessageId, TopicArn, Message and MessageAttributes. If you turn on raw message delivery for an SQS subscription, SNS sends only the message and its attributes. This saves parsing work when the consumer expects the plain payload.

## 20: What are message attributes?

Message attributes are key-value metadata sent with a message, kept apart from the body. Each attribute has a name, a data type such as String, Number or Binary, and a value. Consumers and SNS filter policies can read attributes without parsing the body.

## 21: Can a Lambda function read messages from an SQS queue?

Yes. You create an event source mapping between the queue and the function. Lambda polls the queue, reads a batch of messages, and calls your function with them. Lambda deletes the messages that succeed, so your code does not need to call ReceiveMessage or DeleteMessage.

## 22: What is the size limit of an SNS message?

An SNS message can be up to 256 KiB. For larger payloads, store the data in S3 and publish a pointer to it, or use an extended client library where one exists for your language. The consumer then reads the full payload from S3.

## 23: What is the SQS Extended Client Library?

It is a library that sends a large message body to S3 and puts a small pointer in the SQS message. The consumer uses the same library to fetch the body from S3. The official library is for Java and Python. In Node.js, teams usually write the same pattern by hand with the S3 SDK.

## 24: How is SQS billed?

You pay per request. Sending, receiving, deleting and changing visibility each count as a request. A request is billed in chunks of 64 KB, so a large message costs more than a small one. Batching and long polling reduce the number of billed requests. Check the AWS pricing page for current prices in your region.

## 25: What is the difference between deleting a message and purging a queue?

DeleteMessage removes one message after it has been processed. PurgeQueue removes every message in the queue at once. You can purge a queue only once every 60 seconds, and purging can drop messages that other consumers still need, so use it with care.

## 26: How does SQS encrypt stored messages?

New queues use server-side encryption with SQS-managed keys (SSE-SQS) by default. You can also use an AWS KMS key (SSE-KMS) when you need control over the key policy or an audit trail of key use. Encryption at rest protects stored messages, and HTTPS protects them in transit.

## 27: What is an SQS queue policy?

A resource-based policy attached to a queue that says who can send, receive or manage its messages. You can allow another AWS account, an AWS service such as SNS or EventBridge, or a specific IAM role. It works together with the IAM policies of the caller.

## 28: What is MessageGroupId on a FIFO queue?

MessageGroupId is a tag that groups related messages. Messages in the same group are delivered in order. SQS does not hand out a new message from a group while an earlier message from that group is still in flight. Different groups can be processed in parallel, which is how FIFO queues keep order and still scale.

## 29: What is MessageDeduplicationId?

It is an ID that SQS uses to detect duplicate sends on a FIFO queue. If you send a message with an ID that was already sent within the last five minutes, SQS accepts the send but does not deliver the copy. You can pass the ID yourself or let SQS create it from the message body.

## 30: What is content-based deduplication?

It is a FIFO queue setting. When it is on, SQS uses a SHA-256 hash of the message body as the deduplication ID, so you do not need to send one. Two messages with the same body sent within five minutes count as duplicates. If you want both to go through, add a unique field such as an order ID to the body.

## 31: How do you create a FIFO queue with the Node.js SDK?

Call CreateQueueCommand with a queue name that ends in `.fifo`. Set the FifoQueue attribute to "true". You can also set ContentBasedDeduplication to "true" if you want SQS to create deduplication IDs.

```js
import { SQSClient, CreateQueueCommand } from "@aws-sdk/client-sqs";

const sqs = new SQSClient({ region: "eu-west-1" });

const { QueueUrl } = await sqs.send(
  new CreateQueueCommand({
    QueueName: "orders.fifo",
    Attributes: { FifoQueue: "true", ContentBasedDeduplication: "true" },
  }),
);
```

## 32: How do you send a message with the Node.js SDK?

Call SendMessageCommand with the queue URL and a message body. Add MessageAttributes when consumers need metadata. On a FIFO queue, you must also pass MessageGroupId.

```js
import { SendMessageCommand } from "@aws-sdk/client-sqs";

await sqs.send(
  new SendMessageCommand({
    QueueUrl: queueUrl,
    MessageBody: JSON.stringify({ orderId: 42, total: 19.9 }),
    MessageGroupId: "customer-7", // required on FIFO queues only
  }),
);
```

## 33: Can an SNS standard topic send messages to a FIFO queue?

No. A standard topic cannot deliver to an SQS FIFO queue. If you need FIFO delivery through SNS, create an SNS FIFO topic and subscribe SQS FIFO queues to it.

## 34: What is an SNS FIFO topic?

It is a topic that keeps message order within each message group and removes duplicates within a deduplication window. Its name must end in `.fifo`. Its subscribers must be SQS FIFO queues. Publishers pass a message group ID and, unless content-based deduplication is on, a deduplication ID.

## 35: What is the difference between SNS standard and FIFO topics?

Standard topics do not guarantee order, support many subscriber types and deliver at least once. FIFO topics keep order per message group, remove duplicates within a window and deliver only to SQS FIFO queues. Use a FIFO topic when the order of events matters for every subscriber.

## 36: What happens to messages if a consumer crashes?

They stay in the queue. When the visibility timeout ends, SQS makes them visible again and another consumer can receive them. A crash does not lose a message as long as the consumer did not delete it.

## 37: What is the default visibility timeout, and what is the maximum?

The default is 30 seconds. You can set the queue-level value anywhere from 0 seconds to 12 hours. You can also set a different timeout for one message with ChangeMessageVisibility. Use the per-message call when one job takes longer than the default.

## 38: How do you extend the visibility timeout during a long job?

Call ChangeMessageVisibilityCommand with the receipt handle and a new VisibilityTimeout before the current timeout runs out. Repeat the call while the work continues. This stops other consumers from getting the same message while you are still working on it.

```js
import { ChangeMessageVisibilityCommand } from "@aws-sdk/client-sqs";

await sqs.send(
  new ChangeMessageVisibilityCommand({
    QueueUrl: queueUrl,
    ReceiptHandle: message.ReceiptHandle,
    VisibilityTimeout: 300, // seconds from now
  }),
);
```

## 39: What is the difference between SQS and SNS?

SQS is a queue. Messages wait there until one consumer processes and deletes them. SNS is a topic that pushes each message to all subscribers as soon as it is published, and it does not hold messages for consumers to pull. The two are often used together, with SNS publishing and an SQS queue buffering the copy for each subscriber.

## 40: What is an SNS subscription filter policy?

A filter policy is a JSON document on a subscription that decides which messages reach it. SNS checks each message against the policy and skips the subscriber if the message does not match. Filtering happens inside SNS, so the subscriber gets fewer messages and you pay for fewer deliveries.

## 41: What happens if a subscription has no filter policy?

It receives every message published to the topic. Filter policies are optional, and a subscription without one gets all messages.

## 42: Which protocols does SNS support?

Common ones are SQS, Lambda, HTTP and HTTPS, email, SMS, mobile push through platform endpoints, and Kinesis Data Firehose. The list changes over time, so check the SNS documentation for the full set.

## 43: What is a topic ARN?

A topic ARN is the Amazon Resource Name that identifies a topic. It follows the format arn:aws:sns:region:account-id:topic-name. You pass it to Publish and Subscribe calls.

## 44: How do you publish a message to SNS with the Node.js SDK?

Call PublishCommand with the topic ARN and the message. Add MessageAttributes when subscribers use filter policies.

```js
import { SNSClient, PublishCommand } from "@aws-sdk/client-sns";

const sns = new SNSClient({ region: "eu-west-1" });

await sns.send(
  new PublishCommand({
    TopicArn: "arn:aws:sns:eu-west-1:123456789012:orders",
    Message: JSON.stringify({ orderId: 42 }),
    MessageAttributes: {
      eventType: { DataType: "String", StringValue: "order.created" },
    },
  }),
);
```

## 45: What is the HTTP subscription confirmation?

When you subscribe an HTTP or HTTPS endpoint, SNS sends a SubscriptionConfirmation message to it. The endpoint must visit the SubscribeURL in that message, or call ConfirmSubscription, before SNS delivers anything. Until then the subscription stays pending.

## 46: Can SNS send failed deliveries to a dead-letter queue?

Yes. You can attach a redrive policy to an SNS subscription that points to an SQS dead-letter queue. If SNS cannot deliver a message to that subscriber after its retries, it sends the message to the queue. This stops failed deliveries from disappearing.

## 47: What is the MessageId in SQS?

SQS gives each accepted message a MessageId. It stays the same across redeliveries of that message, so it works well as a trace ID in logs. Two sends of the same business event produce two different message IDs on a standard queue, which is why you need a separate idempotency key.

## 48: What are system attributes such as ApproximateReceiveCount?

System attributes are values SQS adds when it delivers a message, such as ApproximateReceiveCount, SentTimestamp and ApproximateFirstReceiveTimestamp. Ask for them in ReceiveMessage with the MessageSystemAttributeNames parameter. ApproximateReceiveCount shows how many times the message was received, which helps you spot poison messages.

## 49: How do you check how many messages are waiting in a queue?

Call GetQueueAttributes with ApproximateNumberOfMessages in the attribute names. The count is approximate because SQS is distributed. ApproximateNumberOfMessagesNotVisible shows the messages that are in flight, and ApproximateNumberOfMessagesDelayed shows the messages that are still delayed.

## 50: What is a common beginner mistake with SQS?

Deleting the message before the work is done, or never deleting it at all. Deleting too early loses the work if the job fails. Never deleting means the message comes back again and again until it reaches the dead-letter queue. Delete a message only after the work is finished and saved.

# Moderate Questions (51-100)

## 51: How do SNS filter policies match messages, and which operators exist?

A filter policy compares the attributes of each message with the rules you set. A rule can be an exact string or number, a list of allowed values, a prefix, an "anything-but" rule, a numeric range or an "exists" check. If every rule in the policy matches, the message is delivered. Otherwise SNS skips that subscriber.

```js
import {
  SNSClient,
  SetSubscriptionAttributesCommand,
} from "@aws-sdk/client-sns";

const sns = new SNSClient({ region: "eu-west-1" });

await sns.send(
  new SetSubscriptionAttributesCommand({
    SubscriptionArn: subscriptionArn,
    AttributeName: "FilterPolicy",
    AttributeValue: JSON.stringify({
      eventType: ["order.created", "order.updated"],
      amount: [{ numeric: [">=", 100] }],
    }),
  }),
);
```

## 52: What is FilterPolicyScope?

FilterPolicyScope decides where SNS looks for filter values. The default is MessageAttributes. If you set it to MessageBody, SNS matches the rules against fields in the JSON message body instead. Body-based filtering is useful when the publisher does not want to duplicate every field as an attribute, but the body must be valid JSON.

## 53: Why does a subscription receive no messages after you add a filter policy?

The most common causes are a typo in the attribute name, because matching is case-sensitive, and a data type mismatch, such as publishing a Number attribute while the policy expects a String. Another cause is setting body rules while FilterPolicyScope is still MessageAttributes. Check the actual attributes on a published message before you debug the policy.

## 54: How do you handle partial batch failures when Lambda reads from SQS?

Turn on ReportBatchItemFailures in the event source mapping. Then your handler returns the IDs of the messages that failed, and Lambda returns only those to the queue. The messages that succeeded are deleted. Without this setting, one failure makes the whole batch come back.

```js
export const handler = async (event) => {
  const batchItemFailures = [];

  for (const record of event.Records) {
    try {
      await processOrder(JSON.parse(record.body));
    } catch (err) {
      console.error("failed", record.messageId, err);
      batchItemFailures.push({ itemIdentifier: record.messageId });
    }
  }

  return { batchItemFailures };
};
```

## 55: How should the SQS visibility timeout relate to the Lambda function timeout?

AWS recommends setting the queue visibility timeout to at least six times the function timeout. Lambda may retry a batch, and the extra time gives it room to finish before SQS makes the messages visible again. If the timeout is too short, a message can be picked up by a second invocation while the first one is still working, which causes duplicates.

## 56: How do you limit how many Lambda invocations read from one queue at the same time?

Set MaximumConcurrency in the ScalingConfig of the SQS event source mapping. It caps the number of concurrent invocations that Lambda starts for that queue. This protects a downstream database from too many parallel writes. You can also set reserved concurrency on the function, which limits it across all of its sources.

## 57: What do BatchSize and MaximumBatchingWindowInSeconds do on an SQS event source mapping?

BatchSize is the maximum number of messages in one invocation. For standard queues it can go up to 10,000, while FIFO queues have a lower limit. MaximumBatchingWindowInSeconds tells Lambda how long to wait to fill a batch before it invokes the function, up to 300 seconds. Larger values lower the number of invocations but add delay.

## 58: How do you make a consumer idempotent with DynamoDB?

Use a conditional write. Store a record keyed by the message's business ID, and write it only if it does not exist yet. If the write fails with ConditionalCheckFailedException, the work was already done, so you skip it.

```js
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, PutCommand } from "@aws-sdk/lib-dynamodb";

const doc = DynamoDBDocumentClient.from(
  new DynamoDBClient({ region: "eu-west-1" }),
);

async function markProcessed(idempotencyKey) {
  try {
    await doc.send(
      new PutCommand({
        TableName: "processed-messages",
        Item: { pk: idempotencyKey, processedAt: Date.now() },
        ConditionExpression: "attribute_not_exists(pk)",
      }),
    );
    return true;
  } catch (err) {
    if (err.name === "ConditionalCheckFailedException") return false;
    throw err;
  }
}
```

## 59: How do you handle a poison message?

A poison message always fails, no matter how many times it is retried. The redrive policy on the source queue moves it to a dead-letter queue after maxReceiveCount receives. From there, you read the message, find the cause, fix the consumer or the data, and then send the message back for another try. Keep an alarm on the DLQ so the failures do not sit unseen.

## 60: How do you move messages from a dead-letter queue back to the source queue?

You can use the console's redrive option or the StartMessageMoveTask API. The task moves messages to the original source queue by default, or to another queue if you give a destination. You can list running tasks with ListMessageMoveTasks and stop one with CancelMessageMoveTask.

## 61: What is a redrive allow policy?

It is a setting on a dead-letter queue that controls which source queues may send messages to it. The value allowAll lets any queue use it, denyAll blocks all of them, and byQueue lists the specific source queue ARNs that are allowed. Use byQueue when several queues share one DLQ and you want to limit the sources.

## 62: How long should a dead-letter queue keep messages?

Set the DLQ retention to 14 days, the maximum. Failed messages often need time for someone to look at them, and a message that expires in the DLQ is lost. The retention of the source queue does not control how long the DLQ keeps its messages.

## 63: What are SQS fair queues?

Fair queues are a feature of standard queues that reduces the impact of a noisy tenant in a multi-tenant system. You send each message with a MessageGroupId that identifies the tenant. When one tenant fills the queue, SQS shifts delivery toward the other tenants. Messages from the noisy tenant are not dropped, and the ordering is not changed. You can watch the InQuietGroups metrics in CloudWatch.

## 64: What happens to other messages in a FIFO group when one message keeps failing?

The messages behind it in the same group wait. SQS does not deliver the next message in a group until the earlier one is done. If the failing message reaches maxReceiveCount, the redrive policy moves it to the DLQ, and the rest of the group can continue. Without a redrive policy, one bad message can block a group for a long time.

## 65: What are the throughput limits of a FIFO queue?

A standard FIFO queue has a low limit per API action, so batching is needed for good throughput. High throughput mode raises the limit a lot. The exact numbers depend on the region and change over time, so check the SQS quotas page before you plan capacity. Limits are counted per API action, such as SendMessage or ReceiveMessage.

## 66: How do you turn on high throughput mode for a FIFO queue?

Set the queue attribute DeduplicationScope to messageGroup and FifoThroughputLimit to perMessageGroupId. SQS then tracks deduplication and throughput per message group instead of per queue. You get the most benefit when you have many message groups, because each group is handled in parallel.

## 67: How does Lambda handle a FIFO queue?

Lambda reads a FIFO queue in order within each message group. If a message in a batch fails, the rest of that group in the batch must wait, so the function should stop working through that group and report the failure with ReportBatchItemFailures. Keep the batch size small on FIFO queues to limit how much work is retried at once.

## 68: How do you let SNS and SQS use a KMS key for encryption?

The KMS key policy must allow the SNS and SQS service principals to use the key, with actions such as kms:GenerateDataKey and kms:Decrypt. Without this, publishing or receiving fails with an access error, even when the IAM policies look correct. Add the policy first, then turn on encryption on the topic or queue.

## 69: When would you put an SQS queue between an API and its workers?

Put a queue between them when work takes longer than a request should take, or when traffic arrives in bursts. The API accepts the request, sends a message, and returns quickly. Workers read the queue at their own rate, and the backlog absorbs spikes. This also lets you retry failed work without asking the client to send it again.

## 70: How do you let another AWS account send messages to your queue?

Add a statement to the queue's resource policy that names the other account or role as a principal and lists the sendMessage action. The other account also needs an IAM policy that allows the same action on the queue ARN, because both sides must allow the access.

## 71: How do you let an EventBridge rule send events to an SQS queue?

Add a statement to the queue policy with events.amazonaws.com as the service principal, the sqs:SendMessage action, and an aws:SourceArn condition that points to the rule's ARN. Then add the queue as the rule's target. The condition makes sure that only that rule can write to the queue.

## 72: How do you set retries and timeouts in the AWS SDK v3 for Node.js?

Pass maxAttempts and retryMode to the client. The standard mode retries common errors with exponential backoff. The adaptive mode also slows down when it sees throttling, so it is a good choice for busy clients.

```js
import { SQSClient } from "@aws-sdk/client-sqs";

const sqs = new SQSClient({
  region: "eu-west-1",
  maxAttempts: 5,
  retryMode: "adaptive",
});
```

## 73: Which CloudWatch metrics should you watch for an SQS queue?

ApproximateAgeOfOldestMessage shows how long the oldest message has been waiting, which is the best signal that consumers are falling behind. ApproximateNumberOfMessagesVisible shows the backlog, NumberOfMessagesSent and NumberOfMessagesReceived show the flow, and NumberOfEmptyReceives shows how often consumers poll and find nothing. Alarm on the age metric for most queues.

## 74: Which metrics and logs show SNS delivery problems?

The NumberOfNotificationsDelivered and NumberOfNotificationsFailed metrics show the totals per topic or subscription. For detail, set up delivery status logging. You give SNS an IAM role for success and failure feedback, and SNS writes a log entry for each delivery attempt to CloudWatch Logs, with the status code or error.

## 75: How do you control retries when SNS delivers to an HTTP endpoint?

Set a delivery policy on the HTTP subscription. It contains the number of retries, the backoff function, and the minimum and maximum delays between attempts. SNS follows that policy before it gives up, and a subscription redrive policy can then send the message to a dead-letter queue.

## 76: How do you publish to an SNS FIFO topic with the Node.js SDK?

Pass the topic ARN, a message group ID and a deduplication ID. The deduplication ID can be left out if the topic uses content-based deduplication. The message group ID is required on every publish.

```js
import { PublishCommand } from "@aws-sdk/client-sns";

await sns.send(
  new PublishCommand({
    TopicArn: "arn:aws:sns:eu-west-1:123456789012:orders.fifo",
    Message: JSON.stringify({ orderId: 42, status: "paid" }),
    MessageGroupId: "customer-7",
    MessageDeduplicationId: "order-42-paid",
  }),
);
```

## 77: When would you choose EventBridge over SNS for fan-out?

Choose EventBridge when you want to route events by their content, with rules that match fields in the event body. It also offers schema discovery, archive and replay, and targets in many AWS services. Choose SNS when you need very simple fan-out, high throughput, or delivery to SMS, mobile push or email. Both can be used in the same design.

## 78: When would you choose SQS over Kinesis?

Choose SQS when you want a work queue where each message is processed once by a worker and then deleted. You do not need to replay old messages, and you do not need to read in the order of a shard. Choose Kinesis when many consumers must read the same stream, when you need replay within the retention period, or when you need ordering per shard key.

## 79: How do you build request and reply with SQS?

The sender creates a reply queue, puts its URL and a correlation ID in the message attributes, and sends the request to the work queue. The worker reads the request, sends the answer to the reply queue with the same correlation ID, and the sender reads the reply queue and matches the ID. Use a temporary queue for each request only if you need strict isolation, because it adds cost.

## 80: How do you shut down a Node.js SQS worker without losing messages?

Stop asking for new messages when the process gets SIGTERM, but let the current message finish and be deleted. Only after that should the process exit. Otherwise a message that was half done goes back to the queue after the visibility timeout, which is safe but slow.

```js
let running = true;
process.on("SIGTERM", () => {
  running = false;
});

while (running) {
  const { Messages = [] } = await sqs.send(
    new ReceiveMessageCommand({
      QueueUrl: queueUrl,
      MaxNumberOfMessages: 10,
      WaitTimeSeconds: 20,
    }),
  );

  for (const message of Messages) {
    await handle(message);
    await sqs.send(
      new DeleteMessageCommand({
        QueueUrl: queueUrl,
        ReceiptHandle: message.ReceiptHandle,
      }),
    );
  }
}
```

## 81: How do you delete many messages in one call?

Use DeleteMessageBatch. Each entry needs an Id that is unique within the call and its own ReceiptHandle. The call accepts up to 10 entries. Check the Failed array in the response, because some entries can fail while others succeed.

## 82: What does it mean when the backlog keeps growing?

Consumers are slower than producers, or they have stopped. Check ApproximateAgeOfOldestMessage and the consumer error rate. The fixes are to add consumers, batch the work, make each job faster, or stop producers that are not needed. Keep an eye on the retention period, since messages that are older than it are deleted.

## 83: How do you test SQS and SNS code without calling AWS?

You can mock the SDK clients in unit tests with a package such as aws-sdk-client-mock, which stubs send calls for each command class. For end-to-end tests, run LocalStack, which offers local versions of SQS and SNS, and point the SDK at its endpoint.

## 84: How do you handle message schema changes?

Put a version number in the message, either in the body or in an attribute. Consumers should accept the versions they know and ignore new optional fields, which is the tolerant reader pattern. Make producers send the old and new fields during a transition, and remove the old fields only after all consumers have been updated.

## 85: How do you retry with increasing delays on SQS?

Read ApproximateReceiveCount from the message and compute a delay from it, such as 30 seconds times 2 to the power of the count. Then call ChangeMessageVisibility with that value. The message stays hidden for longer after each failure. When the count reaches the limit, the redrive policy moves the message to the DLQ.

## 86: What can go wrong if the consumer processes a message but fails to delete it?

The message comes back after the visibility timeout and is processed again. The work runs twice, so the consumer must be idempotent. This is a normal case in a distributed system, so design for it rather than trying to prevent it.

## 87: What does an SNS topic access policy control?

It is a resource-based policy on the topic that says who can publish to it and who can subscribe. You set it with SetTopicAttributes and the Policy attribute. Use it to allow other accounts or AWS services, such as S3 or CloudWatch alarms, to publish to the topic, and to restrict subscriptions.

## 88: Can API Gateway send messages to SQS without a Lambda function?

Yes. API Gateway can use an AWS service integration with SQS. You create a method whose integration action is SendMessage, use a mapping template to turn the request into the message body, and give API Gateway an IAM role that allows sqs:SendMessage. The client gets a fast response with no code in between.

## 89: How do you scale ECS workers based on an SQS queue?

Use a target tracking scaling policy with a custom metric that divides the visible backlog by the number of running tasks. This is called backlog per task. Target a value that matches how long you are willing to wait, and you get a fleet that grows with the queue and shrinks when it is empty.

## 90: How do you size a consumer fleet for a queue?

Estimate the arrival rate, multiply by the time each job takes, and add some headroom for spikes. The result is the number of workers you need at steady state. Check the real numbers with the age metric and the processing time from logs, then adjust.

## 91: How can you measure end-to-end latency for a message?

Read SentTimestamp with the MessageSystemAttributeNames parameter. Subtract it from the current time when processing starts or finishes. Record the number in your metrics. SentTimestamp is set by SQS, so it uses one clock, which avoids clock skew between the producer and consumer.

## 92: How do you handle payloads larger than 1 MiB on SQS in Node.js?

Put the large body in S3 with PutObjectCommand, then send a small message with the bucket and key. The consumer reads the pointer, downloads the object with GetObjectCommand, and processes it. Delete the S3 object once the work is done, or use a lifecycle rule to clean up.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { SendMessageCommand } from "@aws-sdk/client-sqs";

async function sendLargePayload(bucket, key, body) {
  await s3.send(new PutObjectCommand({ Bucket: bucket, Key: key, Body: body }));
  await sqs.send(
    new SendMessageCommand({
      QueueUrl: queueUrl,
      MessageBody: JSON.stringify({ bucket, key }),
    }),
  );
}
```

## 93: How do you send different message bodies to different protocols?

Publish with MessageStructure set to json. Then the Message field is a JSON object with a default key and optional protocol keys, such as sqs, lambda or email. SNS uses the matching value for each subscriber type and falls back to default for the rest.

```js
await sns.send(
  new PublishCommand({
    TopicArn: topicArn,
    MessageStructure: "json",
    Message: JSON.stringify({
      default: "Order 42 was paid",
      sqs: JSON.stringify({ orderId: 42, status: "paid" }),
    }),
  }),
);
```

## 94: How do you subscribe a Lambda function to an SNS topic?

Create the subscription with the Lambda function ARN as the endpoint. Then add a resource-based permission to the function that allows the sns.amazonaws.com service principal to invoke it, with an aws:SourceArn condition for your topic. Without that permission, SNS cannot call the function.

## 95: What do you do when messages on a standard queue arrive out of order?

Include a version number or a timestamp from the source in each message. The consumer keeps the highest version it has applied for each entity and skips anything older. This gives the right final state even when messages arrive late. If you need strict order, use a FIFO queue instead.

## 96: What happens to in-flight messages when you change the queue's visibility timeout?

The new value applies to messages received after the change. A message that is already in flight keeps the timeout it was given when it was received, unless you change it for that message with ChangeMessageVisibility. Plan for this when you change the setting during a deployment.

## 97: How do you manage queues and topics in infrastructure as code?

Define them in AWS CDK, CloudFormation or Terraform, so the queue attributes, redrive policy, subscriptions and policies are kept in version control. Changing a queue name forces a new queue, which loses messages in the old one, so drain the queue before you rename it.

## 98: How do you name queues and topics across several environments?

Include the environment and the service in the name, such as orders-prod-billing-queue, and keep the names predictable so that alarms, IAM policies and dashboards can use them. For FIFO resources, the name must end in .fifo, so plan the suffix from the start.

## 99: How do you know when a dead-letter queue has messages?

Create a CloudWatch alarm on ApproximateNumberOfMessagesVisible for the DLQ, with a threshold of zero or more. Send a notification to your on-call channel. A DLQ that is never watched turns into a place where failures disappear.

## 100: How would you design notifications for email, SMS and mobile push?

Publish each event once to an SNS topic. Subscribe a queue for each channel that needs its own retries and rate limits, such as an email worker, and use filter policies so each channel gets only the events it needs. Send SMS and mobile push directly from SNS subscriptions where possible, and keep preferences in the consumer. This keeps the publisher simple and lets each channel fail on its own.

# Advanced Questions (101-150)

## 101: How does a standard SQS queue work inside?

SQS stores each message on several servers across Availability Zones. When a consumer calls ReceiveMessage, SQS queries a subset of those servers and returns the messages it finds. That is why a receive can return fewer messages than exist, return an empty response, or return messages out of order. If a server fails after delivering a message, another copy can be delivered, which is the source of duplicates.

## 102: How does SQS keep order on a FIFO queue?

Messages in a FIFO queue are ordered within each message group. SQS keeps a group's messages in sequence and hands out the next one only after the earlier one is deleted or its visibility timeout ends. Groups do not wait for each other, so SQS can spread different groups across many internal partitions. The order guarantee is per group, not per queue.

## 103: What are the edge cases of the FIFO deduplication window?

The window lasts five minutes from the first send of a deduplication ID. A duplicate sent after the window passes is accepted and delivered again. A send that gets a network error is still safe to retry within the window, because SQS will drop the second copy. If you reuse an ID on purpose for a different message within five minutes, SQS treats it as a duplicate and drops the new message, which is a common data loss bug.

## 104: Does SQS FIFO guarantee exactly-once processing?

No. The FIFO queue removes duplicates at send time within the window, and it keeps order, but the consumer can still receive a message twice. For example, the consumer may process a message and crash before it deletes it. The visibility timeout then brings the message back. Exactly-once processing needs idempotent consumers, such as a conditional write keyed by the message's business ID.

## 105: What is the transactional outbox pattern, and how does it fit with SNS or SQS?

A service that changes its database and then publishes an event can fail between the two steps. The outbox pattern fixes that by writing the event to an outbox table in the same database transaction as the change. A separate relay reads the outbox and publishes each row to SNS or SQS, then marks it sent. Delivery is at least once, so consumers still have to be idempotent.

## 106: How do you run an outbox relay with an SNS FIFO topic safely?

Use the aggregate ID, such as the order ID, as the message group ID. Use the outbox row ID or a version number as the deduplication ID. The relay reads rows in insert order and publishes them in that order, and a retry sends the same deduplication ID, so the topic drops the copy. Stop the relay for an aggregate if an earlier row keeps failing, so later rows do not jump ahead.

## 107: How do sagas work with SQS and SNS?

A saga is a sequence of local steps, each with a compensating action that undoes it if a later step fails. In a choreography style, each service listens for events and publishes its own result, and the compensating events flow back the same way. In an orchestration style, a workflow service such as Step Functions tracks the state and calls each step. Choreography is simple for a few steps, but it becomes hard to follow as the number of steps grows.

## 108: Why is a long Lambda timeout risky for a batch read from SQS?

If the function times out, the whole batch is treated as failed unless you return partial batch failures in time. Every message in that batch then reappears and gets processed again, including the ones that had already succeeded. Keep the batch small enough to finish well within the timeout, and make the work per message idempotent.

## 109: How does backpressure work when a queue is the buffer between services?

The queue absorbs the gap between how fast producers send and how fast consumers work. Backpressure is the signal that tells producers to slow down, and with SQS the signal is the age of the oldest message and the depth of the backlog. Producers can read those values and throttle themselves, or the API in front of the queue can return a 429 when the age passes a limit. Consumers should only pull as much work as they can finish.

## 110: How should a consumer behave when a downstream service is down?

A consumer that keeps receiving messages during an outage burns through the maxReceiveCount of every message in flight. Those messages then reach the DLQ even though they were fine. Use a circuit breaker in the consumer: when the downstream service fails, stop polling for a while, then resume slowly. Messages stay in the main queue until the service is healthy.

## 111: Why can an outage fill a DLQ, and how do you recover?

Each receive increments ApproximateReceiveCount, so a long outage can push many healthy messages past maxReceiveCount. They end up in the DLQ. To recover, fix the downstream service, then redrive the messages from the DLQ with a move task. To prevent it, use a circuit breaker, or raise maxReceiveCount during known outage windows.

## 112: How do you keep ordering across several topics and queues?

You generally cannot. SQS and SNS guarantee order only inside one FIFO queue or topic, and per message group. Design around that by choosing the aggregate ID as the group key so that all events about one entity follow one path. Events that span aggregates should carry version numbers, so consumers can check the order themselves.

## 113: How do you deliver events to several AWS Regions?

SNS and SQS do not copy messages to other Regions by themselves. A common design is an EventBridge bus in each Region, with rules that forward events to the bus in another Region. Another option is to publish to a topic in each Region from the same producer. Either way, the consumers must be idempotent, because the same event can reach a Region twice during a failover.

## 114: How do you fail over a queue-based consumer to another Region?

Queue contents do not move between Regions, so messages left in the failed Region wait until it recovers or you drain them. Start the consumers in the second Region so they process new work, and keep a record of which messages were handled. For strict recovery, store events in a durable place such as S3 or a database in both Regions, then replay from there.

## 115: What is the confused deputy problem for SNS and SQS policies, and how do you prevent it?

It happens when an AWS service writes to your queue on behalf of another account's resource. A policy that allows the sns.amazonaws.com principal without conditions lets any topic in any account send to your queue. Add aws:SourceArn with the exact topic or rule ARN, and aws:SourceAccount with your account ID, so only your resources can use the grant.

## 116: How do you keep SQS and SNS traffic inside a VPC?

Create interface VPC endpoints for SQS and SNS. Then the traffic from your subnets goes through AWS PrivateLink and does not use the internet. You can add an endpoint policy to limit which queues the endpoint can reach, and a queue policy with the aws:SourceVpce condition to allow only requests from that endpoint.

## 117: How do you audit who sent or read messages?

CloudTrail records API calls, such as CreateQueue and SetQueueAttributes, which covers management of the resources. It does not store message bodies, so if you need a record of each message, log the message ID, the sender and the action in your own service. Keep bodies out of logs when they contain personal data.

## 118: How do you handle personal data in SQS and SNS messages?

Send only the fields the consumer needs, and keep sensitive values in a store with access control, passing an ID instead. Encrypt the queue with a customer managed KMS key, and set a shorter retention so the data does not stay around. Redact the body before logging, and use the message ID for tracing instead of the payload.

## 119: How do you choose between one topic and many topics?

A single topic with message attributes and filter policies is simple to publish to, and new consumers subscribe without any change to the producer. Separate topics work better when the events have different owners, access rules, or volumes, because each topic has its own policy and metrics. Avoid a topic per consumer, since that forces the producer to know who is listening.

## 120: How do you version events shared by many consumers?

Put a schema version in each event and keep old versions working for a set period. Use a schema registry, such as the EventBridge schema registry, or a shared repository of schemas with tests. Consumers should ignore unknown fields. Breaking changes get a new topic or a new event type, so existing consumers keep running while they migrate.

## 121: How do you handle a job that runs longer than the maximum visibility timeout?

The maximum visibility timeout is 12 hours, so a job that runs longer needs a different design. Split the job into steps and save progress after each step in a database. Each step sends a new message when it finishes, or you hand the job to Step Functions, which can run for much longer. A consumer should never try to keep one message hidden for days.

## 122: What is the trade-off of a very short visibility timeout?

A short timeout lets the message come back while the first consumer is still working, so a second consumer picks it up too. That causes duplicates and wasted work, and it can also increase ApproximateReceiveCount faster than expected. A very long timeout causes the opposite problem: a crashed consumer holds the message for hours. Pick a value that is a little longer than the normal processing time, and extend it when needed.

## 123: How do you measure the cost of an SQS design?

Count the requests per message. A producer sends one request, the consumer makes at least one receive and one delete, and empty receives add cost, so the total is often three or more requests per message. Batching, long polling, and filtering in SNS reduce it. Fan-out multiplies it, because each subscriber adds its own deliveries and receives. Large payloads add S3 storage and request cost when you use the pointer pattern.

## 124: How do you control the cost of a fan-out with thousands of subscribers?

Use filter policies so each subscriber only receives the events it needs, and turn on raw message delivery to skip the envelope. Group small subscribers behind a single consumer that does the routing. Review the subscriptions that never receive messages, since each one still has a cost to keep running. Measure the delivery count per event type to see where the spend comes from.

## 125: How do you rate-limit publishers when a topic gets too many requests?

Use a client-side token bucket in the producer so bursts are smoothed out. The SDK retries throttling errors with backoff, but it cannot slow down a producer that keeps sending, so set a cap on concurrency. If the events can wait, put a queue in front of the publisher and let a single worker call Publish at a steady rate. Watch the throttling metrics to tune the limits.

## 126: What happens when SQS throttles your requests, and how should you handle it?

When you go past a quota or a regional limit, SQS returns a throttling error. The SDK retries these with exponential backoff. Add jitter to the delays, so many clients do not retry at the same moment. If the throttling is constant, batch your calls, add partitions or spread work across more queues, or ask AWS to raise a quota.

## 127: How do several workers share a FIFO queue without breaking order?

Each worker calls ReceiveMessage, and SQS hands out messages so that one group is held by one worker at a time. Workers therefore process different groups in parallel while keeping each group in order. The number of useful workers is limited by the number of active groups, so a queue with one big group gets no benefit from extra workers.

## 128: What is message group locking, and why can a worker get no messages?

While a message from a group is in flight, SQS does not deliver the next message from that group to anyone else. If the worker that holds the group is slow or stuck, all the messages in that group wait, and other workers see nothing for that group. Keep the visibility timeout tight and make sure failing messages reach the DLQ, so the group does not stay locked.

## 129: How do you implement message priority with SQS?

SQS has no built-in priority. Use a separate queue for each priority level, and have the worker poll the high-priority queue first, then the lower ones. For a weighted mix, poll each queue in turn with a set ratio. Be careful that the lowest priority does not starve, since a busy high-priority queue can keep the workers occupied.

## 130: How do you send a message after more than 15 minutes?

The delay limit on SQS is 15 minutes, so use another service for longer waits. EventBridge Scheduler can invoke a target such as an SQS queue at a set time, or a one-time schedule can run up to the date you choose. A Step Functions workflow with a Wait state is another option for a single long wait.

## 131: How do you avoid processing the same event twice across an SNS standard topic and SQS?

A standard topic can deliver an event more than once, and so can the queue. Give each event a unique ID, and have every consumer record the IDs it has processed in a store with a TTL, such as DynamoDB with a time to live attribute. Check the ID before doing work and record it after. The TTL should be longer than the longest retry window.

## 132: How do you set up dead-letter queues for a fan-out?

Each subscriber queue gets its own DLQ, with its own redrive policy and alarm. A failure in one consumer then affects only that consumer's DLQ, and you can redrive it without touching the others. Give each DLQ a name that shows the consumer, so the on-call person knows which team to call.

## 133: How do you test duplicates, reordering and timeouts?

Write tests that send the same message twice, deliver messages in a shuffled order, and make a handler time out part way. Use a fake queue or LocalStack so the tests can control delays. Check that the final state is correct after each run. Property-based tests can generate random sequences of events, which finds edge cases that hand-written tests miss.

## 134: How do you process very large messages without loading them all into memory?

Use the pointer pattern and stream the object from S3 instead of reading it into a buffer. With Node.js, pipe the S3 response body into the processing code, such as a line parser or a transform stream. Keep the Lambda memory size in mind, because the total memory used by the stream and any buffers must fit within it.

## 135: How do you handle message expiry in the consumer?

Put a created-at time in the message body, and have the consumer reject work that is older than a set limit. Send the rejected messages to a separate queue or log them, so someone can decide what to do. Expiry is a business rule, so do not rely on the queue retention period for it.

## 136: When does ReceiveMessage return fewer messages than you asked for?

It can return fewer messages even when more are waiting, because standard queues sample a subset of servers. This is normal, so do not treat a short response as an empty queue. A consumer should keep polling in a loop rather than stop when it gets fewer messages than MaxNumberOfMessages.

## 137: How do you trace a request across SNS, SQS and Lambda?

Turn on AWS X-Ray tracing for the Lambda functions and the API. SQS and SNS can pass the trace header through an AWSTraceHeader message attribute, so the consumer can join the trace started by the producer. Check the docs for the trace header behavior of each service, and log the trace ID with each message so you can follow it in logs too.

## 138: How do you change the URL of an HTTP subscription without losing messages?

Create the new subscription and confirm it at the new URL. Then remove the old subscription. Between those two steps, a message can reach both endpoints, so the receiving service must be idempotent. Doing it in this order means no message is missed during the change.

## 139: What is the risk when a write to SQS fails with no response?

The send may have succeeded, but the producer does not know. On a standard queue, a retry can create a second copy. On a FIFO queue, a retry that uses the same deduplication ID is safe within the five-minute window. Use a deduplication ID that is stable for the event, such as the outbox row ID, so every retry carries the same ID.

## 140: What happens if a consumer is offline longer than the retention period?

SQS deletes messages after the retention period, which can be up to 14 days. Those messages are lost unless another copy exists. Protect against this with an SNS subscription that archives every event to S3 through Kinesis Data Firehose, or with a backup queue. Alarm on the age of the oldest message, so the team knows before the data expires.

## 141: How do you archive every message from a topic?

Subscribe a Kinesis Data Firehose delivery stream to the topic and point it at an S3 bucket. Firehose writes the events in batches as files, which you can query with Athena or load into a warehouse. This gives you a complete record without a consumer, and you can use a lifecycle rule to move old files to cheaper storage.

## 142: What does setting reserved concurrency to zero do to an SQS consumer?

It stops the Lambda function from running, so the queue keeps the messages and the backlog grows. Nothing is lost while the messages are inside the retention period. This is a useful kill switch during an incident, because it stops the damage at once and the messages wait for you.

## 143: How do you move from a standard queue to a FIFO queue with no downtime?

You cannot convert a queue in place. Create the new FIFO queue, add a feature flag so producers can write to both queues or switch over, and start a consumer for the FIFO queue. Let the old queue drain, then stop the old consumer and remove the flag. Keep the consumers idempotent during the switch, because the same event may be sent to both queues.

## 144: How do you rate-limit a downstream API that accepts one request per second?

Use a single consumer with a token bucket or a fixed delay between calls, and set the Lambda reserved concurrency to one if you use Lambda. Batch the work where the API allows it. Keep the queue as the buffer, so the rate limit slows the consumer and not the producer.

## 145: Design an order flow where billing, inventory and email each react to one order event.

Publish an order.created event to an SNS topic when the order is saved, using the transactional outbox pattern. Subscribe one SQS queue for billing, one for inventory and one for email, each with its own DLQ, alarm and idempotency store. Use filter policies only where a consumer needs a subset of events. Each consumer records the order ID before it acts, so a duplicate does not charge the customer twice.

## 146: The consumers fall behind during a sale. What do you do?

First check ApproximateAgeOfOldestMessage and the error rate, to tell a slow consumer from a broken one. Scale the consumers if the downstream service can take more load, or raise the batch size if the work is small. If the downstream service is the limit, slow the producers or accept the backlog, as long as the retention period is long enough for the wait. After the sale, check the DLQ and redrive what failed.

## 147: A message makes the Lambda consumer crash every time. What happens?

Each crash counts as a failed attempt, so ApproximateReceiveCount goes up. The batch returns to the queue, and the message keeps coming back until it reaches maxReceiveCount, then moves to the DLQ. Meanwhile, the other messages in the batch may also be retried. Find the input that breaks the function, fix the code or the memory setting, and then redrive the DLQ.

## 148: How do you feed a legacy system that accepts only a few requests per second?

Put a queue between the producers and the legacy system. Run one consumer with Lambda reserved concurrency of one, or a fixed-rate worker that sends a request, waits, and then sends the next one. Use batching only if the legacy API accepts batches. The queue keeps the backlog, and alarms on the age of the oldest message show when the legacy system cannot keep up.

## 149: How do you choose between SQS standard and FIFO for analytics events?

Ask whether the order of events matters for the calculation and whether duplicates would change the result. If a metric counts events and duplicates would inflate it, use FIFO with a stable deduplication ID, or make the counting idempotent. If the events are independent and the totals are not sensitive to order, use standard for its higher throughput and lower cost. Measure the expected throughput against the FIFO limits before you decide.

## 150: When would you use an EventBridge Pipe between SQS and another service?

Use a Pipe when you want to take messages from one queue, filter them, enrich them with data from a Lambda function or an API, and send them to a target such as Step Functions or another event bus, without writing a consumer. It manages the polling and the batch handling. Write your own consumer when the logic is complex or needs fine control over retries and idempotency.
