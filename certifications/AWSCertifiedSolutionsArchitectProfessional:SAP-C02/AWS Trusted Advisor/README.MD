# AWS Trusted Advisor

`AWS Trusted Advisor is an account-level advisory service that inspects AWS resource configurations and usage and provides best-practice checks and recommendations across categories such as cost optimization, security, fault tolerance, and performance. It operates by running predefined checks against account resources and presenting findings through the AWS Management Console and programmatic APIs. It is used by operations, security, and platform teams to identify configuration issues and opportunities for improvement across an AWS environment.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Account-level best-practice checks + operational recommendations = AWS Trusted Advisor"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Trusted Advisor service platform, including the control plane, check engine, console and supported APIs, and the underlying AWS infrastructure that hosts the service; AWS is responsible for patching and maintaining that platform and its physical infrastructure. AWS maintains and updates the built-in check logic and the console/UI used to view recommendations. AWS does not perform remediation of customer resources as part of Trusted Advisor.

**Customer responsibilities:** The customer configures IAM permissions to allow access to Trusted Advisor, reviews and validates the recommendations, and implements any remediation actions on their resources; the customer monitors Trusted Advisor outputs and integrates results into their operational workflows. The customer is responsible for any automation they create to remediate findings (for example using AWS Systems Manager, AWS Lambda, or other automation), for validating that changes meet business and compliance requirements, and for maintaining resource configurations and data.

**Patching responsibilities:** AWS patches the physical infrastructure and the Trusted Advisor managed service platform. Trusted Advisor does not patch guest operating systems, runtimes, customer application code, or libraries; the customer is responsible for patching guest OS, installed runtimes, packages, dependencies, and applications on their managed compute resources. Because Trusted Advisor is an assessment service, patching is not a native remediation action and must be performed by the customer or via customer-configured automation.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    OP["Operations team"]
    IAM["AWS Identity and Access Management"]
    RES["AWS resources"]
    TA["AWS Trusted Advisor"]
    ASUP["AWS Support"]
    OP --> IAM
    IAM --> TA
    RES --> TA
    TA --> OP
    TA --> ASUP
```

## 💡 Top 5 Features

- Provides predefined, account-level checks that surface best-practice recommendations across multiple categories such as cost, security, performance, and fault tolerance.
- Exposes check results through the AWS Management Console and programmatic APIs for integration into operational workflows.
- Shows resource-level details and recommended actions to help engineers identify where configuration or usage changes are needed.
- Supports refreshing checks so current resource metadata and usage are evaluated before review.
- Links recommendations to additional AWS resources or Support where applicable to assist with investigation and remediation planning.

## ✅ Top 5 Use Cases

- Periodic operational reviews to identify cost-optimization opportunities such as idle or underutilized resources and rightsizing candidates.
- Security hygiene checks to identify common misconfigurations (for example exposed access keys or overly permissive security groups) that require remediation.
- Service limit and quota awareness to detect approaching resource limits that could affect scale or availability.
- Fault-tolerance and resilience assessments to surface single points of failure and configuration changes that improve redundancy.
- Pre-deployment and post-deployment checks to validate that new environments follow internal best practices and account guardrails.

## 🏗 Architecture Placement

Trusted Advisor is an account-level advisory service accessed via the AWS Management Console or APIs; it inspects metadata and usage information from resources across supported regions and presents findings to users and automation systems. It typically receives no inbound network traffic from customer VPCs but reads configuration and usage data via AWS control plane APIs. Operations, security, and platform automation components retrieve results from Trusted Advisor for reporting, alerting, or to drive remediation workflows. Depending on the AWS Support plan and organizational setup, additional checks or consolidated views may be available.

## 🎯 Commonly Used With

```
- Amazon CloudWatch
- AWS Identity and Access Management
- AWS Config
- AWS Support
- AWS Organizations
```

## 🌍 5 Real-World Examples

- A retail operations team runs Trusted Advisor checks to identify underutilized compute instances and plan rightsizing during seasonal traffic changes to reduce unnecessary spending.
- A banking security team uses Trusted Advisor to surface security group rules and IAM misconfigurations that need manual remediation before a compliance audit.
- A healthcare platform uses Trusted Advisor to detect service limit approaches and proactively request quota increases to support a planned workload expansion.
- A gaming company uses Trusted Advisor to identify single points of failure and adjust architecture to improve fault tolerance before a major launch.
- A government IT team integrates Trusted Advisor outputs into operational runbooks to ensure deployed environments match internal best-practice baselines.

## 🎓 AWS Exam Clues

- Use Trusted Advisor when the question asks for account-level best-practice checks across cost, security, performance, or fault tolerance.
- Select Trusted Advisor for operational recommendations and service limit awareness rather than automated remediation.
- Look for wording about console or Support API access to Trusted Advisor results or linking recommendations to AWS Support cases.
- If the question references additional checks depending on support level or organization-wide views, consider Trusted Advisor as the assessment tool.
- Trusted Advisor is used for discovery and recommendations; actual fixes or patches are performed by the customer or automation they configure.

## 📝 Quick Revision

> AWS Trusted Advisor inspects your AWS account and provides best-practice recommendations across cost, security, performance, and fault tolerance. Use it for operational reviews, quota awareness, and guidance, noting that findings require customer validation and remediation and that additional checks may depend on the AWS Support plan.

## 🏷 Keywords

`best-practice checks` • `cost-optimization` • `security-checks` • `fault-tolerance` • `performance-recommendations` • `service-limits` • `resource-level findings` • `AWS Support API` • `account-level insights` • `console reporting` • `check refresh` • `recommendation actions`
