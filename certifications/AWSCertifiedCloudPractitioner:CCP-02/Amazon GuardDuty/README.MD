# Amazon GuardDuty

`Amazon GuardDuty is a managed threat detection service that continuously analyzes AWS account activity and network telemetry for suspicious or malicious behavior. It uses threat intelligence and machine learning to identify potential security issues such as compromised resources or unusual API usage. It typically sits at the AWS account and organization level, monitoring data sources like AWS CloudTrail, VPC flow logs, and DNS logs without requiring agents on resources.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Continuous AWS threat detection from logs and events = Amazon GuardDuty"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the GuardDuty service infrastructure, including the underlying hardware, networking, storage, and managed service platform that performs detection analytics. AWS manages and updates the GuardDuty detection engine, machine learning models, built‑in threat intelligence integrations, and service-side security controls for the GuardDuty environment. AWS maintains the GuardDuty consoles, APIs, and regional service endpoints, and patches all underlying systems that run the GuardDuty analytics and control plane.

**Customer responsibilities:** The customer decides which AWS accounts and Regions to enable in GuardDuty, configures organization-level integration if using AWS Organizations, and manages GuardDuty administrator/member relationships. The customer tunes the service by managing findings suppression rules, setting appropriate configurations, and integrating findings with other services such as AWS Security Hub, Amazon EventBridge, or ticketing systems. The customer is responsible for responding to findings, performing investigations, implementing remediation through other tools, and managing IAM policies and access control for who can view and modify GuardDuty settings and data.

**Patching responsibilities:** AWS is responsible for patching the physical infrastructure, networking, storage, and the GuardDuty service platform, including its analytics engines and any managed runtimes it uses internally. There is no guest operating system for the customer to manage within GuardDuty, so customers do not patch the GuardDuty service components themselves. Customers remain responsible for patching their own workloads that GuardDuty monitors, such as Amazon EC2 instances, containers, serverless functions, and other applications, when those workloads are identified as potentially compromised by GuardDuty findings.

## 🎯 Commonly Used With

- AWS CloudTrail
- Amazon VPC
- AWS Security Hub
- Amazon EventBridge
- AWS Lambda

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS Accounts (workloads)"]
    CT["AWS CloudTrail (API logs)"]
    VPC["Amazon VPC (VPC flow logs)"]
    DNS["Amazon Route 53 Resolver DNS query logs"]
    GD["Amazon GuardDuty"]
    SH["AWS Security Hub (optional)"]
    EB["Amazon EventBridge (events)"]
    FN["AWS Lambda (automation)"]
    SEC["Security team / SIEM"]

    A --> CT
    A --> VPC
    A --> DNS
    CT --> GD
    VPC --> GD
    DNS --> GD
    GD --> SH
    GD --> EB
    EB --> FN
    GD --> SEC
    FN --> SEC
```

## 💡 Top 5 Features

- Continuously analyzes data sources such as AWS CloudTrail logs, VPC flow logs, and DNS logs to detect suspicious or anomalous activity in AWS accounts and workloads.
- Uses built-in threat intelligence and machine learning to identify known malicious IPs, domains, and behavior patterns that may indicate compromised resources or unauthorized access.
- Generates standardized security findings with severity levels and detailed context, making it easier for security teams to investigate potential threats.
- Supports multi-account management by allowing configuration of a central GuardDuty administrator account to manage and view findings across multiple member accounts.
- Integrates with services such as AWS Security Hub and Amazon EventBridge so that findings can be aggregated, alerted on, and used to trigger automated response workflows in other tools.

## ✅ Top 5 Use Cases

- Monitoring AWS accounts and workloads for signs of compromised credentials, such as unusual API calls from unfamiliar locations or services.
- Detecting potentially compromised compute resources by flagging suspicious network traffic patterns or connections to known malicious IP addresses observed in VPC flow logs.
- Identifying risky DNS activity, such as queries to domains associated with malware or data exfiltration, based on DNS log analysis.
- Providing a central, managed threat detection capability for organizations with many AWS accounts by aggregating findings into a single administrator account.
- Feeding security findings into a centralized security operations process, where events can be triaged and, when integrated with automation, remediated using other AWS services or external tools.

## 🏗 Architecture Placement

Amazon GuardDuty operates at the AWS account and organization level, ingesting telemetry such as CloudTrail logs, VPC flow logs, and DNS logs rather than sitting inside a VPC data path. It is typically configured from a designated administrator account that receives findings from member accounts across multiple Regions, depending on the organization’s setup. GuardDuty then forwards findings to tools like AWS Security Hub, Amazon EventBridge, or external SIEM systems, where security teams review and respond. It does not block traffic or directly modify resources; those actions are implemented through separate services or manual processes based on its findings.

## 🌍 5 Real-World Examples

- A financial services organization uses Amazon GuardDuty to continuously monitor API activity across production and non-production accounts, helping the security team quickly spot unusual access patterns that may indicate compromised credentials.
- A healthcare provider analyzes GuardDuty findings related to VPC flow logs to identify instances that are unexpectedly communicating with external IP addresses associated with known threats, prompting investigation and containment.
- A retail business centralizes GuardDuty across dozens of AWS accounts using an administrator account, giving its security operations team a single view of high-severity findings for all environments.
- A telecommunications company integrates GuardDuty with Amazon EventBridge and AWS Lambda to automatically tag and isolate suspicious EC2 instances after specific types of findings are generated, subject to its security policies.
- An education institution forwards GuardDuty findings into a security information and event management system so analysts can correlate AWS threats with on-premises security data and respond consistently.

## 🎓 AWS Exam Clues

- Scenario mentions continuous threat detection using AWS CloudTrail, VPC flow logs, and DNS logs without installing agents on instances or applications.
- Question refers to identifying suspicious or malicious behavior in AWS accounts, such as unusual API calls or connections to known malicious IPs, rather than blocking traffic directly.
- Requirement is to use an AWS managed service that generates security findings and integrates with AWS Security Hub or EventBridge for further processing or automation.
- Use case involves a central security team monitoring many AWS accounts from one place, with findings aggregated to a single administrator account.
- Question contrasts a service that detects threats (Amazon GuardDuty) with services that enforce network rules or web protections, such as security groups, network ACLs, or AWS WAF.

## 📝 Quick Revision

> Amazon GuardDuty is a managed threat detection service that analyzes AWS logs and telemetry to identify suspicious or potentially malicious activity in your environment. Use it when you need continuous monitoring of account and network behavior without building your own detection platform. For exams, remember that IAM controls access to GuardDuty, charges are driven by the volume of analyzed telemetry sources, and GuardDuty produces findings but does not remediate issues by itself.

## 🏷 Keywords

`Threat detection` • `Security findings` • `CloudTrail analysis` • `VPC flow logs` • `DNS logs` • `Malicious IP detection` • `Machine learning anomalies` • `Security Hub integration` • `EventBridge integration` • `Multi-account administrator` • `Continuous monitoring` • `Account-level security`
