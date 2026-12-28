# AWS Transfer Family

`AWS Transfer Family is a managed file transfer service that provides SFTP, FTPS, and FTP endpoints that land data in Amazon S3 or Amazon EFS. It lets you replace or extend traditional file transfer servers without managing infrastructure. It typically sits at the edge of your AWS environment as the front door for partner, customer, or internal file exchanges.`

## 🗂 Resource Category

Migration and Transfer • Storage

## 🧠 Exam Memory Hook

> **Think: "Managed SFTP/FTP endpoints into S3 or EFS = AWS Transfer Family"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the Transfer Family control plane, protocol endpoints, and underlying compute, networking, and storage integration components. AWS manages the scaling, availability, and patching of the managed Transfer Family servers and the service platform. AWS also maintains the service APIs, integrations with Identity and Access Management options, and service-level logging hooks.

**Customer responsibilities:** The customer designs and configures Transfer Family servers, protocols, identity provider integrations, security policies, logging, and access controls to S3 buckets or EFS file systems. The customer is responsible for defining user accounts or identity provider mappings, home directories, IAM roles, and fine-grained permissions on the target storage. The customer must monitor usage and security events, manage data lifecycle in S3 or EFS, meet compliance requirements, and secure client endpoints and credentials used to connect.

**Patching responsibilities:** AWS patches the physical hosts, networking, hypervisors, and the managed Transfer Family service software that runs the SFTP, FTPS, and FTP endpoints. AWS also updates the managed platform runtimes that support the service. The customer remains responsible for patching and maintaining any client software or on-premises systems that connect to Transfer Family, as well as managing encryption settings and policies on S3 or EFS. There is no guest operating system for the customer to patch inside the managed Transfer Family environment, but the customer must patch any custom applications that interact with the service via APIs or SDKs.

## 🎯 Commonly Used With

- Amazon S3
- Amazon EFS
- AWS Identity and Access Management
- AWS CloudTrail
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    P["External partner client (SFTP/FTPS/FTP)"]
    TF["AWS Transfer Family server"]
    IAM["AWS Identity and Access Management (IAM role)"]
    IDP["Identity provider (Service-managed, IAM, or external)"]
    S3["Amazon S3 (file landing bucket)"]
    EFS["Amazon EFS (shared file system)"]
    PROC["Downstream processing (AWS Lambda / Amazon EC2 / AWS Glue)"]

    P --> TF
    TF --> IDP
    IDP --> TF
    TF --> IAM
    TF --> S3
    TF --> EFS
    S3 --> PROC
    EFS --> PROC
```

## 💡 Top 5 Features

- Provides managed SFTP, FTPS, and FTP endpoints so teams can decommission or avoid running their own file transfer servers.
- Natively stores transferred files in Amazon S3 or Amazon EFS, simplifying integration with existing AWS storage-based workflows.
- Supports multiple identity options, including service-managed users, AWS Identity and Access Management, and external identity providers, to fit different security and integration requirements.
- Integrates with AWS CloudTrail and Amazon CloudWatch for auditing, logging, and operational monitoring of file transfer activity.
- Supports using VPC-hosted endpoints and security controls so file transfer traffic can be kept within controlled network boundaries when required.

## ✅ Top 5 Use Cases

- Replacing legacy on-premises SFTP servers that partners use to drop files, while landing data directly in Amazon S3 for further processing.
- Enabling secure file exchange with external vendors who require SFTP access while the internal applications operate directly on Amazon EFS.
- Providing a controlled managed transfer endpoint for periodic large data uploads from branch offices, constrained by existing FTP-based tooling.
- Onboarding many B2B partners with differing identity requirements while centralizing data into S3 buckets with fine-grained IAM-based access controls.
- Supporting regulated workloads that must log and audit file transfer operations without building and maintaining custom transfer infrastructure.

## 🏗 Architecture Placement

AWS Transfer Family typically sits at the edge of your AWS architecture, exposing SFTP, FTPS, or FTP endpoints to external clients or internal systems. It connects those sessions to backing storage in Amazon S3 or Amazon EFS, using IAM roles and configured user mappings. Downstream processing services, such as compute or analytics, then consume the files directly from S3 or EFS. It is a regional service, and its failure boundaries are the configured Transfer Family servers and the availability of the underlying storage and identity providers.

## 🌍 5 Real-World Examples

- A financial services organization replaces multiple aging SFTP appliances with AWS Transfer Family, landing daily batch files into Amazon S3 for regulatory reporting workflows.
- A healthcare provider uses AWS Transfer Family to receive medical images via SFTP into Amazon EFS, where an internal application processes them within a VPC.
- A retail company uses AWS Transfer Family for suppliers to upload inventory files into Amazon S3, triggering downstream processing jobs that update inventory systems.
- A telecommunications provider uses AWS Transfer Family to centralize network logs from remote sites via secure file transfer into S3 for analytics and troubleshooting.
- A government agency uses AWS Transfer Family to share data sets securely with partner agencies using service-managed users, while maintaining detailed audit logs through AWS CloudTrail.

## 🎓 AWS Exam Clues

- Scenario requires a managed SFTP, FTPS, or FTP endpoint that writes directly to Amazon S3 or Amazon EFS without managing underlying servers.
- Requirement mentions migrating from legacy SFTP appliances while continuing to support existing client tools and credentials but consolidating data in S3.
- Question highlights partner or B2B file exchanges with strict auditing, IAM-based access control, and no desire to manage file transfer infrastructure.
- Design constraint mentions keeping file transfer traffic inside a VPC or using private connectivity while still exposing standards-based transfer protocols.
- Scenario contrasts using presigned URLs or APIs for object upload with the need for a traditional SFTP/FTP client workflow, pointing toward AWS Transfer Family.

## 📝 Quick Revision

> AWS Transfer Family provides managed SFTP, FTPS, and FTP endpoints that land data directly into Amazon S3 or Amazon EFS. Use it when you need standards-based file transfer without running your own servers and want files to integrate with AWS storage workflows. Consider the choice of backing storage, identity integration, and whether endpoints need to be public or VPC-hosted for security and resilience planning.

## 🏷 Keywords

`SFTP endpoint` • `FTPS support` • `FTP support` • `S3 file landing` • `EFS integration` • `Managed file transfer` • `B2B data exchange` • `Service-managed users` • `External identity provider` • `VPC hosted endpoint` • `CloudTrail logging` • `Partner file uploads`
