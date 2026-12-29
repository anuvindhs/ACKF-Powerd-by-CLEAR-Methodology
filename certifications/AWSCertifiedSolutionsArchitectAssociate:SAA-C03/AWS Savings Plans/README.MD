# AWS Savings Plans

`AWS Savings Plans is a flexible pricing model that provides lower compute costs in exchange for a one- or three-year spend commitment. You commit to a specific hourly amount of eligible compute usage, and any matching usage is billed at discounted Savings Plans rates. It sits as an account- or organization-level billing construct that applies discounts to supported compute services on your bill, not a runtime or deployment service itself.`

## 🗂 Resource Category

Management and Governance • Compute

## 🧠 Exam Memory Hook

> **Think: Long-term, predictable compute spend + flexible instance and service choice = AWS Savings Plans**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the billing platform, metering system, and Savings Plans discount engine that evaluates usage against commitments. AWS maintains and patches the underlying infrastructure that records usage, applies rates, and produces the consolidated bill and cost and usage data. AWS is responsible for enforcing Savings Plans terms, calculating applicable discounts, and integrating this with payer accounts and AWS Cost Management tools.

**Customer responsibilities:** The customer decides whether to purchase a Savings Plan, the commitment amount, term length, and payment option based on workload forecasts. The customer is responsible for designing and operating workloads on services such as Amazon EC2, AWS Fargate, and AWS Lambda in a way that aligns actual usage with the committed spend. The customer monitors utilization, cost, and coverage, adjusts architecture if needed, and manages account structure and tagging for cost allocation and reporting.

**Patching responsibilities:** AWS patches the physical infrastructure, metering systems, and billing platform that support Savings Plans. There is no guest operating system or runtime to patch within Savings Plans itself because it is not a compute environment. For the compute services whose usage is discounted by Savings Plans, AWS patches the underlying infrastructure and managed service platforms, while the customer patches any guest operating systems, container images, runtimes, application libraries, and application code where applicable. The customer also maintains any automation or reporting that uses Savings Plans data for operational decision-making.

## 🎯 Commonly Used With

- Amazon EC2
- AWS Fargate
- AWS Lambda
- AWS Cost Explorer
- AWS Budgets

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS Account (payer)"]
    SP["AWS Savings Plans (billing construct)"]
    EC2["Amazon EC2 (instances)"]
    FARG["AWS Fargate (tasks)"]
    LAMBDA["AWS Lambda (functions)"]
    BILL["AWS Billing and Cost Management"]
    CE["AWS Cost Explorer"]

    A --> SP
    A --> EC2
    A --> FARG
    A --> LAMBDA
    EC2 --> BILL
    FARG --> BILL
    LAMBDA --> BILL
    SP --> BILL
    BILL --> CE
```

## 💡 Top 5 Features

- Applies discounted rates automatically to eligible EC2, Fargate, and Lambda usage up to the committed hourly spend, reducing manual optimization effort for long-running workloads.
- Supports commitment to a spend amount per hour rather than specific instance sizes, giving flexibility to change instance families, Regions, operating systems, and tenancies depending on the plan type.
- Integrates with consolidated billing so that Savings Plans purchased in a payer account can, when configured, apply to usage across linked accounts in the same organization.
- Provides utilization and coverage reporting through AWS Cost Management tools so customers can evaluate how much of their committed spend is being used.
- Offers multiple term lengths and payment options so customers can trade off between commitment duration, upfront payment, and potential discount level based on budget constraints.

## ✅ Top 5 Use Cases

- Steady-state production web applications on Amazon EC2 where long-term baseline compute demand makes on-demand pricing unnecessarily expensive.
- Containerized microservices running on AWS Fargate with relatively predictable aggregate compute usage over time, where flexibility across services is desirable.
- Event-driven back-end processing with AWS Lambda where total function compute usage is consistently above a known threshold, making a spend commitment viable.
- Multi-account environments under AWS Organizations where a central team purchases Savings Plans in the payer account to cover shared compute usage across business units.
- Migration projects that move from on-premises to AWS and then stabilize, where initial demand forecasts can justify committing to Savings Plans once baseline usage is understood.

## 🏗 Architecture Placement

AWS Savings Plans sits in the billing and cost management layer of an AWS environment and is not part of the runtime request path. It evaluates metered usage from supported compute services in each Region and account and applies discounts at the billing stage. Requests still flow to services like Amazon EC2, AWS Fargate, and AWS Lambda as normal, but their eligible usage is billed differently. Failure boundaries relate to the underlying compute services, while Savings Plans primarily affects cost rather than availability or performance.

## 🌍 5 Real-World Examples

- A financial services firm runs long-lived risk analysis workloads on EC2 and uses Savings Plans to align its predictable compute demand with a lower committed spend, improving budget predictability.
- A healthcare provider standardizes on containerized applications with AWS Fargate and uses Savings Plans to obtain discounts without locking into specific instance types, preserving architectural flexibility.
- A retail company with seasonal peaks uses Savings Plans to cover its baseline EC2 and Lambda usage year-round while handling spikes with additional on-demand usage, balancing cost and elasticity.
- A telecommunications provider operating multiple AWS accounts centralizes Savings Plans purchases in the payer account so that discounts apply across its shared platform teams and application teams.
- A SaaS vendor migrates core services to AWS, waits until baseline demand stabilizes, then buys Savings Plans to reduce ongoing compute costs while retaining the option to change instance families.

## 🎓 AWS Exam Clues

- Scenario mentions long-running or steady-state compute workloads on EC2, Fargate, or Lambda with known baseline usage and a desire to reduce cost without losing flexibility.
- Requirement emphasizes commitment to a dollar-per-hour spend rather than specific instance attributes, distinguishing Savings Plans from Reserved Instances that are more instance-specific.
- Design calls for discounts to apply across multiple linked accounts under a payer account while workloads may shift between Regions or instance families.
- Architecture needs the ability to change instance families or move to Fargate or Lambda over time without losing most of the committed discount benefits.
- Question contrasts short-term, spiky, unpredictable workloads (favoring On-Demand or Spot Instances) with predictable, long-term usage where Savings Plans becomes appropriate.

## 📝 Quick Revision

> AWS Savings Plans is a billing construct that provides discounted rates for eligible compute usage in exchange for a long-term spend commitment. Use it when you have reasonably predictable baseline usage on EC2, Fargate, or Lambda but want architectural flexibility across instance families and services. Consider commitment level, term, and organizational account structure because overcommitting or misaligning coverage can lead to unused commitment or unexpected on-demand charges.

## 🏷 Keywords

`Compute discount` • `Billing construct` • `Hourly spend commitment` • `Flexible pricing model` • `EC2 usage coverage` • `Fargate usage coverage` • `Lambda usage coverage` • `Consolidated billing` • `Cost optimization` • `Utilization reporting` • `Coverage reporting` • `Long-term commitment`
