# Amazon EC2

`Amazon EC2 provides virtual servers that you can launch, stop, resize, and terminate on demand in your AWS account. You choose the instance type, operating system, storage, and networking to match your workload. It typically runs application servers, batch jobs, and back-end services inside a VPC.`

## 🗂 Resource Category

Compute

## 🧠 Exam Memory Hook

> **Think: "Virtual server + full control of the operating system = Amazon EC2"**

---

## 📖 Ownership

**Classification:** User Managed Service

**AWS responsibilities:** AWS operates, secures, and patches the underlying physical data center facilities, networking hardware, storage systems, and server hosts that run EC2 instances. AWS manages and patches the EC2 hypervisor layer, instance lifecycle APIs, and the control plane that provisions and monitors instances. AWS is responsible for the security of the cloud infrastructure providing compute capacity and for protecting the boundaries between tenants at the virtualization layer.

**Customer responsibilities:** The customer selects AMIs, configures and hardens the guest operating system, and is responsible for all installed software, runtimes, agents, and applications on the instance. The customer designs security groups, network ACLs, IAM roles, key pairs, and operating system firewalls, and must configure encryption for attached storage where required. The customer monitors system and application health, configures backup and recovery processes for instance data, and manages capacity, scaling policies, and lifecycle of instances according to workload needs.

**Patching responsibilities:** AWS patches the physical servers, networking, storage devices, and the EC2 hypervisor that hosts instances. The customer patches the guest operating system, including security updates, kernel patches, and installed packages, as well as language runtimes, application servers, and any application dependencies. The customer is fully responsible for updating application code and for coordinating OS and application patching with maintenance windows, automation tools, and rollback strategies; there is no managed runtime layer inside an EC2 instance beyond what the customer installs and maintains.

## 🎯 Commonly Used With

- Amazon VPC
- Elastic Load Balancing
- Amazon RDS
- Amazon CloudWatch
- AWS Auto Scaling

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User"]
    D["DNS resolver"]
    R53["Amazon Route 53"]
    CF["Amazon CloudFront (optional)"]
    ALB["Application Load Balancer"]
    EC2["Amazon EC2 (web/app tier)"]
    RDS["Amazon RDS (database)"]
    CW["Amazon CloudWatch (monitoring)"]
    VPC["Amazon VPC (network)"]

    U --> D
    D --> R53
    R53 --> CF
    CF --> ALB
    ALB --> EC2
    EC2 --> RDS
    EC2 --> CW
    EC2 --- VPC
    ALB --- VPC
    RDS --- VPC
```

## 💡 Top 5 Features

- Provides a wide range of instance families and sizes so you can match CPU, memory, and storage performance to specific workload requirements.
- Supports multiple purchasing options such as On-Demand, Reserved Instances, and Spot Instances to align compute cost with usage patterns and commitment levels.
- Integrates with Elastic Load Balancing and AWS Auto Scaling to add or remove instances based on demand for resilient and scalable architectures.
- Allows custom AMIs so you can standardize, clone, and rapidly launch preconfigured servers for consistent environments across dev, test, and production.
- Supports placement groups and tenancy options that can be used to influence instance placement for low-latency, high-throughput, or isolation requirements.

## ✅ Top 5 Use Cases

- Hosting stateful or legacy applications that require control of the operating system, custom networking, or specialized software not supported by managed services.
- Running web and application servers behind a load balancer where you need full control over runtime versions, system packages, and deployment tooling.
- Executing batch processing, analytics engines, or build pipelines that require temporary but powerful compute resources with flexible start and stop scheduling.
- Supporting commercial off-the-shelf software that expects a traditional server environment and specific OS-level configuration or licensing models.
- Providing bastion hosts, VPN appliances, or custom network appliances when you need deep control over networking and security tooling inside a VPC.

## 🏗 Architecture Placement

Amazon EC2 runs inside a VPC as the core compute layer where application code, system daemons, and custom software execute. It typically receives traffic from load balancers, API gateways, or internal services and connects to databases, caches, and storage. EC2 instances are part of availability zone–scoped infrastructure, so high availability usually uses multiple instances across multiple Availability Zones. Monitoring, logging, and backup services observe and protect EC2 workloads but do not alter its basic role as a virtual server host.

## 🌍 5 Real-World Examples

- A financial services firm runs trading APIs on Amazon EC2 behind an Application Load Balancer to control OS-level tuning and meet strict latency and configuration requirements.
- A healthcare provider migrates an existing on-premises Java application to Amazon EC2 so it can keep its current application server stack while gaining elastic capacity.
- A retail company uses Amazon EC2 Spot Instances for nightly image processing jobs to lower compute cost while tolerating job interruption and scheduling retries.
- A telecommunications operator deploys custom firewall and routing software on Amazon EC2 instances in multiple Availability Zones to implement flexible network security policies.
- An education platform runs its web application and background workers on Amazon EC2 with Auto Scaling to handle seasonal traffic peaks around enrollment periods.

## 🎓 AWS Exam Clues

- Requirement mentions full control over the operating system, custom agents, or kernel parameters, which points to Amazon EC2 over managed or serverless compute options.
- Legacy application or commercial off-the-shelf software must be lifted and shifted without code changes, suggesting Amazon EC2 rather than refactoring to containers or serverless.
- Scenario emphasizes instance purchasing models such as Spot, Reserved Instances, or Dedicated Hosts as a way to optimize compute cost, indicating Amazon EC2.
- Need for custom network appliances, VPN endpoints, or deep packet inspection inside a VPC often implies running network functions on Amazon EC2 instances.
- Design calls for Auto Scaling groups of virtual machines behind Elastic Load Balancing with instance health checks, highlighting a classic Amazon EC2-based architecture.

## 📝 Quick Revision

> Amazon EC2 provides virtual servers in a VPC where you manage the operating system and all software. Use it when you need OS-level control, custom networking, or to lift and shift existing applications. Design for multiple Availability Zones, right-size instances and purchasing options, and plan automation for patching and backup to meet resilience and cost goals.

## 🏷 Keywords

`virtual machine` • `instance types` • `AMI` • `EBS-backed instance` • `security groups` • `Auto Scaling group` • `Spot Instances` • `Reserved Instances` • `Dedicated Hosts` • `user data` • `key pair` • `placement group`
