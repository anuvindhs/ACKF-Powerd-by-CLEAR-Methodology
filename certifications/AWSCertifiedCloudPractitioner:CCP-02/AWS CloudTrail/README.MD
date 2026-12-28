# AWS CloudTrail

`AWS CloudTrail is a managed auditing and governance service that records activity in your AWS accounts. It captures management and data events made through the console, SDKs, CLI, and some AWS services, then delivers logs to storage such as Amazon S3. It is commonly used to investigate changes, support compliance, and feed security and operations monitoring tools.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Who did what, when, and from where in AWS = AWS CloudTrail"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the CloudTrail control plane, including the APIs, consoles, and backend systems that record and process trail events. AWS manages the highly available infrastructure that collects, encrypts (when configured), and delivers CloudTrail event logs to configured destinations such as Amazon S3 and CloudWatch Logs. AWS patches and maintains the underlying servers, storage, and service runtime that enable event capture and delivery for CloudTrail.

**Customer responsibilities:** The customer configures which trails exist, which accounts and regions they cover, what event types are captured, and where logs are delivered. The customer is responsible for securing access to the CloudTrail service configuration, S3 buckets, CloudWatch Logs groups, and any other destinations using IAM policies, bucket policies, and encryption keys. The customer must review, analyze, and act on CloudTrail data for security, compliance, and operational purposes, and integrate the logs with monitoring or incident response workflows as needed.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and the managed CloudTrail service software that captures and routes events. There is no customer-managed operating system or runtime inside CloudTrail itself to patch. The customer is responsible for patching any systems that consume CloudTrail logs, such as EC2 instances, log processing applications, or SIEM tools, as well as maintaining security configurations on destinations like Amazon S3 and CloudWatch Logs.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- Amazon S3
- Amazon CloudWatch
- AWS CloudFormation
- AWS Security Hub

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Admin or Application"]
    C["AWS APIs (Console/CLI/SDK)"]
    CT["AWS CloudTrail"]
    S3["Amazon S3 (log bucket)"]
    CWL["Amazon CloudWatch Logs (optional)"]
    SEC["Security analytics / monitoring tools"]

    U --> C
    C --> CT
    CT --> S3
    CT --> CWL
    S3 --> SEC
    CWL --> SEC
```

## 💡 Top 5 Features

- Records management events that track control plane operations such as creating, modifying, or deleting AWS resources.
- Can be configured to log data events for certain resources, such as object-level access in Amazon S3 or function invocations in AWS Lambda, providing deeper audit detail.
- Delivers logs to customer-owned destinations like Amazon S3 and optionally to Amazon CloudWatch Logs for retention, search, and alerting through other services.
- Supports organization trails that can be configured in the management account of an AWS Organizations setup to log activity across multiple member accounts.
- Provides an event history in the CloudTrail console that allows short-term lookup of recent API activity without needing to search raw log files.

## ✅ Top 5 Use Cases

- Auditing who made configuration changes to critical resources to support security investigations and change tracking.
- Supporting compliance programs that require detailed records of user and service activity within cloud environments.
- Feeding security monitoring tools with API activity to help detect potentially suspicious or unauthorized actions.
- Troubleshooting operational issues by reviewing the sequence of API calls that preceded an incident or unexpected behavior.
- Providing governance teams and auditors with a centralized record of activity across multiple accounts in an AWS Organizations environment.

## 🏗 Architecture Placement

AWS CloudTrail operates at the account and organization level as an activity logging layer around AWS APIs. It passively records actions taken through the console, CLI, SDKs, and certain service events, then delivers the log files to destinations such as Amazon S3 or CloudWatch Logs. Other tools, such as security analytics platforms or monitoring dashboards, typically read CloudTrail logs from these destinations rather than interacting directly with the service. It is regional in terms of event recording, but can be configured to log across multiple regions and accounts using trails and AWS Organizations integration.

## 🌍 5 Real-World Examples

- A financial services company uses AWS CloudTrail logs stored in Amazon S3 to reconstruct the sequence of administrative changes made before a production incident, helping determine root cause and accountability.
- A healthcare organization enables organization-wide CloudTrail trails to demonstrate detailed access and change records for regulated workloads during compliance audits.
- An online retailer streams CloudTrail logs to monitoring tools to highlight unusual sign-in patterns or high-risk API calls, supporting security operations.
- A telecommunications provider uses CloudTrail records to verify that infrastructure changes in production follow approved automation pipelines and not manual, unapproved actions.
- A government agency retains CloudTrail logs centrally in a secure S3 bucket to meet long-term record-keeping requirements for cloud activity.

## 🎓 AWS Exam Clues

- Requirement to know which IAM user or role made a change to an AWS resource at a specific time points to AWS CloudTrail.
- Scenario asking for an audit trail of console logins, API calls, or changes to infrastructure configuration suggests using AWS CloudTrail.
- Need to record and analyze account activity across multiple AWS accounts in an organization for compliance and governance is a clue for AWS CloudTrail with organization trails.
- If the question focuses on resource performance metrics or application logs rather than API and account activity, this is more aligned with Amazon CloudWatch instead of AWS CloudTrail.
- Mention of storing detailed API call history in Amazon S3 for later security analysis or forensic investigation typically indicates AWS CloudTrail.

## 📝 Quick Revision

> AWS CloudTrail is the primary service for recording API and account activity in AWS for auditing, security investigations, and governance. Use it when you need to know who did what, when, and from where in your AWS environment and to retain those records in destinations like Amazon S3. You manage which events are logged and where they are stored, while AWS manages the underlying logging infrastructure; charges are driven mainly by the volume and types of events recorded and any optional features used.

## 🏷 Keywords

`API activity logging` • `Management events` • `Data events` • `Trails` • `Organization trail` • `Event history` • `S3 log delivery` • `CloudWatch Logs integration` • `Governance` • `Audit trail` • `Security investigation` • `Compliance reporting`
