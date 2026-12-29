# AWS CloudTrail

`AWS CloudTrail is a managed service that records management and data events made against supported AWS services in your accounts. It captures API calls and related activity as logs and delivers them to destinations such as Amazon S3 and CloudWatch Logs. It is typically used as the audit and governance layer across accounts and Regions for security monitoring, compliance, and operational troubleshooting.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Who did what, when, and from where in AWS = AWS CloudTrail"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the CloudTrail control plane, including the ingestion, processing, and delivery pipeline for event logs across Regions and accounts. AWS maintains and patches the underlying physical infrastructure, network, storage, and managed service software that captures and routes CloudTrail events. AWS is responsible for availability of the CloudTrail service endpoints and integration logic with supported AWS services that emit events.

**Customer responsibilities:** The customer configures which trails to create, which event types and data sources to log, and which Regions and accounts are included. The customer chooses and secures log destinations such as Amazon S3 buckets and CloudWatch Logs log groups, including encryption, bucket policies, access control, and retention policies. The customer monitors CloudTrail usage, analyzes logs, builds alerts or automated responses using other services, and integrates CloudTrail data into security operations and compliance workflows.

**Patching responsibilities:** AWS patches the physical hosts, networking, storage, and the CloudTrail service software that ingests and delivers logs. There is no guest operating system for the customer to patch within the CloudTrail service itself. The customer is responsible for patching any systems that consume or process CloudTrail logs, such as EC2 instances, container workloads, SIEM platforms, or on-premises log analysis tools, as well as any custom code or applications built to react to CloudTrail events.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- Amazon CloudWatch
- Amazon S3
- AWS Config
- AWS Security Hub

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Engineer / Application"]
    CT["AWS CloudTrail"]
    S3["Amazon S3 (log bucket)"]
    CWL["Amazon CloudWatch Logs"]
    CWM["Amazon CloudWatch Metrics/Alarms"]
    EV["Amazon EventBridge (rules)"]
    LM["AWS Lambda (automation)"]
    SEC["AWS Security Hub"]

    U --> CT
    CT --> S3
    CT --> CWL
    CT --> EV
    CWL --> CWM
    EV --> LM
    LM --> SEC

    S3 --> SEC
```

## 💡 Top 5 Features

- Captures management events for supported AWS services, enabling detailed auditing of configuration changes and access attempts for security and compliance investigations.
- Can record data events for supported resources such as Amazon S3 objects or AWS Lambda functions to give fine-grained visibility into resource-level access when required.
- Supports organization trails that centralize logging across multiple AWS accounts, simplifying governance in multi-account environments.
- Delivers logs to Amazon S3 and optionally to CloudWatch Logs, enabling long-term retention, search, alerting, and integration with external analysis tools.
- Provides event history for recent management events directly in the AWS console and APIs, allowing quick lookup of who performed a specific action without searching raw logs.

## ✅ Top 5 Use Cases

- Centralizing API and console activity logs from multiple accounts into a single S3 bucket to support security operations and incident investigation.
- Meeting regulatory or internal audit requirements by maintaining a tamper-resistant record of configuration changes and access to sensitive AWS resources.
- Detecting suspicious activity, such as unusual IAM changes or access patterns, by feeding CloudTrail logs into CloudWatch Logs metric filters and alarms or other monitoring tools.
- Troubleshooting failed deployments or permission errors by reviewing recent CloudTrail events to see which API calls were denied or misconfigured.
- Feeding CloudTrail logs into a security analytics platform or SIEM to correlate AWS account activity with network, operating system, and application logs for end-to-end visibility.

## 🏗 Architecture Placement

AWS CloudTrail operates at the account and organization level, consuming API activity and supported data events from AWS service control planes and resources in each Region. It does not sit in the request path but instead observes actions after they occur and records them as log events. These events are typically delivered to Amazon S3 and optionally to CloudWatch Logs or EventBridge, where security tools, monitoring systems, or automation functions consume them. In multi-account architectures it is commonly configured as an organization trail that writes to a centralized logging account.

## 🌍 5 Real-World Examples

- A bank configures organization trails with centralized S3 buckets and encryption to provide a searchable audit trail for all production account changes during internal audits.
- A healthcare provider routes CloudTrail logs to CloudWatch Logs and sets metric filters to alert their security team when new IAM access keys are created outside change windows.
- A retail company integrates CloudTrail with a SIEM platform, using the logs to correlate user login activity and configuration changes with suspicious network traffic.
- A technology startup uses CloudTrail event history to quickly identify which deployment script modified a critical security group, reducing time to resolve an outage.
- A government agency stores CloudTrail logs in a dedicated logging account with strict access controls to separate operational access from audit access and reduce insider risk.

## 🎓 AWS Exam Clues

- Requirement to know which IAM principal performed a specific API call at a specific time on an AWS resource strongly points to AWS CloudTrail.
- Scenarios mentioning centralized, multi-account governance or organization-wide audit logging typically use an organization trail in AWS Organizations with AWS CloudTrail.
- If the question focuses on configuration state over time rather than API calls, this more often indicates AWS Config, while detailed API activity suggests AWS CloudTrail.
- When the requirement is to alert in near real time on specific API actions, such as changes to IAM policies, think of CloudTrail logs combined with CloudWatch Logs or EventBridge.
- If the scenario talks about proving compliance or reconstructing an incident from historical AWS activity logs stored in S3, AWS CloudTrail is usually a key component.

## 📝 Quick Revision

> AWS CloudTrail records API and related activity across your AWS accounts, delivering logs for security, compliance, and operational analysis. Use it whenever you must answer who did what, when, and from where in AWS, and when you need centralized, long-term audit logs. Consider multi-account organization trails, S3 bucket security, log retention, and integration with CloudWatch or external tools for monitoring and cost control as the environment grows.

## 🏷 Keywords

`audit logging` • `API activity` • `management events` • `data events` • `event history` • `organization trail` • `multi-account logging` • `S3 log delivery` • `CloudWatch Logs integration` • `governance` • `security monitoring` • `compliance`
