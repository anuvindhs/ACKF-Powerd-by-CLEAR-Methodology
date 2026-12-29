# AWS PrivateLink

`AWS PrivateLink provides private connectivity between virtual private clouds (VPCs), AWS services, and customer or partner services without exposing traffic to the public internet. It uses interface VPC endpoints based on elastic network interfaces with private IPs in your VPC. It is commonly used to securely access AWS services, third‑party SaaS, or cross‑account applications over the AWS network.`

## 🗂 Resource Category

Networking and Content Delivery • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Private service access over AWS network without internet = AWS PrivateLink"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS designs, operates, and patches the underlying physical network, VPC infrastructure, and PrivateLink service control plane that provisions and manages interface and gateway endpoints. AWS secures the data plane at the infrastructure level, including the routing within the AWS network that carries PrivateLink traffic between VPCs and AWS services or endpoint services. AWS maintains and updates the platform components that implement endpoint services for native AWS services. AWS also manages the availability and scaling of the PrivateLink service infrastructure itself.

**Customer responsibilities:** The customer designs VPC architectures, subnets, security groups, and routing to and from interface endpoints, as well as any Network Load Balancer and endpoint service resources they expose. The customer configures access policies on VPC endpoints and endpoint services, including AWS Identity and Access Management permissions and resource-based policies controlling which principals or VPCs can connect. The customer remains responsible for securing and monitoring the applications behind PrivateLink, logging and analyzing access via services like AWS CloudTrail and Amazon VPC Flow Logs, and validating compliance with internal security requirements. Customers must manage lifecycle operations such as creating, updating, and deleting endpoints and their associated network infrastructure.

**Patching responsibilities:** AWS patches the physical hosts, networking fabric, and service platform that implement PrivateLink endpoints and data plane routing, as well as the managed endpoint infrastructure for native AWS services. Customers patch and maintain any Amazon EC2 instances, containers, or on-premises services that sit behind their own Network Load Balancers when they publish an endpoint service over PrivateLink. There is no guest operating system on the PrivateLink endpoint ENI itself exposed to the customer, so OS-level patching applies only to customer-owned compute resources behind the service. Customers also maintain any application libraries, dependencies, and business logic accessed via PrivateLink connections.

## 🎯 Commonly Used With

- Amazon VPC
- Elastic Load Balancing
- AWS Transit Gateway
- AWS Identity and Access Management
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    A["Client application in VPC A"]
    EP["Interface VPC endpoint (AWS PrivateLink)"]
    NLB["Network Load Balancer (endpoint service owner VPC)"]
    APP["Application targets (EC2, containers)"]
    SVC["AWS managed service with PrivateLink endpoint"]

    A --> EP
    EP --> SVC

    A2["Client in consumer VPC"]
    EP2["Interface VPC endpoint to custom service"]
    A2 --> EP2
    EP2 --> NLB
    NLB --> APP

    ONPREM["On-premises network over VPN/Direct Connect"]
    TGW["AWS Transit Gateway"]
    ONPREM --> TGW
    TGW --> A

    NOTE["Traffic stays on AWS network and uses private IPs, no internet gateway or public IPs."]
