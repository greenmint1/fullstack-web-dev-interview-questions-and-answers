# AWS IAM Interview Questions and Answers

_Last updated: December 9, 2026_

150 AWS IAM interview questions with answers: 50 easy, 50 moderate and 50 advanced. The file covers IAM itself, including users, roles, policies, the evaluation logic, permission boundaries, federation, IAM Identity Center, IAM Access Analyzer and how Organizations policies (SCPs and RCPs) fit in. Encryption, network controls and other security services are in [AWS Security](aws-security.md). The answers reflect IAM as of late 2026, and code examples use JavaScript with AWS SDK for JavaScript v3.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AWS IAM and what does it control?](#1-what-is-aws-iam-and-what-does-it-control)
- [2: Is IAM a regional service?](#2-is-iam-a-regional-service)
- [3: What is a principal in IAM?](#3-what-is-a-principal-in-iam)
- [4: What is the Effect element in a policy?](#4-what-is-the-effect-element-in-a-policy)
- [5: What goes in the Action element and what format does it use?](#5-what-goes-in-the-action-element-and-what-format-does-it-use)
- [6: What does the Resource element do?](#6-what-does-the-resource-element-do)
- [7: What is the Condition element? Give an example.](#7-what-is-the-condition-element-give-an-example)
- [8: What does NotAction do, and why should you be careful with it?](#8-what-does-notaction-do-and-why-should-you-be-careful-with-it)
- [9: What are IAM paths and where do they show up?](#9-what-are-iam-paths-and-where-do-they-show-up)
- [10: What is an account alias and how is it used?](#10-what-is-an-account-alias-and-how-is-it-used)
- [11: Why can't you use an IAM group as a principal in a resource policy?](#11-why-cant-you-use-an-iam-group-as-a-principal-in-a-resource-policy)
- [12: What is aws:SecureTransport and how do you use it?](#12-what-is-awssecuretransport-and-how-do-you-use-it)
- [13: What are common condition operators like StringEquals, StringLike and ArnLike?](#13-what-are-common-condition-operators-like-stringequals-stringlike-and-arnlike)
- [14: What is the difference between the Null condition operator and an empty value check?](#14-what-is-the-difference-between-the-null-condition-operator-and-an-empty-value-check)
- [15: How many versions can a customer managed policy keep?](#15-how-many-versions-can-a-customer-managed-policy-keep)
- [16: What are AWS managed policies and can you change them?](#16-what-are-aws-managed-policies-and-can-you-change-them)
- [17: What are IAM tags and what can they be attached to?](#17-what-are-iam-tags-and-what-can-they-be-attached-to)
- [18: What does sts:GetCallerIdentity return and does it need permissions?](#18-what-does-stsgetcalleridentity-return-and-does-it-need-permissions)
- [19: What is the default session length for a role and what is the maximum?](#19-what-is-the-default-session-length-for-a-role-and-what-is-the-maximum)
- [20: What is a service role?](#20-what-is-a-service-role)
- [21: What is iam:PassRole?](#21-what-is-iampassrole)
- [22: What is the difference between AssumeRole and AssumeRoleWithWebIdentity?](#22-what-is-the-difference-between-assumerole-and-assumerolewithwebidentity)
- [23: What is MFA and how does aws:MultiFactorAuthPresent work?](#23-what-is-mfa-and-how-does-awsmultifactorauthpresent-work)
- [24: What is the difference between a console password and an access key?](#24-what-is-the-difference-between-a-console-password-and-an-access-key)
- [25: How many access keys can an IAM user have at once?](#25-how-many-access-keys-can-an-iam-user-have-at-once)
- [26: What credential sources does the AWS SDK for JavaScript v3 check by default?](#26-what-credential-sources-does-the-aws-sdk-for-javascript-v3-check-by-default)
- [27: How do you use a named profile with the AWS SDK for JavaScript v3?](#27-how-do-you-use-a-named-profile-with-the-aws-sdk-for-javascript-v3)
- [28: What are AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and AWS_SESSION_TOKEN?](#28-what-are-aws_access_key_id-aws_secret_access_key-and-aws_session_token)
- [29: How do you create an IAM user with the SDK?](#29-how-do-you-create-an-iam-user-with-the-sdk)
- [30: How do you create an IAM role with a trust policy using the SDK?](#30-how-do-you-create-an-iam-role-with-a-trust-policy-using-the-sdk)
- [31: How do you attach a managed policy to a role with the SDK?](#31-how-do-you-attach-a-managed-policy-to-a-role-with-the-sdk)
- [32: How do you add an inline policy to a user with the SDK?](#32-how-do-you-add-an-inline-policy-to-a-user-with-the-sdk)
- [33: How do you list all roles in an account with the SDK?](#33-how-do-you-list-all-roles-in-an-account-with-the-sdk)
- [34: How do you check which identity your Node.js code is using?](#34-how-do-you-check-which-identity-your-nodejs-code-is-using)
- [35: What steps do you need before you can delete an IAM user?](#35-what-steps-do-you-need-before-you-can-delete-an-iam-user)
- [36: Why can't you delete a role that still has an instance profile attached?](#36-why-cant-you-delete-a-role-that-still-has-an-instance-profile-attached)
- [37: What is the IAM Access Advisor, and what does it show?](#37-what-is-the-iam-access-advisor-and-what-does-it-show)
- [38: Why should people use IAM Identity Center instead of IAM users?](#38-why-should-people-use-iam-identity-center-instead-of-iam-users)
- [39: What is a permission set in IAM Identity Center?](#39-what-is-a-permission-set-in-iam-identity-center)
- [40: What are identity sources in IAM Identity Center?](#40-what-are-identity-sources-in-iam-identity-center)
- [41: What is an assignment in IAM Identity Center?](#41-what-is-an-assignment-in-iam-identity-center)
- [42: What is a SAML identity provider in IAM?](#42-what-is-a-saml-identity-provider-in-iam)
- [43: What is an OIDC identity provider in IAM?](#43-what-is-an-oidc-identity-provider-in-iam)
- [44: What does the Version element in a policy do, and what value should you use?](#44-what-does-the-version-element-in-a-policy-do-and-what-value-should-you-use)
- [45: What is the Sid element?](#45-what-is-the-sid-element)
- [46: What are the top-level elements of an IAM policy document?](#46-what-are-the-top-level-elements-of-an-iam-policy-document)
- [47: How do you write one statement that covers several actions and resources?](#47-how-do-you-write-one-statement-that-covers-several-actions-and-resources)
- [48: Why is the AdministratorAccess managed policy risky to attach widely?](#48-why-is-the-administratoraccess-managed-policy-risky-to-attach-widely)
- [49: Where do you find IAM quotas, and what happens when you hit one?](#49-where-do-you-find-iam-quotas-and-what-happens-when-you-hit-one)
- [50: Why does IAM eventual consistency matter in automation?](#50-why-does-iam-eventual-consistency-matter-in-automation)

### Moderate Questions (51-100)

- [51: Walk through how IAM decides a request in the same account.](#51-walk-through-how-iam-decides-a-request-in-the-same-account)
- [52: How do you use attribute-based access control (ABAC) with tags?](#52-how-do-you-use-attribute-based-access-control-abac-with-tags)
- [53: How do you limit access to principals in your AWS organization?](#53-how-do-you-limit-access-to-principals-in-your-aws-organization)
- [54: How does cross-account role assumption work from start to finish?](#54-how-does-cross-account-role-assumption-work-from-start-to-finish)
- [55: What is the ExternalId and when must you use it?](#55-what-is-the-externalid-and-when-must-you-use-it)
- [56: How do you ask for a longer session when you assume a role in code?](#56-how-do-you-ask-for-a-longer-session-when-you-assume-a-role-in-code)
- [57: What is role chaining and what limit applies?](#57-what-is-role-chaining-and-what-limit-applies)
- [58: How do you use temporary role credentials in the SDK and keep them fresh?](#58-how-do-you-use-temporary-role-credentials-in-the-sdk-and-keep-them-fresh)
- [59: How do you use an IAM Identity Center profile with the JavaScript SDK?](#59-how-do-you-use-an-iam-identity-center-profile-with-the-javascript-sdk)
- [60: What steps set up AWS CLI sign-in with IAM Identity Center?](#60-what-steps-set-up-aws-cli-sign-in-with-iam-identity-center)
- [61: How does Identity Center create roles in target accounts?](#61-how-does-identity-center-create-roles-in-target-accounts)
- [62: Why would you add a customer managed policy to a permission set?](#62-why-would-you-add-a-customer-managed-policy-to-a-permission-set)
- [63: How does Identity Center get users and groups from an external identity provider?](#63-how-does-identity-center-get-users-and-groups-from-an-external-identity-provider)
- [64: How do you limit a GitHub Actions OIDC role to one branch?](#64-how-do-you-limit-a-github-actions-oidc-role-to-one-branch)
- [65: Why check the aud claim in an OIDC trust policy?](#65-why-check-the-aud-claim-in-an-oidc-trust-policy)
- [66: How do you register an OIDC identity provider with the SDK?](#66-how-do-you-register-an-oidc-identity-provider-with-the-sdk)
- [67: How does SAML federation work with AssumeRoleWithSAML?](#67-how-does-saml-federation-work-with-assumerolewithsaml)
- [68: How do you set a permissions boundary on a role with the SDK?](#68-how-do-you-set-a-permissions-boundary-on-a-role-with-the-sdk)
- [69: What is a permissions boundary used for, and what does it not do?](#69-what-is-a-permissions-boundary-used-for-and-what-does-it-not-do)
- [70: How do you make sure developers set a boundary on every role they create?](#70-how-do-you-make-sure-developers-set-a-boundary-on-every-role-they-create)
- [71: How do you limit iam:PassRole to specific roles?](#71-how-do-you-limit-iampassrole-to-specific-roles)
- [72: How do you check whether a policy allows an action with the SDK?](#72-how-do-you-check-whether-a-policy-allows-an-action-with-the-sdk)
- [73: What does IAM Access Analyzer's policy validation check?](#73-what-does-iam-access-analyzers-policy-validation-check)
- [74: What is the difference between external access findings and unused access findings in Access Analyzer?](#74-what-is-the-difference-between-external-access-findings-and-unused-access-findings-in-access-analyzer)
- [75: How do you create a least-privilege policy from real CloudTrail activity?](#75-how-do-you-create-a-least-privilege-policy-from-real-cloudtrail-activity)
- [76: How do you act on an unused access finding?](#76-how-do-you-act-on-an-unused-access-finding)
- [77: How do you use service last accessed data to remove permissions?](#77-how-do-you-use-service-last-accessed-data-to-remove-permissions)
- [78: How do you check a policy change in CI with CheckNoNewAccess?](#78-how-do-you-check-a-policy-change-in-ci-with-checknonewaccess)
- [79: Why does s3:ListBucket need the bucket ARN and not the object ARN?](#79-why-does-s3listbucket-need-the-bucket-arn-and-not-the-object-arn)
- [80: What do ForAnyValue and ForAllValues do in a condition?](#80-what-do-foranyvalue-and-forallvalues-do-in-a-condition)
- [81: How do you let a Lambda function read one DynamoDB table with least privilege?](#81-how-do-you-let-a-lambda-function-read-one-dynamodb-table-with-least-privilege)
- [82: What is the difference between an ECS task role and a task execution role?](#82-what-is-the-difference-between-an-ecs-task-role-and-a-task-execution-role)
- [83: How do you allow an S3 bucket to be used only by one role?](#83-how-do-you-allow-an-s3-bucket-to-be-used-only-by-one-role)
- [84: What are session tags and how do you pass them?](#84-what-are-session-tags-and-how-do-you-pass-them)
- [85: What are transitive session tags?](#85-what-are-transitive-session-tags)
- [86: How do you deactivate an access key with the SDK?](#86-how-do-you-deactivate-an-access-key-with-the-sdk)
- [87: How do you let a user rotate their own access keys and nothing else?](#87-how-do-you-let-a-user-rotate-their-own-access-keys-and-nothing-else)
- [88: How do policy variables like ${aws:username} work?](#88-how-do-policy-variables-like-awsusername-work)
- [89: What does an AccessDenied error on sts:AssumeRole mean, and how do you fix it?](#89-what-does-an-accessdenied-error-on-stsassumerole-mean-and-how-do-you-fix-it)
- [90: How do you restrict a role's trust policy to a specific source account?](#90-how-do-you-restrict-a-roles-trust-policy-to-a-specific-source-account)
- [91: How do you require MFA with a policy?](#91-how-do-you-require-mfa-with-a-policy)
- [92: How do you let a role be used only during business hours?](#92-how-do-you-let-a-role-be-used-only-during-business-hours)
- [93: What does aws:RequestedRegion restrict, and what is the caveat?](#93-what-does-awsrequestedregion-restrict-and-what-is-the-caveat)
- [94: What is the difference between wildcard resources and specific ARNs for list actions?](#94-what-is-the-difference-between-wildcard-resources-and-specific-arns-for-list-actions)
- [95: Why does s3:GetObject need the object path with /* in its ARN?](#95-why-does-s3getobject-need-the-object-path-with--in-its-arn)
- [96: How would you organize IAM roles for 20 teams in one account?](#96-how-would-you-organize-iam-roles-for-20-teams-in-one-account)
- [97: How do you update a role's trust policy with the SDK?](#97-how-do-you-update-a-roles-trust-policy-with-the-sdk)
- [98: How do you test IAM policies in CI?](#98-how-do-you-test-iam-policies-in-ci)
- [99: How do you use ArnLike with aws:SourceArn in a trust policy?](#99-how-do-you-use-arnlike-with-awssourcearn-in-a-trust-policy)
- [100: How would you troubleshoot an AccessDenied error step by step?](#100-how-would-you-troubleshoot-an-accessdenied-error-step-by-step)

### Advanced Questions (101-150)

- [101: How do SCPs, RCPs, identity policies and resource policies all combine for one request?](#101-how-do-scps-rcps-identity-policies-and-resource-policies-all-combine-for-one-request)
- [102: How does cross-account access differ for S3 buckets compared with IAM roles?](#102-how-does-cross-account-access-differ-for-s3-buckets-compared-with-iam-roles)
- [103: What can RCPs do that SCPs cannot?](#103-what-can-rcps-do-that-scps-cannot)
- [104: Which services support RCPs, and how do you check the current list?](#104-which-services-support-rcps-and-how-do-you-check-the-current-list)
- [105: Why does an RCP deny by default, and how is that different from an SCP?](#105-why-does-an-rcp-deny-by-default-and-how-is-that-different-from-an-scp)
- [106: What happens to Identity Center when you change a permission set?](#106-what-happens-to-identity-center-when-you-change-a-permission-set)
- [107: How does the evaluation logic treat a resource policy that names a role ARN?](#107-how-does-the-evaluation-logic-treat-a-resource-policy-that-names-a-role-arn)
- [108: How do session policies interact with the role's identity policy?](#108-how-do-session-policies-interact-with-the-roles-identity-policy)
- [109: How do role chaining and session policies behave together?](#109-how-do-role-chaining-and-session-policies-behave-together)
- [110: How do session tags work with ABAC and what are the design risks?](#110-how-do-session-tags-work-with-abac-and-what-are-the-design-risks)
- [111: How do you design ABAC for a multi-tenant SaaS app built on IAM?](#111-how-do-you-design-abac-for-a-multi-tenant-saas-app-built-on-iam)
- [112: When is ABAC a poor fit compared with role-based access control (RBAC)?](#112-when-is-abac-a-poor-fit-compared-with-role-based-access-control-rbac)
- [113: What are the risks of iam:PassRole with a wildcard resource?](#113-what-are-the-risks-of-iampassrole-with-a-wildcard-resource)
- [114: What does a trust policy with Principal set to "*" mean, and when is it acceptable?](#114-what-does-a-trust-policy-with-principal-set-to--mean-and-when-is-it-acceptable)
- [115: How do you restrict a role so only principals in one OU can assume it?](#115-how-do-you-restrict-a-role-so-only-principals-in-one-ou-can-assume-it)
- [116: How do you protect a role from being edited by its own admins?](#116-how-do-you-protect-a-role-from-being-edited-by-its-own-admins)
- [117: How do you reduce the blast radius of a compromised CI role that uses OIDC?](#117-how-do-you-reduce-the-blast-radius-of-a-compromised-ci-role-that-uses-oidc)
- [118: What does the Identity Center session duration control?](#118-what-does-the-identity-center-session-duration-control)
- [119: How do you use the credential report to find risky identities?](#119-how-do-you-use-the-credential-report-to-find-risky-identities)
- [120: How do you read the access key last used data?](#120-how-do-you-read-the-access-key-last-used-data)
- [121: How do you use AWS Config to watch IAM posture?](#121-how-do-you-use-aws-config-to-watch-iam-posture)
- [122: How do you detect IAM changes in real time?](#122-how-do-you-detect-iam-changes-in-real-time)
- [123: How do you handle IAM eventual consistency in a deployment pipeline?](#123-how-do-you-handle-iam-eventual-consistency-in-a-deployment-pipeline)
- [124: How do you move a company from IAM users to IAM Identity Center?](#124-how-do-you-move-a-company-from-iam-users-to-iam-identity-center)
- [125: How does IAM Roles Anywhere give on-premises workloads AWS credentials?](#125-how-does-iam-roles-anywhere-give-on-premises-workloads-aws-credentials)
- [126: When would you use GetSessionToken, and what are its limits?](#126-when-would-you-use-getsessiontoken-and-what-are-its-limits)
- [127: How do you design deployment roles for a multi-account CI/CD setup?](#127-how-do-you-design-deployment-roles-for-a-multi-account-cicd-setup)
- [128: How do you find every principal that can assume a role?](#128-how-do-you-find-every-principal-that-can-assume-a-role)
- [129: How do you separate duties between dev and prod accounts?](#129-how-do-you-separate-duties-between-dev-and-prod-accounts)
- [130: Which IAM quotas cause trouble at scale, and how do you plan for them?](#130-which-iam-quotas-cause-trouble-at-scale-and-how-do-you-plan-for-them)
- [131: How do you keep policies small when a role needs many permissions?](#131-how-do-you-keep-policies-small-when-a-role-needs-many-permissions)
- [132: What happens to a signed IAM request as it reaches AWS?](#132-what-happens-to-a-signed-iam-request-as-it-reaches-aws)
- [133: How does a Lambda function get its credentials at runtime?](#133-how-does-a-lambda-function-get-its-credentials-at-runtime)
- [134: How does an ECS task get its role credentials?](#134-how-does-an-ecs-task-get-its-role-credentials)
- [135: What are the pitfalls of NotPrincipal in a deny statement?](#135-what-are-the-pitfalls-of-notprincipal-in-a-deny-statement)
- [136: Why is an Allow statement with NotAction risky, and what should you use instead?](#136-why-is-an-allow-statement-with-notaction-risky-and-what-should-you-use-instead)
- [137: How do you design delegated IAM administration?](#137-how-do-you-design-delegated-iam-administration)
- [138: How do you make sure an OIDC role cannot be used from a forked repository?](#138-how-do-you-make-sure-an-oidc-role-cannot-be-used-from-a-forked-repository)
- [139: What does an IAM Access Analyzer archive rule do?](#139-what-does-an-iam-access-analyzer-archive-rule-do)
- [140: How do you handle Identity Center permission set drift caused by manual edits?](#140-how-do-you-handle-identity-center-permission-set-drift-caused-by-manual-edits)
- [141: Why does the role session name matter?](#141-why-does-the-role-session-name-matter)
- [142: What is sts:SourceIdentity, and why use it?](#142-what-is-stssourceidentity-and-why-use-it)
- [143: How do you use aws:SourceAccount and aws:SourceArn in resource policies?](#143-how-do-you-use-awssourceaccount-and-awssourcearn-in-resource-policies)
- [144: How do you verify that a policy change will not break production?](#144-how-do-you-verify-that-a-policy-change-will-not-break-production)
- [145: How do you find and clean up unused IAM roles safely?](#145-how-do-you-find-and-clean-up-unused-iam-roles-safely)
- [146: How do you recover if an SCP or a policy locks you out?](#146-how-do-you-recover-if-an-scp-or-a-policy-locks-you-out)
- [147: How do managed policy versions help you roll back a change?](#147-how-do-managed-policy-versions-help-you-roll-back-a-change)
- [148: How would you design IAM for many microservices in one account?](#148-how-would-you-design-iam-for-many-microservices-in-one-account)
- [149: A client gets InvalidIdentityToken from AssumeRoleWithWebIdentity. What do you check?](#149-a-client-gets-invalididentitytoken-from-assumerolewithwebidentity-what-do-you-check)
- [150: What should you check in an IAM change before you deploy it?](#150-what-should-you-check-in-an-iam-change-before-you-deploy-it)

---

# Easy Questions (1-50)

## 1: What is AWS IAM and what does it control?

AWS Identity and Access Management (IAM) controls who can do what in an AWS account. It decides which users, roles and services (principals) can call which AWS API actions on which resources, and under which conditions. IAM does not store your application data. It only stores identities and the policies that grant or block access.

## 2: Is IAM a regional service?

No. IAM is a global service. Users, roles, groups and policies are created once per account and are not tied to a Region. The IAM endpoint is also global, so calls to IAM work the same no matter which Region your SDK client points to.

## 3: What is a principal in IAM?

A principal is an entity that can make a request to AWS. Common principals are IAM users, IAM roles (through an active session), AWS services such as Lambda or EC2, and federated users. The root user of an account is also a principal, but it is best kept out of daily use.

## 4: What is the Effect element in a policy?

The Effect element says whether a statement allows or denies the request. Its value is either `Allow` or `Deny`. A deny always wins over an allow when both match the same request.

## 5: What goes in the Action element and what format does it use?

The Action element lists the API operations the statement covers. Each action has a service prefix and an operation name, for example `s3:GetObject` or `dynamodb:PutItem`. You can use a wildcard at the end of the name, such as `s3:Get*`, but a broad wildcard like `*` gives far more access than most policies need.

## 6: What does the Resource element do?

The Resource element names the AWS resources that the statement applies to, written as ARNs. For example, `arn:aws:s3:::my-bucket/*` matches every object in one bucket. Some actions, such as `ec2:DescribeInstances`, do not support resource-level permissions, so `*` is the only value that works for them.

## 7: What is the Condition element? Give an example.

The Condition element adds extra checks that must be true for the statement to apply. For example, this statement allows reads only when the request comes from a given IP range.

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*",
  "Condition": {
    "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
  }
}
```

## 8: What does NotAction do, and why should you be careful with it?

NotAction matches every action except the ones listed. A statement with `"Effect": "Allow"` and `NotAction` grants access to almost everything, including actions you never thought about. It is safer to use `"Effect": "Deny"` with `NotAction`, which blocks everything except the listed actions.

## 9: What are IAM paths and where do they show up?

A path is an optional prefix on the name of a user, group, role or policy, such as `/teams/payments/`. Paths help you organize IAM entities and write policies that match a group of them with a wildcard. The path is part of the ARN, for example `arn:aws:iam::123456789012:role/teams/payments/api-role`.

## 10: What is an account alias and how is it used?

An account alias is a friendly name for an AWS account, used in the sign-in URL instead of the 12-digit account ID. It is set with the IAM API. The alias is only for the sign-in page and does not change the account ID used in ARNs.

## 11: Why can't you use an IAM group as a principal in a resource policy?

Groups are only a way to attach the same policies to many users. They do not make requests themselves, so AWS does not accept them as a `Principal` in a resource policy. To give a group access to a resource, you attach a policy to the group, or you list each user ARN in the resource policy.

## 12: What is aws:SecureTransport and how do you use it?

`aws:SecureTransport` is a condition key that is `true` when the request was sent over HTTPS. A common use is a deny statement that blocks any request where this value is `false`, so that data is not sent over plain HTTP.

```json
{
  "Effect": "Deny",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
  "Condition": {
    "Bool": { "aws:SecureTransport": "false" }
  }
}
```

## 13: What are common condition operators like StringEquals, StringLike and ArnLike?

Condition operators compare a condition key to a value. `StringEquals` needs an exact match, `StringLike` allows `*` and `?` wildcards, and `ArnLike` does the same for ARNs. Others include `Bool`, `IpAddress`, `NumericLessThan`, `DateGreaterThan` and `Null`. Operator names are case sensitive, and a typo in one is a common reason a policy silently does not match.

## 14: What is the difference between the Null condition operator and an empty value check?

`Null` checks whether a condition key exists in the request at all. `"Null": { "aws:TokenIssueTime": "true" }` matches requests where the key is absent, such as requests signed with long-term access keys. It does not test whether the value is an empty string, so use `StringEquals` with `""` for that.

## 15: How many versions can a customer managed policy keep?

A customer managed policy can keep up to five versions. Only one version is the default, and that is the version IAM evaluates. You can create a new version, change the default version, or delete an old one that is not the default. This makes it possible to roll back a policy change quickly.

## 16: What are AWS managed policies and can you change them?

AWS managed policies are created and maintained by AWS, such as `ReadOnlyAccess` or `AmazonS3ReadOnlyAccess`. You cannot change them. AWS can update them, and when it does, the change applies to every entity that uses them. If you need a custom version, copy the statements into a customer managed policy.

## 17: What are IAM tags and what can they be attached to?

IAM tags are key-value pairs attached to IAM principals, such as users and roles, and to policies, instance profiles and OIDC or SAML identity providers. They are different from tags on AWS resources such as buckets. IAM tags are mostly used for access control, because a policy can compare a principal's tags to a resource's tags.

## 18: What does sts:GetCallerIdentity return and does it need permissions?

`sts:GetCallerIdentity` returns the account ID, user ID and ARN of the credentials used to make the call. It does not need any IAM permission, so it works even when the principal has no policies. It is a common first check when a script has the wrong credentials.

```javascript
import { STSClient, GetCallerIdentityCommand } from "@aws-sdk/client-sts";

const sts = new STSClient({ region: "us-east-1" });
const identity = await sts.send(new GetCallerIdentityCommand({}));
console.log(identity.Account, identity.Arn);
```

## 19: What is the default session length for a role and what is the maximum?

When you assume a role with `sts:AssumeRole`, the default session lasts one hour. The role can be configured with a maximum session duration of up to 12 hours, and the caller can request a value up to that maximum with the `DurationSeconds` parameter. Role chaining is capped at one hour, whatever the role's maximum is.

## 20: What is a service role?

A service role is a role that an AWS service assumes on your behalf, for example so that a CloudFormation stack or a Lambda function can create resources. Its trust policy names the service principal, such as `cloudformation.amazonaws.com`, and not a user. You can limit the role so that only the service can use it in your account.

## 21: What is iam:PassRole?

`iam:PassRole` is the permission a user needs to give a role to a service. For example, to create a Lambda function with an execution role, the user needs `iam:PassRole` on that role. Without it, the user cannot hand the role to the service, even if they can create the function itself. It is one of the most common ways for users to gain more access than they should have.

## 22: What is the difference between AssumeRole and AssumeRoleWithWebIdentity?

`AssumeRole` is used by an IAM principal that is already in AWS, such as a user or another role, and it needs `sts:AssumeRole` permission. `AssumeRoleWithWebIdentity` is used by an outside caller that has a token from an OpenID Connect provider, such as Google or GitHub, and it does not need AWS credentials at all. The caller gets temporary credentials in both cases.

## 23: What is MFA and how does aws:MultiFactorAuthPresent work?

Multi-factor authentication (MFA) adds a second proof, such as a one-time code, on top of a password or access key. The condition key `aws:MultiFactorAuthPresent` is `true` when the caller signed in with MFA. Policies use it to require MFA for sensitive actions, but the key only exists for sessions that used MFA, so the check needs care (see question 91).

## 24: What is the difference between a console password and an access key?

A console password lets a human sign in to the AWS Management Console. An access key (an access key ID and a secret) lets a program sign API requests. A user can have one, the other, or both. For people, use Identity Center or a role. For programs, prefer roles over access keys.

## 25: How many access keys can an IAM user have at once?

An IAM user can have up to two access keys at the same time. Two keys make rotation easy, because you can create the second key, move your code to it, and then deactivate and delete the first key.

## 26: What credential sources does the AWS SDK for JavaScript v3 check by default?

The SDK uses a default provider chain. It checks the environment variables `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, then the shared config and credentials files, then web identity and SSO configuration, then the container or instance credentials endpoints. The first source that gives credentials wins. In a Lambda function or ECS task, the role credentials are usually found in the last steps.

## 27: How do you use a named profile with the AWS SDK for JavaScript v3?

Set the `AWS_PROFILE` environment variable to the profile name in your shared config file. You can also pass `profile` to a credential provider in code. The SDK then uses the credentials for that profile without you passing keys in the source code.

```bash
AWS_PROFILE=staging node index.js
```

## 28: What are AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and AWS_SESSION_TOKEN?

These are environment variables the SDK and CLI read for credentials. `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` hold the key pair. `AWS_SESSION_TOKEN` holds the extra token that comes with temporary credentials from STS, so it is needed whenever you use a role session or other temporary credentials.

## 29: How do you create an IAM user with the SDK?

Use `CreateUserCommand` from `@aws-sdk/client-iam`. The user is created with no permissions, so you add policies separately. Creating users in code is rarely needed in modern setups, because people and services should usually get roles.

```javascript
import { IAMClient, CreateUserCommand } from "@aws-sdk/client-iam";

const iam = new IAMClient({});
const result = await iam.send(
  new CreateUserCommand({
    UserName: "report-reader",
    Tags: [{ Key: "team", Value: "finance" }],
  }),
);
console.log(result.User.Arn);
```

## 30: How do you create an IAM role with a trust policy using the SDK?

Use `CreateRoleCommand` and pass the trust policy as a JSON string in `AssumeRolePolicyDocument`. The trust policy says who can assume the role. The example below lets the Lambda service assume the role.

```javascript
import { IAMClient, CreateRoleCommand } from "@aws-sdk/client-iam";

const trustPolicy = {
  Version: "2012-10-17",
  Statement: [
    {
      Effect: "Allow",
      Principal: { Service: "lambda.amazonaws.com" },
      Action: "sts:AssumeRole",
    },
  ],
};

const iam = new IAMClient({});
await iam.send(
  new CreateRoleCommand({
    RoleName: "orders-lambda-role",
    AssumeRolePolicyDocument: JSON.stringify(trustPolicy),
  }),
);
```

## 31: How do you attach a managed policy to a role with the SDK?

Use `AttachRolePolicyCommand` with the role name and the policy ARN. AWS managed policies use the ARN form `arn:aws:iam::aws:policy/...`, and customer managed policies use your account ID in the ARN.

```javascript
import { IAMClient, AttachRolePolicyCommand } from "@aws-sdk/client-iam";

const iam = new IAMClient({});
await iam.send(
  new AttachRolePolicyCommand({
    RoleName: "orders-lambda-role",
    PolicyArn:
      "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole",
  }),
);
```

## 32: How do you add an inline policy to a user with the SDK?

Use `PutUserPolicyCommand` with the user name, a policy name and the policy document as a JSON string. Inline policies belong to one entity and are deleted with it. For policies that you want to reuse, use a customer managed policy instead.

## 33: How do you list all roles in an account with the SDK?

Use the paginator `paginateListRoles` from `@aws-sdk/client-iam`. A single `ListRoles` call returns only a page of results, so the paginator follows the marker for you.

```javascript
import { IAMClient, paginateListRoles } from "@aws-sdk/client-iam";

const iam = new IAMClient({});
const names = [];
for await (const page of paginateListRoles({ client: iam }, {})) {
  for (const role of page.Roles ?? []) {
    names.push(role.RoleName);
  }
}
console.log(names.length, "roles");
```

## 34: How do you check which identity your Node.js code is using?

Call `GetCallerIdentityCommand` from `@aws-sdk/client-sts` and print the returned ARN. It shows the role or user that the SDK resolved from the credential chain, which is the fastest way to find out why an access denied error happens in the wrong account.

## 35: What steps do you need before you can delete an IAM user?

An IAM user that has any related items cannot be deleted directly. First delete or deactivate the access keys, delete signing certificates and SSH public keys, deactivate and delete MFA devices, delete the login profile, remove the user from all groups, and delete inline and attached policies. Then delete the user. The console does most of this for you, but the SDK needs each step.

## 36: Why can't you delete a role that still has an instance profile attached?

An instance profile holds a role, and the role cannot be deleted while it is still inside an instance profile. Remove the role from the instance profile with `RemoveRoleFromInstanceProfile`, detach managed policies, delete inline policies, and then delete the role. This order also avoids breaking any EC2 instance that still uses the profile.

## 37: What is the IAM Access Advisor, and what does it show?

Access Advisor (the service last accessed data) shows which AWS services a user or role has used and when it last used them. It is based on activity in the account and does not show which actions were used. Teams use it to find services that have not been used for a long time and remove permissions that are not needed.

## 38: Why should people use IAM Identity Center instead of IAM users?

IAM users are long-lived identities with passwords and access keys that someone must rotate and remove when a person leaves. IAM Identity Center signs people in through a directory or identity provider, gives them short-lived credentials and manages access to many accounts from one place. Most companies use Identity Center for people and roles for workloads.

## 39: What is a permission set in IAM Identity Center?

A permission set is a template of policies, such as an AWS managed policy like `ViewOnlyAccess` or a custom policy, that Identity Center applies to an account. When you assign a user or group to a permission set in an account, Identity Center creates a matching role in that account and the user can sign in to it.

## 40: What are identity sources in IAM Identity Center?

An identity source is where Identity Center gets its users and groups. It can be the built-in Identity Center directory, AWS Managed Microsoft AD, an AD Connector to your on-premises Active Directory, or an external identity provider that uses SAML 2.0 and SCIM. The identity source can be changed later, but users and assignments may need to be checked afterward.

## 41: What is an assignment in IAM Identity Center?

An assignment connects a user or group, a permission set and an AWS account. For example, the group `data-engineers` with the permission set `ReadOnly` in the account `prod-analytics` means members of that group can sign in to that account with read-only access. Assignments are the main way to control who can reach which account.

## 42: What is a SAML identity provider in IAM?

A SAML identity provider is an IAM resource that stores the metadata of an external identity system such as Okta or Active Directory Federation Services. A role can trust that provider, and users who sign in through it call `sts:AssumeRoleWithSAML` to get temporary credentials. This is an older way to federate than Identity Center, but many companies still use it.

## 43: What is an OIDC identity provider in IAM?

An OIDC identity provider in IAM is a registration for a service that issues OpenID Connect tokens, such as GitHub Actions or a Kubernetes cluster. You give IAM the issuer URL and the client IDs (audiences) that the tokens use. A role can then trust the provider, and callers use `sts:AssumeRoleWithWebIdentity` to get temporary credentials.

## 44: What does the Version element in a policy do, and what value should you use?

The Version element sets the policy language version. Use `"2012-10-17"` in every new policy. Without this value, IAM treats the policy with the older 2008 rules, and some features, such as policy variables like `${aws:username}`, do not work. The Version element is not the same as the policy version number that IAM keeps for managed policies.

## 45: What is the Sid element?

Sid is an optional statement ID. It is a text label, such as `"AllowReadOrders"`, that makes a policy easier to read, search and review. It does not affect how the policy is evaluated. Some services require unique Sid values inside a policy, so use distinct names.

## 46: What are the top-level elements of an IAM policy document?

A policy document is a JSON object with a `Version` and one or more statements in the `Statement` array. Each statement has an `Effect`, one of `Action` or `NotAction`, one of `Resource` or `NotResource`, and optionally a `Condition`, a `Sid` and a `Principal` (only in resource policies and trust policies).

## 47: How do you write one statement that covers several actions and resources?

Put the values in arrays. A statement can list several actions and several resource ARNs at once. Keep each statement focused on one purpose, so that reviewers can understand it quickly and so that a change to one part does not affect the others.

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:ListBucket"],
  "Resource": ["arn:aws:s3:::reports", "arn:aws:s3:::reports/*"]
}
```

## 48: Why is the AdministratorAccess managed policy risky to attach widely?

`AdministratorAccess` allows every action on every resource in the account, including changing IAM itself. Anyone who has it can create users, roles and keys and grant themselves anything else. It is useful for a small, trusted break-glass group, but it should not be attached to automation or to broad groups of people.

## 49: Where do you find IAM quotas, and what happens when you hit one?

IAM quotas, such as the number of roles or users in an account, are listed in the Service Quotas console and in the IAM documentation. When you hit a quota, the API call fails with a `LimitExceeded` error. Most quotas can be raised with a request, but some are fixed, so check before you design a system that creates many IAM entities.

## 50: Why does IAM eventual consistency matter in automation?

When you create or change an IAM entity, the change can take a few seconds to show up everywhere. A deployment that creates a role and then uses it right away may fail with a message that the role cannot be assumed. The usual fix is to retry the call for a short time instead of failing on the first error.

# Moderate Questions (51-100)

## 51: Walk through how IAM decides a request in the same account.

For a same-account request, IAM first checks for an explicit deny in any applicable policy. Applicable policies include identity-based policies, resource-based policies that name the principal, service control policies (SCPs) and resource control policies (RCPs), permissions boundaries, and session policies. If any of them denies, the request fails. If none denies, IAM needs at least one allow from the applicable policies. If there is no allow, the request is denied by default. When a permissions boundary or session policy applies, the action also has to be allowed by each of those.

## 52: How do you use attribute-based access control (ABAC) with tags?

ABAC compares tags on the caller with tags on the resource. For example, a policy can allow access only when the caller's `project` tag matches the resource's `project` tag. This lets one policy cover many teams and many resources, as long as tags are set and maintained correctly.

```json
{
  "Effect": "Allow",
  "Action": ["dynamodb:GetItem", "dynamodb:PutItem"],
  "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/*",
  "Condition": {
    "StringEquals": {
      "aws:ResourceTag/project": "${aws:PrincipalTag/project}"
    }
  }
}
```

## 53: How do you limit access to principals in your AWS organization?

Use the `aws:PrincipalOrgID` condition key with your organization ID. It is true only when the caller belongs to that organization. This is useful for a resource policy, such as on a bucket, because it allows your own accounts without listing each account ID.

```json
{
  "Effect": "Allow",
  "Principal": "*",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::shared-assets/*",
  "Condition": {
    "StringEquals": { "aws:PrincipalOrgID": "o-exampleorgid" }
  }
}
```

## 54: How does cross-account role assumption work from start to finish?

The caller account needs an identity policy that allows `sts:AssumeRole` on the target role's ARN. The target account needs a role whose trust policy names the caller account or role as a principal. Both sides must allow it. The caller then calls `AssumeRole`, gets temporary credentials for the target role, and uses them for the requests in the target account.

## 55: What is the ExternalId and when must you use it?

The ExternalId is a shared value that a third party must send when it assumes your role. Add a condition `sts:ExternalId` to the trust policy with that value. It protects against the confused deputy problem, where a vendor's service is tricked into using its access to your account on behalf of another customer. Use it whenever a third party assumes a role in your account.

## 56: How do you ask for a longer session when you assume a role in code?

Pass `DurationSeconds` to `AssumeRoleCommand`. The value must be between 900 seconds and the role's maximum session duration. If you ask for more than the maximum, the call fails.

```javascript
import { STSClient, AssumeRoleCommand } from "@aws-sdk/client-sts";

const sts = new STSClient({});
const result = await sts.send(
  new AssumeRoleCommand({
    RoleArn: "arn:aws:iam::210987654321:role/reporting-reader",
    RoleSessionName: "nightly-report",
    DurationSeconds: 3600,
  }),
);
console.log(result.Credentials.Expiration);
```

## 57: What is role chaining and what limit applies?

Role chaining happens when a role session assumes another role. The second session is limited to one hour, and it cannot be longer than the first session. Chaining is useful for hopping through a central account, but it adds latency and makes audit trails harder to read, so use it only when needed.

## 58: How do you use temporary role credentials in the SDK and keep them fresh?

Use `fromTemporaryCredentials` from `@aws-sdk/credential-providers` and pass it as the `credentials` option of a client. The SDK calls STS for you and refreshes the credentials before they expire, so you do not need to handle expiry yourself.

```javascript
import { S3Client, ListObjectsV2Command } from "@aws-sdk/client-s3";
import { fromTemporaryCredentials } from "@aws-sdk/credential-providers";

const s3 = new S3Client({
  region: "us-east-1",
  credentials: fromTemporaryCredentials({
    params: {
      RoleArn: "arn:aws:iam::210987654321:role/reporting-reader",
      RoleSessionName: "report-job",
    },
  }),
});

const list = await s3.send(new ListObjectsV2Command({ Bucket: "reports" }));
console.log(list.KeyCount);
```

## 59: How do you use an IAM Identity Center profile with the JavaScript SDK?

Set up the profile with the AWS CLI first, then use `fromSSO` from `@aws-sdk/credential-providers` with the profile name. `fromSSO` reads the cached SSO token from `aws sso login` and gets role credentials from Identity Center. If the token has expired, the SDK fails and you run `aws sso login` again.

```javascript
import { fromSSO } from "@aws-sdk/credential-providers";
import { S3Client } from "@aws-sdk/client-s3";

const s3 = new S3Client({
  region: "us-east-1",
  credentials: fromSSO({ profile: "analytics-readonly" }),
});
```

## 60: What steps set up AWS CLI sign-in with IAM Identity Center?

Run `aws configure sso` and enter the start URL of your Identity Center portal and the Region where Identity Center is set up. Choose the account and permission set, then give the profile a name. Sign in with `aws sso login --profile <name>`. The CLI stores short-lived credentials and refreshes them while the session is valid.

## 61: How does Identity Center create roles in target accounts?

When you assign a permission set to a user or group in an account, Identity Center creates an IAM role in that account, named with the prefix `AWSReservedSSO_`, followed by the permission set name and a hash. It also adds a trust policy so that the Identity Center service can federate users into it. You should not edit these roles by hand, because Identity Center manages them.

## 62: Why would you add a customer managed policy to a permission set?

AWS managed policies cover many common cases, but some teams need a rule AWS does not provide, such as access to one team's buckets. A permission set can include a customer managed policy with the same name in each account. You must create that policy in every target account first, or the provisioning step fails for that account.

## 63: How does Identity Center get users and groups from an external identity provider?

With an external identity provider, you use SAML 2.0 for sign-in and SCIM for automatic provisioning. The provider sends users and groups to Identity Center over SCIM, and Identity Center keeps them up to date as people join, move or leave. Without SCIM, you have to add users by hand or with a file upload, and removing someone from the provider does not remove their access.

## 64: How do you limit a GitHub Actions OIDC role to one branch?

Use the `sub` claim in the trust policy condition. The `sub` claim has the form `repo:<owner>/<repo>:ref:refs/heads/<branch>` for branch pushes. Use `StringEquals` for an exact branch name, or `StringLike` to match a pattern. This stops a pull request or a fork from assuming a role that can deploy to production.

```json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "repo:example-org/web-app:ref:refs/heads/main"
    }
  }
}
```

## 65: Why check the aud claim in an OIDC trust policy?

The `aud` claim says which service the token was meant for. If the trust policy does not check it, a token issued for a different service that uses the same issuer might be accepted. For GitHub Actions, the expected value is `sts.amazonaws.com`. Pair the `aud` check with a `sub` check, because `aud` alone does not say which repository or branch made the request.

## 66: How do you register an OIDC identity provider with the SDK?

Call `CreateOpenIDConnectProviderCommand` with the issuer URL, the client IDs (audiences) and, when required, the thumbprints of the issuer's certificate. The issuer URL must use HTTPS. For common providers, such as GitHub, AWS trusts a known list of certificate authorities, so you may not need to set your own thumbprint.

```javascript
import {
  IAMClient,
  CreateOpenIDConnectProviderCommand,
} from "@aws-sdk/client-iam";

const iam = new IAMClient({});
await iam.send(
  new CreateOpenIDConnectProviderCommand({
    Url: "https://token.actions.githubusercontent.com",
    ClientIDList: ["sts.amazonaws.com"],
  }),
);
```

## 67: How does SAML federation work with AssumeRoleWithSAML?

The user signs in to the external identity provider, which returns a SAML assertion. The assertion says which roles the user may use, and it names the SAML provider in IAM. The client sends the assertion with `sts:AssumeRoleWithSAML`, and STS returns temporary credentials for the chosen role. The role trust policy must name the SAML provider as a federated principal.

## 68: How do you set a permissions boundary on a role with the SDK?

Call `PutRolePermissionsBoundaryCommand` with the role name and the ARN of a managed policy. The boundary is a managed policy, not inline. It limits the maximum permissions the role can use, and it does not grant permissions by itself.

```javascript
import {
  IAMClient,
  PutRolePermissionsBoundaryCommand,
} from "@aws-sdk/client-iam";

const iam = new IAMClient({});
await iam.send(
  new PutRolePermissionsBoundaryCommand({
    RoleName: "team-app-role",
    PermissionsBoundary: "arn:aws:iam::123456789012:policy/team-boundary",
  }),
);
```

## 69: What is a permissions boundary used for, and what does it not do?

A permissions boundary caps the permissions that an identity policy can grant to a user or role. A common use is to let a team create its own roles while making sure those roles never exceed a fixed set of rights. It does not grant any access on its own. An action must be allowed by both the identity policy and the boundary.

## 70: How do you make sure developers set a boundary on every role they create?

Add a condition on `iam:CreateRole` that requires the `iam:PermissionsBoundary` key to equal a specific boundary ARN. Developers who try to create a role without that boundary get `AccessDenied`. Pair it with a rule that blocks changes to the boundary policy itself and to the role's boundary, so a developer cannot remove it later.

```json
[
  {
    "Effect": "Deny",
    "Action": "iam:CreateRole",
    "Resource": "*",
    "Condition": {
      "Null": { "iam:PermissionsBoundary": "true" }
    }
  },
  {
    "Effect": "Deny",
    "Action": ["iam:CreateRole", "iam:PutRolePermissionsBoundary"],
    "Resource": "*",
    "Condition": {
      "StringNotEqualsIfExists": {
        "iam:PermissionsBoundary": "arn:aws:iam::123456789012:policy/team-boundary"
      }
    }
  },
  {
    "Effect": "Deny",
    "Action": "iam:DeleteRolePermissionsBoundary",
    "Resource": "*"
  }
]
```

The first statement catches a `CreateRole` call with no boundary at all. A plain `StringNotEquals` does not match when the key is missing, so the `Null` check is needed. The second statement catches a boundary that is set to the wrong policy.

## 71: How do you limit iam:PassRole to specific roles?

Set the `Resource` element of the `iam:PassRole` statement to the ARNs of the roles the user may pass, and add a `Condition` with `iam:PassedToService` to limit which service receives the role. Never use `"Resource": "*"` with `iam:PassRole` for a user who can also create compute resources, because that lets them pass an admin role to a service they control.

```json
{
  "Effect": "Allow",
  "Action": "iam:PassRole",
  "Resource": "arn:aws:iam::123456789012:role/lambda-exec-*",
  "Condition": {
    "StringEquals": { "iam:PassedToService": "lambda.amazonaws.com" }
  }
}
```

## 72: How do you check whether a policy allows an action with the SDK?

Use `SimulatePrincipalPolicyCommand` in `@aws-sdk/client-iam`. Pass the principal ARN, the action names and the resource ARNs, and read the `EvalDecision` for each one. It is useful in tests, because it runs the same evaluation logic as AWS, but it does not cover every condition, so check important cases against real calls too.

```javascript
import { IAMClient, SimulatePrincipalPolicyCommand } from "@aws-sdk/client-iam";

const iam = new IAMClient({});
const result = await iam.send(
  new SimulatePrincipalPolicyCommand({
    PolicySourceArn: "arn:aws:iam::123456789012:role/orders-lambda-role",
    ActionNames: ["s3:PutObject", "s3:DeleteObject"],
    ResourceArns: ["arn:aws:s3:::orders-bucket/*"],
  }),
);
for (const r of result.EvaluationResults) {
  console.log(r.EvalActionName, r.EvalDecision);
}
```

## 73: What does IAM Access Analyzer's policy validation check?

`ValidatePolicy` in IAM Access Analyzer checks a policy document for syntax errors, for wrong elements or action names, and for security warnings. It also gives suggestions, such as a better way to write a condition. You can run it on identity policies, resource policies and trust policies before deploying them, which catches many mistakes early.

## 74: What is the difference between external access findings and unused access findings in Access Analyzer?

External access findings show resources, such as S3 buckets, IAM roles or KMS keys, that can be reached from outside your zone of trust (an account or organization). Unused access findings show roles and users with permissions that were never used, or that were not used in a set period. The first is about who can get in, and the second is about permissions that are not needed.

## 75: How do you create a least-privilege policy from real CloudTrail activity?

Use IAM Access Analyzer policy generation. You pick a role and a period, Access Analyzer reads CloudTrail activity for that role, and it creates a draft policy that allows only the actions seen. Review the draft before you use it, because a quiet period may miss actions that run only at the end of the month or during an incident.

## 76: How do you act on an unused access finding?

Look at the role or user, confirm with the owner that the unused services are no longer needed, and remove those permissions. Access Analyzer can also generate a policy that matches the used access only. Many teams start by archiving findings they do not plan to act on, so the list stays useful.

## 77: How do you use service last accessed data to remove permissions?

Call `GenerateServiceLastAccessedDetails` for a role or user, then read the results with `GetServiceLastAccessedDetails`. The results show which services were used and when. Services with no use for a long time are candidates for removal. Check the data first, because it covers services, not individual actions.

## 78: How do you check a policy change in CI with CheckNoNewAccess?

Use `CheckNoNewAccessCommand` from `@aws-sdk/client-accessanalyzer`. Pass the existing policy and the new policy. The result is `PASS` when the new policy does not grant any access that the old one did not, and `FAIL` otherwise. Run it in the pipeline so a pull request that adds access fails before it is merged.

```javascript
import {
  AccessAnalyzerClient,
  CheckNoNewAccessCommand,
} from "@aws-sdk/client-accessanalyzer";

const analyzer = new AccessAnalyzerClient({});
const result = await analyzer.send(
  new CheckNoNewAccessCommand({
    existingPolicyDocument: JSON.stringify(currentPolicy),
    newPolicyDocument: JSON.stringify(proposedPolicy),
    policyType: "IDENTITY_POLICY",
  }),
);
console.log(result.result, result.message);
```

## 79: Why does s3:ListBucket need the bucket ARN and not the object ARN?

`s3:ListBucket` works on the bucket itself, so its resource is `arn:aws:s3:::bucket-name`. `s3:GetObject` and `s3:PutObject` work on objects, so their resource is `arn:aws:s3:::bucket-name/*`. A statement that lists both in one `Resource` array needs both ARNs, and a common bug is to give only the object ARN and then wonder why listing fails.

## 80: What do ForAnyValue and ForAllValues do in a condition?

They are set operators for multi-valued condition keys, such as tags or a list of values in a request. `ForAnyValue` is true when at least one value in the request matches. `ForAllValues` is true when every value in the request matches, and it is also true when the request has no values at all. Because of that last behavior, `ForAllValues` can make a deny statement fail to match when you expect it to.

## 81: How do you let a Lambda function read one DynamoDB table with least privilege?

Create a role with the Lambda trust policy and attach a policy that lists only the read actions and the table ARN. Keep the basic logging permissions in the managed `AWSLambdaBasicExecutionRole` policy. Avoid `dynamodb:*` and wildcard resources, because a bug or a compromised function could then reach every table in the account.

```json
{
  "Effect": "Allow",
  "Action": ["dynamodb:GetItem", "dynamodb:Query"],
  "Resource": [
    "arn:aws:dynamodb:us-east-1:123456789012:table/orders",
    "arn:aws:dynamodb:us-east-1:123456789012:table/orders/index/*"
  ]
}
```

## 82: What is the difference between an ECS task role and a task execution role?

The task execution role is used by the ECS agent to pull the container image, write logs and read secrets for the container setup. The task role is used by the application code inside the container when it calls AWS APIs. Keep them separate, so the code cannot pull images or read the secrets that the agent uses, and so the agent cannot use the app's permissions.

## 83: How do you allow an S3 bucket to be used only by one role?

Use a bucket policy with an explicit deny for every principal except the role. Use the `aws:PrincipalArn` condition key with the role ARN. For a role session, `aws:PrincipalArn` holds the role ARN, not the session ARN, so the session name does not change the match. The `sts:AssumeRole` caller can still get a session, so pair this with a trust policy that only lists the intended callers.

## 84: What are session tags and how do you pass them?

Session tags are tags that you pass when you assume a role. They last for that session only, and policies can compare them to tags on resources or to the role's own tags. You pass them with the `Tags` parameter of `AssumeRole`. They are a good way to carry a user's team or project into the session for ABAC checks.

```javascript
import { STSClient, AssumeRoleCommand } from "@aws-sdk/client-sts";

const sts = new STSClient({});
const result = await sts.send(
  new AssumeRoleCommand({
    RoleArn: "arn:aws:iam::210987654321:role/app-session",
    RoleSessionName: "alice",
    Tags: [{ Key: "project", Value: "billing" }],
  }),
);
```

## 85: What are transitive session tags?

A transitive session tag stays on the session when it is used to assume another role in a chain. Without the transitive flag, the tag is dropped on the next hop. Mark a tag as transitive with `TransitiveTagKeys` in `AssumeRole`, and only do it for tags you want to carry all the way through, because they can be used by every later role in the chain.

## 86: How do you deactivate an access key with the SDK?

Call `UpdateAccessKeyCommand` with the user name, the access key ID and `Status: "Inactive"`. A deactivated key stops working right away but still exists, so you can check for failures and turn it back on if needed. Delete it with `DeleteAccessKeyCommand` after the owners confirm nothing uses it.

## 87: How do you let a user rotate their own access keys and nothing else?

Write a policy that allows `iam:CreateAccessKey`, `iam:DeleteAccessKey`, `iam:ListAccessKeys` and `iam:UpdateAccessKey` only on the user's own ARN. Use the policy variable `${aws:username}` in the resource, so the same policy works for every user. The user can then rotate keys without asking an admin, and cannot touch other people's keys.

```json
{
  "Effect": "Allow",
  "Action": [
    "iam:CreateAccessKey",
    "iam:DeleteAccessKey",
    "iam:ListAccessKeys",
    "iam:UpdateAccessKey"
  ],
  "Resource": "arn:aws:iam::123456789012:user/${aws:username}"
}
```

## 88: How do policy variables like ${aws:username} work?

A policy variable is a placeholder that IAM replaces with a value from the request when it evaluates the policy. Common ones are `${aws:username}`, `${aws:PrincipalTag/team}` and `${aws:userid}`. They let one policy serve many people or teams. If the variable has no value for a request, the statement may not match, so check that the identity has the value you expect.

## 89: What does an AccessDenied error on sts:AssumeRole mean, and how do you fix it?

It means one of the two sides of the trust did not allow the call. Check whether the caller's identity policy allows `sts:AssumeRole` on the target role ARN. Then check the target role's trust policy, which must name the caller. Also check for an explicit deny in an SCP, a boundary or a session policy, and for a typo in the role ARN or a wrong account ID.

## 90: How do you restrict a role's trust policy to a specific source account?

Add `aws:SourceAccount` or `aws:SourceArn` to the trust policy condition. These keys are set by AWS services when they assume the role for you, so they show which account or resource caused the call. This blocks the confused deputy problem for service roles, where a different customer's resource could otherwise make the service use your role.

## 91: How do you require MFA with a policy?

Add a deny statement that applies when `aws:MultiFactorAuthPresent` is `false`. Use `BoolIfExists` so that requests without the key at all are also denied. Exempt the actions a user needs to set up MFA itself, such as `iam:CreateVirtualMFADevice` and `iam:EnableMFADevice`, or the user will be locked out before they can enroll.

```json
{
  "Effect": "Deny",
  "NotAction": [
    "iam:CreateVirtualMFADevice",
    "iam:EnableMFADevice",
    "iam:ListMFADevices",
    "sts:GetSessionToken"
  ],
  "Resource": "*",
  "Condition": {
    "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" }
  }
}
```

## 92: How do you let a role be used only during business hours?

Use date operators on `aws:CurrentTime`, such as `DateLessThan` and `DateGreaterThan`. IAM date conditions take absolute UTC timestamps, so they fit a fixed window such as a contract period or a change freeze. They cannot express a repeating daily window. For that, a scheduled job that attaches or detaches the role's permissions is the usual approach. Note that IAM has no `DateNotBetween` operator, so each limit needs its own statement or its own `Allow`.

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::audit-logs/*",
  "Condition": {
    "DateLessThan": { "aws:CurrentTime": "2027-03-31T23:59:59Z" }
  }
}
```

## 93: What does aws:RequestedRegion restrict, and what is the caveat?

`aws:RequestedRegion` contains the Region the request was sent to. A policy can use it to deny actions in Regions you do not use. The caveat is that global services, such as IAM and Route 53, are not tied to one Region. Exempt them, or you may block calls that should work, and check the list of global services before you roll out such a rule.

## 94: What is the difference between wildcard resources and specific ARNs for list actions?

Many list actions do not support resource-level permissions, so AWS needs `"Resource": "*"` for them. When an action does support it, a specific ARN is better, because the caller can only list the resource you name. Use `*` only when AWS requires it, and split list actions into their own statement so the wildcard is easy to find in a review.

## 95: Why does s3:GetObject need the object path with /* in its ARN?

Object actions apply to objects inside the bucket, and an object's ARN includes its key, such as `arn:aws:s3:::bucket/report.csv`. The `/*` matches every key. An ARN with only the bucket name does not match object actions, so the policy would silently not allow them. This is one of the most common reasons a policy looks right but is denied.

## 96: How would you organize IAM roles for 20 teams in one account?

Give each team its own path, such as `/teams/payments/`, and tag each role with the team name. Use one permissions boundary for all team roles, and write policies that use `${aws:PrincipalTag/team}` to match resources with the same tag. This keeps the number of policies low and makes the audit trail clear, because each role name says which team owns it.

## 97: How do you update a role's trust policy with the SDK?

Call `UpdateAssumeRolePolicyCommand` with the role name and the new trust policy as a JSON string. The change takes effect after IAM propagates it, which can take a few seconds. Test the new policy with a real `AssumeRole` call before you remove the old access, so you do not lock out a pipeline.

```javascript
import { IAMClient, UpdateAssumeRolePolicyCommand } from "@aws-sdk/client-iam";

const iam = new IAMClient({});
await iam.send(
  new UpdateAssumeRolePolicyCommand({
    RoleName: "deploy-role",
    PolicyDocument: JSON.stringify(newTrustPolicy),
  }),
);
```

## 98: How do you test IAM policies in CI?

Run three kinds of checks. Use `ValidatePolicy` to catch syntax and security warnings, `CheckNoNewAccess` to stop changes that add access, and `SimulatePrincipalPolicy` to confirm that the expected actions are allowed and the risky ones are denied. Store the expected results in the repo so a change that breaks them fails the build.

## 99: How do you use ArnLike with aws:SourceArn in a trust policy?

Use `ArnLike` with the `aws:SourceArn` key to allow a service only when the call comes from a resource matching a pattern. For example, an EventBridge rule in one account can be trusted to use a role only for rules whose ARN matches a set pattern. Keep the pattern tight, because a wildcard that matches every resource in every account brings back the confused deputy problem.

## 100: How would you troubleshoot an AccessDenied error step by step?

Start with the exact action, resource and principal in the error message, and confirm the caller with `GetCallerIdentity`. Check the identity policies, the resource policy, and any permissions boundary or session policy. Then check SCPs and RCPs in Organizations, and look for an explicit deny. Use the policy simulator or `SimulatePrincipalPolicy` to see the decision, and check CloudTrail for the denied event, which shows the reason.

# Advanced Questions (101-150)

## 101: How do SCPs, RCPs, identity policies and resource policies all combine for one request?

Organizations policies and IAM policies sit in layers. For the principal side, the request needs an allow from the identity policy, and it must not be blocked by an SCP, a permissions boundary or a session policy. For the resource side, an RCP sets the upper limit on who can reach a resource, and the resource policy can grant access. A same-account request needs an allow on either side, while a cross-account request needs an allow from the identity side and the resource side, and the SCPs and RCPs must not deny it.

## 102: How does cross-account access differ for S3 buckets compared with IAM roles?

For an S3 bucket, a bucket policy can name an IAM role or user from another account as a principal. The other account must still give its own principal permission on the bucket ARN, because the call is made by a principal in that account. For a role, the caller must be allowed to call `sts:AssumeRole`, and the role's trust policy must name the caller. The role route gives one set of permissions across many resources, while the bucket route is limited to that bucket.

## 103: What can RCPs do that SCPs cannot?

SCPs limit what principals in your organization can do, and they do not apply to principals outside it. RCPs limit access to resources in your organization, and they apply to requests from principals outside the organization too. That makes RCPs a way to stop a resource from being reached by anyone outside your trust boundary, even if the outside caller has a valid resource policy on their side. They are not a replacement for SCPs, because they only apply to the resource types AWS supports.

## 104: Which services support RCPs, and how do you check the current list?

At launch in late 2024, RCPs covered Amazon S3, AWS STS, AWS KMS, Amazon SQS and AWS Secrets Manager. AWS later added Amazon ECR and Amazon OpenSearch Serverless. The list grows over time, so check the official "services that support RCPs" page in the Organizations user guide before you rely on an RCP for a given service. Do not assume that a service has RCP support because it has SCP support.

## 105: Why does an RCP deny by default, and how is that different from an SCP?

An RCP is an allow list. If no RCP statement allows a request, it is denied, so AWS attaches the managed `RCPFullAWSAccess` policy to resources by default to keep normal access working. An SCP is a deny list by default, where the `FullAWSAccess` policy allows everything, and you add deny statements to restrict it. Replacing or detaching the default RCP policy can therefore block access that you did not expect, so test the change first.

## 106: What happens to Identity Center when you change a permission set?

Identity Center updates the role in each assigned account after you provision the change. Users are not signed out automatically, but their new sessions get the new permissions, and sessions that are already open keep the old ones until they end. If someone edited the generated role by hand in the account, the next provisioning run overwrites those edits, so manual changes to these roles are a common source of drift.

## 107: How does the evaluation logic treat a resource policy that names a role ARN?

For a same-account request, a resource policy that names an IAM user ARN is not limited by an implicit deny in an identity policy, a boundary or a session policy. A resource policy that names a role ARN is still limited by an implicit deny in the permissions boundary or session policy of that role session. This is why a role session with a narrow session policy can be blocked from a bucket even when the bucket policy allows the role ARN. Always confirm the principal type when you design a resource policy.

## 108: How do session policies interact with the role's identity policy?

A session policy, passed when you call `AssumeRole`, does not grant permissions. It sets a ceiling for that session, and the effective permissions are the intersection of the session policy and the role's identity policy. Use it to hand a short-lived, narrow token to a script without creating a new role. An explicit deny in the session policy still wins over any allow.

## 109: How do role chaining and session policies behave together?

When a session assumes another role, the new session is limited by its own session policy and by the target role's identity policy. The session policy from the first hop does not carry over, so each hop needs its own restriction. Also remember the one hour limit on chained sessions, which applies to the session duration no matter what the target role allows.

## 110: How do session tags work with ABAC and what are the design risks?

Session tags are passed in the `AssumeRole` call and checked in policies with `aws:PrincipalTag`. The risk is that a caller who can pass tags can claim any team or project value if the trust policy does not restrict it. Lock down which tags can be set with the `sts:TagSession` permission and tag-key conditions in the trust policy, and use `sts:TransitiveTagKeys` deliberately. Without these limits, ABAC can become an easy path to access other teams' data.

## 111: How do you design ABAC for a multi-tenant SaaS app built on IAM?

Use one role per tenant or per tier, and tag the session with the tenant ID set by your own trusted backend. Then write a policy that compares `aws:PrincipalTag/tenant` with `aws:ResourceTag/tenant` on each object. The main risk is that the backend must set the tag from the verified user, never from the request body. Test cross-tenant access in CI, because one missing condition exposes every tenant's data.

## 112: When is ABAC a poor fit compared with role-based access control (RBAC)?

ABAC works well when resources carry reliable tags and the number of teams is large. It is a poor fit when tags are often missing or wrong, because a missing tag can deny access that should work, or allow access when the tag is set to a value that matches by accident. When roles are few and stable, RBAC is simpler to audit. Many teams use both, with RBAC for the broad rights and ABAC for the fine boundaries between teams.

## 113: What are the risks of iam:PassRole with a wildcard resource?

If a user can call `iam:PassRole` on any role, and can also create a resource that runs code, such as a Lambda function, an EC2 instance or a CodeBuild project, the user can run code with the power of that role. An admin role passed this way gives full access. This is why `PassRole` should name exact role ARNs, be limited with `iam:PassedToService`, and be reviewed whenever a new service is allowed.

## 114: What does a trust policy with Principal set to "*" mean, and when is it acceptable?

A `"Principal": "*"` in a trust policy means any principal in any account can try to assume the role, which is almost never what you want. It is acceptable only with strong conditions, such as `aws:PrincipalOrgID` or `aws:SourceArn`, so that the set of callers is small. Access Analyzer flags a role like this as an external access finding, and the fix is usually to name the specific account or service principal.

## 115: How do you restrict a role so only principals in one OU can assume it?

Use `aws:PrincipalOrgPaths` in the trust policy condition. It holds the organization path of the caller, such as `o-exampleorgid/r-root/ou-prod-123/*`. This lets you tie access to an organizational unit without listing each account ID, and it keeps working when accounts move between OUs, because the check uses the current path.

## 116: How do you protect a role from being edited by its own admins?

Use an SCP or a boundary that denies `iam:UpdateAssumeRolePolicy`, `iam:PutRolePolicy`, `iam:AttachRolePolicy` and `iam:DeleteRolePermissionsBoundary` on the protected role. Apply it at the organization or OU level, and exempt only the pipeline role that owns the change. This keeps a compromised admin from quietly widening the trust policy or removing the boundary.

## 117: How do you reduce the blast radius of a compromised CI role that uses OIDC?

Limit the trust policy to one repository, one branch and one audience, as discussed earlier. Keep the role's permissions to the one environment it deploys to, and separate production from staging into different roles and accounts. Set a short session duration, add a permissions boundary, and alert on any `AssumeRoleWithWebIdentity` call from an unexpected `sub` value, which shows a misused or forged workflow.

## 118: What does the Identity Center session duration control?

The session duration in Identity Center controls how long a user's sign-in to an account stays valid before they must sign in again, and it is set per permission set. The role session created for that user has its own duration, which Identity Center manages. Keep the duration short for admin permission sets and longer for read-only roles, so the users with the most power have the shortest windows.

## 119: How do you use the credential report to find risky identities?

The credential report lists every user and the state of their password, access keys and MFA device. The columns to check are the password last used date, each access key's active flag and last rotated date, and whether MFA is active. Users with a password but no MFA, or with an old access key that has not been used for a long time, are the first to fix. Generate the report on a schedule, because it reflects the state at the time it was created.

## 120: How do you read the access key last used data?

`GetAccessKeyLastUsed` returns the last date and time an access key was used, the service and the Region. It is the right way to find out whether a key is still needed, because the credential report only shows dates, not the service. Before you deactivate a key, check its last used service, so you know which application will break.

## 121: How do you use AWS Config to watch IAM posture?

Turn on AWS Config and enable managed rules that check IAM hygiene, such as rules for user MFA, for root access keys and for policies that grant full admin rights. Each rule reports compliant or noncompliant resources, and you can send those results to Security Hub or an alert. Use custom rules for checks that the managed rules do not cover, such as the rule that every role has a boundary.

## 122: How do you detect IAM changes in real time?

Send the CloudTrail management events for IAM to EventBridge, and create rules for calls such as `CreateRole`, `AttachRolePolicy`, `PutUserPolicy` and `CreateAccessKey`. Include the calling identity and the target in the alert. Route the highest risk events, such as attaching an admin policy, to a human, and send the rest to a dashboard or a ticket queue.

## 123: How do you handle IAM eventual consistency in a deployment pipeline?

Create the role, then wait and retry the step that uses it. A Lambda function created in the same pipeline may fail with a message that the role cannot be assumed until IAM propagates the trust policy. Use a retry with backoff for errors like this, and keep the retry limited to a few minutes, so a real misconfiguration still fails quickly.

## 124: How do you move a company from IAM users to IAM Identity Center?

Start with an inventory of users, their access keys, and the services they use, based on the credential report and last accessed data. Set up Identity Center with the identity source, create permission sets, and assign groups to accounts. Move each person to the Identity Center sign-in, then move the workloads to roles. Remove access keys last, after monitoring confirms that nothing uses them.

## 125: How does IAM Roles Anywhere give on-premises workloads AWS credentials?

Roles Anywhere lets a workload that has an X.509 certificate issued by a trusted certificate authority get temporary AWS credentials. You register the CA as a trust anchor, create a profile that maps the certificate to a role, and the workload calls the Roles Anywhere `CreateSession` API with a signed request. This avoids storing access keys on servers outside AWS, but the certificate lifecycle becomes the thing you must manage well.

## 126: When would you use GetSessionToken, and what are its limits?

`sts:GetSessionToken` returns temporary credentials for an IAM user, which is useful for a user who must use MFA with the CLI, because the session carries the MFA result. Those credentials cannot call most IAM and STS operations, and they do not carry the permissions of a role. Prefer role sessions with Identity Center for new designs, and use `GetSessionToken` only for legacy CLI setups.

## 127: How do you design deployment roles for a multi-account CI/CD setup?

Put the pipeline in a tools account and give it one role per target account, with a trust policy that names the pipeline role and a short session. Each target role has permissions only for that account's deploy tasks, and it has a boundary. Keep the number of hops low, so the audit trail stays clear. Use separate roles for planning and applying changes, so a plan job cannot change anything.

## 128: How do you find every principal that can assume a role?

Read the role's trust policy first, then list the principals it names. For accounts that are open to the organization, check the `aws:PrincipalOrgID` condition. Also check identity policies in other accounts that grant `sts:AssumeRole` on the ARN, because a trust policy alone does not show who can reach the role. IAM Access Analyzer external access findings help, but they cover only the zone you set as the analyzer boundary.

## 129: How do you separate duties between dev and prod accounts?

Put dev and prod in separate accounts and separate Identity Center permission sets. Developers get broad access in dev and read-only access in prod. Production changes go through a deploy role that only the pipeline can assume, after a review. Use SCPs to keep prod from being changed by any principal outside that path, including admins, so one compromised laptop cannot change production.

## 130: Which IAM quotas cause trouble at scale, and how do you plan for them?

Watch the number of roles and policies per account, the number of managed policies attached to one role or user, the size of inline policies and the size of trust policies. Size limits are measured in characters, and a policy with many long ARNs can hit them early. Check the quotas in Service Quotas, plan an account split before you grow near a limit, and request increases early when a limit is adjustable.

## 131: How do you keep policies small when a role needs many permissions?

Split permissions into several managed policies by purpose, such as read data, write data and logs, instead of one big inline policy. Group actions that share a resource into one statement, and use wildcards only where they are needed. Long lists of ARNs can be generated in your build step, and a test should check the final size so a change that pushes a policy over the limit fails before deployment.

## 132: What happens to a signed IAM request as it reaches AWS?

The SDK signs the request with SigV4, using the secret access key to create a signature over the request details. AWS recomputes the signature with the secret it has for that access key ID, and it rejects the request if the signature or the timestamp is wrong. The secret key itself is never sent. The request then goes through IAM policy evaluation for the principal the key belongs to.

## 133: How does a Lambda function get its credentials at runtime?

Lambda provides the execution role's temporary credentials as environment variables, such as `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN`, to each execution environment. The SDK picks them up through its default chain. AWS rotates them before they expire, so code should read them from the SDK and not cache them for longer than the environment lives.

## 134: How does an ECS task get its role credentials?

ECS sets the `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` environment variable inside the container. The SDK calls the local endpoint at that address, and the ECS agent returns temporary credentials for the task role. The container never sees a long-lived key, and the agent renews the credentials on its own before they expire.

## 135: What are the pitfalls of NotPrincipal in a deny statement?

A deny with `NotPrincipal` denies everyone except the listed principals, including principals from other accounts and services that you did not think of. It is easy to lock out your own break-glass role or a service that must call the resource. Test the statement with several principals, including the root user of each account and each service that uses the resource, before you apply it.

## 136: Why is an Allow statement with NotAction risky, and what should you use instead?

An Allow with `NotAction` grants every action except the listed ones, so new services and new actions are allowed by default. It is almost always too broad. Use an explicit list of actions with `Allow`, or use a `Deny` with `NotAction` to block everything except a small set. The deny form fails closed when AWS adds new actions.

## 137: How do you design delegated IAM administration?

Give a team the right to create roles only under its own path, with its own boundary required on every role, and deny changes to other teams' roles and to the boundary itself. Give them the right to attach only approved policies. Keep the policy that grants the delegation in a central account, and review the delegated admin's permissions regularly, because delegated IAM rights are often the path to full admin.

## 138: How do you make sure an OIDC role cannot be used from a forked repository?

GitHub Actions includes the repository owner and the event in the `sub` and other claims, so a fork has a different `sub` than your main repository. Use `StringEquals` on the `sub` claim with your repo and branch. You can also check the `repository_owner` and `event_name` claims, so a pull request event cannot assume a deploy role even when it comes from the same repo.

## 139: What does an IAM Access Analyzer archive rule do?

An archive rule automatically archives findings that match conditions you set, such as findings for a known trusted account or for a resource type you approve. It helps teams keep the findings list focused on new and unexpected access. Review archive rules as carefully as policies, because a rule that is too broad can hide a real exposure.

## 140: How do you handle Identity Center permission set drift caused by manual edits?

Find the drift first. Compare the generated roles with what Identity Center expects, and check CloudTrail for manual `PutRolePolicy` or `AttachRolePolicy` calls on `AWSReservedSSO_` roles. Then move the approved change into the permission set and provision it, so the source of truth is in Identity Center. Lock down the generated roles with an SCP so that only Identity Center can change them.

## 141: Why does the role session name matter?

The role session name is part of the assumed role ARN and shows in CloudTrail. It should identify the person or workload, such as a user name or a job ID, so you can tell who did what. Many teams use the Identity Center user ID or the CI run ID for this purpose. Without a useful session name, many role sessions look the same in an audit, and incident responders lose time.

## 142: What is sts:SourceIdentity, and why use it?

`sts:SourceIdentity` is a value you set when you assume a role, and it is carried through every later role session in the chain. Unlike the session name, AWS does not let the caller change it later, so it can be used in policies and audit logs as a stable identity. Use it when you need to know the original person behind a chain of roles, such as during an incident investigation.

## 143: How do you use aws:SourceAccount and aws:SourceArn in resource policies?

Use them when an AWS service acts on a resource for you, such as an S3 bucket sending events to an SNS topic or a CloudWatch alarm calling a Lambda function. Set `aws:SourceAccount` to your account ID, or `aws:SourceArn` to the exact resource ARN that should trigger the call. This closes the confused deputy gap, where another customer's resource could reuse the service's access to your topic.

## 144: How do you verify that a policy change will not break production?

Run `CheckAccessNotGranted` and `CheckNoNewAccess` in CI to see the change in access. Then run `SimulatePrincipalPolicy` for the actions the workload needs, and run an end-to-end test in a staging account with the same policy. Deploy the change with a canary role first, and keep the previous policy version ready for a fast rollback.

## 145: How do you find and clean up unused IAM roles safely?

Use the last accessed data and CloudTrail to find roles that have not been used for a long time. Tag each candidate and notify its owner. Detach its policies and deny its use with a temporary policy for a few weeks, which shows any breakage without deleting anything. Delete the role only after no complaints come in, and keep the role's definition in source control so you can restore it.

## 146: How do you recover if an SCP or a policy locks you out?

Use the root user of the management account, since SCPs do not restrict the management account's root user. Remove or fix the policy from there, and then review the change. For member accounts, the root user is also limited by SCPs, so use the management account to detach the offending SCP from the OU. Keep a break-glass procedure written down and tested, with the root credentials stored safely, because a lockout in production is hard to fix quickly.

## 147: How do managed policy versions help you roll back a change?

Each customer managed policy keeps up to five versions, and one is the default. When a new version causes problems, call `SetDefaultPolicyVersion` with the older version ID to roll back at once. Every role and user that uses the policy gets the old rules, and no attachment has to change. Delete old versions only after the new one has run in production for a while.

## 148: How would you design IAM for many microservices in one account?

Give each service its own role with a clear name and path, and a boundary that caps all service roles. Use tags for owner and environment, and grant each service access to only its own queues, tables and secrets, using resource ARNs or tag conditions. Keep the number of shared roles low, and review the set of roles each quarter, since roles multiply quickly as services are added.

## 149: A client gets InvalidIdentityToken from AssumeRoleWithWebIdentity. What do you check?

Start with the token itself: check that it is not expired, and that the issuer URL matches the OIDC provider in IAM exactly, including any trailing slash. Check the `aud` claim against the client IDs registered in the provider and the trust policy. Check the clock on the client, because a large skew can make a fresh token look expired. Finally check the signing keys, since the provider's keys must be reachable over HTTPS for IAM to verify the token.

## 150: What should you check in an IAM change before you deploy it?

Check the identities that change, the actions added or removed, and the resources they apply to. Run `ValidatePolicy`, `CheckNoNewAccess` and `SimulatePrincipalPolicy` in CI, and review any new trust relationship, `iam:PassRole` grant or `Principal` set to `*`. Confirm the change does not weaken a boundary or an SCP, and plan a rollback path with the previous policy version. Last, check that the change is in source control with a reviewer's approval.
