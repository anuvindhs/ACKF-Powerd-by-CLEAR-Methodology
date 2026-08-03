# AWS CodeArtifact

`A fully managed artifact repository service for storing, publishing, and sharing software packages used by build and deployment pipelines. It supports common package formats such as npm, PyPI, Maven, and NuGet and operates as a regional, account-level repository accessed by developers and CI/CD systems. CodeArtifact provides package hosting, upstream proxying and caching, and integrated access control for package retrieval and publishing.`

## 🗂 Resource Category

Developer Tools • Storage

## 🧠 Exam Memory Hook

> **Think: "Private package registry + CI/CD integration + dependency caching = AWS CodeArtifact"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the CodeArtifact service control plane, API endpoints, storage platform, and scaling of the managed repository infrastructure. AWS secures and patches the underlying physical infrastructure and the managed service platform, maintains service availability and networking for the public endpoints, and provides integration points for IAM and AWS KMS. AWS is responsible for platform-level monitoring, service updates, and operational maintenance of the managed repository service.

**Customer responsibilities:** The customer configures repositories, repository policies, resource-based access control and IAM policies, package publishing and retrieval workflows, authentication tokens or credentials, lifecycle or retention processes, and integrations with CI/CD systems. The customer is responsible for the security of package contents, access governance, monitoring package usage, auditing access with CloudTrail, and managing any customer-managed encryption keys if used. The customer also configures network access rules, build agents, client tooling, and the processes that publish or consume packages.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed service platform that runs CodeArtifact; there is no customer responsibility for the underlying hypervisor or control plane. The customer is responsible for patching and maintaining developer workstations, build agents (EC2 instances or on-premises), client tools, and any software that publishes to or consumes packages. Application code, libraries packaged by the customer, and any dependencies bundled into customer artifacts are the customer's responsibility to patch and update.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    Dev["Developer workstation"]
    CC["AWS CodeCommit"]
    CP["AWS CodePipeline"]
    CB["AWS CodeBuild"]
    CA["AWS CodeArtifact repository"]
    IAM["AWS Identity and Access Management"]
    Dev --> CC
    CC --> CP
    CP --> CB
    CB --> CA
    Dev --> CA
    IAM --> CA
```

## 💡 Top 5 Features

- Supports multiple package formats including npm, PyPI, Maven, and NuGet for hosting and retrieval.
- Repository-level access control integrated with AWS Identity and Access Management and resource policies.
- Upstream repository proxying and cached dependency resolution to reduce reliance on external registries.
- Authentication token support for standard package managers and CLI-based access workflows.
- Integration points for CI/CD systems to publish and consume packages directly from build pipelines.

## ✅ Top 5 Use Cases

- Provide a private package registry to host internal libraries and binaries for development teams with IAM-based access control.
- Cache and proxy external package repositories to improve CI build reliability and reduce external dependency failures.
- Enforce approved third-party dependencies by controlling which packages are available to build systems and developers.
- Publish build outputs (packages) from CI pipelines so downstream services and teams can consume versioned artifacts.
- Centralise package distribution across multiple AWS accounts and developer environments while controlling access through IAM and resource policies.

## 🏗 Architecture Placement

CodeArtifact typically sits as an account- and region-scoped package registry accessed by developer workstations, build agents, and CI/CD services. Build systems and package managers request dependencies from CodeArtifact and can publish packages to it; CI/CD pipelines commonly pull from and push to repositories. Access is controlled with IAM and resource policies, and network access depends on whether endpoints are accessed publicly or through private connectivity configurations. CodeArtifact does not replace external registries but can proxy them to provide caching and access control.

## 🎯 Commonly Used With

```
- AWS CodeBuild
- AWS CodePipeline
- AWS CodeCommit
- AWS Identity and Access Management
- AWS Secrets Manager
```

## 🌍 5 Real-World Examples

- A technology organisation hosts internal npm modules in CodeArtifact so microservice teams can share libraries via CI/CD pipelines while enforcing IAM-based access.
- A retail company configures CodeArtifact to cache PyPI dependencies for CodeBuild to improve build reliability and reduce external registry dependency during deployments.
- A financial services team uses CodeArtifact to distribute vetted Maven libraries to application teams while auditing access through CloudTrail for compliance.
- A healthcare development group stores internal NuGet packages in CodeArtifact to control which package versions are available to regulated workloads.
- An education platform publishes packaged course materials to CodeArtifact so instructor and student environments can install consistent versions during labs.

## 🎓 AWS Exam Clues

- Choose CodeArtifact when you need a managed private package registry integrated with AWS IAM for access control.
- Consider CodeArtifact when CI/CD pipelines must publish and consume versioned packages using standard package managers.
- Select CodeArtifact to cache upstream dependencies to reduce build-time failures caused by external registry outages.
- Prefer a managed registry like CodeArtifact when operational overhead of hosting and scaling an artifact repository is a concern.
- Check integration requirements with build systems and authentication token workflows when assessing CodeArtifact for pipelines.

## 📝 Quick Revision

> AWS CodeArtifact is a managed artifact repository for hosting and sharing packages (npm, PyPI, Maven, NuGet) with IAM-based access control. Use it when you need a private registry integrated into AWS CI/CD workflows; consider authentication tokens, repository policies, network access, and lifecycle/retention practices in production.

## 🏷 Keywords

`private package registry` • `npm` • `PyPI` • `Maven` • `NuGet` • `dependency caching` • `upstream repositories` • `authentication tokens` • `repository policies` • `package publishing` • `AWS KMS` • `CI/CD integration`
