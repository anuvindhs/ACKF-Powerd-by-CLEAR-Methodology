# AWS Auto Scaling

`AWS Auto Scaling is a managed service that automates and coordinates scaling of supported AWS resources by creating scaling plans and applying scaling actions. It operates by using scaling plans, policies, and CloudWatch metrics or schedules to adjust capacity for resource-specific scaling targets. It fits in the management/control plane and invokes each resource's native scaling APIs (for example EC2 Auto Scaling groups, Amazon ECS services, Amazon DynamoDB, and Amazon Aurora).`

## 🗂 Resource Category

Management and Governance • Compute

## 🧠 Exam Memory Hook

> **Think: "Multi-resource scaling plan + target/scheduled rules = AWS Auto Scaling"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Auto Scaling control plane, APIs, scaling orchestration, service availability, and the underlying AWS infrastructure that runs the service, and applies patches and updates to the service platform and AWS-owned infrastructure.

**Customer responsibilities:** The customer configures scaling plans, policies (target tracking, step, or scheduled actions), CloudWatch metrics or alarms, IAM permissions that allow scaling actions, and resource-level configurations such as EC2 launch templates, ECS task definitions, or DynamoDB settings; the customer also monitors scaling activity and validates scaling behaviour.

**Patching responsibilities:** AWS patches the physical infrastructure and the Auto Scaling service platform; for EC2-hosted workloads the customer patches guest operating systems, application runtimes, libraries, and applications; for fully managed services (for example Amazon DynamoDB or Amazon Aurora) AWS patches the managed service platform while the customer remains responsible for application-level code and configuration.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Internet users"]
    ALB["Application Load Balancer"]
    ASG["Amazon EC2 Auto Scaling group"]
    EC2["Amazon EC2 instances"]
    AWSAS["AWS Auto Scaling"]
    CW["Amazon CloudWatch"]
    U --> ALB
    ALB --> ASG
    ASG --> EC2
    CW --> AWSAS
    AWSAS --> ASG
```

## 💡 Top 5 Features

- Centralized scaling plans that coordinate scaling across multiple supported resource types.
- Support for target-tracking, step-based, and scheduled scaling policies applied through scaling plans.
- Integration with Amazon CloudWatch metrics and alarms to trigger scaling actions.
- Ability to manage scaling for resource-specific targets such as EC2 Auto Scaling groups, ECS services, DynamoDB capacity, and Aurora replicas.
- Provides a single place to define scaling behaviour and apply it consistently across supported resources.

## ✅ Top 5 Use Cases

- Maintain application capacity during traffic spikes by automatically adjusting EC2 Auto Scaling group size based on CloudWatch metrics.
- Execute scheduled scaling for predictable events (for example business hours or planned campaigns) to align capacity with demand.
- Coordinate scaling across container services and underlying compute to maintain target utilization for microservices running on Amazon ECS.
- Automatically scale DynamoDB read/write capacity units in response to workload patterns to avoid manual capacity changes.
- Apply a consistent scaling plan during deployment rollouts to ensure dependent resources scale together and reduce manual coordination.

## 🏗 Architecture Placement

AWS Auto Scaling sits in the account-level control plane and coordinates scaling actions for supported regional resources; it receives metrics or schedules (commonly via Amazon CloudWatch) and invokes each target resource's native scaling API to increase or decrease capacity. Depending on configuration, scaling plans can affect EC2 Auto Scaling groups, container services, and managed database read-replica capacity in the same region. It does not replace resource-specific configuration such as launch templates or task definitions, which remain in the resource's domain.

## 🎯 Commonly Used With

```
- Amazon EC2
- Amazon EC2 Auto Scaling
- Amazon CloudWatch
- Amazon ECS
- Amazon DynamoDB
```

## 🌍 5 Real-World Examples

- A retail website uses AWS Auto Scaling with scheduled actions and CloudWatch metrics to scale EC2 Auto Scaling groups before and during flash sales to maintain request throughput.
- A media processing pipeline coordinates scaling of ECS services and worker EC2 instances via scaling plans to handle peak ingest and encoding periods.
- A financial reporting platform uses target-tracking policies to scale read replicas in an Aurora cluster during end-of-day reporting windows to maintain query capacity.
- A healthcare appointment system applies scheduled and dynamic scaling to web and application tiers so capacity aligns with office hours and booking peaks.
- A logistics company automatically scales DynamoDB capacity and EC2 worker fleets through a single scaling plan to handle batch processing and routing updates.

## 🎓 AWS Exam Clues

- Choose when a centralized scaling plan is required to coordinate scaling across multiple supported resource types.
- Target tracking policies are appropriate when you want to maintain a specific metric target (for example CPU or request count).
- Use scheduled actions when load is predictable and you can plan capacity changes ahead of time.
- Differentiate AWS Auto Scaling (scaling plans) from resource-native scaling features when exam questions ask about centralized management versus resource-level configuration.
- Ensure IAM permissions and CloudWatch alarms are configured correctly because scaling actions require authorized access and reliable metrics.

## 📝 Quick Revision

> AWS Auto Scaling centralizes scaling plans and applies policies to supported AWS resources using target tracking, step scaling, or scheduled actions. Use it when you need coordinated, repeatable scaling across resource types and ensure IAM, CloudWatch metrics, and resource-level configurations are correct and tested.

## 🏷 Keywords

`scaling plan` • `target tracking` • `scheduled actions` • `step scaling` • `CloudWatch metrics` • `scaling policy` • `resource-level scaling` • `EC2 Auto Scaling group` • `ECS service scaling` • `DynamoDB autoscaling` • `IAM scaling permissions` • `scaling cooldown`
