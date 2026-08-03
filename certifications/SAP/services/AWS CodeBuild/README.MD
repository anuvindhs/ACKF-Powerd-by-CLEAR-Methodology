# AWS CodeBuild

`A fully managed continuous integration service that runs build and test workflows in ephemeral build environments. It executes buildspec-defined build phases using either AWS-provided images or customer-supplied Docker images. It commonly operates as the build/test stage in CI/CD pipelines and integrates with source repositories and artifact stores.`

## 🗂 Resource Category

Developer Tools • Compute

## 🧠 Exam Memory Hook

> **Think: "Source change + buildspec + ephemeral build compute = AWS CodeBuild"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the control plane, the build service platform, the underlying physical infrastructure and hypervisor, and the container runtime for AWS-provided build environments; AWS also provides managed build images and the APIs and service endpoints used to start and monitor builds. AWS secures and patches the physical infrastructure, the hypervisor, and the managed service runtime components. AWS provides integrations with CloudWatch for logs and metrics and with other AWS services for artifact storage and image repositories.

**Customer responsibilities:** The customer configures CodeBuild projects, buildspec files, environment variables, compute type, service role permissions, VPC configuration when builds need private network access, and the source and artifact locations; the customer supplies and secures any custom Docker images in ECR or external registries, configures IAM policies, and monitors build logs and metrics. The customer is responsible for the contents of build commands, test suites, build artifacts, and any secrets or credentials used during builds.

**Patching responsibilities:** AWS patches the physical infrastructure and hypervisor that host CodeBuild; AWS maintains and patches the managed service platform and the runtimes inside AWS-provided managed build images. If the customer uses custom Docker images, the customer is responsible for patching the guest operating system, runtimes, libraries, dependencies, and any software inside those images; the customer also patches their application code and build-time dependencies.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    Dev["Developer"]
    CC["AWS CodeCommit"]
    CP["AWS CodePipeline"]
    CB["AWS CodeBuild"]
    S3["Amazon S3 (artifacts)"]
    ECR["Amazon ECR (images)"]
    CW["Amazon CloudWatch Logs"]
    Dev --> CC
    CC --> CP
    CP --> CB
    CB --> S3
    CB --> ECR
    CB --> CW
```

## 💡 Top 5 Features

- Runs builds and tests in ephemeral container-based build environments managed by the service.
- Supports AWS-provided build images and user-supplied Docker images from Amazon ECR or public registries.
- Uses buildspec.yml to declare build phases, commands, artifacts, and environment variables.
- Outputs build logs and metrics to Amazon CloudWatch and can upload artifacts to Amazon S3 or push images to Amazon ECR.
- Can run builds with VPC configuration to access private resources such as databases or internal services.

## ✅ Top 5 Use Cases

- Perform CI build and test stages inside a CI/CD pipeline to produce deployable artifacts and test results.
- Build container images as part of a pipeline and push them to Amazon ECR for later deployment to container services.
- Run automated unit, integration, or functional tests in isolated ephemeral environments to validate commits or pull requests.
- Package compiled binaries or static website assets and upload artifacts to Amazon S3 for deployment or distribution.
- Execute custom security or compliance scanning tools during build steps to produce scan reports and artifacts.

## 🏗 Architecture Placement

CodeBuild is the CI build and test execution engine in a CI/CD workflow and is typically invoked by pipeline services or source repository events. Source providers and CI orchestrators send build requests to CodeBuild, which runs build commands and produces artifacts sent to S3 or container images pushed to ECR, while logs and metrics go to CloudWatch. CodeBuild projects are regional and operate within the caller's AWS account, and builds can be configured to run in a VPC when private network access is required. Integration and permission management are handled through IAM service roles and resource policies.

## 🎯 Commonly Used With

```
- AWS CodePipeline
- AWS CodeCommit
- Amazon S3
- Amazon ECR
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A technology team triggers CodeBuild from CodePipeline to compile a microservice, run tests, and push a Docker image to Amazon ECR for ECS deployment.
- A financial services CI pipeline runs unit and integration tests in CodeBuild inside a VPC to access a test database before promoting artifacts.
- A retail platform uses CodeBuild to compile front-end static assets and upload the optimized bundle to Amazon S3 for CDN distribution.
- A healthcare development team runs compliance and dependency scanning tools in CodeBuild as part of pull request validation to produce audit artifacts.
- A government project builds and packages backend services with CodeBuild and stores signed build artifacts in encrypted S3 buckets for deployment.

## 🎓 AWS Exam Clues

- Used when you need a managed, ephemeral build environment that executes buildspec-defined build phases.
- Pick CodeBuild when pipeline automation must run arbitrary build commands, tests, or produce artifacts without managing build servers.
- Use custom Docker images in CodeBuild when builds require specific OS packages or toolchains that AWS-managed images do not provide.
- Configure builds to run in a VPC when build steps must access private resources, which requires additional IAM and network setup.
- CodeBuild requires an IAM service role and integrates with CloudWatch for logs, so consider permission scope and log retention when designing pipelines.

## 📝 Quick Revision

> AWS CodeBuild is a fully managed CI service that runs builds and tests in ephemeral container environments using buildspec definitions. Use it for automated build/test stages integrated with CodePipeline, and consider artifact security, IAM service roles, and patching responsibilities for custom build images.

## 🏷 Keywords

`buildspec.yml` • `build project` • `build environment` • `managed image` • `custom image` • `Amazon ECR` • `artifacts` • `Amazon S3` • `VPC build` • `service role` • `CloudWatch Logs` • `ephemeral compute`
