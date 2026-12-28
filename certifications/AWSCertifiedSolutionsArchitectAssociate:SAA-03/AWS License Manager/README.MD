# AWS License Manager

`AWS License Manager is a service that helps track, manage, and control software licenses across AWS and on-premises environments. It centralizes rules for license usage and applies them to supported resources such as Amazon EC2 instances and hosts discovered via AWS Systems Manager. It is typically used by platform, operations, and procurement teams to reduce licensing risk and enforce usage limits.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Central license rules + EC2 and on-prem tracking = AWS License Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the AWS License Manager control plane, APIs, data storage for license configurations, and integration points with supported AWS services such as Amazon EC2 and AWS Systems Manager. AWS maintains and patches the underlying physical infrastructure, network, virtualization layer, and managed service platform that powers License Manager. AWS ensures the service is available according to its design and that license rule evaluation logic runs on AWS-managed infrastructure when configured.

**Customer responsibilities:** The customer defines license configurations, assigns them to resources, and manages license rules that reflect vendor contracts and compliance requirements. The customer is responsible for configuring IAM permissions, integrating License Manager with AWS Organizations if used, monitoring usage and compliance reports, and taking remediation actions such as stopping instances or adjusting deployments. The customer must ensure that license rules and data accurately represent entitlements and that any enforcement actions align with business and legal requirements.

**Patching responsibilities:** AWS patches the physical hosts, networking equipment, storage systems, and the managed License Manager service platform including its internal runtimes. There is no customer-accessible operating system or runtime inside License Manager to patch. The customer is responsible for patching guest operating systems, middleware, and applications on EC2 instances or on-premises servers whose license usage is tracked by License Manager, as well as updating any external tooling that integrates with License Manager APIs or reports.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Systems Manager
- AWS Organizations
- AWS Identity and Access Management
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    O["AWS Organizations management account"]
    LM["AWS License Manager"]
    ACC1["Member account A"]
    ACC2["Member account B"]
    EC2A["Amazon EC2 instances (A)"]
    EC2B["Amazon EC2 instances (B)"]
    SSM["AWS Systems Manager (on-prem and EC2 inventory)"]
    CW["Amazon CloudWatch (metrics/logs)"]

    O --> LM
    LM --> ACC1
    LM --> ACC2
    ACC1 --> EC2A
    ACC2 --> EC2B
    EC2A --> LM
    EC2B --> LM
    SSM --> LM
    LM --> CW
```

## 💡 Top 5 Features

- Centralized license configurations let you define vendor-specific rules once and apply them consistently across multiple AWS accounts and Regions to reduce configuration drift.
- Integration with Amazon EC2 allows tracking of license usage for instances based on attributes such as instance type, tags, and host placement, supporting capacity planning and compliance checks.
- Integration with AWS Systems Manager inventory enables visibility into licenses used by discovered on-premises and EC2-managed servers, helping unify license reporting across hybrid environments.
- License usage reporting provides views of consumed versus available licenses so operations and procurement teams can identify overuse or underuse and adjust allocations or purchases.
- Optional enforcement actions, such as preventing new instance launches beyond license limits for supported scenarios, help reduce the risk of exceeding contractual entitlements when configured.

## ✅ Top 5 Use Cases

- Managing bring-your-own-license (BYOL) workloads on Amazon EC2 while enforcing vendor license limits across multiple accounts and Regions to meet compliance requirements.
- Gaining a consolidated view of commercial software usage across AWS and on-premises servers through Systems Manager inventory to support audits and true-up processes.
- Applying license rules to dedicated hosts or specific EC2 instance families so that architects can design compliant deployment patterns for database or middleware workloads.
- Setting up alerts and dashboards on license consumption metrics, using CloudWatch with License Manager data, so operations teams can react before exceeding entitlements.
- Supporting a centralized governance model in an AWS Organizations environment, where a central team defines license configurations and member accounts consume them under consistent policies.

## 🏗 Architecture Placement

AWS License Manager operates at the account and, when integrated, organization level as a governance layer over compute resources that consume licensable software. It typically receives inventory and configuration data from Amazon EC2 and AWS Systems Manager to assess license consumption. It can send metrics and logs to Amazon CloudWatch for monitoring and integrate with AWS Organizations to share configurations across accounts. It does not sit in the application request path but influences how and where workloads are deployed from a compliance perspective.

## 🌍 5 Real-World Examples

- A financial services organization uses AWS License Manager to track database server licenses across hundreds of EC2 instances and on-premises hosts so audit teams can verify compliance.
- A healthcare provider uses AWS License Manager with AWS Organizations to centrally define license rules for clinical application servers while allowing separate teams to deploy workloads in member accounts.
- A global retailer uses License Manager reports to identify underutilized middleware licenses across Regions and adjust renewal quantities to match actual usage.
- A telecommunications company integrates License Manager data with CloudWatch dashboards to monitor approaching license limits on critical network management tools running on EC2.
- An education institution leverages License Manager and Systems Manager inventory to gain visibility into software licenses on campus servers and cloud workloads after a data center consolidation.

## 🎓 AWS Exam Clues

- Scenario mentions centralized governance of commercial software licenses for EC2 or hybrid environments rather than instance purchasing discounts, pointing to AWS License Manager rather than Savings Plans or Reserved Instances.
- Requirement to enforce a maximum number of permitted instances for a particular licensed product in a multi-account environment suggests defining rules in AWS License Manager with AWS Organizations integration.
- Need to provide auditors with a consolidated view of license consumption across AWS and on-premises servers indicates using AWS License Manager with AWS Systems Manager inventory.
- Mention of bring-your-own-license (BYOL) for commercial databases or middleware with automated tracking across Regions aligns with AWS License Manager capabilities.
- If the scenario focuses on optimizing instance cost without referencing software license compliance, services like Savings Plans or Reserved Instances are more appropriate than AWS License Manager.

## 📝 Quick Revision

> AWS License Manager centralizes the definition and tracking of software license rules across AWS and, via Systems Manager, on-premises environments. Use it when license compliance, BYOL governance, and multi-account visibility are key constraints. Design considerations include integrating with Systems Manager and Organizations, and understanding that you still manage the underlying workloads and remediation actions.

## 🏷 Keywords

`license configurations` • `license tracking` • `bring-your-own-license` • `BYOL governance` • `multi-account governance` • `AWS Organizations integration` • `Systems Manager inventory` • `EC2 license enforcement` • `compliance reporting` • `license usage dashboard` • `audit support` • `hybrid license management`
