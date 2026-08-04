# AWS Transfer Family

`AWS Transfer Family is a managed service that provides SFTP, FTPS, and FTP protocol endpoints for transferring files into and out of AWS. It operates by hosting protocol endpoints that authenticate users and route file operations to configured backend storage such as Amazon S3 or Amazon EFS. The service fits at the boundary between external file-transfer clients and AWS storage services to enable partner and legacy file workflows.`

## 🗂 Resource Category

Migration and Transfer • Storage

## 🧠 Exam Memory Hook

> **Think: "SFTP/FTPS/FTP endpoints to S3 or EFS for partner file exchange = AWS Transfer Family"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the Transfer Family control plane and managed endpoint infrastructure, including the underlying physical servers, network, and managed runtime that present protocol endpoints. AWS secures and patches the service platform, maintains endpoint availability, and integrates with AWS logging and monitoring backplanes. AWS also operates and patches the underlying AWS services used by Transfer Family (for example Amazon S3 and Amazon EFS) according to those services' responsibility models.

**Customer responsibilities:** The customer configures endpoints, user accounts or custom identity provider integration, authentication methods, access policies that map users to specific S3 buckets or EFS file systems, VPC and networking configuration for VPC-hosted endpoints, encryption settings for data at rest and in transit, and monitoring or alarms. The customer is responsible for securing credentials, SSH keys, identity providers, IAM permissions, stored data, lifecycle policies for objects or files, and any application logic that processes transferred files.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure and the managed service platform runtime that presents Transfer Family endpoints. Patching of the hypervisor and guest operating systems used by the managed service platform is performed by AWS. The customer is responsible for patching and maintaining any guest operating systems, runtimes, libraries, dependencies, and applications they install on customer-managed compute (for example EC2 instances) and for maintaining and patching application code that processes files stored in S3 or EFS.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["External clients (SFTP/FTPS/FTP)"]
    TF["AWS Transfer Family endpoint"]
    VPC["Amazon VPC (optional VPC-hosted endpoint)"]
    S3["Amazon S3 (backend storage)"]
    EFS["Amazon EFS (backend storage)"]
    U --> TF
    TF --> S3
    TF --> VPC
    VPC --> EFS
```

## 💡 Top 5 Features

- Provides managed SFTP, FTPS, and FTP protocol endpoints for file transfer into AWS.
- Routes authenticated file operations directly to configured Amazon S3 buckets or to Amazon EFS file systems as backends.
- Supports pluggable identity and authentication using service-managed users or custom identity providers for integration with existing directories.
- Allows deploying endpoints inside a VPC to access private resources and EFS, or as publicly accessible endpoints depending on requirements.
- Emits operational logs and integrates with Amazon CloudWatch and AWS CloudTrail for monitoring and audit trails.

## ✅ Top 5 Use Cases

- Expose SFTP/FTPS/FTP endpoints to external partners to deliver files directly into Amazon S3 for downstream processing pipelines.
- Replace on-premises FTP/SFTP servers by providing managed endpoints that store files in Amazon EFS for legacy applications that require a POSIX file system.
- Ingest supplier or vendor batch files into S3 for ETL and analytics workflows without building and managing protocol servers.
- Offer a secure managed gateway for regulated file exchange where auditing and centralized access controls are required.
- Support migration of legacy file-transfer workflows to AWS while preserving existing client protocols and credentials.

## 🏗 Architecture Placement

AWS Transfer Family sits at the network edge between external file-transfer clients and AWS storage services; clients connect to protocol endpoints that map to backend storage. Endpoints can be public or deployed inside a regional VPC when access to private resources such as EFS or on-premises networks is required. The service is regional and typically forwards file operations to Amazon S3 or Amazon EFS within the same region.

## 🎯 Commonly Used With

```
- Amazon S3
- Amazon EFS
- AWS Identity and Access Management
- Amazon VPC
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A financial institution exposes SFTP endpoints that deposit daily transaction files into S3 for downstream reconciliation and batch processing, reducing the need to manage on-premises FTP servers.
- A healthcare organisation receives vendor-sent lab results via FTPS that are stored in EFS for legacy applications to process while keeping audit logs for compliance.
- A media company provides FTP access for external content contributors to upload large media assets directly into S3 for automated transcoding workflows.
- A retail logistics team automates nightly retrieval of supplier manifests via SFTP into S3 to feed inventory reconciliation systems.
- A government agency offers secure partner file exchange using Transfer Family endpoints integrated with their identity provider to enforce centralized authentication and authorization.

## 🎓 AWS Exam Clues

- Protocol requirement: If the question specifies SFTP, FTPS, or FTP access to AWS storage, consider AWS Transfer Family.
- Storage backend: When file transfers must land directly in S3 or EFS without managing protocol servers, Transfer Family is commonly relevant.
- Networking: If the endpoint must access resources inside a VPC (for example EFS or private networks), check for VPC-hosted endpoint configuration.
- Identity integration: When the scenario requires using existing identity stores or a custom authentication API for users, Transfer Family supports custom identity providers.
- Operational responsibility: For managed protocol endpoints versus self-managed EC2 servers, Transfer Family reduces protocol server maintenance while customers still manage storage, permissions, and keys.

## 📝 Quick Revision

> AWS Transfer Family provides managed SFTP/FTPS/FTP endpoints that map file operations to Amazon S3 or Amazon EFS. Use it when you need protocol compatibility for partner or legacy workflows; consider authentication, VPC placement, and storage backend performance and lifecycle when designing a solution.

## 🏷 Keywords

`SFTP` • `FTPS` • `FTP` • `Managed endpoints` • `Amazon S3 backend` • `Amazon EFS backend` • `Service-managed users` • `Custom identity provider` • `VPC-hosted endpoint` • `CloudWatch logging` • `AWS CloudTrail` • `Endpoint authentication`
