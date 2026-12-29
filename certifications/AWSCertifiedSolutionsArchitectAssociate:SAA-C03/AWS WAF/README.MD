# AWS WAF

`AWS WAF is a managed web application firewall that inspects HTTP and HTTPS requests before they reach your applications. It lets you define rules to block, allow, or count requests based on conditions such as IP reputation, headers, URI, or body contents. It typically sits in front of Amazon CloudFront, Application Load Balancers, or Amazon API Gateway to protect public web and API endpoints.`

## 🗂 Resource Category

Security, Identity, and Compliance • Networking and Content Delivery

## 🧠 Exam Memory Hook

> **Think: "Layer 7 web and API filtering in front of CloudFront, ALB, or API Gateway = AWS WAF"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying AWS WAF service infrastructure, control plane, and data plane at the network and hypervisor layers. AWS manages capacity, scaling, and availability of the WAF engines deployed on supported integrations such as CloudFront, Application Load Balancer, and API Gateway. AWS patches and maintains the WAF service software itself, managed rule group infrastructure, and the systems that process and evaluate web requests against rules.

**Customer responsibilities:** The customer designs and configures web ACLs, rules, rule groups, and associations with CloudFront distributions, load balancers, or API Gateway APIs. The customer is responsible for defining security policies, tuning rule thresholds, managing custom signatures, and selecting managed rule groups to match application risk. The customer monitors WAF logs and metrics, investigates blocked or allowed traffic, integrates alerts, and updates rules as applications change. The customer also secures the protected applications, underlying compute resources, and IAM permissions used to administer AWS WAF.

**Patching responsibilities:** AWS patches the physical infrastructure, network devices, hypervisors, and the managed AWS WAF service software. There is no customer-managed operating system or runtime layer within AWS WAF itself. The customer patches any operating systems, web servers, application frameworks, and code running behind CloudFront, Application Load Balancers, API Gateway, or other protected resources. The customer also maintains and updates any supporting security tooling or automation that reacts to AWS WAF findings or logs.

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
    DNS["Amazon Route 53 (DNS)"]
    CF["Amazon CloudFront (CDN)"]
    WAF["AWS WAF (web ACL)"]
    ALB["Application Load Balancer"]
    API["Amazon API Gateway"]
    APP["Application layer (EC2, containers, or serverless)"]

    U --> DNS
    DNS --> CF
    CF --> WAF
    WAF --> ALB
    WAF --> API
    ALB --> APP
    API --> APP
```

## 💡 Top 5 Features

- Rule-based inspection of HTTP and HTTPS requests at layer 7 allows you to block, allow, or count traffic based on IPs, headers, URIs, query strings, or body attributes.
- Managed rule groups maintained by AWS and AWS Marketplace sellers provide prebuilt protections against common vulnerabilities, reducing the need to author every rule manually.
- Rate-based rules let you detect and mitigate high-volume request patterns, which can help with simple denial-of-service style bursts at the application layer.
- Integration with Amazon CloudFront, Application Load Balancers, and Amazon API Gateway enables centralized web protection close to the edge or at the entry point to your applications.
- Logging and metrics for allowed, blocked, and counted requests integrate with CloudWatch and other analytics tools, supporting visibility, tuning, and incident response.

## ✅ Top 5 Use Cases

- Protecting internet-facing web applications behind an Application Load Balancer from common web exploits when you need rule-based filtering close to the application.
- Securing REST and HTTP APIs published through Amazon API Gateway by blocking malicious patterns without changing the API implementation.
- Adding an inspection layer in front of CloudFront-distributed content to handle IP reputation-based blocking and request validation at the edge.
- Enforcing geographic or IP-based access controls for compliance-sensitive front-end applications while keeping logic out of the application code.
- Mitigating application-layer floods by rate-limiting or temporarily blocking high-frequency sources while backend infrastructure remains constrained.

## 🏗 Architecture Placement

AWS WAF typically sits logically in front of web and API entry points such as CloudFront distributions, Application Load Balancers, and Amazon API Gateway endpoints. Clients resolve DNS and send HTTP or HTTPS requests, which are inspected by AWS WAF before being forwarded to the application. It operates at the application layer, evaluating traffic against rules but not terminating TLS or hosting application code. Its behavior depends on how web ACLs are associated with supported resources and on the configured rule actions.

## 🌍 5 Real-World Examples

- A financial services portal fronted by CloudFront and an Application Load Balancer uses AWS WAF managed rule groups to reduce exposure to common web attacks and suspicious IP ranges.
- A healthcare provider protects patient-facing APIs on Amazon API Gateway with AWS WAF rules that block requests failing strict header and parameter validation, supporting regulatory requirements.
- A retail e-commerce site uses AWS WAF rate-based rules on its Application Load Balancer to limit abusive checkout traffic during peak sales events while allowing genuine customers through.
- A media streaming service adds AWS WAF in front of CloudFront to block traffic from known bad IP reputation lists and to enforce geographic access policies for licensing reasons.
- A government information portal secures its public website by combining AWS WAF custom rules with logging to analyze attack patterns and refine protections over time.

## 🎓 AWS Exam Clues

- Requirement mentions protecting HTTP or HTTPS traffic for CloudFront, Application Load Balancer, or API Gateway using customizable rules at layer 7, which points to AWS WAF.
- Scenario describes blocking specific IP ranges, countries, user-agents, or URI patterns before they hit the application servers, indicating a web application firewall need.
- Question mentions managed rule groups for common vulnerabilities or integration with AWS Marketplace security rules, which aligns with AWS WAF features.
- Use case calls for counting or rate-limiting requests from abusive clients at the application layer rather than scaling backend infrastructure, suggesting AWS WAF rate-based rules.
- Design asks for logging of allowed and blocked web requests for security analytics and tuning, in conjunction with CloudFront or ALB, which is a common AWS WAF pattern.

## 📝 Quick Revision

> AWS WAF is a managed web application firewall that filters HTTP and HTTPS traffic before it reaches CloudFront, Application Load Balancers, or API Gateway. Use it when you need rule-driven, application-layer protection against malicious or unwanted web requests without modifying your application code. Consider where to associate web ACLs, how rule evaluation affects latency, and the cost impact of inspected request volume and managed rule group usage.

## 🏷 Keywords

`web ACL` • `managed rule groups` • `custom rules` • `rate-based rules` • `IP sets` • `geo match conditions` • `string match` • `size constraint` • `CloudFront integration` • `ALB integration` • `API Gateway protection` • `web request logging`
