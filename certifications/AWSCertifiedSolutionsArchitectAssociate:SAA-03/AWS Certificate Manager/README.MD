# AWS Certificate Manager

`AWS Certificate Manager (ACM) is a managed service that provisions, stores, and renews public and private TLS/SSL certificates for use with integrated AWS resources. It handles the certificate lifecycle so applications can use HTTPS or TLS without you manually managing keys and certificates. It typically sits between your domain validation mechanisms and front-end resources such as load balancers, CloudFront distributions, and API endpoints.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Managed TLS certificates for AWS endpoints = AWS Certificate Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the ACM control plane, including the infrastructure that generates, stores, and distributes certificates and keys for the managed service. AWS manages integrations between ACM and supported services such as Elastic Load Balancing, Amazon CloudFront, and Amazon API Gateway so those endpoints can use ACM-issued certificates. AWS handles certificate issuance from supported certificate authorities, automated renewal for in-use certificates, and durability of stored certificates within the service.

**Customer responsibilities:** The customer chooses where and how certificates are used, including selecting domains, performing required DNS or email validation, and attaching certificates to resources such as load balancers or distributions. The customer manages IAM permissions to control who can request, import, or use certificates, and must design network, application, and data protection controls that rely on those certificates. The customer remains responsible for domain ownership, rotating or revoking imported certificates when needed, and monitoring certificate expiry and validation status as part of operations.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and service platform that hosts ACM, including any internal operating systems, runtimes, and cryptographic modules used by the service. There is no guest operating system for the customer to patch within ACM itself, but the customer must patch and maintain any applications, web servers, or runtimes that terminate TLS using certificates obtained from ACM. The customer is responsible for updating application libraries and dependencies that consume certificates, while AWS is responsible for updating the ACM-managed certificate handling mechanisms and integrations with other managed AWS services.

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
    D["Public DNS resolver"]
    R53["Amazon Route 53"]
    CF["Amazon CloudFront"]
    ALB["Application Load Balancer"]
    ACM["AWS Certificate Manager"]
    APP["Application (EC2, containers, or serverless)"]

    U --> D
    D --> R53
    U --> CF
    CF --> ALB
    ALB --> APP
    ACM --> CF
    ACM --> ALB

    %% Explanation: the user's browser resolves the domain, connects over HTTPS to CloudFront or the load balancer, which presents a TLS certificate managed by ACM.
```

## 💡 Top 5 Features

- Managed provisioning of public TLS certificates for eligible domain names, reducing manual certificate requests and installation effort.
- Automatic renewal of ACM-issued certificates attached to supported AWS resources, lowering the risk of outages from expired certificates.
- Support for importing third-party certificates, enabling centralised storage and lifecycle tracking of externally obtained certificates.
- Integration with services such as Elastic Load Balancing, Amazon CloudFront, and Amazon API Gateway, simplifying HTTPS configuration on those endpoints.
- Support for private certificates through AWS Certificate Manager Private Certificate Authority, enabling internal TLS for private services when combined with that separate service.

## ✅ Top 5 Use Cases

- Securing inbound HTTPS traffic to internet-facing load balancers when a team wants automated certificate issuance and renewal for custom domains.
- Configuring TLS for a public API on Amazon API Gateway so clients can connect securely using a custom domain without managing certificate files manually.
- Providing HTTPS for a global content delivery layer on Amazon CloudFront where certificates must be consistently deployed across edge locations via an AWS-managed process.
- Centralising management of imported organisation-wide certificates so multiple teams can attach them to different AWS resources while enforcing IAM-based access control.
- Issuing and managing certificates for internal services when combined with AWS Certificate Manager Private Certificate Authority to meet enterprise encryption requirements.

## 🏗 Architecture Placement

AWS Certificate Manager is an account-level regional service (with specific behaviours for global services such as CloudFront) that sits alongside resources needing TLS certificates. It does not receive typical application traffic; instead, integrated services such as load balancers, API Gateways, and CloudFront distributions reference certificates stored in ACM when terminating TLS connections. DNS, clients, and applications interact with endpoints like load balancers or distributions, which in turn use ACM-managed certificates for encryption. Failure boundaries typically relate to certificate availability, validation, or expiry affecting the endpoints that depend on those certificates.

## 🌍 5 Real-World Examples

- A retail company secures its e-commerce site behind an Application Load Balancer using ACM-issued certificates, reducing operational effort during frequent domain or environment changes.
- A financial services provider exposes a REST API via Amazon API Gateway with ACM-managed certificates for custom domains, helping support encrypted client traffic without handling certificate files.
- A healthcare organisation distributes patient-facing web applications through Amazon CloudFront, using ACM to manage TLS for multiple subdomains in a controlled and repeatable way.
- A media streaming platform imports existing organisation-approved certificates into ACM so DevOps teams can attach them to new environments while maintaining central security oversight.
- A government agency combines ACM with a private certificate authority to issue certificates for internal microservices, enabling encrypted traffic within VPCs under a consistent policy.

## 🎓 AWS Exam Clues

- Requirement mentions automatic renewal of HTTPS certificates on load balancers or CloudFront without manual certificate file handling.
- Scenario stresses securing custom domains for API Gateway or CloudFront distributions using a managed AWS solution for TLS.
- Question refers to centralising certificate management and permissions for multiple teams within an AWS account or across environments.
- Design requires encrypting traffic in transit while minimising operational overhead compared with manually provisioning and rotating certificates.
- Requirement mentions integrating with a private certificate authority for internal services while still using AWS-managed certificate deployment and storage.

## 📝 Quick Revision

> AWS Certificate Manager provides managed TLS/SSL certificate provisioning, storage, and renewal for integrated AWS services and imported certificates. Use it whenever you need HTTPS or TLS on AWS-managed endpoints without manually handling certificate files. Key considerations include domain validation, regional scope versus global services like CloudFront, and ensuring endpoints stay attached to valid, non-expired certificates.

## 🏷 Keywords

`TLS termination` • `HTTPS certificates` • `Public certificates` • `Private certificates` • `Certificate import` • `Certificate renewal` • `Domain validation` • `Custom domain` • `Elastic Load Balancing integration` • `CloudFront integration` • `API Gateway integration` • `Centralised certificate management`
