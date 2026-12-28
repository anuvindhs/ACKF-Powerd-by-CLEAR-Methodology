# AWS CodePipeline

`AWS CodePipeline is a managed continuous delivery service that automates the build, test, and deployment stages for application release workflows. It operates as a pipeline orchestration engine that sequences stages and actions and integrates with source repositories, build services, test frameworks, and deployment targets. It normally fits in the CI/CD layer of an AWS architecture, coordinating other services that perform the work of building, testing, and deploying artifacts.`

## 🗂 Resource Category

Developer Tools

## 🧠 Exam Memory Hook

> **Think: "Source-driven CI/CD orchestration for build, test, and deploy automation = AWS CodePipeline"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the CodePipeline control plane, APIs, storage for pipeline configuration, and the underlying service infrastructure and managed runtime. AWS secures and patches the physical infrastructure and the managed service platform components that implement pipeline orchestration. AWS provides the service endpoints, scaling of the control plane, and the integration points used to invoke other AWS services.

**Customer responsibilities:** The customer configures pipeline definitions, stages, actions, IAM roles and policies, artifact locations, and triggers; secures access to source repositories, artifact stores, secrets, and credentials used by actions; monitors pipeline executions and metrics; and maintains, tests, and patches the application code, build scripts, deployment artifacts, container images, or custom action infrastructure they supply. When using custom compute (for example self-managed build agents or EC2-based actions), the customer is responsible for operating and patching that compute.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed CodePipeline control plane and service platform. The customer patches any guest operating systems, runtimes, libraries, dependencies, and applications that run inside customer-managed build or deployment hosts. When integrated services such as AWS CodeBuild or AWS Lambda are used, those services have their own patching responsibilities: CodeBuild patches its managed build environment platform while customers patch custom build images and Lambda customers patch their function code and packaged dependencies.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DEV["Developer"]
    CC["AWS CodeCommit (source)"]
    CP["AWS CodePipeline"]
    CB["AWS CodeBuild"]
    S3["Amazon S3 (artifacts)"]
    CD["AWS CodeDeploy"]
    DEV --> CC
    CC --> CP
    CP --> CB
    CB --> S3
    CP --> CD
```

## 💡 Top 5 Features

- Orchestrates sequential and parallel pipeline stages composed of actions for source, build, test, approval, and deploy.
- Provides native integrations with many AWS services and supports third-party action providers and custom actions.
- Supports source change detection and webhook triggers from repositories and third-party providers to start pipeline executions.
- Uses Amazon S3 as a configurable artifact store for pipeline inputs and outputs.
- Supports manual approval actions and conditional stage transitions to enforce gates in deployment workflows.

## ✅ Top 5 Use Cases

- Automating end-to-end CI/CD workflows that chain source control, build, test, and deployment steps across AWS services.
- Implementing blue/green or rolling deployments by orchestrating AWS CodeDeploy or other deployment actions in a pipeline.
- Delivering serverless applications by integrating source repositories, AWS CodeBuild or AWS SAM, and AWS Lambda deployment actions.
- Automating container build and push workflows by coordinating CodeBuild to produce images and then triggering deployments to Amazon ECR and Amazon ECS.
- Creating gated release workflows with manual approvals and automated tests to enforce compliance and release controls before production deploys.

## 🏗 Architecture Placement

AWS CodePipeline sits in the CI/CD orchestration layer and is invoked by source repositories, webhooks, or manual triggers to sequence build, test, and deploy actions. It typically stores and references artifacts in Amazon S3 and invokes services such as AWS CodeBuild, AWS CodeDeploy, AWS Lambda, or third-party providers to perform work. Pipelines operate at the regional level and can be configured to perform cross-account or cross-region deployments where required. Monitoring and notifications are commonly integrated with Amazon CloudWatch and EventBridge.

## 🎯 Commonly Used With

```
- AWS CodeBuild
- AWS CodeDeploy
- AWS CodeCommit
- AWS Lambda
- Amazon S3
```

## 🌍 5 Real-World Examples

- A financial services team uses CodePipeline to orchestrate automated build, test, and staged deploys of microservices, enabling controlled promotion across dev, test, and production environments.
- A healthcare application team deploys serverless APIs by using CodePipeline to run tests, package artifacts, and update AWS Lambda functions with controlled approvals for compliance.
- An e-commerce retailer automates static website builds and deploys assets to an Amazon S3 website bucket via a CodePipeline that triggers on repository changes.
- A telecommunications operations group coordinates container builds with CodeBuild and uses CodePipeline to push images to Amazon ECR and deploy updates to Amazon ECS clusters.
- A government digital service implements a pipeline that includes automated security scans, manual approval gates, and then deploys to isolated production accounts using cross-account actions.

## 🎓 AWS Exam Clues

- Choose CodePipeline when you need a managed orchestration layer that sequences build, test, and deploy actions across services.
- Use CodePipeline when source-change triggers and integration with other AWS developer tools are required for CI/CD automation.
- Remember CodePipeline orchestrates actions but relies on services like CodeBuild or CodeDeploy to perform builds and deployments.
- Consider IAM service roles, artifact storage (S3), and cross-account permissions when designing multi-account or multi-region pipelines.
- If you need highly custom orchestration beyond pipeline actions or proprietary control, evaluate custom automation or other orchestration tools.

## 📝 Quick Revision

> AWS CodePipeline is a managed CI/CD orchestration service that sequences source, build, test, approval, and deploy actions. Use it when you require automated, source-triggered release workflows, and plan for artifact storage (S3), IAM roles, monitoring, and the patching responsibilities of any custom compute used in pipeline actions.

## 🏷 Keywords

`pipeline` • `stages` • `actions` • `artifact store` • `webhook trigger` • `manual approval` • `service role` • `cross-account action` • `third-party action` • `artifact encryption` • `source integration` • `pipeline execution`
