# AWS Systems Manager

`AWS Systems Manager is a management service that helps you view, control, and automate operational tasks across your AWS resources and some on-premises servers. It provides a central console and APIs for inventory, patching, configuration, and automation workflows. It typically sits above compute services like Amazon EC2, AWS Fargate, and on-premises servers to standardize operations at scale.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Central operations, patching, and automation across EC2 and hybrid servers = AWS Systems Manager"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the AWS Systems Manager service itself, including its control plane, APIs, consoles, and underlying managed infrastructure. AWS maintains and patches the Systems Manager service components such as the Automation engine, Patch Manager backend, Parameter Store backend, and OpsCenter backend. AWS secures and patches the infrastructure that hosts the Systems Manager Agent packages, and manages integration points with other AWS services such as Identity and Access Management and CloudWatch within the AWS-managed boundary.

**Customer responsibilities:** The customer configures which instances and resources are managed, installs and maintains the Systems Manager Agent where required, and defines automation documents, runbooks, and patch baselines. The customer designs and applies IAM policies and resource tags, chooses maintenance windows, and approves or rejects patches according to organizational policies. The customer must secure managed instances, control access to parameters and secrets, review operational data, respond to alerts, and ensure that automation workflows do not introduce misconfigurations or data exposure.

**Patching responsibilities:** AWS patches the physical servers, networking, and AWS-managed infrastructure that runs the Systems Manager control plane and related managed components. The customer patches guest operating systems, application runtimes, libraries, and business applications on EC2 instances and on-premises servers, usually orchestrated through Systems Manager Patch Manager and Automation. The customer is also responsible for installing and updating the Systems Manager Agent on managed instances where an agent is required, and for validating that patching and automation completed as intended; no application patching occurs unless the customer configures and approves it.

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
    U["Operator or automation user"]
    SM["AWS Systems Manager"]
    EC2["Amazon EC2 (managed instances)"]
    ONPREM["On-premises servers / VMs"]
    CW["Amazon CloudWatch (monitoring)"]
    IAM["AWS IAM (access control)"]
    LAMBDA["AWS Lambda (custom automation)"]

    U --> SM
    SM --> EC2
    SM --> ONPREM
    SM --> CW
    SM --> LAMBDA
    U --> IAM
    SM --> IAM
```

## 💡 Top 5 Features

- Centralized operations console and APIs to view, manage, and automate tasks across multiple AWS accounts and Regions when configured.
- Patch Manager can orchestrate operating system and application patching on managed instances based on patch baselines and maintenance windows.
- Run Command lets you remotely execute commands on managed instances without opening inbound ports or manually connecting via SSH or RDP.
- Inventory collects metadata such as installed applications and configurations from managed instances to support auditing and compliance efforts.
- Parameter Store provides hierarchical storage for configuration data and plain-text or encrypted parameters that applications and scripts can reference.

## ✅ Top 5 Use Cases

- Standardizing OS patching for hundreds of Amazon EC2 instances using Patch Manager and maintenance windows to reduce manual effort and scheduling risk.
- Running ad hoc or scheduled commands on EC2 fleets, such as updating configuration files or restarting services, without logging into each server individually.
- Maintaining a central configuration store in Parameter Store that applications read at runtime, simplifying environment-specific configuration management.
- Gathering inventory of installed software across AWS and on-premises servers to support license tracking and security audits.
- Automating multi-step operational tasks, such as application deployments or rollback procedures, through Systems Manager Automation runbooks.

## 🏗 Architecture Placement

AWS Systems Manager sits as an account-level and Region-based management layer above compute resources such as Amazon EC2 instances, on-premises servers, and some other AWS resources. Operators, CI/CD systems, or other automation tools call Systems Manager APIs or use the console to execute tasks. Systems Manager then communicates with managed instances, often through the Systems Manager Agent, and integrates with services like AWS Identity and Access Management, Amazon CloudWatch, and AWS Config for access control, monitoring, and configuration tracking. It does not directly serve end-user traffic but instead orchestrates and manages the infrastructure that supports applications.

## 🌍 5 Real-World Examples

- A financial services organization uses Systems Manager Patch Manager to coordinate monthly security patching across regulated EC2 instances while minimizing application downtime.
- A healthcare provider uses Run Command to quickly apply configuration changes and restart services across clinical application servers without exposing remote desktop access.
- A retail company stores environment-specific API endpoints and feature flags in Parameter Store so applications can change behavior between test, staging, and production safely.
- A telecommunications provider collects inventory data from on-premises and cloud servers with Systems Manager Inventory to support internal audits and compliance reviews.
- A technology startup uses Systems Manager Automation runbooks and AWS Lambda integrations to implement repeatable deployment, validation, and rollback procedures for its microservices.

## 🎓 AWS Exam Clues

- Scenario mentions central management of EC2 instances or hybrid servers, including patching and command execution, without logging in to each server.
- Requirement to store configuration values or simple secrets centrally for use by applications and automation often points to Systems Manager Parameter Store.
- Need to automate routine operational tasks, such as starting or stopping instances on a schedule or orchestrating runbooks, is a common fit for Systems Manager Automation.
- Question describes managing both AWS and on-premises servers with a single operations tool using an installed agent and IAM-based control.
- Distinguish from AWS CloudFormation by noting that Systems Manager focuses on operating and managing existing resources, whereas CloudFormation focuses on provisioning infrastructure as code.

## 📝 Quick Revision

> AWS Systems Manager is a central operations service used to manage, patch, and automate tasks across EC2 instances and some on-premises servers. Use it when you need consistent remote management, configuration, and automation at scale rather than instance-by-instance administration. Access is controlled with IAM, and costs are influenced by the number of managed resources and specific Systems Manager features used.

## 🏷 Keywords

`Run Command` • `Patch Manager` • `Maintenance Window` • `Systems Manager Agent` • `Automation runbook` • `Parameter Store` • `OpsCenter` • `State Manager` • `Inventory` • `Session Manager` • `Hybrid activation` • `Operational insights`
