# AWS Well-Architected Tool

`AWS Well-Architected Tool is a management service that helps you review and document workloads against the AWS Well-Architected Framework. It guides you through questions across pillars such as security, reliability, performance efficiency, cost optimization, and operational excellence. It stores workload reviews, improvement plans, and lens results in your account for ongoing architecture governance.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think:"Structured architecture reviews + Well-Architected Framework questions = AWS Well-Architected Tool"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the AWS Well-Architected Tool control plane, including the web console experience, APIs, storage of assessment metadata, and integration with AWS accounts and organizations. AWS maintains the underlying infrastructure, service availability, authentication integration with AWS Identity and Access Management, and updates to the built-in AWS Well-Architected Framework lenses and questions. AWS is responsible for protecting the managed service environment where workload review data is stored according to the AWS shared responsibility model.

**Customer responsibilities:** The customer is responsible for defining workloads, answering Well-Architected questions accurately, attaching resources or tags when applicable, and maintaining current workload information. The customer must implement any recommended improvements using other AWS services, configure access control to the tool using IAM, and ensure that sensitive information is not entered in free-text fields beyond what is appropriate. The customer is also responsible for integrating Well-Architected reviews into governance processes, documenting decisions, and monitoring progress against improvement items over time.

**Patching responsibilities:** AWS patches the physical infrastructure, service platform, and any managed runtimes that deliver the AWS Well-Architected Tool experience. There is no customer-managed operating system or runtime inside the managed tool, so customers do not patch any underlying OS for this service. Customers remain responsible for patching and updating the workloads being assessed, including EC2 instances, containers, databases, applications, and infrastructure-as-code definitions, using the appropriate services such as AWS Systems Manager, Amazon EC2, Amazon EKS, or others. Customers also update internal standards, reference architectures, and automation that consume findings from the Well-Architected Tool.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS Organizations
- AWS CloudFormation
- AWS Control Tower
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Architect or Engineer"]
    C["AWS Management Console"]
    WAT["AWS Well-Architected Tool (reviews)"]
    ACC["AWS Account(s)"]
    ORG["AWS Organizations"]
    CFN["AWS CloudFormation (stacks)"]
    CW["Amazon CloudWatch (operational data)"]

    U --> C
    C --> WAT
    WAT --> ACC
    ORG --> ACC
    WAT --> ORG
    ACC --> CFN
    ACC --> CW

    subgraph "Workloads"
        APP1["Workload A resources"]
        APP2["Workload B resources"]
    end

    ACC --> APP1
    ACC --> APP2
    WAT --> APP1
    WAT --> APP2
```

## 💡 Top 5 Features

- Interactive question sets based on the AWS Well-Architected Framework and additional lenses help teams identify risks and gaps against AWS best practices.
- Workload definitions and review history storage enable tracking architectural changes and improvements over time for governance and compliance needs.
- Improvement plans group identified high and medium risks into actionable items so teams can prioritize remediation in line with business constraints.
- Support for multiple lenses, such as specific technology or industry lenses, allows tailoring reviews to workload types and regulatory or architectural patterns.
- Integration with AWS Organizations helps central teams see and manage Well-Architected reviews across multiple accounts in a multi-account environment.

## ✅ Top 5 Use Cases

- Running periodic architecture reviews for critical workloads to uncover security, reliability, and cost risks when an organization adopts AWS best practices.
- Standardizing solution design reviews across multiple teams to ensure new workloads align with an organization's cloud architecture governance model.
- Assessing an existing on-premises–migrated workload to identify where cloud-native patterns or managed services could improve resilience and operations.
- Creating a baseline architecture assessment for regulatory or internal audit needs, documenting decisions and identified risks centrally instead of scattered documents.
- Prioritizing modernization work by using improvement plans to focus engineering time on the highest architectural risks with the most business impact.

## 🏗 Architecture Placement

AWS Well-Architected Tool sits in the management and governance layer of an AWS environment and is accessed primarily through the AWS Management Console or APIs. Architects and engineers use it to define workloads and review them, while it connects conceptually to the underlying AWS accounts and resources being assessed. It does not sit in the request path of applications; instead, it references workloads and guides configuration decisions that are implemented using other AWS services. In multi-account setups it can work alongside AWS Organizations and governance services to provide centralized visibility into architecture posture.

## 🌍 5 Real-World Examples

- A financial services team uses AWS Well-Architected Tool to review a trading analytics platform and identify reliability and operational risks before a major release.
- A healthcare provider regularly assesses its patient portal workload with the tool to ensure security and data protection practices remain aligned with organization policies.
- A retail company migrating its e-commerce platform to AWS uses the tool to compare its initial design with Well-Architected guidance and plan incremental improvements.
- A telecommunications operator uses periodic Well-Architected reviews of its network monitoring workloads to drive discussions in an internal cloud architecture review board.
- An education technology provider uses the tool across several accounts to document architecture decisions and track remediation actions for its learning management systems.

## 🎓 AWS Exam Clues

- Scenario mentions structured architecture reviews against the AWS Well-Architected Framework with guided questions and lenses rather than a specific runtime or data plane requirement.
- Organization wants a repeatable way for multiple teams to document workloads, identified risks, and improvement items inside AWS instead of using custom documents or wikis.
- Central cloud team needs account-wide visibility of workload assessments and consistency with Well-Architected best practices as part of a governance or review process.
- Question describes using AWS-native guidance to identify high and medium risk items in an existing workload without changing how the application handles traffic directly.
- Requirement highlights aligning architectures with AWS Well-Architected pillars such as security and cost optimization using an AWS management service rather than a monitoring or deployment tool.

## 📝 Quick Revision

> AWS Well-Architected Tool is a management service for reviewing workloads against the AWS Well-Architected Framework and related lenses. Use it when you need structured, repeatable architecture assessments, risk identification, and improvement planning across accounts and teams. Remember it does not run workloads or enforce changes; remediation is implemented through other AWS services and processes.

## 🏷 Keywords

`Well-Architected Framework` • `workload review` • `improvement plan` • `risk identification` • `lenses` • `architecture governance` • `operational excellence` • `multi-account visibility` • `AWS Organizations integration` • `assessment history` • `management console` • `architecture best practices`
