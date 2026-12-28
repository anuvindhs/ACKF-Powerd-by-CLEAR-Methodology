# AWS Budgets

`AWS Budgets is a cost and usage monitoring service that lets you define budgets and get alerts when your spend or usage exceeds thresholds. It evaluates your AWS billing, cost, usage, savings plans, and Reserved Instances against configured limits. It typically sits alongside AWS Cost Explorer to help operations and finance teams control cloud spend across accounts and organizations.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Custom cost or usage thresholds + proactive alerts = AWS Budgets"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the AWS Budgets service, including the control plane, budget evaluation engine, integrations with AWS billing data, and alert delivery mechanisms. AWS secures and patches the underlying physical infrastructure, networks, service runtimes, and storage used to process and store budget configurations and related metadata. AWS manages the availability, scaling, and performance of the Budgets service within the AWS billing and management plane.

**Customer responsibilities:** The customer defines budget amounts, time periods, scopes (such as linked accounts, services, or tags), and alert thresholds based on business requirements. The customer configures notification channels such as email and Amazon SNS topics, manages IAM permissions controlling who can view or modify budgets, and decides which cost or usage dimensions to monitor. The customer remains responsible for interpreting alerts, adjusting budgets as the environment changes, and implementing any operational or governance responses to overspend, such as automation or manual actions.

**Patching responsibilities:** AWS is responsible for patching the physical infrastructure, operating systems, and service platform that run AWS Budgets. There is no customer-managed guest operating system or application runtime for this service, so customers do not perform OS-level or platform patching within AWS Budgets itself. Customers are responsible for maintaining and updating any external systems that consume Budgets alerts, such as custom applications, scripts, or automation triggered through Amazon SNS or other integrations.

## 🎯 Commonly Used With

- AWS Cost Explorer
- AWS Identity and Access Management
- AWS Organizations
- Amazon CloudWatch
- Amazon SNS

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Finance / Ops User"]
    C["AWS Cost Explorer"]
    B["AWS Budgets"]
    O["AWS Organizations (accounts)"]
    S["Amazon SNS (budget alerts)"]
    E["Email / Chat endpoints"]
    A["Automation Lambda / ticketing"]

    U --> C
    U --> B
    B --> O
    B --> S
    S --> E
    S --> A
```

## 💡 Top 5 Features

- Create cost, usage, savings plans, and Reserved Instance coverage or utilization budgets scoped to accounts, services, tags, or other dimensions to enforce spending guardrails.
- Configure threshold-based alerts that trigger when actual or forecasted cost or usage crosses defined percentages of a budget, enabling proactive response before large overruns occur.
- Integrate budgets with Amazon SNS topics so alerts can feed into automation, ticketing systems, or chat tools to drive operational workflows.
- Support budgets across multiple AWS accounts when used with AWS Organizations, allowing centralized cost control for multi-account environments.
- Provide historical and forecasted cost and usage evaluation using AWS billing data, helping teams understand trends relative to configured budgets.

## ✅ Top 5 Use Cases

- Controlling monthly cloud spend for a production environment by sending alerts to operations teams when actual or forecasted charges exceed a specified threshold.
- Enforcing cost governance in a multi-account landing zone by setting account-level budgets and routing alerts to a central cloud operations or finance email list.
- Monitoring data transfer or specific service usage (such as Amazon S3 or Amazon EC2) to detect unexpected increases that might indicate misconfigurations or workload changes.
- Tracking Savings Plans or Reserved Instance utilization and coverage budgets to identify when commitment usage drops below an acceptable level for cost optimization.
- Supporting project-based cost control by tagging project resources and creating tag-scoped budgets that notify project owners when their allocation is nearly consumed.

## 🏗 Architecture Placement

AWS Budgets runs in the AWS billing and management plane at the account or organization level and evaluates cost and usage data for that scope. Users, finance teams, or automation tools interact with it through the AWS Management Console, APIs, or SDKs. It commonly connects to AWS Organizations for multi-account coverage and Amazon SNS for delivering alerts into email, chat, or automation workflows. It does not sit in a VPC data path and does not process application traffic; instead, it observes billing data and triggers notifications based on configured thresholds.

## 🌍 5 Real-World Examples

- A retail company configures monthly cost budgets per environment and receives alerts via email when development account spend grows faster than expected, enabling early investigation.
- A healthcare provider sets budgets for each business unit using cost allocation tags and routes alerts to finance and unit managers, improving visibility into shared cloud costs.
- A media streaming platform tracks Savings Plans utilization budgets and sends SNS alerts to a FinOps channel when utilization drops, prompting review of commitment levels.
- A government agency configures annual budgets per project account and integrates budget alerts with a ticketing system to ensure overspend is reviewed and approved.
- An education technology company sets data transfer usage budgets to detect sudden spikes that may indicate configuration changes or unexpected user behaviour.

## 🎓 AWS Exam Clues

- Scenario mentions proactive alerts when actual or forecasted AWS spend exceeds defined thresholds for an account, service, or tag scope.
- Requirement states finance or operations teams need budget enforcement and notifications at organization or multi-account level rather than per-resource metrics.
- Question contrasts general cost analysis with automated alerts and asks for a way to notify or trigger actions when spending limits are approached or exceeded.
- Need to integrate cost overrun alerts with automation, chat tools, or ticketing systems using Amazon SNS as an event source.
- Design goal focuses on cost governance and guardrails, not real-time performance monitoring, distinguishing AWS Budgets from Amazon CloudWatch billing alarms.

## 📝 Quick Revision

> AWS Budgets lets you define cost, usage, and commitment budgets and get alerts when you approach or exceed them. Use it to enforce cost guardrails across accounts, services, or tagged workloads and to trigger notifications or automation via SNS. Consider how budgets are scoped (accounts, services, tags) and where alerts should be delivered when designing cost governance for multi-account environments.

## 🏷 Keywords

`cost budget` • `usage budget` • `forecasted spend` • `budget alerts` • `SNS notifications` • `multi-account budgets` • `Savings Plans budgets` • `Reserved Instance budgets` • `tag-scoped budgets` • `spend guardrails` • `billing data evaluation` • `cost governance`
