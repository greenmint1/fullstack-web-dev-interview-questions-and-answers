# Cloud Cost Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 interview questions and answers about cutting cloud spend: 50 easy, 50 moderate and 50 advanced. Most examples use AWS, and the code uses the AWS SDK for JavaScript v3 on Node.js. GCP and Azure equivalents are noted where they differ. Prices and service limits change often, so check the current pricing pages before you make a decision.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is cloud cost optimization?](#1-what-is-cloud-cost-optimization)
- [2: What is rightsizing?](#2-what-is-rightsizing)
- [3: What is On-Demand pricing, and when is it the wrong choice?](#3-what-is-on-demand-pricing-and-when-is-it-the-wrong-choice)
- [4: What does AWS Compute Optimizer do?](#4-what-does-aws-compute-optimizer-do)
- [5: What is a Savings Plan?](#5-what-is-a-savings-plan)
- [6: What is the difference between a Compute Savings Plan and an EC2 Instance Savings Plan?](#6-what-is-the-difference-between-a-compute-savings-plan-and-an-ec2-instance-savings-plan)
- [7: What is a Spot Instance, and how much can it save?](#7-what-is-a-spot-instance-and-how-much-can-it-save)
- [8: How much warning do you get before AWS stops a Spot Instance?](#8-how-much-warning-do-you-get-before-aws-stops-a-spot-instance)
- [9: How does an application check for a Spot interruption notice?](#9-how-does-an-application-check-for-a-spot-interruption-notice)
- [10: What are the S3 storage classes?](#10-what-are-the-s3-storage-classes)
- [11: What is S3 Intelligent-Tiering?](#11-what-is-s3-intelligent-tiering)
- [12: What is an S3 lifecycle rule?](#12-what-is-an-s3-lifecycle-rule)
- [13: What is data transfer cost?](#13-what-is-data-transfer-cost)
- [14: Why does a NAT Gateway cost so much?](#14-why-does-a-nat-gateway-cost-so-much)
- [15: What is a gateway VPC endpoint, and why does it save money?](#15-what-is-a-gateway-vpc-endpoint-and-why-does-it-save-money)
- [16: What are cost allocation tags?](#16-what-are-cost-allocation-tags)
- [17: Why do tags need to be activated before they show up in billing reports?](#17-why-do-tags-need-to-be-activated-before-they-show-up-in-billing-reports)
- [18: What is AWS Cost Explorer used for?](#18-what-is-aws-cost-explorer-used-for)
- [19: What is an AWS Budget, and why set one?](#19-what-is-an-aws-budget-and-why-set-one)
- [20: What is autoscaling, and how does it reduce cost?](#20-what-is-autoscaling-and-how-does-it-reduce-cost)
- [21: What is the cost difference between horizontal and vertical scaling?](#21-what-is-the-cost-difference-between-horizontal-and-vertical-scaling)
- [22: What is a target tracking scaling policy?](#22-what-is-a-target-tracking-scaling-policy)
- [23: What is scheduled scaling?](#23-what-is-scheduled-scaling)
- [24: Why do unattached EBS volumes cost money?](#24-why-do-unattached-ebs-volumes-cost-money)
- [25: What is the difference between gp2 and gp3 EBS volumes?](#25-what-is-the-difference-between-gp2-and-gp3-ebs-volumes)
- [26: What is an EBS snapshot, and why clean them up?](#26-what-is-an-ebs-snapshot-and-why-clean-them-up)
- [27: Do public IPv4 addresses cost money?](#27-do-public-ipv4-addresses-cost-money)
- [28: What is Graviton, and why can it lower cost?](#28-what-is-graviton-and-why-can-it-lower-cost)
- [29: What is AWS Lambda pricing based on?](#29-what-is-aws-lambda-pricing-based-on)
- [30: Why does Lambda memory size change the cost?](#30-why-does-lambda-memory-size-change-the-cost)
- [31: What is CloudWatch Logs retention, and why does it matter for cost?](#31-what-is-cloudwatch-logs-retention-and-why-does-it-matter-for-cost)
- [32: What is the difference between DynamoDB on-demand and provisioned capacity?](#32-what-is-the-difference-between-dynamodb-on-demand-and-provisioned-capacity)
- [33: What is a Reserved Instance?](#33-what-is-a-reserved-instance)
- [34: What is AWS Cost Anomaly Detection?](#34-what-is-aws-cost-anomaly-detection)
- [35: What is the AWS Pricing Calculator for?](#35-what-is-the-aws-pricing-calculator-for)
- [36: What is the Cost and Usage Report (CUR)?](#36-what-is-the-cost-and-usage-report-cur)
- [37: What is an idle resource, and how do you find one?](#37-what-is-an-idle-resource-and-how-do-you-find-one)
- [38: Why do development and test environments waste money?](#38-why-do-development-and-test-environments-waste-money)
- [39: Does stopping an EC2 instance stop all its costs?](#39-does-stopping-an-ec2-instance-stop-all-its-costs)
- [40: What does an Application Load Balancer charge for?](#40-what-does-an-application-load-balancer-charge-for)
- [41: What is the difference between cost and price-performance?](#41-what-is-the-difference-between-cost-and-price-performance)
- [42: What is the GCP equivalent of a Savings Plan?](#42-what-is-the-gcp-equivalent-of-a-savings-plan)
- [43: What are Azure Reservations?](#43-what-are-azure-reservations)
- [44: What are the Google Cloud Storage classes?](#44-what-are-the-google-cloud-storage-classes)
- [45: What are the Azure Blob Storage access tiers?](#45-what-are-the-azure-blob-storage-access-tiers)
- [46: What is an early deletion fee?](#46-what-is-an-early-deletion-fee)
- [47: Why can many small files cost more in S3 Standard-IA?](#47-why-can-many-small-files-cost-more-in-s3-standard-ia)
- [48: Why is a serverless function cheaper than a server for spiky traffic?](#48-why-is-a-serverless-function-cheaper-than-a-server-for-spiky-traffic)
- [49: What does it mean to commit only to a right-sized amount?](#49-what-does-it-mean-to-commit-only-to-a-right-sized-amount)
- [50: What is a cost per unit metric, and why use it?](#50-what-is-a-cost-per-unit-metric-and-why-use-it)

### Moderate Questions (51-100)

- [51: How do you choose between Savings Plans and Reserved Instances?](#51-how-do-you-choose-between-savings-plans-and-reserved-instances)
- [52: How does Compute Optimizer decide on a new instance size?](#52-how-does-compute-optimizer-decide-on-a-new-instance-size)
- [53: How do you rightsize an RDS database?](#53-how-do-you-rightsize-an-rds-database)
- [54: How do you run an Auto Scaling group on a mix of On-Demand and Spot?](#54-how-do-you-run-an-auto-scaling-group-on-a-mix-of-on-demand-and-spot)
- [55: How do you keep a stateful workload safe on Spot?](#55-how-do-you-keep-a-stateful-workload-safe-on-spot)
- [56: How does the capacity-optimized Spot allocation strategy work?](#56-how-does-the-capacity-optimized-spot-allocation-strategy-work)
- [57: How do you use S3 Intelligent-Tiering for many small objects?](#57-how-do-you-use-s3-intelligent-tiering-for-many-small-objects)
- [58: How do you set lifecycle rules for a versioned S3 bucket?](#58-how-do-you-set-lifecycle-rules-for-a-versioned-s3-bucket)
- [59: How do S3 request charges add up, and how do you reduce them?](#59-how-do-s3-request-charges-add-up-and-how-do-you-reduce-them)
- [60: How do you reduce CloudFront costs?](#60-how-do-you-reduce-cloudfront-costs)
- [61: How do cross-AZ data transfer costs affect a microservice design?](#61-how-do-cross-az-data-transfer-costs-affect-a-microservice-design)
- [62: How do you keep traffic inside a region and avoid NAT processing fees?](#62-how-do-you-keep-traffic-inside-a-region-and-avoid-nat-processing-fees)
- [63: How do you set up a tagging policy for cost reporting?](#63-how-do-you-set-up-a-tagging-policy-for-cost-reporting)
- [64: How do you find resources with missing tags?](#64-how-do-you-find-resources-with-missing-tags)
- [65: How do you use Cost Explorer to find the main cost drivers?](#65-how-do-you-use-cost-explorer-to-find-the-main-cost-drivers)
- [66: What can AWS Budgets actions do?](#66-what-can-aws-budgets-actions-do)
- [67: How do you scale a queue-based worker fleet on cost?](#67-how-do-you-scale-a-queue-based-worker-fleet-on-cost)
- [68: What is a warm pool in an Auto Scaling group?](#68-what-is-a-warm-pool-in-an-auto-scaling-group)
- [69: How do cooldowns and scale-in protection affect cost?](#69-how-do-cooldowns-and-scale-in-protection-affect-cost)
- [70: What is AWS Lambda Power Tuning?](#70-what-is-aws-lambda-power-tuning)
- [71: How do you lower Lambda cost for a function that waits on an external API?](#71-how-do-you-lower-lambda-cost-for-a-function-that-waits-on-an-external-api)
- [72: How does provisioned concurrency change Lambda cost?](#72-how-does-provisioned-concurrency-change-lambda-cost)
- [73: How do you lower DynamoDB cost?](#73-how-do-you-lower-dynamodb-cost)
- [74: When should a DynamoDB table use the Standard-IA table class?](#74-when-should-a-dynamodb-table-use-the-standard-ia-table-class)
- [75: How do you reduce Aurora cost?](#75-how-do-you-reduce-aurora-cost)
- [76: How do you cut ElastiCache cost?](#76-how-do-you-cut-elasticache-cost)
- [77: How do you lower Fargate cost?](#77-how-do-you-lower-fargate-cost)
- [78: How do you lower EKS cost?](#78-how-do-you-lower-eks-cost)
- [79: How do resource requests and limits affect Kubernetes cost?](#79-how-do-resource-requests-and-limits-affect-kubernetes-cost)
- [80: How do you use GCP Recommender for rightsizing?](#80-how-do-you-use-gcp-recommender-for-rightsizing)
- [81: How do you use Azure Advisor for cost?](#81-how-do-you-use-azure-advisor-for-cost)
- [82: How do you reduce CloudWatch Logs cost?](#82-how-do-you-reduce-cloudwatch-logs-cost)
- [83: How do custom metrics affect the CloudWatch bill?](#83-how-do-custom-metrics-affect-the-cloudwatch-bill)
- [84: How do you measure cost per request or cost per customer?](#84-how-do-you-measure-cost-per-request-or-cost-per-customer)
- [85: What is the difference between showback and chargeback?](#85-what-is-the-difference-between-showback-and-chargeback)
- [86: What are the phases of the FinOps lifecycle?](#86-what-are-the-phases-of-the-finops-lifecycle)
- [87: How do you run a cloud cost review meeting?](#87-how-do-you-run-a-cloud-cost-review-meeting)
- [88: What is the difference between Savings Plans coverage and utilization?](#88-what-is-the-difference-between-savings-plans-coverage-and-utilization)
- [89: How do you detect a commitment that goes unused?](#89-how-do-you-detect-a-commitment-that-goes-unused)
- [90: What is the difference between unblended and amortized cost?](#90-what-is-the-difference-between-unblended-and-amortized-cost)
- [91: How do you choose Spot instance types to avoid interruptions?](#91-how-do-you-choose-spot-instance-types-to-avoid-interruptions)
- [92: How do you lower CI/CD costs?](#92-how-do-you-lower-cicd-costs)
- [93: How do you reduce container image size and pull costs?](#93-how-do-you-reduce-container-image-size-and-pull-costs)
- [94: How do ECR lifecycle policies save money?](#94-how-do-ecr-lifecycle-policies-save-money)
- [95: How do you lower the cost of a data pipeline?](#95-how-do-you-lower-the-cost-of-a-data-pipeline)
- [96: How do you reduce Amazon Athena query cost?](#96-how-do-you-reduce-amazon-athena-query-cost)
- [97: How does caching lower total cost?](#97-how-does-caching-lower-total-cost)
- [98: How do you reduce EBS cost for a database volume?](#98-how-do-you-reduce-ebs-cost-for-a-database-volume)
- [99: How do you test the cost of a new service before you launch it?](#99-how-do-you-test-the-cost-of-a-new-service-before-you-launch-it)
- [100: How do you check that a cost change did not hurt performance?](#100-how-do-you-check-that-a-cost-change-did-not-hurt-performance)

### Advanced Questions (101-150)

- [101: How do you design an autoscaling policy that avoids both overprovisioning and flapping?](#101-how-do-you-design-an-autoscaling-policy-that-avoids-both-overprovisioning-and-flapping)
- [102: How do you build a Spot-tolerant batch system?](#102-how-do-you-build-a-spot-tolerant-batch-system)
- [103: How do you buy Savings Plans for a business whose workload changes over time?](#103-how-do-you-buy-savings-plans-for-a-business-whose-workload-changes-over-time)
- [104: How do you read Savings Plans recommendations in code?](#104-how-do-you-read-savings-plans-recommendations-in-code)
- [105: How do you split a shared Savings Plan or a shared Kubernetes bill across teams?](#105-how-do-you-split-a-shared-savings-plan-or-a-shared-kubernetes-bill-across-teams)
- [106: How do you control data transfer in an active-active, multi-region design?](#106-how-do-you-control-data-transfer-in-an-active-active-multi-region-design)
- [107: How do you lower storage cost for compliance data that must be kept for years?](#107-how-do-you-lower-storage-cost-for-compliance-data-that-must-be-kept-for-years)
- [108: How do you weigh the cost of Multi-AZ against the risk of an outage?](#108-how-do-you-weigh-the-cost-of-multi-az-against-the-risk-of-an-outage)
- [109: How do you reduce egress cost for a video streaming service?](#109-how-do-you-reduce-egress-cost-for-a-video-streaming-service)
- [110: How does cache hit ratio affect cloud cost?](#110-how-does-cache-hit-ratio-affect-cloud-cost)
- [111: How do you lower the cost of batch ML inference?](#111-how-do-you-lower-the-cost-of-batch-ml-inference)
- [112: How do you limit the damage from a runaway bug that creates cost?](#112-how-do-you-limit-the-damage-from-a-runaway-bug-that-creates-cost)
- [113: What should a runbook for a cost spike contain?](#113-what-should-a-runbook-for-a-cost-spike-contain)
- [114: How do you build a cost data pipeline from the CUR?](#114-how-do-you-build-a-cost-data-pipeline-from-the-cur)
- [115: How do you calculate the break-even point for a commitment?](#115-how-do-you-calculate-the-break-even-point-for-a-commitment)
- [116: How do you compare On-Demand, Spot and a commitment for one workload?](#116-how-do-you-compare-on-demand-spot-and-a-commitment-for-one-workload)
- [117: How do you decide how many NAT Gateways to run?](#117-how-do-you-decide-how-many-nat-gateways-to-run)
- [118: How do you decide between a managed service and a self-hosted one based on cost?](#118-how-do-you-decide-between-a-managed-service-and-a-self-hosted-one-based-on-cost)
- [119: How do you move a service to Graviton safely?](#119-how-do-you-move-a-service-to-graviton-safely)
- [120: How do you handle Lambda cold starts without paying for always-on capacity?](#120-how-do-you-handle-lambda-cold-starts-without-paying-for-always-on-capacity)
- [121: How do you reduce cost in an event-driven system built on SQS?](#121-how-do-you-reduce-cost-in-an-event-driven-system-built-on-sqs)
- [122: How do you tune SQS long polling?](#122-how-do-you-tune-sqs-long-polling)
- [123: How do you lower the cost of a Kinesis or Kafka stream?](#123-how-do-you-lower-the-cost-of-a-kinesis-or-kafka-stream)
- [124: How do you store analytics data at the lowest cost while keeping it fast to query?](#124-how-do-you-store-analytics-data-at-the-lowest-cost-while-keeping-it-fast-to-query)
- [125: How do you handle a bucket with billions of tiny log files?](#125-how-do-you-handle-a-bucket-with-billions-of-tiny-log-files)
- [126: How do you autoscale a fleet of read replicas on cost?](#126-how-do-you-autoscale-a-fleet-of-read-replicas-on-cost)
- [127: How do you right-size Kubernetes node pools with Karpenter?](#127-how-do-you-right-size-kubernetes-node-pools-with-karpenter)
- [128: How do you build an off-hours scheduler that stops things in the right order?](#128-how-do-you-build-an-off-hours-scheduler-that-stops-things-in-the-right-order)
- [129: How do you measure the cost of each tenant in a multi-tenant SaaS?](#129-how-do-you-measure-the-cost-of-each-tenant-in-a-multi-tenant-saas)
- [130: How do you judge the depth of a Spot pool before you rely on it?](#130-how-do-you-judge-the-depth-of-a-spot-pool-before-you-rely-on-it)
- [131: How do you use Spot VMs and sustained use discounts together on GCP?](#131-how-do-you-use-spot-vms-and-sustained-use-discounts-together-on-gcp)
- [132: How do you manage Azure reservations and Hybrid Benefit at scale?](#132-how-do-you-manage-azure-reservations-and-hybrid-benefit-at-scale)
- [133: How do you compare cloud costs across providers fairly?](#133-how-do-you-compare-cloud-costs-across-providers-fairly)
- [134: How do you forecast cloud spend?](#134-how-do-you-forecast-cloud-spend)
- [135: What should you do with a commitment when the architecture is about to change?](#135-what-should-you-do-with-a-commitment-when-the-architecture-is-about-to-change)
- [136: How do you stop tagging drift across a large organization?](#136-how-do-you-stop-tagging-drift-across-a-large-organization)
- [137: How do you run a cost program without slowing down product work?](#137-how-do-you-run-a-cost-program-without-slowing-down-product-work)
- [138: How do you prove that a cost optimization worked?](#138-how-do-you-prove-that-a-cost-optimization-worked)
- [139: How do you reduce the cost of cross-region replication in S3?](#139-how-do-you-reduce-the-cost-of-cross-region-replication-in-s3)
- [140: How do you keep backup costs under control?](#140-how-do-you-keep-backup-costs-under-control)
- [141: How do you choose a disaster recovery tier based on cost?](#141-how-do-you-choose-a-disaster-recovery-tier-based-on-cost)
- [142: How do you choose an instance family for a memory-heavy workload?](#142-how-do-you-choose-an-instance-family-for-a-memory-heavy-workload)
- [143: How do you lower the cost of GPU instances?](#143-how-do-you-lower-the-cost-of-gpu-instances)
- [144: How do Savings Plans and Spot pricing interact?](#144-how-do-savings-plans-and-spot-pricing-interact)
- [145: How do you run CI runners on Spot without breaking builds?](#145-how-do-you-run-ci-runners-on-spot-without-breaking-builds)
- [146: How do you tune Lambda concurrency limits for cost and throttling?](#146-how-do-you-tune-lambda-concurrency-limits-for-cost-and-throttling)
- [147: How do you check that a rightsizing change did not hurt latency?](#147-how-do-you-check-that-a-rightsizing-change-did-not-hurt-latency)
- [148: Scenario: your cloud bill doubled after a release. How do you investigate?](#148-scenario-your-cloud-bill-doubled-after-a-release-how-do-you-investigate)
- [149: Scenario: the business wants a 40 percent cut in RDS spend. What is your plan?](#149-scenario-the-business-wants-a-40-percent-cut-in-rds-spend-what-is-your-plan)
- [150: Scenario: design cost controls for a startup with unpredictable traffic.](#150-scenario-design-cost-controls-for-a-startup-with-unpredictable-traffic)

---

# Easy Questions (1-50)

## 1: What is cloud cost optimization?

It is the work of paying the least you can for the same business result. You find waste, pick cheaper pricing models and storage, and set up habits that keep spend in line with usage. The goal is not the lowest bill at any cost. The goal is the best cost per unit of useful work, such as cost per order or cost per active user.

## 2: What is rightsizing?

Rightsizing means matching a resource's size to what it really uses. A server with 8 vCPUs that never goes above 15 percent CPU can move to a smaller instance type. The same idea applies to databases, containers, Lambda memory and disk volumes. You need usage data over a few weeks before you change anything, because short traffic peaks still need capacity.

## 3: What is On-Demand pricing, and when is it the wrong choice?

On-Demand means you pay the list rate by the second or hour with no commitment. It is the most flexible option, so it fits new workloads, short tests and unpredictable spikes. It is the wrong choice for steady, long-running workloads, because commitments such as Savings Plans or Reserved Instances cost much less for the same usage.

## 4: What does AWS Compute Optimizer do?

AWS Compute Optimizer reads CloudWatch metrics and suggests better sizes or types for EC2 instances, Auto Scaling groups, EBS volumes, Lambda functions and some container workloads. It is free to use with its default settings. Treat its suggestions as a starting point and check them against your latency and peak needs before you resize.

## 5: What is a Savings Plan?

A Savings Plan is a commitment to spend a fixed dollar amount per hour on compute for one or three years. In return, AWS gives a lower rate on the covered usage. Any usage above the commitment is billed at On-Demand rates. You commit to the spend, not to a specific instance, so you keep some flexibility.

## 6: What is the difference between a Compute Savings Plan and an EC2 Instance Savings Plan?

A Compute Savings Plan applies to EC2, Fargate and Lambda, in any region, family, size, OS or tenancy. It gives the most flexibility but the lowest discount. An EC2 Instance Savings Plan is tied to one instance family in one region, for example M5 in us-east-1, but it gives a bigger discount. Pick Compute Savings Plans when your architecture may change, and EC2 Instance Savings Plans when the family is stable.

## 7: What is a Spot Instance, and how much can it save?

A Spot Instance is spare EC2 capacity that AWS sells at a large discount, often up to 90 percent below On-Demand. AWS can reclaim the instance when it needs the capacity again. Spot works well for batch jobs, CI runners, stateless workers and data processing that can restart. It is a poor fit for a single database or a service that must always be up.

## 8: How much warning do you get before AWS stops a Spot Instance?

AWS sends a two-minute interruption notice before it stops, hibernates or terminates a Spot Instance. The notice appears in the instance metadata and as an EventBridge event. Your code should use that time to save state, drain work from a queue and deregister from a load balancer.

## 9: How does an application check for a Spot interruption notice?

It calls the instance metadata service with IMDSv2, which needs a session token first. If the response is 404, no interruption is scheduled. Here is a Node.js example that runs on the instance:

```javascript
const base = "http://169.254.169.254/latest";

async function getSpotNotice() {
  const tokenRes = await fetch(`${base}/api/token`, {
    method: "PUT",
    headers: { "X-aws-ec2-metadata-token-ttl-seconds": "21600" },
  });
  const token = await tokenRes.text();

  const res = await fetch(`${base}/meta-data/spot/instance-action`, {
    headers: { "X-aws-ec2-metadata-token": token },
  });
  if (res.status === 404) return null; // nothing scheduled
  return res.json(); // { action: 'terminate', time: '...' }
}
```

## 10: What are the S3 storage classes?

S3 has several classes with different prices for storage and for access. Standard is for data you read often. Standard-IA and One Zone-IA cost less to store but charge a retrieval fee. Glacier Instant Retrieval, Glacier Flexible Retrieval and Glacier Deep Archive cost even less, but retrieval takes longer and costs more. Intelligent-Tiering moves objects between tiers based on access patterns.

## 11: What is S3 Intelligent-Tiering?

Intelligent-Tiering is a storage class that moves each object between access tiers automatically. It has no retrieval fee and no minimum storage duration for the main tiers. It charges a small monitoring fee per object. It fits data with unknown or changing access patterns, but it is not worth it for huge numbers of tiny objects.

## 12: What is an S3 lifecycle rule?

A lifecycle rule tells S3 to move objects to a cheaper class after a number of days, or to delete them. It can filter by prefix or tags. Lifecycle rules run without any code in your app, so they are one of the easiest ways to cut storage cost. You can also use them to remove incomplete multipart uploads, which otherwise keep paying for storage.

## 13: What is data transfer cost?

Data transfer cost is the money you pay for bytes that move between places. Most providers do not charge for data coming in from the internet. They do charge for data going out to the internet, for data that crosses regions, and often for data that crosses availability zones. Traffic you do not expect is a common cause of surprise bills.

## 14: Why does a NAT Gateway cost so much?

A NAT Gateway charges for each hour it runs and for every gigabyte it processes. Many teams send large traffic to S3 or DynamoDB through the NAT, and they pay the processing fee for every byte. Using a gateway VPC endpoint for S3 and DynamoDB removes most of that fee, because the traffic no longer goes through the NAT.

## 15: What is a gateway VPC endpoint, and why does it save money?

A gateway VPC endpoint gives your VPC a private route to S3 or DynamoDB. The endpoint itself has no hourly charge. Traffic through it does not go through a NAT Gateway, so you skip the NAT processing fee. Interface endpoints for other services do charge per hour and per gigabyte, so they need a separate check.

## 16: What are cost allocation tags?

Cost allocation tags are labels, such as team, environment or cost-center, that you attach to resources. Billing tools use them to split the bill into groups. Without tags, a big shared account is hard to explain. Tags only work for reporting when they are consistent, so many teams set a required tag list at the start.

## 17: Why do tags need to be activated before they show up in billing reports?

AWS does not include a tag in cost reports until you activate it as a cost allocation tag in the Billing console. Activation applies only from that point forward. Usage from before activation does not get the tag. Set this up on day one, so history is not lost.

## 18: What is AWS Cost Explorer used for?

Cost Explorer shows your spend and usage over time, and it lets you group the data by service, account, region or tag. It also shows Savings Plans and Reserved Instance coverage and utilization. Use it to find the top cost drivers and to see whether a change lowered spend. Its API charges a small fee per request, so avoid calling it in tight loops.

## 19: What is an AWS Budget, and why set one?

An AWS Budget tracks spend or usage against a limit you set and sends alerts when you pass set thresholds. Budgets send alerts only, unless you add a budget action. A budget is a cheap safety net, because it tells you a problem exists before the monthly bill arrives.

## 20: What is autoscaling, and how does it reduce cost?

Autoscaling adds capacity when load grows and removes it when load drops. You pay for the servers you run, not for the peak you planned for. A fixed fleet sized for the busiest hour wastes money the rest of the day. Autoscaling works best with stateless services and good health checks.

## 21: What is the cost difference between horizontal and vertical scaling?

Horizontal scaling adds more small machines. Vertical scaling makes one machine bigger. Horizontal scaling usually costs less per unit of capacity and gives better fault tolerance, but it needs an app that can run in many copies. Vertical scaling is simpler to set up, but large instance sizes often cost more per CPU and memory unit.

## 22: What is a target tracking scaling policy?

A target tracking policy keeps a metric near a value you pick, such as 50 percent average CPU. The scaler adds or removes capacity to hold that target. It is the simplest policy to set up and works well for most web services. It can cause extra cost if the target is set too low.

## 23: What is scheduled scaling?

Scheduled scaling changes the minimum, maximum or desired capacity at fixed times. For example, a business app can run 2 instances at night and 10 during office hours. It saves money when the load pattern is predictable. Pair it with a target tracking policy to handle surprises.

## 24: Why do unattached EBS volumes cost money?

An EBS volume is billed for its provisioned size every month, whether or not an instance uses it. Volumes left behind after an instance is terminated keep costing money. They often appear after a test environment is deleted. Look for volumes in the available state and delete them after you confirm they are not needed.

## 25: What is the difference between gp2 and gp3 EBS volumes?

Both are general purpose SSD types. gp3 costs less per gigabyte than gp2, and it lets you set IOPS and throughput separately from size. A gp2 volume gets its IOPS from its size, so you often pay for size just to get speed. Moving from gp2 to gp3 is a common, low-risk saving.

## 26: What is an EBS snapshot, and why clean them up?

A snapshot is a point-in-time copy of an EBS volume. It is stored in S3 and billed by the amount of data stored. Old snapshots pile up when teams take them by hand or when a backup job has no retention limit. Set a retention policy and delete snapshots that are past it.

## 27: Do public IPv4 addresses cost money?

Yes. Since February 2024, AWS charges an hourly rate for every public IPv4 address, including the ones attached to running resources. Unused Elastic IPs also cost money. Review public IPs with a regular report, and use private addresses and IPv6 where you can.

## 28: What is Graviton, and why can it lower cost?

Graviton is AWS's own ARM-based processor. Instances built on it, such as the c7g and m7g families, often give more performance per dollar than the same size on x86. The change needs your container images or binaries built for arm64. Most major languages and databases run on it today.

## 29: What is AWS Lambda pricing based on?

Lambda charges for the number of requests and for the compute time, measured in GB-seconds. GB-seconds is the memory you set multiplied by the time the function runs. Functions that wait on the network still pay for that wait time. A function that runs rarely costs almost nothing, which makes Lambda good for spiky traffic.

## 30: Why does Lambda memory size change the cost?

In Lambda, memory also sets the amount of CPU. A function with more memory can finish faster, which can lower total GB-seconds even though the per-second rate is higher. Test a few memory settings with real input and pick the cheapest setting that meets your latency target. The AWS Lambda Power Tuning tool automates this test.

## 31: What is CloudWatch Logs retention, and why does it matter for cost?

By default, CloudWatch log groups keep logs forever, and you pay to store them every month. Setting a retention period, such as 30 or 90 days, stops that growth. Logs are one of the most common hidden costs in AWS accounts. Check the log groups that grow fastest.

## 32: What is the difference between DynamoDB on-demand and provisioned capacity?

On-demand charges per read and write request, and it scales without planning. Provisioned capacity charges per hour for the reads and writes per second you set, and it can use auto scaling. Provisioned mode costs less when traffic is steady and predictable. On-demand fits new tables and spiky traffic.

## 33: What is a Reserved Instance?

A Reserved Instance is a commitment to run a certain instance type in a region for one or three years, in return for a lower rate. It applies to the specific instance type and region. Savings Plans have mostly replaced Reserved Instances for compute, but Reserved Instances still apply to some services such as RDS and ElastiCache.

## 34: What is AWS Cost Anomaly Detection?

Cost Anomaly Detection uses machine learning to find unusual spend and sends an alert. It works on services, accounts and tags you choose. It catches a sudden jump, such as a loop that makes many API calls. Set it up early, because an alert on the first day of a spike is much better than one at the end of the month.

## 35: What is the AWS Pricing Calculator for?

The AWS Pricing Calculator estimates the monthly cost of a planned architecture before you build it. You add services, sizes and usage, and it gives a total. It is useful for comparing designs, such as a managed database against a self-hosted one. Its numbers are estimates, so check them against real usage after launch.

## 36: What is the Cost and Usage Report (CUR)?

The CUR is the most detailed billing export AWS offers. It writes one row for each usage line to an S3 bucket, usually in Parquet format. You load it into Athena or another query tool to build custom reports. Teams use it for chargeback, unit cost and deep analysis that Cost Explorer cannot show.

## 37: What is an idle resource, and how do you find one?

An idle resource costs money but does little work. Examples are an instance with near-zero CPU, a load balancer with no targets, or a NAT Gateway with almost no traffic. Find them with Compute Optimizer, the Trusted Advisor checks, or a CloudWatch query on usage metrics. Review each one before you delete it.

## 38: Why do development and test environments waste money?

They often run all day and all weekend, even though people only use them during working hours. They also tend to copy production sizes. A simple schedule that stops non-production instances at night can cut their cost by more than half. Teams often forget these environments after a project ends.

## 39: Does stopping an EC2 instance stop all its costs?

No. A stopped instance does not pay for compute time, but its EBS volumes still cost money, and so do its Elastic IPs and public IPv4 addresses. To stop all charges, you must also delete or snapshot the volumes you do not need. Terminating the instance removes the root volume by default if you did not change that setting.

## 40: What does an Application Load Balancer charge for?

An Application Load Balancer charges an hourly fee plus a usage fee measured in Load Balancer Capacity Units (LCUs). LCUs combine new connections, active connections, processed bytes and rule evaluations. A load balancer with many idle listeners or rules can cost more than you expect. Check the LCU metrics before you add more listeners.

## 41: What is the difference between cost and price-performance?

Cost is the total dollars you pay. Price-performance is the work you get for each dollar, such as requests per second per dollar. A cheaper instance can still cost you more if it is slower and needs more copies. Compare options on price-performance, not on the hourly rate alone.

## 42: What is the GCP equivalent of a Savings Plan?

Google Cloud has Committed Use Discounts (CUDs). You commit to a level of vCPU and memory, for one or three years, and get a discount on that usage. Resource-based CUDs apply to specific machine types in a region. Spend-based CUDs, which cover some services, apply to spend in a region. Sustained use discounts also apply automatically to some machine types without any commitment.

## 43: What are Azure Reservations?

Azure Reservations are one-year or three-year commitments for resources such as virtual machines, SQL databases and storage. They give a discount compared with pay-as-you-go prices. Azure also has Savings Plans for compute, which apply more broadly. Azure Hybrid Benefit lets you reuse your own Windows Server and SQL Server licenses to lower the cost.

## 44: What are the Google Cloud Storage classes?

Google Cloud Storage has Standard, Nearline, Coldline and Archive. Nearline has a 30-day minimum storage duration, Coldline has 90 days, and Archive has 365 days. Each lower-cost class has a higher retrieval charge. Autoclass can move objects between classes for you based on how they are accessed.

## 45: What are the Azure Blob Storage access tiers?

Azure Blob Storage has Hot, Cool, Cold and Archive tiers. Hot has the highest storage cost and the lowest access cost. Cool and Cold cost less to store but charge more for reads. Archive is the cheapest to store, but data must be rehydrated before you read it, which can take hours. Each tier has a minimum storage period.

## 46: What is an early deletion fee?

Some storage classes have a minimum storage duration. If you delete or move an object before that time, you still pay for the rest of the period. S3 Glacier Deep Archive has a 180-day minimum, for example. Plan lifecycle rules so that data stays in a tier long enough to justify its move.

## 47: Why can many small files cost more in S3 Standard-IA?

Standard-IA bills each object as at least 128 KB, even when the object is smaller. A million 4 KB objects cost as if each one were 128 KB. Storing lots of small files in that class can cost more than keeping them in Standard. Bundle small files into larger ones, or keep them in a class that fits their size.

## 48: Why is a serverless function cheaper than a server for spiky traffic?

A server costs money every hour, even when it sits idle. A serverless function costs money only when it runs. If a service gets traffic for a few minutes a day, the serverless bill can be close to zero. For steady traffic that keeps a server busy, the server is often cheaper.

## 49: What does it mean to commit only to a right-sized amount?

It means buying a Savings Plan or reservation that covers your steady baseline, not your peak. If you commit to the peak, you pay the discounted rate for capacity you use only some of the time, and utilization drops. A common rule is to cover the usage you run at least 70 to 80 percent of the time, then leave the rest on On-Demand or Spot.

## 50: What is a cost per unit metric, and why use it?

A cost per unit metric divides spend by a business measure, such as cost per order, cost per 1,000 API calls or cost per tenant. It shows whether cloud cost grows slower than the business. A bill that doubles while orders triple is a good sign. A bill that grows faster than orders is a warning, even if the total looks normal.

# Moderate Questions (51-100)

## 51: How do you choose between Savings Plans and Reserved Instances?

Use Savings Plans for most compute, because they cover EC2, Fargate and Lambda and they are easier to manage. Reserved Instances still matter for some database and cache engines, where they are the main discount option. Look at each service's options before you buy. Mixing both is fine, as long as each commitment is sized to its own steady usage.

## 52: How does Compute Optimizer decide on a new instance size?

It collects CloudWatch metrics for CPU, memory when the agent is installed, network and disk. It then checks whether a smaller or different type would still fit the peak load, with some margin. It shows an estimated saving and a performance risk for each option. Check the risk rating and the metric window before you act, because a short window may miss monthly peaks.

## 53: How do you rightsize an RDS database?

Look at CPU, memory pressure, IOPS, storage throughput and connection count over a full business cycle. If CPU stays low and memory has room, step down one size. Test the change in a staging copy first, because a smaller instance may change query plans or cache hit rates. RDS lets you change the instance class with a short restart, so schedule the change in a quiet window.

## 54: How do you run an Auto Scaling group on a mix of On-Demand and Spot?

Set a mixed instances policy on the group. Give it a base number of On-Demand instances for the part that must always run, and a percentage above the base for Spot. List several instance types with similar size, so the group can find capacity in more pools. This keeps a floor of reliable capacity while Spot fills the rest at a discount.

## 55: How do you keep a stateful workload safe on Spot?

Keep state outside the instance, in EBS-backed or managed storage, a database or S3. Save progress often, such as checkpoints for batch jobs, and make tasks idempotent so a retry does no harm. Use the two-minute notice to stop taking new work and to flush state. Do not run a primary database on Spot.

## 56: How does the capacity-optimized Spot allocation strategy work?

The capacity-optimized strategy launches Spot Instances from the pools that have the most spare capacity right now. Fewer interruptions are the result, at the cost of not always picking the lowest price. It is usually the best choice when interruptions are costly. The lowest-price strategy saves a bit more when interruptions are cheap for you.

## 57: How do you use S3 Intelligent-Tiering for many small objects?

The monitoring fee is charged per object, and objects under 128 KB are never monitored. They stay in the frequent access tier and are billed at its rate. For a bucket with millions of small files, the monitoring fee can outweigh the savings. Split the data so that large objects use Intelligent-Tiering, and small objects use a plain lifecycle rule or a bundled format.

## 58: How do you set lifecycle rules for a versioned S3 bucket?

Old versions keep their storage cost, so a versioned bucket needs its own rules. Use NoncurrentVersionTransition to move old versions to a cheaper class, and NoncurrentVersionExpiration to delete them after a set time. Use ExpiredObjectDeleteMarker to clean up delete markers with no versions left. Here is a rule that does this:

```javascript
import {
  S3Client,
  PutBucketLifecycleConfigurationCommand,
} from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: "us-east-1" });

await s3.send(
  new PutBucketLifecycleConfigurationCommand({
    Bucket: "my-app-assets",
    LifecycleConfiguration: {
      Rules: [
        {
          ID: "old-versions",
          Status: "Enabled",
          Filter: { Prefix: "" },
          NoncurrentVersionTransitions: [
            { NoncurrentDays: 30, StorageClass: "STANDARD_IA" },
          ],
          NoncurrentVersionExpiration: { NoncurrentDays: 180 },
          AbortIncompleteMultipartUpload: { DaysAfterInitiation: 7 },
        },
      ],
    },
  }),
);
```

## 59: How do S3 request charges add up, and how do you reduce them?

Each GET, PUT, LIST and COPY request has a small charge. A service that makes millions of LIST calls can pay more in requests than in storage. Reduce LIST calls by keeping an index or a manifest file. Batch small writes into larger objects. Use the S3 Storage Lens or the request metrics to find the most frequent callers.

## 60: How do you reduce CloudFront costs?

Raise the cache hit ratio first, because each cache miss sends a request to the origin and may add origin data transfer. Turn on compression for text files. Pick a price class that covers only the regions you serve. Cache responses that do not change often, and use Origin Shield when many edge locations hit the same origin.

## 61: How do cross-AZ data transfer costs affect a microservice design?

Each service call between availability zones can be billed as data transfer, in both directions. A chatty design with many small calls can produce a large cross-AZ bill. Keep services that talk a lot in the same zone when your availability needs allow it. Use batched APIs and compact payloads so each call moves fewer bytes.

## 62: How do you keep traffic inside a region and avoid NAT processing fees?

Put gateway endpoints in the VPC for S3 and DynamoDB. Add interface endpoints for other AWS services that your private subnets call often, and compare their hourly cost with the NAT processing fee. Keep private subnets off the NAT when they do not need the internet. Check the VPC flow logs to see which destinations drive NAT bytes.

## 63: How do you set up a tagging policy for cost reporting?

Write a list of required tags, such as team, service, environment and cost-center, with allowed values. Enforce the list with AWS Organizations tag policies and, for stricter rules, with service control policies that require tags on create. Activate the tags for billing. Review untagged spend every month, and add a tag report to the regular cost meeting.

## 64: How do you find resources with missing tags?

Use the Resource Groups Tagging API or AWS Config rules, such as required-tags, to find resources without the tags you need. The Cost Explorer view that groups by tag shows a bucket for untagged spend. Set up a monthly report with the owner of each account and track the percentage of tagged spend as a metric.

## 65: How do you use Cost Explorer to find the main cost drivers?

Group the cost by service, then by usage type, and look at the top five lines. Compare the current month with the same point last month to find sharp changes. A usage type like DataTransfer or NatGateway-Bytes often shows the hidden cost. Here is a script that prints the monthly total for each service:

```javascript
import {
  CostExplorerClient,
  GetCostAndUsageCommand,
} from "@aws-sdk/client-cost-explorer";

const ce = new CostExplorerClient({ region: "us-east-1" });

const res = await ce.send(
  new GetCostAndUsageCommand({
    TimePeriod: { Start: "2026-11-01", End: "2026-12-01" }, // End is exclusive
    Granularity: "MONTHLY",
    Metrics: ["UnblendedCost"],
    GroupBy: [{ Type: "DIMENSION", Key: "SERVICE" }],
  }),
);

for (const group of res.ResultsByTime[0].Groups) {
  console.log(group.Keys[0], group.Metrics.UnblendedCost.Amount);
}
```

## 66: What can AWS Budgets actions do?

A budget action can apply an IAM policy, stop EC2 or RDS instances, or send a notice when a threshold passes. It can run on a schedule or when the spend crosses a limit. Automatic actions can stop production work, so use them first on non-production accounts. Pair each action with a clear owner and a way to undo it.

## 67: How do you scale a queue-based worker fleet on cost?

Scale on the number of messages waiting per running worker, not on CPU. This is called a backlog-per-instance metric. Set a target, such as 10 messages per worker, and let the scaler add or remove workers. Set a minimum of zero for workers that can wait, so the fleet shrinks to nothing when the queue is empty.

## 68: What is a warm pool in an Auto Scaling group?

A warm pool keeps pre-initialized instances in a stopped or hibernated state, ready to join the group. Scale-out is faster, because the instances already ran their setup. You pay for the EBS volumes of the stopped instances, but not for their compute time. Warm pools help when startup takes a long time and traffic jumps fast.

## 69: How do cooldowns and scale-in protection affect cost?

A long cooldown keeps extra instances running after traffic drops, so you pay for idle capacity. A short cooldown can cause flapping, where the group adds and removes instances over and over. Scale-in protection stops the group from removing a specific instance, which can keep idle capacity around. Tune the cooldown with real traffic data, not guesses.

## 70: What is AWS Lambda Power Tuning?

It is an open source tool that runs a Lambda function with several memory settings and reports the time and cost for each. You choose the setting with the best balance of speed and price. It runs real invocations, so use a test payload that does not change data. Run it again after code changes, because a new library can change the best setting.

## 71: How do you lower Lambda cost for a function that waits on an external API?

Waiting time counts as billed time, so the function pays for every millisecond of the call. Use async patterns, such as a queue, so the caller does not wait. Set a short timeout that matches the API's expected reply. Switch to the arm64 architecture, which costs less per GB-second. Batch requests if the API allows it.

## 72: How does provisioned concurrency change Lambda cost?

Provisioned concurrency keeps a number of function instances warm, and you pay for them every hour whether or not they run. It removes cold starts, but it adds a fixed cost. Use it only for latency-sensitive paths with steady traffic. Use Application Auto Scaling to change the level by time of day, so you do not pay for it all night.

## 73: How do you lower DynamoDB cost?

Store fewer bytes per item by shortening attribute names and moving large blobs to S3. Use TTL to delete old items for free. Use projection expressions to return only the fields you need, though the read is still billed by item size. Use a Global Secondary Index only for queries you need, because each index adds write cost.

## 74: When should a DynamoDB table use the Standard-IA table class?

The Standard-IA table class costs less to store and more per request. It fits tables that you read rarely, such as logs or old orders. Check your read and write rates before you switch, because a table with heavy reads costs more in this class. AWS allows you to change the class of an existing table.

## 75: How do you reduce Aurora cost?

Check whether Aurora I/O-Optimized pricing is cheaper than Standard for your I/O level. Right-size the instance class with metrics over time. For Aurora Serverless v2, set the minimum capacity low enough to save money during quiet hours, but high enough to avoid slow scale-up. Reserve long-running production instances if they run all year.

## 76: How do you cut ElastiCache cost?

Pick a node size that keeps memory use between 60 and 75 percent, and watch evictions. Use reserved nodes for steady clusters. Graviton-based node types often cost less per GB of memory. Remove keys that never expire and set TTLs on cache entries, so memory does not fill with stale data.

## 77: How do you lower Fargate cost?

Set the CPU and memory of each task close to the real use, because Fargate bills both. Use Fargate Spot for fault-tolerant tasks, which can be a large discount. Use Compute Savings Plans for steady tasks. Combine the Fargate task size with an autoscaling target so tasks match the load.

## 78: How do you lower EKS cost?

Set accurate CPU and memory requests so the scheduler packs pods well. Use a node autoscaler like Karpenter to choose cheaper or smaller nodes, and to remove empty nodes quickly. Mix Spot and On-Demand node pools for fault-tolerant work. Track cost by namespace or label with a tool like Kubecost or OpenCost.

## 79: How do resource requests and limits affect Kubernetes cost?

The scheduler uses requests to decide where a pod fits and how many nodes you need. If requests are much higher than real use, nodes sit half-empty and you pay for the unused part. Limits cap usage, but they do not reduce the node count. Set requests from measured usage with some headroom, and review them after each release.

## 80: How do you use GCP Recommender for rightsizing?

GCP Recommender gives rightsizing and idle resource suggestions for Compute Engine, and it appears in the console and through its API. It uses usage data from the past weeks. Review each suggestion, because a resize often needs a restart. Pair the suggestions with committed use discount planning so you do not commit to a size you are about to shrink.

## 81: How do you use Azure Advisor for cost?

Azure Advisor shows cost recommendations for virtual machines, databases and storage. It suggests rightsizing, reserved instance purchases and shutting down idle resources. Review the suggestions in Azure Cost Management alongside your budgets and tags. Treat the recommendation as a starting point, and test before you resize.

## 82: How do you reduce CloudWatch Logs cost?

Set a retention period on every log group. Use the Infrequent Access log class for logs you rarely query, which costs less for ingestion. Lower the log level in production, and stop logging large payloads. Filter noisy log lines before they reach CloudWatch, or send them to S3 if you only need them for audits.

## 83: How do custom metrics affect the CloudWatch bill?

Each custom metric and each unique combination of dimensions is a separate billed metric. High-cardinality labels, such as user ID or request ID in a metric dimension, can create a huge number of metrics. Use a few stable dimensions, such as service and region. Put per-user details in logs or traces, not in metric labels.

## 84: How do you measure cost per request or cost per customer?

Divide the cost of a service or a tenant by the number of units it handled in the same period. Use tags on each resource to split shared costs by service or tenant. For shared resources, such as a database used by many tenants, split the cost by usage, such as queries or rows stored. Track the result monthly, so the trend shows if the cost is growing faster than the traffic.

## 85: What is the difference between showback and chargeback?

Showback shows each team what it spends, but the team does not pay from its own budget. Chargeback moves the cost to the team's budget. Showback is easier to start with, because it does not change the money flow. Chargeback gives strong incentives, but it needs accurate tags and an agreed split for shared costs.

## 86: What are the phases of the FinOps lifecycle?

The FinOps Foundation describes three phases that repeat: inform, optimize and operate. Inform means making the spend visible with tags, reports and unit costs. Optimize means acting on the findings, such as rightsizing or buying commitments. Operate means setting policies, budgets and habits so the gains stay in place.

## 87: How do you run a cloud cost review meeting?

Hold it every month with engineering, finance and product. Show the trend, the top five changes and the cost per unit. Assign an owner and a due date to each action item. Keep the meeting short, and focus on decisions rather than reports. Save the actions and check them at the next meeting.

## 88: What is the difference between Savings Plans coverage and utilization?

Coverage is the share of your eligible usage that the commitment covers. Utilization is the share of the commitment that you actually used. High coverage with low utilization means you bought more than you need. High utilization with low coverage means you could buy more and save. Watch both metrics every month.

## 89: How do you detect a commitment that goes unused?

Check the Savings Plans utilization report in Cost Explorer each week. A drop in utilization usually means a workload moved, was shut down or was replaced by a service the plan does not cover. Set an alert below a utilization threshold, such as 90 percent. Act early by moving workloads, or by using the flexibility of a Compute Savings Plan.

## 90: What is the difference between unblended and amortized cost?

Unblended cost is what you pay on each line item as it is billed, including the upfront payment for a commitment on the purchase day. Amortized cost spreads the upfront payment or the commitment over the term, so each day shows its share. Use amortized cost to see the real daily cost of a Savings Plan or reservation. Use unblended cost to match the invoice.

## 91: How do you choose Spot instance types to avoid interruptions?

Pick several instance types from different families and sizes that have the same vCPU and memory. Spread them across availability zones. This gives the group more capacity pools to pick from, which lowers the chance that all of them are reclaimed at once. Spot Placement Scores can show which regions and zones have better capacity for your choice.

## 92: How do you lower CI/CD costs?

Cache dependencies and build layers, so each build does less work. Run tests in parallel, but stop extra jobs when they add little value. Use Spot-based runners for jobs that can retry. Delete old artifacts with a retention policy. Track build minutes per team, because a few slow pipelines often drive most of the bill.

## 93: How do you reduce container image size and pull costs?

Use multi-stage builds to keep compilers and build tools out of the final image. Start from a small base image. Remove caches and package manager files in the same layer. Smaller images pull faster, which cuts time and the network cost of each deploy.

## 94: How do ECR lifecycle policies save money?

ECR charges for the storage of every image in a repository. Build pipelines push a new image on each commit, so old images build up fast. A lifecycle policy can keep the last 20 tagged images and delete untagged images after 7 days. This keeps the storage bill flat over time.

## 95: How do you lower the cost of a data pipeline?

Store data in a columnar, compressed format such as Parquet, and partition it by date or by a common filter. Compact many small files into larger ones. Run jobs on Spot where they can restart, and schedule heavy jobs when the cluster price is lower. Delete intermediate outputs that no one reads.

## 96: How do you reduce Amazon Athena query cost?

Athena charges by the amount of data scanned. Use Parquet or ORC, partition the data, and select only the columns you need. Compress the files and avoid many tiny files. Set a workgroup data limit, so one bad query cannot scan the whole lake. Check the scanned bytes of your top queries and fix those first.

## 97: How does caching lower total cost?

A cache answers a request without calling the database or an API, so each hit saves a query or a paid call. A single Redis node can cost less than the database load it removes. Use API Gateway or CloudFront caching for responses that do not change often. Measure the cache hit ratio, because a low ratio means you pay for the cache and gain little.

## 98: How do you reduce EBS cost for a database volume?

Check whether a gp3 volume with the right IOPS and throughput costs less than an io1 or io2 volume. io2 is for very high, steady IOPS, and it costs more per IOPS. Resize the volume only when needed, since you cannot shrink an EBS volume in place. Delete old snapshots that the database backup policy no longer needs.

## 99: How do you test the cost of a new service before you launch it?

Run a load test at expected traffic, and measure the resource use and the bill for the test run. Divide the cost by the number of requests to get cost per 1,000 requests. Compare two designs with the same test. Use the result to set a budget and a cost per unit target before the launch.

## 100: How do you check that a cost change did not hurt performance?

Measure latency, error rate and throughput before and after the change, using the same traffic. Use percentiles like p95 and p99, not just the average. Roll out the change to a small share of traffic first. Keep a fast way to roll back, such as the previous launch template or the previous instance type.

# Advanced Questions (101-150)

## 101: How do you design an autoscaling policy that avoids both overprovisioning and flapping?

Start with a target tracking policy on a metric that follows load closely, such as requests per target or queue depth per worker. Set the target based on a load test that shows where latency starts to rise. Add a scale-in cooldown longer than the scale-out cooldown, so the fleet grows fast and shrinks slowly. Then check the scaling activity history for a week, looking for repeated add and remove cycles.

## 102: How do you build a Spot-tolerant batch system?

Split the job into small units of work that can be retried, and store each unit's state in a queue or a database. Workers pull units, process them and mark them done only after the result is saved. When a worker gets an interruption notice, it stops pulling and returns its unfinished units to the queue. Make each unit idempotent, so a unit that runs twice does not write duplicate results.

## 103: How do you buy Savings Plans for a business whose workload changes over time?

Buy in layers. Make small purchases spread over several months, so the commitment covers a gradually rising baseline instead of one big guess. Choose Compute Savings Plans when the architecture may move, since they keep the discount when the workload shifts between Fargate, Lambda and EC2. Review coverage and utilization each quarter, and avoid buying a new layer while a large layer is still underused.

## 104: How do you read Savings Plans recommendations in code?

Cost Explorer exposes the recommendations through an API. You can read them to plan a purchase, and you can compare the estimated savings with your own break-even numbers. The code below reads a one-year, no-upfront Compute Savings Plans recommendation based on 60 days of usage. Buying the plan is a separate step, done in the console or through the Savings Plans API, after you review the numbers.

```javascript
import {
  CostExplorerClient,
  GetSavingsPlansPurchaseRecommendationCommand,
} from "@aws-sdk/client-cost-explorer";

const ce = new CostExplorerClient({ region: "us-east-1" });

const res = await ce.send(
  new GetSavingsPlansPurchaseRecommendationCommand({
    SavingsPlansType: "COMPUTE_SP",
    TermInYears: "ONE_YEAR",
    PaymentOption: "NO_UPFRONT",
    LookbackPeriodInDays: "SIXTY_DAYS",
  }),
);

const summary =
  res.SavingsPlansPurchaseRecommendation
    .SavingsPlansPurchaseRecommendationSummary;
console.log("Hourly commitment:", summary.HourlyCommitmentToPurchase);
console.log(
  "Estimated monthly savings:",
  summary.EstimatedMonthlySavingsAmount,
);
```

## 105: How do you split a shared Savings Plan or a shared Kubernetes bill across teams?

A Savings Plan discount is applied to usage across the whole account or organization, so no single line shows which team earned the discount. One method is to give each team its share of the covered usage, based on the list price of its usage. For Kubernetes, use cost allocation from the node or pod level, with labels for namespace and team. Agree on the method once, write it down, and keep it stable for a few quarters, so teams can plan.

## 106: How do you control data transfer in an active-active, multi-region design?

Replication between regions is the main cost, so replicate only the data that each region needs. Route each user to the nearest region, and keep writes for one user in one region when you can. Batch replication traffic, and compress it. Measure the cross-region bytes per day, because a small change in the write pattern can change that cost a lot.

## 107: How do you lower storage cost for compliance data that must be kept for years?

Use lifecycle rules to move the data to the coldest class that still meets your retrieval needs. Check the minimum storage duration and the retrieval time of that class, because a too-cold class can cost more if you read the data often. Use S3 Object Lock only where the law requires it, since it adds rules but not cost. Track the total size by data age, so you can see how much is kept past its legal need.

## 108: How do you weigh the cost of Multi-AZ against the risk of an outage?

Work out the cost of an hour of downtime for the business, then compare it with the monthly extra cost of Multi-AZ. A customer-facing payment system may justify the cost, while an internal reporting tool may not. For some services, a standby or a read replica in another zone is cheaper than a full Multi-AZ setup. Write the decision down with the numbers, so the next review can challenge it with facts.

## 109: How do you reduce egress cost for a video streaming service?

Raise the cache hit ratio at the CDN edge, because each miss pulls from the origin. Use adaptive bitrate streaming, so viewers with slow connections get smaller segments, and the service does not send high quality that no one can play. Keep popular videos at the edge for longer. Use a CDN contract with a lower rate per GB at your traffic level, and compare it with the native CDN price every year.

## 110: How does cache hit ratio affect cloud cost?

Each cache miss makes a request to the origin, and that request costs compute, database reads and data transfer. A hit ratio that moves from 80 percent to 95 percent can cut origin traffic by about three-quarters. Look at the hit ratio by path, because a few uncacheable paths, such as ones with a random query string, often cause most misses. Fix the cache key before you add more servers.

## 111: How do you lower the cost of batch ML inference?

Batch the requests so each model call uses the hardware well, since a GPU sitting idle still costs money. Run the batch jobs on Spot or on a scheduled capacity pool, and write results to S3 so a failed job can restart. Pick the smallest model that meets the accuracy target, and quantize it if the quality holds. Track the cost per 1,000 predictions, not just the hourly rate.

## 112: How do you limit the damage from a runaway bug that creates cost?

Set budgets and anomaly alerts for each account. Use service quotas to cap instance counts, Lambda concurrency and API calls per second. Add a rate limit or a circuit breaker in front of any call that costs money per request. Keep separate accounts for production and experiments, so an experiment cannot consume the production quota.

## 113: What should a runbook for a cost spike contain?

It should name the owner, the first check and the escalation path. The first check is the cost anomaly report, grouped by service and usage type. The next step is to find the change that started the spike, such as a deploy, a new cron job or a new region. The runbook also needs a safe stop action, such as scaling a worker group to zero, with the steps to undo it.

## 114: How do you build a cost data pipeline from the CUR?

Turn on the CUR export to an S3 bucket, using Parquet and daily delivery. Create an Athena table on top of it, with partitions by billing period. Build a scheduled query that gives unit costs, such as cost per team and per service. Feed the result to a dashboard, and alert when the unit cost moves more than a set amount. Keep the query cost low by selecting only the columns you use.

## 115: How do you calculate the break-even point for a commitment?

A commitment is paid every hour, while On-Demand is paid only for the hours you use. So the commitment wins when your utilization is above the ratio of the committed rate to the On-Demand rate. The code below shows the math for one instance type. Use the real rates for your region, and count the upfront payment if you pick one.

```javascript
const onDemandHourly = 0.2; // example rate, check your region
const committedHourly = 0.13; // example effective rate with a commitment
const hoursPerMonth = 730;

// Commitment pays for every hour. On-Demand pays only for hours used.
const breakEvenUtilization = committedHourly / onDemandHourly; // 0.65

function monthlyCost(utilization) {
  const onDemand = onDemandHourly * hoursPerMonth * utilization;
  const committed = committedHourly * hoursPerMonth;
  return {
    onDemand,
    committed,
    cheaper: committed < onDemand ? "commitment" : "on-demand",
  };
}

console.log(breakEvenUtilization.toFixed(2)); // 0.65
console.log(monthlyCost(0.5)); // on-demand is cheaper here
console.log(monthlyCost(0.9)); // commitment is cheaper here
```

## 116: How do you compare On-Demand, Spot and a commitment for one workload?

Split the workload into parts by how it runs. The always-on baseline is a good fit for a commitment. Fault-tolerant spikes fit Spot. Unpredictable load above the baseline stays On-Demand. Estimate the cost of each part, add the interruption cost for the Spot part, such as rerun time, and compare the total with a single-option plan. The mixed plan usually wins, but only if the parts are sized with real data.

## 117: How do you decide how many NAT Gateways to run?

One NAT Gateway per availability zone keeps the traffic in the zone and avoids cross-zone charges, but it multiplies the hourly cost. A single shared NAT is cheaper, but if its zone fails, the other zones lose outbound internet access, and traffic from other zones adds data transfer cost. For dev accounts, one NAT is usually fine. For production, compare the hourly cost with the outage and transfer risk for your traffic.

## 118: How do you decide between a managed service and a self-hosted one based on cost?

Add up the total cost of ownership, not just the service bill. For self-hosted, include the instances, the storage, the backups, the on-call time and the upgrade work. For managed, include the service fee, the data transfer and the lock-in risk. A managed database often costs more per hour but less per year, once staff time is counted. Run the numbers for your team size and growth plan.

## 119: How do you move a service to Graviton safely?

Build multi-architecture images, so the same tag works on x86 and arm64. Test the whole service on arm64 in staging, including native libraries and any binary dependencies. Roll out a small share of instances first, and compare the latency and error rate with the x86 fleet. Keep the old fleet until the new one has run through a full traffic cycle.

## 120: How do you handle Lambda cold starts without paying for always-on capacity?

Use SnapStart for runtimes that support it, which restores a snapshot of an initialized function. Keep the deployment package small, and load only what the handler needs at startup. Move slow setup into the first call, and cache clients between calls. Use provisioned concurrency only for the few paths where a cold start breaks the user experience.

## 121: How do you reduce cost in an event-driven system built on SQS?

Use batching, so one Lambda call or one worker loop handles many messages. Use long polling with a wait time of up to 20 seconds, which cuts the number of empty receive calls. Set the batch window so you do not wait too long for a full batch. Watch the number of messages in flight and the age of the oldest message to avoid both waste and lag.

## 122: How do you tune SQS long polling?

Set WaitTimeSeconds to a value above zero, usually 20, so receive calls wait for messages instead of returning empty. This reduces the number of billed requests when the queue is often empty. The receive call still returns as soon as a message arrives, so latency stays low. The code below shows a receive with long polling and batch size 10:

```javascript
import { SQSClient, ReceiveMessageCommand } from "@aws-sdk/client-sqs";

const sqs = new SQSClient({});

const res = await sqs.send(
  new ReceiveMessageCommand({
    QueueUrl: process.env.QUEUE_URL,
    MaxNumberOfMessages: 10,
    WaitTimeSeconds: 20,
  }),
);

for (const msg of res.Messages ?? []) {
  // process msg.Body, then delete it with DeleteMessageCommand
}
```

## 123: How do you lower the cost of a Kinesis or Kafka stream?

Compare on-demand and provisioned capacity modes, and use the mode that matches your traffic pattern. Cut retention to what consumers need, since longer retention costs more storage. Combine small records into batches on the producer side, so you pay for fewer writes. Remove consumers that no one reads, because each consumer can add read cost.

## 124: How do you store analytics data at the lowest cost while keeping it fast to query?

Use an open table format such as Apache Iceberg on S3, with Parquet files that are sorted and sized in the range of hundreds of megabytes. Partition by a column that matches your common filters. Compact small files on a schedule. Move old partitions to a colder tier only if the queries that need them are rare. Track the bytes scanned per query to check that the layout works.

## 125: How do you handle a bucket with billions of tiny log files?

Each object costs a request to write and a request to read, and tiny objects waste the minimum billable size in some classes. Change the writer to append logs into larger files, such as one file per minute or per 128 MB. Use a log shipper or a streaming service that batches the output. Then add a lifecycle rule to delete the raw files after the aggregated files are safe.

## 126: How do you autoscale a fleet of read replicas on cost?

Scale replicas on replica lag and CPU together, not on CPU alone. Replicas that are too few cause lag, and too many waste money. Use scheduled scaling for known daily peaks, and keep a minimum count that covers the baseline. Test the time a new replica takes to catch up, because a replica that starts late does not help a sudden spike.

## 127: How do you right-size Kubernetes node pools with Karpenter?

Give Karpenter a set of node pools with allowed instance families, sizes and capacity types, such as Spot and On-Demand. Let it pick the cheapest node that fits the pending pods. Turn on consolidation, so it moves pods and removes nodes that are underused. Set a disruption budget so consolidation does not remove too many replicas at once. Check the node utilization metric each week.

## 128: How do you build an off-hours scheduler that stops things in the right order?

Start with a list of resources and their dependencies, such as an app that depends on a database. Stop the app first, then the workers, then the database, and start them in the reverse order. Tag every resource with a schedule, and read the tags from a small function that runs every hour. Log each action, and add a flag that keeps a resource on during a release or an incident.

## 129: How do you measure the cost of each tenant in a multi-tenant SaaS?

Add a tenant ID tag to shared resources where the cloud supports it. For shared services, such as a queue or a cache, record usage per tenant, such as messages or bytes, and split the cost by that share. Store the usage events in a table and join them with the cost data each month. Use the result to find tenants that cost more than they pay, and to price plans fairly.

## 130: How do you judge the depth of a Spot pool before you rely on it?

Use the Spot Instance Advisor for the historical interruption rate by instance type. Use the DescribeSpotPlacementScores API to see how likely a request is to succeed in each region or zone. Test with a small fleet over several days, and track the interruption count and the rebalance recommendations. A pool with a low price but a high interruption rate is not a good choice for a critical job.

## 131: How do you use Spot VMs and sustained use discounts together on GCP?

Spot VMs, which replaced preemptible VMs, give a large discount, but Google can stop them at any time with a short notice. Sustained use discounts apply to standard On-Demand VMs that run for a large share of the month, with no commitment. Put the baseline on standard VMs with committed use discounts, and place the bursty batch work on Spot VMs. Test that the batch work restarts cleanly after a preemption.

## 132: How do you manage Azure reservations and Hybrid Benefit at scale?

Buy reservations and Savings Plans at the subscription or management group level, depending on who needs the flexibility. Apply Azure Hybrid Benefit to eligible Windows and SQL workloads, and track the license count so you do not exceed what you own. Review the utilization of each reservation each month. Use exchange or refund rules carefully, because those options have limits and deadlines.

## 133: How do you compare cloud costs across providers fairly?

Use the same workload, the same region type and the same traffic pattern in each provider. Include data transfer, storage requests, support plans and the managed service fees, because these are often left out. Use the discounts that a company of your size can get, not only the list price. Make the test workload realistic, then run it on each provider and compare the cost per unit of work.

## 134: How do you forecast cloud spend?

Start with the unit cost, such as cost per order, and multiply it by the forecast of volume. Add known changes, such as a launch, a new region or a planned migration. Use past monthly data to see seasonality and growth. Update the forecast monthly, and explain any gap between the forecast and the actual bill. A forecast based on units is easier to defend than a straight line through the bill.

## 135: What should you do with a commitment when the architecture is about to change?

Find the workloads that will move, and check how much of the commitment they cover. If the change keeps the same compute type, a Compute Savings Plan still applies to the new setup. If you plan to move from EC2 to containers or serverless, avoid an EC2 Instance Savings Plan for that family. Buy a smaller commitment before the change, and grow it after the new setup is stable.

## 136: How do you stop tagging drift across a large organization?

Use AWS Organizations tag policies to define the allowed keys and values. Use service control policies with condition keys, such as aws:RequestTag and aws:TagKeys, to block resource creation that breaks the rules. Run AWS Config rules to report the resources that drift. Review the report each month and fix the owners, not only the resources. Add the tag check to the infrastructure code review.

## 137: How do you run a cost program without slowing down product work?

Set guardrails that teams can work inside, such as budgets per service, default instance sizes and approved commitments. Give teams a dashboard with their own cost, so they see the effect of their work. Put cost reviews into the normal planning cycle, not into a separate project. Reward savings that come from better design, not only from cutting features.

## 138: How do you prove that a cost optimization worked?

Record a baseline for the cost and the performance before the change, using the same time window and the same traffic level. Compare the cost per unit of work after the change, not only the total bill, since traffic may have changed. Run the change on part of the fleet first and compare it with the rest. Wait for a full billing cycle, because some costs, such as commitments and storage, lag behind the change.

## 139: How do you reduce the cost of cross-region replication in S3?

Replicate only the prefixes or tags that need a second region, using replication rules with filters. Pick a storage class for the replica that fits its use, such as a cheaper class if the replica is for disaster recovery only. Remember that replication charges for the data transfer and for the requests. Check the replication metrics to see how many bytes move each day.

## 140: How do you keep backup costs under control?

Set a retention policy for each data type, based on the legal and business need. Move older backups to a cold tier, such as S3 Glacier or Azure Archive, after a set number of days. Turn on incremental backups where the service supports them. Check restore time and cost in a test, because a cold backup can take hours to restore, and the restore itself costs money.

## 141: How do you choose a disaster recovery tier based on cost?

Pick the tier by the recovery time and recovery point the business needs. A backup and restore setup is cheapest, but it has the longest recovery time. A pilot light keeps the data layer running and the compute off. A warm standby runs a small copy of the full stack. An active-active setup costs the most, and it should be used only when the business loss from downtime is high.

## 142: How do you choose an instance family for a memory-heavy workload?

Compare the memory-optimized families against a larger general-purpose size. Look at the cost per GB of memory and the cost per unit of work from a load test, since a bigger CPU may sit idle. Check whether the workload can use local NVMe storage, which some families include at no extra cost. Pick the family, then check that the choice still holds after a few months of real traffic.

## 143: How do you lower the cost of GPU instances?

Use the cheapest GPU type that meets the speed target. Batch the work to keep the GPU busy, and share one GPU between several small models when the platform supports it. Run training on Spot with checkpoints, and run inference on On-Demand or a commitment, depending on the traffic. Shut down idle GPU instances fast, because they are the most expensive instances in most accounts.

## 144: How do Savings Plans and Spot pricing interact?

Savings Plans do not apply to Spot Instances. Spot has its own low price, and a commitment discount does not add to it. So Spot usage is never covered by a commitment, and it does not count toward your coverage. Plan the commitment only for the steady On-Demand and covered usage, and count the Spot usage separately in your forecast.

## 145: How do you run CI runners on Spot without breaking builds?

Use an auto-scaling runner pool that starts a runner for each job, and takes it down after the job ends. Mark jobs that can be retried, and send the rest to On-Demand runners. Store caches in S3 or a shared cache service, so a new runner does not start cold. Set a time limit on each job, and watch the number of retried jobs to tune the mix.

## 146: How do you tune Lambda concurrency limits for cost and throttling?

Reserved concurrency caps a function, which protects shared resources and limits the cost of a runaway loop. Set it at a level that the downstream system can handle. Too low a limit causes throttling, and retries add cost and delay. Track the throttle metric, the duration and the number of concurrent executions to find the right value.

## 147: How do you check that a rightsizing change did not hurt latency?

Compare p95 and p99 latency, error rate and saturation signals, such as queue depth or CPU steal, before and after the change. Use the same traffic window, or a replay of recorded traffic, so the comparison is fair. Roll out the change in a canary group and watch it for a full daily peak. Keep an automatic rollback when latency crosses a set limit.

## 148: Scenario: your cloud bill doubled after a release. How do you investigate?

First check whether the bill increase matches a traffic increase, using the cost per unit metric. If it does not, group the cost by service and usage type to find the line that changed. Compare the day before the release with the day after, and look at data transfer, NAT bytes, log ingestion and request counts, since these often jump after a code change. Roll back the release if the cause is clear and the change is recent, then fix the root cause and add an anomaly alert for the next time.

## 149: Scenario: the business wants a 40 percent cut in RDS spend. What is your plan?

Start with an inventory of every database, its instance class, its storage, its backup retention and its read and write rate. Remove the databases that nobody uses, and move dev and test databases to smaller sizes with off-hours schedules. Right-size the production instances using a month of metrics, and test each change in staging. Buy a commitment for the steady baseline, and check the backup and snapshot retention. Track the savings each week, and report the cost per unit of work, so the cut does not hide a growing load problem.

## 150: Scenario: design cost controls for a startup with unpredictable traffic.

Use a separate account for each environment, and set a budget and an anomaly alert on each one. Use serverless or container services that scale to near zero, so idle cost stays low. Buy no long commitments until the baseline is clear, and use Compute Savings Plans when they are. Tag every resource from day one, and review the top cost drivers each week. Set service quotas and rate limits, so a sudden traffic spike or a bug cannot create an unlimited bill.
