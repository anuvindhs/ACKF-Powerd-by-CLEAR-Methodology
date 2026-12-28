# AWS CloudHSM

`AWS CloudHSM is a managed hardware security module (HSM) service that provides dedicated HSMs within your VPC. It is used to generate and use cryptographic keys in hardware while you retain full control of the keys and users. Applications connect to CloudHSM clusters over standard HSM client libraries to perform cryptographic operations.`

## 🗂 Resource Category

Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Dedicated FIPS-capable hardware key store with customer control of keys and users = AWS CloudHSM"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS procures, hosts, and operates the physical HSM appliances, associated networking, and the underlying AWS infrastructure in AWS data centers. AWS manages the CloudHSM control plane, cluster lifecycle operations such as provisioning HSMs and replacing failed HSMs, and integrates CloudHSM with AWS Identity and Access Management for API-level access to the service. AWS monitors and patches the hardware firmware and underlying infrastructure software that runs the HSM service platform, according to its internal processes.

**Customer responsibilities:** The customer creates and manages CloudHSM clusters and users, including the crypto officer and application users on the HSM. The customer configures security policies, key creation, key usage, and access control inside the HSM, and integrates the HSM client into applications or key management systems. The customer is responsible for managing backups, high-availability configuration, rotation and lifecycle of keys, monitoring usage through logs and metrics, and meeting application-level compliance requirements.

**Patching responsibilities:** AWS is responsible for patching the physical servers, network devices, and HSM hardware and firmware that underpin CloudHSM, along with the service control plane components. The customer is responsible for patching any EC2 instances, containers, or on-premises hosts that run HSM client software, key management applications, or workloads that use the HSM. The customer also maintains and updates application libraries and dependencies that integrate with CloudHSM, while no traditional guest operating system exists on the HSM hardware for the customer to patch.

## 🎯 Commonly Used With

- AWS Key Management Service
- Amazon RDS
- Amazon EC2
- AWS Certificate Manager
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APP["Application (EC2, container, or on-premises)"]
    VPC["Amazon VPC (private subnets)"]
    HSMC["AWS CloudHSM cluster"]
    KMS["AWS Key Management Service (optional integration)"]
    RDS["Amazon RDS (database using app-side encryption)"]
    CW["Amazon CloudWatch (metrics and logs)"]

    APP -->|HSM client over TLS| HSMC
    APP --> RDS
    APP --> VPC
    HSMC --> VPC
    KMS -->|External key store or custom key store use cases| HSMC
    HSMC --> CW
```

## 💡 Top 5 Features

- Provides dedicated HSM appliances where each HSM is single-tenant, helping meet requirements for exclusive hardware control.
- Supports standard cryptographic interfaces such as PKCS#11, JCE, and Microsoft CNG to integrate with existing security-aware applications.
- Enables customers to create and manage HSM users and keys so that AWS has no access to the keys stored in the HSM cluster.
- Can be deployed as a cluster of HSMs across Availability Zones in a Region to support high availability for cryptographic operations.
- Integrates with selected AWS services and customer applications to offload cryptographic operations to hardware while keeping keys in the HSM.

## ✅ Top 5 Use Cases

- Meeting compliance requirements that demand dedicated, customer-controlled HSMs for key generation and storage in regulated industries.
- Offloading TLS certificate private key operations from application servers to HSMs for secure SSL/TLS termination within customer-controlled infrastructure.
- Protecting database or application-level encryption keys in hardware when building custom key management systems that integrate via PKCS#11 or similar APIs.
- Securing code signing keys for software distribution pipelines where private keys must be stored and used in a dedicated HSM device.
- Supporting workloads that require hardware-backed key storage with customer-managed users and policies instead of multi-tenant managed key services.

## 🏗 Architecture Placement

AWS CloudHSM runs as dedicated HSM appliances inside your VPC, typically in private subnets, and is accessed by applications through HSM client software over secure connections. Applications on Amazon EC2, containers, or on-premises systems send cryptographic requests such as encrypt, decrypt, sign, or generate keys to the CloudHSM cluster. CloudHSM clusters are commonly deployed across multiple Availability Zones for resilience, while monitoring and metrics are integrated with services such as Amazon CloudWatch. It often sits alongside databases, web servers, and key management components that need hardware-backed key protection.

## 🌍 5 Real-World Examples

- A bank deploys AWS CloudHSM clusters to protect payment transaction keys so that card processing applications can perform hardware-backed encryption and signing while meeting regulatory demands.
- A healthcare provider stores keys for encrypting patient records in AWS CloudHSM so its applications can perform cryptographic operations in hardware without exposing keys to application hosts.
- A telecommunications company uses AWS CloudHSM to secure private keys for internal certificate authorities, reducing key exposure risk for device and service authentication.
- A retail organization protects its point-of-sale encryption keys in AWS CloudHSM so back-end services can decrypt payment data using keys held only in dedicated HSM devices.
- A technology company stores software code signing keys in AWS CloudHSM so build pipelines can sign artifacts without directly handling private key material.

## 🎓 AWS Exam Clues

- Requirement for dedicated, single-tenant HSMs with customer control of keys and HSM users strongly indicates AWS CloudHSM over multi-tenant key services.
- Mention of compliance or regulatory standards that require customer-managed HSMs rather than shared managed key management is a key pointer to AWS CloudHSM.
- Scenarios describing integration using PKCS#11, JCE, or CNG client libraries from applications to perform cryptographic operations suggest AWS CloudHSM.
- If the requirement emphasizes that AWS must not manage or access key material or HSM user accounts, but hardware-backed keys are needed, CloudHSM is a likely fit.
- When compared with AWS Key Management Service, a need for dedicated hardware security modules and low-level key and user management points toward AWS CloudHSM.

## 📝 Quick Revision

> AWS CloudHSM provides dedicated hardware security modules in your VPC for hardware-backed key storage and cryptographic operations under customer control. It is appropriate when compliance or security requirements demand single-tenant HSMs and direct control of keys and HSM users instead of a multi-tenant managed key service. Design considerations include deploying clusters across Availability Zones for resilience and planning for client integration, throughput, and cluster scaling costs.

## 🏷 Keywords

`Dedicated HSM` • `Single-tenant` • `Cryptographic keys` • `PKCS#11` • `JCE` • `CNG` • `Hardware key storage` • `HSM cluster` • `Customer-controlled keys` • `Compliance HSM` • `VPC-based HSM` • `Crypto officer`
