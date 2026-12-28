# AWS WAF

`AWS WAF is a managed web application firewall that filters and monitors HTTP and HTTPS requests to your web applications and APIs. It works by evaluating web requests against rules you configure to block, allow, or count specific traffic patterns. It typically sits in front of services such as Application Load Balancers, Amazon CloudFront, or Amazon API Gateway to help protect them from common web exploits.`

## 🗂 Resource Category

Security, Identity, and Compliance • Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Protect HTTP/HTTPS for apps and APIs with rules-based filtering = AWS WAF"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and patches the AWS WAF service infrastructure, including the global rule evaluation engine and control plane APIs. AWS secures and maintains the physical data centers, networking, and underlying compute resources running AWS WAF, as well as the managed service software that processes web requests against configured rules. AWS is responsible for the durability and availability of the managed rule groups it publishes and keeps these managed rules updated as threats evolve.

**Customer responsibilities:** The customer is responsible for deciding which resources (such as CloudFront distributions, Application Load Balancers, and API Gateway APIs) to protect with AWS WAF and for attaching web ACLs to those resources. The customer designs, configures, and maintains web ACLs, rules, rule groups, IP sets, and labels to match their application’s security requirements and risk tolerance. The customer manages IAM access to AWS WAF, monitors logs and metrics, responds to security events, and tests rules to avoid unintended blocking of legitimate traffic.

**Patching responsibilities:** AWS patches and maintains the underlying hardware, hypervisor, and managed AWS WAF service components that inspect and filter web requests. There is no guest operating system for the customer to patch within AWS WAF, because it is a fully managed service. Customers remain responsible for patching their protected applications and back-end services (for example, EC2 instances or containers behind a load balancer) and for updating any custom logic or integrations that react to AWS WAF findings. Customers also update their own custom rule sets and any third-party rule groups they subscribe to when changes are required.

## 🎯 Commonly Used With

- Amazon CloudFront
- Elastic Load Balancing
- Amazon API Gateway
- AWS Shield
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User browser or mobile app"]
    D["DNS resolver"]
    R53["Amazon Route 53"]
    CF["Amazon CloudFront"]
    WAF["AWS WAF (web ACL)"]
    ALB["Application Load Balancer"]
    API["Amazon API Gateway"]
    APP["Application instances or containers"]
    CW["Amazon CloudWatch (metrics/logs)"]

    U --> D
    D --> R53
    R53 --> CF
    CF --> WAF
    WAF --> ALB
    WAF --> API
    ALB --> APP
    API --> APP
    WAF --> CW
```

## 💡 Top 5 Features

- Lets you define web access control lists (web ACLs) with rules that allow, block, or count requests based on conditions such as IP addresses, HTTP headers, and query strings.
- Provides managed rule groups maintained by AWS that help protect against common threats such as SQL injection and cross-site scripting, reducing the need to build all rules from scratch.
- Supports rate-based rules that can be used to limit request rates from specific IPs and help mitigate simple denial-of-service style traffic at the application layer.
- Integrates with services such as Amazon CloudFront, Application Load Balancer, and Amazon API Gateway so inspection happens close to where web traffic enters your AWS environment.
- Generates detailed logs of inspected web requests that you can send to logging and analytics services for monitoring, troubleshooting, and security investigations.

## ✅ Top 5 Use Cases

- Protecting public web applications behind an Application Load Balancer from common web exploits without changing the application code.
- Adding rule-based filtering in front of APIs hosted on Amazon API Gateway to block malicious patterns or enforce basic request sanity checks.
- Reducing the impact of high-traffic events such as credential stuffing or web scraping by using rate-based rules and IP-based blocking.
- Applying centralized web security policies to multiple CloudFront distributions so different websites share consistent protection.
- Creating custom rules to block known bad user agents or geographies while allowing legitimate users to reach e-commerce or banking portals.

## 🏗 Architecture Placement

AWS WAF typically sits at the edge or at the front door of your application, inspecting HTTP and HTTPS requests before they reach your web servers or APIs. It is attached to resources such as Amazon CloudFront distributions, Application Load Balancers, and Amazon API Gateway REST or HTTP APIs. End users send requests to these front-end services, which invoke AWS WAF to evaluate the requests against your configured rules before forwarding allowed traffic to back-end compute like Amazon EC2, containers, or serverless functions. Logs and metrics from AWS WAF can then be sent to monitoring or analytics services for visibility and incident response.

## 🌍 5 Real-World Examples

- A retail company places AWS WAF in front of its CloudFront distribution for its online store to block common injection attacks and reduce fraud-related traffic.
- A financial services provider uses AWS WAF with an Application Load Balancer to enforce strict input validation rules on customer portals without modifying the underlying application code.
- A media streaming platform protects its public APIs published through Amazon API Gateway by using AWS WAF rules to detect and block automated scraping traffic.
- A healthcare organization integrates AWS WAF with CloudFront for its patient portal, using managed rule groups to strengthen protection for internet-facing endpoints.
- A SaaS provider applies a shared AWS WAF web ACL across multiple customer-facing applications behind different load balancers to keep a consistent security posture.

## 🎓 AWS Exam Clues

- Scenario mentions protecting HTTP or HTTPS web applications or APIs from SQL injection, cross-site scripting, or similar web exploits at the edge or load balancer layer.
- Requirement is to block or allow specific web requests based on attributes such as IP, headers, URI paths, or query strings without changing backend code.
- Question refers to using managed rule groups maintained by AWS for common web threats instead of building every rule manually.
- Need to apply web security rules to CloudFront distributions, Application Load Balancers, or Amazon API Gateway as part of a layered security approach.
- Clue mentions rate-based rules to limit the number of requests from a single IP address as part of mitigating high-volume unwanted web traffic.

## 📝 Quick Revision

> AWS WAF is a managed web application firewall that filters HTTP and HTTPS requests before they reach your web apps and APIs. Use it when you need rule-based protection against common web exploits or to control specific traffic patterns at CloudFront, Application Load Balancer, or API Gateway. Key considerations include designing effective rules, managing IAM access, monitoring logs and metrics, and understanding that charges are influenced by the number of web ACLs, rules, and processed requests.

## 🏷 Keywords

`web ACL` • `managed rule groups` • `SQL injection protection` • `cross-site scripting protection` • `rate-based rules` • `IP set` • `rule group` • `request filtering` • `Layer 7 protection` • `CloudFront integration` • `ALB integration` • `API Gateway integration`
