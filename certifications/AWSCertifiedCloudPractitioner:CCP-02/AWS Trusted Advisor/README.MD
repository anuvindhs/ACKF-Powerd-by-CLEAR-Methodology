# AWS Trusted Advisor

`AWS Trusted Advisor is an online recommendation service that inspects an AWS environment against best practices in cost optimization, performance, security, fault tolerance, and service quotas. It analyzes resource configurations and usage metadata to highlight risks, misconfigurations, and potential savings. It typically sits at the account or organization level as a monitoring and advisory tool rather than in the application data path.`

## 🗂 Resource Category

Management and Governance • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Best practice checks + cost and security recommendations = AWS Trusted Advisor"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying Trusted Advisor service platform, including the infrastructure, service logic, data collection mechanisms, and web console integration. AWS maintains the recommendation engines, built‑in checks, and integrations with the AWS Management Console and programmatic interfaces. AWS also manages the storage and protection of the service’s own operational data according to its service design.

**Customer responsibilities:** The customer decides which accounts use AWS Trusted Advisor, reviews the findings, and chooses which recommendations to act on. The customer configures permissions so that only authorized users can view or manage Trusted Advisor data and, when applicable, integrates findings into internal processes or tools. The customer must change resource configurations, security settings, and usage patterns in their AWS environment if they decide to follow the recommendations.

**Patching responsibilities:** AWS patches the physical infrastructure, virtualization layers, and the Trusted Advisor service software that runs the checks and generates recommendations. Because Trusted Advisor is not a customer‑hosted compute service, there is no guest operating system or runtime for the customer to patch within the service itself. The customer is responsible for patching and updating their own resources that are flagged by Trusted Advisor, such as operating systems on Amazon EC2 instances or configurations on other AWS services and applications.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS Organizations
- AWS Config
- AWS CloudTrail
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["AWS Administrator"]
    C["AWS Management Console"]
    TA["AWS Trusted Advisor"]
    O["AWS Organizations (management account)"]
    A1["Member Account 1"]
    A2["Member Account 2"]
    S1["Amazon EC2 (workloads)"]
    S2["Amazon S3 (storage)"]
    S3["Amazon RDS (databases)"]

    U --> C
    C --> TA
    O --> TA
    TA --> A1
    TA --> A2
    A1 --> S1
    A1 --> S2
    A2 --> S3

    %% Trusted Advisor reads configuration and usage data from accounts and services, then surfaces recommendations back to the administrator via the console.
```

## 💡 Top 5 Features

- Provides best practice checks across multiple categories such as cost optimization, performance, security, fault tolerance, and service quotas.
- Continuously inspects selected AWS resources and configurations to highlight potential risks or areas for improvement.
- Surfaces findings in a dashboard that groups checks by status, helping users quickly see where attention is needed.
- Supports integration with programmatic access methods so that organizations can pull findings into their own workflows and reports when configured.
- Uses AWS account and, when applicable, organization scope to help governance teams review recommendations across multiple AWS accounts.

## ✅ Top 5 Use Cases

- Identifying cost optimization opportunities by highlighting underused or idle resources that a team can choose to rightsize or decommission.
- Reviewing security‑related checks to catch common misconfigurations, such as overly permissive access, before they lead to incidents.
- Monitoring service quota‑related checks to detect when resource usage is approaching limits, enabling teams to plan quota increase requests in advance.
- Using periodic Trusted Advisor reviews as part of an internal cloud governance or audit process to demonstrate that environments are assessed against AWS best practices.
- Helping new AWS teams baseline their environment health by quickly spotting configuration issues across multiple services without manually checking each one.

## 🏗 Architecture Placement

AWS Trusted Advisor operates at the account and, when configured, organization level as a centralized advisory and health review service. It reads configuration and usage information from AWS services in your accounts and presents recommendations to administrators through the AWS Management Console or programmatic interfaces. It does not sit in the data path of applications; instead, it observes metadata and configurations from the control plane. Application components such as Amazon EC2 instances, Amazon S3 buckets, and databases continue running normally while Trusted Advisor analyzes their settings in the background.

## 🌍 5 Real-World Examples

- A retail company’s cloud governance team uses AWS Trusted Advisor security checks to periodically review account configurations and then prioritizes remediation work orders for development teams.
- A financial services organization’s cloud center of excellence uses Trusted Advisor cost optimization findings to highlight unused resources and support budgeting discussions with business units.
- A healthcare provider’s IT team reviews Trusted Advisor service quota checks to ensure critical workloads have sufficient capacity and to request quota increases ahead of major product launches.
- A telecommunications company includes Trusted Advisor reports in quarterly architecture reviews to identify resilience and fault tolerance improvements across production workloads.
- An education technology startup regularly checks Trusted Advisor recommendations to guide its small operations team toward quick wins in configuration hygiene and spending control.

## 🎓 AWS Exam Clues

- The scenario mentions automated best practice recommendations across cost, security, performance, and fault tolerance for an AWS environment.
- A question describes a team wanting a high‑level health check of their AWS accounts rather than detailed monitoring metrics or logs.
- The requirement is to find cost savings opportunities in existing AWS usage without changing providers or implementing custom analytics.
- The scenario talks about checking for common security and configuration issues across many AWS services from a single dashboard or console view.
- A governance or finance team wants an advisory tool that inspects AWS accounts and suggests improvements, complementing but not replacing services like AWS Config or AWS CloudTrail.

## 📝 Quick Revision

> AWS Trusted Advisor is an AWS‑managed advisory service that inspects your environment and provides best practice recommendations in areas like cost, security, performance, and fault tolerance. Use it when you need a high‑level health and optimization view of your AWS accounts, especially for governance and cost control. Access is controlled through IAM, and charges, where applicable, are influenced by chosen support plans and any additional Trusted Advisor options, while AWS operates the underlying service platform.

## 🏷 Keywords

`best practice checks` • `cost optimization` • `performance recommendations` • `security checks` • `fault tolerance` • `service quotas` • `account health` • `governance` • `multi‑account review` • `AWS console dashboard` • `recommendation engine` • `environment assessment`
