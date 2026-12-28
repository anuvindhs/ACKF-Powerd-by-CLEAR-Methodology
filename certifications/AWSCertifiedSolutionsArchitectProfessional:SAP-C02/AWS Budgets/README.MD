# AWS Budgets

`AWS Budgets lets customers create budgets for cost, usage, and reserved instance or savings plan utilization, and receive alerts when thresholds are approached or exceeded. It operates from the AWS billing and cost management plane using account and aggregated organization data to evaluate actual and forecasted spend. It normally sits alongside Cost Explorer and the Cost and Usage Report to provide threshold-based notifications and optional automated responses through supported integrations.`

## 🗂 Resource Category

Management and Governance • Business Applications

## 🧠 Exam Memory Hook

> **Think: "Cost thresholds + account or organization alerts = AWS Budgets"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the underlying Budgets control plane, APIs, console, data processing pipeline for budget calculations, storage of budget configuration, and the integration points with billing and cost data; AWS secures and patches the service platform and the physical infrastructure that runs it.

**Customer responsibilities:** The customer configures budgets, thresholds, notification channels, filters (accounts, services, tags, regions), and permissions; the customer is responsible for granting IAM permissions for budget actions and for monitoring, responding to alerts, and any remediation workflows they implement.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and the managed Budgets service platform; hypervisor maintenance is AWS responsibility; there is no guest operating system or managed runtime the customer must patch for AWS Budgets itself; customers must patch and maintain any external automation, scripts, or applications they run that consume budget alerts or enact remediation.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    PAYER["Payer account"]
    ORG["AWS Organizations"]
    CUR["AWS Cost and Usage Report"]
    BUDGETS["AWS Budgets"]
    SNS["Amazon SNS (notifications)"]
    MEMBER["Member account"]
    PAYER --> CUR
    ORG --> BUDGETS
    CUR --> BUDGETS
    MEMBER --> BUDGETS
    BUDGETS --> SNS
```

## 💡 Top 5 Features

- Create budgets for cost, usage, and reservation/savings-plan utilization with threshold conditions.
- Send alerts via email or Amazon SNS when actual or forecasted values cross budget thresholds.
- Support filters by linked accounts, services, tags, and regions for targeted budgets.
- Provide actual-versus-forecast visibility so budgets can evaluate both current and projected spend.
- Define budget actions to trigger automated responses through supported integrations when thresholds are met.

## ✅ Top 5 Use Cases

- Notify account owners when a monthly or daily spend forecast exceeds a predefined threshold to trigger investigation.
- Create organization-level budgets to track aggregated spend across multiple accounts and notify finance teams.
- Monitor reserved instance or savings plan utilization and trigger actions or alerts when coverage targets fall below thresholds.
- Apply filters by tag or service to allocate cloud cost responsibility to teams and receive team-specific alerts.
- Use budget actions with notifications and automated workflows to limit provisioning or start approval processes when spend thresholds are breached.

## 🏗 Architecture Placement

AWS Budgets sits in the billing and cost management layer and consumes cost and usage data from the account payer, the Cost and Usage Report, and cost APIs; it receives data at the account or organization level and sends notifications to configured channels such as Amazon SNS or email. It does not run inside a VPC and is accessed via the AWS Management Console, APIs, or SDKs. Depending on configuration, budgets can evaluate single-account or consolidated organization data and integrate with downstream automation or ticketing systems.

## 🎯 Commonly Used With

```
- AWS Cost Explorer
- AWS Cost and Usage Report
- AWS Organizations
- Amazon SNS
- AWS Identity and Access Management
```

## 🌍 5 Real-World Examples

- A retail finance team defines monthly budgets per account and receives alerts when forecasted spend exceeds the plan to start a cost review process.
- A media company sets daily campaign budgets for analytics workloads and triggers notifications to operations when a campaign’s compute costs spike unexpectedly.
- A healthcare organization establishes organization-level budgets to track consolidated spend across business units and notify procurement and finance.
- A technology platform team monitors reserved instance utilization with budgets and alerts to plan capacity and purchasing decisions.
- A government project uses tags and filtered budgets to notify project managers when cloud expenses allocated to a specific program approach predefined limits.

## 🎓 AWS Exam Clues

- Choose AWS Budgets when the requirement is threshold-based alerts for cost, usage, or reservation utilization at account or organization level.
- Consider whether you need simple notifications or automated responses, since budget actions require additional configuration and permissions.
- Use budgets with Cost and Usage Report or Cost Explorer when the question involves forecasting or comparing actual versus projected spend.
- Remember budgets operate from the billing plane and are configured per-account or across an organization depending on AWS Organizations setup.
- If the exam scenario requires filtering by tags, services, or linked accounts for chargeback, AWS Budgets supports those filters.

## 📝 Quick Revision

> AWS Budgets creates cost, usage, and reservation/savings-plan budgets and issues alerts or triggers actions when thresholds are crossed. Use it for threshold-based monitoring across accounts or organizations, and consider notification channels, permissions, and integration points for automated remediation or workflows.

## 🏷 Keywords

`budgets` • `alerts` • `budget actions` • `cost forecasts` • `usage budgets` • `reservation utilization` • `filters by tags` • `linked accounts` • `AWS Organizations` • `Cost and Usage Report` • `Amazon SNS` • `cost allocation`
