# Amazon Managed Blockchain

`A managed AWS service that makes it easier to create and operate scalable blockchain networks using open-source frameworks such as Hyperledger Fabric and Ethereum. It provides APIs and a control plane to create networks, invite members, and provision managed nodes without directly managing underlying servers. It normally fits into architectures as a regional, VPC‑attached ledger service that applications call to submit transactions and query the distributed ledger.`

## 🗂 Resource Category

Security, Identity, and Compliance • Application Integration

## 🧠 Exam Memory Hook

> **Think: "Consortium governance + managed peers + smart contracts = Amazon Managed Blockchain"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and maintains the underlying physical infrastructure, network, hypervisor, and the Managed Blockchain control plane; AWS provisions and manages managed peer and node instances, underlying service software for managed nodes, and integration endpoints exposed by the service; AWS is responsible for patching and maintaining the service platform and the infrastructure it runs on.

**Customer responsibilities:** The customer configures network membership and governance settings, creates and manages members and invitations, deploys and manages smart contracts/chaincode and client applications, configures IAM permissions and VPC access controls, manages ledger data, and monitors node and network health using CloudWatch or third‑party tooling.

**Patching responsibilities:** AWS patches physical infrastructure, the hypervisor, and the Managed Blockchain service platform including underlying managed node software; the customer is responsible for patching and maintaining any client applications, smart contract code or chaincode, libraries and dependencies used by their applications, and any EC2 instances or containers they run outside of the managed service; if customer-managed compute is used for access or tooling, the customer patches guest operating systems and runtimes.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Client Application"]
    APP["Application Server"]
    MB["Amazon Managed Blockchain"]
    VPC["Amazon VPC (node endpoints)"]
    CW["Amazon CloudWatch"]
    C --> APP
    APP --> MB
    MB --> VPC
    MB --> CW
```

## 💡 Top 5 Features

- Managed provisioning and lifecycle of blockchain nodes and members.
- Support for open-source frameworks such as Hyperledger Fabric and Ethereum.
- APIs for network membership, governance actions, and node management.
- Ability to host node endpoints inside customer VPCs for network isolation.
- Integration points for metrics and logs that can be consumed by Amazon CloudWatch.

## ✅ Top 5 Use Cases

- Consortium blockchain where multiple organizations share a permissioned ledger and require governance controls.
- Financial reconciliation network where authorised institutions submit transactions and verify a shared ledger.
- Supply chain provenance ledger where participants record asset transfers and verify history.
- Smart contract execution backend where applications invoke chaincode on managed peers.
- Hybrid architectures where on‑premises systems submit transactions to a regional managed ledger via VPC endpoints.

## 🏗 Architecture Placement

Amazon Managed Blockchain typically sits as a regional, account-level managed ledger service with network member resources and node endpoints placed in VPCs when configured. Client applications and backend services send transactions and queries to member node endpoints or the service API, and monitoring/metrics flow to CloudWatch. It connects to IAM for access control and to KMS for key material when encryption integrations are used. Placement and connectivity depend on whether nodes are configured inside a VPC or exposed through service endpoints.

## 🎯 Commonly Used With

```
- Amazon VPC
- AWS Identity and Access Management
- Amazon CloudWatch
- AWS Key Management Service
- AWS Lambda
```

## 🌍 5 Real-World Examples

- A group of banks operates a permissioned Hyperledger Fabric network for interbank transaction reconciliation, reducing the need for bilateral reconciliation processes.
- Logistics and retail participants record shipment handoffs on a shared ledger to provide auditable provenance for high‑value goods.
- A healthcare consortium maintains a ledger of consent records and data access events to support auditability while keeping patient data in member systems.
- A media licensing network records rights assignments and payments on a shared ledger to provide a single source of truth for royalty calculations.
- A government land registry prototype uses a permissioned ledger to capture and audit property ownership changes across multiple agencies.

## 🎓 AWS Exam Clues

- Used when multiple organisations require a shared, permissioned ledger with member governance.
- Choose when you want AWS to provision and operate blockchain node infrastructure rather than managing EC2 instances directly.
- Consider if you need Hyperledger Fabric or Ethereum framework support as a selection criterion.
- Requires management of smart contracts/chaincode and member governance by customers, not by AWS.
- Plan for VPC placement, IAM access controls, KMS encryption, and CloudWatch monitoring in production designs.

## 📝 Quick Revision

> Amazon Managed Blockchain is a managed service for deploying and operating permissioned blockchain networks using frameworks like Hyperledger Fabric and Ethereum. Use it when multiple organisations need a shared ledger but you do not want to operate node infrastructure; plan for customer-managed smart contracts, governance, access control, and monitoring. Ensure VPC isolation, IAM/KMS integration, and operational monitoring are included in production designs.

## 🏷 Keywords

`Hyperledger Fabric` • `Ethereum` • `managed nodes` • `member governance` • `peer node` • `ordering service` • `chaincode` • `smart contract` • `ledger` • `VPC endpoints` • `network membership` • `managed ledger`
