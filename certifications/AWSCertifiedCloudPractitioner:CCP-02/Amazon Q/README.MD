# Amazon Q

`Amazon Q is a generative AI–powered assistant from AWS that helps users ask questions and get answers using their own data and systems. It operates as a managed, cloud-based service that integrates with developer tools, business applications, and AWS resources to provide contextual assistance. It typically sits alongside existing applications, IDEs, and AWS consoles to speed up development, troubleshooting, and business analysis tasks.`

## 🗂 Resource Category

Artificial Intelligence and Machine Learning • Business Applications

## 🧠 Exam Memory Hook

> **Think: "AI assistant + questions about your AWS environment or documents = Amazon Q"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and secures the underlying Amazon Q service platform, including the physical infrastructure, networking, storage, and managed AI model hosting. AWS manages and patches the service control plane, service APIs, managed runtimes, and the integration framework that connects Amazon Q to supported AWS consoles and selected third-party applications. AWS is responsible for protecting the infrastructure that runs Amazon Q and for updating the managed AI capabilities that power the assistant.

**Customer responsibilities:** The customer decides where and how to use Amazon Q, configures which data sources and systems it can access, and manages IAM permissions and access controls. The customer remains responsible for the security, classification, and correctness of their own data and for controlling what information Amazon Q is allowed to use when answering questions. Customers must monitor usage, apply organisational governance policies, train users on appropriate use, and integrate Amazon Q outputs into their own processes and applications where desired.

**Patching responsibilities:** AWS patches the physical servers, storage, networking, hypervisors, and the managed AI service platform that runs Amazon Q, including service-side runtimes and dependencies. There is no customer-managed guest operating system within Amazon Q itself for typical use, so operating system patching does not apply in the same way as for virtual machines. Customers are responsible for patching and maintaining any client applications, integrations, or custom systems that call Amazon Q, as well as managing and updating their own data sources and connected applications that Amazon Q references.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- Amazon S3
- AWS Glue
- Amazon CloudWatch
- AWS Lambda

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["End user (developer or business user)"]
    WB["Web browser or AWS Management Console"]
    IDE["Developer IDE or chat interface"]
    Q["Amazon Q"]
    S3["Amazon S3 (documents, knowledge base)"]
    DS["Other data sources (databases, SaaS apps)"]
    LAMBDA["AWS Lambda (custom logic)"]
    CW["Amazon CloudWatch (monitoring)"]

    U --> WB
    U --> IDE
    WB --> Q
    IDE --> Q
    Q --> S3
    Q --> DS
    Q --> LAMBDA
    Q --> CW
```

## 💡 Top 5 Features

- Provides a conversational interface that lets users ask natural language questions and receive AI-generated answers based on configured data sources.
- Integrates with AWS environments and selected developer tools to help answer questions about resources, code, and configurations when properly connected and permissioned.
- Offers a fully managed AI platform so customers do not need to deploy or operate their own large language model infrastructure for the assistant.
- Supports role-based access control through AWS security services so responses can be limited based on user permissions and organisational policies.
- Can be embedded into existing applications and workflows via supported interfaces and APIs so organisations can extend assistance into tools their users already use.

## ✅ Top 5 Use Cases

- Providing developers with an AI assistant that can help explain code, suggest improvements, or answer questions about AWS resources when connected appropriately.
- Helping support or operations teams query documentation and knowledge bases in natural language to speed up finding relevant procedures or troubleshooting steps.
- Assisting business users in exploring policy documents, product information, or internal guidelines by asking questions in plain English instead of manually searching.
- Embedding an AI assistant into internal portals so employees can quickly retrieve information from approved datasets while respecting access controls.
- Accelerating onboarding by giving new team members a guided assistant that can answer common questions about internal systems, processes, and AWS usage when connected to those resources.

## 🏗 Architecture Placement

Amazon Q typically sits at the application layer as an AI assistant accessed through web consoles, chat-style interfaces, IDE extensions, or APIs. Users send questions from browsers, IDEs, or integrated business applications, and Amazon Q routes those requests to its managed AI backend. When configured, it connects to data sources such as object storage, internal systems, or code repositories to ground its answers. It does not run inside a VPC like a virtual server; instead, it is a managed, cloud-based service that interacts with your AWS and external resources through configured integrations and permissions.

## 🌍 5 Real-World Examples

- A financial services firm connects Amazon Q to internal procedure documents so front-office staff can quickly find compliant steps for customer queries.
- A software company enables Amazon Q in its developers' IDEs to help explain legacy code and reference internal architecture guidelines while they work.
- A healthcare organisation uses Amazon Q to let clinical support staff query policy and workflow documentation without manually searching long PDF documents.
- A retail business integrates Amazon Q into an internal portal so store managers can ask operational questions and receive answers backed by central documentation.
- An education provider uses Amazon Q as a staff-facing knowledge assistant to answer questions about course administration processes based on curated documents.

## 🎓 AWS Exam Clues

- Scenario mentions a generative AI assistant that answers natural language questions about an organisation's own documents or systems.
- Requirement is to help developers and operators ask questions about AWS resources or code through an AI helper rather than building their own model hosting platform.
- Business stakeholders need an AI chatbot-like interface that sits inside existing tools and consoles to surface relevant information from internal knowledge bases.
- Organisation wants a managed AWS service to provide AI assistance without managing underlying machine learning infrastructure or training large language models directly.
- Question describes using permissions to ensure users only see AI-generated responses based on data they are authorised to access, pointing to an AI assistant integrated with IAM.

## 📝 Quick Revision

> Amazon Q is a managed generative AI assistant that answers natural language questions using configured data sources and integrations with AWS and business tools. Use it when you need an AI helper for developers or business users without operating your own model infrastructure, focusing on where it is embedded and what data it can access. For the exam, remember that AWS manages the AI platform while you control data sources, permissions, and how responses are used.

## 🏷 Keywords

`generative AI assistant` • `natural language queries` • `knowledge retrieval` • `AWS console integration` • `developer IDE integration` • `business applications` • `managed AI service` • `context-aware answers` • `data source configuration` • `role-based access control` • `no model hosting needed` • `productivity assistant`
