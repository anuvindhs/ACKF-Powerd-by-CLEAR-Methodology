# AWS Shield

`AWS Shield is a managed Distributed Denial of Service (DDoS) protection service for applications running on AWS. It monitors network traffic to protected AWS resources and helps detect and mitigate DDoS attacks. It typically sits in front of internet-facing endpoints that use services such as Elastic Load Balancing, Amazon CloudFront, and Amazon Route 53.`

## 🗂 Resource Category

Security, Identity, and Compliance • Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Managed DDoS protection for AWS endpoints = AWS Shield"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the AWS Shield detection and mitigation platform, including the global network infrastructure and systems used to identify and absorb DDoS traffic. AWS manages the integration of Shield with supported edge and networking services such as Amazon CloudFront, Elastic Load Balancing, and Amazon Route 53. AWS patches and secures the underlying hardware, software, and analytics engines that run the Shield service.

**Customer responsibilities:** The customer decides which resources to protect with AWS Shield, and for AWS Shield Advanced configures protections such as resource onboarding, protection groups, and application layer DDoS detection settings. The customer designs the application architecture to be resilient, configures security groups, network ACLs, and AWS WAF rules where needed, and monitors security dashboards and alerts. The customer remains responsible for incident response decisions, tuning protections, and coordinating with AWS Support for Shield Advanced during events when required.

**Patching responsibilities:** AWS is responsible for patching the physical infrastructure, network devices, and the managed Shield service software used for DDoS detection and mitigation. There is no guest operating system for the customer to manage within AWS Shield itself because it is consumed as a managed security service. The customer remains responsible for patching any operating systems, web servers, and application code running on protected resources such as Amazon EC2 instances, containers, or on-premises systems behind AWS endpoints.

## 🎯 Commonly Used With

- Amazon CloudFront
- Elastic Load Balancing
- Amazon Route 53
- AWS WAF
- Amazon VPC

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Internet users"]
    DNS["Amazon Route 53"]
    CF["Amazon CloudFront"]
    SH["AWS Shield (DDoS protection)"]
    WAF["AWS WAF (optional)"]
    ALB["Application Load Balancer"]
    APP["Amazon EC2 or container-based app"]

    U --> DNS
    DNS --> CF
    U --> CF
    CF --> SH
    SH --> WAF
    WAF --> ALB
    ALB --> APP
```

## 💡 Top 5 Features

- Provides always-on DDoS detection and mitigation for supported AWS services without requiring customers to deploy or manage separate DDoS appliances.
- Includes AWS Shield Standard automatically for supported resources to help protect against common infrastructure-layer DDoS attacks.
- Offers AWS Shield Advanced with additional detection capabilities, protections for more resource types, and access to specialized support for DDoS events.
- Integrates with services such as Amazon CloudFront, Elastic Load Balancing, and Amazon Route 53 so that DDoS protection is applied close to the network edge.
- Provides visibility into DDoS events and metrics through the AWS management interfaces so customers can review detected activity and protections.

## ✅ Top 5 Use Cases

- Protecting public web applications on Elastic Load Balancing from volumetric DDoS attacks that try to overwhelm network or transport layers.
- Defending content distribution fronted by Amazon CloudFront against large-scale traffic floods that could otherwise impact availability.
- Reducing DDoS risk for public DNS hosted on Amazon Route 53 by using Shield protections on Route 53 resources.
- Enhancing the security posture of APIs exposed through edge or regional endpoints by adding managed DDoS protection on their front-end services.
- Supporting compliance and risk management requirements that call for documented DDoS protection on internet-facing workloads hosted on AWS.

## 🏗 Architecture Placement

AWS Shield operates at the network and edge layers in front of supported AWS services, typically around Amazon CloudFront, Elastic Load Balancing, Amazon Route 53, and some other public-facing endpoints. Internet traffic destined for these endpoints passes through AWS infrastructure where Shield monitors and helps mitigate DDoS attacks before they reach the protected resources. It is not deployed inside a VPC; instead, it is integrated with AWS networking and content delivery services that sit at or near the AWS edge. Applications, APIs, and websites behind these endpoints benefit from Shield protections without changing their internal architecture.

## 🌍 5 Real-World Examples

- A retail company hosts its e-commerce site behind an Application Load Balancer and relies on AWS Shield to help absorb large DDoS floods during seasonal sales events, supporting uptime.
- A media streaming provider uses Amazon CloudFront with AWS Shield to help protect against volumetric attacks that target its video distribution endpoints, maintaining customer access.
- A financial services firm secures public APIs through Elastic Load Balancing and integrates AWS Shield to reduce DDoS risk as part of its regulatory-driven availability requirements.
- A public sector portal exposes citizen services via CloudFront and Route 53 and uses AWS Shield to strengthen protection against large-scale network-based disruptions.
- An education provider delivering online exams uses AWS Shield with CloudFront to help protect exam delivery endpoints from DDoS attempts that could interrupt testing windows.

## 🎓 AWS Exam Clues

- Requirement mentions managed DDoS protection for internet-facing AWS resources such as CloudFront, Elastic Load Balancing, or Route 53.
- Scenario describes large-scale traffic floods or Distributed Denial of Service attacks impacting availability of a web application hosted on AWS.
- Question contrasts detecting malicious behavior versus absorbing network floods, and the requirement is specifically about DDoS mitigation rather than threat detection analytics.
- Customer wants DDoS protection integrated into AWS edge and networking services without deploying and patching their own DDoS appliances or firewalls.
- Requirement mentions differentiating basic included DDoS protection from an optional advanced DDoS protection tier with additional support and features.

## 📝 Quick Revision

> AWS Shield is a managed DDoS protection service for internet-facing resources running on AWS, integrated with key edge and networking services. Use it when you need protection against large-scale network or transport-layer attacks without operating your own DDoS infrastructure. You manage which resources are protected and your application security controls, while AWS runs and patches the Shield platform; costs depend on whether you use the included standard protections or optional advanced tier.

## 🏷 Keywords

`DDoS protection` • `network-layer attacks` • `volumetric attacks` • `AWS edge integration` • `internet-facing endpoints` • `Shield Standard` • `Shield Advanced` • `availability protection` • `Route 53 protection` • `CloudFront protection` • `Elastic Load Balancing protection` • `managed security service`
