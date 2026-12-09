# AWS Cost Optimization Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about cutting AWS spend: 50 easy, 50 moderate and 50 advanced. The answers cover Cost Explorer, Data Exports (CUR 2.0), Budgets, Savings Plans, Reserved Instances, Spot, Graviton, Compute Optimizer, S3 storage classes, data transfer, NAT Gateway and VPC endpoints, and the cost levers for Lambda, DynamoDB, RDS and Aurora. Code uses the AWS SDK for JavaScript v3 on Node.js or the AWS CLI. Prices differ by Region and change over time, so check the AWS pricing pages before you commit to a decision.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AWS cost optimization?](#1-what-is-aws-cost-optimization)
- [2: What is rightsizing?](#2-what-is-rightsizing)
- [3: What is On-Demand pricing, and when is it the wrong choice?](#3-what-is-on-demand-pricing-and-when-is-it-the-wrong-choice)
- [4: What does AWS Compute Optimizer do?](#4-what-does-aws-compute-optimizer-do)
- [5: What is AWS Cost Optimization Hub?](#5-what-is-aws-cost-optimization-hub)
- [6: What is a Savings Plan?](#6-what-is-a-savings-plan)
- [7: What is the difference between a Compute Savings Plan and an EC2 Instance Savings Plan?](#7-what-is-the-difference-between-a-compute-savings-plan-and-an-ec2-instance-savings-plan)
- [8: What is a Reserved Instance, and how does it differ from a Savings Plan?](#8-what-is-a-reserved-instance-and-how-does-it-differ-from-a-savings-plan)
- [9: What is a Spot Instance, and how much can it save?](#9-what-is-a-spot-instance-and-how-much-can-it-save)
- [10: How much warning do you get before AWS stops a Spot Instance?](#10-how-much-warning-do-you-get-before-aws-stops-a-spot-instance)
- [11: How does an application check for a Spot interruption notice?](#11-how-does-an-application-check-for-a-spot-interruption-notice)
- [12: What are the S3 storage classes?](#12-what-are-the-s3-storage-classes)
- [13: What is S3 Intelligent-Tiering?](#13-what-is-s3-intelligent-tiering)
- [14: What is an S3 lifecycle rule?](#14-what-is-an-s3-lifecycle-rule)
- [15: What is data transfer cost?](#15-what-is-data-transfer-cost)
- [16: Why does a NAT Gateway cost so much?](#16-why-does-a-nat-gateway-cost-so-much)
- [17: What is a gateway VPC endpoint, and why does it save money?](#17-what-is-a-gateway-vpc-endpoint-and-why-does-it-save-money)
- [18: What are cost allocation tags?](#18-what-are-cost-allocation-tags)
- [19: Why do tags need to be activated before they show up in billing reports?](#19-why-do-tags-need-to-be-activated-before-they-show-up-in-billing-reports)
- [20: What is AWS Cost Explorer used for?](#20-what-is-aws-cost-explorer-used-for)
- [21: What is an AWS Budget, and why set one?](#21-what-is-an-aws-budget-and-why-set-one)
- [22: What is AWS Cost Anomaly Detection?](#22-what-is-aws-cost-anomaly-detection)
- [23: What is autoscaling, and how does it reduce cost?](#23-what-is-autoscaling-and-how-does-it-reduce-cost)
- [24: What is the cost difference between horizontal and vertical scaling?](#24-what-is-the-cost-difference-between-horizontal-and-vertical-scaling)
- [25: What is a target tracking scaling policy?](#25-what-is-a-target-tracking-scaling-policy)
- [26: What is scheduled scaling?](#26-what-is-scheduled-scaling)
- [27: Why do unattached EBS volumes cost money?](#27-why-do-unattached-ebs-volumes-cost-money)
- [28: How does AWS charge for public IPv4 addresses?](#28-how-does-aws-charge-for-public-ipv4-addresses)
- [29: What is the difference between gp2 and gp3 EBS volumes?](#29-what-is-the-difference-between-gp2-and-gp3-ebs-volumes)
- [30: What is AWS Graviton?](#30-what-is-aws-graviton)
- [31: What is the AWS Pricing Calculator?](#31-what-is-the-aws-pricing-calculator)
- [32: How does Lambda pricing work?](#32-how-does-lambda-pricing-work)
- [33: How does DynamoDB pricing work?](#33-how-does-dynamodb-pricing-work)
- [34: What does DynamoDB on-demand mode cost compared with provisioned mode?](#34-what-does-dynamodb-on-demand-mode-cost-compared-with-provisioned-mode)
- [35: What happens to an RDS instance that you stop?](#35-what-happens-to-an-rds-instance-that-you-stop)
- [36: What happens to the bill when you stop an EC2 instance?](#36-what-happens-to-the-bill-when-you-stop-an-ec2-instance)
- [37: What does CloudWatch Logs cost?](#37-what-does-cloudwatch-logs-cost)
- [38: How do you set a retention period on a CloudWatch log group?](#38-how-do-you-set-a-retention-period-on-a-cloudwatch-log-group)
- [39: What is consolidated billing?](#39-what-is-consolidated-billing)
- [40: Why use multiple AWS accounts for cost management?](#40-why-use-multiple-aws-accounts-for-cost-management)
- [41: What is the AWS Free Tier, and does it affect cost optimization?](#41-what-is-the-aws-free-tier-and-does-it-affect-cost-optimization)
- [42: What is an AWS Cost and Usage Report?](#42-what-is-an-aws-cost-and-usage-report)
- [43: What are unblended, blended and amortized costs?](#43-what-are-unblended-blended-and-amortized-costs)
- [44: What is an S3 Standard-IA minimum storage charge?](#44-what-is-an-s3-standard-ia-minimum-storage-charge)
- [45: What is S3 Glacier Instant Retrieval?](#45-what-is-s3-glacier-instant-retrieval)
- [46: What does an idle load balancer cost?](#46-what-does-an-idle-load-balancer-cost)
- [47: How is EC2 billed?](#47-how-is-ec2-billed)
- [48: How are EBS snapshots billed?](#48-how-are-ebs-snapshots-billed)
- [49: What is the AWS Billing and Cost Management console?](#49-what-is-the-aws-billing-and-cost-management-console)
- [50: What is FinOps?](#50-what-is-finops)

### Moderate Questions (51-100)

- [51: How do you pull daily spend grouped by a tag with the Cost Explorer API?](#51-how-do-you-pull-daily-spend-grouped-by-a-tag-with-the-cost-explorer-api)
- [52: Why does a Cost Explorer query return an empty result for a new tag?](#52-why-does-a-cost-explorer-query-return-an-empty-result-for-a-new-tag)
- [53: What is the difference between Cost Explorer and Data Exports?](#53-what-is-the-difference-between-cost-explorer-and-data-exports)
- [54: How does Data Exports replace the legacy Cost and Usage Report?](#54-how-does-data-exports-replace-the-legacy-cost-and-usage-report)
- [55: How do you create a CUR 2.0 export?](#55-how-do-you-create-a-cur-20-export)
- [56: How do you query a CUR 2.0 export with Athena?](#56-how-do-you-query-a-cur-20-export-with-athena)
- [57: How does Athena pricing affect CUR analysis?](#57-how-does-athena-pricing-affect-cur-analysis)
- [58: How do you create a monthly cost budget with the SDK?](#58-how-do-you-create-a-monthly-cost-budget-with-the-sdk)
- [59: What are budget actions, and when do you use them?](#59-what-are-budget-actions-and-when-do-you-use-them)
- [60: How do Savings Plans get applied to your usage?](#60-how-do-savings-plans-get-applied-to-your-usage)
- [61: How do you check Savings Plans coverage and utilization with the API?](#61-how-do-you-check-savings-plans-coverage-and-utilization-with-the-api)
- [62: How do you size a Savings Plan commitment?](#62-how-do-you-size-a-savings-plan-commitment)
- [63: What are Convertible Reserved Instances, and how do they compare with Savings Plans?](#63-what-are-convertible-reserved-instances-and-how-do-they-compare-with-savings-plans)
- [64: How do you sell or exchange a Reserved Instance?](#64-how-do-you-sell-or-exchange-a-reserved-instance)
- [65: How does a Spot request in an Auto Scaling group work?](#65-how-does-a-spot-request-in-an-auto-scaling-group-work)
- [66: Which Spot allocation strategy should you use?](#66-which-spot-allocation-strategy-should-you-use)
- [67: What is Spot instance diversification?](#67-what-is-spot-instance-diversification)
- [68: How do you write an S3 lifecycle configuration with the SDK?](#68-how-do-you-write-an-s3-lifecycle-configuration-with-the-sdk)
- [69: Why does S3 Intelligent-Tiering skip small objects?](#69-why-does-s3-intelligent-tiering-skip-small-objects)
- [70: When is S3 Standard-IA a bad choice?](#70-when-is-s3-standard-ia-a-bad-choice)
- [71: How do you stop incomplete multipart uploads from costing money?](#71-how-do-you-stop-incomplete-multipart-uploads-from-costing-money)
- [72: What does S3 versioning cost, and how do you control it?](#72-what-does-s3-versioning-cost-and-how-do-you-control-it)
- [73: What is S3 Requester Pays?](#73-what-is-s3-requester-pays)
- [74: How much does cross-AZ data transfer cost?](#74-how-much-does-cross-az-data-transfer-cost)
- [75: How does cross-Region data transfer cost work?](#75-how-does-cross-region-data-transfer-cost-work)
- [76: Is serving files from S3 directly cheaper than serving them through CloudFront?](#76-is-serving-files-from-s3-directly-cheaper-than-serving-them-through-cloudfront)
- [77: How do you reduce NAT Gateway costs?](#77-how-do-you-reduce-nat-gateway-costs)
- [78: How do interface VPC endpoints charge, and when do they pay off?](#78-how-do-interface-vpc-endpoints-charge-and-when-do-they-pay-off)
- [79: How do you move a Lambda function to Graviton?](#79-how-do-you-move-a-lambda-function-to-graviton)
- [80: How do you find the right memory size for a Lambda function?](#80-how-do-you-find-the-right-memory-size-for-a-lambda-function)
- [81: What does Lambda provisioned concurrency cost?](#81-what-does-lambda-provisioned-concurrency-cost)
- [82: When should you use the DynamoDB Standard-IA table class?](#82-when-should-you-use-the-dynamodb-standard-ia-table-class)
- [83: How does DynamoDB TTL reduce cost?](#83-how-does-dynamodb-ttl-reduce-cost)
- [84: How do Reserved Instances work for RDS?](#84-how-do-reserved-instances-work-for-rds)
- [85: What is Aurora I/O-Optimized, and when does it save money?](#85-what-is-aurora-io-optimized-and-when-does-it-save-money)
- [86: How does Aurora Serverless v2 reduce cost?](#86-how-does-aurora-serverless-v2-reduce-cost)
- [87: How do you cut RDS storage cost?](#87-how-do-you-cut-rds-storage-cost)
- [88: What reserved options exist for ElastiCache and OpenSearch?](#88-what-reserved-options-exist-for-elasticache-and-opensearch)
- [89: How do you automate EBS snapshot retention?](#89-how-do-you-automate-ebs-snapshot-retention)
- [90: How do you enforce tags on new resources?](#90-how-do-you-enforce-tags-on-new-resources)
- [91: How do you find untagged resources?](#91-how-do-you-find-untagged-resources)
- [92: What is a cost allocation tag backfill?](#92-what-is-a-cost-allocation-tag-backfill)
- [93: What is split cost allocation for containers?](#93-what-is-split-cost-allocation-for-containers)
- [94: How is EKS priced?](#94-how-is-eks-priced)
- [95: When is Fargate cheaper than EC2 for containers?](#95-when-is-fargate-cheaper-than-ec2-for-containers)
- [96: How do you run ECS tasks on Spot?](#96-how-do-you-run-ecs-tasks-on-spot)
- [97: What does Compute Optimizer recommend for Auto Scaling groups?](#97-what-does-compute-optimizer-recommend-for-auto-scaling-groups)
- [98: How do you find idle resources across accounts?](#98-how-do-you-find-idle-resources-across-accounts)
- [99: What drives the cost of an Application Load Balancer?](#99-what-drives-the-cost-of-an-application-load-balancer)
- [100: How do you lower CloudWatch Logs cost without losing data?](#100-how-do-you-lower-cloudwatch-logs-cost-without-losing-data)

### Advanced Questions (101-150)

- [101: How do you build a Savings Plan portfolio that balances savings and risk?](#101-how-do-you-build-a-savings-plan-portfolio-that-balances-savings-and-risk)
- [102: How do Savings Plans work across an AWS Organization?](#102-how-do-savings-plans-work-across-an-aws-organization)
- [103: How does instance size flexibility work with Reserved Instances?](#103-how-does-instance-size-flexibility-work-with-reserved-instances)
- [104: How do you compute the break-even point for a commitment?](#104-how-do-you-compute-the-break-even-point-for-a-commitment)
- [105: How do you use Spot safely across many instance types?](#105-how-do-you-use-spot-safely-across-many-instance-types)
- [106: How do you run stateful workloads on Spot?](#106-how-do-you-run-stateful-workloads-on-spot)
- [107: How do you build a Spot-aware worker in Node.js?](#107-how-do-you-build-a-spot-aware-worker-in-nodejs)
- [108: How do you plan a migration to Graviton?](#108-how-do-you-plan-a-migration-to-graviton)
- [109: How does Compute Optimizer decide what to recommend?](#109-how-does-compute-optimizer-decide-what-to-recommend)
- [110: How do you use Cost Optimization Hub across an organization?](#110-how-do-you-use-cost-optimization-hub-across-an-organization)
- [111: What is the structure of a CUR 2.0 table?](#111-what-is-the-structure-of-a-cur-20-table)
- [112: How do you reduce Athena cost for CUR queries?](#112-how-do-you-reduce-athena-cost-for-cur-queries)
- [113: How do you calculate unit cost for a product?](#113-how-do-you-calculate-unit-cost-for-a-product)
- [114: How do you allocate shared Kubernetes costs?](#114-how-do-you-allocate-shared-kubernetes-costs)
- [115: How do you choose between showback and chargeback?](#115-how-do-you-choose-between-showback-and-chargeback)
- [116: Why do you need amortized cost for commitment reports?](#116-why-do-you-need-amortized-cost-for-commitment-reports)
- [117: How do you tune Cost Anomaly Detection to reduce false alarms?](#117-how-do-you-tune-cost-anomaly-detection-to-reduce-false-alarms)
- [118: How do you stop spending in a sandbox account automatically?](#118-how-do-you-stop-spending-in-a-sandbox-account-automatically)
- [119: How do you control egress costs for a public API?](#119-how-do-you-control-egress-costs-for-a-public-api)
- [120: How do PrivateLink, NAT, peering and Transit Gateway compare on cost?](#120-how-do-privatelink-nat-peering-and-transit-gateway-compare-on-cost)
- [121: Does IPv6 reduce cost compared with IPv4?](#121-does-ipv6-reduce-cost-compared-with-ipv4)
- [122: How do S3 request costs add up, and how do you reduce them?](#122-how-do-s3-request-costs-add-up-and-how-do-you-reduce-them)
- [123: When does S3 Express One Zone make sense?](#123-when-does-s3-express-one-zone-make-sense)
- [124: What hidden costs come with S3 lifecycle transitions?](#124-what-hidden-costs-come-with-s3-lifecycle-transitions)
- [125: How do you use S3 Storage Lens to find cost issues?](#125-how-do-you-use-s3-storage-lens-to-find-cost-issues)
- [126: How do you control DynamoDB cost when the table grows?](#126-how-do-you-control-dynamodb-cost-when-the-table-grows)
- [127: What does a DynamoDB global table cost?](#127-what-does-a-dynamodb-global-table-cost)
- [128: What does Aurora Global Database cost?](#128-what-does-aurora-global-database-cost)
- [129: When does RDS Proxy save money?](#129-when-does-rds-proxy-save-money)
- [130: How do you control Lambda cost during bursts?](#130-how-do-you-control-lambda-cost-during-bursts)
- [131: How do you rightsize ECS or Fargate tasks?](#131-how-do-you-rightsize-ecs-or-fargate-tasks)
- [132: How do you cut EKS cost at the node level?](#132-how-do-you-cut-eks-cost-at-the-node-level)
- [133: How does Karpenter reduce cost?](#133-how-does-karpenter-reduce-cost)
- [134: How do you turn off non-production environments on a schedule?](#134-how-do-you-turn-off-non-production-environments-on-a-schedule)
- [135: How do warm pools change Auto Scaling cost?](#135-how-do-warm-pools-change-auto-scaling-cost)
- [136: Does a cache layer reduce ALB cost?](#136-does-a-cache-layer-reduce-alb-cost)
- [137: What drives CloudWatch metrics and observability cost?](#137-what-drives-cloudwatch-metrics-and-observability-cost)
- [138: How do you find the source of unexpected NAT Gateway data processing?](#138-how-do-you-find-the-source-of-unexpected-nat-gateway-data-processing)
- [139: How is Direct Connect data transfer billed?](#139-how-is-direct-connect-data-transfer-billed)
- [140: What is an EC2 Capacity Block, and when is it worth using?](#140-what-is-an-ec2-capacity-block-and-when-is-it-worth-using)
- [141: How do you control SageMaker or Bedrock cost?](#141-how-do-you-control-sagemaker-or-bedrock-cost)
- [142: How do you cut AWS Backup cost?](#142-how-do-you-cut-aws-backup-cost)
- [143: When does gp3 or io2 EBS make sense for high IOPS?](#143-when-does-gp3-or-io2-ebs-make-sense-for-high-iops)
- [144: How do Step Functions Standard and Express workflows differ in cost?](#144-how-do-step-functions-standard-and-express-workflows-differ-in-cost)
- [145: How do you lower messaging costs in SQS, SNS and EventBridge?](#145-how-do-you-lower-messaging-costs-in-sqs-sns-and-eventbridge)
- [146: How do you set up a FinOps operating model?](#146-how-do-you-set-up-a-finops-operating-model)
- [147: How do you enforce cost guardrails across many accounts?](#147-how-do-you-enforce-cost-guardrails-across-many-accounts)
- [148: A bill jumped 40% this month. How do you investigate?](#148-a-bill-jumped-40-this-month-how-do-you-investigate)
- [149: How would you bring a $200,000 monthly bill down by 25%?](#149-how-would-you-bring-a-200000-monthly-bill-down-by-25)
- [150: When should you refactor an architecture to cut cost, and when should you buy a commitment?](#150-when-should-you-refactor-an-architecture-to-cut-cost-and-when-should-you-buy-a-commitment)

---

# Easy Questions (1-50)

## 1: What is AWS cost optimization?

AWS cost optimization is the work of paying only for the capacity you need, at the lowest price that still meets performance and reliability goals. It covers four areas: right-sizing resources, choosing the right pricing model, removing waste such as idle resources, and making costs visible to the teams that create them. Most teams do it as a regular habit, not a one-time project.

## 2: What is rightsizing?

Rightsizing means matching the size of a resource to the load it actually handles. A database that uses 10% of its CPU and memory can move to a smaller instance class. AWS Compute Optimizer and Cost Optimization Hub both list rightsizing candidates for EC2, Auto Scaling groups, Lambda, EBS and other services.

## 3: What is On-Demand pricing, and when is it the wrong choice?

On-Demand pricing charges by the second or hour, or by request, with no commitment. It is the right choice for short-lived, unpredictable or new workloads. For steady workloads that run all month, On-Demand usually costs far more than a Savings Plan or a Reserved Instance for the same capacity.

## 4: What does AWS Compute Optimizer do?

AWS Compute Optimizer analyzes CloudWatch metrics for EC2 instances, Auto Scaling groups, EBS volumes, Lambda functions, ECS on Fargate and some other resources. It then recommends a different instance type, volume type or memory size, and it shows estimated monthly savings and performance risk. The service has no separate charge, but some features, such as enhanced infrastructure metrics, are billed.

## 5: What is AWS Cost Optimization Hub?

Cost Optimization Hub is a console feature in AWS Billing and Cost Management that collects savings recommendations in one place. It draws on Compute Optimizer and other sources to list rightsizing, idle resource and commitment opportunities across accounts and Regions. You turn it on once, and an organization's management account can view recommendations for all member accounts.

## 6: What is a Savings Plan?

A Savings Plan is a commitment to spend a fixed hourly amount on compute for one or three years. In return, AWS gives a lower rate on usage that matches the commitment. Usage above the commitment is billed at On-Demand rates, so a Savings Plan only pays off when your steady usage is at least as large as the amount you commit.

## 7: What is the difference between a Compute Savings Plan and an EC2 Instance Savings Plan?

A Compute Savings Plan applies to EC2, Fargate and Lambda usage, in any Region, family, size, operating system or tenancy. An EC2 Instance Savings Plan is tied to one instance family in one Region, but it allows any size, operating system and tenancy within that family. The Compute plan is more flexible and gives a smaller discount, and the EC2 Instance plan gives a larger discount in exchange for less flexibility.

## 8: What is a Reserved Instance, and how does it differ from a Savings Plan?

A Reserved Instance is a billing discount for a specific resource configuration, such as an EC2 instance type in a Region, or an RDS, ElastiCache, OpenSearch or Redshift capacity reservation. A Savings Plan commits to a dollar amount per hour instead of a configuration. Savings Plans are simpler to manage for compute, and Reserved Instances are still needed for database and cache services that Savings Plans do not cover.

## 9: What is a Spot Instance, and how much can it save?

A Spot Instance is spare EC2 capacity that AWS sells at a discount, often up to 90% below On-Demand, with the price changing over time. AWS can reclaim the instance when it needs the capacity. Spot suits fault-tolerant, stateless or checkpointed work, such as batch jobs, CI runners, data processing and worker fleets.

## 10: How much warning do you get before AWS stops a Spot Instance?

AWS sends a two-minute interruption notice before it stops, hibernates or terminates a Spot Instance. The notice appears in the instance metadata, and an EventBridge event is also emitted. You can also receive an earlier rebalance recommendation signal, but it is only a hint that the instance is at elevated risk, not a guaranteed interruption.

## 11: How does an application check for a Spot interruption notice?

The application polls the instance metadata service at `/latest/meta-data/spot/instance-action`. The path returns 404 until a notice exists. With IMDSv2, the call needs a session token first. This Node.js 18+ example checks for a notice:

```js
const base = "http://169.254.169.254/latest";

async function getToken() {
  const res = await fetch(`${base}/api/token`, {
    method: "PUT",
    headers: { "X-aws-ec2-metadata-token-ttl-seconds": "21600" },
  });
  return res.text();
}

async function spotNotice() {
  const token = await getToken();
  const res = await fetch(`${base}/meta-data/spot/instance-action`, {
    headers: { "X-aws-ec2-metadata-token": token },
  });
  if (res.status === 404) return null; // no interruption scheduled
  return res.json(); // { action, time }
}
```

## 12: What are the S3 storage classes?

S3 has several storage classes with different storage prices, retrieval fees and minimum storage durations. The main ones are S3 Standard, S3 Intelligent-Tiering, S3 Standard-IA, S3 One Zone-IA, S3 Glacier Instant Retrieval, S3 Glacier Flexible Retrieval and S3 Glacier Deep Archive. Colder classes cost less to store but charge more to read, and they have longer minimum durations and retrieval times.

## 13: What is S3 Intelligent-Tiering?

S3 Intelligent-Tiering moves each object between access tiers based on how often it is read. Objects that are not read for 30 days move to the Infrequent Access tier, and the Archive Instant Access tier starts after 90 days without access. It charges a small monthly monitoring and automation fee per object, and it does not charge retrieval fees for moving between tiers. Objects under 128 KB are always billed at the Frequent Access rate and are not monitored.

## 14: What is an S3 lifecycle rule?

A lifecycle rule is a bucket configuration that moves or deletes objects after a set number of days. You can use it to transition objects to a colder storage class, expire old objects, delete old versions and stop incomplete multipart uploads. Lifecycle rules run automatically, so they are one of the cheapest ways to cut S3 storage cost.

## 15: What is data transfer cost?

Data transfer cost is the charge for moving bytes between AWS and the internet, between Regions, between Availability Zones, or through a service that charges per gigabyte processed. Inbound traffic from the internet is free. Outbound traffic to the internet is charged per GB and drops in price at higher volume tiers. Data transfer often becomes a surprise line item because it does not look like compute or storage.

## 16: Why does a NAT Gateway cost so much?

A NAT Gateway charges an hourly fee for each Availability Zone where it runs, and it also charges per gigabyte of data it processes. Both charges apply even to traffic that stays in the same AZ, so a busy private subnet can produce a large bill. In us-east-1 the rates were around $0.045 per hour and $0.045 per GB at the time of writing, but check the current pricing page for your Region.

## 17: What is a gateway VPC endpoint, and why does it save money?

A gateway VPC endpoint gives private subnets a route to Amazon S3 or DynamoDB without going through a NAT Gateway or internet gateway. Gateway endpoints have no hourly charge and no per-GB processing charge. For workloads that read or write large amounts of S3 or DynamoDB data, adding a gateway endpoint can remove a large part of the NAT Gateway bill.

## 18: What are cost allocation tags?

Cost allocation tags are user-defined or AWS-generated tags that you activate in the Billing console so they appear in cost reports. You might tag resources with `team`, `env` or `cost-center`. Cost Explorer and Data Exports can then group and filter spend by those values. A tag only helps for costs incurred after it is applied, and it must be activated before it appears in billing data.

## 19: Why do tags need to be activated before they show up in billing reports?

Tags on a resource do not automatically appear in billing data. You must activate each tag key under Cost allocation tags in the Billing and Cost Management console, and AWS Organizations management accounts can do this for the whole organization. Activation takes up to a day to show up in data. Cost Explorer can backfill up to 12 months of history for a tag you activate, but only for the days that already have data.

## 20: What is AWS Cost Explorer used for?

Cost Explorer is the console and API for viewing and analyzing your spend over time. You can filter and group by service, account, Region, usage type or tag, and you can view daily or monthly data. It also shows Savings Plans and Reserved Instance coverage and utilization, and it includes a forecast for the next 12 months. The Cost Explorer API charges a small fee per paginated request.

## 21: What is an AWS Budget, and why set one?

An AWS Budget tracks spend or usage against a limit you choose and sends alerts when actual or forecasted spend crosses a threshold. Alerts go to email or to an Amazon SNS topic. Budgets can also run budget actions, such as applying an IAM policy or stopping EC2 and RDS instances when the threshold is reached. A budget is a warning system, so it does not stop spend by itself unless you attach an action.

## 22: What is AWS Cost Anomaly Detection?

Cost Anomaly Detection uses machine learning to find unusual spending patterns and sends alerts when it finds one. You create monitors by service, linked account, cost category or cost allocation tag, and you can receive alerts for daily or individual anomalies. The feature has no charge for the basic service, and it helps you find a sudden jump, such as a NAT Gateway data spike, before the monthly bill arrives.

## 23: What is autoscaling, and how does it reduce cost?

Autoscaling adds capacity when demand rises and removes it when demand falls. Instead of paying for a fleet sized for the peak, you pay for the capacity you need at each point in time. Auto Scaling groups, ECS service autoscaling, DynamoDB auto scaling and Aurora Serverless all follow this pattern, and each one needs a sensible minimum and maximum size to control cost.

## 24: What is the cost difference between horizontal and vertical scaling?

Horizontal scaling adds more instances of the same size, and vertical scaling uses a bigger instance. Horizontal scaling usually costs less at scale, because you can add and remove small units to match demand and use cheaper Spot or smaller instances. Vertical scaling has a ceiling on instance size and often costs more per unit of work, but it can suit databases and single-writer systems that do not scale out easily.

## 25: What is a target tracking scaling policy?

A target tracking scaling policy keeps a metric near a target value, such as 50% average CPU or a set number of requests per target. The Auto Scaling group adds or removes instances to hold the metric at that level. It is the simplest scaling policy to tune, and it avoids much of the wasted capacity that comes from manual step scaling rules.

## 26: What is scheduled scaling?

Scheduled scaling changes the minimum, maximum or desired capacity at fixed times, such as scaling down a staging fleet on weekends. It suits predictable patterns, like a business-hours app or a nightly batch window. Combine scheduled scaling with target tracking so capacity follows both the calendar and the real load.

## 27: Why do unattached EBS volumes cost money?

An EBS volume is billed for its provisioned size for as long as it exists, whether or not an instance uses it. A volume detached from a terminated instance keeps costing money until you delete it. You can list unattached volumes with the AWS CLI and check them before you remove anything.

```bash
aws ec2 describe-volumes \
  --filters Name=status,Values=available \
  --query "Volumes[].{id:VolumeId,sizeGiB:Size,type:VolumeType}" \
  --output table
```

## 28: How does AWS charge for public IPv4 addresses?

AWS charges an hourly fee for every public IPv4 address, whether it is attached to a running instance or not. This charge began in February 2024 and applies to Elastic IPs, public addresses on EC2 instances, load balancers and NAT Gateways. Unused Elastic IPs are the easiest to remove, and private addressing, IPv6 and fewer public endpoints reduce the bill.

## 29: What is the difference between gp2 and gp3 EBS volumes?

gp3 is the newer general purpose SSD volume type. It costs about 20% less per GB than gp2, and it includes a baseline of 3,000 IOPS and 125 MiB/s that you do not pay extra for. gp2 ties IOPS to volume size, so a larger gp2 volume is often bought only for its performance. Moving from gp2 to gp3 is a common, low-risk saving.

## 30: What is AWS Graviton?

Graviton is AWS's family of Arm-based processors, used in EC2 instances with names that end in a "g," such as `c7g` or `m8g`. Graviton instances usually cost less per hour than comparable x86 instances, and AWS claims they deliver better price-performance. Most Linux workloads run on Graviton with little or no code change, but container images and native binaries need an arm64 build.

## 31: What is the AWS Pricing Calculator?

The AWS Pricing Calculator is a web tool where you describe the services and settings you plan to use and get a monthly and yearly estimate. It is useful before you build, to compare designs or Regions. It gives estimates only, so real bills depend on actual usage, data transfer and discounts.

## 32: How does Lambda pricing work?

Lambda charges for requests and for compute duration. Duration is billed in GB-seconds, which is the allocated memory in GB times the run time in seconds, and the rate is per millisecond of execution. The price per request is small, so most cost comes from duration. Lambda also offers a lower price for arm64 (Graviton2) functions.

## 33: How does DynamoDB pricing work?

DynamoDB has two capacity modes. On-demand charges per read and write request, and provisioned mode charges per hour for read and write capacity units you reserve. You also pay for storage per GB-month and for any optional features, such as point-in-time recovery, global tables or streams. Provisioned mode with auto scaling is often cheaper for steady traffic.

## 34: What does DynamoDB on-demand mode cost compared with provisioned mode?

On-demand mode has no capacity planning and costs more per request than provisioned mode at the same steady load. It suits spiky, unpredictable or new tables. A table with steady traffic that runs close to its provisioned capacity usually costs less in provisioned mode with auto scaling.

## 35: What happens to an RDS instance that you stop?

When you stop an RDS DB instance, AWS stops charging for instance hours but keeps charging for storage, backups and snapshots. AWS automatically starts a stopped instance again after seven days so it stays current with maintenance. If you want the database off for longer, take a snapshot, delete the instance and restore it later.

## 36: What happens to the bill when you stop an EC2 instance?

Stopping an EC2 instance stops the per-second instance charge, but the attached EBS volumes keep billing for storage. An Elastic IP that is not attached to a running instance is also charged. Terminating the instance removes the root volume if it is set to delete on termination, so check that setting for volumes you want to keep.

## 37: What does CloudWatch Logs cost?

CloudWatch Logs charges for log ingestion per GB, for storage per GB-month and for queries made with Logs Insights. A log group created with no retention setting keeps logs forever and keeps charging for storage. Setting a retention period, such as 30 days, is one of the simplest ways to cap log cost.

## 38: How do you set a retention period on a CloudWatch log group?

Set the retention on each log group, either in the console or with the AWS CLI. The next command keeps logs for 30 days in one log group:

```bash
aws logs put-retention-policy \
  --log-group-name /aws/lambda/checkout-api \
  --retention-in-days 30
```

## 39: What is consolidated billing?

Consolidated billing is an AWS Organizations feature that combines usage from all member accounts into one bill paid by the management account. Volume discounts, such as S3 and data transfer tiers, are applied across the organization. Savings Plans and Reserved Instances can also be shared across accounts, which makes them more likely to be used fully.

## 40: Why use multiple AWS accounts for cost management?

Separate accounts for each application, team or environment make costs easy to attribute without relying only on tags. Account boundaries also stop one team from using another team's budget by accident. AWS Organizations lets you group accounts into organizational units and apply guardrails, such as service control policies, across them.

## 41: What is the AWS Free Tier, and does it affect cost optimization?

The AWS Free Tier gives limited free usage for many services, in the form of always-free limits, a 12-month free period for new accounts, and short-term trials. It helps you learn and build small projects, but it can hide costs that appear once you go past the limits. Read the Free Tier usage page regularly and set budgets so you notice when you leave the free range.

## 42: What is an AWS Cost and Usage Report?

The Cost and Usage Report is the most detailed billing dataset AWS produces. It has one row per line item, such as each hour of usage per resource, and it is delivered to an S3 bucket in CSV or Parquet format. Teams query it with Athena or load it into a data warehouse. AWS now manages the CUR 2.0 format through Data Exports, which is covered in later questions.

## 43: What are unblended, blended and amortized costs?

Unblended cost is the cost of each usage line at its actual rate. Blended cost averages the rates of all usage in an organization, and amortized cost spreads upfront Reserved Instance and Savings Plan fees across the months they cover. Amortized cost is usually the best view for teams that want to see the real monthly cost of commitments.

## 44: What is an S3 Standard-IA minimum storage charge?

S3 Standard-IA charges a 30-day minimum storage duration, so objects deleted or moved before 30 days still pay for 30 days. It also charges a minimum billable object size of 128 KB. Storing many small objects in Standard-IA can cost more than keeping them in S3 Standard, so check object sizes before you move a prefix there.

## 45: What is S3 Glacier Instant Retrieval?

S3 Glacier Instant Retrieval is an archive class for data read about once a quarter that still needs millisecond access. It has a lower storage price than Standard-IA and a 90-day minimum storage duration. Retrieval costs more per GB than Standard-IA, so it fits data that is rarely accessed.

## 46: What does an idle load balancer cost?

An Application Load Balancer or Network Load Balancer charges an hourly fee even when it receives no traffic. It also charges for load balancer capacity units, which depend on traffic. A load balancer left behind after a deployment keeps charging, so list load balancers regularly and remove the ones with no targets.

## 47: How is EC2 billed?

EC2 instances are billed per second with a 60-second minimum for Linux, and Windows and some other operating systems have their own rules. Pricing also depends on instance type, Region, purchase option and any Savings Plan or Reserved Instance discount. Stopping an instance ends the instance charge but not the storage charge.

## 48: How are EBS snapshots billed?

EBS snapshots are incremental, so each snapshot stores only the blocks that changed since the previous one. You pay per GB-month of the data stored in the snapshot, and deleting an older snapshot does not always free space that a newer snapshot still needs. Snapshots can also move to the archive tier at a lower price, with a longer restore time.

## 49: What is the AWS Billing and Cost Management console?

The Billing and Cost Management console is where you view invoices, payment methods, cost allocation tags, Savings Plans and Reserved Instance inventory, Cost Explorer, Budgets and Cost Optimization Hub. Access to billing data is controlled through IAM and separate billing permissions. Management accounts see consolidated data for the whole organization.

## 50: What is FinOps?

FinOps is an operating practice that brings finance, engineering and business teams together to manage cloud spend. Its main steps are to inform by making costs visible, optimize by acting on savings, and operate by setting targets and reviewing them. Teams usually track unit costs, such as cost per order or cost per active user, so spend changes can be judged against business growth.

# Moderate Questions (51-100)

## 51: How do you pull daily spend grouped by a tag with the Cost Explorer API?

Use `GetCostAndUsage` with daily granularity and a `TAG` group-by. The tag key must already be activated as a cost allocation tag. Cost Explorer's API endpoint is in us-east-1, so create the client in that Region even if your resources are elsewhere.

```js
import {
  CostExplorerClient,
  GetCostAndUsageCommand,
} from "@aws-sdk/client-cost-explorer";

const ce = new CostExplorerClient({ region: "us-east-1" });

const res = await ce.send(
  new GetCostAndUsageCommand({
    TimePeriod: { Start: "2026-11-01", End: "2026-12-01" },
    Granularity: "DAILY",
    Metrics: ["UnblendedCost"],
    GroupBy: [{ Type: "TAG", Key: "team" }],
  }),
);

for (const day of res.ResultsByTime) {
  for (const group of day.Groups) {
    console.log(
      day.TimePeriod.Start,
      group.Keys[0],
      group.Metrics.UnblendedCost.Amount,
    );
  }
}
```

## 52: Why does a Cost Explorer query return an empty result for a new tag?

Cost Explorer only groups by tags that are activated and only for usage after activation, with a delay of up to a day. A tag you just created on resources shows no data until the key is activated in the Billing console and new usage is recorded. The backfill option can fill in earlier months, but only for tags that were already on resources.

## 53: What is the difference between Cost Explorer and Data Exports?

Cost Explorer is an interactive analysis tool with a fixed set of filters and a limited number of groupings. Data Exports writes raw billing data, such as the CUR 2.0 table, to S3 on a schedule, so you can query it with Athena, Redshift or your own pipeline. Use Cost Explorer for quick questions and Data Exports for detailed reports, chargeback and custom dashboards.

## 54: How does Data Exports replace the legacy Cost and Usage Report?

Data Exports is the AWS Billing feature that creates exports of billing datasets. CUR 2.0 is one of its export types, with a fixed set of columns and a table in the AWS Glue catalog that is ready for Athena. The legacy CUR (also called the CUR 1.0 report) is still supported, but AWS directs new work to Data Exports, which can also export cost optimization recommendations and other datasets.

## 55: How do you create a CUR 2.0 export?

Create an export with the `bcm-data-exports` service in the AWS CLI or with the `@aws-sdk/client-bcm-data-exports` package. You name the export, choose the CUR 2.0 table, set time granularity (hourly or daily), pick the S3 bucket and prefix, and set the output format to Parquet. The bucket policy must allow the billing service to write to it, so check that before you create the export.

## 56: How do you query a CUR 2.0 export with Athena?

Point Athena at the Glue table that Data Exports created, and filter on the partition columns, such as the billing period, so Athena reads fewer files. Select only the columns you need. Athena charges per byte scanned, so a query on a single billing month costs far less than a query across all history.

```sql
SELECT
  line_item_product_code,
  resource_tags_user_team,
  SUM(line_item_unblended_cost) AS cost
FROM cur2_table
WHERE billing_period = '2026-11'
GROUP BY 1, 2
ORDER BY cost DESC
LIMIT 20;
```

## 57: How does Athena pricing affect CUR analysis?

Athena charges $5 per TB of data scanned, with a 10 MB minimum per query. Large CUR exports stored as CSV scan far more data than the same export stored as Parquet, because CSV cannot skip columns. Partitioning by month and keeping old exports in colder storage keep query cost predictable.

## 58: How do you create a monthly cost budget with the SDK?

Use `CreateBudgetCommand` from `@aws-sdk/client-budgets`. The budget needs a name, a limit, a time unit and a cost filter. You can attach notifications that send an email or publish to an SNS topic when actual or forecasted spend crosses a threshold. The Budgets API is also served from us-east-1.

```js
import { BudgetsClient, CreateBudgetCommand } from "@aws-sdk/client-budgets";

const budgets = new BudgetsClient({ region: "us-east-1" });

await budgets.send(
  new CreateBudgetCommand({
    AccountId: "123456789012",
    Budget: {
      BudgetName: "monthly-platform",
      BudgetLimit: { Amount: "5000", Unit: "USD" },
      TimeUnit: "MONTHLY",
      BudgetType: "COST",
    },
    NotificationsWithSubscribers: [
      {
        Notification: {
          NotificationType: "ACTUAL",
          ComparisonOperator: "GREATER_THAN",
          Threshold: 80,
          ThresholdType: "PERCENTAGE",
        },
        Subscribers: [
          { SubscriptionType: "EMAIL", Address: "finops@example.com" },
        ],
      },
    ],
  }),
);
```

## 59: What are budget actions, and when do you use them?

A budget action runs a predefined response when a budget threshold is reached. The actions can attach an IAM policy that denies some actions, attach a service control policy in AWS Organizations, or stop EC2 and RDS instances. Use them for non-production accounts where a hard stop is acceptable, and avoid them in production unless you have tested the failure mode.

## 60: How do Savings Plans get applied to your usage?

Savings Plans apply automatically to eligible usage in each hour, without any manual assignment. AWS applies the discount to the usage with the highest discount rate first, within the scope of the plan. Usage covered by a Reserved Instance gets the RI discount first, and the Savings Plan covers what is left over. Any eligible usage beyond the commitment is billed at On-Demand rates.

## 61: How do you check Savings Plans coverage and utilization with the API?

Use `GetSavingsPlansCoverageCommand` to see what share of eligible spend the plans cover, and `GetSavingsPlansUtilizationCommand` to see how much of the commitment is actually used. Low utilization means you committed too much, and low coverage means you could save more. Both calls are part of the Cost Explorer API.

```js
import {
  CostExplorerClient,
  GetSavingsPlansUtilizationCommand,
} from "@aws-sdk/client-cost-explorer";

const ce = new CostExplorerClient({ region: "us-east-1" });

const res = await ce.send(
  new GetSavingsPlansUtilizationCommand({
    TimePeriod: { Start: "2026-11-01", End: "2026-12-01" },
    Granularity: "MONTHLY",
  }),
);

console.log(res.Total.Utilization.UtilizationPercentage);
```

## 62: How do you size a Savings Plan commitment?

Start from the steady-state hourly compute spend, not the peak. Look at the lowest hourly On-Demand-equivalent spend over the last few weeks, and commit to a level that stays under it, so the plan is used nearly every hour. Recommendations in Cost Explorer and Cost Optimization Hub already use this logic, and it is safer to buy in smaller steps than to buy one large plan.

## 63: What are Convertible Reserved Instances, and how do they compare with Savings Plans?

A Convertible Reserved Instance lets you change the instance family, operating system or tenancy during its term, but it gives a smaller discount than a Standard RI. Savings Plans are a more flexible way to cover compute, because they work across families and services. Convertible RIs still matter for database and cache services where Savings Plans do not apply.

## 64: How do you sell or exchange a Reserved Instance?

Standard Reserved Instances can be listed for sale on the Reserved Instance Marketplace, and the seller pays a fee. Convertible RIs can be exchanged for other RIs with a different configuration, as long as the new value is equal or greater. Savings Plans cannot be sold, so commit to them carefully.

## 65: How does a Spot request in an Auto Scaling group work?

An Auto Scaling group can use a mixed instances policy that lists several instance types and sets the share of On-Demand and Spot capacity. Diversifying across instance types gives Spot more capacity pools, which lowers the chance of mass interruption. Set the On-Demand base capacity to the minimum you need for reliability, and let Spot cover the rest.

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name batch-workers \
  --min-size 0 --max-size 40 \
  --vpc-zone-identifier "subnet-aaa,subnet-bbb" \
  --mixed-instances-policy file://mixed-policy.json
```

The `mixed-policy.json` file lists the launch template, several instance types, `OnDemandBaseCapacity` and `SpotAllocationStrategy` settings.

## 66: Which Spot allocation strategy should you use?

Use `price-capacity-optimized` for most workloads. It picks the pools with the most spare capacity while still weighing price, so interruptions are less likely than with the lowest-price strategy. The `lowest-price` strategy is cheapest on paper but often gets interrupted more. The `capacity-optimized` strategy is the other option when price matters less than stability.

## 67: What is Spot instance diversification?

Diversification means asking for several instance types and several Availability Zones, so one capacity pool running out does not take down the whole fleet. Choose families with a similar vCPU and memory profile, so your application runs the same way on each one. Spot Instance Advisor shows the historical interruption rate for each type in a Region.

## 68: How do you write an S3 lifecycle configuration with the SDK?

Use `PutBucketLifecycleConfigurationCommand`. Each rule needs an ID, a status, a filter and any actions. This example moves logs to Glacier Instant Retrieval after 30 days, deletes them after a year, stops incomplete uploads after seven days and expires old versions after 30 days.

```js
import {
  S3Client,
  PutBucketLifecycleConfigurationCommand,
} from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: "eu-central-1" });

await s3.send(
  new PutBucketLifecycleConfigurationCommand({
    Bucket: "app-logs-prod",
    LifecycleConfiguration: {
      Rules: [
        {
          ID: "logs-tiering",
          Status: "Enabled",
          Filter: { Prefix: "logs/" },
          Transitions: [{ Days: 30, StorageClass: "GLACIER_IR" }],
          Expiration: { Days: 365 },
          NoncurrentVersionExpiration: { NoncurrentDays: 30 },
          AbortIncompleteMultipartUpload: { DaysAfterInitiation: 7 },
        },
      ],
    },
  }),
);
```

## 69: Why does S3 Intelligent-Tiering skip small objects?

Each object in Intelligent-Tiering pays a monitoring fee per 1,000 objects, so tiny objects can cost more to monitor than they save. Objects under 128 KB are not monitored and are always stored at the Frequent Access rate. Bundle small files into larger archives if you want them to benefit from tiering.

## 70: When is S3 Standard-IA a bad choice?

Standard-IA is a bad choice when objects are read often, deleted early, or smaller than 128 KB. Retrieval costs per GB, and the 30-day minimum and the 128 KB minimum billable size add cost to small or short-lived objects. For data with an unknown or changing access pattern, Intelligent-Tiering is often the safer choice.

## 71: How do you stop incomplete multipart uploads from costing money?

An interrupted multipart upload leaves its parts in the bucket, and you pay to store them. Add a lifecycle rule with `AbortIncompleteMultipartUpload` to remove those parts after a set number of days. Check the bucket for old uploads with `aws s3api list-multipart-uploads` if you suspect the cost is already there.

## 72: What does S3 versioning cost, and how do you control it?

With versioning on, each overwrite or delete keeps the old object as a noncurrent version, and you pay to store every version. Use a lifecycle rule with `NoncurrentVersionExpiration` to delete old versions after a set number of days, and keep only the number of versions you need. Delete markers can also be cleaned up with `ExpiredObjectDeleteMarker` once no older versions remain.

## 73: What is S3 Requester Pays?

Requester Pays moves the request and data transfer cost of a bucket to the account that downloads the data, instead of the bucket owner. It suits large public datasets where you do not want to pay for other people's downloads. Requesters must include a header or parameter that accepts the charge, or the request fails.

## 74: How much does cross-AZ data transfer cost?

Data sent between two Availability Zones in the same Region is charged at $0.01 per GB in each direction. Traffic inside one AZ over private IP addresses is free. Chatty microservices spread across AZs, and clients that call services in other AZs, can create large cross-AZ bills, so keep callers and targets in the same AZ when your reliability goals allow it.

## 75: How does cross-Region data transfer cost work?

Traffic between Regions is charged per GB sent out of the source Region, and the rate depends on the pair of Regions. Replication for S3 Cross-Region Replication, DynamoDB global tables, Aurora Global Database and backup copies all create cross-Region transfer. Check the price for each Region pair before you design a multi-Region system.

## 76: Is serving files from S3 directly cheaper than serving them through CloudFront?

S3 data transfer out to the internet is charged per GB, and CloudFront has its own per-GB transfer rate that is often lower for the same traffic. CloudFront also caches responses at the edge, which cuts requests to S3 and makes the origin bill smaller. Serve static assets through CloudFront with an origin access control, so the bucket itself stays private.

## 77: How do you reduce NAT Gateway costs?

Add gateway endpoints for S3 and DynamoDB so their traffic skips the NAT Gateway. Move workloads that call other AWS services to interface endpoints where the savings are worth the endpoint fee. Look at VPC Flow Logs to find the top sources of NAT traffic, and check whether you need one NAT Gateway per AZ or can use fewer in a non-production account.

## 78: How do interface VPC endpoints charge, and when do they pay off?

Interface endpoints (AWS PrivateLink) charge an hourly fee per AZ and a per-GB processing fee. The rates are much lower than NAT Gateway rates in many Regions, but the hourly charge adds up with many AZs and endpoints. An interface endpoint pays off when a service receives a lot of traffic from private subnets, such as ECR image pulls or Secrets Manager calls.

## 79: How do you move a Lambda function to Graviton?

Set the architecture to `arm64` on the function and rebuild any native dependencies for Linux ARM. Lambda charges less per GB-second for arm64, so the same workload usually costs less. Test the function with the new architecture and check the duration metrics before you switch traffic over.

```bash
aws lambda update-function-configuration \
  --function-name checkout-api \
  --architectures arm64
```

## 80: How do you find the right memory size for a Lambda function?

Lambda allocates CPU in proportion to memory, so more memory can finish sooner and cost the same or less. Run the function at several memory sizes and compare cost per invocation against duration. Tools such as the open-source AWS Lambda Power Tuning state machine automate this test, and Compute Optimizer also recommends memory sizes.

## 81: What does Lambda provisioned concurrency cost?

Provisioned concurrency keeps execution environments initialized, so cold starts are rare. You pay an hourly rate for the reserved environments, plus the usual duration charge for invocations. Use it only for latency-sensitive endpoints with steady traffic, and use Application Auto Scaling to change the amount by time or utilization.

## 82: When should you use the DynamoDB Standard-IA table class?

The Standard-IA table class has a lower storage price and a higher price per read and write request. It suits tables that hold a lot of data but are accessed rarely, such as old logs or archived records. Check the request volume first, because a table that is read often costs more in Standard-IA than in Standard.

## 83: How does DynamoDB TTL reduce cost?

Time to Live (TTL) deletes items after an expiry time that you store in an attribute. Deletion is free and happens in the background, so expired items stop adding to storage cost. Note that TTL deletes can lag behind expiry time, so don't rely on TTL for strict deletion deadlines.

## 84: How do Reserved Instances work for RDS?

RDS Reserved Instances give a discount for one or three years on a specific DB instance class, engine and Region, and they can cover Multi-AZ deployments. You pay an upfront fee, a recurring hourly fee, or a mix of both. Buy RDS reservations only for databases that you expect to run continuously, because a stopped or deleted database does not use the reservation.

## 85: What is Aurora I/O-Optimized, and when does it save money?

Aurora I/O-Optimized removes per-request I/O charges and raises the instance and storage prices. It saves money when I/O charges make up a large part of the bill. AWS suggests comparing the two configurations when I/O is roughly a quarter or more of total database spend, and you can switch between them with a limit on how often.

## 86: How does Aurora Serverless v2 reduce cost?

Aurora Serverless v2 scales capacity in small units of Aurora Capacity Units (ACUs) as load changes. You pay for the ACUs used per second, so a development database or a low-traffic app pays little during quiet periods. Set a minimum ACU value that matches your baseline, since a very low minimum can slow down scale-up on a sudden spike.

## 87: How do you cut RDS storage cost?

Use gp3 storage instead of gp2 where it fits, and turn on storage autoscaling so you don't overprovision disk space. Delete old manual snapshots, and keep automated backup retention at the length your recovery goal needs. Snapshot storage is billed separately from database storage, so check both.

## 88: What reserved options exist for ElastiCache and OpenSearch?

ElastiCache and Amazon OpenSearch Service both offer reserved nodes with one- or three-year terms, which lower the hourly rate for nodes you keep running. Reserved nodes work like RDS reservations, so they apply to a specific node type and Region. Right-size the cluster before you buy a reservation, because the commitment locks in the size.

## 89: How do you automate EBS snapshot retention?

Use Amazon Data Lifecycle Manager to create snapshots on a schedule and delete them after a retention period. Tag the volumes with a rule tag so the policy picks them up automatically. Automated retention stops old snapshots from piling up, which is a common source of silent cost growth.

## 90: How do you enforce tags on new resources?

Use tag policies in AWS Organizations to define allowed tag keys and values, and use service control policies to deny the create calls that do not include required tags. Some services support tag-on-create enforcement with the `aws:RequestTag` condition key. Tag policies report noncompliant resources, but they do not block creation by themselves.

## 91: How do you find untagged resources?

The Resource Groups Tagging API lists resources across services with their tags, so you can search for resources missing a required key. Run the check on a schedule and report the owners of resources that fail it. The API covers most, but not all, AWS resource types, so check the service list in the docs.

```js
import {
  ResourceGroupsTaggingAPIClient,
  GetResourcesCommand,
} from "@aws-sdk/client-resource-groups-tagging-api";

const tagging = new ResourceGroupsTaggingAPIClient({ region: "us-east-1" });

let token;
do {
  const res = await tagging.send(
    new GetResourcesCommand({ PaginationToken: token, ResourcesPerPage: 100 }),
  );
  for (const r of res.ResourceTagMappingList ?? []) {
    const keys = (r.Tags ?? []).map((t) => t.Key);
    if (!keys.includes("team")) console.log("untagged:", r.ResourceARN);
  }
  token = res.PaginationToken || undefined;
} while (token);
```

## 92: What is a cost allocation tag backfill?

A backfill tells Cost Explorer to apply an activated tag to past usage, so you get history before the tag was activated. It only applies to tags that were on resources in those past months, so tags added later cannot change earlier data. Backfill is useful when you start tagging and want a baseline for comparison.

## 93: What is split cost allocation for containers?

Split cost allocation lets you assign the cost of shared EKS or ECS-on-EC2 nodes to the pods or tasks that use them, based on CPU and memory requests. Without it, all node cost lands on the node's owner, which hides the real cost per team. Turn it on in the Billing console for the cluster, and then use the Kubernetes labels and tags in your reports.

## 94: How is EKS priced?

EKS charges an hourly fee per cluster for the control plane, and you pay separately for the worker nodes, which can be EC2, Fargate or on-premises. Fewer, larger clusters reduce the control plane fees, but separate clusters help isolate teams and environments. Compare the total cost, including the node cost, before deciding how many clusters to run.

## 95: When is Fargate cheaper than EC2 for containers?

Fargate charges per vCPU-hour and GB-hour of task resources, with no spare capacity to manage. It costs more per unit of compute than a well-packed EC2 node, but it avoids idle capacity when tasks are small, bursty or few in number. Compare the two at your real utilization, because a well-packed EC2 fleet with Savings Plans usually costs less at high, steady load.

## 96: How do you run ECS tasks on Spot?

Use capacity providers. You can mix the FARGATE and FARGATE_SPOT providers in one service, or use an EC2 Auto Scaling capacity provider backed by Spot instances. Set a base count on the On-Demand provider so the service stays up when Spot capacity drops. Fargate Spot can cost up to 70% less than Fargate, but tasks get a two-minute stop notice.

## 97: What does Compute Optimizer recommend for Auto Scaling groups?

For Auto Scaling groups, Compute Optimizer suggests a better instance type and a new minimum, maximum or desired capacity based on the usage history. It also flags groups that use oversized instances or change capacity in ways that waste money. Read the risk and performance notes before applying a change, because the recommendation can drop capacity below what a spike needs.

## 98: How do you find idle resources across accounts?

Cost Optimization Hub lists idle and underused resources from Compute Optimizer and other sources, and it can aggregate them across an organization. Trusted Advisor also has cost checks, such as idle load balancers and unassociated Elastic IPs. Review the list on a schedule, assign owners, and track how much savings each cycle removes.

## 99: What drives the cost of an Application Load Balancer?

An Application Load Balancer charges an hourly fee plus LCU charges, which are based on the highest of new connections, active connections, processed bytes and rule evaluations in each hour. A Network Load Balancer uses a similar model based on its own dimensions. Consolidate small services behind one load balancer with host or path rules, and delete load balancers that serve no targets.

## 100: How do you lower CloudWatch Logs cost without losing data?

Set a retention period on each log group, and move logs that are rarely queried to the Infrequent Access log class, which has a lower ingestion price and some feature limits. Reduce the log volume by lowering the log level in production and removing noisy debug lines. Export old logs to S3 with a lifecycle rule if you need them for compliance.

# Advanced Questions (101-150)

## 101: How do you build a Savings Plan portfolio that balances savings and risk?

Split the commitment into layers. Cover the steady baseline with a multi-year Compute or EC2 Instance Savings Plan, add a one-year layer for growth you are fairly sure of, and leave the spiky top of the curve on On-Demand or Spot. Buy in several smaller purchases over time, not one big plan, so you can adjust as the workload changes. Review utilization monthly, and treat anything below about 90% as a sign that the last purchase was too large.

## 102: How do Savings Plans work across an AWS Organization?

Savings Plans are shared by default across the accounts in an organization, and the discount applies to whichever account uses the eligible resource. Turning off discount sharing keeps a plan's benefit inside the account that bought it. Check the sharing setting before you buy, because a plan bought in a management account can be shared with every member account, which makes the utilization easier to keep high.

## 103: How does instance size flexibility work with Reserved Instances?

For Linux shared-tenancy RIs, the discount applies across instance sizes within the same family, as long as the normalized units match. A reservation for two `m7g.large` instances can cover one `m7g.xlarge`. This works for the same family and Region, so changing family or moving Regions needs a conversion or a new purchase.

## 104: How do you compute the break-even point for a commitment?

The break-even utilization is the discounted rate divided by the On-Demand rate. If a commitment costs 60% of On-Demand, the plan pays for itself only when the workload runs at least 60% of the hours in the term. Work out the total committed cost over the term, then compare it with the expected On-Demand cost of the usage that the plan would cover.

```js
// Break-even share of hours for a commitment.
function breakEvenShare(discountedRate, onDemandRate) {
  return discountedRate / onDemandRate;
}

// Example: a 1-year plan that costs $0.062 per hour
// against $0.100 On-Demand.
console.log(breakEvenShare(0.062, 0.1)); // 0.62
```

## 105: How do you use Spot safely across many instance types?

Start with a list of types that meet your CPU and memory needs, and let the Auto Scaling group or Karpenter choose among them. Use `price-capacity-optimized` allocation, check Spot Instance Advisor for interruption rates, and keep a small On-Demand base for critical work. Track the interruption rate and the time to replace an instance, because the real cost of Spot is the retry work an interruption causes.

## 106: How do you run stateful workloads on Spot?

Save progress often to durable storage, such as S3 or a database, so a restart resumes from the last checkpoint. Keep state outside the instance root volume, and attach EBS volumes that survive the interruption only if they are needed. Drain the node or worker on notice: stop taking new work, finish or hand off the current job, and then exit before the two-minute window ends.

## 107: How do you build a Spot-aware worker in Node.js?

Poll the instance metadata every few seconds for a notice. When one arrives, stop pulling jobs from the queue and let the current job finish or re-queue it. This sketch reuses the `spotNotice` helper from earlier and stops the worker loop when a notice appears.

```js
let draining = false;

async function watchForInterruption() {
  while (!draining) {
    const notice = await spotNotice();
    if (notice) {
      draining = true; // stop pulling new jobs
      console.log("Spot interruption at", notice.time);
      return;
    }
    await new Promise((r) => setTimeout(r, 5000));
  }
}

async function workerLoop(pollJob, runJob) {
  while (!draining) {
    const job = await pollJob(); // e.g. SQS ReceiveMessage with long polling
    if (!job) continue;
    await runJob(job); // finish the current job before exiting
  }
}

watchForInterruption();
```

## 108: How do you plan a migration to Graviton?

Start by checking which dependencies have arm64 builds, and build multi-architecture container images with `docker buildx` for `linux/amd64` and `linux/arm64`. Load test a representative service on a Graviton instance, compare cost per request and latency, and roll out in a canary group. Keep the x86 fallback until the error rate and performance match in production.

## 109: How does Compute Optimizer decide what to recommend?

Compute Optimizer reads CloudWatch metrics over a lookback period, usually 14 days, and can extend to three months with enhanced infrastructure metrics. It models CPU, memory, network and disk where the data exists, and memory metrics need the CloudWatch agent on EC2. Recommendations depend on the data it has, so a workload with a short history or unusual peaks may get a wrong suggestion.

## 110: How do you use Cost Optimization Hub across an organization?

Enable Cost Optimization Hub from the management account, or from a delegated administrator account, to see recommendations for all member accounts and Regions in one list. The hub uses the home Region setting, so check that the Region is right before you rely on the totals. Filter by recommendation type and effort, and assign each item to a team owner so the savings are tracked to completion.

## 111: What is the structure of a CUR 2.0 table?

CUR 2.0 has one row per billing line item. Columns hold the cost and usage amounts, the product and resource identifiers, the pricing details and the tags that were active at the time of usage. Savings Plan and Reserved Instance columns show how a discount was applied to each line. Filter on the line item type when you only want usage, because credits, refunds, fees and tax each have their own rows.

## 112: How do you reduce Athena cost for CUR queries?

Store the export as Parquet, partition it by billing period, and keep only the columns the query needs. Use a workgroup with a scan limit, and create views or summary tables for common reports, so dashboards query small data sets. Scheduled queries that run daily against summary tables cost far less than ad-hoc full-history scans.

## 113: How do you calculate unit cost for a product?

Divide the cost allocated to the product by a business metric, such as orders, active users or API calls. Use tags or split cost allocation to get the cost, and use a clear business metric that the team can track over time. A unit cost that falls while the business grows is a healthy sign, even if the total bill rises.

## 114: How do you allocate shared Kubernetes costs?

Use split cost allocation for node costs, and combine it with Kubernetes labels for namespace, team and application. Add a cost for idle capacity that no pod uses, and decide who pays for it, either the platform team or the shared pool of teams. Compare the result with the cloud bill, so the totals match the invoice.

## 115: How do you choose between showback and chargeback?

Showback shows each team its cost in reports, without moving money between budgets. Chargeback moves the cost to the team's budget. Start with showback to build trust in the numbers, and move to chargeback only when tags and allocation rules are reliable and accepted by the teams.

## 116: Why do you need amortized cost for commitment reports?

Upfront payments for Reserved Instances and Savings Plans show as a large cost on the day you pay them, which makes monthly trends hard to read. Amortized cost spreads that fee over the months the commitment covers, so each month shows the real cost of the usage. Use unblended cost for the invoice and amortized cost for the team's monthly review.

## 117: How do you tune Cost Anomaly Detection to reduce false alarms?

Create monitors that match how your spend is split, such as one monitor per team tag or per linked account. Use an alert threshold that matches the size of normal daily changes, and send the alerts to a channel that someone reads daily. Review the alerts each month and remove monitors that never fire on real problems.

## 118: How do you stop spending in a sandbox account automatically?

Combine a budget action with a service control policy. When the budget threshold is reached, the action attaches an SCP to the account or to an organizational unit that denies the create calls for expensive services. For a sandbox, pair the action with a scheduled job that stops or deletes resources at the end of each working day.

## 119: How do you control egress costs for a public API?

Put CloudFront in front of the API, cache the responses that can be cached, and compress them. Choose the CloudFront price class that covers only the Regions you serve, and review the origin request count, because each cache miss goes to the origin. Keep the origin in the same Region as the largest group of users, and move large downloads to S3 with presigned URLs.

## 120: How do PrivateLink, NAT, peering and Transit Gateway compare on cost?

VPC peering has no hourly fee and only charges cross-AZ or cross-Region data transfer. Transit Gateway charges an hourly fee per attachment and a per-GB fee for traffic it processes. PrivateLink charges per AZ and per GB for each endpoint, and NAT Gateway charges per hour and per GB. Compare the monthly volume, the number of attachments and endpoints, and the number of AZs before you choose a design.

## 121: Does IPv6 reduce cost compared with IPv4?

IPv6 addresses have no hourly public address charge like the one on public IPv4, so an IPv6-only subnet avoids that cost. It needs an egress-only internet gateway for outbound traffic, which has its own per-GB charge in many cases. Check the total cost before you move, because a mixed setup with IPv4 NAT still pays for IPv4 traffic.

## 122: How do S3 request costs add up, and how do you reduce them?

S3 charges per 1,000 PUT, COPY, POST, LIST and GET requests, with different rates for each. Programs that list large prefixes or send many tiny writes can create a large request bill, even when storage is small. Batch small writes into larger objects, use prefixes that match your access pattern, and cache list results.

## 123: When does S3 Express One Zone make sense?

S3 Express One Zone stores data in a single AZ with lower request latency and lower request fees than S3 Standard. Its storage price is higher, so it fits workloads with many small requests, such as analytics scratch space, model training data or caches. Keep the data where your compute runs, because the single-AZ design is not a fit for data that needs multi-AZ durability.

## 124: What hidden costs come with S3 lifecycle transitions?

Each transition to a colder class charges a request fee per object. Moving millions of small objects can cost more than the storage saved. Objects smaller than the minimum billable size are charged as the minimum size in some classes, so batch small objects before you transition them.

## 125: How do you use S3 Storage Lens to find cost issues?

Storage Lens gives organization-wide metrics for storage bytes, object counts, request rates and incomplete multipart uploads. The advanced metrics add prefix-level detail and activity metrics, which cost extra. Use the dashboard to spot buckets with many noncurrent versions or old objects in Standard, and then fix them with lifecycle rules.

## 126: How do you control DynamoDB cost when the table grows?

Keep item sizes small, since reads and writes are billed by item size in units of 4 KB for reads and 1 KB for writes. Remove unused global secondary indexes, because each GSI stores a copy of projected attributes and charges for writes. Use TTL to expire old data, and choose Standard-IA for cold tables.

## 127: What does a DynamoDB global table cost?

A global table charges for replicated writes in each Region, plus the usual storage and capacity costs in every replica. Reads in each Region are billed where they happen, so a multi-Region table costs roughly the number of Regions times the write volume. Confirm that the business needs multi-Region reads or failover before you pay for it.

## 128: What does Aurora Global Database cost?

Aurora Global Database replicates data from a primary Region to secondary Regions, and you pay for the replicated write I/O, the secondary clusters and the cross-Region data transfer. Secondary clusters can be sized smaller than the primary for reads, but they cannot take writes until a failover. Use it for disaster recovery when the recovery time goal is tight.

## 129: When does RDS Proxy save money?

RDS Proxy pools database connections, so Lambda functions and other short-lived clients reuse connections instead of opening a new one each time. It charges per vCPU of the database instance it proxies. The savings come from a smaller database instance and fewer failed connection attempts, so compare the proxy fee with the instance size you could drop.

## 130: How do you control Lambda cost during bursts?

Set reserved concurrency to cap how many instances run at once, which protects downstream systems and limits the cost of a runaway loop. Use batch processing with SQS, such as reading up to 10 messages per invocation, to cut the number of invocations. Watch the duration and throttle metrics together, because a throttled function can retry and cost more.

## 131: How do you rightsize ECS or Fargate tasks?

Read the CPU and memory utilization of each service, and lower the task size to the level that keeps the p95 usage under the limit. Watch the memory limit, because a task that exceeds it is stopped. Fargate also charges for ephemeral storage above the default 20 GB, so check that setting on large tasks.

## 132: How do you cut EKS cost at the node level?

Use Karpenter or Cluster Autoscaler to remove underused nodes, and set requests on pods so the scheduler packs them well. Use Spot node pools for stateless work, and turn on consolidation so Karpenter can replace nodes that are not full. Keep the control plane count low, since each cluster has its own fixed fee.

## 133: How does Karpenter reduce cost?

Karpenter launches EC2 nodes that fit the pending pods, and it chooses from a list of instance types, sizes and purchase options. Its consolidation policy removes or replaces nodes that are underused, which reduces idle capacity. Set NodePool limits and Spot preferences so the cluster can use cheap capacity without losing too much stability.

## 134: How do you turn off non-production environments on a schedule?

Use the Instance Scheduler on AWS solution, or write your own Lambda with EventBridge Scheduler to stop and start EC2 and RDS resources. Stopped RDS instances restart after seven days, so the schedule must start them again or delete them. Tag the resources with a schedule tag, and keep production out of the schedule.

## 135: How do warm pools change Auto Scaling cost?

A warm pool keeps pre-initialized instances in a stopped or hibernated state, so new capacity starts faster. You pay for EBS storage and any running instances in the pool, but not for compute while they are stopped. Warm pools help when startup takes minutes and traffic spikes often, and they add cost for little benefit if your instances start in seconds.

## 136: Does a cache layer reduce ALB cost?

A cache, such as CloudFront or ElastiCache, serves repeated requests without sending them to the ALB or to the application servers. Fewer requests lower the LCU charges, and fewer servers lower the compute cost. Measure the cache hit ratio before and after, because a low ratio adds the cache cost without reducing the load.

## 137: What drives CloudWatch metrics and observability cost?

Custom metrics are billed per metric per month, and high-cardinality labels, such as user IDs in metric dimensions, create a large number of metrics. Detailed monitoring for EC2 and high-resolution metrics cost more than the defaults. Sample traces, use log filters, and keep dimension sets small to control the bill.

## 138: How do you find the source of unexpected NAT Gateway data processing?

Turn on VPC Flow Logs for the subnet or the NAT Gateway's network interface, and send them to S3 or CloudWatch Logs. Query the logs by destination address and port to see which service or host receives the most traffic. Often the source is a container image pull, a backup job or an API that could use an endpoint instead.

```bash
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids vpc-0abc1234 \
  --traffic-type ALL \
  --log-destination-type s3 \
  --log-destination arn:aws:s3:::network-logs-prod
```

## 139: How is Direct Connect data transfer billed?

Data sent from AWS to your on-premises network over Direct Connect has a lower per-GB rate than data sent over the internet from AWS, and inbound data from on-premises to AWS is free. You also pay for the port hours of the Direct Connect connection. Compare the total cost with the internet path before moving large transfers to Direct Connect.

## 140: What is an EC2 Capacity Block, and when is it worth using?

A Capacity Block reserves GPU instances for a fixed period, such as a few days, at a set price for the window. It suits short, planned training jobs and events, where On-Demand GPU capacity may not be available. Use it when the job has a known length, and compare it with Spot for jobs that can be interrupted.

## 141: How do you control SageMaker or Bedrock cost?

For SageMaker, use Savings Plans where they apply, scale inference endpoints to zero when your traffic allows it, and pick the smallest instance type that meets the latency target. For Bedrock, choose the smallest model that meets the quality bar, cache prompts where supported, and set quotas. Track token or instance usage by tag, so each feature has its own cost line.

## 142: How do you cut AWS Backup cost?

Set retention periods that match the recovery need, and move older recovery points to the cold storage tier when the backup plan allows it. Cross-Region copies add transfer and storage cost, so copy only the backups you need for disaster recovery. Audit backup plans regularly, because a plan that keeps daily backups for ten years keeps costing money.

## 143: When does gp3 or io2 EBS make sense for high IOPS?

gp3 lets you buy IOPS and throughput separately from size, so it is often cheaper than gp2 for the same performance. io2 volumes cost more but offer higher durability and IOPS per volume, and io2 Block Express covers the largest needs. Measure the real IOPS and throughput with CloudWatch before choosing, because overprovisioned io2 is a common waste.

## 144: How do Step Functions Standard and Express workflows differ in cost?

Standard workflows bill per state transition, which suits long-running and auditable workflows with fewer executions. Express workflows bill per request and per GB-second of duration, which suits high-volume, short workflows. Compare the cost per million executions for your own state count and run time before choosing.

## 145: How do you lower messaging costs in SQS, SNS and EventBridge?

Use long polling on SQS so empty receives are cheaper, and batch messages with `SendMessageBatch` and `ReceiveMessage` with a max count. Keep payloads small, and store large objects in S3 with a pointer in the message. Pick a standard queue when order does not matter, and a FIFO queue only when it does, since FIFO costs more per request.

## 146: How do you set up a FinOps operating model?

Assign each team an owner for its accounts and tags, publish a monthly cost report, and agree on unit cost metrics. Review anomalies and commitments in a regular meeting, and track the savings each action delivers. Start with visibility, add accountability through showback, and move to chargeback only when the data is trusted.

## 147: How do you enforce cost guardrails across many accounts?

Use AWS Organizations service control policies to block expensive instance families, unused Regions and resource types that the company does not allow. Combine them with tag policies and required tags on create. Use Control Tower or account baselines to set budgets and default settings for each new account.

## 148: A bill jumped 40% this month. How do you investigate?

Start with Cost Explorer and group by service, then by linked account and usage type, to find the line that grew. Compare the same daily view for the last two months, and check Cost Anomaly Detection for the date when the change began. Once you find the service, open the CUR rows for that usage type and find the resource, owner and deployment that changed.

## 149: How would you bring a $200,000 monthly bill down by 25%?

Start with visibility: tag coverage, amortized cost by service and account, and Cost Optimization Hub recommendations. Then take the quick wins first, such as idle resources, gp2 to gp3, S3 lifecycle rules, NAT and endpoint changes, and non-production schedules. Buy commitments last, once the baseline is stable, and set a monthly target with owners.

## 150: When should you refactor an architecture to cut cost, and when should you buy a commitment?

Buy a commitment when the workload is steady, the design is stable, and the team expects the usage to last the full term. Refactor when the design is the cost driver, such as chatty services, large transfers or polling loops, because a discount on a wasteful design only hides the waste. Compare the saving, the engineering time and the risk of each option, and make the change that cuts the most cost per unit of work first.
