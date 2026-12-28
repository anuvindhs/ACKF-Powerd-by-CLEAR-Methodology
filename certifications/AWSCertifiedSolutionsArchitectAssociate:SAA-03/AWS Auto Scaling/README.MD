# AWS Auto Scaling

`AWS Auto Scaling provides a central place to create scaling strategies for multiple AWS resources based on metrics and target utilization. It can create scaling plans that adjust capacity for services such as Amazon EC2 Auto Scaling groups, Amazon DynamoDB, and Amazon Aurora replicas. It fits into architectures that need automatic right-sizing of capacity as load changes over time.`

## 🗂 Resource Category

Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Policy-based scaling across multiple AWS services from one place = AWS Auto Scaling"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the AWS Auto Scaling control plane, APIs, consoles, and the underlying infrastructure that stores and evaluates scaling plans. AWS maintains and patches the service platform that runs scaling policies and integrates with monitored services such as EC2 Auto Scaling groups and DynamoDB. AWS is responsible for the physical infrastructure, networking, and service software that performs scaling actions when configured by the customer.

**Customer responsibilities:** The customer designs and configures scaling strategies, choosing which resources to include in scaling plans and what target metrics (such as utilization) to maintain. The customer defines minimum and maximum capacity, cooldown and warm-up behavior on integrated services, IAM permissions, and any CloudWatch alarms used for scaling. The customer must secure access to scaling configurations, test scaling behavior, monitor application health and performance, and adjust policies as business needs change.

**Patching responsibilities:** AWS patches the physical infrastructure, networking components, and the AWS Auto Scaling service software and control plane. For resources that are scaled, such as EC2 instances in Auto Scaling groups or DynamoDB tables, AWS patches only the managed service platform layers that are part of those underlying services according to their shared responsibility models. The customer remains responsible for patching guest operating systems, runtimes, libraries, and applications on scaled compute resources and for updating schema, configuration, and application-level behavior on managed data services that are scaled by AWS Auto Scaling.

## 🎯 Commonly Used With

- Amazon EC2 Auto Scaling
- Amazon CloudWatch
- AWS Identity and Access Management
- Amazon DynamoDB
- Amazon Aurora

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["End users"]
    LB["Application Load Balancer"]
    ASG["Amazon EC2 Auto Scaling group"]
    EC2["Amazon EC2 instances"]
    CW["Amazon CloudWatch metrics"]
    AAS["AWS Auto Scaling (scaling plans)"]
    DB["Amazon DynamoDB"]

    U --> LB
    LB --> ASG
    ASG --> EC2
    EC2 --> DB

    EC2 --> CW
    DB --> CW
    CW --> AAS
    AAS --> ASG
    AAS --> DB
```

## 💡 Top 5 Features

- Scaling plans that coordinate scaling policies for multiple AWS resources from a single configuration to keep overall utilization near a target.
- Target tracking policies that adjust capacity automatically based on metrics such as average CPU or request count to handle variable workloads.
- Support for scheduled scaling so capacity can be increased or reduced at known peak or off-peak times to match predictable demand.
- Integration with metrics from Amazon CloudWatch so scaling decisions can be driven by observed performance and load patterns.
- Centralized view and configuration of scaling behavior across supported services, reducing manual tuning of individual scaling policies.

## ✅ Top 5 Use Cases

- Handling variable web traffic by automatically increasing and decreasing EC2 Auto Scaling group capacity to keep response times within acceptable bounds.
- Right-sizing read replicas and table capacity for a data access layer so that database and cache tiers scale with application demand without constant manual changes.
- Preparing for predictable peaks, such as nightly batch processing or business-hour spikes, by scheduling capacity changes ahead of time.
- Coordinating scaling of application servers and backend stores so that increases in front-end capacity are matched with appropriate backend throughput.
- Implementing cost-aware scaling strategies that keep utilization targets high enough to avoid overprovisioning while still meeting performance requirements.

## 🏗 Architecture Placement

AWS Auto Scaling sits at the management and control-plane layer of your AWS architecture, attached to supported resources like EC2 Auto Scaling groups and databases. It receives metrics from Amazon CloudWatch or service-level utilization indicators and then issues scaling actions to those underlying resources. Applications and users do not talk to AWS Auto Scaling directly; they interact with the scaled resources such as EC2 instances or data stores. It is regional, and its impact depends on which resources in that region are included in scaling plans and policies.

## 🌍 5 Real-World Examples

- A retail platform configures AWS Auto Scaling to scale EC2 Auto Scaling groups and DynamoDB tables during seasonal traffic peaks, reducing manual capacity planning effort.
- A media streaming service uses AWS Auto Scaling target tracking so transcoding worker fleets grow during content ingestion surges and shrink afterwards, keeping processing times predictable.
- A financial reporting system applies scheduled scaling with AWS Auto Scaling for its analytics cluster to increase capacity before market close and reduce it overnight, aligning with processing windows.
- A healthcare appointment portal coordinates scaling of web servers and backend data capacity through AWS Auto Scaling so that peak booking periods are handled without persistent overprovisioning.
- An education platform uses AWS Auto Scaling to manage capacity for exam-week load across application servers and supporting data stores, helping maintain performance during short-lived spikes.

## 🎓 AWS Exam Clues

- Scenario mentions a single service to define and manage scaling strategies for multiple AWS resources rather than configuring each service individually.
- Requirement focuses on maintaining a target utilization or metric level across a fleet without manually adjusting min and max capacity values over time.
- Workload description includes both variable and predictable demand, with a desire to combine target tracking and scheduled scaling for cost control.
- Question differentiates between defining scaling plans for existing Auto Scaling groups and databases versus just creating a scaling group for EC2 instances, pointing to AWS Auto Scaling for the former.
- Emphasis on management-plane configuration of scaling behavior, while the actual traffic and data flow stays on EC2, load balancers, or databases that are being scaled.

## 📝 Quick Revision

> AWS Auto Scaling centrally manages scaling plans and policies for supported AWS resources based on utilization and schedules. Use it when you need consistent, automated scaling behavior across multiple services without configuring each one separately. Consider how your metrics, minimum and maximum capacity, and scheduling choices affect resilience and running costs.

## 🏷 Keywords

`Scaling plans` • `Target tracking` • `Scheduled scaling` • `Dynamic scaling` • `Control plane` • `Utilization target` • `Scaling policies` • `Multi-service scaling` • `CloudWatch metrics` • `EC2 Auto Scaling integration` • `DynamoDB scaling` • `Aurora capacity coordination`
