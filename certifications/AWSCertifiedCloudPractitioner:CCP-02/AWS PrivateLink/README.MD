# AWS PrivateLink

`AWS PrivateLink is a networking service that provides private connectivity between virtual private clouds (VPCs) and supported AWS or third-party services using interface endpoints. It keeps traffic on the AWS network instead of sending it over the public internet. It is typically used to securely access AWS services or partner/SaaS services from inside a VPC without using public IP addresses or internet gateways.`

## 🗂 Resource Category

Networking and Content Delivery • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Private VPC-to-service access over AWS network, no public internet = AWS PrivateLink"**

---

## 📖 Ownership

**Classification:** Shared Responsibility Service

**AWS responsibilities:** AWS designs, operates, and secures the underlying network infrastructure that enables AWS PrivateLink, including physical data centers, networking hardware, and the PrivateLink control plane. AWS manages and patches the infrastructure that supports interface VPC endpoints and service endpoints, including the underlying hypervisor and managed networking software. AWS ensures that the PrivateLink service enforces its connectivity model so that traffic routed through PrivateLink stays on the AWS network when correctly configured.

**Customer responsibilities:** The customer designs the VPC architecture and decides when and where to create interface VPC endpoints or expose a service through AWS PrivateLink. The customer configures security groups, network access control lists, endpoint policies, DNS settings, and IAM policies that control which principals can use or manage PrivateLink endpoints. The customer monitors connectivity, logs, and security posture, and must ensure their applications, services, and data behind PrivateLink endpoints are secured, backed up, and compliant with organisational policies.

**Patching responsibilities:** AWS patches and maintains the physical network, compute hosts, and the managed networking platform that powers AWS PrivateLink and the interface endpoints. AWS also patches the hypervisor and the underlying service software that runs the PrivateLink control plane and data plane. The customer patches any EC2 instances, containers, or on-premises systems that provide or consume services over PrivateLink, and is responsible for patching application runtimes, libraries, and custom code behind the endpoints. There is no customer-accessible operating system to patch on the PrivateLink endpoint itself; customers instead manage configuration and security policies around those endpoints.

## 🎯 Commonly Used With

- Amazon VPC
- Elastic Load Balancing
- AWS Transit Gateway
- Amazon Route 53
- AWS Identity and Access Management

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["Application in VPC A"]
    EP["Interface VPC Endpoint (AWS PrivateLink)"]
    ENI["Endpoint Network Interfaces in VPC A"]
    SVPC["Service VPC (Provider)"]
    NLB["Network Load Balancer (Service front end)"]
    SVC["Service (e.g., API in VPC)"]

    U --> EP
    EP --> ENI
    ENI --> NLB
    NLB --> SVC
    SVC --> NLB
    NLB --> ENI
    ENI --> U

    note_right of U["Consumer application sends traffic to a private DNS name that resolves to the interface endpoint."]
    note_right of EP["AWS PrivateLink maps the endpoint to one or more elastic network interfaces in the consumer VPC."]
    note_right of SVPC["Service provider exposes the service through a Network Load Balancer in its own VPC." ]
```

## 💡 Top 5 Features

- Provides interface VPC endpoints that allow private connectivity to supported AWS, partner, and customer services without using public IP addresses or internet gateways.
- Keeps data traffic on the AWS network between consumer VPCs and PrivateLink-enabled services when correctly configured, reducing exposure to the public internet.
- Supports publishing your own services behind Network Load Balancers as PrivateLink endpoint services that other VPCs or AWS accounts can privately consume.
- Integrates with VPC security groups and endpoint policies so you can control which resources and principals can send traffic through a PrivateLink endpoint.
- Supports use with DNS, including private DNS options, so applications can connect to services using familiar hostnames rather than hard-coded IP addresses.

## ✅ Top 5 Use Cases

- Allow applications in a private VPC to access AWS services that support interface endpoints without traversing the public internet or requiring an internet gateway.
- Provide private connectivity from multiple customer VPCs to a Software-as-a-Service provider hosted on AWS using PrivateLink-enabled endpoint services.
- Expose an internal platform API from a central VPC to spoke VPCs in other accounts in a hub-and-spoke architecture without peering those VPCs directly.
- Enable regulated workloads to meet strict network isolation requirements by keeping service-to-service traffic on the AWS network rather than using public endpoints.
- Reduce complexity of security rules by routing traffic to shared services, such as logging or monitoring endpoints, through PrivateLink instead of managing public IP access.

## 🏗 Architecture Placement

AWS PrivateLink operates at the VPC networking layer, sitting between a consumer VPC and a provider service that is exposed through an endpoint service, often fronted by a Network Load Balancer. Applications inside a consumer VPC send traffic to a private DNS name or endpoint address, which is mapped to interface endpoints implemented as elastic network interfaces in subnets. Those interfaces connect over the AWS network to the provider service in another VPC or to certain AWS regional services. In an overall architecture, PrivateLink is used to connect isolated VPCs and services without exposing them through public IP addresses, internet gateways, or traditional VPN-based paths.

## 🌍 5 Real-World Examples

- A financial services company connects trading applications in tightly controlled VPCs to a central risk-calculation API VPC using AWS PrivateLink so traffic does not traverse the public internet.
- A healthcare analytics provider offers a managed data-processing API to hospital customers, who connect from their own AWS accounts using PrivateLink endpoint services for private access.
- A retail organisation routes traffic from multiple regional VPCs to a central logging and metrics ingestion VPC over AWS PrivateLink to simplify network security and avoid broad peering.
- A telecommunications company integrates its customer management VPC with a billing SaaS provider that supports AWS PrivateLink, allowing private connectivity without opening outbound internet access.
- A government department exposes shared geospatial services from a central VPC to project VPCs using PrivateLink so each project can consume the service without direct VPC peering or internet access.

## 🎓 AWS Exam Clues

- Scenario mentions accessing an AWS or third-party service privately from a VPC without using public IP addresses, internet gateways, or NAT gateways.
- Requirement states that traffic between VPCs or to a SaaS provider must stay on the AWS network rather than going over the public internet.
- Need to expose a service in one VPC to many other VPCs or AWS accounts without VPC peering and while keeping the provider VPC private.
- Question contrasts VPC peering or VPN with an option that provides one-way, service-style access instead of full VPC-level network connectivity.
- Requirement highlights fine-grained access control using security groups and endpoint policies on per-service connections rather than broad network routing changes.

## 📝 Quick Revision

> AWS PrivateLink provides private, VPC-level access to supported AWS, partner, and customer services using interface endpoints, keeping traffic on the AWS network. Use it when you must reach services from a VPC without exposing traffic to the public internet or creating full network peering. For exams, focus on its role in private connectivity, dependence on VPC configuration, and that charges are typically driven by endpoint hours and data processed through the service when used.

## 🏷 Keywords

`Interface VPC endpoint` • `Endpoint service` • `Consumer VPC` • `Service provider VPC` • `Private connectivity` • `AWS network only` • `No internet gateway` • `Network Load Balancer` • `Private DNS for endpoints` • `Cross-account access` • `SaaS integration` • `Service-style connectivity`
