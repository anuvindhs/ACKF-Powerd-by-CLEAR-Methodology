# AWS License Manager

`AWS License Manager is a management service that helps you track, manage, and control software licenses across AWS accounts and on-premises environments. It centralises licensing rules so you can apply them consistently to resources such as Amazon EC2 instances and virtual machines. It normally sits alongside your compute and virtualization platforms to prevent license overuse and support compliance reporting.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Central tracking and enforcement of software licenses for EC2 and on-premises = AWS License Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the AWS License Manager control plane, including the APIs, console, rule evaluation engine, and backend data stores that hold license configuration and usage data. AWS secures and patches the underlying physical infrastructure, networking, and managed service platform on which AWS License Manager runs. AWS manages service availability, scales the service backend, and integrates License Manager with supported AWS services such as Amazon EC2 and AWS Organizations at the platform level.

**Customer responsibilities:** The customer is responsible for defining license configurations, rules, and entitlements that accurately reflect their vendor contracts and license terms. The customer associates these license configurations with relevant resources (for example, EC2 AMIs or software installations), configures cross-account and organization-level settings, and controls which principals can manage or consume licenses using AWS Identity and Access Management. The customer must validate reports, monitor alerts or dashboards, maintain accurate inventory of licensed software, and act on overuse or non-compliance findings, including any contractual reporting to software vendors. The customer also remains responsible for the correct configuration and security of the underlying compute resources where the licensed software runs, whether in AWS or on-premises.

**Patching responsibilities:** AWS patches the physical servers, networking, storage, and managed service components that run AWS License Manager, as well as the service’s internal runtimes and supporting software. There is no customer-accessible operating system for AWS License Manager itself, so the customer does not patch the service platform. When License Manager interacts with EC2 instances, on-premises servers, or other compute platforms, the customer is responsible for patching the guest operating systems, application runtimes, agents, and licensed applications on those machines. Any optional discovery or inventory agents installed on customer infrastructure must also be maintained and patched by the customer where applicable.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Organizations
- AWS Systems Manager
- AWS CloudTrail
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Admin user"]
    C["AWS Management Console / CLI"]
    LM["AWS License Manager"]
    ORG["AWS Organizations"]
    ACC1["Member account A"]
    ACC2["Member account B"]
    EC21["Amazon EC2 (workloads)"]
    SSM["AWS Systems Manager (inventory/agents)"]
    CT["AWS CloudTrail (audit logs)"]

    U --> C
    C --> LM
    LM --> ORG
    ORG --> ACC1
    ORG --> ACC2
    ACC1 --> EC21
    ACC2 --> EC21
    EC21 --> SSM
    LM --> SSM
    LM --> CT
```

## 💡 Top 5 Features

- Central license configuration lets you model software vendor terms and apply them consistently across AWS accounts and resources.
- Cross-account and organization-wide license management lets you share and enforce license rules across multiple AWS accounts using AWS Organizations.
- Integration with Amazon EC2 allows you to track license usage based on instance attributes and prevent launching instances that would violate configured license limits when supported.
- Reporting and dashboards provide visibility into license consumption, helping identify underused or overused licenses for compliance oversight.
- API and event integrations enable programmatic access to license data and allow other tools to use license information for automation and governance.

## ✅ Top 5 Use Cases

- Tracking use of commercial software on Amazon EC2 to avoid exceeding purchased license counts and to support vendor audits.
- Centralizing license governance for multiple business units by applying consistent license rules across an AWS Organizations structure.
- Monitoring on-premises and cloud environments in one place to understand total license consumption for hybrid IT deployments.
- Supporting cost management teams by showing where licenses are idle or underused so they can make purchasing or consolidation decisions outside the service.
- Providing auditors and compliance teams with structured reports on how many instances of licensed software are running and where they are deployed.

## 🏗 Architecture Placement

AWS License Manager operates at the account and organization governance layer, sitting alongside services like AWS Organizations and AWS Systems Manager rather than inside a VPC. Administrators interact with it through the console, CLI, or API, and it connects to workloads such as Amazon EC2 instances and sometimes on-premises resources to evaluate license usage. It can integrate with inventory and configuration data from related services to determine where licensed software is deployed and whether usage complies with configured rules. Other governance, security, and finance tools may consume its data for reporting and decision-making.

## 🌍 5 Real-World Examples

- A financial services company uses AWS License Manager to ensure that its database server licenses on Amazon EC2 do not exceed purchased entitlements, reducing the risk of non-compliance during audits.
- A healthcare provider manages licenses for clinical applications across several AWS accounts via AWS License Manager, giving central IT visibility into usage while maintaining separated environments for each department.
- A global retailer runs analytics tools on both on-premises virtual machines and Amazon EC2 and uses AWS License Manager to centralize license tracking across the hybrid environment.
- A telecommunications provider’s governance team uses AWS License Manager data to identify rarely used application servers and works with finance to adjust future software license renewals.
- A public sector organization leverages AWS License Manager reports to provide compliance evidence when responding to software vendor reviews of their cloud-hosted applications.

## 🎓 AWS Exam Clues

- Scenario mentions centrally tracking or governing third-party software licenses across multiple AWS accounts or environments.
- Requirement highlights preventing deployment of new workloads when it would exceed allowed license counts for commercial software on EC2.
- Stakeholders include procurement, finance, or compliance teams looking for visibility into software license usage rather than infrastructure costs.
- Question refers to enforcing vendor license terms such as per-core or per-instance metrics in an automated way within AWS.
- Need is for a governance and tracking tool for licenses, which is distinct from inventory or configuration management provided by AWS Systems Manager.

## 📝 Quick Revision

> AWS License Manager is a managed governance service that helps you track and control software license usage across AWS and on-premises environments. Use it when you need central visibility and rules to align EC2 and other workloads with commercial software license agreements. Key points are that AWS runs the service platform while you define license rules, connect it to your resources, and use its data for compliance and purchasing decisions.

## 🏷 Keywords

`license configuration` • `license tracking` • `license enforcement` • `software compliance` • `EC2 license management` • `cross-account governance` • `AWS Organizations integration` • `hybrid licensing` • `vendor audit support` • `license usage reporting` • `governance service` • `management console integration`
