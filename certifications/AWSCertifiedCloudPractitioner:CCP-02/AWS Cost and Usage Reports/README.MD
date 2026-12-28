# AWS Cost and Usage Reports

`AWS Cost and Usage Reports is a detailed billing report that lists AWS usage, costs, and related metadata for an account or organization. It is delivered to Amazon S3, where you can query it with reporting or analytics tools to analyse spending at a granular level. It fits in the billing and cost management part of an AWS architecture.`

## 🗂 Resource Category

Management and Governance • Analytics

## 🧠 Exam Memory Hook

> **Think: detailed billing file in Amazon S3 for cost analysis = AWS Cost and Usage Reports**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS generates the report data, updates the report as new usage is recorded, and delivers the report to the S3 bucket you configure. AWS operates the reporting service and the billing data pipeline that creates the files. AWS manages the underlying service platform and its associated infrastructure, while the customer controls access to the delivered report data.

**Customer responsibilities:** The customer configures the report definition, the S3 bucket destination, and access permissions to the bucket and any downstream analysis tools. The customer is responsible for reviewing the report, governing who can read or process the data, and maintaining any analytics, dashboards, or automation built from the exported files. The customer also monitors the report output and validates that the chosen settings meet internal billing and chargeback needs.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed service platform that produces and delivers the report. There is no customer-managed guest operating system, runtime, or application platform in the service itself. Any software the customer uses to analyse the report, such as scripts, databases, or dashboards, is the customer's responsibility to maintain and patch.

## 🎯 Commonly Used With

- AWS Cost Explorer
- AWS Budgets
- Amazon S3
- AWS Identity and Access Management
- AWS Organizations

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS billing and usage data"]
    C["AWS Cost and Usage Reports"]
    S["Amazon S3"]
    E["Amazon Athena"]
    V["Amazon QuickSight"]
    I["AWS Identity and Access Management"]
    A --> C
    C --> S
    S --> E
    S --> V
    I --> S
```

## 💡 Top 5 Features

- Provides itemised cost and usage data for AWS resources so teams can analyse spending in detail.
- Delivers report files to an Amazon S3 bucket you choose, which fits batch reporting workflows.
- Includes multiple metadata fields that help identify linked accounts, services, and usage dimensions.
- Can be configured at the account or organization level for broader cost visibility.
- Supports repeated report delivery so downstream tools can process ongoing billing data.

## ✅ Top 5 Use Cases

- Finance teams use it to reconcile AWS charges with internal cost centres and invoices.
- Cloud teams use it to break down usage by linked account, service, or tag for chargeback reporting.
- Analysts use it to load billing data into query tools and build spending dashboards.
- Governance teams use it to review cost allocation data across multiple AWS accounts in an organisation.
- Project managers use it to track workload spending trends and compare actual usage against budgets.

## 🏗 Architecture Placement

AWS Cost and Usage Reports sits in the billing and cost management flow, after AWS records usage and cost data. It delivers report files to Amazon S3, and those files are commonly read by analytics tools such as Amazon Athena or Amazon QuickSight. Access to the bucket is typically controlled with AWS Identity and Access Management, and the report can be used across multiple accounts in AWS Organizations when configured that way.

## 🌍 5 Real-World Examples

- A finance team exports AWS usage data to Amazon S3 and queries it to allocate cloud costs to departments.
- A retail company reviews report files to separate shared platform spending from individual application costs.
- A healthcare organisation uses the report to support internal cost governance across multiple AWS accounts.
- A media workflow team loads the report into analytics tools to track storage and data transfer charges by project.
- A public sector IT team reviews monthly AWS charges in a detailed report for budget and procurement reporting.

## 🎓 AWS Exam Clues

- The requirement is for detailed historical cost and usage data, not simple alerts or budgets.
- The output is delivered as files in Amazon S3 rather than shown only in a dashboard.
- The task involves chargeback, showback, or detailed billing analysis across accounts or services.
- The service helps analyse spending, while AWS Budgets focuses on thresholds and alerts.
- Access to the data should be controlled because the report can expose detailed billing information.

## 📝 Quick Revision

> AWS Cost and Usage Reports provides detailed billing and usage data in files delivered to Amazon S3. Use it when you need granular cost analysis, chargeback, or downstream reporting rather than simple budget alerts. In practice, the customer controls access to the report and the main cost drivers are the AWS usage recorded in the report and any analytics tooling built on top of it.

## 🏷 Keywords

`billing report` • `usage data` • `cost allocation` • `Amazon S3 delivery` • `chargeback` • `showback` • `linked accounts` • `resource tags` • `cost analytics` • `billing export` • `AWS Organizations` • `detailed line items`
