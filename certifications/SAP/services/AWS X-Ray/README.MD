# AWS X-Ray

`AWS X-Ray is a distributed tracing service that helps developers analyze and debug distributed applications by collecting request-level trace data. It operates by receiving segments and traces from instrumented applications, SDKs, and the X-Ray daemon or agent, then assembling traces and a service map for visualization and analysis. X-Ray typically sits in the application observability layer and integrates with compute and serverless components to show request flows across services.`

## 🗂 Resource Category

Developer Tools • Analytics

## 🧠 Exam Memory Hook

> **Think: "Request-level trace + instrumented SDKs/daemon + service map = AWS X-Ray"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the X-Ray service control plane, APIs, storage and indexing for collected traces, and the managed service platform; AWS also manages and patches the physical infrastructure and the managed service runtime that host the X-Ray backend. AWS provides the X-Ray console, service endpoints, and service-side capabilities such as trace aggregation, service map generation, and APIs for querying traces. AWS is responsible for the security of the service infrastructure and service-side components.

**Customer responsibilities:** The customer instruments application code with X-Ray SDKs, configures sampling rules and agents/daemons where required, configures IAM policies for access, and manages the privacy and content of annotations and metadata sent to X-Ray. The customer deploys and maintains any X-Ray daemon or agent they run on EC2, containers, or on-premises hosts, monitors trace volume and costs, and uses the X-Ray console or APIs to analyze traces and troubleshoot application issues. The customer is responsible for securing application credentials, access controls, and the application code that generates traces.

**Patching responsibilities:** AWS patches and maintains the underlying physical infrastructure and the managed X-Ray service runtime and control plane. If customers run the X-Ray daemon or agent on EC2 instances or customer-managed containers, the customer is responsible for patching the guest operating system, the daemon/agent, container images, libraries, and dependencies. Customers are responsible for patching their application code, application libraries, and any SDKs they deploy; AWS does not patch customer-managed hosts or application-level dependencies.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Internet users"]
    ALB["Application Load Balancer"]
    APP["Application (EC2/ECS/EKS/Lambda)"]
    XRY["AWS X-Ray"]
    CW["Amazon CloudWatch"]
    DEV["Developer/Observability Console"]
    U --> ALB
    ALB --> APP
    APP --> XRY
    XRY --> CW
    XRY --> DEV
```

## 💡 Top 5 Features

- Distributed request-level tracing using segments and subsegments to record operations and timings.
- Service map generation that visualizes components and connections with latency and error information.
- Configurable sampling rules to limit trace ingestion and control collection rates from instrumented applications.
- Support for X-Ray SDKs and an X-Ray daemon/agent to collect, buffer, and forward trace data from multiple runtimes.
- Trace annotations and metadata that enable searching, filtering, and trace analytics using queries.

## ✅ Top 5 Use Cases

- Identifying and debugging latency hotspots and performance bottlenecks across microservices by following request traces end-to-end.
- Visualizing service dependencies and communication paths in a distributed application to understand failure impact and call chains.
- Troubleshooting errors and exceptions in serverless applications by correlating Lambda invocations with downstream services.
- Analyzing slow database or external API calls by inspecting trace segments and timings for individual requests.
- Validating and monitoring deployment changes by comparing traces and service maps before and after releases.

## 🏗 Architecture Placement

AWS X-Ray sits in the application observability layer and receives trace segments from instrumented application code, SDKs, or a local daemon/agent. Instrumented compute (for example EC2, containers, or Lambda) sends trace data to X-Ray, which provides a service map and trace data accessible via the console and APIs; X-Ray commonly integrates with CloudWatch for related metrics and alarms. X-Ray is a regional service and is used alongside logging and metric systems to provide request-level visibility.

## 🎯 Commonly Used With

```
- AWS Lambda
- Amazon EC2
- Amazon ECS
- Amazon EKS
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A retail ecommerce platform uses X-Ray to trace checkout requests across front-end, payment, and inventory microservices to quickly locate the service causing latency during peak traffic.
- A banking API uses X-Ray to trace multi-step payment authorizations across internal and third-party services to reduce mean time to resolution for failed transactions.
- A healthcare application uses X-Ray to trace requests through a serverless ingestion pipeline to identify which Lambda function and downstream service introduced errors during processing.
- A media processing pipeline uses X-Ray to trace video upload requests through transcoding microservices to isolate time-consuming operations and improve debugging.
- A logistics system uses X-Ray to trace order processing flows across microservices to identify intermittent failures in the routing service and enable targeted remediation.

## 🎓 AWS Exam Clues

- Choose X-Ray when you need request-level, distributed tracing and service maps across microservices or serverless components.
- Instrumentation is required: SDKs or a daemon must be added to application code or compute for traces to be collected.
- Use sampling rules when trace volume must be controlled to limit ingestion, storage, and analysis costs.
- X-Ray complements logging and metrics; use it for root-cause tracing rather than as a replacement for structured logs or metrics.
- Access and analysis require appropriate IAM permissions because trace data can contain application-level metadata and annotations.

## 📝 Quick Revision

> AWS X-Ray provides distributed tracing and a service map to follow requests across microservices and serverless components. Use it when you need end-to-end, request-level visibility; plan for instrumentation, sampling configuration, and protection of trace metadata. Integrate with logging and metrics and manage daemon/SDK upgrades and IAM access carefully in production.

## 🏷 Keywords

`distributed tracing` • `trace segment` • `subsegment` • `service map` • `sampling rules` • `X-Ray daemon` • `X-Ray SDK` • `annotation` • `metadata` • `trace analytics` • `latency profiling` • `request tracing`
