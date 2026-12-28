# AWS CodeBuild

`AWS CodeBuild is a fully managed build service that compiles source code, runs tests, and produces software packages. It runs build jobs in isolated build environments without you managing build servers. It typically sits in a CI/CD pipeline, triggered by code changes or deployment workflows in other AWS developer tools.`

## 🗂 Resource Category

Developer Tools

## 🧠 Exam Memory Hook

> **Think: "Managed code compilation and test builds on demand = AWS CodeBuild"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying infrastructure, build service control plane, and managed build fleet that runs CodeBuild jobs. AWS manages scaling of the build service, handles provisioning and teardown of build environments, and patches the underlying hardware, networking, and host operating systems for the managed platform. AWS is responsible for maintaining the service APIs, consoles, integrations with other AWS developer tools, and the storage of temporary build environment resources within the service scope.

**Customer responsibilities:** The customer defines build projects, build specifications, environment variables, and IAM permissions that control what CodeBuild can access. The customer is responsible for securing their source code, artifacts, and secrets, for integrating CodeBuild with repositories and artifact stores, and for monitoring build logs and results. The customer must design and maintain their CI/CD process, including when builds run, which tests execute, and how build outputs are deployed or promoted.

**Patching responsibilities:** AWS patches the physical infrastructure, networking, and host operating systems for the CodeBuild managed fleet. When using AWS-provided managed build images, AWS maintains and updates those base images over time, while the customer remains responsible for any additional tools, libraries, or customizations they layer into the build. When customers use custom container images for builds, they are responsible for patching and updating those images, including all operating system packages and libraries inside the container. The customer is always responsible for patching their application source code, build scripts, and any dependencies they include in their projects.

## 🎯 Commonly Used With

- AWS CodeCommit
- AWS CodePipeline
- Amazon S3
- AWS CodeDeploy
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    Dev["Developer pushes code"]
    Repo["Source repository (e.g., AWS CodeCommit)"]
    Pipe["AWS CodePipeline (CI/CD pipeline)"]
    Build["AWS CodeBuild (build and test)"]
    Artifacts["Amazon S3 (build artifacts)"]
    Deploy["AWS CodeDeploy or deployment stage"]
    Logs["Amazon CloudWatch (logs and metrics)"]

    Dev --> Repo
    Repo --> Pipe
    Pipe --> Build
    Build --> Artifacts
    Build --> Logs
    Pipe --> Deploy
    Artifacts --> Deploy
```

## 💡 Top 5 Features

- Fully managed build environments that remove the need to provision or maintain build servers for compiling and testing code.
- Build specifications defined in a simple buildspec file so builds, tests, and commands are version-controlled alongside the source code.
- Support for running builds in container images, allowing teams to standardize build tools and dependencies in repeatable environments.
- On-demand and parallel build execution so multiple builds can run at the same time without manual capacity planning.
- Native integration with AWS developer tools and logging so build jobs plug into CodePipeline, repositories, and CloudWatch for automation and visibility.

## ✅ Top 5 Use Cases

- Automating compilation and packaging of application code every time a change is pushed to a source repository.
- Running automated unit tests and integration tests as part of a CI workflow before changes are merged or deployed.
- Building deployable artifacts such as application packages, container images, or static website bundles to be stored in artifact repositories.
- Providing a repeatable, isolated build environment for teams that do not want to maintain dedicated build servers or virtual machines.
- Integrating with a full CI/CD pipeline so code can move from commit to tested artifact to deployment with minimal manual steps.

## 🏗 Architecture Placement

AWS CodeBuild typically sits in the middle of a CI/CD architecture, receiving source code from repositories and pipeline services when builds are triggered. It connects to source repositories, artifact storage, and other AWS developer tools to fetch code, run build commands, and store outputs. Logs and metrics from build jobs are usually sent to monitoring services for visibility and troubleshooting. It does not host applications in production; instead, it prepares artifacts that are later deployed to compute services by other tools.

## 🌍 5 Real-World Examples

- A retail company uses AWS CodeBuild to automatically compile its web storefront code and run tests whenever developers commit changes, reducing manual build effort.
- A financial services team uses AWS CodeBuild to create deployment packages for backend services and store them in Amazon S3 for controlled release through a separate deployment process.
- An education platform uses AWS CodeBuild within a pipeline to run automated test suites for each pull request, helping catch issues before they reach production.
- A healthcare provider uses AWS CodeBuild to generate container images for internal APIs and push them to a container registry, keeping a consistent build process across teams.
- A media streaming service uses AWS CodeBuild to build microservice artifacts for dozens of services in parallel when changes are merged to the main branch, shortening overall release time.

## 🎓 AWS Exam Clues

- Scenario mentions compiling source code, running automated tests, and producing build artifacts without managing build servers.
- Requirement describes a managed build step inside an AWS CodePipeline workflow triggered by changes in a code repository.
- Question contrasts building and testing code with actually deploying it to runtime environments, pointing to a build-focused service.
- Need to run builds in isolated, repeatable environments using container images for consistent tooling and dependencies.
- Emphasis on pay-per-build usage and avoiding management of CI build infrastructure rather than long-running application hosts.

## 📝 Quick Revision

> AWS CodeBuild is a fully managed build service that compiles code, runs tests, and produces artifacts as part of CI/CD workflows. Use it when you need automated, repeatable builds without managing build servers and want tight integration with other AWS developer tools. Access is controlled with IAM, and costs are driven mainly by build duration, environment size, and the number of builds run.

## 🏷 Keywords

`managed build service` • `buildspec.yml` • `CI/CD` • `continuous integration` • `build environment` • `build project` • `source repository integration` • `build artifacts` • `on-demand builds` • `container-based builds` • `developer tools` • `parallel builds`
