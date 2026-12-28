# AWS Auto Scaling

`AWS Auto Scaling is a service that monitors groups of supported AWS resources and adjusts their capacity to maintain desired performance. It uses scaling plans and policies to add or remove capacity based on metrics or schedules. It typically sits alongside compute and database services to keep capacity aligned with demand while controlling costs.`

## 🗂 Resource Category

Management and Governance • Compute

## 🧠 Exam Memory Hook

> **Think: "Automatic, policy-based scaling across multiple AWS resources = AWS Auto Scaling"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the AWS Auto Scaling control plane, APIs, consoles, and underlying infrastructure that host the scaling logic and monitoring integration. AWS maintains and patches the infrastructure and managed service platform that evaluates scaling policies and communicates desired capacity changes to integrated services such as Amazon EC2 Auto Scaling, Amazon DynamoDB, and Amazon Aurora. AWS ensures that the service integrates with supported metrics sources like Amazon CloudWatch according to service specifications.

**Customer responsibilities:** The customer designs and configures scaling plans, target metrics, and policies, including minimum, maximum, and desired capacity values for supported resources. The customer is responsible for correctly sizing instances or capacity units, defining schedules, setting safe scaling thresholds, and validating that scaling behaviour meets application performance and cost requirements. The customer must also configure IAM permissions, monitoring, alarms, and any application-level logic needed to operate reliably as capacity changes.

**Patching responsibilities:** AWS patches the physical infrastructure, network, and service platform that runs AWS Auto Scaling and its control plane logic. For the resources being scaled, responsibility depends on the underlying service: for Amazon EC2 Auto Scaling groups, AWS patches the hardware and hypervisor while the customer patches the guest operating systems, runtimes, libraries, and applications on EC2 instances; for managed services such as Amazon Aurora and Amazon DynamoDB, AWS patches the managed database platform while the customer manages schemas, queries, and data. AWS Auto Scaling itself does not patch target resources; it only instructs participating services to adjust capacity based on configured policies, and the customer remains responsible for patching at the resource and application layers.

## 🎯 Commonly Used With

- Amazon EC2 Auto Scaling
- Amazon EC2
- Amazon RDS
- Amazon DynamoDB
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Users"]
    WAF["AWS WAF (optional)"]
    CF["Amazon CloudFront"]
    ALB["Application Load Balancer"]
    ASG["Amazon EC2 Auto Scaling group"]
    EC2I["Amazon EC2 instances"]
    ASVC["AWS Auto Scaling (scaling plans)"]
    CW["Amazon CloudWatch (metrics)"]

    U --> CF
    CF --> WAF
    WAF --> ALB
    ALB --> EC2I
    EC2I --> ALB

    ASG --> EC2I
    ASVC --> ASG
    CW --> ASVC

    %% Explanation: Users access the application through CloudFront and ALB, traffic is served by EC2 instances in an Auto Scaling group, and AWS Auto Scaling uses CloudWatch metrics to adjust capacity via the Auto Scaling group.
```

## 💡 Top 5 Features

- Lets you create scaling plans that automatically adjust capacity for multiple resource types based on chosen metrics or predefined strategies.
- Supports target tracking policies that attempt to maintain a specific metric value, such as average CPU utilization, by adding or removing capacity.
- Integrates with services like Amazon EC2 Auto Scaling, Amazon DynamoDB, Amazon Aurora, and Spot Fleet to coordinate scaling of their capacity settings.
- Provides predictive and scheduled scaling options that can increase or decrease capacity ahead of known demand patterns when configured.
- Offers a centralized view and configuration of scaling policies so you can manage growth and shrinkage of related resources from one place.

## ✅ Top 5 Use Cases

- Keeping a web application responsive by automatically adjusting the size of an EC2 Auto Scaling group as user traffic increases or decreases.
- Scaling read and write capacity for a DynamoDB table during business hours while reducing capacity overnight to control costs, when configured with appropriate policies.
- Coordinating scaling for an application that uses both EC2 instances and a database so that the compute and data tiers grow and shrink in line with demand.
- Preparing for predictable demand spikes, such as marketing campaigns or seasonal events, by configuring scheduled or predictive scaling to add capacity beforehand.
- Maintaining performance targets like average CPU or request latency by using target tracking scaling policies that automatically adjust resource capacity around a chosen metric.

## 🏗 Architecture Placement

AWS Auto Scaling operates at the account and Region level as a management and governance layer that sits above supported services such as EC2 Auto Scaling, DynamoDB, and Aurora. It does not receive user traffic directly; instead, it consumes metrics (often from Amazon CloudWatch) and updates capacity settings on underlying resources. Those resources typically sit inside a VPC and serve requests from users, load balancers, or other AWS services. When configured, AWS Auto Scaling becomes the control point that keeps infrastructure capacity aligned with demand and performance goals.

## 🌍 5 Real-World Examples

- An online retailer uses AWS Auto Scaling to adjust EC2 Auto Scaling group sizes during daily traffic peaks so that customers experience consistent page load times without overprovisioning all day.
- A financial services firm configures AWS Auto Scaling to scale Aurora read replicas in response to reporting workloads, ensuring analysts can run end-of-day reports without slowing transactional systems.
- A healthcare appointment platform uses AWS Auto Scaling to automatically increase DynamoDB write capacity during morning booking surges and reduce it later, helping manage database costs.
- A media streaming provider uses AWS Auto Scaling with EC2 Auto Scaling to grow streaming server capacity during popular live events and shrink it afterward, balancing quality and spend.
- A logistics company configures AWS Auto Scaling to apply scheduled scaling for backend processing fleets so that batch jobs run on extra EC2 capacity during the night and scale down by morning.

## 🎓 AWS Exam Clues

- Requirement mentions automatically increasing or decreasing capacity of AWS resources based on utilization metrics or demand rather than fixed sizes.
- Scenario talks about coordinating scaling policies across multiple services like EC2 Auto Scaling groups, Aurora, or DynamoDB, not just one compute group.
- Question highlights reducing manual intervention in adjusting resource capacity while maintaining a performance target such as average CPU utilization or request count.
- Use case describes predictable traffic patterns where capacity should change on a schedule or ahead of known events instead of being static.
- Wording contrasts manual rightsizing or single-resource scaling with a centralized scaling plan service that optimizes and automates capacity adjustments across workloads.

## 📝 Quick Revision

> AWS Auto Scaling is a management service that automatically adjusts capacity of supported AWS resources using scaling plans and policies. Use it when you need resource capacity to follow demand, based on metrics or schedules, without constant manual changes. Costs are driven by the underlying resources that are scaled, so careful configuration of minimum and maximum capacity and scaling thresholds is important.

## 🏷 Keywords

`Scaling plans` • `Target tracking policy` • `Dynamic scaling` • `Scheduled scaling` • `Predictive scaling` • `EC2 Auto Scaling integration` • `DynamoDB scaling` • `Aurora scaling` • `Capacity management` • `Scaling policies` • `CloudWatch metrics` • `Automatic capacity adjustment`
