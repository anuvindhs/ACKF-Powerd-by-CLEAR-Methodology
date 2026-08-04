# AWS Wavelength

`AWS Wavelength is an edge computing service that places selected AWS compute and networking resources into telecommunications providers' networks to run applications closer to mobile and connected devices. It operates by providing Wavelength Zones that extend a customer's Amazon VPC to infrastructure hosted at the carrier edge so workloads can be launched there. It normally fits as an edge layer that receives traffic from mobile/carrier networks and forwards to regional AWS services or back-end resources as required.`

## 🗂 Resource Category

Networking and Content Delivery • Compute

## 🧠 Exam Memory Hook

> **Think: "Mobile-edge compute + VPC extension inside carrier network = AWS Wavelength"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates and maintains the Wavelength service platform and the physical infrastructure deployed as Wavelength Zones, manages the integration of those zones with the AWS control plane and regional services, and patches AWS-owned hardware and service platform components. AWS is responsible for securing and maintaining the AWS-managed parts of the network and service control plane that deliver Wavelength functionality. AWS does not manage customer instances, guest operating systems, or customer application code running inside those instances.

**Customer responsibilities:** The customer configures and manages their VPC, subnets, routing, security groups, IAM, and the EC2 or container instances launched into Wavelength Zones; the customer secures, monitors, maintains, and patches guest operating systems, runtimes, libraries, dependencies, and their applications; the customer is responsible for application-level logging, monitoring, backups, and incident response for workloads deployed at the edge. Customers also coordinate any non-AWS network or telco-side requirements with the telecommunications provider when necessary.

**Patching responsibilities:** AWS patches and maintains AWS-owned physical infrastructure and the service platform components that run Wavelength Zones. For EC2-based workloads in Wavelength Zones, AWS patches the underlying physical hosts and hypervisor while the customer patches the guest operating system, installed runtimes, libraries, dependencies, and customer applications. If a separate AWS managed service (for example a serverless runtime) is used in combination with Wavelength where available, AWS patches that managed runtime; otherwise patching of runtimes and application code remains the customer's responsibility.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Mobile users"]
    CARRIER["Carrier network"]
    WZ["AWS Wavelength Zone"]
    VPC["Amazon VPC extension"]
    ALB["Elastic Load Balancing"]
    EC2["Amazon EC2 in Wavelength"]
    S3["Amazon S3 (regional)"]
    U --> CARRIER
    CARRIER --> WZ
    WZ --> VPC
    VPC --> ALB
    ALB --> EC2
    EC2 --> S3
```

## 💡 Top 5 Features

- Enables launching Amazon EC2 compute resources into Wavelength Zones co-located with telco infrastructure.
- Extends Amazon VPC networking into the edge so edge workloads can use VPC addressing, routing, and security controls.
- Integrates with Elastic Load Balancing to direct mobile or carrier traffic to edge-deployed applications.
- Provides a network path that keeps traffic at the edge before backhauling to regional AWS services when required.
- Supports running container and virtual-machine workloads near mobile devices when close proximity to the network edge is required.

## ✅ Top 5 Use Cases

- Run session-hosted game servers at the mobile network edge to reduce network hops between mobile players and game logic.
- Execute real-time media processing (ingest/transcode/initial filtering) at the edge to reduce upstream bandwidth and processing latency.
- Perform local telemetry aggregation and filtering for connected vehicles and IoT devices before forwarding data to regional analytics.
- Host AR/VR or computer-vision inference close to mobile clients to reduce round-trip network time for interactive experiences.
- Operate edge microservices that require direct connectivity to carrier networks while still accessing regional AWS backends.

## 🏗 Architecture Placement

Wavelength sits at the telco edge as an extension of a customer's Amazon VPC inside Wavelength Zones hosted by telecommunications providers; mobile or carrier networks send traffic into a Wavelength Zone where edge EC2 instances or containers receive it, and those edge resources typically connect to regional AWS services or back-end systems as needed. Placement is edge-based and VPC-integrated, and routing flows depend on how the VPC and carrier connectivity are configured. Use of Wavelength depends on presence of a Wavelength Zone in the target carrier location.

## 🎯 Commonly Used With

```
- Amazon EC2
- Amazon VPC
- Elastic Load Balancing
- Amazon EKS
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A mobile gaming operator deploys multiplayer game servers into Wavelength Zones to place game state processing near mobile players for faster response during gameplay.
- A media production workflow runs initial live-video encoding at the edge in Wavelength Zones to reduce the amount of upstream data sent to regional processing pools.
- A telematics provider aggregates vehicle telemetry at the carrier edge using Wavelength Zones to filter and forward only relevant events to centralized analytics.
- A logistics company runs computer-vision inspection workloads in Wavelength Zones connected via carrier networks to provide rapid local decisions on conveyor lines.
- A healthcare telepresence application performs latency-sensitive audio and video processing at the edge in Wavelength Zones before transmitting records to regional storage.

## 🎓 AWS Exam Clues

- Requirement mentions low network hops or processing inside the carrier/mobile network and launching EC2 in edge locations.
- Architecture needs a VPC extension into telco infrastructure so edge workloads can use the same VPC controls as regional resources.
- Workloads require proximity to mobile or 5G-connected devices rather than global CDN caching for static assets.
- Integration with regional AWS services is needed but initial ingress, processing, or egress should occur at the carrier edge.
- If the scenario only requires static caching or global distribution of content without edge compute, consider CloudFront instead.

## 📝 Quick Revision

> AWS Wavelength places compute and networking resources into carrier networks as Wavelength Zones to run VPC-integrated workloads at the edge near mobile devices. Use it when your application requires processing inside the carrier edge and you must manage guest OS, runtimes, and application patching while AWS manages the underlying Wavelength infrastructure. Consider telco availability, VPC configuration, monitoring, and operational coordination with the carrier for production deployments.

## 🏷 Keywords

`Wavelength Zone` • `Edge compute` • `Carrier network` • `VPC extension` • `EC2 in Wavelength` • `Edge deployment` • `Mobile edge` • `Low-latency mobile` • `Elastic Load Balancing integration` • `Regional service backhaul` • `Edge analytics` • `Telecom partner`
