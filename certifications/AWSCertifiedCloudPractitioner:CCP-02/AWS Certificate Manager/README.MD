# AWS Certificate Manager

`AWS Certificate Manager (ACM) is a managed service that provisions, manages, and deploys public and private TLS/SSL certificates for use with AWS services and your internal resources. It handles certificate issuance and automatic renewal for supported integrations so you do not have to manually generate, upload, and rotate certificates. In a typical architecture it sits in front of or alongside your web-facing or internal endpoints, supplying certificates to load balancers, CloudFront distributions, or other integrated services.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Managed SSL/TLS certificates for AWS endpoints = AWS Certificate Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the ACM control plane, certificate storage, and the infrastructure that integrates ACM certificates with supported AWS services such as load balancers and CloudFront distributions. AWS manages the processes that request, validate, issue, and renew ACM-provided certificates from integrated certificate authorities, including automated renewal attempts for eligible certificates. AWS patches and maintains the underlying hardware, network, and service software that run ACM, as well as the integration logic that deploys certificates to supported AWS resources.

**Customer responsibilities:** The customer chooses which domain names to secure, initiates certificate requests, and completes required domain validation steps such as DNS or email validation where applicable. The customer attaches ACM certificates to supported resources like load balancers, CloudFront distributions, and API endpoints, and configures security policies such as minimum TLS versions on those integrated resources. The customer is responsible for managing any imported certificates they upload, including monitoring expiry, rotating them when required, and ensuring applications, DNS records, and IAM policies are correctly configured to use the certificates securely.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and managed ACM service software, including the internal components that handle certificate lifecycle and integrations. There is no guest operating system or runtime layer for the customer to patch within ACM itself, because it is consumed as a fully managed service. When certificates are used by customer-managed workloads (for example, installed on Amazon EC2 instances or on-premises servers after export where allowed), the customer remains responsible for patching those operating systems, web servers, libraries, and applications, as well as replacing or rotating any non-ACM-managed certificates they deploy.

## 🎯 Commonly Used With

- Elastic Load Balancing
- Amazon CloudFront
- Amazon API Gateway
- AWS Elastic Beanstalk
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User browser"]
    DNS["DNS (for example, Amazon Route 53)"]
    CF["Amazon CloudFront (CDN)"]
    ALB["Application Load Balancer"]
    ACM["AWS Certificate Manager (certificates)"]
    APP["Application (for example, Amazon EC2 or AWS Fargate)"]

    U --> DNS
    DNS --> CF
    CF --> ALB
    ALB --> APP
    ACM --> CF
    ACM --> ALB
```

## 💡 Top 5 Features

- Managed provisioning of public TLS/SSL certificates for your domains without requiring you to directly interact with external certificate authorities in many common cases.
- Automatic renewal of eligible ACM-issued certificates and deployment of renewed certificates to integrated AWS resources, reducing manual rotation tasks.
- Support for importing existing certificates so you can centralize certificate management for some workloads within AWS accounts.
- Integration with services such as Elastic Load Balancing and Amazon CloudFront so you can attach certificates through their configuration instead of managing keys directly on servers.
- Support for private certificates through AWS Certificate Manager Private Certificate Authority, enabling internal TLS for private services when configured.

## ✅ Top 5 Use Cases

- Securing HTTPS access to websites hosted behind an Application Load Balancer by attaching ACM-issued certificates to the load balancer listener.
- Encrypting traffic to a content delivery network by using ACM certificates with an Amazon CloudFront distribution for custom domain names.
- Providing TLS for REST APIs hosted on Amazon API Gateway so clients connect securely over HTTPS using a custom domain.
- Centralizing management of TLS certificates for multiple web applications within one AWS account to reduce manual tracking of certificate expirations.
- Using private certificates from an integrated private certificate authority to secure internal services that are not exposed to the public internet.

## 🏗 Architecture Placement

AWS Certificate Manager sits at the security layer that provides TLS/SSL certificates to other AWS resources rather than directly handling application traffic itself. It is typically used by services such as Elastic Load Balancing, Amazon CloudFront, and Amazon API Gateway, which request or reference certificates from ACM to terminate HTTPS connections. Applications and clients do not call ACM directly during normal traffic flow; instead, they connect to endpoints that have ACM certificates attached. ACM operates at the account and Region level for most operations, with certificates then bound to regional or global services depending on integration support.

## 🌍 5 Real-World Examples

- A retail company hosts its ecommerce site behind an Application Load Balancer and uses AWS Certificate Manager to provide and automatically renew the HTTPS certificate, reducing operational overhead.
- A media streaming platform configures custom domains on Amazon CloudFront and uses ACM certificates so viewers securely access content without the team managing certificate renewals manually.
- A government agency exposes public APIs via Amazon API Gateway and attaches ACM certificates to ensure all external clients connect securely over HTTPS to the API endpoints.
- A healthcare provider runs internal tools in a private network and uses private certificates from ACM integrated with a private certificate authority to secure staff access to internal web portals.
- A software-as-a-service vendor deploys multiple tenant-specific domains across several load balancers and centralizes certificate requests and renewals through ACM for consistent management.

## 🎓 AWS Exam Clues

- The scenario mentions needing HTTPS or TLS for an AWS-managed endpoint like a load balancer or CloudFront distribution without managing certificates manually.
- There is a requirement for automatic renewal of public SSL/TLS certificates used by AWS services with minimal operational effort.
- The question refers to importing existing certificates into AWS and managing their lifecycle centrally in the account.
- The scenario describes securing internal or private services with certificates issued by an internal certificate authority integrated with AWS.
- You see wording about managing certificates but not directly about generating keys or installing them on EC2 instances or on-premises servers.

## 📝 Quick Revision

> AWS Certificate Manager is a managed service for provisioning, managing, and deploying TLS/SSL certificates for AWS resources and some internal workloads. Use it when you need HTTPS or other TLS encryption on AWS-managed endpoints and want AWS to handle issuance and renewal where possible. Focus on who manages certificate lifecycle, how it integrates with services like load balancers and CloudFront, and whether you are using ACM-issued or imported certificates for responsibility boundaries.

## 🏷 Keywords

`TLS certificate` • `SSL certificate` • `HTTPS` • `Domain validation` • `Automatic renewal` • `Public certificate` • `Private certificate` • `Imported certificate` • `Custom domain` • `Key management` • `Load balancer integration` • `CloudFront integration`
