# AWS Key Management Service

`AWS Key Management Service (AWS KMS) is a managed service for creating, storing, and controlling cryptographic keys used to encrypt your data. It provides centralized key management with strong integration into many other AWS services. In a typical architecture it sits as a security layer that applications and AWS services call when they need to encrypt, decrypt, or sign data.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Centralized managed encryption keys for AWS services and apps = AWS Key Management Service"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, and maintains the AWS KMS infrastructure, including hardware security modules (HSMs) that protect key material, the control plane APIs, and the service software. AWS manages replication, durability, and availability of keys within the service and applies security patches and updates to the underlying hardware, operating systems, and managed cryptographic modules. AWS also enforces many security controls around access to the KMS service endpoints and the integrity of cryptographic operations.

**Customer responsibilities:** The customer is responsible for designing and managing key policies, IAM permissions, and grants to control who and what can use each key. The customer decides which data to encrypt, which AWS KMS keys to use, key rotation configuration, and how keys are used within applications and integrated AWS services. The customer must monitor key usage, configure logging and alarms using other services, manage incident response if keys are misused, and ensure that application code correctly calls KMS APIs and handles encryption and decryption securely.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, host operating systems, hypervisors (where applicable), and the managed cryptographic hardware and KMS service software that perform key operations. There is no customer-accessible guest operating system within KMS itself, so customers do not patch the service platform, but they must patch their own client systems, SDKs, libraries, and applications that call KMS. Customers also remain responsible for updating any custom key management tooling, rotation workflows, and integrations that they build around KMS APIs.

## 🎯 Commonly Used With

- Amazon S3
- Amazon EBS
- Amazon RDS
- AWS Identity and Access Management
- AWS CloudTrail

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Application user"]
    APP["Application (EC2, Lambda, container)"]
    S3["Amazon S3 (encrypted bucket)"]
    RDS["Amazon RDS (encrypted database)"]
    KMS["AWS Key Management Service (CMKs)"]
    CT["AWS CloudTrail (logging)"]

    U --> APP
    APP --> S3
    APP --> RDS
    S3 --> KMS
    RDS --> KMS
    APP --> KMS
    KMS --> CT

    %% Explanation: The application reads/writes data to S3 and RDS, which use AWS KMS to encrypt and decrypt data keys, while CloudTrail records KMS API calls for auditing.
```

## 💡 Top 5 Features

- Centralized creation and management of cryptographic keys used to encrypt data across many AWS services and custom applications.
- Tight integration with services such as Amazon S3, Amazon EBS, and Amazon RDS so that encryption can be enabled with configuration rather than custom code.
- Support for customer managed keys with configurable key policies, aliases, and lifecycle settings such as rotation options.
- Fine-grained access control using IAM policies, key policies, and grants so specific principals and services can be allowed or denied key usage.
- Auditability of key usage through integration with logging services so that all KMS API calls can be recorded for security and compliance review.

## ✅ Top 5 Use Cases

- Encrypting data at rest in Amazon S3, EBS volumes, RDS databases, and other storage services using centrally managed keys.
- Protecting application secrets or sensitive fields by having applications call AWS KMS APIs to encrypt and decrypt small pieces of data or data keys.
- Meeting compliance or regulatory requirements for key management, separation of duties, and auditable control over who can access encryption keys.
- Separating access to data from access to keys so that even privileged infrastructure operators cannot decrypt protected business information without key permissions.
- Managing different keys for multiple business units, environments, or tenants while keeping a single, centralized key management system in AWS.

## 🏗 Architecture Placement

AWS Key Management Service is an account-level, regional security service that other AWS services and customer applications call when they need cryptographic operations. It does not store bulk data; instead, it manages keys that protect data stored in services such as S3, EBS, RDS, or in application-managed storage. Applications running on EC2, Lambda, containers, or on-premises can make API calls to KMS endpoints for encrypt, decrypt, and key management operations when permitted. Logging and monitoring of KMS usage are typically handled via services like AWS CloudTrail and Amazon CloudWatch.

## 🌍 5 Real-World Examples

- A financial services company encrypts all customer account data in Amazon RDS using AWS KMS customer managed keys so only specific database workloads can decrypt it.
- A healthcare provider uses AWS KMS-integrated encryption on Amazon S3 buckets that store medical images, enabling detailed audit logs of who used each key.
- A retail business configures AWS KMS to encrypt EBS volumes for its point-of-sale application servers, reducing the risk if storage devices are accessed without authorization.
- A telecommunications provider builds a microservices application where each service uses its own AWS KMS key to encrypt configuration secrets before storing them.
- A government agency uses AWS KMS to manage separate keys for different sensitivity levels of documents stored in S3, helping enforce strict access boundaries between departments.

## 🎓 AWS Exam Clues

- Requirement mentions managing encryption keys that protect data stored in multiple AWS services from a central place.
- Scenario talks about customer managed keys, key policies, or grants controlling who can decrypt data rather than which storage service holds the data.
- Question highlights compliance, audit of key usage, or separation of duties between key administrators and data users.
- Use of phrases like encrypt data at rest in S3, EBS, or RDS with minimal application changes, pointing to integrated encryption using AWS KMS.
- Need to have AWS service perform encryption but retain customer control over which keys are used and who can use them, distinguishing it from basic service-managed encryption only.

## 📝 Quick Revision

> AWS Key Management Service is a managed service for creating and controlling cryptographic keys that protect data across many AWS services and applications. Use it when you need centralized key management, fine-grained access control, and auditable key usage for encrypted data. For exams, remember that AWS manages the secure key storage platform while customers control key policies, permissions, rotation settings, and which data is encrypted with which keys.

## 🏷 Keywords

`encryption keys` • `data at rest encryption` • `customer managed keys` • `key policies` • `grants` • `key rotation` • `HSM-backed keys` • `S3 encryption` • `EBS encryption` • `RDS encryption` • `auditable key usage` • `centralized key management`
