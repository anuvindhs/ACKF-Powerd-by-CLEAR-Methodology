# AWS Compute Optimizer

`AWS Compute Optimizer is a managed AWS service that analyzes historical utilization and configuration data to generate resource configuration recommendations. It operates by ingesting telemetry and resource metadata from supported services and producing sizing options and configuration suggestions. It typically fits into an operations or governance layer used to inform rightsizing and resource-optimization decisions.`

## 🗂 Resource Category

Management and Governance • Analytics

## 🧠 Exam Memory Hook

> **Think: "Utilization telemetry + rightsizing recommendations + account-level analysis = AWS Compute Optimizer"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, hosts, and patches the Compute Optimizer control plane and service platform, processes ingested telemetry, stores recommendation data, and provides the console and APIs. AWS is responsible for the availability and security of the managed service infrastructure and the Compute Optimizer service components. AWS does not modify customer resources as part of recommendations.

**Customer responsibilities:** The customer configures IAM permissions, enables and configures the data sources Compute Optimizer requires (for example Amazon CloudWatch and AWS Config where applicable), reviews and validates recommendations, and implements or automates any changes to resources. The customer is responsible for testing, change management, and any remediation or automation invoked based on recommendations.

**Patching responsibilities:** AWS patches and maintains the underlying physical infrastructure and the Compute Optimizer service platform and runtime. The customer patches and maintains guest operating systems, installed runtimes, application libraries, and applications on managed compute resources such as EC2 instances; Compute Optimizer does not patch customer resources.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    EC2["Amazon EC2"]
    EBS["Amazon EBS"]
    LAMBDA["AWS Lambda"]
    CW["Amazon CloudWatch"]
    CONF["AWS Config"]
    CO["AWS Compute Optimizer"]
    EB["Amazon EventBridge"]
    EC2 --> CW
    EBS --> CW
    LAMBDA --> CW
    CW --> CO
    CONF --> CO
    CO --> EB
```

## 💡 Top 5 Features

- Produces configuration and instance-type recommendations for Amazon EC2 instances, Auto Scaling groups, Amazon EBS volumes, and AWS Lambda functions.
- Analyzes historical utilization and resource configuration data (for example CloudWatch metrics and AWS Config data) to inform recommendations.
- Provides recommendation details that include sizing options and trade-off information to support operational decision making.
- Offers programmatic access to recommendations through APIs and integrates with the AWS Management Console for inspection.
- Integrates with Amazon EventBridge to export events and support downstream automation or alerting workflows.

## ✅ Top 5 Use Cases

- Rightsize underutilized or overprovisioned Amazon EC2 instances to inform instance family and size changes during cost-governance reviews.
- Optimize Amazon EBS volume configurations and identify volumes that may be oversized given observed I/O and throughput patterns.
- Tune AWS Lambda function memory and configuration based on historical invocation metrics to align cost and performance.
- Evaluate Auto Scaling group instance types and configuration choices to reduce mismatch between workload demand and provisioned capacity.
- Provide organization-level visibility into resource efficiency when aggregated across AWS accounts (when integrated with AWS Organizations).

## 🏗 Architecture Placement

AWS Compute Optimizer sits in the management and governance layer and consumes telemetry and resource metadata from services such as Amazon CloudWatch and AWS Config. It receives metrics and configuration data, stores and analyzes that data within the managed service, and exposes recommendations via the Console, API, and EventBridge. Depending on configuration it can operate at an account-level or an organization-level view when integrated with AWS Organizations.

## 🎯 Commonly Used With

```
- Amazon EC2
- AWS Lambda
- Amazon EBS
- Amazon EC2 Auto Scaling
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A financial services team uses Compute Optimizer recommendations to identify EC2 instances with low CPU and memory utilization before a planned rightsizing maintenance window to reduce cost risk.
- An e-commerce platform evaluates EBS volume recommendations to find volumes with provisioned IOPS or throughput that do not match observed usage and plans resizing during off-peak maintenance.
- A SaaS provider analyzes Lambda function recommendations to adjust memory allocation for serverless endpoints and validate performance after changes in load patterns.
- A media processing workload uses recommendations for Auto Scaling groups to choose instance types better aligned with the CPU and network profile of transcoding jobs.
- A government cloud operations team aggregates recommendations across accounts to prioritise manual remediation tasks and record evidence for governance processes.

## 🎓 AWS Exam Clues

- Requires CloudWatch metrics and supported configuration data to generate accurate recommendations, so enable data sources before expecting full results.
- Produces assessment and recommendation output only; it does not automatically apply changes to customer resources.
- Useful when the question focuses on rightsizing compute or storage resources rather than on automatic remediation or scaling enforcement.
- Can operate at organization-level view when integrated with AWS Organizations, which changes scope from single-account to multi-account analysis.
- Recommendations are accessible via API/CLI and can be integrated with EventBridge for automation, so look for answers involving programmatic workflows.

## 📝 Quick Revision

> AWS Compute Optimizer analyzes historical telemetry and configuration to produce sizing and configuration recommendations for EC2, EBS, Auto Scaling groups, and Lambda. Use it when you need evidence-based rightsizing guidance; ensure CloudWatch/AWS Config data and IAM permissions are configured and remember it only suggests changes — customers must validate and implement them.

## 🏷 Keywords

`rightsizing` • `recommendations` • `EC2 instance sizing` • `Auto Scaling groups` • `EBS optimization` • `Lambda memory tuning` • `CloudWatch metrics` • `AWS Config` • `EventBridge integration` • `GetRecommendations` • `organization-level view` • `utilization analysis`
