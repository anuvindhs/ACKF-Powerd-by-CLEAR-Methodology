# AWS Secrets Manager

`AWS Secrets Manager is a managed service for securely storing, rotating, and retrieving secrets such as database passwords, API keys, and OAuth tokens. Applications retrieve secrets programmatically instead of hard-coding credentials. It typically sits between your applications and the resources they connect to, providing centralized, auditable secret management.`

## 🗂 Resource Category

Security, Identity, and Compliance • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Secure central store + automatic secret rotation for apps = AWS Secrets Manager"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying infrastructure, control plane, and managed storage that hold encrypted secrets for AWS Secrets Manager. AWS manages the service APIs, consoles, encryption integration with AWS Key Management Service, high-level service availability, and service-side software patches. AWS is responsible for patching the infrastructure, operating systems, and runtimes that host the Secrets Manager service itself.

**Customer responsibilities:** The customer decides which secrets to store, how they are named, tagged, and organized, and which AWS accounts and applications can access them using AWS Identity and Access Management policies and resource policies. The customer configures secret rotation, including rotation schedules and any rotation Lambda functions, and must ensure that secret values are correct and synchronized with target systems like databases or external APIs. Customers must monitor access using AWS CloudTrail and CloudWatch integrations, respond to security findings, and integrate the service into their application code and deployment processes.

**Patching responsibilities:** AWS patches the physical servers, networking, storage, hypervisor, and all operating systems and service software that run AWS Secrets Manager. There is no customer-managed guest operating system for the Secrets Manager control plane because it is a fully managed service. Customers are responsible for patching any compute resources that use secrets, such as Amazon EC2 instances, containers, Lambda functions (including rotation functions), and on-premises systems, as well as updating application libraries and code that integrate with Secrets Manager. Customers must also rotate or update secret values when application credentials change, even when using automated rotation workflows they configure.

## 🎯 Commonly Used With

- AWS Lambda
- AWS Key Management Service
- Amazon RDS
- Amazon EC2
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or system client"]
    APP["Application (EC2, Lambda, container)"]
    SM["AWS Secrets Manager"]
    KMS["AWS Key Management Service (KMS)"]
    DB["Amazon RDS database"]
    LOGS["Amazon CloudWatch Logs"]

    U --> APP
    APP --> SM
    SM --> KMS
    SM --> DB
    APP --> DB
    SM --> LOGS

    %% Explanation: Application calls Secrets Manager at runtime, Secrets Manager uses KMS to encrypt secrets at rest, and provides credentials so the app can connect to the database.
```

## 💡 Top 5 Features

- Secure storage of secrets with encryption at rest using AWS Key Management Service keys, reducing the risk of exposed credentials in code or configuration files.
- Built-in support for automatic rotation of certain types of secrets through configurable rotation workflows, helping keep credentials up to date without manual processes.
- Fine-grained access control for secrets using AWS Identity and Access Management policies and resource-based policies, so different applications and teams can have scoped access.
- Native integration with AWS CloudTrail for logging API calls to create, read, update, and delete secrets, supporting auditing and compliance requirements.
- Versioning of secrets that allows maintaining multiple versions and stages (such as AWSCURRENT and AWSPREVIOUS), which can help during credential rollovers and rollbacks.

## ✅ Top 5 Use Cases

- Storing database connection passwords centrally so applications can fetch them securely at runtime instead of embedding them in configuration files.
- Managing API keys for third-party services in a single location, with controlled access and audit trails of which applications read them and when.
- Implementing automatic rotation for credentials of supported databases to reduce manual administration and lower the risk of long-lived static passwords.
- Providing per-environment secrets (such as development, test, and production credentials) that applications can reference by name or ARN, simplifying deployment pipelines.
- Centralizing secrets for microservices running across multiple compute platforms, so secret changes do not require code changes or container image rebuilds.

## 🏗 Architecture Placement

AWS Secrets Manager is an account-level, regional service that sits between your applications and the protected resources they access, such as databases and external APIs. Applications running on services like Amazon EC2, AWS Lambda, or containers usually call Secrets Manager at startup or on demand to retrieve the required credentials. Secrets Manager stores and encrypts the secret values and, when configured, coordinates rotations using other services like AWS Lambda and managed databases. It integrates with identity and logging services for access control and auditing but does not live inside a VPC like an application workload.

## 🌍 5 Real-World Examples

- A retail company stores payment gateway API keys in AWS Secrets Manager so its checkout service can access them securely while keeping an audit trail of usage.
- A financial services provider uses AWS Secrets Manager to rotate Amazon RDS database passwords on a schedule, reducing manual effort and supporting internal security policies.
- A healthcare analytics platform keeps credentials for data ingestion pipelines in Secrets Manager, enabling pipelines running on AWS Lambda to retrieve short-lived secrets at runtime.
- A media streaming service maintains third-party content provider tokens in Secrets Manager, allowing backend microservices on containers to update tokens without code changes.
- A government agency uses AWS Secrets Manager to centrally control credentials for several internal APIs, ensuring that only specific applications and roles can request each secret.

## 🎓 AWS Exam Clues

- The scenario mentions securely storing database passwords, API keys, or tokens instead of hard-coding them in applications.
- There is a requirement for automatic rotation of secrets, often tied to managed databases such as Amazon RDS.
- The question highlights auditing who accessed which credentials and when, using integration with AWS CloudTrail logs.
- You see a need for fine-grained, role-based access to secrets across multiple applications or accounts using IAM policies and resource policies.
- The requirement is specifically about secret and credential management, not general configuration parameters, which helps distinguish it from AWS Systems Manager Parameter Store.

## 📝 Quick Revision

> AWS Secrets Manager is a managed service for securely storing, controlling access to, and optionally rotating application secrets such as passwords and API keys. Use it when you need centralized credential management with auditing, fine-grained permissions, and integration with AWS services. Costs are typically driven by the number of secrets stored, the number of API calls, and whether rotation operations are configured and invoked.

## 🏷 Keywords

`secret rotation` • `encrypted secrets` • `database credentials` • `API keys` • `centralized secret store` • `IAM resource policy` • `KMS integration` • `secret versioning` • `runtime retrieval` • `compliance auditing` • `CloudTrail logging` • `application credentials`
