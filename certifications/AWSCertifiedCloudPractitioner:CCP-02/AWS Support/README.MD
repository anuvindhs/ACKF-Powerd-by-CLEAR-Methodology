# AWS Support

`AWS Support is a group of paid and included support-plan offerings that provide technical support, best‑practice guidance, and account assistance for AWS customers. It operates as a global, account-level service delivered by AWS engineers and specialists through channels such as cases, chat, and phone (for eligible plans). It fits around all other AWS services by helping customers design, operate, and troubleshoot workloads on AWS.`

## 🗂 Resource Category

Business Applications • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Need AWS experts to help design or fix workloads = AWS Support"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and manages the global AWS Support organization, including support tooling, case management systems, and communication channels such as console support center, chat, and phone callback where available. AWS is responsible for staffing and training support engineers who provide guidance, answer questions, and help troubleshoot AWS service issues according to the selected support plan. AWS secures the underlying infrastructure used to deliver support, protects support case data at the service level, and maintains the availability of the support center and related APIs.

**Customer responsibilities:** The customer chooses and pays for an AWS Support plan, opens and manages support cases, and controls which IAM users or roles are allowed to contact AWS Support. The customer remains responsible for the design, configuration, and operation of their applications, data security, and changes they make based on AWS Support guidance. The customer must implement recommendations, test changes, and ensure that their internal processes, escalation paths, and governance around AWS Support usage are properly defined and followed.

**Patching responsibilities:** AWS patches and maintains the systems, tools, and platforms that power AWS Support and the Support Center in the console. The customer remains responsible for patching their own AWS resources such as Amazon EC2 instances, databases, applications, and on-premises systems, even when AWS Support provides troubleshooting assistance or best-practice recommendations. There is no guest operating system or application layer inside AWS Support itself for the customer to patch; instead, patching responsibilities apply to the customer environments that AWS Support helps them manage.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS Trusted Advisor
- AWS Health Dashboard
- AWS Organizations
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS Account"]
    U["Authorized IAM user"]
    SC["Support Center (AWS Support)"]
    CW["Amazon CloudWatch (monitoring)"]
    HD["AWS Health Dashboard"]
    APP["Workloads on AWS (EC2, RDS, etc.)"]

    U --> SC
    A --> SC
    CW --> HD
    HD --> SC
    U --> APP
    APP --> CW

    subgraph "AWS Account and Workloads"
        A
        APP
        CW
    end

    subgraph "AWS Support and Health"
        SC
        HD
    end
```

## 💡 Top 5 Features

- Provides multiple support plans (such as Developer, Business, and Enterprise) so customers can choose response times and service levels that match their needs.
- Includes 24/7 access to AWS Support engineers by case for eligible plans, helping troubleshoot AWS service and infrastructure issues.
- Offers best-practice and architectural guidance so customers can review designs and improve reliability, security, and cost effectiveness of AWS workloads.
- Integrates with AWS Trusted Advisor and AWS Health information, enabling discussions about identified risks, limits, and service events in the context of support cases.
- Supplies account and billing support to help customers understand charges, invoices, and basic account administration questions.

## ✅ Top 5 Use Cases

- Getting help diagnosing and resolving production issues affecting applications running on AWS services.
- Reviewing proposed architectures with AWS Support to identify potential reliability, performance, or security concerns before deployment.
- Understanding unexpected AWS charges by opening a billing-related support case and clarifying usage patterns and bill details.
- Receiving guidance on how to use specific AWS services or features correctly when documentation is not sufficient for a particular situation.
- Coordinating with AWS during service-impacting events or account issues to get timely updates, mitigation options, and next-step recommendations.

## 🏗 Architecture Placement

AWS Support sits outside individual VPCs and regions as a global, account-level service that interacts with all other AWS services through the Support Center and internal tooling. Authorized users in the customer account open cases in the AWS Management Console or via API, referencing affected resources, services, and regions. AWS Support engineers then review telemetry such as logs or metrics that the customer shares, and may correlate issues with AWS Health events or known service behaviors. It does not process application traffic directly but surrounds workloads by providing guidance, troubleshooting, and coordination across the customer’s AWS environment.

## 🌍 5 Real-World Examples

- A retail company experiencing intermittent checkout failures opens an AWS Support case to isolate whether the problem is related to a specific AWS service configuration and receives remediation guidance.
- A healthcare organization planning a new analytics platform schedules architectural guidance through AWS Support to validate that the design aligns with recommended security and reliability patterns.
- A financial services team notices a higher than expected bill and uses AWS Support to review recent usage, understand contributing services, and adjust their cost management approach.
- A media streaming provider encounters increased error rates in one region and works with AWS Support to confirm whether any related AWS Health events exist and to plan mitigation steps.
- An education technology startup uses AWS Support to clarify best practices for using managed database services with their application and to understand implications of different deployment options.

## 🎓 AWS Exam Clues

- Scenario mentions needing direct access to AWS engineers for troubleshooting or architecture guidance based on a selected support plan.
- Question focuses on choosing between different support tiers with varying response times and scope of guidance.
- Requirement is to get help understanding AWS bills, charges, or account configuration issues rather than monitoring or budgeting alerts.
- Scenario mentions leveraging AWS Trusted Advisor or AWS Health but needing human assistance to interpret or act on the findings.
- Organization wants ongoing technical and architectural guidance from AWS as they operate or migrate workloads, beyond just documentation and forums.

## 📝 Quick Revision

> AWS Support is a global account-level service that provides technical, architectural, and account assistance for workloads running on AWS. Use it when you need human support from AWS engineers beyond documentation and self-service tools. Charges are driven by the chosen support plan and account usage level, while customers remain responsible for implementing any recommendations in their own environments.

## 🏷 Keywords

`support plans` • `Developer Support` • `Business Support` • `Enterprise Support` • `support cases` • `technical guidance` • `architectural review` • `billing support` • `response time` • `Support Center` • `AWS Health integration` • `Trusted Advisor access`
