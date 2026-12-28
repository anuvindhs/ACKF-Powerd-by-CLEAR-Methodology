# AWS Key Management Service

`AWS Key Management Service (AWS KMS) is a managed service for creating and controlling cryptographic keys used to protect data. It provides APIs to generate, store, and use encryption keys without exposing the key material. It typically sits behind other AWS services or applications to perform encryption, decryption, and signing operations on demand.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Centralized encryption keys + AWS-integrated cryptography = AWS Key Management Service"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the AWS KMS control plane, key storage infrastructure, cryptographic hardware modules, and regional service endpoints. AWS manages durability and availability of keys within the service, enforces the cryptographic operations that occur inside AWS-controlled modules, and patches the underlying infrastructure, firmware, and service software that run AWS KMS. AWS also maintains the integration points between AWS KMS and supported AWS services, including enforcement of key usage according to defined policies.

**Customer responsibilities:** The customer designs the key hierarchy and determines which data is encrypted with which keys, creates and rotates customer-managed keys when appropriate, and defines key policies and IAM policies that control access. The customer configures how integrated AWS services use KMS keys (for example, enabling default encryption on S3 buckets or RDS databases), and is responsible for granting, reviewing, and revoking permissions. Customers also monitor key usage through logs, configure alarms, decide on deletion or disabling of keys, and ensure that application logic handles encryption failures or key unavailability in a controlled way.

**Patching responsibilities:** AWS patches the physical hardware, cryptographic modules, networking, operating systems, and service software that implement AWS KMS. There is no customer-accessible guest operating system or runtime inside AWS KMS, so customers do not patch the service internals, but remain responsible for patching any client systems, SDKs, libraries, or applications that call AWS KMS. Customers also patch any external integrations, such as application servers or container images, and ensure that their code and dependencies interacting with AWS KMS remain secure and up to date.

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
    APP["Application"]
    S3["Amazon S3 (encrypted bucket)"]
    RDS["Amazon RDS (encrypted DB)"]
    EBS["Amazon EBS (encrypted volume)"]
    KMS["AWS Key Management Service"]
    CT["AWS CloudTrail (logs)"]

    APP -->|Read/Write data| S3
    APP -->|Queries| RDS
    APP -->|Uses volumes| EBS

    S3 -->|Encrypt/Decrypt using CMK| KMS
    RDS -->|Encrypt/Decrypt using CMK| KMS
    EBS -->|Encrypt/Decrypt using CMK| KMS

    KMS -->|Key usage and management events| CT

    note right of KMS["AWS KMS holds and uses keys; data remains in the integrated services like S3, RDS, and EBS."]
```

## 💡 Top 5 Features

- Centralized management of symmetric and asymmetric cryptographic keys used by many AWS services and custom applications, simplifying consistent data protection controls.
- Native integration with multiple AWS storage, database, and analytics services so encryption at rest can often be enabled with configuration rather than application changes.
- Fine-grained access control using key policies combined with IAM policies, allowing strict separation of duties and least-privilege key usage.
- Support for automatic data key generation and envelope encryption patterns, reducing exposure of long-lived master keys in application code.
- Detailed logging of key usage operations through integration with AWS CloudTrail, enabling auditing of who used which key for which operation and when.

## ✅ Top 5 Use Cases

- Encrypting S3 objects, database storage, and EBS volumes so that data at rest is protected using centrally controlled keys and auditable access policies.
- Implementing envelope encryption in applications where short-lived data keys encrypt payloads while AWS KMS protects the master keys for regulatory or security requirements.
- Protecting secrets, such as API keys or credentials, that are stored in services like AWS Secrets Manager, where KMS keys encrypt the secret values at rest.
- Enforcing strict separation of duties in sensitive workloads by using different KMS keys and policies per environment, application, or tenant with auditable usage.
- Supporting digital signing and verification workflows where AWS KMS asymmetric keys are used to sign data or documents, and verification occurs in consuming systems.

## 🏗 Architecture Placement

AWS KMS is an account-level, regional security service that sits behind other services and applications as a cryptographic backend. AWS services such as Amazon S3, Amazon RDS, and Amazon EBS call AWS KMS for key operations when you enable their encryption features. Applications running on Amazon EC2, containers, or on-premises can call AWS KMS through APIs for encryption, decryption, and signing, while storing the actual data elsewhere. Failure boundaries typically follow the region and key configuration, so designs should consider regional redundancy and how applications behave if key access is denied or unavailable.

## 🌍 5 Real-World Examples

- A financial trading platform uses AWS KMS to centrally manage keys for encrypting trade data in Amazon RDS and Amazon S3, enabling consistent access control and auditable key usage.
- A healthcare provider encrypts medical images and records stored in Amazon S3 using customer-managed KMS keys, supporting strict access segmentation between departments.
- A retail analytics team uses AWS KMS to protect encryption keys for Amazon Redshift and Amazon S3 data lakes, ensuring that data scientists access decrypted data only through controlled services.
- A telecommunications provider uses AWS KMS with AWS Secrets Manager to encrypt API credentials used by microservices, reducing the risk of credential disclosure in configuration files.
- An education platform uses AWS KMS for envelope encryption in its application servers so that user-submitted documents are encrypted with per-object data keys while master keys remain in KMS.

## 🎓 AWS Exam Clues

- Requirement mentions centralized management of encryption keys for multiple AWS services with detailed usage audit logs, pointing to AWS KMS as the key management layer.
- Scenario describes enabling encryption at rest on S3, RDS, or EBS through configuration without changing application code, which commonly uses AWS KMS-backed keys.
- Question highlights strict control over who can use a key versus who can manage it, suggesting use of KMS key policies combined with IAM permissions for separation of duties.
- Workload requires applications across accounts or environments to use shared encryption keys while maintaining least-privilege access, hinting at cross-account key access with AWS KMS.
- Scenario references envelope encryption where short-lived data keys encrypt payloads and a managed service protects the master keys, which aligns with AWS KMS design patterns.

## 📝 Quick Revision

> AWS Key Management Service provides managed creation, storage, and usage control of cryptographic keys used by many AWS services and custom applications. Use it when you need centralized, auditable encryption key management rather than each service or application managing keys independently. Consider regional scope, key policies, cross-account access, and application behaviour if key operations are throttled, denied, or unavailable.

## 🏷 Keywords

`customer managed key` • `AWS managed key` • `KMS key policy` • `envelope encryption` • `data key` • `symmetric key` • `asymmetric key` • `key rotation` • `key alias` • `CloudTrail key logging` • `cross-account key access` • `encrypt at rest`
