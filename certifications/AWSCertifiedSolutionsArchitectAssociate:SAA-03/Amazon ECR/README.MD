# Amazon ECR

`Amazon ECR is a managed container image registry that stores, manages, and retrieves Docker and OCI container images. It exposes a private, regional registry endpoint per account and repository. It typically sits between your build pipelines and container runtimes such as Amazon ECS, Amazon EKS, and AWS Fargate.`

## 🗂 Resource Category

Containers • Storage

## 🧠 Exam Memory Hook

> **Think: "Private container image registry integrated with AWS compute = Amazon ECR"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and secures the underlying Amazon ECR service platform, including the control plane, registry endpoints, regional storage infrastructure, and managed encryption mechanisms. AWS manages and patches the underlying hardware, network, storage systems, and service software used to provide the registry, including authentication integration with AWS Identity and Access Management (IAM). AWS is responsible for the durability and availability configuration of the managed storage layer backing repositories, subject to the documented service model.

**Customer responsibilities:** The customer designs the registry layout, creates and configures repositories, sets repository policies, lifecycle rules, and encryption settings, and controls which principals can push or pull images using IAM and resource policies. The customer is responsible for building images, pushing and tagging them correctly, scanning results interpretation, and deciding when to retire or promote specific image versions. The customer must monitor usage, configure logging and alarms using other AWS services, integrate ECR with CI/CD pipelines and compute platforms, and enforce security practices such as least-privilege access and image hardening.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, storage, and managed ECR service software that presents the registry API and console features. The customer is responsible for patching and rebuilding the contents of container images, including the base image operating system, runtimes, libraries, and application code. There is no customer-managed guest operating system within ECR itself; the patching focus for customers is on the images they build, store, and deploy from ECR and on any compute environment that runs those images, such as Amazon EC2 instances or container hosts.

## 🎯 Commonly Used With

- Amazon ECS
- Amazon EKS
- AWS Fargate
- AWS CodeBuild
- AWS CodePipeline

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    Dev["Developer or CI/CD system"]
    CB["AWS CodeBuild (build)"]
    ECR["Amazon ECR (container registry)"]
    CP["AWS CodePipeline (or other CI/CD)"]
    ECS["Amazon ECS (service)"]
    EKS["Amazon EKS (cluster)"]
    FARG["AWS Fargate (serverless containers)"]
    CW["Amazon CloudWatch (logging/metrics)"]

    Dev --> CP
    CP --> CB
    CB --> ECR
    ECS --> ECR
    EKS --> ECR
    FARG --> ECR

    ECS --> CW
    EKS --> CW
    FARG --> CW
```

## 💡 Top 5 Features

- Private, regional Docker and OCI-compatible container image registry for storing and retrieving images close to AWS compute workloads.
- Tight IAM integration for controlling which users, roles, and AWS services can push, pull, and manage container images, supporting least-privilege access designs.
- Repository-level policies and lifecycle rules that can delete older image versions to manage storage growth and control costs over time.
- Support for image scanning integrations that can identify known vulnerabilities in stored images to improve container security posture decisions.
- Tag-based and digest-based image pulls that allow reliable, immutable deployment references and safe image promotion workflows between environments.

## ✅ Top 5 Use Cases

- Storing production container images for services running on Amazon ECS with AWS Fargate when you need private, IAM-controlled image access and low-latency pulls.
- Maintaining a central registry for Amazon EKS clusters across multiple teams so build pipelines push once to ECR and clusters pull approved images per namespace policy.
- Implementing a promotion workflow where CI pushes images tagged with build identifiers to ECR and deployment tools promote specific digests from dev to staging to production.
- Reducing internet egress dependencies by keeping images in-region for workloads that must avoid public image registries for compliance or network control reasons.
- Applying vulnerability assessment workflows where images are stored in ECR and scanned so security teams can decide which images are safe to deploy into regulated environments.

## 🏗 Architecture Placement

Amazon ECR is a regional, account-scoped container image registry that typically sits between build systems and container orchestrators such as Amazon ECS and Amazon EKS. CI/CD tools push images into ECR repositories, and container runtimes pull images from those repositories during task, pod, or service startup. It integrates with IAM and repository policies to control access and is usually accessed over the AWS network from VPC-based compute resources. Its main failure boundary is at the regional and account level, so multi-region or multi-account strategies may be needed for highly isolated or disaster recovery scenarios.

## 🌍 5 Real-World Examples

- A financial services team uses Amazon ECR as the central registry for microservices running on Amazon ECS so that only approved, scanned images can be pulled into production clusters.
- A healthcare analytics platform builds containerized batch jobs with AWS CodeBuild, pushes them to Amazon ECR, and runs them on AWS Fargate to avoid managing container hosts.
- A retail e-commerce site runs its web and API tiers on Amazon EKS and uses Amazon ECR to host versioned images, enabling controlled blue/green deployments through its CI/CD pipeline.
- A telecommunications provider stores network function images in Amazon ECR and locks down repository policies so only specific deployment roles can pull production-critical images.
- An education technology platform consolidates container images from multiple development teams into Amazon ECR and uses lifecycle policies to automatically remove unreferenced, old builds to manage storage costs.

## 🎓 AWS Exam Clues

- Requirement mentions private container image storage integrated with Amazon ECS, Amazon EKS, or AWS Fargate with IAM-based access control, pointing to Amazon ECR.
- Scenario describes pushing images from a CI/CD pipeline and pulling them into AWS container services without exposing them to the public internet, which fits Amazon ECR.
- Question focuses on managing many image versions and cleaning up old container builds to control storage costs, suggesting Amazon ECR lifecycle policies.
- Requirement mentions scanning container images stored in AWS for known vulnerabilities as part of a build or deployment pipeline, where Amazon ECR integrations are relevant.
- Design requires separating image build responsibilities from deployment while maintaining fine-grained repository permissions per team or environment, which aligns with Amazon ECR repository and IAM policies.

## 📝 Quick Revision

> Amazon ECR is a regional, private container image registry tightly integrated with AWS container services and IAM. Use it when you need controlled, in-region storage and retrieval of Docker or OCI images for ECS, EKS, or Fargate workloads. Consider multi-account or multi-region strategies for resilience and pay attention to storage growth, lifecycle policies, and vulnerability scanning workflows for cost and security.

## 🏷 Keywords

`container registry` • `Docker images` • `OCI images` • `repository policy` • `image tags` • `image digests` • `lifecycle policy` • `private registry` • `IAM authentication` • `ECS integration` • `EKS integration` • `Fargate images`
