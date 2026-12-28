# Elastic Load Balancing

`Elastic Load Balancing is the AWS service that automatically distributes incoming application traffic across multiple targets such as Amazon EC2 instances, IP addresses, and containers. It provides different load balancer types (Application, Network, Gateway, and Classic in legacy environments) to match HTTP, TCP/UDP, and private connectivity needs. It typically sits in front of application tiers inside a VPC to improve availability and handle variable traffic loads.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Distribute traffic across many targets with health checks and one endpoint = Elastic Load Balancing"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, and patches the physical infrastructure, networking fabric, and managed load balancer control plane that powers Elastic Load Balancing. AWS manages the service software that implements the load balancing algorithms, target registration, health check execution, and integration with features such as security groups on supported load balancer types. AWS maintains the scalability mechanisms that allow load balancers to handle changing traffic patterns, along with associated monitoring endpoints and APIs.

**Customer responsibilities:** The customer designs the VPC, subnets, and security group rules so that the load balancer and targets can communicate securely and as intended. The customer configures listeners, protocols, ports, target groups, health check paths and thresholds, and routing rules such as host- and path-based routing for Application Load Balancers. The customer must secure the application traffic with TLS certificates and policies where required, manage IAM permissions for who can administer ELB, and monitor metrics, logs, and access patterns for operational and security purposes. The customer is also responsible for the configuration, security, and scaling policies of registered targets such as EC2 instances, containers, and IPs.

**Patching responsibilities:** AWS patches the underlying hardware, networking stack, and managed Elastic Load Balancing service platform, including the software that performs traffic distribution and health checks. There is no customer-managed operating system layer on the load balancer itself. The customer patches the guest operating systems, application servers, container images, and libraries on registered targets such as EC2 instances or on-premises resources reachable via AWS networking. If the load balancer terminates TLS, AWS maintains the service components that implement TLS, while the customer is responsible for certificate lifecycle management and for updating application-side TLS libraries on back-end targets.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon ECS
- Amazon EKS
- Amazon VPC
- Amazon Route 53

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Client (browser/mobile)"]
    D["DNS resolver"]
    R["Amazon Route 53"]
    ALB["Application Load Balancer"]
    AZ1["Subnet AZ1"]
    AZ2["Subnet AZ2"]
    EC21["Amazon EC2 (target in AZ1)"]
    EC22["Amazon EC2 (target in AZ2)"]
    C --> D
    D --> R
    R --> ALB
    ALB --> AZ1
    ALB --> AZ2
    AZ1 --> EC21
    AZ2 --> EC22
```

## 💡 Top 5 Features

- Distributes incoming traffic across multiple healthy targets in one or more Availability Zones to support highly available application architectures.
- Performs configurable health checks on registered targets and stops routing traffic to targets that fail those checks, improving resilience during failures.
- Supports multiple load balancer types (Application, Network, Gateway, and legacy Classic) so workloads can match HTTP, TCP/UDP, and private connectivity requirements to the right data-plane behavior.
- Integrates with Amazon VPC security groups and target groups, allowing fine-grained control of which back-end resources receive traffic and how they are grouped.
- Publishes metrics and access logs that can be used with monitoring and logging services to analyze performance, troubleshoot issues, and understand traffic patterns.

## ✅ Top 5 Use Cases

- Fronting a web application with an Application Load Balancer to distribute HTTP/HTTPS traffic across EC2 instances in multiple Availability Zones for higher availability.
- Balancing TCP or UDP traffic such as gaming or financial messaging with a Network Load Balancer when very high throughput and low latency connections are required.
- Routing microservices requests based on path or hostname using an Application Load Balancer so different services can share the same load balancer while remaining independently scaled.
- Exposing containers running on Amazon ECS or Amazon EKS through target groups so that tasks or pods can be added and removed without changing the client-facing endpoint.
- Creating a private entry point into VPC services using a Gateway Load Balancer to forward traffic to virtual appliances such as firewalls or inspection tools while keeping appliances replaceable.

## 🏗 Architecture Placement

Elastic Load Balancing sits at the front of an application tier inside a VPC and provides a single entry point that fans traffic out to multiple back-end targets. External clients or other services typically reach it through DNS, often via Amazon Route 53, and it then forwards requests to EC2 instances, containers, IP addresses, or on-premises resources reachable over network connectivity. Depending on the load balancer type, it can operate at the application layer (HTTP/HTTPS), transport layer (TCP/UDP), or act as a gateway that passes traffic to virtual appliances. It defines a failure boundary where unhealthy targets or entire Availability Zones can be avoided when health checks and multi-AZ deployment are configured.

## 🌍 5 Real-World Examples

- A retail e-commerce site terminates HTTPS on an Application Load Balancer and distributes requests across EC2 instances in multiple Availability Zones to reduce downtime risk.
- A financial trading platform uses a Network Load Balancer to handle high-volume TCP connections from client applications while maintaining static IP addresses for connectivity rules.
- A media streaming provider exposes containerized microservices through an Application Load Balancer with path-based routing so different services can scale independently behind one endpoint.
- A healthcare organization routes traffic through a Gateway Load Balancer to third-party firewall appliances deployed in a VPC, centralizing inspection while allowing appliances to be replaced without changing client routing.
- A telecommunications provider balances signaling and API traffic across fleets of instances behind a Network Load Balancer to simplify failover between Availability Zones.

## 🎓 AWS Exam Clues

- Requirement to distribute HTTP or HTTPS traffic across instances or containers in multiple Availability Zones with health checks often points to an Application Load Balancer.
- Need for very high-performance TCP or UDP traffic with static IP addresses or low latency is commonly matched to a Network Load Balancer rather than an Application Load Balancer.
- Mention of a single DNS name that hides instance changes and scaling events across a fleet suggests using Elastic Load Balancing in front of compute resources.
- Scenarios describing inspection appliances (such as firewalls) that must sit transparently in the data path in a VPC often indicate using a Gateway Load Balancer.
- When exam questions contrast do-it-yourself load balancing on instances versus a managed option, using Elastic Load Balancing reduces operational effort on scaling and health checks.

## 📝 Quick Revision

> Elastic Load Balancing provides managed load balancers that distribute traffic across multiple targets and Availability Zones using health checks and appropriate protocols. Use it whenever you need a stable entry point that can absorb instance failures and scaling events without changing client configuration. Consider which load balancer type matches your protocol and routing needs, and design subnets, security groups, and health checks to define clear failure boundaries and predictable costs based on usage.

## 🏷 Keywords

`Application Load Balancer` • `Network Load Balancer` • `Gateway Load Balancer` • `Classic Load Balancer` • `Target group` • `Health check` • `Multi-AZ load balancing` • `Listener` • `Path-based routing` • `Host-based routing` • `Static IP addresses` • `VPC integration`
