# Amazon CloudFront

`Amazon CloudFront is a global content delivery network (CDN) that caches content at AWS edge locations close to users. It accelerates delivery of static, dynamic, and streaming content from origins such as HTTP servers, Amazon S3, and load balancers. It typically sits in front of your application endpoints to reduce latency, offload origin traffic, and enforce edge security controls.`

## 🗂 Resource Category

Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Global cache at the edge + accelerated, protected content delivery = Amazon CloudFront"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the global CloudFront edge network, including physical infrastructure, edge locations, hardware, and the CloudFront service control plane. AWS manages routing of user requests to edge locations, the propagation of CloudFront distributions and cache behaviors, TLS termination at the edge when configured, and the underlying software platform that performs caching and content delivery. AWS patches and maintains the infrastructure and managed software stack that runs CloudFront functionality, health monitoring of edge locations, and global network connectivity.

**Customer responsibilities:** The customer designs and configures CloudFront distributions, origins, cache behaviors, security settings, and price classes based on workload requirements. The customer configures TLS certificates and DNS aliases, controls access via origin access identities or controls, signed URLs or signed cookies, and security integrations such as AWS WAF and custom headers. The customer secures and maintains origin resources (for example, S3 bucket policies or application servers), monitors CloudFront logs and metrics, tunes cache policies and invalidations, and manages application-layer security, data protection, and compliance at the origin and in the content itself.

**Patching responsibilities:** AWS patches the physical network, servers, and the CloudFront edge software platform, including the TLS implementation and CDN runtime at edge locations. There is no guest operating system for the customer to manage within CloudFront, as it is a fully managed edge service. The customer remains responsible for patching any origin resources such as Amazon EC2 instances, containers, on-premises servers, or web applications, including their operating systems, web servers, frameworks, and libraries. The customer also maintains and updates any client-side code, static assets, or API implementations that CloudFront distributes.

## 🎯 Commonly Used With

- Amazon S3
- Elastic Load Balancing
- Amazon Route 53
- AWS WAF
- AWS Shield

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User (browser/mobile)"]
    DNS["DNS resolver"]
    R53["Amazon Route 53"]
    CF["Amazon CloudFront distribution"]
    S3["Amazon S3 (static content origin)"]
    ALB["Application Load Balancer (API/web origin)"]
    EC2["Amazon EC2 / containers / serverless app"]

    U --> DNS
    DNS --> R53
    R53 --> U
    U --> CF
    CF --> S3
    CF --> ALB
    ALB --> EC2
```

## 💡 Top 5 Features

- Global edge caching reduces latency by serving frequently requested objects from geographically closer edge locations rather than always from the origin.
- Cache behaviors and path-based routing allow different URLs or path patterns to use different origins, TTLs, and security settings to match varied content types and performance needs.
- Origin access controls and related mechanisms can restrict direct access to origins such as Amazon S3, ensuring content is delivered only through CloudFront for better security and control.
- Signed URLs and signed cookies enable time-limited and user-specific access to protected content at the edge without exposing the origin directly.
- Integration with AWS WAF and AWS Shield allows inspection and protection of HTTP and HTTPS traffic at the edge before it reaches application origins.

## ✅ Top 5 Use Cases

- Accelerating delivery of publicly accessible static assets such as images, JavaScript, and CSS from Amazon S3 to users around the world with lower latency and reduced origin load.
- Fronting an HTTP API or web application behind an Application Load Balancer to cache static responses and terminate TLS close to users while protecting origins.
- Distributing video-on-demand content with caching at the edge so that media playback is smoother for viewers in different regions while reducing repeated origin reads.
- Providing controlled download access to digital assets such as software packages or training materials using signed URLs or signed cookies for authorization at the edge.
- Protecting internet-facing applications by routing all traffic through CloudFront integrated with AWS WAF and origin access controls to reduce attack surface and absorb bursts of traffic.

## 🏗 Architecture Placement

Amazon CloudFront typically sits at the network edge in front of public-facing origins such as Amazon S3, load balancers, or on-premises HTTP servers, receiving user HTTP and HTTPS requests first. Users resolve a DNS name (often via Amazon Route 53) that points to the CloudFront distribution, and CloudFront then fetches content from the configured origins when needed and caches it at edge locations. It can integrate with security services like AWS WAF and AWS Shield at the edge and with identity or access controls applied at the origin or through signed requests. CloudFront operates as a global edge service rather than a VPC-local or regional-only component, but it connects back to regional or on-premises origins over the network.

## 🌍 5 Real-World Examples

- A media streaming provider uses Amazon CloudFront to cache video segments near viewers, reducing buffering during peak traffic and limiting load on centralized media servers.
- An online retail site delivers product images, style sheets, and client-side scripts through Amazon CloudFront from Amazon S3, improving page load times during seasonal sales spikes.
- A financial services portal places Amazon CloudFront in front of its HTTPS APIs behind an Application Load Balancer, reducing latency for global customers and limiting direct exposure of the origin network.
- A public sector information portal uses Amazon CloudFront with signed URLs to distribute large datasets to authorized researchers while controlling access duration and download paths.
- A technology education platform fronts its static site and dynamic content with Amazon CloudFront and AWS WAF, improving global responsiveness and filtering malicious traffic before it hits the application.

## 🎓 AWS Exam Clues

- Requirement mentions global low-latency delivery or caching of static and dynamic web content to users distributed across regions, pointing towards a CDN at AWS edge locations.
- Scenario describes offloading traffic from an S3 bucket or HTTP origin while restricting direct origin access, suggesting CloudFront with origin access controls or similar mechanisms.
- Need to enforce time-limited or user-specific access to files at the edge using URLs or cookies maps to CloudFront signed URLs or signed cookies rather than origin-only controls.
- Question highlights integration with AWS WAF or AWS Shield at the edge to inspect or protect HTTP or HTTPS requests before they reach application backends, indicating CloudFront in front.
- Design asks to improve performance for global users without changing the origin architecture and while using existing S3 or load balancer endpoints, which fits inserting CloudFront in front of those origins.

## 📝 Quick Revision

> Amazon CloudFront is AWS's global CDN that caches and delivers web, API, and media content from edge locations near users. Use it when you need lower latency, reduced origin load, or edge-layer security such as signed URLs and AWS WAF inspection. Consider cache behavior design, origin access controls, and cost drivers such as data transfer out and cache invalidations when planning production deployments.

## 🏷 Keywords

`CDN` • `edge locations` • `cache behavior` • `origin` • `TTL` • `signed URL` • `signed cookie` • `origin access control` • `global distribution` • `HTTP HTTPS` • `AWS WAF integration` • `data transfer`
