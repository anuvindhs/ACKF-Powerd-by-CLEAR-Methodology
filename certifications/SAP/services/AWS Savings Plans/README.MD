# AWS Savings Plans

`AWS Savings Plans is a flexible pricing model that offers discounted AWS compute usage in exchange for a committed hourly spend measured in USD per hour over a one- or three-year term. Savings Plans apply discounts automatically to eligible usage according to the plan type (for example Compute Savings Plans or EC2 Instance Savings Plans). It sits in the billing and cost-optimization layer and changes how eligible compute usage is billed across accounts when applicable.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Hourly spend commitment + flexible compute use = AWS Savings Plans"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the billing and savings-plan platform, including metering, discount calculation and application, purchase APIs and console, billing records, and the underlying service infrastructure and control plane. AWS secures and patches the underlying physical infrastructure and the managed service platform that implements Savings Plans. AWS is responsible for availability and maintenance of the billing systems that apply Savings Plans discounts.

**Customer responsibilities:** The customer configures which account or payer account purchases Savings Plans, selects plan type, term, and payment option, monitors utilization and coverage, applies cost allocation tags to usage, and enforces IAM controls for purchase and billing access. The customer secures access to billing and purchase operations through IAM, monitors financial and usage metrics, and integrates Savings Plans decisions into their cost governance processes.

**Patching responsibilities:** AWS patches and maintains the AWS-owned physical infrastructure and the managed Savings Plans platform. There is no guest operating system or managed runtime that the customer must patch for Savings Plans themselves; customers remain responsible for patching any compute resources they run (guest operating systems, runtimes, libraries, and applications) that generate the metered usage.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    EC2["Amazon EC2"]
    FARGATE["AWS Fargate"]
    LAMBDA["AWS Lambda"]
    BILL["AWS Billing and Metering"]
    SP["AWS Savings Plans"]
    EC2 --> BILL
    FARGATE --> BILL
    LAMBDA --> BILL
    BILL --> SP
```

## 💡 Top 5 Features

- Commitment model measured as a consistent USD-per-hour spend over a defined term to receive discounted billing for eligible usage.
- Two primary plan types (Compute Savings Plans and EC2 Instance Savings Plans) that trade flexibility for discount scope.
- Purchased plans are applied automatically to eligible metered usage across applicable services and accounts under consolidated billing when configured.
- Multiple payment options and term selections are available at purchase to match financial preferences and forecasting.
- Ability to purchase plans at the payer or account level so discounts can be applied across linked accounts in an organization when supported by the billing configuration.

## ✅ Top 5 Use Cases

- Optimising cost for steady-state or predictable compute spend where committing to an hourly spend reduces per-unit cost compared to on-demand pricing.
- Reducing costs for container workloads on AWS Fargate by using Compute Savings Plans that apply to Fargate usage.
- Lowering billing for serverless workloads where AWS Lambda usage is eligible under Compute Savings Plans.
- Centralised purchasing of commitments from a payer account to provide discounts across multiple linked member accounts in an AWS Organization.
- Selecting EC2 Instance Savings Plans when a workload requires consistent usage of particular instance families or regions to maximise discount applicability.

## 🏗 Architecture Placement

Savings Plans sit in the billing and metering layer of an AWS account and do not process application traffic. Metered usage records from compute services are evaluated by AWS billing systems and Discounts from Savings Plans are applied to eligible usage. Purchases are made at the account or payer account level and are reflected in billing records and cost reports; monitoring and governance tools query those billing records to report utilization and coverage.

## 🎯 Commonly Used With

```
- Amazon EC2
- AWS Fargate
- AWS Lambda
- AWS Cost Explorer
- AWS Budgets
```

## 🌍 5 Real-World Examples

- A financial services firm purchases Compute Savings Plans to reduce per-hour costs for a mix of EC2, Fargate, and Lambda workloads while preserving flexibility to change instance types.
- An e-commerce platform with long-running EC2-based product services uses EC2 Instance Savings Plans to target discounts to a specific instance family for predictable workloads.
- A media processing pipeline uses Compute Savings Plans to lower costs for batch render jobs that run across EC2 and Fargate over predictable time windows.
- A healthcare analytics team centralises Savings Plans purchases in the payer account to ensure discounts apply across multiple member accounts in the organisation for steady analytic clusters.
- A technology SaaS provider monitors Savings Plans utilization with AWS Cost Explorer and purchases additional commitments to cover sustained baseline compute consumption.

## 🎓 AWS Exam Clues

- Choose when the workload has predictable hourly spend and you can commit to a $/hour amount for one or three years.
- Select Compute Savings Plans for flexibility across instance families and services, or EC2 Instance Savings Plans when you need family/region-specific discounts.
- Consider organisation-level purchases when using consolidated billing to apply discounts across member accounts from a payer account.
- Monitor coverage and utilization metrics before buying because purchases are a financial commitment that affects future billing.
- Savings Plans are applied automatically to eligible metered usage; check which services and usage types are eligible for each plan type.

## 📝 Quick Revision

> AWS Savings Plans are a billing commitment model that provides discounted rates in exchange for a consistent USD-per-hour spend over one- or three-year terms. Use them when compute spend is predictable and plan type should match required flexibility; monitor utilization, coverage, and account-level purchases as key production considerations.

## 🏷 Keywords

`Savings Plans` • `Compute Savings Plans` • `EC2 Instance Savings Plans` • `Commitment` • `USD-per-hour` • `Term length` • `Payment options` • `Utilization` • `Coverage` • `Consolidated Billing` • `Cost Explorer` • `Eligible usage`
