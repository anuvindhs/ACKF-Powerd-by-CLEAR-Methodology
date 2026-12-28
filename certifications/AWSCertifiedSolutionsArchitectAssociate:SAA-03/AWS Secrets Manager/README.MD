# AWS Secrets Manager

`AWS Secrets Manager is a managed service for securely storing, rotating, and retrieving secrets such as database passwords, API keys, and OAuth tokens. Applications call it via SDK, CLI, or the console instead of hard-coding credentials or keeping them in configuration files. It typically sits alongside your application and identity services to centralize secret management and auditing.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Centralized encrypted secrets + automatic rotation via Lambda = AWS Secrets Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates the Secrets Manager control plane, data plane, and underlying infrastructure including storage systems, networking, and service runtimes. AWS manages and patches the physical hardware, hypervisors, and internal managed components that store and encrypt secrets. AWS provides the integration with AWS KMS for encryption at rest, API endpoints, service availability, and access logging hooks to services such as CloudTrail. AWS secures the underlying service environment and enforces IAM-based access controls as configured by the customer.

**Customer responsibilities:** The customer designs and configures secret names, values, and metadata, including choosing which secrets to store and how they are organized. The customer defines IAM policies, resource policies, and resource-based permissions that control who and what can read, write, or rotate secrets. The customer writes and maintains any rotation Lambda functions, tests rotation workflows with their target systems, and ensures applications correctly retrieve and cache secrets. The customer monitors access patterns, configures alarms on suspicious activity, and integrates secrets usage into their security operations and change management processes.

**Patching responsibilities:** AWS patches the physical infrastructure, underlying operating systems, and the Secrets Manager service platform and runtimes that process API requests and store encrypted secrets. There is no customer-accessible guest operating system for the managed service components, so OS-level patching for the service itself is not applicable to the customer. The customer patches any AWS Lambda functions used for rotation logic, including runtimes, libraries, and application code. The customer also patches the applications and services (such as databases, microservices, or containers) that consume secrets, including their operating systems if they run on Amazon EC2 or other compute services.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- AWS Key Management Service
- AWS Lambda
- Amazon RDS
- Amazon ECS

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DEV["Developer / CI pipeline"]
    APP["Application code"]
    SM["AWS Secrets Manager"]
    KMS["AWS Key Management Service (encryption keys)"]
    LAMBDA["AWS Lambda (rotation function)"]
    DB["Amazon RDS (database)"]
    CW["Amazon CloudWatch (logs/alarms)"]

    DEV --> APP
    APP --> SM
    SM --> KMS
    SM --> DB
    SM --> LAMBDA
    LAMBDA --> DB
    SM --> CW
```

## 💡 Top 5 Features

- Managed, encrypted secret storage that removes the need to hard-code credentials, reducing the risk of credential leakage and simplifying secure configuration.
- Native integration with AWS KMS for encryption at rest so you can control keys, key policies, and cryptographic separation of environments.
- Built-in support for automatic rotation of certain types of secrets using AWS Lambda, reducing manual effort and the risk of long-lived credentials.
- Fine-grained access control using IAM policies and resource-based policies, allowing you to scope which principals and applications can access specific secrets.
- Versioning and auditing of secrets, enabling rollbacks to previous versions and analysis of when and how secrets were accessed for security investigations.

## ✅ Top 5 Use Cases

- Storing database credentials for Amazon RDS and retrieving them at runtime so applications no longer keep passwords in configuration files or environment variables.
- Managing API keys for third-party services while allowing automatic rotation through Lambda to meet security policies that require short-lived credentials.
- Centralizing application secrets across multiple microservices running on Amazon ECS or AWS Lambda to simplify secret distribution and reduce duplicated configuration.
- Segregating environment-specific secrets such as dev, test, and production with different IAM access boundaries to enforce least-privilege and separation of duties.
- Implementing a secret rotation strategy for legacy applications where direct integration is difficult by using Lambda to update back-end systems while keeping a consistent retrieval interface.

## 🏗 Architecture Placement

AWS Secrets Manager typically sits in the security and configuration layer of an AWS architecture, accessed programmatically by applications, functions, and automation tools. Workloads running on services such as Amazon EC2, AWS Lambda, Amazon ECS, or Amazon RDS request secrets from Secrets Manager over the AWS network using IAM-based authentication. Secrets Manager integrates with AWS KMS for encryption and with logging and monitoring services for visibility. It usually forms a separate security boundary from application code, so compromise of source code or configuration files does not automatically reveal stored secrets.

## 🌍 5 Real-World Examples

- A fintech platform stores database and API credentials in AWS Secrets Manager so its containerized microservices can retrieve short-lived secrets at startup, reducing manual key handling.
- A healthcare provider uses AWS Secrets Manager to rotate credentials for its patient record database via Lambda, helping align with internal security policies for credential lifetimes.
- A retail e-commerce site keeps payment gateway API keys in Secrets Manager and restricts access to specific IAM roles used by checkout services, limiting blast radius if a role is compromised.
- A media streaming service centralizes OAuth client secrets for multiple identity providers in Secrets Manager, simplifying updates across regional deployments without redeploying application code.
- A government analytics workload stores data ingestion tokens and SSH private keys as secrets and audits their access through CloudTrail to support security reviews and incident response.

## 🎓 AWS Exam Clues

- Requirement mentions secure, centralized storage for database passwords or API keys without hard-coding in code or configuration files, suggesting AWS Secrets Manager.
- Scenario calls for automatic rotation of secrets through AWS Lambda integration rather than manual updates, pointing to Secrets Manager instead of Amazon S3 or Parameter Store.
- Need for fine-grained IAM access controls and auditability around secret retrieval operations, indicating Secrets Manager as part of the secure architecture design.
- Question distinguishes between general configuration parameters and high-sensitivity credentials, where high-sensitivity credentials fit Secrets Manager while non-secret config might fit Parameter Store.
- Architecture requires integrating secret retrieval directly into application runtime on EC2, ECS, or Lambda using SDK calls with minimal custom plumbing, favoring AWS Secrets Manager.

## 📝 Quick Revision

> AWS Secrets Manager is a managed service for securely storing, encrypting, and rotating secrets such as passwords and API keys. Use it when you need centralized, auditable, and IAM-controlled access to sensitive credentials with optional automatic rotation via Lambda. Consider IAM design, rotation workflows, and KMS key management as core architecture and cost drivers.

## 🏷 Keywords

`secret rotation` • `encrypted secrets` • `KMS integration` • `database credentials` • `API keys` • `resource-based policy` • `versioned secrets` • `runtime retrieval` • `Lambda rotation function` • `centralized secret store` • `audited access` • `least privilege`
