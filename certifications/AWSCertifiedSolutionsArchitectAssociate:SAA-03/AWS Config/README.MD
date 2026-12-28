# AWS Config

`AWS Config is a regional configuration recording and evaluation service for AWS resources. It continuously records supported resource configurations and evaluates them against rules you define. It is commonly used to track configuration history, detect drift, and support compliance and governance in AWS environments.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Record and evaluate AWS resource configurations over time = AWS Config"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the AWS Config service infrastructure, including the control plane, storage mechanisms used by the service, and managed integration points with other AWS services. AWS maintains and patches the underlying physical infrastructure, networking, and service software that records configuration items and runs rule evaluations. AWS is responsible for the durability and availability targets of the AWS Config service itself and for enforcing service-side access controls according to configured IAM policies.

**Customer responsibilities:** The customer decides which resources and resource types to record, configures configuration recorders and delivery channels, and defines AWS Config rules or conformance packs. The customer manages IAM roles and policies that allow AWS Config to access resource metadata and deliver configuration snapshots and compliance results to destinations such as Amazon S3 or Amazon SNS. The customer interprets compliance results, designs remediation workflows, and maintains any custom rules written as AWS Lambda functions, including their security, testing, and lifecycle management.

**Patching responsibilities:** AWS patches the physical hosts, networking, storage, and the AWS Config managed service software that ingests configuration changes, stores configuration history, and evaluates managed rules. The customer patches any guest operating systems, runtimes, and applications on resources being monitored, such as Amazon EC2 instances or containers, because AWS Config only records configuration state and does not alter or patch resources. For custom rules implemented using AWS Lambda, AWS maintains the Lambda service platform and managed runtimes, while the customer is responsible for updating their function code and any bundled libraries when security or logic changes are required.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Lambda
- Amazon S3
- Amazon SNS

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["Administrator / Security Engineer"]
    C["AWS Config (configuration recorder)"]
    R["AWS Config Rules / Conformance Packs"]
    L["AWS Lambda (custom rule / remediation)"]
    S3["Amazon S3 (Config history and snapshots)"]
    SNS["Amazon SNS (notifications)"]
    CW["Amazon CloudWatch (metrics and alarms)"]
    RES["AWS Resources (EC2, IAM, VPC, RDS, etc.)"]

    A --> C
    C --> RES
    RES --> C
    C --> S3
    C --> R
    R --> L
    R --> SNS
    L --> RES
    C --> CW
    SNS --> A
```

## 💡 Top 5 Features

- Continuously records configuration changes for supported AWS resources, enabling point-in-time configuration visibility and change tracking for governance and troubleshooting.
- Stores configuration history and can deliver configuration snapshots to Amazon S3, supporting audit and forensic analysis requirements.
- Evaluates resources against managed and custom rules, allowing policy-based compliance checks for security, tagging, and configuration standards.
- Supports organization-level aggregation and multi-account, multi-region views, helping central teams monitor configuration compliance across many accounts when configured.
- Integrates with remediation via services such as AWS Lambda and Systems Manager Automation, so detected non-compliance can trigger automated corrective actions when designed.

## ✅ Top 5 Use Cases

- Enforcing mandatory tagging standards across accounts, where AWS Config rules detect untagged or incorrectly tagged resources for cost allocation and governance.
- Monitoring security-sensitive configurations, such as open security groups or public S3 buckets, so security teams can detect and remediate risky changes.
- Maintaining compliance with internal or regulatory baselines by evaluating resource configurations against conformance packs that represent desired policies.
- Supporting change management and incident investigation by reviewing the configuration history of a resource at the time an operational issue occurred.
- Building centralized governance for a multi-account environment by aggregating AWS Config data into an administrator account for organization-wide compliance reporting.

## 🏗 Architecture Placement

AWS Config operates at the account and region level, recording supported resource configurations within that scope and optionally aggregating to a central account. It observes API-level configuration changes on resources such as EC2, VPC, IAM, and RDS rather than handling application traffic. It typically sends configuration history to Amazon S3 and compliance notifications to Amazon SNS, and can invoke AWS Lambda for custom rules or remediation actions. It interacts with, but does not replace, security services, monitoring tools, or resource control planes.

## 🌍 5 Real-World Examples

- A financial services organization uses AWS Config rules to ensure all databases have encryption at rest enabled, reducing the risk of non-compliant data stores.
- A healthcare provider tracks configuration history for security groups and network ACLs through AWS Config to support periodic security audits and investigations.
- A retail company enforces mandatory cost center tags on EC2 instances using AWS Config rules, improving chargeback accuracy and visibility of cloud spend.
- A telecommunications provider aggregates AWS Config data from multiple accounts into a central governance account to monitor global configuration compliance.
- A government agency uses conformance packs with AWS Config to align AWS accounts with prescribed security baselines and quickly identify deviations.

## 🎓 AWS Exam Clues

- Requirement to record and query historical configurations of AWS resources over time often points to AWS Config rather than CloudTrail, which focuses on API calls.
- Scenario mentions evaluating resources continuously against compliance rules or conformance packs for security or tagging, which strongly suggests AWS Config.
- Need for centralized, multi-account compliance visibility across an organization with configuration-based checks aligns with AWS Config aggregators.
- Requirement to trigger automated remediation when a resource drifts from a desired configuration often uses AWS Config integrated with AWS Lambda or Systems Manager.
- If the scenario asks about detecting non-compliant resource settings rather than blocking requests, AWS Config is more appropriate than a real-time traffic control service.

## 📝 Quick Revision

> AWS Config records configuration changes for supported AWS resources and evaluates them against rules to detect drift and non-compliance. Use it when you need configuration history, compliance checks, and governance across accounts and regions. Consider the cost of recording many resource types and evaluations, and design how compliance findings and remediation actions integrate with services like S3, SNS, and Lambda.

## 🏷 Keywords

`configuration recorder` • `configuration item` • `configuration history` • `configuration snapshot` • `Config rule` • `managed rule` • `custom rule` • `conformance pack` • `aggregator` • `compliance status` • `resource inventory` • `drift detection`
