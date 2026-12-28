# Amazon CloudFront

`Amazon CloudFront is a content delivery network service that accelerates the distribution of web content by caching copies at edge locations worldwide. It works by routing user requests to the nearest edge location to reduce latency. It commonly sits in front of applications or websites to deliver static and dynamic content faster and more reliably.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Global content delivery + edge caching + low latency = Amazon CloudFront"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the physical infrastructure and the content delivery network platform, including edge locations and cache servers. AWS manages security and availability of the network and underlying hardware. AWS maintains the global network infrastructure and content caching systems.

**Customer responsibilities:** The customer configures distributions, origin servers, caching policies, content delivery features, and access controls. The customer secures content, monitors performance and usage, and manages invalidations and cache behaviors. The customer integrates CloudFront with origin services such as Amazon S3, Elastic Load Balancing, and custom HTTP servers.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and managed CloudFront platform. The customer is responsible for patching the origin servers, applications, and any backend services, including operating systems, runtimes, libraries, and applications running there.

## 🎯 Commonly Used With

- Amazon S3
- Elastic Load Balancing
- AWS WAF
- AWS Lambda
- Amazon Route 53

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User Browser or Client"]
    D["DNS Resolver"]
    R["Amazon Route 53"]
    CF["Amazon CloudFront"]
    OL["Origin Load Balancer or Server"]
    S3["Amazon S3 Bucket"]
    U --> D
    D --> R
    U --> CF
    CF --> OL
    CF --> S3
```

## 💡 Top 5 Features

- Global edge locations for low latency content delivery near users
- Caching of static and dynamic content to reduce origin load and improve response times
- Support for HTTPS with customizable SSL/TLS certificates for secure content delivery
- Integration with AWS WAF to protect against common web exploits
- Lambda@Edge for running code closer to users to modify requests and responses

## ✅ Top 5 Use Cases

- Delivering static website assets such as images, videos, and CSS files globally with low latency
- Accelerating API responses by caching frequently accessed data at edge locations
- Serving live and on-demand video streaming securely and at scale
- Distributing software downloads or patches efficiently to global customers
- Protecting web applications with integrated AWS WAF and DDoS mitigation

## 🏗 Architecture Placement

Amazon CloudFront sits at the edge of the AWS network architecture between end users and the origin servers or storage resources. User requests resolve DNS entries that point to CloudFront edge locations, which cache content or forward requests to the origin. It connects to AWS origins like Amazon S3 buckets, Elastic Load Balancers, or custom web servers. CloudFront operates globally with edge locations to reduce latency and improve content delivery speed.

## 🌍 5 Real-World Examples

- A media company uses Amazon CloudFront to stream video content globally with low latency and high availability.
- An e-commerce retailer leverages CloudFront to deliver website assets quickly to customers worldwide for improved user experience.
- A financial services firm distributes large software updates and patches through CloudFront to their clients with security controls.
- A healthcare provider protects web applications by integrating CloudFront with AWS WAF to monitor and block malicious traffic.
- A technology company accelerates API requests for mobile applications by caching responses at CloudFront edge locations.

## 🎓 AWS Exam Clues

- Content delivery service using global edge locations to reduce latency
- Caching of static and dynamic web content to reduce origin load
- Works with Amazon S3 to distribute website assets
- Supports HTTPS with customizable SSL certificates
- Integrates with AWS WAF for web application protection

## 📝 Quick Revision

> Amazon CloudFront is a global content delivery network that caches content close to users for faster delivery. Use it to improve website performance, reduce origin load, and secure content delivery. Access control is managed through AWS permissions and origin configurations; charges depend on data transferred out and number of requests.

## 🏷 Keywords

`Content Delivery Network` • `Edge Locations` • `Caching` • `Origin Server` • `Distribution` • `Lambda@Edge` • `HTTPS` • `SSL/TLS` • `AWS WAF Integration` • `Global Network` • `Static Content` • `Dynamic Content`
