# System Design with AWS Interview Questions and Answers

_Last updated: December 13, 2026_

This file covers 150 interview questions and answers about designing systems on AWS: 50 easy, 50 moderate and 50 advanced. The easy questions cover core concepts such as regions, VPCs and the main managed services. The moderate questions cover patterns, integrations and trade-offs, and the advanced questions cover scaling, failure modes, security and "design X" scenarios. The answers target AWS services as they stand in late 2026, the Node.js 24 Lambda runtime, AWS CDK v2 and AWS SDK for JavaScript v3.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AWS and what does it mean to design a system on it?](#1-what-is-aws-and-what-does-it-mean-to-design-a-system-on-it)
- [2: What are the six pillars of the AWS Well-Architected Framework?](#2-what-are-the-six-pillars-of-the-aws-well-architected-framework)
- [3: What is the difference between a Region and an Availability Zone?](#3-what-is-the-difference-between-a-region-and-an-availability-zone)
- [4: Why do you deploy across at least two Availability Zones?](#4-why-do-you-deploy-across-at-least-two-availability-zones)
- [5: What are edge locations and how do they differ from Regions?](#5-what-are-edge-locations-and-how-do-they-differ-from-regions)
- [6: What is a VPC and what are its main building blocks?](#6-what-is-a-vpc-and-what-are-its-main-building-blocks)
- [7: What is the difference between a public subnet and a private subnet?](#7-what-is-the-difference-between-a-public-subnet-and-a-private-subnet)
- [8: What does a route table do in a VPC?](#8-what-does-a-route-table-do-in-a-vpc)
- [9: What is an internet gateway and what is a NAT gateway?](#9-what-is-an-internet-gateway-and-what-is-a-nat-gateway)
- [10: What is the difference between a security group and a network ACL?](#10-what-is-the-difference-between-a-security-group-and-a-network-acl)
- [11: What is an Application Load Balancer and what does it route on?](#11-what-is-an-application-load-balancer-and-what-does-it-route-on)
- [12: What is a Network Load Balancer and when do you pick it over an ALB?](#12-what-is-a-network-load-balancer-and-when-do-you-pick-it-over-an-alb)
- [13: What is an Auto Scaling group?](#13-what-is-an-auto-scaling-group)
- [14: What are the main scaling policy types in EC2 Auto Scaling?](#14-what-are-the-main-scaling-policy-types-in-ec2-auto-scaling)
- [15: What is Amazon EC2 and when is it the right compute choice?](#15-what-is-amazon-ec2-and-when-is-it-the-right-compute-choice)
- [16: What is AWS Lambda and what is its execution model?](#16-what-is-aws-lambda-and-what-is-its-execution-model)
- [17: What is AWS Fargate and how does it relate to ECS?](#17-what-is-aws-fargate-and-how-does-it-relate-to-ecs)
- [18: What is Amazon EKS and when do you need Kubernetes on AWS?](#18-what-is-amazon-eks-and-when-do-you-need-kubernetes-on-aws)
- [19: What is the difference between ECS and EKS?](#19-what-is-the-difference-between-ecs-and-eks)
- [20: What is Amazon S3 and what consistency model does it provide?](#20-what-is-amazon-s3-and-what-consistency-model-does-it-provide)
- [21: What are the S3 storage classes?](#21-what-are-the-s3-storage-classes)
- [22: What is Amazon RDS and how does Multi-AZ differ from a read replica?](#22-what-is-amazon-rds-and-how-does-multi-az-differ-from-a-read-replica)
- [23: What is Amazon Aurora?](#23-what-is-amazon-aurora)
- [24: What is Amazon DynamoDB and what is a partition key?](#24-what-is-amazon-dynamodb-and-what-is-a-partition-key)
- [25: What is Amazon ElastiCache and what engines does it support?](#25-what-is-amazon-elasticache-and-what-engines-does-it-support)
- [26: What is the difference between SQS and SNS?](#26-what-is-the-difference-between-sqs-and-sns)
- [27: What is Amazon EventBridge and how does it differ from SNS?](#27-what-is-amazon-eventbridge-and-how-does-it-differ-from-sns)
- [28: What is Amazon Kinesis Data Streams?](#28-what-is-amazon-kinesis-data-streams)
- [29: What is Amazon CloudFront and what problem does it solve?](#29-what-is-amazon-cloudfront-and-what-problem-does-it-solve)
- [30: What is Amazon Route 53 and what routing policies does it offer?](#30-what-is-amazon-route-53-and-what-routing-policies-does-it-offer)
- [31: What is a health check in Route 53?](#31-what-is-a-health-check-in-route-53)
- [32: What is IAM and what are the core entities?](#32-what-is-iam-and-what-are-the-core-entities)
- [33: What is the principle of least privilege and how does IAM apply it?](#33-what-is-the-principle-of-least-privilege-and-how-does-iam-apply-it)
- [34: What is the difference between an IAM role and an IAM user?](#34-what-is-the-difference-between-an-iam-role-and-an-iam-user)
- [35: What is AWS KMS and what is envelope encryption?](#35-what-is-aws-kms-and-what-is-envelope-encryption)
- [36: What is AWS Secrets Manager and when is it better than Parameter Store?](#36-what-is-aws-secrets-manager-and-when-is-it-better-than-parameter-store)
- [37: What is a stateless service and why does AWS architecture favor them?](#37-what-is-a-stateless-service-and-why-does-aws-architecture-favor-them)
- [38: What is the difference between vertical and horizontal scaling on AWS?](#38-what-is-the-difference-between-vertical-and-horizontal-scaling-on-aws)
- [39: What are RPO and RTO?](#39-what-are-rpo-and-rto)
- [40: What are the four main disaster recovery strategies on AWS?](#40-what-are-the-four-main-disaster-recovery-strategies-on-aws)
- [41: What is the difference between Reserved Instances and Savings Plans?](#41-what-is-the-difference-between-reserved-instances-and-savings-plans)
- [42: What is the AWS Shared Responsibility Model?](#42-what-is-the-aws-shared-responsibility-model)
- [43: What is Amazon CloudWatch and what are metrics, logs and alarms?](#43-what-is-amazon-cloudwatch-and-what-are-metrics-logs-and-alarms)
- [44: What is AWS CloudTrail and how does it differ from CloudWatch Logs?](#44-what-is-aws-cloudtrail-and-how-does-it-differ-from-cloudwatch-logs)
- [45: What is a target group in Elastic Load Balancing?](#45-what-is-a-target-group-in-elastic-load-balancing)
- [46: What is the difference between synchronous and asynchronous communication between services?](#46-what-is-the-difference-between-synchronous-and-asynchronous-communication-between-services)
- [47: What is a dead-letter queue?](#47-what-is-a-dead-letter-queue)
- [48: What is the AWS Well-Architected Tool?](#48-what-is-the-aws-well-architected-tool)
- [49: What is AWS Organizations and why use multiple accounts?](#49-what-is-aws-organizations-and-why-use-multiple-accounts)
- [50: What is an AWS reference architecture?](#50-what-is-an-aws-reference-architecture)

### Moderate Questions (51-100)

- [51: How do you plan VPC CIDR blocks across multiple accounts and Regions?](#51-how-do-you-plan-vpc-cidr-blocks-across-multiple-accounts-and-regions)
- [52: How do you lay out public, private and isolated subnets across three AZs?](#52-how-do-you-lay-out-public-private-and-isolated-subnets-across-three-azs)
- [53: When do you use gateway endpoints and interface endpoints?](#53-when-do-you-use-gateway-endpoints-and-interface-endpoints)
- [54: How does NAT gateway pricing work and how do you reduce its cost?](#54-how-does-nat-gateway-pricing-work-and-how-do-you-reduce-its-cost)
- [55: When would you use Transit Gateway instead of VPC peering?](#55-when-would-you-use-transit-gateway-instead-of-vpc-peering)
- [56: How do ALB listener rules and target groups route traffic between microservices?](#56-how-do-alb-listener-rules-and-target-groups-route-traffic-between-microservices)
- [57: How do ALB health checks interact with target deregistration?](#57-how-do-alb-health-checks-interact-with-target-deregistration)
- [58: How do sticky sessions work and why are they a warning sign?](#58-how-do-sticky-sessions-work-and-why-are-they-a-warning-sign)
- [59: What is a Gateway Load Balancer used for?](#59-what-is-a-gateway-load-balancer-used-for)
- [60: How does target tracking scaling handle cooldowns and warm-up?](#60-how-does-target-tracking-scaling-handle-cooldowns-and-warm-up)
- [61: How do you scale an ECS service on SQS queue depth?](#61-how-do-you-scale-an-ecs-service-on-sqs-queue-depth)
- [62: How do you choose between Lambda and Fargate for a workload?](#62-how-do-you-choose-between-lambda-and-fargate-for-a-workload)
- [63: How do you reduce Lambda cold start latency in a user-facing API?](#63-how-do-you-reduce-lambda-cold-start-latency-in-a-user-facing-api)
- [64: How does Lambda concurrency work and what is reserved concurrency?](#64-how-does-lambda-concurrency-work-and-what-is-reserved-concurrency)
- [65: How do you connect a Lambda function to a database in a VPC and what does it cost?](#65-how-do-you-connect-a-lambda-function-to-a-database-in-a-vpc-and-what-does-it-cost)
- [66: Why would you use RDS Proxy with Lambda?](#66-why-would-you-use-rds-proxy-with-lambda)
- [67: How do you choose a DynamoDB partition key and avoid hot partitions?](#67-how-do-you-choose-a-dynamodb-partition-key-and-avoid-hot-partitions)
- [68: What is single-table design in DynamoDB and when would you not use it?](#68-what-is-single-table-design-in-dynamodb-and-when-would-you-not-use-it)
- [69: How do global secondary indexes differ from local secondary indexes in DynamoDB?](#69-how-do-global-secondary-indexes-differ-from-local-secondary-indexes-in-dynamodb)
- [70: How do on-demand and provisioned capacity modes compare in DynamoDB?](#70-how-do-on-demand-and-provisioned-capacity-modes-compare-in-dynamodb)
- [71: How do you implement cache-aside with ElastiCache?](#71-how-do-you-implement-cache-aside-with-elasticache)
- [72: How do you handle cache stampedes and stale data?](#72-how-do-you-handle-cache-stampedes-and-stale-data)
- [73: How do you choose between ElastiCache for Redis OSS, Valkey and Memcached?](#73-how-do-you-choose-between-elasticache-for-redis-oss-valkey-and-memcached)
- [74: How do SQS standard and FIFO queues differ for duplicate handling?](#74-how-do-sqs-standard-and-fifo-queues-differ-for-duplicate-handling)
- [75: How does SQS visibility timeout work and how do you size it for Lambda?](#75-how-does-sqs-visibility-timeout-work-and-how-do-you-size-it-for-lambda)
- [76: How do you fan out one event to many consumers with SNS and SQS?](#76-how-do-you-fan-out-one-event-to-many-consumers-with-sns-and-sqs)
- [77: How do you use EventBridge rules to decouple services?](#77-how-do-you-use-eventbridge-rules-to-decouple-services)
- [78: What is the outbox pattern on AWS and how would you build it?](#78-what-is-the-outbox-pattern-on-aws-and-how-would-you-build-it)
- [79: How do you choose between Kinesis Data Streams and SQS?](#79-how-do-you-choose-between-kinesis-data-streams-and-sqs)
- [80: How does a Kinesis consumer track its position in a stream?](#80-how-does-a-kinesis-consumer-track-its-position-in-a-stream)
- [81: How do CloudFront cache behaviors and origins work together?](#81-how-do-cloudfront-cache-behaviors-and-origins-work-together)
- [82: How do you invalidate content in CloudFront and what does it cost?](#82-how-do-you-invalidate-content-in-cloudfront-and-what-does-it-cost)
- [83: How do you make sure an origin only accepts traffic from CloudFront?](#83-how-do-you-make-sure-an-origin-only-accepts-traffic-from-cloudfront)
- [84: How do weighted, latency and failover routing differ in Route 53?](#84-how-do-weighted-latency-and-failover-routing-differ-in-route-53)
- [85: How do you run a canary release using Route 53 or an ALB?](#85-how-do-you-run-a-canary-release-using-route-53-or-an-alb)
- [86: How do you use S3 replication for disaster recovery data?](#86-how-do-you-use-s3-replication-for-disaster-recovery-data)
- [87: How do you choose between RDS Multi-AZ and Aurora Global Database?](#87-how-do-you-choose-between-rds-multi-az-and-aurora-global-database)
- [88: How do you build a saga with Step Functions and Lambda?](#88-how-do-you-build-a-saga-with-step-functions-and-lambda)
- [89: How do you organize IAM for a multi-account setup with least privilege?](#89-how-do-you-organize-iam-for-a-multi-account-setup-with-least-privilege)
- [90: How does a permissions boundary differ from a service control policy?](#90-how-does-a-permissions-boundary-differ-from-a-service-control-policy)
- [91: How do you give a Lambda function secrets and rotate them?](#91-how-do-you-give-a-lambda-function-secrets-and-rotate-them)
- [92: How do you cut costs on a steady EC2 fleet using Savings Plans and Spot?](#92-how-do-you-cut-costs-on-a-steady-ec2-fleet-using-savings-plans-and-spot)
- [93: How do you set up an S3 lifecycle policy for logs?](#93-how-do-you-set-up-an-s3-lifecycle-policy-for-logs)
- [94: How do you monitor a distributed system with CloudWatch and X-Ray?](#94-how-do-you-monitor-a-distributed-system-with-cloudwatch-and-x-ray)
- [95: How do you debug 502 and 504 errors from an ALB?](#95-how-do-you-debug-502-and-504-errors-from-an-alb)
- [96: How do you debug Lambda timeouts and throttles?](#96-how-do-you-debug-lambda-timeouts-and-throttles)
- [97: What causes a DynamoDB ProvisionedThroughputExceededException and how do you handle it?](#97-what-causes-a-dynamodb-provisionedthroughputexceededexception-and-how-do-you-handle-it)
- [98: How do you use cost allocation tags and Cost Explorer?](#98-how-do-you-use-cost-allocation-tags-and-cost-explorer)
- [99: How do you structure a reusable infrastructure stack with AWS CDK?](#99-how-do-you-structure-a-reusable-infrastructure-stack-with-aws-cdk)
- [100: How do you deploy with GitHub Actions to AWS without long-lived keys?](#100-how-do-you-deploy-with-github-actions-to-aws-without-long-lived-keys)

### Advanced Questions (101-150)

- [101: How would you design a highly available multi-tier web app on AWS for about 10,000 requests per second?](#101-how-would-you-design-a-highly-available-multi-tier-web-app-on-aws-for-about-10000-requests-per-second)
- [102: How would you design a URL shortener that serves about 100 million redirects a day?](#102-how-would-you-design-a-url-shortener-that-serves-about-100-million-redirects-a-day)
- [103: How would you design an image upload and processing pipeline?](#103-how-would-you-design-an-image-upload-and-processing-pipeline)
- [104: How would you design a notification system for 10 million users?](#104-how-would-you-design-a-notification-system-for-10-million-users)
- [105: How would you design a real-time chat application on AWS?](#105-how-would-you-design-a-real-time-chat-application-on-aws)
- [106: How would you make order processing idempotent across services?](#106-how-would-you-make-order-processing-idempotent-across-services)
- [107: How would you design a data lake on S3 for analytics?](#107-how-would-you-design-a-data-lake-on-s3-for-analytics)
- [108: How would you design a clickstream analytics pipeline?](#108-how-would-you-design-a-clickstream-analytics-pipeline)
- [109: How would you design a multi-Region active-active API with DynamoDB global tables?](#109-how-would-you-design-a-multi-region-active-active-api-with-dynamodb-global-tables)
- [110: How would you design a warm standby disaster recovery setup for an RDS-backed app with a 15-minute RTO?](#110-how-would-you-design-a-warm-standby-disaster-recovery-setup-for-an-rds-backed-app-with-a-15-minute-rto)
- [111: How would you design a pilot light disaster recovery setup for a containerized app?](#111-how-would-you-design-a-pilot-light-disaster-recovery-setup-for-a-containerized-app)
- [112: How do you build a backup strategy with AWS Backup across accounts?](#112-how-do-you-build-a-backup-strategy-with-aws-backup-across-accounts)
- [113: How does Aurora's storage design affect failover time and replica lag?](#113-how-does-auroras-storage-design-affect-failover-time-and-replica-lag)
- [114: How do DynamoDB global tables resolve write conflicts?](#114-how-do-dynamodb-global-tables-resolve-write-conflicts)
- [115: What are the main failure modes of a single-Region deployment?](#115-what-are-the-main-failure-modes-of-a-single-region-deployment)
- [116: What is a cell-based architecture and when would you adopt it?](#116-what-is-a-cell-based-architecture-and-when-would-you-adopt-it)
- [117: What is static stability and how does it shape a design?](#117-what-is-static-stability-and-how-does-it-shape-a-design)
- [118: How do you avoid thundering herds when clients retry?](#118-how-do-you-avoid-thundering-herds-when-clients-retry)
- [119: How do you design around service quotas for Lambda, API Gateway and DynamoDB?](#119-how-do-you-design-around-service-quotas-for-lambda-api-gateway-and-dynamodb)
- [120: What is blast radius and how do you reduce it in AWS accounts?](#120-what-is-blast-radius-and-how-do-you-reduce-it-in-aws-accounts)
- [121: How would you design zero-trust connectivity between internal services?](#121-how-would-you-design-zero-trust-connectivity-between-internal-services)
- [122: How do you use IAM Identity Center for workforce access?](#122-how-do-you-use-iam-identity-center-for-workforce-access)
- [123: How do you handle encryption at rest and in transit across S3, RDS and DynamoDB?](#123-how-do-you-handle-encryption-at-rest-and-in-transit-across-s3-rds-and-dynamodb)
- [124: How do you detect and respond to threats with GuardDuty, Security Hub and AWS Config?](#124-how-do-you-detect-and-respond-to-threats-with-guardduty-security-hub-and-aws-config)
- [125: How does cross-account access work with resource policies and IAM roles?](#125-how-does-cross-account-access-work-with-resource-policies-and-iam-roles)
- [126: How do you protect a public API with WAF, rate limits and usage plans?](#126-how-do-you-protect-a-public-api-with-waf-rate-limits-and-usage-plans)
- [127: What is the confused deputy problem and how do you prevent it?](#127-what-is-the-confused-deputy-problem-and-how-do-you-prevent-it)
- [128: How do you build a multi-account landing zone with Control Tower?](#128-how-do-you-build-a-multi-account-landing-zone-with-control-tower)
- [129: How do you give pods IAM permissions on EKS?](#129-how-do-you-give-pods-iam-permissions-on-eks)
- [130: How do you deploy an ECS service with zero downtime and a fast rollback?](#130-how-do-you-deploy-an-ecs-service-with-zero-downtime-and-a-fast-rollback)
- [131: What trade-offs decide between serverless and containers for a high-throughput service?](#131-what-trade-offs-decide-between-serverless-and-containers-for-a-high-throughput-service)
- [132: How do you estimate and control the cost of a Lambda-heavy system?](#132-how-do-you-estimate-and-control-the-cost-of-a-lambda-heavy-system)
- [133: How do you reduce data transfer costs in a multi-AZ and multi-Region design?](#133-how-do-you-reduce-data-transfer-costs-in-a-multi-az-and-multi-region-design)
- [134: What does a regional failover runbook for a stateful service include?](#134-what-does-a-regional-failover-runbook-for-a-stateful-service-include)
- [135: How do you keep observability affordable at scale?](#135-how-do-you-keep-observability-affordable-at-scale)
- [136: How do you evolve event schemas in EventBridge without breaking consumers?](#136-how-do-you-evolve-event-schemas-in-eventbridge-without-breaking-consumers)
- [137: How do you handle a poison message in an SQS-triggered Lambda?](#137-how-do-you-handle-a-poison-message-in-an-sqs-triggered-lambda)
- [138: How do you design an integration with a third-party API that has strict rate limits?](#138-how-do-you-design-an-integration-with-a-third-party-api-that-has-strict-rate-limits)
- [139: When do you choose choreography over orchestration, and when should you use Step Functions?](#139-when-do-you-choose-choreography-over-orchestration-and-when-should-you-use-step-functions)
- [140: How would you migrate a monolith to AWS using the strangler fig pattern?](#140-how-would-you-migrate-a-monolith-to-aws-using-the-strangler-fig-pattern)
- [141: What are the seven Rs of migration?](#141-what-are-the-seven-rs-of-migration)
- [142: How do you set up Route 53 for a multi-Region app with health checks?](#142-how-do-you-set-up-route-53-for-a-multi-region-app-with-health-checks)
- [143: How do you choose between CloudFront and Global Accelerator?](#143-how-do-you-choose-between-cloudfront-and-global-accelerator)
- [144: How would you design a rate limiter on AWS with DynamoDB atomic counters?](#144-how-would-you-design-a-rate-limiter-on-aws-with-dynamodb-atomic-counters)
- [145: How do you size and scale an Aurora cluster for a traffic spike?](#145-how-do-you-size-and-scale-an-aurora-cluster-for-a-traffic-spike)
- [146: How do you migrate a database to AWS with minimal downtime?](#146-how-do-you-migrate-a-database-to-aws-with-minimal-downtime)
- [147: How would you design a serverless ticket booking system with seat holds?](#147-how-would-you-design-a-serverless-ticket-booking-system-with-seat-holds)
- [148: What trade-offs guide the choice between DynamoDB, Aurora and self-managed PostgreSQL for a new service?](#148-what-trade-offs-guide-the-choice-between-dynamodb-aurora-and-self-managed-postgresql-for-a-new-service)
- [149: How do you run a chaos experiment on AWS with Fault Injection Service?](#149-how-do-you-run-a-chaos-experiment-on-aws-with-fault-injection-service)
- [150: How do you design for data residency and compliance requirements?](#150-how-do-you-design-for-data-residency-and-compliance-requirements)

---

# Easy Questions (1-50)

## 1: What is AWS and what does it mean to design a system on it?

Amazon Web Services is a collection of cloud services for compute, storage, databases, networking, messaging and more. Designing on AWS means choosing managed building blocks, wiring them together, and deciding how the system behaves under load, during failures and as it grows. The job is less about any one service and more about the trade-offs between them: cost, latency, availability, operational effort and security.

## 2: What are the six pillars of the AWS Well-Architected Framework?

The six pillars are operational excellence, security, reliability, performance efficiency, cost optimization and sustainability. They are a checklist for reviewing a design, not a formula. In an interview, name the pillars and give one concrete decision per pillar, such as using infrastructure as code for operational excellence or using multiple Availability Zones for reliability.

## 3: What is the difference between a Region and an Availability Zone?

A Region is a geographic area, such as `eu-west-1` in Ireland, that holds several isolated data centers. An Availability Zone (AZ) is one or more of those data centers inside a Region, with separate power, cooling and networking. AZs are close enough for low-latency synchronous replication but far enough apart that one failure rarely takes out the others.

## 4: Why do you deploy across at least two Availability Zones?

Running in one AZ means a single facility failure takes the whole service down. Spreading instances, load balancer nodes and database standbys across two or more AZs keeps the service up when one AZ has a problem. Most managed services, including ALB, RDS Multi-AZ and Auto Scaling groups, make this a configuration choice rather than extra design work.

## 5: What are edge locations and how do they differ from Regions?

Edge locations are points of presence used by CloudFront and Route 53 to cache content and answer DNS queries close to users. They do not host your application compute or primary data. A Region is where your workloads and data live, and edge locations sit in front of it to cut latency for the end user.

## 6: What is a VPC and what are its main building blocks?

A Virtual Private Cloud (VPC) is a logically isolated virtual network in one Region that you define with a CIDR block, such as `10.0.0.0/16`. Its main parts are subnets (each tied to one AZ), route tables, an internet gateway or NAT gateway for outbound traffic, security groups and network ACLs for filtering. Almost every other AWS network decision builds on this layout.

## 7: What is the difference between a public subnet and a private subnet?

A subnet is public when its route table sends `0.0.0.0/0` to an internet gateway, so resources with public IPs can receive traffic from the internet. A private subnet has no such route, so resources there cannot be reached directly from outside. Databases, internal services and workers usually belong in private subnets, with only load balancers in public ones.

## 8: What does a route table do in a VPC?

A route table holds rules that decide where traffic from a subnet goes, based on the destination IP range. Each subnet is associated with one route table. The local route for the VPC CIDR is always present, and additional routes point to an internet gateway, a NAT gateway, a Transit Gateway or a VPC endpoint.

## 9: What is an internet gateway and what is a NAT gateway?

An internet gateway lets resources with public IP addresses in a public subnet send and receive traffic from the internet. A NAT gateway lets instances in a private subnet start outbound connections, such as calls to package registries or third-party APIs, without accepting inbound connections from the internet. The NAT gateway runs in a public subnet and must exist in each AZ you rely on to avoid a cross-AZ single point of failure.

## 10: What is the difference between a security group and a network ACL?

A security group is a stateful firewall attached to a resource, such as an EC2 instance, a load balancer or a Lambda function in a VPC. Its rules allow traffic, and return traffic is allowed automatically. A network ACL is a stateless filter attached to a subnet, with allow and deny rules evaluated in number order, and you must allow return traffic explicitly. Most designs use security groups for fine-grained access and network ACLs only as a coarse extra layer.

## 11: What is an Application Load Balancer and what does it route on?

An Application Load Balancer (ALB) works at layer 7 for HTTP and HTTPS traffic. It routes requests by host, path, HTTP header, query string or source IP using listener rules, and sends them to target groups made of instances, IP addresses, containers or Lambda functions. It also terminates TLS, supports WebSockets and performs health checks on each target.

## 12: What is a Network Load Balancer and when do you pick it over an ALB?

A Network Load Balancer (NLB) works at layer 4, handling TCP, UDP and TLS connections. It keeps static IP addresses per AZ, can preserve client IP addresses and handles very high connection counts with low latency. Pick an NLB for non-HTTP protocols, for static IPs that partners allowlist, or for PrivateLink endpoints. Pick an ALB when routing decisions depend on HTTP details.

## 13: What is an Auto Scaling group?

An Auto Scaling group (ASG) keeps a set of EC2 instances within a minimum and maximum size and spreads them across the subnets you name. It replaces instances that fail health checks, and it can add or remove capacity based on scaling policies. The launch template defines what each instance looks like, including the AMI, instance type and user data.

## 14: What are the main scaling policy types in EC2 Auto Scaling?

Target tracking keeps a metric near a value you choose, such as 50% average CPU, and is the default choice for most workloads. Step scaling adds or removes capacity in steps based on how far an alarm is breached. Scheduled scaling changes capacity at fixed times, which suits predictable traffic such as business hours. Predictive scaling forecasts demand from history and scales ahead of it.

## 15: What is Amazon EC2 and when is it the right compute choice?

Amazon EC2 provides virtual machines with a choice of instance families, sizes, operating systems and purchase options. It fits workloads that need full control of the OS, long-running processes, specialized hardware such as GPUs, or a lift-and-shift from on-premises. If you do not need OS-level control, a managed option such as Fargate or Lambda usually reduces operational work.

## 16: What is AWS Lambda and what is its execution model?

Lambda runs code in response to events without you managing servers. Each invocation runs in an execution environment that AWS creates and reuses, and you pay for the requests and the compute time in milliseconds. Lambda scales by running more environments in parallel, up to your concurrency limits, so it suits spiky or event-driven work better than steady, high-throughput services.

## 17: What is AWS Fargate and how does it relate to ECS?

Fargate is a serverless compute engine for containers. You define a task with CPU, memory and a container image, and Fargate runs it without you managing EC2 hosts. It is a launch type for Amazon ECS and also works with Amazon EKS. You still manage the container definitions, networking and scaling settings.

## 18: What is Amazon EKS and when do you need Kubernetes on AWS?

Amazon EKS is a managed Kubernetes control plane. AWS runs and patches the control plane, and you run worker nodes on EC2 or Fargate. Choose EKS when your team already uses Kubernetes, needs its ecosystem of tools and operators, or must stay portable across clouds. For a team new to containers on AWS, ECS is usually simpler.

## 19: What is the difference between ECS and EKS?

ECS is AWS's own container orchestrator with a smaller API and tight AWS integration. EKS runs the standard Kubernetes API, so manifests, Helm charts and operators work as they do on any cluster. ECS has less to learn and fewer moving parts. EKS has a larger ecosystem and more portability, at the cost of more configuration and cluster upgrades.

## 20: What is Amazon S3 and what consistency model does it provide?

Amazon S3 is object storage that holds files, called objects, inside buckets with a unique key each. It is designed for 11 nines of durability. Since December 2020, S3 provides strong read-after-write consistency for all operations, so a successful write is immediately visible to later reads, including listings.

## 21: What are the S3 storage classes?

S3 Standard suits frequently accessed data. Standard-IA, One Zone-IA and Glacier classes trade lower storage prices for retrieval fees and minimum storage durations. S3 Intelligent-Tiering moves objects between access tiers automatically based on access patterns and charges a small monitoring fee. Pick the class by how often the data is read and how fast it must come back.

## 22: What is Amazon RDS and how does Multi-AZ differ from a read replica?

Amazon RDS runs managed relational databases such as PostgreSQL, MySQL and SQL Server. A Multi-AZ deployment keeps a synchronous standby in another AZ that takes over on failure, and it exists for high availability, not for read scaling. A read replica uses asynchronous replication to serve read traffic, and it can be promoted, but it may lag behind the primary.

## 23: What is Amazon Aurora?

Amazon Aurora is a managed relational database compatible with MySQL and PostgreSQL. Its storage is a distributed, self-healing layer that replicates six copies of data across three AZs. A cluster has one writer and up to 15 read replicas that share that storage, so replicas add read capacity without a full data copy and failover is typically fast.

## 24: What is Amazon DynamoDB and what is a partition key?

DynamoDB is a managed key-value and document database with single-digit millisecond latency at any scale. Each item belongs to a table and is identified by a primary key, which is either a partition key alone or a partition key plus a sort key. DynamoDB hashes the partition key to choose the physical partition that stores the item, so the key choice decides how load spreads out.

## 25: What is Amazon ElastiCache and what engines does it support?

ElastiCache is a managed in-memory cache service. It runs Valkey, Redis OSS and Memcached engines, with Valkey and Redis offering data structures, replication and persistence options. Teams use it to cache database results, store sessions and hold short-lived counters, which takes load off slower stores and cuts response times.

## 26: What is the difference between SQS and SNS?

Amazon SQS is a queue: a producer sends a message, and one consumer group pulls it, processes it and deletes it. Amazon SNS is a publish-subscribe topic: a publisher sends a message once, and SNS pushes a copy to every subscriber, such as SQS queues, Lambda functions, HTTP endpoints or email. A common design combines them, with SNS fanning out to several SQS queues.

## 27: What is Amazon EventBridge and how does it differ from SNS?

EventBridge is a serverless event bus that routes events from AWS services, SaaS partners and your own applications to targets based on event patterns. It filters on the event content, supports scheduled rules and archives and replays events. SNS is simpler and faster for fan-out with a fixed set of subscribers, while EventBridge suits routing by content across many event sources.

## 28: What is Amazon Kinesis Data Streams?

Kinesis Data Streams is a service for ordered, high-throughput streams of records. Data is spread across shards, and records with the same partition key go to the same shard, so their order is kept. Consumers read the stream in order and can replay records within the retention period, which defaults to 24 hours and can be extended.

## 29: What is Amazon CloudFront and what problem does it solve?

CloudFront is a content delivery network that caches content at edge locations and serves it from the nearest one. It reduces latency for users far from the Region, offloads traffic from the origin, and adds TLS termination and request filtering through integration with AWS WAF and Shield. It can front S3, load balancers, API Gateway, or any HTTP origin.

## 30: What is Amazon Route 53 and what routing policies does it offer?

Route 53 is a DNS service with health checks and traffic routing. Its routing policies include simple, weighted, latency-based, failover, geolocation, geoproximity and multivalue answer. Weighted and latency routing spread traffic across endpoints, and failover routing sends traffic to a secondary endpoint when the primary fails its health check.

## 31: What is a health check in Route 53?

A Route 53 health check probes an endpoint, a calculated set of checks, or the state of a CloudWatch alarm, from several regions. The result decides whether a record is returned in failover, weighted or multivalue routing. A health check can also monitor an endpoint's HTTP response code and text, which catches apps that respond but serve errors.

## 32: What is IAM and what are the core entities?

AWS Identity and Access Management (IAM) controls who can do what on which resources. Its core entities are users, groups, roles and policies. Users and roles hold permissions through policies, which are JSON documents that allow or deny actions on resources. Roles are assumed by people, services or other accounts, and they hand out temporary credentials instead of long-lived keys.

## 33: What is the principle of least privilege and how does IAM apply it?

Least privilege means granting only the actions and resources a principal needs. In IAM you start with a narrow policy that lists specific actions and ARNs, and you add more only when a real need appears. IAM Access Analyzer can compare granted permissions with the access actually used, which shows where policies are wider than they need to be.

## 34: What is the difference between an IAM role and an IAM user?

An IAM user is a long-term identity with its own credentials, meant for a person or a legacy system. An IAM role has no permanent credentials. A service, an application or a user assumes it and receives temporary credentials from STS. Services such as Lambda, EC2 and ECS run under roles, and modern designs avoid storing access keys in code.

## 35: What is AWS KMS and what is envelope encryption?

AWS Key Management Service (KMS) creates and controls encryption keys, and the private key material never leaves the service. Envelope encryption means a data key encrypts the data, and a KMS key encrypts that data key. Services such as S3, EBS and RDS use this pattern, so large data is encrypted locally and only small data keys go to KMS.

## 36: What is AWS Secrets Manager and when is it better than Parameter Store?

Secrets Manager stores secrets such as database passwords and API keys, rotates them on a schedule using Lambda rotation functions, and charges per secret. Systems Manager Parameter Store stores configuration and optionally secrets as parameters, and the standard tier has no per-parameter charge. Choose Secrets Manager when you need automatic rotation for database credentials. Choose Parameter Store for plain configuration and simple secrets.

## 37: What is a stateless service and why does AWS architecture favor them?

A stateless service keeps no per-user data in its own memory or local disk between requests. Any instance can serve any request, so load balancers can send traffic anywhere, Auto Scaling can add or remove instances freely, and a failed instance is replaced without losing user state. State moves to databases, caches such as ElastiCache, or object storage like S3.

## 38: What is the difference between vertical and horizontal scaling on AWS?

Vertical scaling makes one instance or database bigger, for example moving from an `m7g.large` to an `m7g.xlarge`. It is simple but has a ceiling and usually needs a restart. Horizontal scaling adds more instances behind a load balancer or partitions the data across more nodes. Stateless tiers scale horizontally with Auto Scaling, while relational databases often scale vertically first.

## 39: What are RPO and RTO?

Recovery Point Objective (RPO) is the maximum amount of data loss, measured in time, that the business accepts. For example, an RPO of 5 minutes means backups or replication must capture data at least every 5 minutes. Recovery Time Objective (RTO) is the maximum time the service can stay down before it is restored. These two numbers drive the choice of disaster recovery strategy and its cost.

## 40: What are the four main disaster recovery strategies on AWS?

The four strategies, from cheapest and slowest to most expensive and fastest, are backup and restore, pilot light, warm standby and multi-site active-active. Backup and restore has the longest RTO and the largest RPO. Pilot light keeps core data replicated and a minimal core running. Warm standby runs a scaled-down copy of the full stack. Multi-site runs full capacity in several Regions at once.

## 41: What is the difference between Reserved Instances and Savings Plans?

Both trade a 1-year or 3-year commitment for a lower price. Reserved Instances commit to a specific instance family, Region and operating system, with an optional capacity reservation. Savings Plans commit to a dollar-per-hour spend on compute, and Compute Savings Plans apply across EC2, Fargate and Lambda with more flexibility. Savings Plans are usually the easier option when the mix of services changes.

## 42: What is the AWS Shared Responsibility Model?

AWS is responsible for security of the cloud: the hardware, facilities, global network and the managed service software. The customer is responsible for security in the cloud: their data, identity and access management, network configuration, operating system patching on EC2, and application code. The split moves with the service. A managed database leaves AWS to patch the engine, but the customer still controls who can reach it.

## 43: What is Amazon CloudWatch and what are metrics, logs and alarms?

CloudWatch collects metrics, logs and events from AWS services and your applications. A metric is a time series of numbers, such as request count or CPU use. Log groups hold log streams for applications and services, and CloudWatch Logs Insights queries them. An alarm watches a metric against a threshold and triggers actions such as a notification, an Auto Scaling change or a Lambda call.

## 44: What is AWS CloudTrail and how does it differ from CloudWatch Logs?

CloudTrail records API activity in your account, such as who called `RunInstances` or changed a bucket policy, and it is the main audit trail for governance. CloudWatch Logs stores application and service output, such as Lambda logs or access logs. Use CloudTrail to answer who did what in the account, and CloudWatch to answer how the system is behaving.

## 45: What is a target group in Elastic Load Balancing?

A target group is a set of targets, such as instances, IP addresses, containers or Lambda functions, that a load balancer routes requests to. Each target group has its own health check settings and routing algorithm. Listener rules on an ALB pick which target group handles a request, and ECS services register their tasks with a target group automatically.

## 46: What is the difference between synchronous and asynchronous communication between services?

In synchronous communication, a caller sends a request over HTTP or gRPC and waits for the response, so its latency depends on the callee and a failure there fails the call. In asynchronous communication, the caller sends a message to a queue or event bus and continues, so the services are decoupled in time and can absorb spikes. Use synchronous calls where the answer is needed now, and asynchronous ones for work that can finish later.

## 47: What is a dead-letter queue?

A dead-letter queue (DLQ) holds messages that a consumer failed to process after a set number of attempts. In SQS you attach a DLQ through a redrive policy with a `maxReceiveCount`, and Lambda can send failed asynchronous invocations to a DLQ or an on-failure destination. DLQs keep poison messages from blocking the main queue and give you a place to inspect and replay failures.

## 48: What is the AWS Well-Architected Tool?

The Well-Architected Tool is a free console feature for reviewing a workload against the six pillars. You answer questions about each pillar, and the tool records risks and suggests improvements. Teams use it to document a design review and track improvements over time. It does not change any resources, so it is a planning aid and not a scanner.

## 49: What is AWS Organizations and why use multiple accounts?

AWS Organizations groups accounts under a management account and applies policies such as service control policies (SCPs) across them. Separate accounts for production, staging, security logs and each team limit the blast radius of a mistake or a compromised credential, keep billing clear, and set guardrails. Most mature AWS setups use many accounts, not one shared account.

## 50: What is an AWS reference architecture?

A reference architecture is a documented, tested pattern for a common workload, such as a three-tier web application, a serverless API or a data lake. AWS publishes them in the Architecture Center, and they show which services to combine, how to lay out the network and where the failure points are. Starting from one saves time, but the design still needs adjusting for the actual requirements, scale and cost limits.

# Moderate Questions (51-100)

## 51: How do you plan VPC CIDR blocks across multiple accounts and Regions?

Plan one CIDR range per VPC from a central address plan, and make sure no two VPCs that might need to talk share overlapping space. A `/16` per VPC is common, which leaves room to carve `/20` subnets per AZ and tier. Reserve space for future Regions and accounts up front, because overlapping ranges block peering and Transit Gateway routing later and are painful to fix.

## 52: How do you lay out public, private and isolated subnets across three AZs?

Create three tiers of subnets in each of three AZs: public subnets for load balancers and NAT gateways, private subnets for application compute, and isolated subnets with no internet route for databases. Each tier gets its own route table, and the private route tables send outbound traffic to the NAT gateway in the same AZ. Keeping every tier in every AZ lets the load balancer and the database survive one AZ going down.

## 53: When do you use gateway endpoints and interface endpoints?

Gateway endpoints for S3 and DynamoDB are free and add a route in the route table, so traffic to those services stays on the AWS network. Interface endpoints, powered by PrivateLink, create elastic network interfaces with private IPs for many other services and are billed per hour and per GB. Use endpoints to remove NAT traffic for S3 and to keep service traffic private.

## 54: How does NAT gateway pricing work and how do you reduce its cost?

A NAT gateway charges per hour and per GB processed, and that data charge often dominates in data-heavy systems. Reduce it by using S3 and DynamoDB gateway endpoints, which carry that traffic for free, and by pulling container images and packages from closer sources. Keep one NAT gateway per AZ for resilience, and do not route all AZs through a single gateway in another AZ, because that adds cross-AZ data charges.

## 55: When would you use Transit Gateway instead of VPC peering?

VPC peering links two VPCs directly, and it is not transitive, so a mesh of many VPCs needs many peering connections. Transit Gateway is a hub that connects many VPCs, on-premises networks and VPN links through one set of route tables. Use peering for a few VPCs with simple paths, and Transit Gateway once the number of networks grows or traffic needs to flow through shared services.

## 56: How do ALB listener rules and target groups route traffic between microservices?

An ALB listener checks its rules in priority order, and each rule has conditions such as host header `api.example.com` or path `/orders/*`. The matching rule forwards the request to a target group, and it can split traffic across several target groups by weight for canary releases. This lets one ALB front many services without each one needing its own public endpoint.

## 57: How do ALB health checks interact with target deregistration?

ALB health checks mark targets healthy or unhealthy after a set number of consecutive results, and only healthy targets get traffic. When a target is deregistered, such as during a rolling deploy, the ALB stops sending new requests and waits for in-flight requests to finish during the deregistration delay. A short delay with a slow app causes dropped requests, so match the delay to the real request duration.

## 58: How do sticky sessions work and why are they a warning sign?

Sticky sessions make an ALB send a client's requests to the same target, usually through a cookie. They are a quick fix when the app keeps session state in memory, but they weaken the balance across targets and complicate scaling and deployments. The better design keeps sessions in a shared store such as ElastiCache or DynamoDB, so any target can serve any request.

## 59: What is a Gateway Load Balancer used for?

A Gateway Load Balancer (GWLB) distributes traffic to a fleet of virtual appliances, such as firewalls, intrusion detection systems or packet inspectors. It works at layer 3 and uses the GENEVE protocol to send traffic through the appliances transparently. Teams use it to insert inspection into the traffic path without changing the application's routing.

## 60: How does target tracking scaling handle cooldowns and warm-up?

Target tracking adds capacity when the metric exceeds the target and removes it when the metric falls well below. Instances need a warm-up period before their metrics count, so Auto Scaling does not add more capacity while new instances are still starting. Set the warm-up near the real boot and deploy time, because a value too short causes overshoot and one too long causes slow reactions.

## 61: How do you scale an ECS service on SQS queue depth?

Publish the queue backlog per task as a custom metric, or use the `ApproximateNumberOfMessagesVisible` metric from SQS, and attach a target tracking policy that keeps backlog per task near a target. This scales workers with the actual work waiting, not with CPU, which can stay low while a queue grows. Scale in gradually so that a brief dip in traffic does not remove capacity that is needed again soon.

## 62: How do you choose between Lambda and Fargate for a workload?

Lambda fits short, event-driven tasks that finish in minutes at most, have bursty traffic and need no long-lived connections. Fargate fits long-running services, steady traffic, workloads that need more than 15 minutes of runtime, and apps that need fine control over the container and its startup. Cost also matters: Lambda is cheap at low or spiky volume, while steady, high throughput often costs less on containers.

## 63: How do you reduce Lambda cold start latency in a user-facing API?

A cold start happens when Lambda creates a new execution environment, and it adds the time to download code and start the runtime. Keep the bundle small and bundle with a tool such as esbuild, move expensive setup outside the handler so warm invocations reuse it, and choose a runtime with fast starts. For the strictest latency targets, use provisioned concurrency so environments stay warm, and accept the extra cost.

```js
// Initialize clients once per environment, outside the handler.
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async (event) => {
  const { Item } = await client.send(
    new GetCommand({
      TableName: process.env.TABLE_NAME,
      Key: { pk: event.id },
    }),
  );
  return { statusCode: 200, body: JSON.stringify(Item ?? null) };
};
```

## 64: How does Lambda concurrency work and what is reserved concurrency?

Concurrency is the number of requests a function handles at once, and each in-flight request uses one execution environment. Accounts have a regional concurrency limit shared by all functions. Reserved concurrency sets a cap for one function, which protects it from others and also limits how far it can scale, so a noisy function cannot starve the rest. Provisioned concurrency is separate: it keeps environments initialized ahead of time.

## 65: How do you connect a Lambda function to a database in a VPC and what does it cost?

Attach the function to private subnets in at least two AZs and give it a security group that the database's security group allows. The function then needs a route to the internet through a NAT gateway for outside calls, and it uses elastic network interfaces that Lambda creates for the VPC. Keep the subnet capacity in mind, and check the NAT and data transfer cost, since VPC access alone adds latency and expense.

## 66: Why would you use RDS Proxy with Lambda?

Each Lambda environment opens its own database connections, so a burst of invocations can exhaust the database's connection limit. RDS Proxy keeps a pool of connections to the database and multiplexes many client connections onto it. It also handles failover more smoothly and can enforce IAM authentication. Using it with Lambda protects the database from connection storms.

## 67: How do you choose a DynamoDB partition key and avoid hot partitions?

A good partition key has many distinct values and spreads reads and writes evenly, such as a user ID or order ID. A low-cardinality key like a status or a date concentrates traffic on one partition, which is a hot partition. When one key is accessed heavily, add a suffix shard, such as `user#42#3`, and read the shards together, which trades a little read complexity for spread.

## 68: What is single-table design in DynamoDB and when would you not use it?

Single-table design stores several entity types in one table and uses generic key names such as `PK` and `SK` so that one query can fetch related items together. It cuts the number of round trips and reduces the table count to manage. It makes the access patterns harder to change and harder to read, so teams with evolving queries or simple data often do better with a few separate tables.

## 69: How do global secondary indexes differ from local secondary indexes in DynamoDB?

A global secondary index (GSI) has its own partition key and optional sort key, and it can be created at any time. It is eventually consistent and has its own provisioned capacity or on-demand billing. A local secondary index (LSI) shares the table's partition key with a different sort key, must be created with the table, and can offer strongly consistent reads. Most new designs rely on GSIs.

## 70: How do on-demand and provisioned capacity modes compare in DynamoDB?

On-demand mode charges per read and write request and scales without capacity planning, which suits new or unpredictable workloads. Provisioned mode charges for reserved read and write capacity units, with auto scaling to adjust them, and it costs less for steady traffic. Switch between the modes when the traffic pattern is clear, as DynamoDB allows a mode change once per day on a table.

## 71: How do you implement cache-aside with ElastiCache?

In cache-aside, the application checks the cache first. On a miss, it reads from the database, writes the result to the cache with a TTL, and returns it. Writes go to the database, and the app deletes or updates the cached key. This keeps the cache optional, so an outage in ElastiCache slows the app down without breaking it, provided the database can take the extra load.

```js
import { createClient } from "redis";

const cache = createClient({ url: process.env.CACHE_URL });
await cache.connect();

export async function getProduct(id, loadFromDb) {
  const cached = await cache.get(`product:${id}`);
  if (cached) return JSON.parse(cached);

  const product = await loadFromDb(id);
  await cache.set(`product:${id}`, JSON.stringify(product), { EX: 300 });
  return product;
}
```

## 72: How do you handle cache stampedes and stale data?

A stampede happens when a popular key expires and many requests miss at once and all hit the database. Mitigate it with a lock or single-flight so only one request refreshes the key, by adding jitter to TTLs so keys do not expire together, or by refreshing early in the background. For stale data, delete the key on write, and accept a short TTL window for data that can lag.

## 73: How do you choose between ElastiCache for Redis OSS, Valkey and Memcached?

Valkey and Redis OSS offer rich data types such as sorted sets, streams and pub/sub, along with replication, persistence and cluster mode. Memcached is a simple multi-threaded string cache with no persistence or replication. Valkey is the open-source fork with an API compatible with Redis OSS and is a common default for new clusters. Pick Memcached only for a plain, horizontally scaled cache with no need for structures.

## 74: How do SQS standard and FIFO queues differ for duplicate handling?

Standard queues offer at-least-once delivery and best-effort ordering, so a consumer must handle duplicates and out-of-order messages. FIFO queues guarantee exactly-once processing within a deduplication window using a message deduplication ID, and they keep order within a message group ID. FIFO queues have lower throughput limits, which can be raised with high-throughput mode, so choose them when order or deduplication matters more than raw scale.

## 75: How does SQS visibility timeout work and how do you size it for Lambda?

When a consumer receives a message, SQS hides it for the visibility timeout. If the consumer deletes the message in time, it is gone, and if not, the message reappears for another attempt. For a Lambda trigger, set the queue's visibility timeout to at least six times the function timeout, as AWS recommends, so retries do not overlap with a slow run.

## 76: How do you fan out one event to many consumers with SNS and SQS?

Publish the event once to an SNS topic and subscribe one SQS queue per consumer. Each queue then buffers messages and retries independently, so a slow or failing consumer does not hold back the others. Add a filter policy on each subscription so a queue only receives the event types it needs, and give each queue its own dead-letter queue.

## 77: How do you use EventBridge rules to decouple services?

A producer puts an event with a source, a detail type and a JSON detail on the bus. Rules match events with patterns, such as `{"source": ["orders"], "detail-type": ["OrderPlaced"]}`, and send matching events to targets like Lambda, Step Functions or SQS. Producers do not know who consumes the event, so new consumers are added by adding a rule and not by changing the producer.

## 78: What is the outbox pattern on AWS and how would you build it?

The outbox pattern avoids the dual-write problem, where a service must update its database and publish an event and either step can fail on its own. The service writes the event into an outbox table in the same database transaction as the business change. A relay then reads the outbox and publishes each event, for example with DynamoDB Streams triggering Lambda or Aurora change data capture, and marks it as sent.

## 79: How do you choose between Kinesis Data Streams and SQS?

SQS is a managed queue where each message is processed once by a consumer group and removed after processing, and it needs no capacity planning. Kinesis is a log-style stream where many consumers can read the same records independently, replay them within the retention window, and keep order per shard. Pick SQS for work items and Kinesis for high-volume event streams that several consumers analyze or replay.

## 80: How does a Kinesis consumer track its position in a stream?

Each consumer records a checkpoint, a sequence number per shard, so it knows where to resume after a restart. The Lambda event source mapping tracks this position for you, and the Kinesis Client Library stores its checkpoints and shard leases in a DynamoDB table. Within a shard, records are processed in order, so a failed batch blocks that shard until it succeeds or is sent to a failure destination.

## 81: How do CloudFront cache behaviors and origins work together?

An origin is where CloudFront fetches content from, such as an S3 bucket or an ALB. A distribution has one default cache behavior and can add more that match path patterns, such as `/api/*`. Each behavior sets which origin to use, the allowed methods, the cache policy and the origin request policy. This lets one domain serve a static site from S3 and an API from an ALB.

## 82: How do you invalidate content in CloudFront and what does it cost?

An invalidation removes cached objects from edge locations on request. The first 1,000 paths per month are free, and additional paths are billed. Avoid heavy use of invalidations for every deploy. Instead, put a content hash in asset filenames so that a new build gets a new URL, and keep the HTML short-lived, so the cache has to refresh only for the entry page.

## 83: How do you make sure an origin only accepts traffic from CloudFront?

For S3, use Origin Access Control (OAC), which signs the requests CloudFront sends, and set a bucket policy that allows only the distribution. For an ALB or API Gateway origin, add a custom header that CloudFront sends and check it at the origin, or use a managed prefix list in the security group. Without this, anyone who learns the origin address can bypass CloudFront, WAF and caching.

## 84: How do weighted, latency and failover routing differ in Route 53?

Weighted routing splits traffic in fixed proportions across records, such as 90% to the current version and 10% to a new one. Latency-based routing answers each DNS query with the Region that gives the lowest measured latency for that resolver. Failover routing answers with the primary record while its health check passes and switches to the secondary when it fails. These policies can be combined with health checks on every record.

## 85: How do you run a canary release using Route 53 or an ALB?

Route 53 weighted records can send a small share of DNS answers to a new endpoint, but DNS caching makes the shift slow and imprecise, so it is better for coarse moves between Regions. Inside a Region, ALB weighted target groups send an exact percentage of requests to each target group. Pair the weights with CloudWatch alarms on error rate and latency, and roll back by setting the new group's weight to zero.

## 86: How do you use S3 replication for disaster recovery data?

Cross-Region replication (CRR) copies new objects to a bucket in another Region, and same-Region replication (SRR) copies them within a Region. Turn on versioning in both buckets, since replication requires it, and set an IAM role that lets S3 write to the destination. Replication Time Control adds an SLA of 15 minutes for most objects. Replicate deletes only if you need that behavior, because deletes are a common cause of data loss.

## 87: How do you choose between RDS Multi-AZ and Aurora Global Database?

RDS Multi-AZ keeps a synchronous standby in the same Region, which covers an AZ failure with automatic failover but not a regional outage. Aurora Global Database replicates data asynchronously to up to five secondary Regions with typical lag under one second, which supports regional disaster recovery and local reads. Use Multi-AZ for a single-Region high availability need, and Global Database when the RPO and RTO require a second Region.

## 88: How do you build a saga with Step Functions and Lambda?

A saga runs a sequence of local transactions, each with a compensating action that undoes it if a later step fails. Step Functions models the workflow as a state machine with tasks, retries and a `Catch` path for each step, and the compensation runs in a catch state. Standard workflows keep the execution history and suit long-running business processes, and Express workflows suit high-volume, short ones.

## 89: How do you organize IAM for a multi-account setup with least privilege?

Use IAM Identity Center for people, with permission sets that map to job roles, and avoid IAM users in member accounts. Services and CI pipelines assume roles in target accounts, which give temporary credentials. Apply service control policies (SCPs) at the organization or OU level to set guardrails, such as blocking Regions you do not use, and let each team manage its own roles within those limits.

## 90: How does a permissions boundary differ from a service control policy?

A permissions boundary is a managed policy attached to a specific IAM user or role, and it caps the permissions that identity can receive from its own policies. An SCP is attached to an account or OU and caps what every principal in that account can do, including the root user. Use permissions boundaries to let a team create roles safely, and SCPs to set organization-wide limits. Both are deny-or-limit controls, so a grant must pass every layer.

## 91: How do you give a Lambda function secrets and rotate them?

Store the secret in Secrets Manager and grant the function's role `secretsmanager:GetSecretValue` on that secret's ARN. Read the secret at cold start or with the Secrets Manager Lambda extension, and cache it in memory for a short time, so you do not call the API on every invocation. Turn on automatic rotation with a rotation Lambda, and make the app handle the new value after the rotation without a redeploy.

```js
import {
  SecretsManagerClient,
  GetSecretValueCommand,
} from "@aws-sdk/client-secrets-manager";

const sm = new SecretsManagerClient({});
let cached;

export async function getDbPassword() {
  if (!cached) {
    const res = await sm.send(
      new GetSecretValueCommand({ SecretId: process.env.DB_SECRET_ARN }),
    );
    cached = JSON.parse(res.SecretString).password;
  }
  return cached;
}
```

## 92: How do you cut costs on a steady EC2 fleet using Savings Plans and Spot?

Cover the predictable base load with Savings Plans or Reserved Instances, since that load runs all the time. Run the variable and fault-tolerant part on Spot Instances, which can be reclaimed with a two-minute notice, and use a mixed-instances Auto Scaling group that falls back to On-Demand when Spot is short. Pick several instance types and sizes so that one capacity pool dropping does not stop the fleet.

## 93: How do you set up an S3 lifecycle policy for logs?

A lifecycle rule transitions objects to cheaper classes after a set number of days and expires them after the retention period. For access logs, move objects to Standard-IA after 30 days, to Glacier Flexible Retrieval after 90, and delete them after the compliance period ends. Apply rules to a prefix or a tag, so that one rule covers the logs and leaves other data alone.

## 94: How do you monitor a distributed system with CloudWatch and X-Ray?

Set dashboards for the golden signals, such as request rate, errors, latency and saturation, for each service. Create alarms on those metrics that page a person only for user-visible symptoms, and use logs with a request ID for searching. AWS X-Ray traces a request across services, showing where time goes, and the service map shows which dependency is failing. Instrument with OpenTelemetry where you want portability.

## 95: How do you debug 502 and 504 errors from an ALB?

A 502 means the ALB got an invalid or broken response from the target, such as a closed connection, a bad header or a process that crashed. Check the target's keep-alive timeout against the ALB's idle timeout, since a target that closes first causes 502s. A 504 means the target did not respond within the ALB's idle timeout, so look at slow queries, thread pool exhaustion or the timeout setting. Use the ALB access logs and `HTTPCode_ELB_5XX_Count` versus `HTTPCode_Target_5XX_Count` to tell them apart.

## 96: How do you debug Lambda timeouts and throttles?

A timeout means the function ran longer than its configured limit, so check traced durations in X-Ray and the slowest downstream call. Throttling means the account or function hit its concurrency limit, which shows as the `Throttles` metric. Asynchronous invocations retry on throttle, while synchronous callers receive a 429 and must retry. Raise the timeout only after you find the slow call, and set reserved concurrency to protect the rest of the account.

## 97: What causes a DynamoDB ProvisionedThroughputExceededException and how do you handle it?

It occurs when a table or partition gets more reads or writes than its provisioned capacity allows, or when a hot partition exceeds its per-partition limit. The SDK retries with exponential backoff by default. Fix the cause by improving the key design, adding GSIs for hot access patterns, switching to on-demand mode, or enabling auto scaling with a sensible target, rather than only raising retries.

## 98: How do you use cost allocation tags and Cost Explorer?

Apply tags such as `team`, `service` and `environment` to resources through infrastructure as code, and activate them as cost allocation tags in Billing. Cost Explorer then groups spend by tag, service or account, which shows which team drives a cost. Enforce tagging with tag policies or AWS Config rules, because untagged resources cannot be traced back to an owner.

## 99: How do you structure a reusable infrastructure stack with AWS CDK?

Write each part of the system as a construct, a class that bundles related resources, such as a queue with its dead-letter queue and alarm. Compose constructs into stacks, and pass values between them as props rather than hard-coded names. Use separate stacks per environment and per deployment unit, and keep stateful resources in their own stack so a routine deploy cannot replace them.

```js
const { Duration } = require("aws-cdk-lib");
const { Queue } = require("aws-cdk-lib/aws-sqs");
const { Construct } = require("constructs");

class WorkQueue extends Construct {
  constructor(scope, id, { maxAttempts = 5 } = {}) {
    super(scope, id);
    const dlq = new Queue(this, "Dlq", { retentionPeriod: Duration.days(14) });
    this.queue = new Queue(this, "Queue", {
      visibilityTimeout: Duration.seconds(180),
      deadLetterQueue: { queue: dlq, maxReceiveCount: maxAttempts },
    });
  }
}
```

Each construct gets its own dead-letter queue and retry limit, so a stack can reuse the same pattern for every queue.

## 100: How do you deploy with GitHub Actions to AWS without long-lived keys?

Set up an IAM OIDC identity provider for GitHub and create a role whose trust policy allows only the expected repository and branch to assume it. The workflow requests a token with `permissions: id-token: write` and calls `aws-actions/configure-aws-credentials`, which exchanges the token for short-lived credentials. The workflow then runs `cdk deploy` or your deploy command, and no access keys are stored as repository secrets.

# Advanced Questions (101-150)

## 101: How would you design a highly available multi-tier web app on AWS for about 10,000 requests per second?

Put CloudFront in front for static assets and cacheable API responses, then an ALB spread across three AZs for dynamic traffic. The stateless app tier runs on ECS on Fargate or in an EC2 Auto Scaling group, scaled on request count per target. Sessions and hot reads go to ElastiCache, and the primary data goes to Aurora with a writer and several readers, with RDS Proxy in front if the app uses Lambda. I would size the database writes first, since they are the hardest tier to scale, and load-test to find the real limit.

## 102: How would you design a URL shortener that serves about 100 million redirects a day?

Redirects are read-heavy, at roughly 1,200 requests per second on average and much higher at peak, so the redirect path should not touch a database on every call. Serve redirects from CloudFront with cacheable responses, backed by an API Gateway or ALB and a Lambda or Fargate service that reads from DynamoDB with a short cache in ElastiCache. Generate short codes in a separate write path, and use a key-value design where the code is the partition key so each lookup is a single read.

## 103: How would you design an image upload and processing pipeline?

Use presigned S3 URLs so clients upload straight to a bucket, which keeps large payloads out of the API. The S3 `ObjectCreated` event goes to EventBridge, which routes it to a queue that feeds a Lambda function for small images or a Fargate worker for heavy transforms. Write results to a separate bucket and record status in DynamoDB. Add a DLQ for failed transforms, and make the transform idempotent by keying outputs on the source object's version ID.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const s3 = new S3Client({ region: "eu-west-1" });

export function uploadUrlFor(key) {
  const command = new PutObjectCommand({
    Bucket: process.env.UPLOAD_BUCKET,
    Key: key,
    ContentType: "image/jpeg",
  });
  return getSignedUrl(s3, command, { expiresIn: 300 });
}
```

## 104: How would you design a notification system for 10 million users?

Separate the event intake from delivery. Producers publish to an SNS topic or EventBridge bus, and each channel, such as email, push and SMS, has its own SQS queue with consumers that Lambda or Fargate scale independently. Store preferences and templates in DynamoDB, and rate-limit each provider in the consumer so that one provider's quota does not block the rest. Track delivery status per user, and use a DLQ with alerting for failures.

## 105: How would you design a real-time chat application on AWS?

Clients keep a WebSocket connection through API Gateway WebSocket APIs, which store connection IDs and route each message to a Lambda handler. Connection IDs and recent messages live in DynamoDB, with the partition key as the room or conversation ID so a room's history is one query. Use ElastiCache for presence and fan-out state with a short TTL. For a very large fleet, a Fargate service with its own WebSocket server and a Redis pub/sub layer can replace Lambda, which keeps connections warm and avoids per-message invoke costs.

## 106: How would you make order processing idempotent across services?

Every command carries a client-generated idempotency key, which the order service stores with a conditional write in DynamoDB, so a retry returns the stored result instead of creating a second order. Events carry the same key, and each consumer records processed keys in its own table within the same transaction as its side effect. Exactly-once effects come from idempotent handlers on top of at-least-once delivery, because no queue gives exactly-once delivery on its own.

## 107: How would you design a data lake on S3 for analytics?

Land raw data in an S3 bucket partitioned by source and date, and convert it to columnar Parquet or Iceberg in a curated zone. AWS Glue crawls and catalogs the tables, and Amazon Athena queries them with SQL, paying per data scanned, so partitioning and columnar formats cut both cost and latency. Lake Formation governs who can read which columns and rows. Use S3 lifecycle rules to move old raw data to colder storage.

## 108: How would you design a clickstream analytics pipeline?

Browsers or mobile apps send events to an API that writes to Kinesis Data Streams, which gives ordering per user and room for multiple consumers. Kinesis Data Firehose batches the stream into S3 as Parquet with dynamic partitioning by date, and a second consumer computes near-real-time aggregates with Managed Service for Apache Flink. Load the aggregates into Redshift or S3 for dashboards, and keep the raw events for replay.

## 109: How would you design a multi-Region active-active API with DynamoDB global tables?

Deploy the same stack in each Region, put Route 53 latency routing or a Global Accelerator in front, and use DynamoDB global tables so each Region reads and writes locally. Replication is asynchronous, so the design must tolerate lag and conflicts, and every write should be safe to apply twice. Keep data that must be strongly consistent, such as a payment balance, in one home Region, because global tables resolve conflicts by last writer wins.

## 110: How would you design a warm standby disaster recovery setup for an RDS-backed app with a 15-minute RTO?

Run a scaled-down copy of the full stack in a second Region that is always on, with the app tier at a fraction of production capacity and autoscaling ready to scale it. Use an Aurora Global Database or cross-Region read replica for data with a short RPO, and replicate S3 buckets and critical config. During a failure, promote the secondary database, scale the standby, and move traffic with Route 53 failover records. Practice the runbook, since a 15-minute RTO depends on the promotion and DNS steps going as planned.

## 111: How would you design a pilot light disaster recovery setup for a containerized app?

The pilot light keeps the data layer and the minimum core running in the second Region, for example a replicated database, the container images in ECR, and the infrastructure definitions in version control. The app tier is defined but scaled to zero. On failover, the runbook starts the compute with IaC, scales the service, and switches DNS. The RTO is measured in tens of minutes, and the cost is low because most compute is off until needed.

## 112: How do you build a backup strategy with AWS Backup across accounts?

Create a backup plan in AWS Backup with rules for frequency and retention, and assign resources by tag, so new resources are covered without manual steps. Send copies to a separate backup account or vault with its own access policy, which protects backups if the source account is compromised. Use vault lock to make backups immutable for a fixed period, and test restores on a schedule, because a backup that has never been restored is an assumption and not a control.

## 113: How does Aurora's storage design affect failover time and replica lag?

Aurora separates compute from a shared, distributed storage layer that replicates six copies across three AZs. Replicas read the same storage, so their lag is usually small and comes from page cache and redo application rather than a full data copy. On failover, Aurora promotes a replica that already sees the storage, which usually takes well under a minute. The trade-off is that a long-running query on a replica can delay its view of the data, so keep reporting queries on their own reader.

## 114: How do DynamoDB global tables resolve write conflicts?

Global tables use last writer wins, based on the timestamp of each item version, so the write with the latest timestamp overwrites the others on every Region. The result is consistent across Regions once replication catches up, but a write that loses is silently discarded. Model data so that concurrent updates touch different attributes or items, use condition expressions to block stale writes where the business needs them, and avoid counters that all Regions update at once.

## 115: What are the main failure modes of a single-Region deployment?

A single Region can fail in several ways: one AZ going down, a regional service disruption, a bad deploy that breaks every instance, a throttled dependency or a control-plane issue that stops scaling. Multi-AZ covers the first case, while the others need controlled rollouts, quotas with headroom and a plan for a second Region. Name the failure modes in the design review and the mitigation for each, instead of treating "multi-AZ" as the full answer.

## 116: What is a cell-based architecture and when would you adopt it?

A cell is a complete, isolated copy of the service stack that serves a fixed share of users, and a thin router assigns each user to a cell. A bad change or an overload affects only the cells it reaches, which reduces the blast radius. Teams adopt it when one shared stack is too large to fail safely, as with a service that serves millions of users. The costs are routing logic, per-cell operations and capacity planning per cell.

## 117: What is static stability and how does it shape a design?

A statically stable system keeps working during a failure without needing to make new control-plane calls, such as launching instances or changing DNS. For example, an EC2 fleet sized to handle the failure of one AZ keeps serving even if the Auto Scaling API is impaired. The design rule is to pre-provision enough capacity and keep the data plane independent of the control plane, so recovery does not depend on the thing that broke.

## 118: How do you avoid thundering herds when clients retry?

Use exponential backoff with full jitter, so retries from many clients spread over time instead of arriving together. The AWS SDKs retry throttled and transient errors this way by default, and you can tune the retry strategy and max attempts in the client config. Pair retries with circuit breakers or a concurrency cap, so a struggling dependency gets less traffic instead of more, and avoid retrying non-idempotent calls without an idempotency key.

## 119: How do you design around service quotas for Lambda, API Gateway and DynamoDB?

Start by listing the quotas that apply, such as Lambda account concurrency, API Gateway request rates and DynamoDB per-partition limits, and check the values in Service Quotas. Request increases early for predictable growth, and use reserved concurrency or usage plans to share capacity fairly. Add a queue in front of the throttled service so bursts are smoothed instead of rejected, and alarm on throttle metrics before users notice.

## 120: What is blast radius and how do you reduce it in AWS accounts?

Blast radius is how much of the system one failure, bad change or compromised credential can damage. Reduce it by isolating workloads into separate accounts and Regions, using separate IAM roles per service, deploying in waves across cells or AZs, and keeping shared resources small. Each boundary, such as an account or a cell, should be a place where a failure can stop without spreading.

## 121: How would you design zero-trust connectivity between internal services?

Authenticate every service call and authorize it against a policy, rather than trusting anything inside the VPC. VPC Lattice gives service-to-service connectivity with IAM-based authorization and encryption in transit, and PrivateLink exposes a service to other VPCs without routing through the internet. Use mutual TLS where the calling service runs outside AWS, and log every call so an audit can show who called what.

## 122: How do you use IAM Identity Center for workforce access?

IAM Identity Center connects a company identity provider, such as Okta or Microsoft Entra ID, to AWS accounts through SAML or SCIM. People sign in once and get short-lived role sessions in each account through permission sets. This removes IAM users and long-lived keys for people, and offboarding becomes a single change in the identity provider.

## 123: How do you handle encryption at rest and in transit across S3, RDS and DynamoDB?

S3, RDS and DynamoDB encrypt data at rest, with KMS keys or AWS-managed keys, and you should choose customer-managed KMS keys when you need key policies and audit control. Enforce TLS for all connections with a bucket policy that denies `aws:SecureTransport` false, and require SSL on the database, using `rds.force_ssl` for PostgreSQL or `require_secure_transport` for MySQL. Turn on automatic rotation for customer-managed KMS keys, which rotates the key material yearly by default and can be set to a custom period.

## 124: How do you detect and respond to threats with GuardDuty, Security Hub and AWS Config?

GuardDuty analyzes CloudTrail, VPC flow logs and DNS logs for threats such as credential misuse and crypto mining, and it needs no agents. AWS Config records resource configuration and checks it against rules, such as S3 buckets that are public. Security Hub aggregates findings from these and other services into one view and scores them against standards such as CIS. Route high-severity findings to EventBridge, which triggers a response Lambda or a ticket.

## 125: How does cross-account access work with resource policies and IAM roles?

A caller in account A can reach a resource in account B in two ways: assume a role in B, or use a resource-based policy on the resource that names account A's principal. The request must be allowed by the caller's identity policy and by the resource policy when the resource supports one. For S3 and KMS, both sides must allow the action. Use `aws:PrincipalOrgID` in resource policies to limit access to the organization without listing every account.

## 126: How do you protect a public API with WAF, rate limits and usage plans?

Attach AWS WAF to the API Gateway stage, the ALB or the CloudFront distribution, and use managed rule groups for common attacks such as SQL injection and known bad inputs. Add a rate-based rule keyed on IP address to slow abusive clients. In API Gateway, usage plans and API keys cap the requests per client, but they are an accounting tool, not a security control, so pair them with authentication such as a Cognito or Lambda authorizer.

## 127: What is the confused deputy problem and how do you prevent it?

It happens when a service that acts on your behalf is tricked into using its permissions for another customer's request. A typical case is a third party that asks AWS to assume your role without proving who it works for. The fix is an `sts:ExternalId` condition in the trust policy, which the third party must supply, plus `aws:SourceArn` or `aws:SourceAccount` conditions when an AWS service assumes a role for you.

## 128: How do you build a multi-account landing zone with Control Tower?

AWS Control Tower sets up an organization with a management account, a log archive account and an audit account, and it creates the baseline guardrails through SCPs and AWS Config rules. New accounts come from Account Factory, which provisions them with a standard network and security baseline, and it can be driven from the console or from Account Factory for Terraform. Add your own guardrails and OUs on top, and keep workloads out of the management account.

## 129: How do you give pods IAM permissions on EKS?

Use EKS Pod Identity or IAM Roles for Service Accounts (IRSA) so each pod gets its own role with short-lived credentials, not the node's instance role. Pod Identity associates a Kubernetes service account with an IAM role through an EKS API, and IRSA uses an OIDC provider and an annotated service account. Give each workload the narrowest role it needs, so a compromised pod does not reach other workloads' data.

## 130: How do you deploy an ECS service with zero downtime and a fast rollback?

Use a rolling or blue/green deployment through CodeDeploy, with the ALB holding the old and new target groups. The deployment starts the new tasks, shifts traffic in steps, and watches CloudWatch alarms on errors and latency. If an alarm fires, the deployment rolls back to the previous task definition, which stays available until the deployment finishes. Health checks and a sensible deregistration delay are what make this safe.

## 131: What trade-offs decide between serverless and containers for a high-throughput service?

Serverless scales to zero and charges per request, which is cheap at low or spiky volume, and removes patching and capacity work. Containers on Fargate or EC2 cost less per unit of work at steady high throughput, give longer request lifetimes, and avoid per-invocation overhead and cold starts. The break-even depends on the request rate and duration, so model the cost at your real volume and compare the operational load before choosing.

## 132: How do you estimate and control the cost of a Lambda-heavy system?

The cost is requests plus duration in GB-seconds, so a function that waits on a slow downstream call pays for idle time. Cut duration by batching work, using async calls and right-sizing memory, since more memory also means more CPU. Use Lambda Power Tuning to find the cheapest memory setting, and watch the cost of the services around the functions, such as API Gateway, NAT data transfer and CloudWatch Logs.

## 133: How do you reduce data transfer costs in a multi-AZ and multi-Region design?

Cross-AZ and cross-Region traffic is billed per GB, and NAT processing adds more. Keep chatty services in the same AZ where the design allows it, use gateway endpoints for S3 and DynamoDB, and keep replication to the minimum needed for the RPO. Serve static content from CloudFront so the bytes leave the origin once. Measure the traffic with Cost Explorer's usage type breakdown before optimizing, because the biggest item is often unexpected.

## 134: What does a regional failover runbook for a stateful service include?

The runbook lists the trigger conditions, who decides to fail over, and the exact steps: promote the replica, change the configuration that points to the database, scale the standby compute, switch DNS, and confirm the data is current. It also covers the failback plan, since returning to the primary can lose data written in the secondary. Rehearse the runbook with game days, and record the real time each step takes so the RTO claim is measured rather than guessed.

## 135: How do you keep observability affordable at scale?

Metric cost grows with the number of unique dimension combinations, so avoid putting user IDs or request IDs in metric dimensions and send those to logs or traces. Use structured logs with sampling for high-volume paths, set retention per log group, and send long-term logs to S3 instead of CloudWatch Logs. Trace a fraction of requests with a sampling rule, and keep full traces for errors and slow requests.

## 136: How do you evolve event schemas in EventBridge without breaking consumers?

Use the EventBridge schema registry to discover and version schemas, and treat each event as a public contract. Add fields in a backward-compatible way, and never rename or remove a field in place, since consumers match on it. When a breaking change is needed, publish a new event type or a new version in the detail type, run both for a migration period, and retire the old one once the consumers have moved.

## 137: How do you handle a poison message in an SQS-triggered Lambda?

A poison message fails every time, so it keeps coming back until it reaches the redrive limit. Set a DLQ with a `maxReceiveCount`, and turn on partial batch responses so that Lambda retries only the failed messages in a batch and not the whole batch. Log enough context to replay the message, alarm on DLQ depth, and fix the cause before redriving the messages.

```js
// processOrder is your own business logic and is assumed to exist.
export const handler = async (event) => {
  const batchItemFailures = [];

  for (const record of event.Records) {
    try {
      await processOrder(JSON.parse(record.body));
    } catch (err) {
      console.error("Failed message", record.messageId, err);
      batchItemFailures.push({ itemIdentifier: record.messageId });
    }
  }

  return { batchItemFailures };
};
```

The function must have partial batch responses turned on in the event source mapping (`ReportBatchItemFailures`) for that return value to take effect.

## 138: How do you design an integration with a third-party API that has strict rate limits?

Put the outbound calls behind an SQS queue and limit the consumer's concurrency with reserved concurrency or the event source mapping's maximum concurrency setting, so the send rate stays under the partner's limit. Retry with backoff on 429 responses and respect any `Retry-After` header. Make the calls idempotent with the partner's idempotency key when it offers one, and store the results so that a retry does not double-charge or double-send.

## 139: When do you choose choreography over orchestration, and when should you use Step Functions?

In choreography, each service reacts to events and no single component knows the whole flow, which keeps services decoupled but makes the overall process hard to see. In orchestration, a central workflow calls each step, tracks state and handles retries and compensations. Use choreography for simple, loosely coupled reactions, and Step Functions when a process has several steps, branches, waits or compensations that must be visible and auditable.

## 140: How would you migrate a monolith to AWS using the strangler fig pattern?

Put a routing layer, such as an ALB or API Gateway, in front of the monolith, and move one feature at a time to a new service behind that router. Each new service takes over traffic for its routes, and the monolith handles everything else until it shrinks away. Start with a low-risk, well-bounded feature, and move the data for that feature along with it, since shared databases are the hardest part to split.

## 141: What are the seven Rs of migration?

The seven Rs are retire, retain, rehost, relocate, repurchase, replatform and refactor. Rehosting moves servers as they are, replatforming makes small changes such as moving to a managed database, and refactoring rebuilds the application for the cloud. Retire and retain cover systems you shut down or keep where they are. The right R depends on the business value of each application and how much change it can take.

## 142: How do you set up Route 53 for a multi-Region app with health checks?

Create health checks for each Region's endpoint, using an HTTP check against a real health endpoint rather than just a TCP port. Use latency-based or failover records for the app's hostname, with each record tied to its health check, and set a short TTL so clients pick up changes quickly. Keep the health endpoint honest about dependencies, because a check that only returns 200 hides a broken database.

## 143: How do you choose between CloudFront and Global Accelerator?

CloudFront caches content at the edge and works best for HTTP responses that can be cached or for dynamic content that benefits from TLS and connection reuse at the edge. Global Accelerator gives two static anycast IP addresses and routes TCP and UDP traffic over the AWS global network to the nearest healthy endpoint, with no caching. Pick CloudFront for web content and caching, and Global Accelerator for non-HTTP traffic, static IPs or fast failover across Regions.

## 144: How would you design a rate limiter on AWS with DynamoDB atomic counters?

Store a counter per client and time window as an item, and increment it with an `UpdateItem` that uses `ADD` and a condition expression, so the check and the increment happen atomically. Set a TTL on each window item so old windows expire on their own. For very high request rates, a token bucket in ElastiCache with a Lua script gives lower latency than DynamoDB. Be clear about the rate limit's accuracy, since a distributed counter can admit a few requests over the limit.

## 145: How do you size and scale an Aurora cluster for a traffic spike?

Aurora Serverless v2 scales capacity in fine steps between a minimum and maximum ACU range, which handles spikes without a restart. For a provisioned cluster, add read replicas ahead of the event, and resize the writer before the spike, since changing a provisioned instance's class causes a brief interruption. Load-test to find the writer's limit, and move read traffic and caches off the writer, because writes are the constraint that replicas cannot fix.

## 146: How do you migrate a database to AWS with minimal downtime?

Use AWS Database Migration Service (DMS) with a full load followed by ongoing change data capture, so the target stays in sync while the source keeps running. Run a schema conversion first with AWS Schema Conversion Tool when the engines differ. At cutover, stop writes briefly, let CDC drain, validate the data, and switch the application's connection string. Keep the source in a rollback state until the target has run cleanly for a while.

## 147: How would you design a serverless ticket booking system with seat holds?

Store each seat as a DynamoDB item with a conditional write that moves it from `available` to `held`, so two buyers cannot take the same seat. A hold carries a TTL and an expiry time, and a Step Functions workflow waits for payment, then confirms the seats or releases them after a timeout. Payment callbacks go through EventBridge with idempotency keys, and a reconciliation job checks for seats held without a payment. The seat map for reads comes from a cache that is refreshed on each change.

## 148: What trade-offs guide the choice between DynamoDB, Aurora and self-managed PostgreSQL for a new service?

DynamoDB suits key-based access at any scale with predictable latency and no servers to manage, but it needs the access patterns known up front and makes ad hoc queries hard. Aurora suits relational data with joins, transactions and changing queries, with AWS handling replication and failover. Self-managed PostgreSQL on EC2 gives the most control and extensions, at the cost of patching, backups and failover that your team owns. Pick by the access patterns and the team's operational capacity, not by the database's popularity.

## 149: How do you run a chaos experiment on AWS with Fault Injection Service?

AWS Fault Injection Service (FIS) runs controlled faults such as stopping EC2 instances, throttling an API, or failing an AZ's subnet, with experiment templates and stop conditions tied to CloudWatch alarms. Define a steady-state hypothesis first, such as "checkout error rate stays under 1% when one AZ is lost," and limit the blast radius to a test environment or a small slice of production. The stop condition aborts the run if real users are hurt, and the findings go into a fix list.

## 150: How do you design for data residency and compliance requirements?

Pick Regions that keep the data within the legal boundary, and set S3 bucket and database locations accordingly. Restrict Regions with SCPs so no one can create resources elsewhere, and encrypt data with keys the company controls. Keep logs and backups in the same jurisdiction, and check that managed services used for analytics or support do not move data outside it. AWS Artifact provides audit reports, but the design choices about where data lives are the customer's responsibility.
