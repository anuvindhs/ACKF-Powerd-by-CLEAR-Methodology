# Amazon EC2 Auto Scaling

`Amazon EC2 Auto Scaling automatically adjusts the number of Amazon EC2 instances in groups based on configurable scaling policies and health checks. It helps match compute capacity to demand while supporting high availability across Availability Zones. It integrates with monitoring and load balancing services to add, replace, or remove instances as conditions change.`

## 🗂 Resource Category

Compute • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Dynamic EC2 fleet size + health-based replacement = Amazon EC2 Auto Scaling"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying physical infrastructure, networking, and hypervisor for Amazon EC2 instances managed by Auto Scaling groups. AWS runs and maintains the Amazon EC2 Auto Scaling control plane, including scaling logic execution, health check processing, lifecycle hook orchestration, and integration points with supported services. AWS patches and maintains the infrastructure and managed components that deliver the EC2 and Auto Scaling APIs, but not the guest operating systems or customer applications on the instances.

**Customer responsibilities:** The customer designs Auto Scaling groups, including VPC and subnet selection, instance types, Amazon Machine Images, capacity limits, scaling policies, and health check configuration. The customer secures and patches the guest operating systems, installed software, runtimes, and applications on EC2 instances, and manages IAM roles, security groups, and network access controls. The customer monitors application-level health, configures alarms and metrics in integrated services, and maintains any automation triggered by lifecycle hooks or instance state changes.

**Patching responsibilities:** AWS patches the physical servers, networking, storage, and hypervisor layers that run EC2 instances participating in Auto Scaling groups, as well as the managed Auto Scaling service components. The customer patches the guest operating systems, container runtimes, language runtimes, agents, libraries, and application code on the EC2 instances launched by the Auto Scaling groups. There is no managed runtime layer specific to EC2 Auto Scaling; patching scope follows normal EC2 responsibilities, while AWS continues to maintain the scaling control plane itself.

## 🎯 Commonly Used With

- Amazon EC2
- Elastic Load Balancing
- Amazon CloudWatch
- AWS Identity and Access Management
- Amazon VPC

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User"]
    I["Internet"]
    ALB["Application Load Balancer"]
    ASG["Auto Scaling group"]
    EC2A["Amazon EC2 instance (AZ A)"]
    EC2B["Amazon EC2 instance (AZ B)"]
    CW["Amazon CloudWatch (metrics and alarms)"]
    IAM["AWS IAM (roles and policies)"]
    VPC["Amazon VPC (subnets across AZs)"]

    U --> I
    I --> ALB
    ALB --> EC2A
    ALB --> EC2B

    ASG --> EC2A
    ASG --> EC2B
    ASG --> VPC

    CW --> ASG
    ASG --> CW
    IAM --> ASG

    subgraph "Region"
        VPC
        ALB
        EC2A
        EC2B
        ASG
        CW
        IAM
    end
```

## 💡 Top 5 Features

- Supports target tracking scaling policies that adjust instance count to keep a chosen metric, such as average CPU utilization, near a specified target value.
- Provides health checks and automatic instance replacement to help maintain the desired capacity when instances fail or become unhealthy.
- Integrates with load balancers so that new instances are registered and unhealthy ones are deregistered as the group scales.
- Offers scheduled scaling actions to change capacity at predictable times based on known usage patterns such as business hours.
- Supports lifecycle hooks so you can run custom actions, such as configuration steps or draining connections, as instances launch or terminate.

## ✅ Top 5 Use Cases

- Web applications with variable traffic that need EC2 capacity to grow during peak demand and reduce during quiet periods to control cost.
- Stateless API backends behind an Application Load Balancer that must maintain availability across multiple Availability Zones when instances fail.
- Batch or queue-driven workloads that require scaling the number of worker EC2 instances based on metrics such as queue depth or custom CloudWatch metrics.
- Enterprise applications that follow predictable daily or weekly load patterns and benefit from scheduled scaling to pre-warm capacity.
- Highly available internal services in a VPC that need automatic replacement of failed EC2 instances without manual intervention by operations teams.

## 🏗 Architecture Placement

Amazon EC2 Auto Scaling operates at the compute layer within a VPC, managing collections of EC2 instances called Auto Scaling groups across one or more Availability Zones in a region. It receives metric and alarm signals from monitoring services and may also use health checks from load balancers or EC2 status checks. It typically launches instances into specific subnets where they register with load balancers or other application components. It does not receive end-user traffic directly but determines when EC2 instances that handle that traffic are created or removed.

## 🌍 5 Real-World Examples

- An online retail platform runs its web and API tiers in Auto Scaling groups so that traffic spikes during sales events are handled without manually adding EC2 instances.
- A media streaming provider uses Auto Scaling groups for its transcoding workers, increasing EC2 capacity when encoding queues grow and reducing it when queues are drained.
- A financial services analytics team runs reporting workloads on EC2 Auto Scaling groups that scale out for heavy month-end processing and scale in afterward to minimize idle capacity.
- A healthcare application backend runs across multiple Availability Zones using an Auto Scaling group so failed instances are automatically replaced to support uptime requirements.
- A technology company hosts internal CI build agents on EC2 Auto Scaling groups, scaling the number of builders based on build queue length to reduce developer waiting time.

## 🎓 AWS Exam Clues

- Requirement to automatically adjust the number of EC2 instances based on CloudWatch metrics or custom load indicators points to Amazon EC2 Auto Scaling.
- Scenarios mentioning maintaining a desired number of EC2 instances across multiple Availability Zones and replacing unhealthy instances align with Auto Scaling groups.
- If the question focuses on scaling EC2 fleets rather than container tasks or serverless functions, Amazon EC2 Auto Scaling is preferred over AWS Fargate or AWS Lambda.
- Requirements for scheduled capacity changes for EC2-based workloads at predictable times are a common fit for EC2 Auto Scaling scheduled actions.
- Mention of lifecycle hooks to run custom scripts or integration steps during instance launch or termination is specific to Amazon EC2 Auto Scaling behavior.

## 📝 Quick Revision

> Amazon EC2 Auto Scaling manages groups of EC2 instances, adding, replacing, or removing instances based on demand and health checks. Use it when you need EC2-based workloads to scale automatically and maintain availability across Availability Zones. Consider how scaling policies, health check sources, and lifecycle hooks affect resilience, startup time, and cost from over- or under-provisioning capacity.

## 🏷 Keywords

`Auto Scaling group` • `Desired capacity` • `Minimum capacity` • `Maximum capacity` • `Target tracking policy` • `Step scaling policy` • `Scheduled scaling` • `Health checks` • `Lifecycle hooks` • `Launch template` • `Multi-AZ capacity` • `Elastic Load Balancing`
