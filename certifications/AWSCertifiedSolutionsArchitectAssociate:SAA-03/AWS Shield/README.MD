# AWS Shield

`AWS Shield is a managed distributed denial of service (DDoS) protection service for applications running on AWS. It monitors network traffic to supported AWS edge and networking services and applies DDoS mitigations when attacks are detected. It is commonly used in front of internet-facing workloads that use services such as Amazon CloudFront, AWS Global Accelerator, and Elastic Load Balancing.`

## 🗂 Resource Category

Security, Identity, and Compliance • Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Managed DDoS protection for CloudFront, ALB, and Global Accelerator = AWS Shield"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the AWS Shield service, including the globally distributed DDoS detection and mitigation infrastructure, traffic analysis systems, and rule deployment engines. AWS secures and patches the physical infrastructure, networking hardware, and service software that performs DDoS detection and mitigations. AWS also manages the integration points between Shield and supported AWS services such as CloudFront, Route 53, AWS Global Accelerator, and Elastic Load Balancing.

**Customer responsibilities:** The customer decides which AWS resources to protect, chooses between AWS Shield Standard (automatically enabled on supported services) and AWS Shield Advanced, and configures protections such as application layer DDoS detection when supported. The customer designs the overall network and application architecture, sets up complementary controls such as AWS WAF rules, configures logging and monitoring, and responds to security events using their incident response processes. The customer also manages IAM policies, accounts, and permissions related to who can configure Shield and view its metrics.

**Patching responsibilities:** AWS patches the physical infrastructure, network devices, and service software that implement AWS Shield, including detection systems and mitigation engines. There is no guest operating system or runtime layer exposed to the customer for Shield itself, so customers do not patch the Shield platform. Customers remain responsible for patching operating systems, runtimes, libraries, and applications on the resources that Shield helps protect, such as Amazon EC2 instances, containerized workloads, or origin servers behind CloudFront and load balancers.

## 🎯 Commonly Used With

- Amazon CloudFront
- Elastic Load Balancing
- Amazon Route 53
- AWS WAF
- AWS Global Accelerator

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Internet user"]
    DNS["Amazon Route 53 (DNS)"]
    CF["Amazon CloudFront (CDN)"]
    ALB["Application Load Balancer"]
    APP["Application in Amazon EC2 / containers"]
    SH["AWS Shield (DDoS protection on edge and load balancer)"]

    U --> DNS
    DNS --> CF
    U --> CF
    CF --> ALB
    ALB --> APP

    SH --> CF
    SH --> ALB
    SH --> DNS
```

## 💡 Top 5 Features

- Managed DDoS protection at the network and transport layers for supported AWS services, reducing the impact of volumetric and protocol-level attacks on availability.
- Automatic inclusion of AWS Shield Standard for supported services, providing baseline DDoS protections without separate configuration or additional deployment effort.
- AWS Shield Advanced offers additional detection and mitigation controls, cost protection for certain scaling-related charges during DDoS events, and enhanced visibility through metrics and event data.
- Integration with AWS WAF enables coordinated protection where Shield focuses on DDoS characteristics and WAF enforces application-level rules and filters.
- Support for protection of global edge and networking entry points such as Amazon CloudFront, AWS Global Accelerator, Elastic Load Balancing, and Amazon Route 53, aligning DDoS defenses with common internet-facing architectures.

## ✅ Top 5 Use Cases

- Protecting a public web application fronted by Amazon CloudFront and an Application Load Balancer against volumetric DDoS attacks that could otherwise degrade availability.
- Safeguarding critical DNS zones hosted in Amazon Route 53 from large-scale DNS query floods that might attempt to disrupt name resolution for customer-facing services.
- Reducing the operational burden of building and operating in-house DDoS protection infrastructure for an e-commerce platform that experiences unpredictable traffic spikes and internet exposure.
- Supporting regulatory or business requirements to implement DDoS mitigation controls for an online banking or financial portal deployed behind AWS edge and load balancing services.
- Enhancing incident response for a media streaming service by using AWS Shield Advanced visibility and protections alongside monitoring tools to quickly understand and react to DDoS events.

## 🏗 Architecture Placement

AWS Shield operates at the AWS edge and networking layer in front of supported services such as Amazon CloudFront, AWS Global Accelerator, Elastic Load Balancing, and Amazon Route 53, inspecting incoming internet traffic to these entry points. End users send requests over the internet toward the DNS, CDN, or load balancer endpoints, and Shield analyzes this traffic for DDoS characteristics before it is processed by the underlying service. It does not sit inside a customer VPC; instead it is part of the AWS-managed protection around supported public-facing AWS resources. In production architectures, it is typically combined with AWS WAF, logging, and monitoring to form a broader security and availability posture for internet-exposed applications.

## 🌍 5 Real-World Examples

- A retail company running a flash sale protects its CloudFront-distributed website and Application Load Balancer with AWS Shield to help maintain availability during attempted DDoS attacks.
- A healthcare provider hosting patient portals behind Amazon CloudFront and AWS Global Accelerator uses AWS Shield to add managed DDoS defenses that support uptime objectives for critical services.
- A media streaming platform delivering video through CloudFront relies on AWS Shield to help mitigate large-scale network floods that could otherwise interrupt content delivery.
- A financial services institution serving online trading traffic through Application Load Balancers enables AWS Shield to reduce the risk that volumetric attacks might disrupt trading sessions.
- A public sector organization publishing citizen services via Amazon Route 53 and CloudFront uses AWS Shield to add managed DDoS protections without deploying and maintaining separate on-premises appliances.

## 🎓 AWS Exam Clues

- Scenario mentions managed DDoS protection for CloudFront, Route 53, or Application Load Balancer endpoints without requiring custom appliances or third-party tools.
- Requirement focuses on mitigating volumetric or protocol-level attacks at the network edge while application filtering is handled separately, suggesting a combination of AWS Shield and AWS WAF.
- Design emphasizes maintaining availability of internet-facing workloads during large, sudden traffic surges that may be malicious rather than purely scaling for normal peak demand.
- Question references cost-related protections during a DDoS event for certain scaling or data transfer charges on supported services, pointing toward AWS Shield Advanced features.
- Architecture description highlights global edge entry points with integrated DDoS defenses rather than per-instance firewalls inside a VPC, aligning with AWS Shield on CloudFront or load balancers.

## 📝 Quick Revision

> AWS Shield is a managed DDoS protection service for AWS-managed edge and networking entry points such as CloudFront, Route 53, and Elastic Load Balancing. Use it when you need integrated, managed mitigation for volumetric and protocol DDoS attacks against internet-facing workloads without building your own DDoS infrastructure. For design, consider which endpoints are supported, how it complements AWS WAF for application-layer controls, and how Shield Advanced features and pricing fit your risk and cost model.

## 🏷 Keywords

`DDoS protection` • `volumetric attack` • `network layer defense` • `AWS Shield Standard` • `AWS Shield Advanced` • `edge protection` • `CloudFront protection` • `Route 53 protection` • `Global Accelerator protection` • `load balancer protection` • `managed mitigation` • `internet-facing workloads`
