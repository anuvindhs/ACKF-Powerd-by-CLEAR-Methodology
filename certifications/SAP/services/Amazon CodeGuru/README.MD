# Amazon CodeGuru

`Amazon CodeGuru is a managed service that provides automated code review (Reviewer) and runtime application profiling (Profiler) using machine learning to identify code quality and performance issues. It operates by analysing source code or runtime telemetry and presenting findings and recommendations through the service console and APIs. It normally fits into CI/CD pipelines and application runtime monitoring workflows to support developer and SRE teams.`

## 🗂 Resource Category

Developer Tools • Artificial Intelligence and Machine Learning

## 🧠 Exam Memory Hook

> **Think: "Code review + runtime profiling + CI/CD integration = Amazon CodeGuru"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the CodeGuru control plane, analysis engines, machine learning models used for recommendations, APIs, console, and the underlying service infrastructure. AWS secures and maintains the regional service endpoints, manages service scaling, and patches the managed service platform and underlying physical infrastructure and hypervisor. AWS stores and processes analysis and profiling data within the managed service environment according to the service's data model.

**Customer responsibilities:** The customer configures repository and CI/CD access, IAM permissions, and service settings; integrates CodeGuru into pull-request or build workflows; installs and configures the Profiler agent in application runtimes where required; evaluates and applies recommendations to code and applications; and monitors findings and remediation progress. The customer remains responsible for securing repository credentials, application hosts, and any infrastructure that runs the profiler agent or hosts source code.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, hypervisor, and the managed CodeGuru service platform, including the analysis engines and console. The customer patches guest operating systems and any compute hosts (for example EC2 instances or container images) that run the Profiler agent, as well as application runtimes, libraries, dependencies, and their own application code; the customer is responsible for updating profiler agent versions when required.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    DEV["Developer commit"]
    CC["AWS CodeCommit"]
    PIPE["AWS CodePipeline"]
    BUILD["AWS CodeBuild"]
    CGR["Amazon CodeGuru Reviewer"]
    APP["Application runtime (EC2/ECS)"]
    AGENT["Profiler agent"]
    CGP["Amazon CodeGuru Profiler"]
    DEV --> CC
    CC --> PIPE
    PIPE --> BUILD
    BUILD --> CGR
    BUILD --> APP
    APP --> AGENT
    AGENT --> CGP
```

## 💡 Top 5 Features

- Automated static code analysis and pull-request reviews driven by machine learning to identify code quality issues.
- Runtime profiler that collects sampled telemetry from instrumented applications to identify CPU and latency hotspots.
- Integration points for repository and CI/CD workflows so analysis can run as part of build and pull-request pipelines.
- Actionable recommendations and suggested code snippets or remediation guidance linked to findings.
- Web-based dashboards and historical profiling views that show aggregated performance data and trends.

## ✅ Top 5 Use Cases

- Automate code reviews in CI/CD to flag maintainability and correctness issues before merging pull requests.
- Collect production or pre-production profiling data to identify CPU-bound methods and latency hotspots in services.
- Surface ML-driven recommendations to guide refactoring or targeted optimization work during development cycles.
- Integrate automated analysis into build pipelines to enforce developer and team code quality standards.
- Continuously profile long-running services to detect regressions in performance after deployments.

## 🏗 Architecture Placement

Amazon CodeGuru typically sits alongside source control and CI/CD systems as a code-analysis service and alongside application runtimes as a profiling service. Reviewer is invoked by repository or pipeline events to analyse code and return findings; Profiler receives sampled telemetry from an in-process agent running on hosts or containers to upload profiling data. It connects to developer tools and dashboards for visibility and to downstream workflows for triage and remediation.

## 🎯 Commonly Used With

```
- AWS CodeCommit
- AWS CodePipeline
- AWS CodeBuild
- Amazon EC2
- Amazon ECS
```

## 🌍 5 Real-World Examples

- A banking development team configures Reviewer in their pipeline to flag concurrency and resource-handling issues in backend services before merge to protect transaction integrity.
- An online retail platform uses Profiler agents on EC2-backed checkout services to find CPU hotspots that cause increased request latency during peak traffic.
- A healthcare SaaS provider integrates CodeGuru Reviewer with their build pipeline to maintain coding best practices and reduce manual code review effort.
- A media processing service deploys Profiler agents in container-based transcoding workers to identify functions responsible for high CPU usage during batch jobs.
- A telecommunications operations team uses Reviewer analysis in CI to detect inefficient SDK usage patterns before deployment to production.

## 🎓 AWS Exam Clues

- Use when you need automated, ML-driven code review integrated into source control or CI/CD pipelines.
- Select Profiler when diagnosing runtime CPU or latency hotspots with a low-overhead sampling agent installed in the application.
- Not intended as a complete replacement for specialised static application security testing or manual code review for business logic.
- Requires repository access and CI/CD integration for Reviewer and installation of profiler agents on target application hosts for Profiler.
- Customer responsibility includes validating recommendations, managing profiler agent versions, and securing repository and host credentials.

## 📝 Quick Revision

> Amazon CodeGuru provides automated static code review (Reviewer) and runtime profiling (Profiler) to surface code quality and performance issues. Use it when you want CI-integrated code analysis and sampled production profiling; remember to install and maintain profiler agents and to validate recommendations before applying changes.

## 🏷 Keywords

`CodeGuru Reviewer` • `CodeGuru Profiler` • `automated code review` • `runtime profiling` • `profiler agent` • `pull request analysis` • `ML recommendations` • `CI/CD integration` • `low-overhead sampling` • `performance hotspots` • `remediation guidance` • `repository integration`
