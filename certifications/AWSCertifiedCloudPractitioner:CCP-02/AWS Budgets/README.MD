# AWS Budgets

`AWS Budgets lets you set custom cost, usage, reservation, and Savings Plans budgets and compare actual or forecasted spend against those targets. It fits in the billing and governance part of an AWS account so teams can watch spend and receive alerts when thresholds are approached or crossed. It can also be used for usage-based tracking, not just monthly cost control.`

## 🗂 Resource Category

Management and Governance • Business Applications

## 🧠 Exam Memory Hook

> **Think: "Set a spending threshold + get alerts = AWS Budgets"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates the Budgets service control plane, stores the budget configuration and alerting logic, and maintains the underlying service infrastructure. AWS secures and patches the AWS-managed platform that delivers the service and handles the notification workflow when configured to send alerts through supported channels. AWS is not responsible for customer account decisions, budget targets, or the business interpretation of spend.

**Customer responsibilities:** The customer creates and edits budgets, chooses cost or usage filters, configures alert thresholds, and decides who receives notifications. The customer must monitor the alerts, investigate variances, manage linked accounts or tagging strategy as needed, and control access through IAM. The customer also remains responsible for the workloads and purchasing choices that generate the charges being monitored.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed Budgets service platform. There is no customer-managed guest operating system, runtime, libraries, dependencies, or application code inside AWS Budgets to patch. The customer may need to patch or update the separate applications, scripts, or automation they use alongside Budgets, but those are outside the service itself.

## 🎯 Commonly Used With

- AWS Cost Explorer
- AWS Organizations
- AWS Identity and Access Management
- Amazon SNS
- AWS Cost and Usage Reports

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["AWS accounts and workloads"] --> B["AWS Cost and Usage data"]
    B --> C["AWS Budgets"]
    C --> D["Amazon SNS"]
    C --> E["Billing and finance teams"]
    C --> F["AWS Organizations"]
    C --> G["AWS Cost Explorer"]
```

## 💡 Top 5 Features

- Creates budgets for cost, usage, Savings Plans, or Reserved Instances so you can track a financial target or consumption target.
- Compares actual spend against configured budget amounts so teams can see variance early.
- Sends alerts when actual or forecasted values cross thresholds so people can review spend before month end.
- Supports budget filters such as linked accounts, services, tags, or cost categories for targeted tracking.
- Provides budget actions when configured so you can help enforce governance around spend controls.

## ✅ Top 5 Use Cases

- Track monthly cloud spend for a project team and alert finance when costs move beyond the approved plan.
- Monitor usage of a specific service, such as data transfer or compute hours, when a business wants consumption visibility instead of only dollar spend.
- Set alerts for Reserved Instance or Savings Plans coverage so procurement teams can review commitment gaps.
- Watch spend by department or application using tags or cost categories so chargeback or showback processes have clearer data.
- Notify stakeholders when forecasted spend is likely to exceed the approved budget so corrective action can be taken earlier.

## 🏗 Architecture Placement

AWS Budgets sits at the account, linked-account, or organization governance layer and reads billing data from AWS cost and usage reporting sources. Budget alerts can send notifications to Amazon SNS, which can then fan out to email or automation targets, while teams review the results in billing and finance workflows. It does not sit in the request path of an application; it sits beside the workload as a cost-control and monitoring service.

## 🌍 5 Real-World Examples

- A retail team sets a monthly budget for an analytics account and gets alerted when forecasted spend starts to exceed the plan.
- A financial services organisation tracks spend by business unit tags so finance can review chargeback numbers before invoices are issued.
- A healthcare platform monitors usage-based budgets for a migration project to avoid unexpected cloud charges during testing.
- A media company watches data transfer costs for content delivery workloads and receives notifications when spend trends change.
- A university IT department sets budgets for multiple departments and uses alerts to support internal approval workflows.

## 🎓 AWS Exam Clues

- The question is about thresholds, alerts, or forecasts for spending rather than analysing historic cost trends only.
- The requirement mentions notifying people when spend is expected to exceed a target budget.
- The scenario includes cost control by account, tag, service, or cost category.
- The service needed is for financial guardrails, not for viewing detailed line-item cost history alone.
- The clue points to billing governance and alerting, often alongside SNS or Organizations.

## 📝 Quick Revision

> AWS Budgets is used to set cost or usage targets and receive alerts when actual or forecasted spend crosses a threshold. Use it when you need budget control for a project, team, account, or organization rather than just historical cost analysis. Remember that the customer configures the budget and notifications, while AWS operates the service platform.

## 🏷 Keywords

`budget alerts` • `cost thresholds` • `forecasted spend` • `usage budget` • `Savings Plans` • `Reserved Instances` • `cost categories` • `linked accounts` • `billing governance` • `Amazon SNS` • `AWS Organizations` • `chargeback`
