# Amazon Detective

`Amazon Detective is a managed security investigation service that helps analyze and visualize security-related data from multiple AWS sources. It automatically collects and processes logs such as VPC Flow Logs, CloudTrail, and GuardDuty findings into a security-optimized graph data model. Security teams use it to investigate, understand, and triage suspicious activity across their AWS accounts and workloads.`

## 🗂 Resource Category

Security, Identity, and Compliance • Analytics

## 🧠 Exam Memory Hook

> **Think: "Investigate and visualize AWS security findings at scale = Amazon Detective"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying infrastructure, storage, and managed analytics platform that powers Amazon Detective. AWS manages ingestion pipelines from integrated services, transforms ingested data into a graph model, and maintains search, visualization, and analysis capabilities exposed through the Detective console and APIs. AWS is responsible for patching and updating the Detective control plane, data processing components, and the managed service runtime that stores and analyzes security telemetry.

**Customer responsibilities:** The customer decides which AWS accounts and integrated services to enable for Amazon Detective and configures cross-account behavior where used. The customer is responsible for IAM policies, access control to the Detective console and APIs, and aligning Detective usage with their security operations processes. The customer must analyze findings, interpret event timelines, and take remediation actions in other services such as IAM, Amazon VPC, or Amazon EC2. The customer also needs to configure logging and detection services like GuardDuty and CloudTrail that supply data to Detective, and to monitor Detective usage and outputs as part of their security program.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, storage, and the managed Amazon Detective service components, including the analytics engine and visualization layer. There is no customer-managed operating system, container runtime, or database layer within Detective for the customer to patch. The customer remains responsible for patching guest operating systems, runtimes, libraries, and applications on their own compute resources such as Amazon EC2 instances, containers, or on-premises systems that may generate logs analyzed by Detective. The customer is also responsible for updating and hardening other AWS security and logging services they configure alongside Detective, where those services expose customer-managed components or agents.

## 🎯 Commonly Used With

- Amazon GuardDuty
- AWS CloudTrail
- Amazon VPC
- AWS Security Hub
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS Account (Workloads)"]
    EC2["Amazon EC2 (workloads)"]
    VPC["Amazon VPC (networking)"]
    CT["AWS CloudTrail (API logs)"]
    FL["VPC Flow Logs"]
    GD["Amazon GuardDuty (threat detection)"]
    DET["Amazon Detective (investigation)"]
    SEC["Security analyst"]

    A --> EC2
    EC2 --> VPC
    VPC --> FL
    A --> CT
    A --> GD

    CT --> DET
    FL --> DET
    GD --> DET

    SEC --> DET

    SEC --> GD
    SEC --> CT

    subgraph "Logging and Detection"
        CT
        FL
        GD
    end

    subgraph "Investigation Layer"
        DET
    end
```

## 💡 Top 5 Features

- Automatically aggregates and analyzes data from sources such as GuardDuty, CloudTrail, and VPC Flow Logs to reduce manual data correlation effort during investigations.
- Uses a graph-based data model to link entities like IP addresses, AWS accounts, roles, and resources, helping investigators see relationships and activity patterns over time.
- Provides prebuilt visualizations and timelines for entities and findings, allowing security analysts to understand sequence of events without building custom dashboards.
- Supports multi-account data analysis when configured, enabling centralized investigation of activity across multiple AWS accounts in an environment.
- Integrates with AWS security detection services so that findings can be pivoted into detailed context views in Detective, reducing time needed to triage suspicious events.

## ✅ Top 5 Use Cases

- Security teams investigating Amazon GuardDuty findings use Amazon Detective to quickly see related API calls, network activity, and associated AWS resources to decide on remediation.
- Organizations with strict incident response timelines use Detective to reconstruct activity around suspicious IAM role usage using correlated CloudTrail events and entity timelines.
- Multi-account AWS environments use Detective to centralize investigation across accounts by enabling the service in a designated account and adding member accounts for analysis.
- Network security operations teams use Detective to explore VPC Flow Logs around unusual IPs or ports identified by detection tools, helping validate whether traffic is benign or malicious.
- Cloud operations teams use Detective to reduce manual log querying when investigating anomalous behavior by relying on Detective visualizations instead of maintaining complex custom analytics pipelines.

## 🏗 Architecture Placement

Amazon Detective operates at the account and multi-account security analytics layer, ingesting telemetry from services such as GuardDuty, CloudTrail, and VPC Flow Logs. It does not sit in the request path; instead, it analyzes historical and recent log data to support investigations in the security operations workflow. Security analysts and automated tools access Detective through the AWS Management Console or APIs to view entity profiles, timelines, and linked activity. It typically complements, rather than replaces, logging, detection, and enforcement services that protect workloads in VPCs or at the edge.

## 🌍 5 Real-World Examples

- A financial services security operations center uses Amazon Detective to analyze GuardDuty alerts about unusual access keys, reducing time spent manually correlating CloudTrail logs.
- A healthcare provider investigating potential data exfiltration uses Detective to examine VPC Flow Logs and related API activity for an EC2 instance that communicated with an external IP.
- A retail e-commerce platform uses Detective to investigate suspicious login patterns across multiple accounts, using entity graphs to understand how IAM roles and users are connected.
- A telecommunications company uses Detective to review historical behavior of a compromised IAM role, identifying which resources were accessed and informing containment steps.
- A government agency with a central security team uses Detective across multiple AWS accounts to standardize investigation workflows and improve understanding of cross-account activity patterns.

## 🎓 AWS Exam Clues

- Requirement to visually investigate and understand GuardDuty or other security findings across multiple AWS data sources points to Amazon Detective rather than only GuardDuty or CloudWatch Logs.
- Scenario mentioning graph-based view of entities like IPs, accounts, and roles to analyze suspicious behavior aligns with Amazon Detective.
- If the question emphasizes investigation and context enrichment of existing findings, not real-time blocking or remediation, Detective is more appropriate than services like AWS WAF or AWS Network Firewall.
- When a centralized security team needs to investigate findings across several AWS accounts using a single tool focused on security telemetry analysis, Detective is a likely fit.
- If the requirement is to detect threats from raw logs, the focus is on GuardDuty or custom analytics, whereas using those findings for deeper analysis suggests Amazon Detective as the investigation layer.

## 📝 Quick Revision

> Amazon Detective is a managed security investigation service that correlates and visualizes data from sources like GuardDuty, CloudTrail, and VPC Flow Logs. Use it when you need to understand the context and relationships behind suspicious activity rather than to perform detection or enforcement. Consider how enabling underlying logging and detection services, multi-account setup, and data volume will affect operational patterns and overall security architecture design.

## 🏷 Keywords

`Security investigation` • `GuardDuty findings` • `CloudTrail analysis` • `VPC Flow Logs context` • `Graph data model` • `Entity profiles` • `Visual timelines` • `Multi-account investigations` • `Security operations` • `Incident response` • `Threat hunting` • `Security analytics`
