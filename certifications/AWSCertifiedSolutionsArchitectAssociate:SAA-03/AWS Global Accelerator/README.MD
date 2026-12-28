# AWS Global Accelerator

`AWS Global Accelerator is a global networking service that directs user traffic to regional application endpoints over the AWS global network. It uses static anycast IP addresses and routing policies to send each user to the closest healthy endpoint. It typically sits in front of Application Load Balancers, Network Load Balancers, EC2 instances, or Elastic IPs to improve availability and performance for internet-facing applications.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Static anycast IPs + global routing to closest healthy AWS endpoint = AWS Global Accelerator"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and patches the AWS Global Accelerator control plane and data plane that route traffic over the AWS global network. AWS manages the anycast IP infrastructure, routing logic, health-probing components within the service, and integration surfaces to supported AWS endpoints. AWS secures and monitors the underlying network infrastructure, edge locations, and software that implement the accelerator service.

**Customer responsibilities:** The customer designs and configures accelerators, listeners, endpoint groups, and endpoints, including which Regions, load balancers, and instances to expose. The customer secures the attached resources (such as ALBs, NLBs, EC2 instances, and application stacks), configures IAM policies, security groups, network ACLs, and any attached AWS WAF or firewall solutions. The customer monitors accelerator performance and health from an application perspective, tunes traffic dial settings, and manages lifecycle of the backend resources.

**Patching responsibilities:** AWS patches the physical network, edge infrastructure, routing software, and managed Global Accelerator service components. The customer patches any backend compute resources such as EC2 instances or self-managed appliances, including operating systems, runtimes, libraries, and application code. For managed backends like Application Load Balancers, AWS patches the load balancer platform while the customer is responsible for applications behind those load balancers; there is no guest operating system layer inside Global Accelerator itself for the customer to patch.

## 🎯 Commonly Used With

- Elastic Load Balancing
- Amazon EC2
- Amazon Route 53
- AWS WAF
- Amazon CloudFront

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Global users"]
    ISP["Public internet"]
    GA["AWS Global Accelerator"]
    R53["Amazon Route 53 (DNS name -> GA IP)"]
    ALB1["Application Load Balancer (Region A)"]
    ALB2["Application Load Balancer (Region B)"]
    EC2A["Amazon EC2 (App servers in Region A)"]
    EC2B["Amazon EC2 (App servers in Region B)"]

    U --> ISP
    U --> R53
    R53 --> GA
    ISP --> GA
    GA --> ALB1
    GA --> ALB2
    ALB1 --> EC2A
    ALB2 --> EC2B
```

## 💡 Top 5 Features

- Provides two static anycast IP addresses per accelerator so clients can use fixed endpoints while AWS routes traffic to the closest healthy Regional targets.
- Uses the AWS global network instead of the public internet for much of the path, helping reduce variability in latency for supported workloads.
- Supports traffic dials and weights per Region, allowing controlled traffic shifting for blue/green deployments or gradual migrations between Regions.
- Integrates health checks for configured endpoints so that user traffic can be directed away from unhealthy Regional resources when configured.
- Supports TCP and UDP traffic with listeners and port ranges, enabling acceleration for web, API, gaming, and other custom protocols that use these transport layers.

## ✅ Top 5 Use Cases

- Improving consistency of latency for a globally used SaaS web application by routing clients to the nearest healthy Regional Application Load Balancer endpoints.
- Providing fast Regional failover for a multi-Region API backend when one Region becomes unhealthy, using endpoint health checks and traffic dials.
- Offering static IP addresses in front of Application Load Balancers or Network Load Balancers for customers that require allow-listing or fixed egress targets.
- Accelerating TCP or UDP game traffic from worldwide players to Regional game servers hosted on Amazon EC2 with Network Load Balancers as endpoints.
- Performing controlled Regional migration of an application by gradually shifting percentage-based traffic between old and new Regions while monitoring impact.

## 🏗 Architecture Placement

AWS Global Accelerator sits at the edge of the AWS global network and acts as the first AWS entry point for client TCP or UDP connections using its static anycast IP addresses. Client devices, often resolving a DNS name via Amazon Route 53 or another DNS provider, connect to these IPs over the internet. The accelerator then forwards traffic over the AWS global network to configured Regional endpoints such as Application Load Balancers, Network Load Balancers, EC2 instances, or Elastic IP addresses. Failure boundaries typically include individual endpoints, Regions, and the configuration of health checks and traffic dials that control how traffic is shifted during issues.

## 🌍 5 Real-World Examples

- A streaming media platform serving global viewers places AWS Global Accelerator in front of Regional Application Load Balancers to route viewers to the nearest healthy streaming origin and improve experience during Regional degradation.
- A fintech provider uses AWS Global Accelerator to expose static IPs in front of Network Load Balancers so partner banks can allow-list egress destinations while benefiting from Regional redundancy.
- An online multiplayer game operator fronts Regional game servers with AWS Global Accelerator to route players to nearby Regions and shift traffic away from Regions in maintenance.
- A healthcare analytics portal that must remain reachable during Regional issues uses AWS Global Accelerator to direct users to a secondary Region when primary endpoints fail health checks.
- A global retail e-commerce site uses AWS Global Accelerator to gradually shift production traffic from an older Region to a newly deployed Region while closely monitoring performance and errors.

## 🎓 AWS Exam Clues

- Requirement for static anycast IP addresses in front of multi-Region Application Load Balancers or Network Load Balancers strongly indicates AWS Global Accelerator rather than Amazon CloudFront.
- Scenario mentioning global users, TCP or UDP protocol acceleration, and non-HTTP workloads points to AWS Global Accelerator instead of a content cache like Amazon CloudFront.
- Need for fast Regional failover with health-based routing at the connection level and minimal DNS changes suggests using AWS Global Accelerator over DNS-only solutions such as Amazon Route 53 policies.
- Requirement to gradually shift a percentage of live traffic between Regions for blue/green or migration scenarios using network-level controls fits AWS Global Accelerator traffic dials.
- Compliance or partner constraint requiring fixed, allow-listable IP addresses while still reaching multiple Regional endpoints is a strong hint toward AWS Global Accelerator.

## 📝 Quick Revision

> AWS Global Accelerator is a global networking service that exposes static anycast IP addresses and routes user traffic to the closest healthy Regional endpoints over the AWS global network. Use it when you need consistent performance, static IPs, and fast failover across Regions for TCP or UDP applications. Consider the extra per-accelerator and data processing costs and design multi-Region backends and health checks carefully to define your failure and traffic-shifting behavior.

## 🏷 Keywords

`Anycast IP` • `Static IP addresses` • `Global network` • `Regional endpoints` • `Traffic dials` • `Health-based routing` • `Multi-Region failover` • `TCP and UDP` • `Application Load Balancer endpoint` • `Network Load Balancer endpoint` • `Elastic IP endpoint` • `Global edge entry point`
