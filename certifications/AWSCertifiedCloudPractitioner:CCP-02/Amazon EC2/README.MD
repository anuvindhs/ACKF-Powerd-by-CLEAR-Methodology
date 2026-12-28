# Amazon EC2

`Amazon EC2 provides resizable virtual servers in the AWS cloud. You choose the instance type, operating system, storage, networking, and security configuration, then run applications on those servers. It is commonly used as the compute layer in a VPC for workloads that need direct server control.`

## 🗂 Resource Category

Compute

## 🧠 Exam Memory Hook

> **Think: "Virtual server control + guest OS responsibility = Amazon EC2"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, maintains, and patches the underlying physical data center infrastructure that hosts EC2, including servers, storage hardware, networking hardware, and the hypervisor layer used to run the virtual machines. AWS also manages the EC2 service control plane that lets you launch and stop instances, attach volumes, and configure networking. AWS does not manage your guest operating system, installed software, application code, or most instance-level security settings beyond the infrastructure and service layer.

**Customer responsibilities:** The customer configures the instance, Amazon VPC networking, security groups, IAM permissions, storage choices, operating system settings, installed packages, application code, and data protection controls. The customer is responsible for monitoring instance health, managing patches for the guest operating system, installed runtimes, libraries, dependencies, and deployed applications, and securing access to the workload. The customer also remains responsible for any configuration choices that affect availability, scaling, logging, and backup.

**Patching responsibilities:** AWS patches the physical infrastructure and the hypervisor that hosts EC2 instances. The customer patches the guest operating system, the managed or installed runtime on the instance, application libraries and dependencies, and the applications running on the instance. If an EC2 instance runs a database, web server, or custom application, those software layers are customer managed unless a separate managed service is being used.

## 🎯 Commonly Used With

- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- Elastic Load Balancing
- Amazon EBS

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Users"]
    D["DNS resolver"]
    A["Application Load Balancer"]
    E["Amazon EC2"]
    V["Amazon VPC"]
    M["Amazon CloudWatch"]
    U --> D
    D --> A
    A --> E
    E --> V
    E --> M
```

## 💡 Top 5 Features

- Choose from many instance types for different compute, memory, storage, and networking needs.
- Run a virtual server with the operating system and software stack you select.
- Attach EBS volumes for persistent block storage on an instance.
- Place instances in a selected VPC, subnet, and security group design.
- Control access using IAM roles and instance profiles.

## ✅ Top 5 Use Cases

- Host a custom web application that needs direct operating system access and specific software versions.
- Run a line-of-business application that must keep a persistent server identity and file system layout.
- Deploy legacy software that cannot be reworked into a managed or serverless model.
- Provide compute for batch jobs or internal tools that need full server control.
- Run application tiers behind a load balancer for a traditional three-tier architecture.

## 🏗 Architecture Placement

Amazon EC2 usually sits in the application or compute tier inside a VPC. Client traffic often reaches it through Route 53 and a load balancer, while the instance connects to storage, databases, and monitoring services. It is a regional service, but the actual instances are launched into specific subnets and security groups that you configure.

## 🌍 5 Real-World Examples

- A retail website runs its application servers on EC2 behind a load balancer so the team can install a specific web framework version.
- A bank uses EC2 for an internal application that requires custom OS hardening and direct control of installed security agents.
- A healthcare provider hosts a legacy patient portal on EC2 because the software depends on a particular operating system configuration.
- A logistics team runs nightly processing jobs on EC2 instances that can be started, stopped, and resized as demand changes.
- A university deploys an internal research application on EC2 with attached storage and private subnet access.

## 🎓 AWS Exam Clues

- The question mentions a virtual server and direct operating system control.
- The workload needs a specific OS, patch level, or installed software stack.
- A load balancer fronts one or more instances that you manage.
- The exam scenario asks who patches the guest operating system rather than the physical host.
- The requirement is for traditional server-based compute rather than a fully managed application platform.

## 📝 Quick Revision

> Amazon EC2 is virtual server compute for workloads that need operating system control, custom software, and flexible instance choices. Use it when you need to manage the server itself; the customer handles the guest OS, applications, and instance security settings. Charges are driven by the instance and associated resources such as storage and data transfer, while AWS manages the physical host and hypervisor.

## 🏷 Keywords

`virtual server` • `instance type` • `AMI` • `security group` • `key pair` • `EBS` • `VPC` • `hypervisor` • `guest OS` • `instance profile` • `elastic IP` • `load balancer`
