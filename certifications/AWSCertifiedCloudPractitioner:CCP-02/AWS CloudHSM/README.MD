# AWS CloudHSM

`AWS CloudHSM is a managed hardware security module service that provides dedicated HSM appliances within your Amazon VPC. It is used to generate, store, and use cryptographic keys in FIPS 140-2 Level 3 validated hardware that you control. Applications in your VPC connect to the HSMs to perform encryption, decryption, and cryptographic operations while retaining strict key ownership.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Dedicated, customer-controlled HSM hardware for encryption keys inside your VPC = AWS CloudHSM"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS procures, installs, and operates the physical HSM appliances, networking, and data center infrastructure that support AWS CloudHSM clusters. AWS manages the CloudHSM control plane, including provisioning and lifecycle of HSMs, high-level service availability, scaling of underlying hardware, and secure connectivity between HSMs and your VPC. AWS is responsible for securing and patching the physical infrastructure, the HSM hardware and firmware that it provides, and the underlying service platform that makes clusters available in your account.

**Customer responsibilities:** The customer is responsible for configuring CloudHSM clusters, managing HSM users and roles, and controlling all cryptographic keys stored in the HSMs. The customer must integrate applications with the HSMs using supported client libraries, configure network access within the VPC, and ensure that IAM policies controlling CloudHSM resources follow least privilege. The customer is responsible for compliance decisions, monitoring usage through logs and metrics, key lifecycle policies (generation, backup, rotation, and deletion), and for protecting any keys exported from the HSMs or stored outside the service.

**Patching responsibilities:** AWS patches and maintains the underlying physical servers, HSM hardware, firmware, and the CloudHSM service control plane. Because CloudHSM is an appliance-style service, customers do not patch the HSM operating environment itself but do remain responsible for patching any EC2 instances, containers, or on-premises systems that connect to the HSMs, including their operating systems, client libraries, SDKs, and applications. Customers must also maintain and update any cryptographic client software they deploy and any application-layer libraries or middleware that use CloudHSM for key operations; there is no guest OS within the HSM that the customer patches directly.

## 🎯 Commonly Used With

- AWS Key Management Service
- Amazon RDS
- Amazon EC2
- AWS Identity and Access Management
- AWS CloudTrail

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["Application server (Amazon EC2)"]
    VPC["Amazon VPC"]
    HSM["AWS CloudHSM cluster"]
    DB["Amazon RDS (database)"]
    CT["AWS CloudTrail"]
    CW["Amazon CloudWatch"]

    A --> VPC
    VPC --> HSM
    A --> DB
    HSM --> DB
    HSM --> CT
    HSM --> CW

    A["Application server (Amazon EC2)"] -->|TLS, encryption API calls| HSM["AWS CloudHSM cluster"]
    DB["Amazon RDS (database)"] -->|Uses HSM for TDE / key ops when integrated| HSM["AWS CloudHSM cluster"]
    HSM["AWS CloudHSM cluster"] --> CT["AWS CloudTrail (API logging)"]
    HSM["AWS CloudHSM cluster"] --> CW["Amazon CloudWatch (metrics and alarms)"]
```

## 💡 Top 5 Features

- Dedicated HSM appliances are provisioned into your VPC, giving you single-tenant hardware for cryptographic operations and key storage.
- Customer-controlled key management allows you to create, import, and manage cryptographic keys without AWS having access to key material inside the HSMs.
- Support for standard cryptographic interfaces, such as PKCS#11, Java Cryptography Extension (JCE), and Microsoft CNG, enables integration with many existing applications and tools.
- Clusters of HSMs can be used to increase availability and throughput by distributing cryptographic operations across multiple devices.
- FIPS 140-2 Level 3 validated HSMs support workloads that must meet stringent regulatory and compliance requirements for key management hardware.

## ✅ Top 5 Use Cases

- Meeting regulatory or compliance requirements that mandate customer-managed, dedicated HSMs for encryption key storage and cryptographic operations.
- Protecting high-value cryptographic keys used for payment processing, digital signing, or certificate authorities where strict key custody is required.
- Integrating existing security-sensitive applications that already use PKCS#11, JCE, or CNG to offload cryptographic operations to HSM hardware in AWS.
- Backing a database or application key management solution with dedicated HSMs to protect master keys used for data-at-rest encryption.
- Implementing secure key generation and storage for authentication systems, token signing, or licensing systems that require hardware-backed keys.

## 🏗 Architecture Placement

AWS CloudHSM runs as dedicated HSM appliances inside subnets of your Amazon VPC, and your applications connect to these HSMs over the VPC network. Application servers, databases, or security services in the same VPC typically send cryptographic requests to the HSMs using supported client libraries or standard cryptographic APIs. CloudHSM clusters usually sit alongside application and data tiers, providing a central, hardware-backed key store and cryptographic engine. Logging and monitoring are commonly sent from CloudHSM-related activities to services such as AWS CloudTrail and Amazon CloudWatch for visibility and auditing.

## 🌍 5 Real-World Examples

- A financial trading platform stores private keys for digital signatures in AWS CloudHSM to meet regulatory controls around key custody and hardware protection.
- A healthcare records system uses AWS CloudHSM to generate and store master keys for encrypting patient data managed by databases running on Amazon EC2 and Amazon RDS.
- An online payment gateway integrates its existing PKCS#11-based payment application with AWS CloudHSM to protect card encryption and decryption keys in dedicated HSM hardware.
- A government identity provider uses AWS CloudHSM to secure certificate authority keys used for issuing smart card and TLS certificates, supporting strict audit and compliance needs.
- A media streaming service uses AWS CloudHSM to manage keys that sign access tokens and content licenses so that only authorized clients can play protected content.

## 🎓 AWS Exam Clues

- Requirement for dedicated, single-tenant HSM hardware under customer control inside a VPC points to AWS CloudHSM rather than AWS KMS.
- Scenarios mentioning FIPS 140-2 Level 3 validated HSMs and direct key custody responsibilities suggest AWS CloudHSM.
- Existing applications that must use PKCS#11, JCE, or CNG interfaces for cryptography are strong indicators for AWS CloudHSM.
- When an exam question stresses that AWS must not be able to access or manage key material, AWS CloudHSM is more appropriate than AWS KMS.
- For general-purpose managed key management integrated with many AWS services, AWS KMS is usually preferred, highlighting that AWS CloudHSM is for more specialized HSM needs.

## 📝 Quick Revision

> AWS CloudHSM provides dedicated, customer-controlled hardware security modules inside your VPC for generating, storing, and using cryptographic keys. Use it when regulations or security policies require single-tenant HSMs, standard crypto interfaces, and direct key custody beyond what AWS KMS offers. Costs are mainly driven by the number and size of CloudHSM clusters you provision and the supporting infrastructure that connects to them.

## 🏷 Keywords

`hardware security module` • `dedicated HSM` • `FIPS 140-2 Level 3` • `customer key custody` • `PKCS#11` • `JCE` • `CNG` • `VPC-based HSM` • `cryptographic operations` • `key generation` • `key storage` • `CloudHSM cluster`
