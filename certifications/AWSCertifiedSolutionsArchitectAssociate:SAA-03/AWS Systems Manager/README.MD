# AWS Systems Manager

`AWS Systems Manager is a management service that helps you view, control, and automate operations across AWS resources and some on-premises servers. It provides a central interface for tasks such as inventory, run commands, patching, and configuration. It typically sits above compute services like Amazon EC2, AWS Fargate, and on-premises instances using the SSM Agent.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Fleet-wide operations, automation, and patching across servers = AWS Systems Manager"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the AWS Systems Manager control plane, APIs, service endpoints, and backend systems that coordinate documents, automation, and parameter storage. AWS maintains and patches the underlying infrastructure hosting Systems Manager, including the platform that stores documents, maintenance windows, and operational data. AWS provides, distributes, and updates the SSM Agent software packages for supported platforms through standard repositories and installers.

**Customer responsibilities:** The customer configures which resources are managed by Systems Manager, including IAM roles, instance profiles, tags, and SSM Agent installation and activation where needed. The customer defines and reviews documents, commands, Automation runbooks, State Manager associations, and patch baselines to ensure they match security and operational requirements. The customer secures and monitors access to Systems Manager using IAM, controls what automation can do on instances, and reviews logs and outputs for compliance and troubleshooting.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and service platform that run AWS Systems Manager and hosts features like Parameter Store and Automation coordination. The customer is responsible for ensuring the SSM Agent is installed and updated on their EC2 instances, on-premises servers, and edge devices where applicable, and for configuring how and when instances are patched using Patch Manager. For managed instances such as EC2, the customer remains responsible for guest operating system updates, application runtimes, and application libraries; Systems Manager can orchestrate these patches but does not assume responsibility for validating their impact on workloads.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Config
- AWS Lambda

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Operator or CI/CD tool"]
    SSMM["AWS Systems Manager"]
    EC2A["Amazon EC2 (app servers)"]
    EC2B["Amazon EC2 (bastion-free admin)"]
    ONPREM["On-premises servers"]
    IAM["AWS IAM roles & policies"]
    CW["Amazon CloudWatch (logs/metrics)"]
    LAMBDA["AWS Lambda (automation steps)"]

    U --> SSMM
    SSMM --> EC2A
    SSMM --> EC2B
    SSMM --> ONPREM
    SSMM --> LAMBDA
    SSMM --> CW
    SSMM --> IAM

    EC2A --> CW
    EC2B --> CW
    ONPREM --> CW
```

## 💡 Top 5 Features

- Run Command lets you remotely execute commands on a fleet of managed instances without opening inbound SSH or RDP, improving security for administration at scale.
- Session Manager provides browser-based or CLI interactive shells to instances over the Systems Manager data channel, eliminating the need for bastion hosts and inbound ports.
- Patch Manager automates operating system and some application patching based on patch baselines and maintenance windows to reduce manual effort and standardise compliance.
- Parameter Store securely stores configuration values and secrets, allowing applications and scripts to retrieve parameters centrally with IAM-controlled access.
- Automation and State Manager apply desired-state configuration and multi-step runbooks across resources, enabling repeatable operations such as provisioning, remediation, and configuration drift correction.

## ✅ Top 5 Use Cases

- Centralised patching of hundreds of EC2 instances using Patch Manager and maintenance windows to meet compliance requirements without manual server-by-server updates.
- Replacing SSH and RDP bastion hosts with Session Manager to satisfy a requirement for no inbound management ports from the internet while still allowing admin access.
- Storing environment configuration and non-rotated secrets in Parameter Store so that multiple microservices can read consistent settings without hardcoding values.
- Running standard operating procedures, such as instance diagnostics or application restarts, via Automation runbooks when on-call staff need predictable and auditable remediation steps.
- Managing hybrid environments where on-premises servers register as managed instances, so operations teams can run the same commands and patching workflows across both data center and AWS resources.

## 🏗 Architecture Placement

AWS Systems Manager operates at the account and Region level as a management layer above compute resources such as Amazon EC2 instances, edge devices, and on-premises servers. Operators, CI/CD pipelines, and other AWS services call Systems Manager APIs, which then coordinate actions on managed instances using the SSM Agent. It integrates with IAM for access control, CloudWatch for logging and metrics, and services like AWS Lambda for extended automation steps. It does not sit in the request path for application traffic but instead runs control and maintenance operations in the background.

## 🌍 5 Real-World Examples

- A financial services team uses Patch Manager and maintenance windows to apply critical operating system updates to EC2 trading platforms during approved outage windows, reducing manual coordination.
- A healthcare provider eliminates SSH keys by using Session Manager for encrypted console access to EC2 instances that host clinical applications, supporting stricter access auditing.
- A retail company stores feature flags and environment configuration in Parameter Store so multiple ecommerce microservices can read consistent values across development, test, and production.
- A telecommunications operator uses Automation runbooks and State Manager to enforce standard logging and monitoring configurations on thousands of EC2 instances in multiple Regions.
- A government agency registers on-premises Windows and Linux servers as managed instances so it can run Run Command and centralised patching policies from Systems Manager across its hybrid estate.

## 🎓 AWS Exam Clues

- Scenario mentions running shell commands on many EC2 instances without opening SSH or managing bastion hosts, which points to Systems Manager Run Command or Session Manager.
- Requirement to centrally automate OS patching across EC2 and on-premises servers during maintenance windows strongly aligns with Systems Manager Patch Manager.
- Need for a hierarchical, IAM-controlled configuration and secret store that applications read at runtime often maps to Systems Manager Parameter Store, especially compared to hardcoded config.
- Mention of hybrid environment management with consistent commands and patching across AWS and on-premises servers suggests Systems Manager with managed instances via SSM Agent.
- A requirement for auditable operations runbooks that orchestrate multi-step fixes across resources, sometimes invoking Lambda, is a strong indicator for Systems Manager Automation.

## 📝 Quick Revision

> AWS Systems Manager is a management and automation layer for operating EC2, hybrid, and some other resources from a central place. Use it when you need fleet-wide patching, secure remote access without bastions, central configuration, or repeatable operations runbooks. Design considerations include correctly scoping IAM permissions and instance roles, ensuring the SSM Agent is installed and connected, and planning automation and patch baselines to avoid unintended changes.

## 🏷 Keywords

`SSM Agent` • `Run Command` • `Session Manager` • `Patch Manager` • `Parameter Store` • `Automation runbook` • `State Manager` • `Maintenance Window` • `Managed instance` • `Hybrid activation` • `OpsCenter` • `Fleet-wide operations`
