# AWS Batch

`AWS Batch is a managed service for running batch computing workloads by queuing and scheduling jobs onto managed compute resources. It operates using job definitions, job queues, and compute environments that use Amazon EC2 or AWS Fargate as the execution layer. It typically sits as the orchestration layer for asynchronous, parallel, and high-throughput container or script-based workloads in an AWS architecture.`

## 🗂 Resource Category

Compute • Management and Governance

## 🧠 Exam Memory Hook

> **Think: "Queued container or script jobs + managed scheduler + EC2/Fargate compute = AWS Batch"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and patches the AWS Batch control plane and service platform, regional endpoints, and the underlying physical infrastructure; when AWS Fargate is selected, AWS also manages the Fargate compute infrastructure and runtime. AWS provides APIs, the scheduler, and integrations with other AWS services used by the service platform. AWS is responsible for availability and security of the AWS-managed control plane components.

**Customer responsibilities:** The customer configures job definitions, job queues, compute environments, container images, IAM roles and policies, VPC/subnet and security groups for VPC-enabled compute, and monitoring/alerting; the customer supplies and secures job payloads, data, and container images. The customer is responsible for runtime configuration inside containers, application code, libraries, and any guest operating system on self-managed EC2 instances.

**Patching responsibilities:** AWS patches AWS-owned physical infrastructure and the AWS Batch control plane; AWS patches the hypervisor and host OS for EC2 instances. For compute: when using Amazon EC2 compute environments, the customer is responsible for patching the guest operating system, installed runtimes, libraries, and applications on EC2 instances; when using AWS Fargate, AWS patches the managed compute runtime and infrastructure. The customer is responsible for patching container images, application libraries, dependencies, and customer-deployed applications.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    CI["User or CI scheduler"]
    BATCH["AWS Batch"]
    CE["Compute environment (EC2/Fargate)"]
    ECR["Amazon Elastic Container Registry"]
    S3["Amazon S3"]
    CW["Amazon CloudWatch"]
    CI --> BATCH
    BATCH --> CE
    CE --> ECR
    CE --> S3
    BATCH --> CW
```

## 💡 Top 5 Features

- Managed job queue and scheduler that places jobs onto configured compute environments.
- Support for containerized job definitions with CPU, memory, environment, and IAM role configuration.
- Support for single-node, array jobs, and multi-node parallel jobs for distributed workloads.
- Ability to use Amazon EC2 or AWS Fargate compute environments and scale compute resources based on queued demand.
- Configurable job dependencies, retry strategies, and per-job timeouts.

## ✅ Top 5 Use Cases

- Batch data processing that runs large numbers of independent containerized tasks reading and writing to Amazon S3.
- ETL pipelines where jobs are queued and executed on demand or on a schedule, decoupling orchestration from compute.
- Media processing or transcoding workloads that require many parallel container jobs and integration with object storage.
- High performance computing (HPC) style workloads using multi-node parallel jobs across EC2 instances.
- CI/CD test or build farms where ephemeral compute is provisioned to run containerized build or test jobs at scale.

## 🏗 Architecture Placement

AWS Batch sits as the job orchestration layer that receives job submissions (from users, CI systems, EventBridge, or SDKs) and schedules them to compute environments that run inside a VPC when configured. It typically connects to container image storage such as Amazon Elastic Container Registry, object storage like Amazon S3 for job data, and monitoring services such as Amazon CloudWatch. Placement is regional and depends on the compute environment configuration (EC2 instance types, subnets, and Fargate availability).

## 🎯 Commonly Used With

```
- Amazon EC2
- AWS Fargate
- Amazon Elastic Container Registry
- Amazon S3
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A financial services analytics team submits nightly risk calculation container jobs to AWS Batch that scale EC2 instances to process large datasets stored in S3, separating orchestration from compute infrastructure management.
- A media company uses AWS Batch to queue and run thousands of parallel video transcoding container jobs that pull source files from S3 and write outputs back to S3 for downstream delivery.
- A research organization runs multi-node parallel simulation jobs on EC2 compute environments provisioned by AWS Batch to execute tightly coupled HPC workloads.
- A retail analytics pipeline uses AWS Batch to execute containerized ETL jobs triggered by data arrival in S3, simplifying scheduling and retry behaviour.
- A software development team runs isolated CI test jobs in AWS Batch using Fargate compute environments to avoid managing transient EC2 instances for each test run.

## 🎓 AWS Exam Clues

- Choose AWS Batch when you need a managed job scheduler and queuing for many container or script-based batch tasks.
- Compute model choice (EC2 vs Fargate) changes operational responsibilities for patching and instance management.
- Look for requirements for array jobs or multi-node parallel jobs when AWS Batch is a likely option.
- If you need tight control over guest OS and installed packages, EC2 compute environments put that responsibility on the customer.
- Integration needs with ECR, S3, IAM and CloudWatch are common signals that AWS Batch fits the architecture.

## 📝 Quick Revision

> AWS Batch is a managed scheduler for running queued and parallel batch jobs using EC2 or Fargate compute environments; use it for high-throughput, asynchronous processing. Production considerations: the chosen compute model affects who patches and manages instances, and you must manage container images, IAM, networking, and logging.

## 🏷 Keywords

`job queue` • `job definition` • `compute environment` • `array jobs` • `multi-node parallel jobs` • `AWS Fargate` • `Amazon EC2` • `Amazon Elastic Container Registry` • `scheduler` • `retry strategy` • `resource requirements` • `Amazon CloudWatch logs`
