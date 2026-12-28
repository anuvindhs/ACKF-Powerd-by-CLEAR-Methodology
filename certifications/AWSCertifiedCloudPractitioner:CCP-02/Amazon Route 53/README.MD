# Amazon Route 53

`Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service that translates human-readable domain names into IP addresses. It operates as a global DNS service with routing policies that control how user traffic is directed to application endpoints. It often sits in front of AWS and non-AWS resources to provide name resolution, traffic routing, and optional domain registration.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Global DNS + domain name routing and health-based failover = Amazon Route 53"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the global Amazon Route 53 infrastructure, including DNS name servers, control plane, and hosted zone storage. AWS manages capacity, scaling, and availability of the Route 53 service and maintains the software platform that processes DNS queries and applies routing policies. AWS patches and maintains the underlying hardware, network, operating systems, and service software that power the Route 53 authoritative DNS and health checking systems.

**Customer responsibilities:** The customer is responsible for registering or transferring domains when needed, creating and maintaining hosted zones, and defining DNS records such as A, AAAA, CNAME, MX, TXT, and others. The customer configures routing policies, health checks, failover behavior, and integration with application endpoints like load balancers, static websites, or on-premises resources. The customer also manages access control to Route 53 (through IAM), monitors DNS behavior and health check status, secures the use of DNS records (for example, by not exposing sensitive internal hostnames in public zones), and ensures that DNS changes align with organizational change control and security policies.

**Patching responsibilities:** AWS is responsible for patching and maintaining the physical infrastructure, network devices, and operating systems that host the Route 53 service, as well as the managed DNS and health-check software platform. There is no customer-managed guest operating system or runtime layer inside Route 53 itself, so customers do not patch the service software. Customers remain responsible for patching the operating systems, runtimes, libraries, and applications that are referenced by Route 53 DNS records, such as web servers on Amazon EC2 or applications behind an Application Load Balancer; Route 53 only routes traffic to these resources based on DNS configuration.

## 🎯 Commonly Used With

- Elastic Load Balancing
- Amazon CloudFront
- Amazon S3
- Amazon EC2
- AWS Global Accelerator

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Browser"]
    D["DNS resolver"]
    R["Amazon Route 53"]
    L["Application Load Balancer"]
    E["Amazon EC2"]
    U --> D
    D --> R
    R --> D
    U --> L
    L --> E
```

## 💡 Top 5 Features

- Provides authoritative DNS hosting with public and private hosted zones so you can manage domain names for internet-facing and internal resources.
- Supports multiple routing policies (simple, weighted, latency-based, failover, geolocation, geoproximity, and multivalue answer) to control how user traffic is distributed across endpoints.
- Includes health checks that can monitor the health of specified endpoints and, when combined with failover routing, can direct traffic away from unhealthy resources.
- Offers domain registration for many top-level domains so you can buy, transfer, and manage domain names directly within AWS.
- Integrates with other AWS services, such as Elastic Load Balancing and Amazon CloudFront, by allowing alias records that map DNS names to AWS resources without using IP addresses or counting against some query charges where applicable.

## ✅ Top 5 Use Cases

- Hosting DNS records for a company website so that users can access it via a friendly domain name instead of an IP address.
- Implementing active-passive or active-active failover for web applications using health checks and failover or weighted routing policies to improve availability.
- Directing users to the lowest-latency AWS region for an application using latency-based routing to help improve user experience.
- Managing internal DNS names for resources inside Amazon VPCs using private hosted zones, reducing reliance on on-premises DNS for cloud workloads.
- Simplifying DNS management for content delivery by creating alias records that point custom domain names to Amazon CloudFront distributions or Elastic Load Balancing load balancers.

## 🏗 Architecture Placement

Amazon Route 53 typically sits at the very front of an architecture as the authoritative DNS service that answers domain name queries from internet or corporate DNS resolvers. End users' devices query their configured DNS resolver, which in turn queries Route 53 name servers for domains hosted there. Route 53 responses then direct clients to resources such as load balancers, CloudFront distributions, Amazon S3 static websites, or on-premises endpoints, where the actual HTTP or application traffic flows. The DNS lookup handled by Route 53 is separate from the subsequent web or application request, which travels directly from the client to the resolved endpoint.

## 🌍 5 Real-World Examples

- A retail company hosts its e-commerce platform on Amazon EC2 behind an Application Load Balancer and uses Amazon Route 53 to route customers from its public domain name to the load balancer while supporting regional failover.
- A financial services organization uses Amazon Route 53 private hosted zones to provide consistent internal DNS names for applications running across multiple VPCs, simplifying service discovery for internal tools.
- A media streaming provider uses latency-based routing in Amazon Route 53 to direct viewers to the closest regional deployment of its API endpoints, helping to reduce perceived start-up delay.
- A healthcare analytics platform runs active-active in two AWS Regions and configures Amazon Route 53 health checks with failover routing so that user traffic is automatically directed away from an unhealthy Region.
- A technology training provider uses Amazon Route 53 to manage DNS for dozens of microsites, pointing some domains to Amazon CloudFront distributions and others to static websites on Amazon S3, enabling centralized DNS administration.

## 🎓 AWS Exam Clues

- Scenario mentions translating friendly domain names to IP addresses or managing DNS records for public or private zones.
- Requirement to route users based on health checks, geographic location, latency, or weighted traffic distribution across multiple endpoints.
- Need to register or transfer a domain name directly within AWS and then manage its DNS records in the same place.
- Architecture needs DNS names that point to AWS resources like Elastic Load Balancing or Amazon CloudFront without manually managing IP addresses.
- Question distinguishes between DNS-based routing using Amazon Route 53 and network-level routing or security, which instead points to services like Amazon VPC or AWS WAF.

## 📝 Quick Revision

> Amazon Route 53 is AWS’s managed DNS service that translates domain names into IP addresses and controls how traffic is routed to application endpoints. Use it to host public and private DNS zones, implement routing policies, support health check–based failover, and optionally register domains. For the exam, remember that AWS manages the DNS platform while you manage hosted zones and records, and costs are primarily driven by hosted zones, query volume, and optional health checks or domain registrations.

## 🏷 Keywords

`Authoritative DNS` • `Hosted zone` • `Public hosted zone` • `Private hosted zone` • `Alias record` • `Latency-based routing` • `Failover routing` • `Weighted routing` • `Health checks` • `Domain registration` • `Geolocation routing` • `DNS query`
