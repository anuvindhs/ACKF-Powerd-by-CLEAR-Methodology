# AWS Cost Explorer

`AWS Cost Explorer is a cost analysis and visualization service that helps you review AWS spend over time. It shows usage and cost data in reports so you can understand where charges come from and how they change. It normally sits in the billing and cost management part of an AWS account.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Need to analyze past AWS spend and usage trends = AWS Cost Explorer"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Cost Explorer service, its backend reporting platform, and the billing data processing that feeds cost and usage views. AWS secures the service infrastructure and patches the underlying AWS-managed components that support the service. AWS also maintains the console and APIs that present billing and usage analysis.

**Customer responsibilities:** The customer configures access permissions, selects time ranges, filters, linked accounts, cost allocation tags, and the dimensions used for analysis. The customer reviews the reports, interprets spending trends, and acts on the insights by changing workloads, tagging strategy, or budgets. The customer remains responsible for securing their AWS account, managing identity permissions, and using the findings to control spend.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed service platform that runs Cost Explorer. There is no customer-managed guest operating system, runtime, libraries, or application code for this service, so customer patching does not apply. The customer may need to patch their own applications and resources after using Cost Explorer insights, but that patching is outside the service itself.

## 🎯 Commonly Used With

- AWS Budgets
- AWS Billing and Cost Management
- AWS Cost and Usage Report
- AWS Organizations
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS Accounts"]
    T["Usage and cost data"]
    C["AWS Cost Explorer"]
    R["Cost reports and graphs"]
    U["Finance or operations team"]
    A --> T
    T --> C
    C --> R
    U --> R
```

## 💡 Top 5 Features

- Shows historical AWS cost and usage trends in charts and tables.
- Lets you filter spend by account, service, region, tag, or other supported dimensions.
- Supports cost allocation tag analysis so spend can be grouped by business meaning.
- Provides grouped views that help identify which services or accounts drive charges.
- Offers a console and API for reviewing billing data programmatically.

## ✅ Top 5 Use Cases

- A finance team reviews month-over-month AWS spend to understand which accounts and services are driving charges.
- An operations team checks cost trends after a migration to see whether new resources changed the billing profile.
- A project manager groups spend by tags to track cloud costs against internal projects or departments.
- A cloud administrator compares regions and services to find unexpected cost growth in an environment.
- A business analyst reviews historical spend to support forecasting and budgeting decisions.

## 🏗 Architecture Placement

AWS Cost Explorer sits at the billing and cost management layer of an AWS account and is accessed by people rather than application traffic. It reads cost and usage data that AWS already records for your account and presents it through reports, filters, and graphs. It commonly connects conceptually to AWS Organizations, tags, and billing data sources, but it does not sit in the data path of application requests.

## 🌍 5 Real-World Examples

- A retail finance team uses Cost Explorer to review spend by linked account after several new storefront applications are launched.
- A healthcare organisation checks monthly cost trends for development and test accounts to identify unused capacity that still generates charges.
- A telecommunications operations team filters costs by region to understand which deployed environments are contributing to higher bills.
- A university cloud team reviews tag-based spend reports to allocate shared AWS costs to departments and research projects.
- A software company uses historical cost analysis to support budgeting before adding new workloads to AWS.

## 🎓 AWS Exam Clues

- The question asks to analyze past AWS spend or usage trends rather than set a budget alert.
- The need is to identify which services, accounts, or tags are generating charges.
- The user wants charts or reports for billing analysis instead of automatic notifications.
- The scenario involves understanding cost patterns over time, not enforcing spending limits.
- The best fit is a billing visibility tool, not a compute, storage, or security service.

## 📝 Quick Revision

> AWS Cost Explorer is used to analyze historical AWS cost and usage data with filters, charts, and grouped views. Use it when you need to understand what is driving spend across accounts, services, regions, or tags. AWS manages the reporting platform, while the customer manages access, tagging, and the actions taken from the analysis.

## 🏷 Keywords

`billing analysis` • `cost trends` • `usage reports` • `spend visibility` • `cost allocation tags` • `linked accounts` • `cost dimensions` • `historical spend` • `billing dashboard` • `forecasting support` • `AWS Billing and Cost Management` • `cost optimization`
