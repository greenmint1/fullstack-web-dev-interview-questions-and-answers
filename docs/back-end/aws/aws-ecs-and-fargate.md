# AWS ECS and Fargate Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Amazon ECS and AWS Fargate: 50 easy, 50 moderate and 50 advanced. The answers follow the current ECS API and the Fargate platform versions, and they cover the newer options such as Service Connect, built-in blue/green deployments, ECS Express Mode and ECS Managed Instances.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Amazon ECS?](#1-what-is-amazon-ecs)
- [2: What is AWS Fargate?](#2-what-is-aws-fargate)
- [3: What is the difference between ECS and Fargate?](#3-what-is-the-difference-between-ecs-and-fargate)
- [4: What is a cluster in ECS?](#4-what-is-a-cluster-in-ecs)
- [5: What is a task definition?](#5-what-is-a-task-definition)
- [6: What is a task?](#6-what-is-a-task)
- [7: What is an ECS service?](#7-what-is-an-ecs-service)
- [8: What is the difference between a task and a service?](#8-what-is-the-difference-between-a-task-and-a-service)
- [9: What does the desired count mean for a service?](#9-what-does-the-desired-count-mean-for-a-service)
- [10: What is the difference between the EC2 and Fargate launch types?](#10-what-is-the-difference-between-the-ec2-and-fargate-launch-types)
- [11: What is the ECS capacity provider?](#11-what-is-the-ecs-capacity-provider)
- [12: What is Fargate Spot?](#12-what-is-fargate-spot)
- [13: What is a container image in ECS?](#13-what-is-a-container-image-in-ecs)
- [14: What is Amazon ECR?](#14-what-is-amazon-ecr)
- [15: What is the awsvpc network mode?](#15-what-is-the-awsvpc-network-mode)
- [16: Which network modes does ECS support?](#16-which-network-modes-does-ecs-support)
- [17: What is a task execution role?](#17-what-is-a-task-execution-role)
- [18: What is a task role?](#18-what-is-a-task-role)
- [19: How do containers send logs from ECS to CloudWatch?](#19-how-do-containers-send-logs-from-ecs-to-cloudwatch)
- [20: What is a load balancer used for in an ECS service?](#20-what-is-a-load-balancer-used-for-in-an-ecs-service)
- [21: Why do Fargate services usually use the IP target type?](#21-why-do-fargate-services-usually-use-the-ip-target-type)
- [22: What are the health checks for an ECS task?](#22-what-are-the-health-checks-for-an-ecs-task)
- [23: What does the health check grace period do?](#23-what-does-the-health-check-grace-period-do)
- [24: How do you set environment variables for a container?](#24-how-do-you-set-environment-variables-for-a-container)
- [25: How do you pass a secret to a container without storing it in the task definition?](#25-how-do-you-pass-a-secret-to-a-container-without-storing-it-in-the-task-definition)
- [26: How do you deploy a new version of a service?](#26-how-do-you-deploy-a-new-version-of-a-service)
- [27: What does forceNewDeployment do?](#27-what-does-forcenewdeployment-do)
- [28: How do you change the number of running tasks in a service?](#28-how-do-you-change-the-number-of-running-tasks-in-a-service)
- [29: Show how to update a service's desired count with the AWS SDK for JavaScript v3.](#29-show-how-to-update-a-services-desired-count-with-the-aws-sdk-for-javascript-v3)
- [30: How do you run a one-off task, such as a database migration?](#30-how-do-you-run-a-one-off-task-such-as-a-database-migration)
- [31: Show how to run a one-off Fargate task from Node.js.](#31-show-how-to-run-a-one-off-fargate-task-from-nodejs)
- [32: What is the ECS agent?](#32-what-is-the-ecs-agent)
- [33: What is an ECS container instance?](#33-what-is-an-ecs-container-instance)
- [34: What does CPU and memory mean in a task definition?](#34-what-does-cpu-and-memory-mean-in-a-task-definition)
- [35: Which CPU and memory combinations does Fargate allow?](#35-which-cpu-and-memory-combinations-does-fargate-allow)
- [36: What is ephemeral storage on Fargate?](#36-what-is-ephemeral-storage-on-fargate)
- [37: What are Fargate platform versions?](#37-what-are-fargate-platform-versions)
- [38: Can a Fargate task run on ARM?](#38-can-a-fargate-task-run-on-arm)
- [39: What is the ECS service auto scaling?](#39-what-is-the-ecs-service-auto-scaling)
- [40: Which metrics can an ECS service scale on?](#40-which-metrics-can-an-ecs-service-scale-on)
- [41: What are the main deployment settings of a service?](#41-what-are-the-main-deployment-settings-of-a-service)
- [42: What is the deployment circuit breaker?](#42-what-is-the-deployment-circuit-breaker)
- [43: How do you view the logs of a running container?](#43-how-do-you-view-the-logs-of-a-running-container)
- [44: What is ECS Exec?](#44-what-is-ecs-exec)
- [45: How do you open a shell in a running ECS task?](#45-how-do-you-open-a-shell-in-a-running-ecs-task)
- [46: What is the difference between a service and a standalone task for scheduled work?](#46-what-is-the-difference-between-a-service-and-a-standalone-task-for-scheduled-work)
- [47: What is an ECS task state change event?](#47-what-is-an-ecs-task-state-change-event)
- [48: How do you stop a task that is running?](#48-how-do-you-stop-a-task-that-is-running)
- [49: Why should the app handle SIGTERM?](#49-why-should-the-app-handle-sigterm)
- [50: What happens when a container exits with a non-zero code?](#50-what-happens-when-a-container-exits-with-a-non-zero-code)

### Moderate Questions (51-100)

- [51: How does an ECS rolling update work?](#51-how-does-an-ecs-rolling-update-work)
- [52: Why might a rolling update get stuck?](#52-why-might-a-rolling-update-get-stuck)
- [53: How do you pick between Fargate and EC2 for a service?](#53-how-do-you-pick-between-fargate-and-ec2-for-a-service)
- [54: What is the ECS Express Mode?](#54-what-is-the-ecs-express-mode)
- [55: When would you choose Express Mode over a hand-built service?](#55-when-would-you-choose-express-mode-over-a-hand-built-service)
- [56: What are ECS Managed Instances?](#56-what-are-ecs-managed-instances)
- [57: How are ECS Managed Instances different from the EC2 launch type?](#57-how-are-ecs-managed-instances-different-from-the-ec2-launch-type)
- [58: What is ECS Service Connect?](#58-what-is-ecs-service-connect)
- [59: How does Service Connect work with a client and server service?](#59-how-does-service-connect-work-with-a-client-and-server-service)
- [60: Show a Service Connect block for an ECS service in JSON.](#60-show-a-service-connect-block-for-an-ecs-service-in-json)
- [61: What is the difference between Service Connect and Cloud Map DNS discovery?](#61-what-is-the-difference-between-service-connect-and-cloud-map-dns-discovery)
- [62: How does a service talk to a database inside the VPC?](#62-how-does-a-service-talk-to-a-database-inside-the-vpc)
- [63: Why do Fargate tasks in private subnets need a NAT gateway or VPC endpoints?](#63-why-do-fargate-tasks-in-private-subnets-need-a-nat-gateway-or-vpc-endpoints)
- [64: What does assignPublicIp do for a Fargate task?](#64-what-does-assignpublicip-do-for-a-fargate-task)
- [65: How do you configure a deployment with blue/green in ECS?](#65-how-do-you-configure-a-deployment-with-bluegreen-in-ecs)
- [66: What are the traffic shifting options for ECS blue/green deployments?](#66-what-are-the-traffic-shifting-options-for-ecs-bluegreen-deployments)
- [67: How do you roll back a failed blue/green deployment?](#67-how-do-you-roll-back-a-failed-bluegreen-deployment)
- [68: How is ECS blue/green different from CodeDeploy blue/green?](#68-how-is-ecs-bluegreen-different-from-codedeploy-bluegreen)
- [69: What is the ECS deployment controller?](#69-what-is-the-ecs-deployment-controller)
- [70: What is a capacity provider strategy?](#70-what-is-a-capacity-provider-strategy)
- [71: Show how to set a capacity provider strategy on a service with Node.js.](#71-show-how-to-set-a-capacity-provider-strategy-on-a-service-with-nodejs)
- [72: What is task placement in ECS?](#72-what-is-task-placement-in-ecs)
- [73: How do you spread tasks across Availability Zones?](#73-how-do-you-spread-tasks-across-availability-zones)
- [74: How does ECS pick the subnets for a Fargate task?](#74-how-does-ecs-pick-the-subnets-for-a-fargate-task)
- [75: What is the stop timeout, and how do you change it?](#75-what-is-the-stop-timeout-and-how-do-you-change-it)
- [76: What are container dependencies in a task definition?](#76-what-are-container-dependencies-in-a-task-definition)
- [77: What is the essential flag on a container?](#77-what-is-the-essential-flag-on-a-container)
- [78: How do you run a sidecar container in ECS?](#78-how-do-you-run-a-sidecar-container-in-ecs)
- [79: What is FireLens in ECS?](#79-what-is-firelens-in-ecs)
- [80: How do you store files shared by tasks?](#80-how-do-you-store-files-shared-by-tasks)
- [81: Can Fargate tasks use bind mounts?](#81-can-fargate-tasks-use-bind-mounts)
- [82: What is the difference between the ECS task role and the EC2 instance role?](#82-what-is-the-difference-between-the-ecs-task-role-and-the-ec2-instance-role)
- [83: How do containers get AWS credentials in ECS?](#83-how-do-containers-get-aws-credentials-in-ecs)
- [84: How do you restrict outbound traffic from a Fargate task?](#84-how-do-you-restrict-outbound-traffic-from-a-fargate-task)
- [85: How do you use a private registry in ECS?](#85-how-do-you-use-a-private-registry-in-ecs)
- [86: How do you handle configuration that changes between environments?](#86-how-do-you-handle-configuration-that-changes-between-environments)
- [87: How do you set up a load balancer for a service in CloudFormation or CDK terms?](#87-how-do-you-set-up-a-load-balancer-for-a-service-in-cloudformation-or-cdk-terms)
- [88: What is the ECS scheduling behavior with the daemon scheduling strategy?](#88-what-is-the-ecs-scheduling-behavior-with-the-daemon-scheduling-strategy)
- [89: How do you troubleshoot a task that will not start?](#89-how-do-you-troubleshoot-a-task-that-will-not-start)
- [90: What does CannotPullContainerError usually mean?](#90-what-does-cannotpullcontainererror-usually-mean)
- [91: How do you find out why a service keeps restarting tasks?](#91-how-do-you-find-out-why-a-service-keeps-restarting-tasks)
- [92: What does exit code 137 mean in ECS?](#92-what-does-exit-code-137-mean-in-ecs)
- [93: How do you size CPU and memory for a service?](#93-how-do-you-size-cpu-and-memory-for-a-service)
- [94: What does the ECS Container Insights feature give you?](#94-what-does-the-ecs-container-insights-feature-give-you)
- [95: How do you use the AWS CLI to list services and their status?](#95-how-do-you-use-the-aws-cli-to-list-services-and-their-status)
- [96: How do you check a deployment in progress with the SDK?](#96-how-do-you-check-a-deployment-in-progress-with-the-sdk)
- [97: Show how to wait for a service to become stable with Node.js.](#97-show-how-to-wait-for-a-service-to-become-stable-with-nodejs)
- [98: What is an ECS task definition family?](#98-what-is-an-ecs-task-definition-family)
- [99: How do you clean up old task definition revisions?](#99-how-do-you-clean-up-old-task-definition-revisions)
- [100: How do you handle a rollback in a CI pipeline?](#100-how-do-you-handle-a-rollback-in-a-ci-pipeline)

### Advanced Questions (101-150)

- [101: How does the ECS control plane schedule a task?](#101-how-does-the-ecs-control-plane-schedule-a-task)
- [102: What is the Fargate isolation model?](#102-what-is-the-fargate-isolation-model)
- [103: What are the limits of Fargate that matter for design?](#103-what-are-the-limits-of-fargate-that-matter-for-design)
- [104: How does ECS handle the lifecycle of a task on Fargate during a host failure?](#104-how-does-ecs-handle-the-lifecycle-of-a-task-on-fargate-during-a-host-failure)
- [105: How do you design a service for graceful draining?](#105-how-do-you-design-a-service-for-graceful-draining)
- [106: What is the difference between an ALB deregistration delay and the stop timeout?](#106-what-is-the-difference-between-an-alb-deregistration-delay-and-the-stop-timeout)
- [107: How does Service Connect use Envoy?](#107-how-does-service-connect-use-envoy)
- [108: What traffic controls does Service Connect give you?](#108-what-traffic-controls-does-service-connect-give-you)
- [109: What is the Service Connect blue/green test traffic header?](#109-what-is-the-service-connect-bluegreen-test-traffic-header)
- [110: How does ECS handle the Service Connect namespace and Cloud Map?](#110-how-does-ecs-handle-the-service-connect-namespace-and-cloud-map)
- [111: What are the tradeoffs of an internal ALB versus Service Connect?](#111-what-are-the-tradeoffs-of-an-internal-alb-versus-service-connect)
- [112: How do you design a multi-service app on ECS with secure communication?](#112-how-do-you-design-a-multi-service-app-on-ecs-with-secure-communication)
- [113: What does the ECS task networking look like with multiple ENIs?](#113-what-does-the-ecs-task-networking-look-like-with-multiple-enis)
- [114: How do you handle IP exhaustion in a large Fargate cluster?](#114-how-do-you-handle-ip-exhaustion-in-a-large-fargate-cluster)
- [115: What are the security risks of the task role and how do you reduce them?](#115-what-are-the-security-risks-of-the-task-role-and-how-do-you-reduce-them)
- [116: What does the task execution role need, and what are the risks?](#116-what-does-the-task-execution-role-need-and-what-are-the-risks)
- [117: How does ECS protect the secrets injected into a container?](#117-how-does-ecs-protect-the-secrets-injected-into-a-container)
- [118: How do you use ECS Exec securely?](#118-how-do-you-use-ecs-exec-securely)
- [119: How do you keep a container image secure in ECS?](#119-how-do-you-keep-a-container-image-secure-in-ecs)
- [120: Can you run containers as a non-root user in a Fargate task?](#120-can-you-run-containers-as-a-non-root-user-in-a-fargate-task)
- [121: How do you design a worker service that processes an SQS queue?](#121-how-do-you-design-a-worker-service-that-processes-an-sqs-queue)
- [122: How do you scale a service on queue depth correctly?](#122-how-do-you-scale-a-service-on-queue-depth-correctly)
- [123: How do you run a Fargate Spot worker safely?](#123-how-do-you-run-a-fargate-spot-worker-safely)
- [124: What are the cost drivers of an ECS Fargate workload?](#124-what-are-the-cost-drivers-of-an-ecs-fargate-workload)
- [125: How do you compare the cost of Fargate and EC2 for a steady workload?](#125-how-do-you-compare-the-cost-of-fargate-and-ec2-for-a-steady-workload)
- [126: How do you use Savings Plans with ECS?](#126-how-do-you-use-savings-plans-with-ecs)
- [127: What is the cost effect of a 60 second stop timeout on deployments?](#127-what-is-the-cost-effect-of-a-60-second-stop-timeout-on-deployments)
- [128: How do you design for zero-downtime deployments on ECS?](#128-how-do-you-design-for-zero-downtime-deployments-on-ecs)
- [129: Why do database migrations need special care during an ECS deployment?](#129-why-do-database-migrations-need-special-care-during-an-ecs-deployment)
- [130: How does the deployment circuit breaker decide to fail a deployment?](#130-how-does-the-deployment-circuit-breaker-decide-to-fail-a-deployment)
- [131: What are the limits of built-in ECS blue/green compared with CodeDeploy?](#131-what-are-the-limits-of-built-in-ecs-bluegreen-compared-with-codedeploy)
- [132: How do you test a blue/green deployment before shifting all traffic?](#132-how-do-you-test-a-bluegreen-deployment-before-shifting-all-traffic)
- [133: What metrics should you watch during a canary deployment?](#133-what-metrics-should-you-watch-during-a-canary-deployment)
- [134: How do you handle long-running connections during a deployment?](#134-how-do-you-handle-long-running-connections-during-a-deployment)
- [135: How does ECS react when a task fails the load balancer health check but the container is healthy?](#135-how-does-ecs-react-when-a-task-fails-the-load-balancer-health-check-but-the-container-is-healthy)
- [136: What is a good health check design for an ECS service?](#136-what-is-a-good-health-check-design-for-an-ecs-service)
- [137: How do you monitor ECS services in production?](#137-how-do-you-monitor-ecs-services-in-production)
- [138: How do you trace requests across ECS services with OpenTelemetry?](#138-how-do-you-trace-requests-across-ecs-services-with-opentelemetry)
- [139: What is the risk of putting many services in one task?](#139-what-is-the-risk-of-putting-many-services-in-one-task)
- [140: How do you handle a region outage with ECS?](#140-how-do-you-handle-a-region-outage-with-ecs)
- [141: What does an ECS Managed Instances design look like for a GPU workload?](#141-what-does-an-ecs-managed-instances-design-look-like-for-a-gpu-workload)
- [142: When would you pick ECS on EC2 with your own Auto Scaling group over Managed Instances?](#142-when-would-you-pick-ecs-on-ec2-with-your-own-auto-scaling-group-over-managed-instances)
- [143: What happens to running tasks when a capacity provider scales in?](#143-what-happens-to-running-tasks-when-a-capacity-provider-scales-in)
- [144: How do you set up draining on an EC2 container instance?](#144-how-do-you-set-up-draining-on-an-ec2-container-instance)
- [145: How do you design the failover of a stateful app on ECS?](#145-how-do-you-design-the-failover-of-a-stateful-app-on-ecs)
- [146: How do you use EFS with ECS for data that must persist?](#146-how-do-you-use-efs-with-ecs-for-data-that-must-persist)
- [147: What are the main reasons a service ends up with tasks stuck in the PROVISIONING state?](#147-what-are-the-main-reasons-a-service-ends-up-with-tasks-stuck-in-the-provisioning-state)
- [148: How do you migrate a service from EC2 to Fargate without downtime?](#148-how-do-you-migrate-a-service-from-ec2-to-fargate-without-downtime)
- [149: How do you think about the ECS upgrade path for the agent and platform versions?](#149-how-do-you-think-about-the-ecs-upgrade-path-for-the-agent-and-platform-versions)
- [150: How would you design an ECS platform for a team of 30 engineers running 200 services?](#150-how-would-you-design-an-ecs-platform-for-a-team-of-30-engineers-running-200-services)

---

# Easy Questions (1-50)

## 1: What is Amazon ECS?

Amazon Elastic Container Service (ECS) is a container orchestration service from AWS. You describe the containers you want to run, and ECS starts them, keeps the number you asked for running, restarts the ones that fail and connects them to load balancers and other AWS services.

## 2: What is AWS Fargate?

Fargate is a serverless compute engine for containers. You give ECS a task definition with the CPU and memory it needs, and AWS runs the container without you managing EC2 instances. You do not patch, scale or size the servers behind the containers.

## 3: What is the difference between ECS and Fargate?

ECS is the orchestrator. It decides what runs, where it runs and how many copies run. Fargate is one place where ECS can run your containers. The other place is EC2 instances that you own or that ECS manages for you. So you can use ECS with Fargate, or ECS with EC2, and the API you use to define your app stays the same.

## 4: What is a cluster in ECS?

A cluster is a logical group of tasks and services. It is the place where your workloads live. A cluster can hold EC2 capacity, Fargate capacity or both. Creating a cluster does not cost anything by itself. You pay for the compute and resources the tasks use.

## 5: What is a task definition?

A task definition is a JSON document that describes one or more containers. It holds the image, CPU and memory, ports, environment variables, log settings, IAM roles and volumes. It is versioned. Each time you register a change, ECS creates a new revision such as `api:12`.

## 6: What is a task?

A task is a running instance of a task definition. It is one or more containers that run together on the same host or, on Fargate, in the same isolated environment. A task can run once, as a batch job, or it can be started by a service.

## 7: What is an ECS service?

A service keeps a set number of tasks running from one task definition. If a task stops or fails a health check, the service starts a replacement. A service can also register its tasks with a load balancer, scale the task count and roll out a new task definition revision.

## 8: What is the difference between a task and a service?

A task runs a workload once. A service keeps a desired number of tasks running all the time. Use a service for web APIs and workers that must stay up. Use a standalone task, started with RunTask, for batch jobs, one-off scripts or database migrations.

## 9: What does the desired count mean for a service?

The desired count is the number of tasks you want the service to keep running. ECS compares the desired count with the number of running tasks and starts or stops tasks to match it. If you set the desired count to 4 and one task crashes, ECS starts a new one.

## 10: What is the difference between the EC2 and Fargate launch types?

With the EC2 launch type, the tasks run on EC2 instances that are registered to your cluster, so you manage the instance size, the AMI and the patching. With Fargate, you only define CPU and memory per task, and AWS provides the underlying capacity. Fargate costs more per unit of compute in many cases, but it removes the server work.

## 11: What is the ECS capacity provider?

A capacity provider is a named source of compute for a cluster. The built-in ones are FARGATE and FARGATE_SPOT. You can also create EC2 capacity providers that link to an Auto Scaling group. Capacity providers let a service say where its tasks should run and how they should be split across sources.

## 12: What is Fargate Spot?

Fargate Spot runs tasks on spare Fargate capacity at a lower price. AWS can stop a Spot task with a two-minute warning when it needs the capacity back. Use it for batch jobs, workers and anything that can handle being stopped and restarted. Do not use it alone for a user-facing service that must always be up.

## 13: What is a container image in ECS?

A container image is the packaged file system and startup settings your container runs from. ECS pulls it from a registry such as Amazon Elastic Container Registry (ECR), Docker Hub or another registry you can reach. The task definition points to the image by URI, and a tag or digest selects the version.

## 14: What is Amazon ECR?

Amazon Elastic Container Registry (ECR) is a private container registry from AWS. You push images to it, and ECS pulls them over the AWS network with IAM permissions. ECR also supports image scanning, lifecycle rules that delete old images and cross-region replication.

## 15: What is the awsvpc network mode?

awsvpc gives each task its own elastic network interface (ENI) with its own private IP address inside your VPC. Security groups apply to the task directly. Fargate requires this mode. It is the mode you should use for most new services on EC2 too.

## 16: Which network modes does ECS support?

ECS supports awsvpc, bridge, host and none. Fargate supports only awsvpc. Bridge mode uses Docker's virtual network on the EC2 host and maps container ports to host ports. Host mode uses the host's network directly. None turns off external networking for the task.

## 17: What is a task execution role?

The task execution role is the IAM role that the ECS agent uses to set up the task. It pulls the image from ECR, creates the log stream in CloudWatch Logs and reads secrets for the container at startup. It is not the role your app code uses.

## 18: What is a task role?

The task role is the IAM role that your application code uses when it calls AWS services. For example, if your code writes to an S3 bucket, the task role must allow that. Give each service its own task role with only the permissions it needs.

## 19: How do containers send logs from ECS to CloudWatch?

Set the log driver in the task definition to awslogs and give it a log group, a region and a stream prefix. The task execution role needs permission to write to that log group. Logs then appear in CloudWatch Logs without you running a log agent.

## 20: What is a load balancer used for in an ECS service?

A load balancer spreads incoming traffic across the healthy tasks of a service. An Application Load Balancer (ALB) works at HTTP and HTTPS level and routes by path or host. A Network Load Balancer (NLB) works at TCP and UDP level. The service registers its tasks in a target group, and the load balancer sends traffic to them.

## 21: Why do Fargate services usually use the IP target type?

Each Fargate task has its own ENI and IP address, so the target group must use target type ip. The instance target type, which points at EC2 instance IDs, does not work for awsvpc tasks because the tasks do not sit on a shared host IP.

## 22: What are the health checks for an ECS task?

There are two kinds. A container health check is a command defined in the task definition, such as a curl to a local endpoint, and ECS uses it to mark the container healthy or unhealthy. A load balancer health check is an HTTP or TCP probe from the target group. If either fails, ECS can replace the task.

## 23: What does the health check grace period do?

The health check grace period tells the service to ignore failed load balancer health checks for a set number of seconds after a task starts. Use it when your app takes time to boot, so the service does not kill a task that is still starting up.

## 24: How do you set environment variables for a container?

Add them to the environment list of the container definition in the task definition, as name and value pairs. For values that should not sit in plain text, such as passwords, use the secrets list instead. Each secret points to an AWS Secrets Manager secret or an SSM Parameter Store parameter by ARN.

## 25: How do you pass a secret to a container without storing it in the task definition?

Put the secret in AWS Secrets Manager or SSM Parameter Store. In the container definition, add a secrets entry with a name and a valueFrom ARN. ECS reads the secret at task start using the task execution role and sets it as an environment variable. The value never appears in the task definition text.

## 26: How do you deploy a new version of a service?

Register a new task definition revision with the new image tag, then update the service to use it. ECS starts new tasks, waits for them to pass health checks, then stops the old tasks. You can do it in the console, the AWS CLI or the SDK, for example with UpdateServiceCommand from @aws-sdk/client-ecs.

## 27: What does forceNewDeployment do?

When you set forceNewDeployment to true in an UpdateService call, ECS starts a new deployment even if the task definition has not changed. People use it to pick up a new version of an image that has the same tag, or to restart tasks after a secret changes.

## 28: How do you change the number of running tasks in a service?

Update the desired count of the service. You can do this in the console, with the AWS CLI using aws ecs update-service --desired-count, or with the SDK. ECS adds or removes tasks to match the new number.

## 29: Show how to update a service's desired count with the AWS SDK for JavaScript v3.

```javascript
import { ECSClient, UpdateServiceCommand } from "@aws-sdk/client-ecs";

const client = new ECSClient({ region: "us-east-1" });

await client.send(
  new UpdateServiceCommand({
    cluster: "prod",
    service: "api",
    desiredCount: 4,
  }),
);
```

## 30: How do you run a one-off task, such as a database migration?

Call RunTask with the cluster, the task definition and the launch type or capacity provider. For awsvpc tasks, also pass the subnets and security groups. The task runs once and stops when the container exits. You can check the exit code with DescribeTasks.

## 31: Show how to run a one-off Fargate task from Node.js.

```javascript
import { ECSClient, RunTaskCommand } from "@aws-sdk/client-ecs";

const client = new ECSClient({ region: "us-east-1" });

const result = await client.send(
  new RunTaskCommand({
    cluster: "prod",
    taskDefinition: "db-migrate:3",
    launchType: "FARGATE",
    count: 1,
    networkConfiguration: {
      awsvpcConfiguration: {
        subnets: ["subnet-0abc1234"],
        securityGroups: ["sg-0abc1234"],
        assignPublicIp: "DISABLED",
      },
    },
  }),
);

console.log(result.tasks?.[0]?.taskArn);
```

## 32: What is the ECS agent?

The ECS agent is a process that runs on each EC2 container instance. It registers the instance with the cluster, starts and stops containers as ECS asks, and reports task status back. Fargate does not have this agent on your side, because AWS runs it for you.

## 33: What is an ECS container instance?

A container instance is an EC2 instance that has the ECS agent running and is registered to a cluster. Tasks on the EC2 launch type run on container instances. Fargate has no container instances that you can see or manage.

## 34: What does CPU and memory mean in a task definition?

The task-level CPU and memory values set how much compute the whole task can use. The container-level values set limits for each container. On Fargate, you must set task-level CPU and memory, and each pair must be one of the allowed combinations, such as 0.5 vCPU with 1 GB.

## 35: Which CPU and memory combinations does Fargate allow?

Fargate allows fixed pairs. For example, 0.25 vCPU works with 0.5 GB, 1 GB or 2 GB of memory, and 1 vCPU works with memory from 2 GB up to 8 GB in 1 GB steps. Larger sizes allow more memory per vCPU. Check the current table in the AWS docs because Fargate has added larger sizes over time.

## 36: What is ephemeral storage on Fargate?

Ephemeral storage is the temporary disk space a Fargate task gets. Every task has 20 GiB by default on platform version 1.4.0 or later. You can raise it up to 200 GiB in the task definition. The data is lost when the task stops.

## 37: What are Fargate platform versions?

Platform versions are the runtime versions of the Fargate environment, such as 1.4.0 and newer. A newer version brings updates to the kernel, the container runtime and the networking stack. A service set to LATEST uses the newest version. Pin a version when you need the environment to stay the same across deployments.

## 38: Can a Fargate task run on ARM?

Yes. Fargate supports ARM64 on the Graviton processors. Set runtimePlatform with cpuArchitecture set to ARM64 in the task definition, and build your image for ARM. ARM tasks often cost less for the same work, but the image must match the architecture.

## 39: What is the ECS service auto scaling?

Service auto scaling changes the desired count of a service based on a metric. It uses Application Auto Scaling behind the scenes. The usual setup is target tracking, where you name a metric such as average CPU utilization of 60 percent, and the service adds or removes tasks to stay near that value.

## 40: Which metrics can an ECS service scale on?

The common ones are average CPU utilization and average memory utilization of the service. You can also scale on the ALB request count per target, which is often a better signal for web apps. Custom metrics from CloudWatch work too, for example queue depth for a worker.

## 41: What are the main deployment settings of a service?

The two main settings are minimumHealthyPercent and maximumPercent. The first sets how many tasks must stay healthy during a deployment, as a percent of the desired count. The second sets the upper limit of tasks, also as a percent. Together they control how much capacity you keep while the rollout runs.

## 42: What is the deployment circuit breaker?

The deployment circuit breaker stops a rolling deployment that keeps failing. When new tasks fail repeatedly, ECS marks the deployment as failed. You can also enable rollback, which sends the service back to the last working task definition.

## 43: How do you view the logs of a running container?

Open the log group in CloudWatch Logs and find the stream for the task. The stream name uses the prefix you set in the task definition, the container name and the task ID. You can also use the AWS CLI command aws logs tail with the log group name.

## 44: What is ECS Exec?

ECS Exec lets you run a command inside a running container, similar to docker exec. It uses AWS Systems Manager Session Manager under the hood. You enable it on the service or task, the task role needs the right SSM permissions, and ECS adds the SSM agent to the container at start, so the image does not need it. Use it for debugging, not for routine access.

## 45: How do you open a shell in a running ECS task?

Enable ECS Exec on the service, then run aws ecs execute-command with the cluster, the task ID, the container name and the command /bin/sh. The command needs the Session Manager plugin installed on your machine. Log access is recorded in CloudTrail.

## 46: What is the difference between a service and a standalone task for scheduled work?

A scheduled job that runs every night is usually a standalone task started by an EventBridge Scheduler or EventBridge rule, not a service. A service would keep restarting the job after it finished. EventBridge can call RunTask on a schedule with the same task definition.

## 47: What is an ECS task state change event?

ECS sends events to Amazon EventBridge when a task starts, stops or changes state, and when a service deployment changes. You can create a rule that matches these events and send them to a target such as a Lambda function or an SNS topic. This is how many teams alert on failed tasks.

## 48: How do you stop a task that is running?

Call StopTask with the cluster and the task ARN. ECS sends SIGTERM to the container, waits for the stop timeout, and then sends SIGKILL if the container has not exited. The default stop timeout is 30 seconds, and Fargate allows up to 120 seconds.

## 49: Why should the app handle SIGTERM?

ECS sends SIGTERM when it stops a task during a deployment, a scale-in or a node drain. If your app catches it, it can finish current requests, close database connections and flush logs. If it ignores the signal, ECS kills the process after the stop timeout, and in-flight requests fail.

## 50: What happens when a container exits with a non-zero code?

The task stops, and the exit code is stored on the container. If the task is part of a service, the service starts a new task to replace it. A standalone task stays stopped, and you can check the reason and exit code with DescribeTasks.

# Moderate Questions (51-100)

## 51: How does an ECS rolling update work?

ECS starts new tasks from the new task definition while the old ones keep serving traffic. It waits for the new tasks to become healthy and registered with the load balancer, then stops old tasks. The minimumHealthyPercent and maximumPercent settings decide how many tasks can be stopped or started at once.

## 52: Why might a rolling update get stuck?

The most common causes are a failing health check, a task that cannot pull its image, a missing secret or a subnet with no route to the internet or to ECR. Look at the service events tab and the stopped task reasons. A tight maximumPercent with a low minimumHealthyPercent can also slow the rollout.

## 53: How do you pick between Fargate and EC2 for a service?

Pick Fargate when you want to avoid managing servers, when workloads are spiky or when the team is small. Pick EC2 when you need GPUs, privileged containers, host networking, a lot of steady load where reserved capacity is cheaper, or custom AMIs. Many teams start on Fargate and move only the heavy services later.

## 54: What is the ECS Express Mode?

ECS Express Mode is a way to deploy a containerized web app with one API call or console flow. It creates the Fargate service, an Application Load Balancer with TLS, auto scaling, monitoring and networking for you, and gives the app a public URL. It suits teams that want a working service quickly without writing all the infrastructure code.

## 55: When would you choose Express Mode over a hand-built service?

Choose Express Mode for a single web service with simple needs, such as a small API or a prototype. Build the service by hand when you need a custom load balancer setup, several services that talk through a shared network, specific IAM rules or a non-standard deployment flow. Express Mode is a starting point, and you can still update the resources it creates.

## 56: What are ECS Managed Instances?

ECS Managed Instances is an EC2-backed compute option where AWS launches, patches and replaces the EC2 instances for your cluster. You still get EC2 pricing and instance choice, including GPUs and other hardware that Fargate does not offer, but you do not run the Auto Scaling group or the AMI pipeline yourself.

## 57: How are ECS Managed Instances different from the EC2 launch type?

With the classic EC2 launch type, you own the Auto Scaling group, the AMI, the ECS agent version and the patching schedule. With Managed Instances, AWS handles those tasks and picks instances that fit the task requirements. You still pay for the instances, and you can still use the EC2 features that need host access.

## 58: What is ECS Service Connect?

Service Connect is a built-in way for services in the same ECS cluster or namespace to call each other by a short name. ECS runs an Envoy proxy beside each task, and it uses AWS Cloud Map for the namespace. It gives you connection metrics, retries and timeouts, and it avoids a separate service mesh.

## 59: How does Service Connect work with a client and server service?

The server service sets a port name and a discovery name in its service configuration, and it can set a client alias. A client service enables Service Connect and lists the namespace. The client then calls a name such as http://orders:8080, and the proxy sends the request to a healthy task of the orders service.

## 60: Show a Service Connect block for an ECS service in JSON.

```json
{
  "serviceName": "orders",
  "cluster": "prod",
  "taskDefinition": "orders:7",
  "desiredCount": 2,
  "serviceConnectConfiguration": {
    "enabled": true,
    "namespace": "internal",
    "services": [
      {
        "portName": "http",
        "discoveryName": "orders",
        "clientAliases": [{ "port": 8080, "dnsName": "orders" }]
      }
    ]
  }
}
```

## 61: What is the difference between Service Connect and Cloud Map DNS discovery?

Cloud Map DNS discovery gives each task a DNS record, and clients resolve that name themselves. It does not do retries, timeouts or connection metrics. Service Connect adds an Envoy proxy that handles those things and provides metrics per service. Service Connect is the better fit when you want traffic handling without changing the app.

## 62: How does a service talk to a database inside the VPC?

Put the tasks in private subnets with a security group that allows the database port from the task security group. Give the database security group an inbound rule that allows traffic from the task security group ID, not an IP range. Store the database password in Secrets Manager and pass it to the container as a secret.

## 63: Why do Fargate tasks in private subnets need a NAT gateway or VPC endpoints?

A task in a private subnet has no public IP, so it cannot reach ECR, CloudWatch Logs or Secrets Manager over the internet. A NAT gateway gives outbound internet access. VPC interface endpoints for ECR, ECR Docker, S3 and CloudWatch Logs let tasks reach those services privately and can lower the NAT data cost.

## 64: What does assignPublicIp do for a Fargate task?

When you set assignPublicIp to ENABLED on a task in a public subnet, the task gets a public IP so it can reach the internet. For private services behind a load balancer, set it to DISABLED. A public subnet with a public IP lets the task pull images without NAT, but it exposes the task to the internet unless security groups block it.

## 65: How do you configure a deployment with blue/green in ECS?

Set the deployment controller to ECS and the deployment strategy to BLUE_GREEN in the service definition, and add a load balancer or Service Connect setup. ECS starts a green set of tasks, runs test traffic against them, shifts production traffic and then drains the blue set. You can add lifecycle hooks, which are Lambda functions that run at each stage.

## 66: What are the traffic shifting options for ECS blue/green deployments?

The options are all-at-once, linear and canary. All-at-once moves all traffic in one step. Linear moves a fixed percent of traffic at each interval. Canary moves a small share first, waits, then moves the rest. Linear and canary give you time to watch metrics before the full cutover.

## 67: How do you roll back a failed blue/green deployment?

Before the cutover is final, ECS can stop the rollout and send traffic back to the blue tasks. A lifecycle hook can also call your own check, and if it fails, ECS rolls back. You can use CloudWatch alarms as a stop signal during the bake time. After the blue set is removed, you need to deploy the old task definition again.

## 68: How is ECS blue/green different from CodeDeploy blue/green?

Both shift traffic between two sets of tasks. CodeDeploy is a separate service that needs its own app and deployment group. The built-in ECS blue/green option lives in the ECS service itself, so you do not need CodeDeploy resources or an AppSpec file. Teams with older CodeDeploy setups can migrate.

## 69: What is the ECS deployment controller?

The deployment controller decides how a service is rolled out. The ECS controller does rolling updates and blue/green through ECS itself. The CODE_DEPLOY controller hands traffic shifting to CodeDeploy. The EXTERNAL controller lets a third-party tool manage the deployment. You set it when you create the service, and changing it later has some limits.

## 70: What is a capacity provider strategy?

A capacity provider strategy tells a service how to spread its tasks across capacity providers. Each entry has a provider, a weight and a base. For example, you can run a base of 2 tasks on FARGATE and then split the rest 1 to 3 between FARGATE and FARGATE_SPOT. The base sets the minimum count on that provider.

## 71: Show how to set a capacity provider strategy on a service with Node.js.

```javascript
import { ECSClient, CreateServiceCommand } from "@aws-sdk/client-ecs";

const client = new ECSClient({ region: "us-east-1" });

await client.send(
  new CreateServiceCommand({
    cluster: "prod",
    serviceName: "worker",
    taskDefinition: "worker:4",
    desiredCount: 6,
    capacityProviderStrategy: [
      { capacityProvider: "FARGATE", base: 2, weight: 1 },
      { capacityProvider: "FARGATE_SPOT", base: 0, weight: 3 },
    ],
    networkConfiguration: {
      awsvpcConfiguration: {
        subnets: ["subnet-0abc1234"],
        securityGroups: ["sg-0abc1234"],
        assignPublicIp: "DISABLED",
      },
    },
  }),
);
```

## 72: What is task placement in ECS?

Placement decides which container instance a task lands on. Placement strategies such as spread, binpack and random rank the instances, and placement constraints filter them, for example by instance type or Availability Zone. Both are only for the EC2 launch type. Fargate places tasks for you and ignores them.

## 73: How do you spread tasks across Availability Zones?

Use the spread placement strategy with the attribute ecs.availability-zone on EC2. On Fargate, ECS spreads tasks across the subnets you give the service, so list subnets in at least two Availability Zones. Enough tasks and a multi-AZ subnet list give you resilience against a zone outage.

## 74: How does ECS pick the subnets for a Fargate task?

ECS uses the subnets in the network configuration of the service or the RunTask call. It places each task in one of them, and it spreads tasks across the Availability Zones of those subnets. The subnets must be in the same VPC and must have routes that let the task reach the image registry and the log service.

## 75: What is the stop timeout, and how do you change it?

The stop timeout is how long ECS waits after SIGTERM before it sends SIGKILL to a container. It is set per container in the task definition with stopTimeout. On Fargate, the maximum is 120 seconds. Set it high enough for your app to finish in-flight work, but not so high that deployments drag.

## 76: What are container dependencies in a task definition?

A container can depend on another container in the same task. You set a dependsOn entry with a condition such as START, COMPLETE, SUCCESS, HEALTHY or a few others. A common pattern is an init container that runs database migrations with the condition SUCCESS, so the app container starts only after it exits with code 0.

## 77: What is the essential flag on a container?

If an essential container stops, ECS stops the whole task. A non-essential container can stop without affecting the others. Mark the main app as essential. Use non-essential for helpers such as an init step or a sidecar that you can lose without breaking the app.

## 78: How do you run a sidecar container in ECS?

Add a second container definition to the same task. Both containers share the task network namespace, so the app can reach the sidecar on localhost. Common sidecars are log routers, the AWS X-Ray daemon, OpenTelemetry collectors and service proxies. Give each container its own resource limits.

## 79: What is FireLens in ECS?

FireLens is a log router built on Fluent Bit or Fluentd. You add a firelensConfiguration container, and the app's log driver becomes awsfirelens. Logs can then go to CloudWatch, S3, Kinesis Data Firehose or a third-party store, with filtering and parsing done in the router.

## 80: How do you store files shared by tasks?

Use an Amazon EFS file system. Fargate supports EFS volumes in the task definition, and tasks can mount the same file system across Availability Zones. Set the transit encryption option for data in transit, and use an EFS access point to control the user ID and the folder a task sees.

## 81: Can Fargate tasks use bind mounts?

Yes, but a bind mount on Fargate only maps a path inside the task. It does not map a host path, because there is no host you can see. Use bind mounts for sharing files between containers in the same task, and use EFS when tasks need the same data.

## 82: What is the difference between the ECS task role and the EC2 instance role?

On EC2, the instance role is shared by everything on the host unless you use task roles. Each container that needs AWS access should use a task role, which gives it its own credentials. Fargate has no instance role you manage, so the task role is the way to give permissions.

## 83: How do containers get AWS credentials in ECS?

ECS sets the AWS_CONTAINER_CREDENTIALS_RELATIVE_URI environment variable. The AWS SDK reads it and fetches short-lived credentials for the task role from the ECS credentials endpoint. You do not put access keys in the image or the task definition. The SDK for JavaScript v3 uses this chain by default.

## 84: How do you restrict outbound traffic from a Fargate task?

Attach a security group to the task and allow only the ports and CIDR ranges you need. Use a NAT gateway or an egress firewall for internet access. You can also add a network firewall to the VPC route table. Security groups on Fargate are per task, which makes this more precise than on shared EC2 hosts.

## 85: How do you use a private registry in ECS?

Store the registry credentials in Secrets Manager and set repositoryCredentials in the container definition with the secret ARN. ECS uses the secret to log in during the pull. For ECR in the same account, no credentials are needed, only the task execution role permissions for ECR.

## 86: How do you handle configuration that changes between environments?

Pass the values as environment variables from SSM Parameter Store or Secrets Manager, and keep the image the same across dev, staging and prod. You can also use an environment file from S3 with the environmentFiles setting. The same task definition family can then run in each environment with different config.

## 87: How do you set up a load balancer for a service in CloudFormation or CDK terms?

In CloudFormation, the service needs a LoadBalancers property with the target group ARN, the container name and the container port. The target group must use target type ip and be attached to a listener on the ALB. In the AWS CDK, the ApplicationLoadBalancedFargateService construct builds these pieces for you.

## 88: What is the ECS scheduling behavior with the daemon scheduling strategy?

The daemon strategy runs exactly one task per container instance, which fits agents such as log collectors or monitoring tools. It only works on EC2 instances. Fargate does not support daemon scheduling, so you run the agent inside each task as a sidecar instead.

## 89: How do you troubleshoot a task that will not start?

Open the task in the console or call DescribeTasks and read the stoppedReason and the container reason. Common causes are an image that cannot be pulled, a missing execution role permission, a secret that does not exist, a subnet with no route out, or not enough capacity in the Availability Zone. The service events list also shows the errors.

## 90: What does CannotPullContainerError usually mean?

The task could not download the image. The likely causes are a wrong image URI or tag, a missing ECR permission on the execution role, a task in a private subnet with no NAT or VPC endpoints for ECR, or a registry that needs credentials that were not set.

## 91: How do you find out why a service keeps restarting tasks?

Check the service events, the stopped task list and the exit codes. Read the CloudWatch logs of the stopped tasks, and look at the health check results on the target group. A container that exits with code 137 was killed, often because it ran out of memory. A code of 1 or 2 usually points to an app error.

## 92: What does exit code 137 mean in ECS?

Exit code 137 means the process received SIGKILL, which is 128 plus 9. In ECS it is often the sign of an out-of-memory kill, because the container hit its memory limit. Raise the memory limit or find the leak. Check the task stopped reason to confirm.

## 93: How do you size CPU and memory for a service?

Start by measuring. Run a load test and watch the CloudWatch metrics for CPU and memory per task. Choose a task size that keeps peak memory about 20 to 30 percent under the limit, and pick a CPU size that keeps average CPU in a range that leaves room for spikes. Then tune auto scaling thresholds to match.

## 94: What does the ECS Container Insights feature give you?

Container Insights gives CPU, memory, network and storage metrics at the cluster, service and task level. For Fargate, it also gives per-task detail. You turn it on with a cluster setting. It adds cost for the custom metrics and logs it produces, so turn it on for production clusters and check the bill.

## 95: How do you use the AWS CLI to list services and their status?

Run aws ecs list-services --cluster prod to get the service ARNs, then aws ecs describe-services --cluster prod --services api to see the desired count, running count, pending count and deployments. This is a quick way to check whether a rollout is done.

## 96: How do you check a deployment in progress with the SDK?

Call DescribeServicesCommand for the service and read the deployments array. Each deployment has a status, a running count and a rollout state. You can also use the ECS waiter servicesStable from @aws-sdk/client-ecs to pause a script until the service is steady.

## 97: Show how to wait for a service to become stable with Node.js.

```javascript
import { ECSClient, waitUntilServicesStable } from "@aws-sdk/client-ecs";

const client = new ECSClient({ region: "us-east-1" });

await waitUntilServicesStable(
  { client, maxWaitTime: 600 },
  { cluster: "prod", services: ["api"] },
);

console.log("api is stable");
```

## 98: What is an ECS task definition family?

A family is the name that groups all revisions of a task definition, such as api. Each registration adds a new revision number. Services point to a family, or to a specific revision, so you can keep older revisions for rollback.

## 99: How do you clean up old task definition revisions?

ECS does not delete old revisions on its own. You deregister them with DeregisterTaskDefinition, which marks them INACTIVE. They can be deleted later with DeleteTaskDefinitions. Automate this in your release script, and keep the last few revisions in case you need to roll back.

## 100: How do you handle a rollback in a CI pipeline?

Keep the last working task definition revision in a known place, such as the pipeline output or a release tag. For a rollback, update the service to that revision using the deployment settings you already use. Test the rollback path in staging, and make sure the old image still exists in ECR, because a lifecycle rule may have deleted it.

# Advanced Questions (101-150)

## 101: How does the ECS control plane schedule a task?

When you call RunTask or a service needs a new task, the ECS control plane records the request and picks capacity. On EC2, it chooses a container instance by checking resources, placement constraints and strategies. On Fargate, AWS allocates a micro-VM for the task. In both cases the agent or the Fargate runtime pulls the image, sets up the ENI and starts the containers.

## 102: What is the Fargate isolation model?

Each Fargate task runs in its own micro-VM, based on Firecracker, with its own kernel. Tasks do not share a kernel with other customers or with each other. This is why a Fargate task cannot use privileged mode or host networking, and why you cannot see the host.

## 103: What are the limits of Fargate that matter for design?

Fargate has no privileged containers, no GPU support, no host networking, no daemon scheduling and no custom AMIs. Tasks have a maximum CPU and memory per task, and ephemeral storage up to 200 GiB. Image pull time and cold start add latency to new tasks, so keep images small and warm capacity for bursty services.

## 104: How does ECS handle the lifecycle of a task on Fargate during a host failure?

AWS manages the underlying hardware for Fargate. If the micro-VM fails, ECS sees the task stop and the service starts a replacement. You do not see the host, so the recovery is automatic. The app should be stateless or keep state outside the task, since local storage is lost.

## 105: How do you design a service for graceful draining?

Set the deregistration delay on the target group to match how long in-flight requests take. Handle SIGTERM, stop accepting new work, and finish current requests before exit. Keep the stop timeout above the longest request. Also fail health checks early during shutdown, so the load balancer stops sending new traffic.

## 106: What is the difference between an ALB deregistration delay and the stop timeout?

The deregistration delay is how long the load balancer keeps a target in draining before it removes it. It sits on the target group. The stop timeout is how long ECS waits after SIGTERM before SIGKILL. The two need to fit together: the stop timeout must be longer than the time it takes the load balancer and the app to finish requests.

## 107: How does Service Connect use Envoy?

Each task that uses Service Connect runs an Envoy proxy as a sidecar that ECS injects. The app talks to the local proxy, and the proxy looks up healthy endpoints in the namespace and load-balances the calls. The proxy reports metrics to CloudWatch, and it applies retries and timeouts from the service configuration.

## 108: What traffic controls does Service Connect give you?

It supports per-request timeouts and retry rules. It also supports TLS for traffic between services when you set up a certificate authority. These controls happen in the proxy, so the app code does not need a retry library for each call.

## 109: What is the Service Connect blue/green test traffic header?

When you use Service Connect with blue/green, ECS can route test traffic to the green tasks. By default the test request carries the header x-amzn-ecs-blue-green-test. You can also set custom rules that match a header or path. This lets you run smoke tests against green before the production cutover.

## 110: How does ECS handle the Service Connect namespace and Cloud Map?

The namespace is a Cloud Map namespace, and ECS registers each Service Connect service in it. The namespace controls which services can see each other. Two services in different clusters can share a namespace and call each other, which is useful for shared internal APIs.

## 111: What are the tradeoffs of an internal ALB versus Service Connect?

An internal ALB gives you a stable DNS name, health checks, path routing and a load balancer that other networks can use. It adds a hop and a cost per hour and per LCU. Service Connect is cheaper for service-to-service traffic inside a cluster, but it only works between ECS services. Pick an ALB for traffic from outside ECS, and Service Connect for internal traffic.

## 112: How do you design a multi-service app on ECS with secure communication?

Put all services in private subnets, expose one public entry point through an ALB, and use Service Connect or internal ALBs for service-to-service calls. Give each service its own task role and security group, and allow only the ports the other services need. Turn on TLS between services where the data is sensitive, and rotate secrets with Secrets Manager.

## 113: What does the ECS task networking look like with multiple ENIs?

In awsvpc mode a Fargate task has one ENI and one IP address, so port planning matters: two containers in the same task cannot listen on the same port. Plan port numbers at the task level, not at the host level.

## 114: How do you handle IP exhaustion in a large Fargate cluster?

Each Fargate task uses one IP from the subnet, so large services can run out of addresses. Use larger subnets, such as /18 or /19, or add secondary CIDR blocks to the VPC and create subnets from them. Spread tasks across more subnets and watch the subnet IP count with CloudWatch metrics.

## 115: What are the security risks of the task role and how do you reduce them?

A task role with broad permissions is a big risk, because a compromised app can call any allowed AWS API. Give each task role the smallest set of actions and resources it needs. Use IAM condition keys such as aws:SourceVpc or resource tags. Review the role with IAM Access Analyzer and turn on CloudTrail for the API calls.

## 116: What does the task execution role need, and what are the risks?

It needs permissions to pull the image from ECR, write logs to CloudWatch Logs, and read secrets from Secrets Manager or SSM. The risk is that it can read any secret it is allowed to read, so scope it to the specific secret ARNs. Keep the execution role separate from the task role, so app code cannot read the bootstrap secrets.

## 117: How does ECS protect the secrets injected into a container?

ECS fetches secrets with the execution role and passes them as environment variables to the container. The values are not stored in the task definition, but they can be seen by anyone who can run DescribeTasks with the environment, or who can run ECS Exec. Limit those permissions, and do not log environment variables at startup.

## 118: How do you use ECS Exec securely?

Enable it only on services that need it, and restrict ecs:ExecuteCommand to the people who need it. Log sessions to CloudWatch Logs or S3, and check the CloudTrail events. Use IAM conditions to limit which clusters and tasks each user can reach. Treat it as a break-glass tool, not as a normal way to deploy or fix data.

## 119: How do you keep a container image secure in ECS?

Build from a minimal base image and pin the version with a digest. Scan the image in ECR on push, and fail the build on critical vulnerabilities. Run the container as a non-root user where the app allows it, set read-only root file systems and drop Linux capabilities that the app does not need.

## 120: Can you run containers as a non-root user in a Fargate task?

Yes. Set the user field in the container definition to a numeric UID, and make sure the image has files that user can read and write. Fargate runs the container inside a micro-VM, so this is a second layer of defense, not a substitute for a well-built image.

## 121: How do you design a worker service that processes an SQS queue?

Run a service with auto scaling based on queue depth, which is the ApproximateNumberOfMessagesVisible metric, divided by the number of tasks. Make the handler idempotent, set the visibility timeout longer than the job time, and use a dead letter queue for poison messages. Handle SIGTERM by finishing the current message before exit.

## 122: How do you scale a service on queue depth correctly?

Use a target tracking policy on a custom metric that is the backlog per running task. Compute it from the queue depth and the running count, and publish it to CloudWatch. Scaling on the raw queue depth can overshoot, because the tasks take time to start and the metric does not drop right away.

## 123: How do you run a Fargate Spot worker safely?

Set a base of on-demand tasks in the capacity provider strategy, so there is always some capacity. Put the rest on FARGATE_SPOT. The worker should handle SIGTERM, save progress and requeue unfinished work. Spread tasks across AZs, because Spot capacity can be tight in one zone.

## 124: What are the cost drivers of an ECS Fargate workload?

Fargate bills for the vCPU and memory of each task per second, with a one-minute minimum. Ephemeral storage above the included 20 GiB, data transfer, NAT gateways, load balancers, ECR storage and CloudWatch logs and metrics all add cost. Right-size tasks, use ARM where possible, and remove NAT traffic with VPC endpoints for AWS services.

## 125: How do you compare the cost of Fargate and EC2 for a steady workload?

Calculate the monthly cost per task on Fargate from the vCPU and memory rates, then compare it with the cost of the EC2 instances that run the same tasks at full packing, plus the overhead of the instance OS and the ECS agent. For steady load with high utilization, EC2 with Savings Plans or Reserved Instances is often cheaper. For spiky load, Fargate is often cheaper because you pay only for what runs.

## 126: How do you use Savings Plans with ECS?

Compute Savings Plans apply to Fargate and to EC2 usage, which gives flexibility. EC2 Instance Savings Plans are cheaper but tied to an instance family and region. Pick Compute Savings Plans if you may move workloads between Fargate and EC2, and check the coverage reports before you commit.

## 127: What is the cost effect of a 60 second stop timeout on deployments?

A long stop timeout keeps old tasks running during a rollout when the app ignores SIGTERM. That extends the rollout time and the cost of the extra tasks. Fix the app to exit cleanly when it can, and keep the timeout for the case where it really needs time.

## 128: How do you design for zero-downtime deployments on ECS?

Keep at least two tasks in each service in different AZs, set minimumHealthyPercent to 100 and maximumPercent to 200 for a rolling update, and make the health check fast and accurate. Make database migrations backward compatible, so old and new tasks can run together. Use the deployment circuit breaker with rollback.

## 129: Why do database migrations need special care during an ECS deployment?

During a rolling update, old and new tasks run at the same time. If a migration removes a column the old code uses, the old tasks break. Use expand and contract changes: add the new column, deploy code that works with both, then remove the old column in a later release. Run the migration as a standalone task, not in each container start.

## 130: How does the deployment circuit breaker decide to fail a deployment?

It counts failed task launches and health check failures during the rollout. When the count passes a threshold based on the desired count, ECS marks the deployment as failed. With rollback enabled, ECS starts the last stable deployment again. Without rollback, the service stays in the failed state until you fix it.

## 131: What are the limits of built-in ECS blue/green compared with CodeDeploy?

ECS blue/green works with ALB, NLB and Service Connect, and it supports linear and canary traffic shifting. It does not use the CodeDeploy AppSpec file, and you should check the current docs for lifecycle hook support and supported load balancer features. Teams with custom CodeDeploy steps may need to rewrite them as lifecycle hooks.

## 132: How do you test a blue/green deployment before shifting all traffic?

Use the test listener or test traffic routing that ECS sets up for the green tasks. Send synthetic requests and check the response codes and latency. Run a lifecycle hook Lambda that calls your smoke tests and returns success or failure. Only shift production traffic after the tests pass.

## 133: What metrics should you watch during a canary deployment?

Watch the 5xx error rate, the latency percentiles, the health check results and the business metrics such as checkout success. Compare the green tasks with the blue set, not with a fixed number. Set CloudWatch alarms that stop the rollout automatically when a metric crosses a threshold.

## 134: How do you handle long-running connections during a deployment?

WebSockets and streaming connections stay open on the old tasks. Set the stop timeout and the deregistration delay long enough, or send clients a reconnect signal before shutdown. Use a graceful close message in the app and let clients reconnect to the new tasks.

## 135: How does ECS react when a task fails the load balancer health check but the container is healthy?

The service treats the task as unhealthy and replaces it. This happens when the health check path or port is wrong, the security group blocks the load balancer, or the health check requires a dependency that is down. Check the target group reasons, fix the check path, and make the check test only what the task needs to serve traffic.

## 136: What is a good health check design for an ECS service?

Use a shallow liveness check that returns 200 when the process can serve requests, and keep a separate readiness check if the app needs a warm-up step. Do not check downstream databases in the liveness check, because a database outage would restart every task. Keep the check fast and return the same result from the same code path.

## 137: How do you monitor ECS services in production?

Use CloudWatch Container Insights for CPU, memory and task counts, the ALB metrics for latency and errors, and the app's own metrics for business signals. Send the ECS task state change events to EventBridge and alert on repeated failures. Use distributed tracing with X-Ray or OpenTelemetry to see calls across services.

## 138: How do you trace requests across ECS services with OpenTelemetry?

Run an OpenTelemetry collector as a sidecar in each task, or use the AWS Distro for OpenTelemetry. The app exports traces to the collector, which sends them to AWS X-Ray or another backend. Propagate the trace headers on each call, including the Service Connect and ALB calls, so the trace stays connected across hops.

## 139: What is the risk of putting many services in one task?

A task with several containers shares one lifecycle. If one container crashes and it is essential, the whole task stops. The containers also share the task's CPU and memory limits, and they are scaled together. Keep unrelated services in separate tasks, and use sidecars only for helpers that always run with the app.

## 140: How do you handle a region outage with ECS?

Run the service in two regions with the same task definitions and images, and keep the data layer replicated. Use Route 53 health checks with failover records or Global Accelerator to move traffic. Test the failover on a schedule, since a failover path that has not been tested often does not work when needed.

## 141: What does an ECS Managed Instances design look like for a GPU workload?

You define the GPU requirements in the task definition, and ECS Managed Instances picks suitable EC2 instances and manages their lifecycle. This is useful when you need GPUs or other EC2-only hardware but do not want to run an Auto Scaling group. Check the supported instance types and regions in the docs, because the list grows over time.

## 142: When would you pick ECS on EC2 with your own Auto Scaling group over Managed Instances?

Pick your own EC2 setup when you need a custom AMI, specific kernel settings, a custom bootstrap, or tight control over instance patching windows. Managed Instances suits teams that want the EC2 price and hardware choice without running the fleet. The choice is about how much fleet work your team wants to own.

## 143: What happens to running tasks when a capacity provider scales in?

Managed termination protection stops ECS from removing an instance that runs tasks. When the Auto Scaling group wants to scale in, ECS drains the instance, moves tasks to other capacity and then lets the instance go. Turn it on for EC2 capacity providers so scale-in does not kill running tasks.

## 144: How do you set up draining on an EC2 container instance?

Set the instance to DRAINING with UpdateContainerInstancesState. ECS stops new tasks from landing on it and starts replacements on other instances, then the old tasks stop when the service replaces them. This is useful before patching or replacing an instance.

## 145: How do you design the failover of a stateful app on ECS?

ECS does not run stateful apps well by itself, because tasks are replaceable and their disk is temporary. Store state in a managed service such as RDS, DynamoDB or ElastiCache, or in EFS if the file data must be shared. Use leader election through a lock in a database or a service such as etcd for workers that must run one at a time.

## 146: How do you use EFS with ECS for data that must persist?

Create an EFS file system with mount targets in each subnet, and add an EFS volume to the task definition with the file system ID and access point. Use IAM authorization and transit encryption. EFS suits shared files, but it has higher latency than local disk, so do not use it for databases that need low latency.

## 147: What are the main reasons a service ends up with tasks stuck in the PROVISIONING state?

On Fargate, the usual reasons are no available capacity in the chosen subnets, an ENI quota that is too low, or a subnet with no free IP addresses. On EC2, tasks wait when no container instance has enough free CPU or memory, or when placement rules cannot be met. Check the service events and the subnet and quota metrics.

## 148: How do you migrate a service from EC2 to Fargate without downtime?

Create a Fargate service that uses the same task definition, with the same secrets and roles, behind a separate target group. Send a small share of traffic to it with weighted DNS or weighted listener rules, watch the metrics, then move the rest. Keep the EC2 service running until the Fargate service has run cleanly for a full cycle.

## 149: How do you think about the ECS upgrade path for the agent and platform versions?

On Fargate, AWS updates the platform, so you pick a version and move to a newer one when you test it. On EC2, you update the ECS agent and the AMI, and the Amazon ECS-optimized AMIs get new releases over time. Test each change in staging with the same task definitions, and watch for deprecated features in the release notes.

## 150: How would you design an ECS platform for a team of 30 engineers running 200 services?

Use separate clusters per environment and per team or domain, with shared Service Connect namespaces where services must call each other. Standardize on task definition modules, IAM roles with boundaries, one logging setup and one deployment pipeline. Use Fargate for most services, EC2 or Managed Instances for GPU or high-density work, and set tagging rules so cost reports can split spend by team.
