# AWS Security Hub

`AWS Security Hub centralizes, normalizes, and aggregates security findings from supported AWS services and integrated third-party products, and presents them as standardized findings and insights. It continuously evaluates accounts against enabled security standards and best-practice controls and stores results as findings. It fits into AWS architectures as a centralized security posture and alerting layer that receives findings, provides prioritized views, and integrates with automation and ticketing workflows.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Aggregate security findings + multi-account visibility + compliance checks = AWS Security Hub"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, maintains, and patches the Security Hub control plane, API endpoints, service platform, and underlying infrastructure, and is responsible for the availability and security of the managed service components. AWS implements the managed runtime, data stores used by the service, and the service-side API behavior. AWS does not operate or patch customer-owned resources that send findings (for example EC2 instances, on-premises servers, or customer Lambda functions).

**Customer responsibilities:** The customer configures which accounts and products send findings, enables standards and controls, configures cross-account aggregation and IAM permissions, creates custom insights and filters, and builds or configures automation and remediation playbooks. The customer is responsible for securing the AWS accounts and resources that produce findings, reviewing and triaging findings, maintaining any remediation code or automation (for example Lambda functions or Systems Manager documents), and monitoring Security Hub dashboards and alerts.

**Patching responsibilities:** AWS patches the underlying physical infrastructure, hypervisor, managed service platform, and any managed runtimes that Security Hub uses. Guest operating system patching is not applicable to the managed Security Hub control plane. The customer patches guest operating systems, installed runtimes, libraries, dependencies, and applications for any resources that generate findings or run remediation (for example EC2 instances or customer-hosted agents), and patches their own automation code and Lambda functions.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    ORG["AWS Organizations"]
    ACC["Member account"]
    CT["AWS CloudTrail"]
    GD["Amazon GuardDuty"]
    INSP["Amazon Inspector"]
    SH["AWS Security Hub"]
    LAMB["AWS Lambda (automation)"]
    ORG --> SH
    ACC --> CT
    ACC --> GD
    ACC --> INSP
    CT --> SH
    GD --> SH
    INSP --> SH
    SH --> LAMB
```

## 💡 Top 5 Features

- Aggregates and normalizes security findings from supported AWS services and integrated third-party products into a unified findings format.
- Continuously evaluates accounts against enabled security standards and best-practice controls and records control results as findings.
- Provides cross-account aggregation and a centralized security posture view when integrated with AWS Organizations.
- Offers custom insights and filtering to help prioritize, group, and investigate relevant findings.
- Supports integration with automation and orchestration workflows through actions and event forwarding to other services.

## ✅ Top 5 Use Cases

- Centralizing security findings from detectors and scanners so SOC teams have a single place to triage and prioritize issues.
- Running continuous compliance posture checks across accounts to identify control failures and produce audit evidence as findings.
- Providing a cross-account view of security posture for multi-account AWS Organizations deployments to support centralized monitoring.
- Triggering automated remediation or ticketing workflows by forwarding findings to EventBridge and invoking Lambda or Systems Manager.
- Grouping and filtering findings into custom insights to reduce alert fatigue and route high-priority issues to incident response teams.

## 🏗 Architecture Placement

AWS Security Hub is a regional, account-level managed service that can aggregate findings across accounts when integrated with AWS Organizations; it normally receives findings from AWS detection services and third-party products and can forward findings or events to automation and ticketing systems. It sits in the security operations layer of an AWS architecture, fed by services such as GuardDuty, Inspector, CloudTrail, and by integrated partner products. Depending on configuration it connects to EventBridge, Lambda, SIEMs, or data lakes for further processing or remediation.

## 🎯 Commonly Used With

```
- Amazon GuardDuty
- Amazon Inspector
- AWS Config
- AWS CloudTrail
- AWS Lambda
```

## 🌍 5 Real-World Examples

- A banking SOC aggregates GuardDuty and Inspector findings into Security Hub to provide a consolidated view for compliance and incident triage.
- A healthcare provider enables Security Hub standards checks to continuously evaluate accounts against security baselines and surface control failures for remediation.
- A retail company uses Security Hub to collect findings from multiple accounts and trigger Lambda-based playbooks that isolate compromised compute resources.
- A telecommunications operator aggregates security findings from regional accounts into a central Security Hub account to simplify reporting and operational oversight.
- A government IT team uses Security Hub findings to feed a ticketing system and produce auditable evidence of security control evaluations.

## 🎓 AWS Exam Clues

- Choose Security Hub when you need a centralized, normalized repository of security findings across AWS services and partner products.
- Use Security Hub for continuous compliance checks when built-in standards or custom controls must be evaluated and reported as findings.
- Integrate Security Hub with AWS Organizations when multi-account aggregation and centralized visibility are required.
- Security Hub does not remediate resources by itself; remediation requires configured automation such as EventBridge rules and Lambda or Systems Manager.
- Security Hub normalizes and aggregates findings but relies on source services like GuardDuty and Inspector for detection and assessment.

## 📝 Quick Revision

> AWS Security Hub centralizes and normalizes security findings and runs enabled standards checks to produce prioritized findings and insights. Use it to consolidate multi-account security posture and feed automation, and remember you must configure integrations, IAM permissions, and remediation workflows.

## 🏷 Keywords

`findings aggregation` • `normalized findings` • `standards and controls` • `cross-account aggregation` • `custom insights` • `Security Hub master account` • `product integrations` • `EventBridge forwarding` • `custom actions` • `automation playbooks` • `continuous posture checks` • `findings export`
