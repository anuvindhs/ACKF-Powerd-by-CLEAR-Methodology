# AWS Config

`AWS Config is a configuration recording and assessment service that tracks resource configurations and changes in your AWS account. It continuously records supported resource configurations and stores them as configuration items over time. It is typically used to evaluate compliance against rules, support audits, and understand how and when resources changed in an AWS environment.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Track resource configurations over time and check compliance = AWS Config"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying infrastructure, storage, and control plane that powers AWS Config, including the service APIs, configuration recorder, and rule evaluation engine. AWS secures and maintains the physical hardware, network, and hypervisors, and manages the durability and availability of the service’s internal systems. AWS also manages the integration points for natively supported resource types so that configuration data can be recorded and delivered to the configured delivery targets.

**Customer responsibilities:** The customer enables AWS Config in each desired Region, selects which supported resources to record, and configures delivery of configuration data to services such as Amazon S3 and Amazon SNS. The customer defines and maintains AWS Config rules, conformance packs, remediation configuration, and any custom rules using AWS Lambda where required. The customer is responsible for IAM access control, encryption settings, data retention in linked services, monitoring rule evaluation results, and taking or automating remediation actions based on non‑compliant findings.

**Patching responsibilities:** AWS patches the physical servers, networking, storage systems, and the managed AWS Config service components that collect, store, and evaluate configuration data. There is no customer‑managed operating system within AWS Config, but when customers use AWS Lambda functions for custom Config rules or remediation, they are responsible for the code, libraries, and any application‑level patching inside those functions or associated runtimes and images. Customers also patch and maintain any external systems or tools that consume Config data, such as analytics platforms or ticketing systems, as well as the operating systems and applications on the resources being evaluated by Config.

## 🎯 Commonly Used With

- AWS CloudTrail
- Amazon S3
- Amazon SNS
- AWS Lambda
- AWS Security Hub

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Admin or Auditor"]
    C["AWS Management Console / CLI"]
    CFG["AWS Config"]
    R1["AWS Config Rules"]
    LMB["AWS Lambda (custom rules/remediation)"]
    S3["Amazon S3 (configuration history)"]
    SNS["Amazon SNS (notifications)"]
    CT["AWS CloudTrail (API activity)"]
    SEC["AWS Security Hub (aggregated findings)"]
    RES["AWS Resources (EC2, S3, IAM, etc.)"]

    U --> C
    C --> CFG
    CFG --> RES
    RES --> CFG
    CFG --> R1
    R1 --> LMB
    CFG --> S3
    CFG --> SNS
    CFG --> SEC
    CT --> CFG
```

## 💡 Top 5 Features

- Continuously records configuration details and selected changes for many supported AWS resource types at the account and Region level.
- Provides AWS Config rules that automatically evaluate resource configurations against desired settings and compliance policies.
- Stores detailed configuration history and supports point‑in‑time snapshots to help reconstruct past states for audit and troubleshooting.
- Generates configuration timelines for individual resources so teams can see when and how a resource was modified.
- Integrates with services such as Amazon SNS, AWS Lambda, and AWS Security Hub so that non‑compliant findings can trigger notifications or automated remediation workflows.

## ✅ Top 5 Use Cases

- Demonstrating compliance with internal or external policies by continuously checking that resources match required configurations.
- Investigating operational or security incidents by reviewing how a specific resource’s configuration changed over time.
- Preventing configuration drift from approved baselines by flagging or remediating non‑compliant resource settings.
- Supporting change management processes by providing an independent record of configuration changes alongside CloudTrail API events.
- Centralizing visibility of configuration compliance across multiple accounts and Regions when integrated with security and governance tooling.

## 🏗 Architecture Placement

AWS Config operates at the account and Region level as a monitoring and assessment layer that observes supported AWS resources and records their configuration details. It does not sit in the request path for applications; instead, it listens to configuration changes and periodically records resource states. Configuration data is typically delivered to Amazon S3 and notifications to Amazon SNS, while rules and conformance packs evaluate resources and may trigger AWS Lambda functions for remediation. Other governance and security services can consume Config findings to present a consolidated compliance view across the environment.

## 🌍 5 Real-World Examples

- A financial services organisation uses AWS Config rules to ensure that all S3 buckets with customer data have encryption and public access blocking enabled, improving regulatory compliance oversight.
- A healthcare provider reviews AWS Config configuration history when investigating why a security group was opened to the internet, helping them quickly identify when the rule changed.
- A retail company uses AWS Config conformance packs to apply a consistent baseline of security and tagging controls across multiple accounts in an organisation.
- A telecommunications provider integrates AWS Config with AWS Security Hub so non‑compliant security group and IAM policy configurations appear in a central security dashboard.
- A government agency uses AWS Config snapshots and timelines to support regular audits, showing auditors how cloud configurations matched required standards on specific dates.

## 🎓 AWS Exam Clues

- Requirement to track how AWS resource configurations change over time and view configuration history for audit or troubleshooting purposes.
- Scenario asks for continuous evaluation of resource settings against security or compliance policies using predefined or custom rules.
- Need to answer questions such as "What did this resource look like last week?" or "When was this setting changed?" in an AWS account.
- Mention of configuration compliance, conformance packs, and integration with services like AWS Security Hub for governance reporting.
- Requirement to trigger automated remediation or notifications when a resource becomes non‑compliant with a defined configuration baseline.

## 📝 Quick Revision

> AWS Config records and evaluates the configuration of supported AWS resources over time to help with compliance, governance, and troubleshooting. Use it when you need configuration history, rule‑based compliance checks, or integration of configuration findings into governance workflows. Costs are mainly influenced by the number of recorded configuration items and the number of active rule evaluations, so scoping and rule design are important.

## 🏷 Keywords

`configuration recorder` • `configuration history` • `configuration items` • `resource timeline` • `Config rules` • `custom rules` • `conformance packs` • `compliance evaluation` • `non‑compliant resources` • `remediation actions` • `S3 delivery channel` • `account and Region scope`