```

## 💡 Top 5 Features

- Provides interface VPC endpoints that use private IP addresses to reach supported AWS services without traversing the public internet, reducing exposure to internet-based threats.
- Supports publishing your own applications as endpoint services behind a Network Load Balancer so other VPCs and accounts can access them privately over the AWS network.
- Integrates with VPC security groups and resource-based policies so you can control which principals and VPCs are allowed to connect to a given endpoint or endpoint service.
- Keeps traffic between VPCs and supported services on the AWS network path, which can simplify compliance requirements that restrict internet egress for sensitive workloads.
- Decouples network connectivity from VPC peering by allowing selective, service-level access instead of full, bidirectional VPC routing, which helps enforce least-privilege network design.

## ✅ Top 5 Use Cases

- Allow private access from application VPCs to AWS APIs such as Amazon S3 or Amazon DynamoDB without using internet gateways or NAT gateways to meet strict egress controls.
- Expose a shared internal platform service in one VPC as a PrivateLink endpoint service so multiple application VPCs in different accounts can consume it without VPC peering.
- Let highly regulated workloads connect to third-party SaaS providers that support AWS PrivateLink while keeping traffic off the public internet for compliance and security reasons.
- Provide controlled cross-account access to a microservice running behind a Network Load Balancer while avoiding the broader routing trust and CIDR overlap issues of VPC peering.
- Connect on-premises environments through VPN or AWS Direct Connect to a VPC that then uses PrivateLink endpoints, centralizing outbound access to AWS services in a single inspected VPC.

## 🏗 Architecture Placement

AWS PrivateLink operates at the VPC networking layer as interface endpoints inside a consumer VPC that connect to AWS services or custom endpoint services in another VPC or AWS account. Applications inside the consumer VPC send traffic to private IP addresses on the interface endpoints, which then traverse the AWS network to the target service. Endpoint services typically sit behind Network Load Balancers in provider VPCs, or are managed directly by AWS for supported services. It is regional and VPC-based, and its main failure boundaries are the availability of the interface endpoint ENIs in the consumer subnets, the Network Load Balancer or target service in the provider VPC, and the underlying AWS networking infrastructure.

## 🌍 5 Real-World Examples

- A financial services firm uses AWS PrivateLink interface endpoints to reach Amazon S3 from trading applications in isolated VPCs so no traffic requires internet egress.
- A healthcare provider publishes an internal patient data API behind a Network Load Balancer and exposes it via PrivateLink to separate analytics VPCs, limiting network access to the service only.
- A retail company connects multiple AWS accounts' application VPCs to a shared logging and monitoring service VPC using PrivateLink instead of transitive routing, simplifying network segmentation.
- A telecommunications operator uses PrivateLink to connect their core network workloads in one VPC to third-party fraud detection SaaS that supports PrivateLink, keeping traffic on the AWS backbone.
- An education technology platform centralizes common authentication and user profile services in a provider VPC and grants cross-account VPCs PrivateLink access, reducing the need for broad VPC peering.

## 🎓 AWS Exam Clues

- Requirement to access AWS services like Amazon S3 or Amazon DynamoDB from private subnets without internet gateways, public IPs, or NAT often points to interface VPC endpoints using PrivateLink.
- Scenarios needing private, service-level cross-account or cross-VPC access without full routing trust, and avoiding CIDR overlap problems, typically suggest AWS PrivateLink over VPC peering.
- If a question mentions exposing an internal service to external customers' VPCs securely and privately, with Network Load Balancer and endpoint services, it aligns with AWS PrivateLink.
- When the requirement is to keep traffic off the public internet for compliance while using SaaS or AWS APIs, PrivateLink is a strong candidate compared to VPN or internet-based endpoints.
- If the design asks for restricted one-way access from consumers to a service without allowing the provider VPC to initiate connections back, PrivateLink fits better than VPC peering or Transit Gateway.

## 📝 Quick Revision

> AWS PrivateLink delivers private connectivity to AWS and custom services via interface endpoints with private IPs, keeping traffic on the AWS network instead of the public internet. Use it for strict egress, cross-account, or SaaS access requirements where you want service-level connectivity instead of full VPC routing. Consider endpoint placement across Availability Zones, the cost of each endpoint and data processed, and the reliance on Network Load Balancers for custom endpoint services.

## 🏷 Keywords

`Interface VPC endpoint` • `Gateway VPC endpoint` • `Endpoint service` • `Network Load Balancer` • `Consumer VPC` • `Provider VPC` • `Cross-account access` • `Private connectivity` • `Service-level access` • `No internet gateway` • `Resource-based policy` • `VPC peering alternative`
