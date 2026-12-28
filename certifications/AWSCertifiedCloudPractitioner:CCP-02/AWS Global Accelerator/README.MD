# AWS Global Accelerator

`AWS Global Accelerator is a networking service that improves the availability and performance of your internet-facing applications by routing traffic through the AWS global network. It provides static anycast IP addresses that front your applications and then directs traffic to optimal AWS endpoints based on health and routing policies. It typically sits in front of Application Load Balancers, Network Load Balancers, or Amazon EC2 instances to optimise user traffic from multiple geographic locations.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Static anycast IP + global traffic acceleration and failover = AWS Global Accelerator"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and patches the underlying AWS Global Accelerator control plane and data plane, including the edge network infrastructure, routing logic, and anycast IP management. AWS secures and maintains the physical network, edge locations, and software that implement health checks, traffic routing policies, and global load balancing within the service. AWS also manages integration between Global Accelerator and supported AWS endpoints at the service level, such as connectivity to load balancers within AWS Regions.

**Customer responsibilities:** The customer is responsible for configuring accelerators, listeners, endpoint groups, and endpoints, including selecting regions, ports, and health check settings. The customer must design and secure the underlying application endpoints (such as Application Load Balancers, Network Load Balancers, or EC2 instances), configure IAM permissions, and ensure security controls like security groups and network ACLs meet their requirements. The customer must also monitor accelerator performance and health, adjust routing or weights to meet business goals, and manage DNS configuration when mapping domain names to the accelerator's static IP addresses.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, edge locations, and software platform that delivers AWS Global Accelerator, including network devices and service runtimes. There is no guest operating system directly exposed to the customer within Global Accelerator itself. The customer is responsible for patching operating systems, containers, runtimes, libraries, and application code on the endpoints that Global Accelerator routes traffic to, such as EC2 instances or containerised workloads behind a load balancer. If managed services like Elastic Load Balancing are used as endpoints, AWS patches the managed load balancing platform, while the customer remains responsible for the applications and systems behind those managed endpoints.

## 🎯 Commonly Used With

- Elastic Load Balancing
- Amazon EC2
- Amazon CloudFront
- Amazon Route 53
- AWS Web Application Firewall

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User in remote location"]
    I["AWS Global Accelerator anycast IPs"]
    E1["Nearest AWS edge location"]
    N["AWS global network"]
    R1["Region A"]
    R2["Region B"]
    ALB1["Application Load Balancer (Region A)"]
    ALB2["Application Load Balancer (Region B)"]
    APP1["Application endpoints in Region A"]
    APP2["Application endpoints in Region B"]

    U --> I
    I --> E1
    E1 --> N
    N --> R1
    N --> R2
    R1 --> ALB1
    R2 --> ALB2
    ALB1 --> APP1
    ALB2 --> APP2
```

## 💡 Top 5 Features

- Provides static anycast IP addresses that remain fixed while you change or add underlying application endpoints, simplifying client configuration and DNS management.
- Routes user traffic through the AWS global network to reach the nearest healthy application endpoint, which can help improve performance compared to routing only over the public internet.
- Supports health checks and automatic traffic failover between endpoints and Regions when an application endpoint becomes unhealthy or unavailable, helping improve availability when configured.
- Allows you to control traffic distribution across Regions and endpoints using traffic dials and weights, enabling gradual migrations, blue/green deployments, or regional balancing strategies.
- Integrates with Elastic Load Balancing and other supported AWS endpoints, so you can front multiple load balancers or EC2 instances behind a single global entry point.

## ✅ Top 5 Use Cases

- Front a multi-Region web application with static IP addresses so users are routed to the closest healthy Region using the AWS global network.
- Provide fast, resilient access to a latency-sensitive application, such as gaming or real-time collaboration, by optimising network paths into AWS.
- Improve failover for a disaster recovery setup by automatically shifting traffic from a primary Region to a standby Region when health checks fail.
- Support blue/green or phased deployments by adjusting Global Accelerator endpoint weights to gradually move traffic to new application stacks.
- Simplify client network configuration for enterprise or IoT devices that require fixed IP addresses while still benefiting from global routing and failover behind the scenes.

## 🏗 Architecture Placement

AWS Global Accelerator sits at the edge of the AWS network as a global entry point for user traffic, using static anycast IP addresses advertised from multiple edge locations. User devices send traffic to these IPs, and Global Accelerator then routes the traffic across the AWS global network to the configured AWS Regions. Within each Region, it directs traffic to specific endpoints such as Application Load Balancers, Network Load Balancers, or EC2 instances, based on health and routing configuration. It works alongside but is distinct from DNS services like Amazon Route 53 and content delivery services like Amazon CloudFront.

## 🌍 5 Real-World Examples

- A global retail company uses AWS Global Accelerator in front of Application Load Balancers in two Regions so shoppers are directed to the closest healthy Region during seasonal peaks.
- An online gaming provider fronts its game servers with AWS Global Accelerator to help players connect via optimal network paths and improve the consistency of real-time gameplay.
- A financial services organisation uses AWS Global Accelerator to route client applications to active Regional endpoints and automatically fail over to a secondary Region during disruptions.
- A healthcare platform uses AWS Global Accelerator for its multi-Region API endpoints to maintain availability for clinicians accessing patient records from different continents.
- A media streaming service places AWS Global Accelerator in front of its Regional streaming endpoints to provide users with a stable, static entry point and resilient failover between Regions.

## 🎓 AWS Exam Clues

- Requirement mentions improving performance and availability for global users by routing traffic over the AWS global network, not just caching content at edge locations.
- Scenario calls for static IP addresses that front multiple Regional endpoints with health-based failover and traffic control across Regions.
- Question distinguishes between DNS-based routing and a need for fixed IP addresses plus network-level acceleration, pointing away from Amazon Route 53 alone.
- Use case describes a global client application that must keep the same entry point while underlying Regions or load balancers are changed or added.
- Scenario contrasts optimizing TCP or UDP traffic into AWS versus distributing and caching static web content, suggesting AWS Global Accelerator rather than Amazon CloudFront.

## 📝 Quick Revision

> AWS Global Accelerator is a managed networking service that uses static anycast IPs and the AWS global network to route users to optimal, healthy application endpoints. It is appropriate when you need improved performance and availability for internet-facing applications with fixed IP addresses and multi-Region or multi-endpoint routing. For exams, remember that IAM controls access, while data transfer through the accelerator and the number of accelerators and endpoints contribute to cost considerations.

## 🏷 Keywords

`Anycast IP` • `Global entry point` • `Edge routing` • `AWS global network` • `Endpoint group` • `Traffic dials` • `Health checks` • `Multi-Region failover` • `Static IP address` • `TCP and UDP acceleration` • `Regional endpoints` • `Global availability`
