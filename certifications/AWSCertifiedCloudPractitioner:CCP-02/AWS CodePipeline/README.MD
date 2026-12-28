# AWS CodePipeline

`AWS CodePipeline is a fully managed continuous delivery (CD) service that automates software release workflows. It models your release process as a series of configurable stages such as source, build, test, and deploy. It typically sits between your code repository and your deployment targets, orchestrating other AWS and third‑party tools.`

## 🗂 Resource Category

Developer Tools • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Automated release steps from commit to deploy = AWS CodePipeline"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying CodePipeline control plane, including the service APIs, orchestration engine, service-managed infrastructure, and regional availability. AWS manages scaling of the pipeline orchestration layer so that it can coordinate actions such as source pulls, build triggers, and deployments without the customer provisioning servers. AWS patches and maintains the infrastructure, operating systems, and runtimes used internally by the CodePipeline service to schedule and run its managed actions and integrations.

**Customer responsibilities:** The customer designs and configures each pipeline, including stages, actions, approval steps, connections to source repositories, build systems, and deployment targets. The customer is responsible for IAM policies, roles, and permissions that control who can change pipelines and what resources pipeline actions can access. The customer also secures and maintains all integrated resources such as AWS CodeCommit repositories, AWS CodeBuild projects, AWS CodeDeploy applications, Amazon S3 buckets, and any third-party tools. The customer must monitor pipeline execution results, respond to failures, and ensure that application code, buildspecs, and deployment configuration are correct and compliant with organisational policies.

**Patching responsibilities:** AWS patches the physical infrastructure, network, and service platform that run AWS CodePipeline and its internal components. There is no customer-managed guest operating system within CodePipeline itself. When CodePipeline triggers other services, patching for those services follows their own shared responsibility models, for example customers patch build images and application dependencies used by AWS CodeBuild or application code deployed to Amazon EC2. The customer is responsible for updating pipeline definitions, artifact formats, and any custom actions or integrations, as well as patching application code and libraries that the pipeline builds and deploys.

## 🎯 Commonly Used With

- AWS CodeCommit
- AWS CodeBuild
- AWS CodeDeploy
- AWS Lambda
- Amazon S3

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    D["Developer"]
    R["Source repo (AWS CodeCommit or others)"]
    P["AWS CodePipeline"]
    B["AWS CodeBuild (build and tests)"]
    A["Manual approval"]
    C["AWS CodeDeploy or AWS Lambda deployment"]
    T["Target environment (Amazon EC2, AWS Lambda, Amazon ECS, etc.)"]
    D --> R
    R --> P
    P --> B
    B --> A
    A --> C
    C --> T
```

## 💡 Top 5 Features

- Visual modelling of release workflows as ordered stages and actions, making it easier to understand and standardise deployment processes.
- Native integration with AWS CodeCommit, AWS CodeBuild, AWS CodeDeploy, AWS Lambda, and Amazon S3 for end-to-end automation on AWS.
- Support for manual approval actions so humans can review and approve changes before promotion to sensitive environments such as production.
- Automatic triggers based on source code changes or artifact updates so new commits can start the pipeline without manual intervention.
- Support for integrating third-party tools through webhooks and custom actions, allowing existing CI/CD tooling to be orchestrated from a central pipeline.

## ✅ Top 5 Use Cases

- Automating application deployments from a code repository to development, test, and production environments using a consistent release process.
- Coordinating builds, automated tests, and deployments whenever new code is pushed, reducing manual handoffs between teams.
- Implementing gated releases where security or business owners must approve changes before they reach production.
- Orchestrating multi-environment deployments where the same artifact is promoted through staging, performance testing, and production environments.
- Integrating existing external build or testing systems into an AWS-based deployment workflow without writing custom orchestration scripts.

## 🏗 Architecture Placement

AWS CodePipeline sits in the DevOps and release management layer of an AWS architecture, between the source code system and deployment targets. It is typically triggered by changes in a source repository or artifacts in an Amazon S3 bucket. It orchestrates actions in services such as AWS CodeBuild, AWS CodeDeploy, AWS Lambda, and various deployment targets like Amazon EC2, Amazon ECS, or AWS Lambda functions. Users and tools mainly interact with it through the AWS Management Console, AWS CLI, SDKs, or integrated developer tools.

## 🌍 5 Real-World Examples

- A retail organisation uses AWS CodePipeline to automatically build, test, and deploy its e-commerce web application to Amazon EC2 across separate development, staging, and production environments, reducing manual release effort.
- A financial services team configures AWS CodePipeline to coordinate source control, automated security tests, and approvals before deploying new APIs to AWS Lambda, improving governance of changes.
- A media company uses AWS CodePipeline to orchestrate container image builds and deployments to Amazon ECS, ensuring each update passes tests before reaching the live streaming platform.
- A public sector agency sets up AWS CodePipeline with manual approval stages so compliance officers can review changes before applications are deployed to production workloads on Amazon EC2.
- An education technology provider integrates AWS CodePipeline with AWS CodeBuild and AWS CodeDeploy to deliver frequent, incremental updates to students while keeping rollback procedures standardised.

## 🎓 AWS Exam Clues

- Requirement to model and automate an end-to-end software release workflow with stages such as source, build, test, and deploy.
- Scenario mentions integrating multiple DevOps services like AWS CodeCommit, AWS CodeBuild, and AWS CodeDeploy into a single orchestrated process.
- Need to trigger deployments automatically when code is pushed to a repository or when an artifact is updated in an Amazon S3 bucket.
- Requirement for manual approval steps in a deployment pipeline before promoting changes to production.
- Question contrasts building code or running tests (pointing to AWS CodeBuild) with orchestrating stages and approvals (pointing to AWS CodePipeline).

## 📝 Quick Revision

> AWS CodePipeline is a managed continuous delivery service that automates release workflows from source through build, test, and deployment. Use it when you need to orchestrate multiple tools and environments into a consistent, repeatable deployment pipeline. Access is controlled with IAM, and charges are typically driven by the number of active pipelines and usage according to the current pricing model.

## 🏷 Keywords

`continuous delivery` • `release pipeline` • `stages and actions` • `source trigger` • `manual approval` • `artifact store` • `DevOps orchestration` • `integration with CodeBuild` • `integration with CodeDeploy` • `CI/CD workflow` • `automated deployments` • `deployment governance`
