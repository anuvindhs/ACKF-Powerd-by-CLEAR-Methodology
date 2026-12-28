# AWS Wavelength

`AWS Wavelength extends AWS infrastructure to service provider 5G networks so you can run applications in Wavelength Zones close to mobile users. It embeds AWS compute and storage in telecom data centers to reduce network hops to mobile devices. It is typically used alongside a parent AWS Region to host ultra‑low‑latency application components at the edge while backend services remain in the Region.`

## 🗂 Resource Category

Networking and Content Delivery • Compute

## 🧠 Exam Memory Hook

> **Think: "5G mobile devices + ultra‑low latency edge compute near carriers = AWS Wavelength"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS operates, secures, and patches the AWS Wavelength Zones hardware, networking, and managed service platform in collaboration with telecom providers. AWS manages the control plane that provisions subnets, carrier gateways, and supported compute and storage resources within Wavelength Zones. AWS maintains and patches the underlying physical servers, networking devices, storage, and hypervisor layers hosting services such as Amazon EC2 instances and Amazon EBS volumes in Wavelength Zones.

**Customer responsibilities:** The customer designs the VPC architecture that extends into Wavelength Zones, including subnets, routing, security groups, and network access controls. The customer configures, secures, and monitors the EC2 instances, containers, and applications deployed in Wavelength Zones, including IAM policies, OS hardening, data protection, and logging. The customer remains responsible for high‑availability design across Availability Zones, Regions, and Wavelength Zones, including how traffic fails over if a Wavelength Zone or carrier path becomes unavailable.

**Patching responsibilities:** AWS patches and maintains the physical infrastructure, network fabric, and hypervisor layers used by Wavelength Zones, as well as the managed control plane components. For resources like Amazon EC2 instances in Wavelength Zones, the customer patches the guest operating system, application runtimes, libraries, and custom code, just as in standard Availability Zones. The customer also manages updates to container images, deployment pipelines, and any client application logic on mobile devices that depend on low‑latency access to Wavelength workloads.

## 🎯 Commonly Used With

- Amazon EC2
- Amazon VPC
- Elastic Load Balancing
- Amazon CloudWatch
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["5G mobile device"]
    RAN["Telecom 5G network"]
    CG["Carrier gateway in VPC"]
    WZEC2["Amazon EC2 (Wavelength Zone)"]
    WZSubnet["Wavelength Zone subnet"]
    REGALB["Application Load Balancer (Region)"]
    REGEC2["Amazon EC2 (Region backend)"]
    R53["Amazon Route 53 (optional DNS)"]

    U --> RAN
    RAN --> CG
    CG --> WZSubnet
    WZSubnet --> WZEC2
    U --> R53
    R53 --> REGALB
    WZEC2 --> REGALB
    REGALB --> REGEC2

    note right of WZEC2["Latency‑sensitive logic runs close to 5G device in Wavelength Zone;
backend processing and databases typically run in the parent Region."]
```

## 💡 Top 5 Features

- Provides AWS infrastructure in Wavelength Zones that are co‑located with 5G networks to reduce network hops between mobile devices and application endpoints.
- Supports extending an Amazon VPC into Wavelength Zones so edge resources use familiar VPC constructs such as subnets, route tables, and security groups.
- Enables running Amazon EC2 instances in Wavelength Zones so existing EC2‑based applications can be adapted for ultra‑low‑latency mobile access.
- Integrates with carrier gateways to route traffic from a telecom provider’s 5G network directly into Wavelength Zones while maintaining connectivity back to the parent Region.
- Uses the parent Region for control plane operations and most managed services, allowing edge workloads to access regional resources such as databases and analytics platforms.

## ✅ Top 5 Use Cases

- Hosting latency‑sensitive components of mobile AR or VR applications in Wavelength Zones so 5G users experience responsive interactions while heavy processing remains in the Region.
- Running real‑time video analytics for live event streaming near stadiums so frames are processed close to 5G cameras before summarized data is sent back to the Region.
- Supporting connected vehicle or V2X applications where decision logic close to 5G networks reduces round‑trip time while central coordination systems run in the Region.
- Processing online gaming sessions in Wavelength Zones so game state updates reach players over 5G with reduced network distance while matchmaking services run regionally.
- Enabling industrial IoT applications that send sensor data over 5G to Wavelength‑hosted services for rapid control decisions, with historical storage and reporting in the Region.

## 🏗 Architecture Placement

AWS Wavelength places compute and networking resources inside telecom provider facilities at the edge while remaining logically part of your Amazon VPC in a parent Region. Mobile devices on 5G networks send traffic through the carrier network into carrier gateways that route to Wavelength subnets. Edge components in Wavelength Zones typically communicate back to Regional services such as databases, queues, and storage for stateful or batch processing. Architects need to consider that Wavelength Zones are separate failure and connectivity domains from Availability Zones and design fallbacks to Regional endpoints where appropriate.

## 🌍 5 Real-World Examples

- A mobile gaming company runs game servers in Wavelength Zones so 5G players receive faster in‑game updates while core account services stay in a central Region.
- A logistics provider analyzes 5G‑connected truck telemetry in Wavelength Zones near major cities to make routing decisions quickly, while long‑term data is stored and processed regionally.
- A media organization uses Wavelength Zones to perform live video transcoding near stadiums over 5G, improving viewer experience while archives are maintained in the Region.
- A healthcare provider streams data from portable diagnostic devices over 5G into Wavelength Zones for quick triage decisions, while electronic health records remain in a secure Regional backend.
- A smart manufacturing operator connects 5G robots to control services hosted in Wavelength Zones for responsive movements, with planning systems and reporting tools running in the Region.

## 🎓 AWS Exam Clues

- Requirement mentions 5G mobile users needing ultra‑low‑latency access to application endpoints with minimal network distance from the device.
- Scenario describes extending an Amazon VPC into telecom provider locations while still managing subnets, route tables, and security groups from the parent Region.
- Workload needs part of the application to run at the network edge but still integrate with Regional services like databases or analytics platforms.
- Question highlights collaboration with telecom providers and mentions Wavelength Zones as distinct from Availability Zones in terms of placement and connectivity.
- Design requires consistent AWS tooling, APIs, and EC2‑based deployment models for edge locations integrated with 5G networks rather than generic on‑premises edge.

## 📝 Quick Revision

> AWS Wavelength deploys AWS infrastructure into telecom 5G networks so you can run latency‑sensitive parts of applications close to mobile users. Use it when 5G devices require very short network paths to application logic but still need access to Regional AWS services. Consider Wavelength Zones as separate connectivity and failure domains and plan fallbacks to Region‑hosted endpoints plus the added cost of edge capacity and data transfer.

## 🏷 Keywords

`Wavelength Zone` • `5G edge compute` • `Carrier gateway` • `VPC extension` • `Mobile ultra‑low latency` • `Telecom provider integration` • `Regional backend` • `Edge EC2 instances` • `Latency‑sensitive workloads` • `Network hops reduction` • `5G application placement` • `Parent Region connectivity`
