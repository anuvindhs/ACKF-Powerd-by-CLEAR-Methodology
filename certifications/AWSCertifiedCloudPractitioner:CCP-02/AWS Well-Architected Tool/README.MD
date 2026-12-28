# AWS Well-Architected Tool

`AWS Well-Architected Tool is a management and review service that helps you assess workloads against the AWS Well-Architected Framework. It guides you through questions across pillars such as operational excellence, security, reliability, performance efficiency, cost optimization, and sustainability. It typically sits at the account or organization level to document architectures, risks, and improvement plans rather than running in the data path of applications.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Review architectures against AWS best practices and record risks = AWS Well-Architected Tool"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and patches the AWS Well-Architected Tool service, its web console experience, APIs, and backend systems that store review data. AWS manages the availability, scaling, and security of the underlying infrastructure, including physical hardware, networking, hypervisors, and the managed application platform that powers the tool. AWS maintains the question sets, lenses, and core Well-Architected content published inside the tool.

**Customer responsibilities:** The customer is responsible for deciding which workloads to review, entering accurate architecture and operational information, and interpreting the results and risk findings. The customer must choose which improvement items to implement, prioritize remediation work, and configure any related AWS services that address identified risks. The customer also manages access control using AWS Identity and Access Management, ensuring that only appropriate users can view or edit workload reviews and associated data.

**Patching responsibilities:** AWS is responsible for patching the physical infrastructure, virtualization layer, and the managed Well-Architected Tool application stack, including its underlying operating systems and runtimes. Because the tool is a fully managed service, there is no customer-managed guest operating system or runtime to patch within the service itself. The customer remains responsible for patching and updating any separate workloads, applications, and AWS resources that are analyzed by the tool but are not modified or patched by the tool directly.

## 🎯 Commonly Used With

- AWS Organizations
- AWS Trusted Advisor
- AWS Config
- AWS CloudTrail
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart TD
    U["Architect / Engineer"]
    C["AWS Management Console"]
    WAT["AWS Well-Architected Tool"]
    OA["AWS Organizations (optional)"]
    WL1["Workload in Account A"]
    WL2["Workload in Account B"]
    EC2["Amazon EC2 (example)"]
    RDS["Amazon RDS (example)"]
    CW["Amazon CloudWatch (monitoring data)"]

    U --> C
    C --> WAT
    WAT --> OA
    WAT --> WL1
    WAT --> WL2
    WL1 --> EC2
    WL1 --> RDS
    WL1 --> CW
    WL2 --> EC2
    WL2 --> RDS
    WL2 --> CW
```

## 💡 Top 5 Features

- Provides structured questionnaires based on the AWS Well-Architected Framework pillars to evaluate workloads against established best practices.
- Supports workloads and lenses that let you document different architectures, including specialized domains such as specific technologies or industries, when available.
- Highlights high-risk and medium-risk findings based on your answers so teams can identify and prioritize improvement areas.
- Stores workload reviews and improvement items so you can track architectural decisions and planned remediations over time.
- Integrates with the AWS Management Console and APIs, allowing you to perform reviews interactively and programmatically across accounts.

## ✅ Top 5 Use Cases

- Performing a periodic architecture review of a production workload to identify operational, security, reliability, performance, cost, or sustainability risks.
- Onboarding a new application by validating its design against the AWS Well-Architected Framework before going live.
- Creating a repeatable review process across multiple teams or business units so leadership can compare workload health and prioritize improvements.
- Supporting governance or audit activities by documenting how key workloads align with AWS best practices and where risks remain.
- Planning modernization or optimization projects by using identified risks and recommendations as input to a remediation backlog.

## 🏗 Architecture Placement

AWS Well-Architected Tool sits in the management and governance layer of an AWS environment and is accessed through the AWS Management Console or APIs. Architects, engineers, and other stakeholders use it to describe their workloads and answer best-practice questions; it does not sit in the traffic path of applications. It references and documents other AWS resources, such as compute, storage, and databases, but does not directly operate or configure them. In multi-account environments, it can be used per account and optionally aligned with governance structures set in AWS Organizations.

## 🌍 5 Real-World Examples

- A retail company uses AWS Well-Architected Tool to review its e-commerce platform before peak shopping season and identify reliability and scaling improvements to plan.
- A healthcare provider documents its patient records workload in AWS Well-Architected Tool to better understand security and compliance-related risks and track mitigation tasks.
- A financial services firm runs regular Well-Architected reviews on trading analytics workloads to surface cost optimization opportunities and performance bottlenecks.
- A media streaming service uses AWS Well-Architected Tool to standardize architecture reviews across different teams so leadership can compare risk levels across key workloads.
- A public-sector agency leverages AWS Well-Architected Tool during cloud migration projects to ensure new workloads follow consistent operational and security practices.

## 🎓 AWS Exam Clues

- Scenario mentions systematically reviewing workloads against the AWS Well-Architected Framework pillars using structured questions and best-practice guidance.
- Requirement is to document architecture decisions, risks, and improvement items in a central place rather than directly operating infrastructure.
- Organization wants a repeatable, AWS-native process to assess multiple workloads for best-practice alignment without deploying additional infrastructure.
- Question describes using AWS guidance to categorize findings into high-risk and medium-risk items that feed an improvement plan for teams.
- Context is governance, architecture review, or design quality rather than real-time monitoring, alerting, or configuration enforcement, distinguishing it from services like AWS Config or Amazon CloudWatch.

## 📝 Quick Revision

> AWS Well-Architected Tool is a managed review service that helps you assess workloads against the AWS Well-Architected Framework and record risks and improvements. Use it for governance, design reviews, and continuous improvement planning rather than for real-time operations. Access control is managed through IAM, and there are no guest operating systems to patch because AWS runs the entire service platform.

## 🏷 Keywords

`Well-Architected Framework` • `workload review` • `best practices` • `high-risk findings` • `medium-risk findings` • `lenses` • `architecture assessment` • `governance` • `improvement plan` • `AWS console review` • `design review` • `management and governance`
