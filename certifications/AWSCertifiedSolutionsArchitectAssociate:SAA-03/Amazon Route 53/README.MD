# Amazon Route 53

`Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service. It translates human-readable domain names into IP addresses and other DNS targets. It typically sits at the edge of your architecture to direct users to AWS or external endpoints based on DNS records and routing policies.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Global DNS + health-based traffic routing = Amazon Route 53"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the global Route 53 service infrastructure, including DNS name servers, hosted zone storage, and the control plane APIs. AWS maintains and patches the physical servers, networking, and service software that run the authoritative DNS and health check systems. AWS manages replication and durability of DNS configuration data within the service and secures the underlying platform components.

**Customer responsibilities:** The customer designs and configures hosted zones, record sets, routing policies, health checks, and domain registration settings. The customer secures access with AWS Identity and Access Management (IAM), manages change control for DNS updates, and monitors query patterns, health check results, and logs using integrated services. The customer remains responsible for the security, availability, and performance of the applications or endpoints that Route 53 points to, whether they run on AWS or elsewhere.

**Patching responsibilities:** AWS patches the physical infrastructure, networking equipment, and Route 53 service software that provides DNS and health checks. There is no customer-managed operating system or runtime layer inside Route 53 itself. The customer is responsible for patching any servers, containers, load balancers, applications, or other resources that are referenced by Route 53 records, as well as any automation they build around DNS updates or failover.

## 🎯 Commonly Used With

- Elastic Load Balancing
- Amazon CloudFront
- Amazon S3
- AWS Global Accelerator
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User browser"]
    ISP["ISP DNS resolver"]
    R53["Amazon Route 53 (hosted zone)"]
    CF["Amazon CloudFront (CDN)"]
    ALB["Application Load Balancer"]
    ASG["Amazon EC2 (Auto Scaling group)"]
    S3["Amazon S3 (static site)"]

    U --> ISP
    ISP --> R53
    R53 --> CF
    R53 --> ALB
    CF --> S3
    ALB --> ASG

    %% Explanation: The browser queries DNS via the ISP resolver, which asks Route 53 for the domain records.
    %% Route 53 returns records pointing to CloudFront for static content and to an ALB for dynamic workloads.
    %% The actual HTTP and HTTPS traffic then flows directly from the user to CloudFront or the ALB, not through Route 53.
```

## 💡 Top 5 Features

- Authoritative DNS hosting with public and private hosted zones lets you manage domain names for internet-facing and internal VPC applications.
- Flexible routing policies (simple, weighted, latency-based, geolocation, geoproximity, and failover) allow DNS responses to adapt to performance, region, or business rules.
- Health checks and DNS failover can be used to route traffic away from unhealthy endpoints based on configured criteria.
- Integration with AWS load balancers, CloudFront, and other AWS endpoints simplifies mapping DNS names to highly available application front-ends.
- Domain registration support allows you to register and manage domain names in the same service that hosts their DNS records.

## ✅ Top 5 Use Cases

- Expose a highly available web application via a user-friendly domain name that maps to an Application Load Balancer in multiple Availability Zones.
- Implement active-passive disaster recovery by using health checks and failover routing to switch DNS to a standby environment in another Region when the primary is unhealthy.
- Direct users to the lowest-latency Region for a global application by using latency-based routing policies with Regional load balancer or accelerator endpoints.
- Distribute traffic across multiple versions or environments (for example, blue/green) using weighted routing to control the proportion of users routed to each endpoint.
- Provide DNS names for internal microservices running across multiple VPCs using private hosted zones and VPC associations to keep names resolvable only inside AWS networks.

## 🏗 Architecture Placement

Amazon Route 53 sits at the edge of your architecture as the authoritative DNS service that responds to recursive resolvers with records for your domains. Clients typically query Route 53 indirectly through their internet service provider resolver, and Route 53 returns the IP addresses or aliases of load balancers, CloudFront distributions, API endpoints, or other resources. After resolution, traffic flows directly from the client to those endpoints without passing through Route 53. Route 53 can also provide DNS for internal VPC resources when private hosted zones are configured and associated with the relevant VPCs.

## 🌍 5 Real-World Examples

- A retail e-commerce platform uses Amazon Route 53 to map its main domain to Application Load Balancers in multiple Availability Zones, improving resilience during peak shopping periods.
- A financial services firm configures Route 53 health checks and failover records to shift client portal traffic to a secondary Region if the primary Region’s endpoints become unavailable.
- A global media streaming provider uses latency-based routing in Route 53 to direct users to the closest Regional edge stack, reducing startup delays for video playback.
- A healthcare analytics platform hosts internal APIs behind private load balancers and uses Route 53 private hosted zones so microservices across multiple VPCs resolve each other by consistent DNS names.
- A technology education provider registers domains and manages all public DNS in Route 53, integrating with CloudFront and S3 for static course content and with API endpoints for dynamic features.

## 🎓 AWS Exam Clues

- Scenario mentions managed, globally distributed DNS for public or private hosted zones with tight integration to AWS resources, pointing strongly to Amazon Route 53.
- Requirements describe routing users based on latency, geographic location, or weighted traffic distribution at the DNS layer, indicating Route 53 routing policies rather than load balancer rules.
- A design calls for DNS-based health checks and automatic redirection of traffic to healthy endpoints without changing application code, suggesting Route 53 health checks and failover routing.
- The question stresses separating name resolution from actual HTTP traffic flow, highlighting that Route 53 answers DNS queries but user traffic then goes directly to services like ALB or CloudFront.
- You see a need for private DNS names inside VPCs that should not be public, with centralized management and VPC associations, which aligns with Route 53 private hosted zones rather than simple VPC DNS.

## 📝 Quick Revision

> Amazon Route 53 is AWS’s authoritative DNS and domain management service for routing users to AWS or external endpoints using configurable routing policies. Use it when you need reliable, configurable name resolution, DNS-based failover, or integration between domain names and AWS front-end services like load balancers and CloudFront. Consider how routing policies, health checks, and the separation between DNS lookup and data traffic affect resilience, latency, and cost for your design.

## 🏷 Keywords

`Authoritative DNS` • `Hosted zone` • `Public hosted zone` • `Private hosted zone` • `Alias record` • `Health check` • `DNS failover` • `Latency-based routing` • `Weighted routing` • `Geolocation routing` • `DNS-based disaster recovery` • `Domain registration`
