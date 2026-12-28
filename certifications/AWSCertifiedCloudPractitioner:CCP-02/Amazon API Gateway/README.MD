# Amazon API Gateway

`Amazon API Gateway is a fully managed service that enables developers to create, publish, maintain, monitor, and secure APIs at any scale. It acts as a front door for applications to access data, business logic, or functionality from backend services securely. It typically sits between client applications and backend services, handling routing, authorization, and throttling of API requests.`

## 🗂 Resource Category

Application Integration • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "API creation + request routing + serverless integration = Amazon API Gateway"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, maintains, and patches the underlying infrastructure and service platform that runs API Gateway, including its availability and scalability features. AWS manages the security of the service infrastructure and ensures its high availability and performance.

**Customer responsibilities:** Customers configure API Gateway settings such as API endpoints, request/response transformation, authorization policies, throttling limits, monitoring via CloudWatch, and integrate API Gateway with backend services such as AWS Lambda, Amazon EC2, or HTTP endpoints. Customers are responsible for securing API access, configuring usage plans, and managing API lifecycle.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed API Gateway runtime platform completely. Customers do not patch infrastructure or runtime, but they must maintain and update their API configurations, authorization mechanisms, and backend services or applications they integrate with.

## 🎯 Commonly Used With

- AWS Lambda
- Amazon CloudWatch
- AWS Identity and Access Management
- Amazon DynamoDB
- Amazon Cognito

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    C["Client Application"]
    G["Amazon API Gateway"]
    L["AWS Lambda"]
    D["Amazon DynamoDB"]
    C --> G
    G --> L
    L --> D
```

## 💡 Top 5 Features

- Supports creating RESTful and WebSocket APIs for different client applications.
- Provides built-in traffic management including throttling and quota limits to protect backend services.
- Integrates with AWS Lambda to enable serverless backend execution.
- Supports multiple authorization mechanisms including IAM roles, Lambda authorizers, and Amazon Cognito user pools.
- Generates detailed monitoring and logging data through Amazon CloudWatch integration.

## ✅ Top 5 Use Cases

- Building serverless web and mobile application backends without managing servers.
- Creating public or private APIs to expose service functionality securely.
- Proxying requests from web clients to multiple backend microservices.
- Implementing authentication and authorization for APIs.
- Throttling and managing API traffic to protect backend services from overload.

## 🏗 Architecture Placement

Amazon API Gateway sits at the front of application backend architectures, receiving API calls from client applications such as mobile apps, web browsers, or IoT devices. It processes these API requests for routing, authorization, and throttling before forwarding them to backend services like AWS Lambda functions, Amazon EC2 instances, or external HTTP endpoints. It operates at the regional level and manages API lifecycle and access control.

## 🌍 5 Real-World Examples

- A retail company uses API Gateway to create REST APIs that mobile apps use to access product and order information securely.
- A financial service integrates API Gateway with AWS Lambda to process transactions and enforce user authentication.
- A healthcare provider exposes patient data APIs securely with authorization handled by API Gateway linked to Amazon Cognito.
- A media streaming service uses API Gateway to route client requests to different microservices for content and user management.
- A telecommunications provider builds internal APIs with API Gateway to enable service integrations across business units.

## 🎓 AWS Exam Clues

- Requirement to create and manage scalable APIs for applications.
- Need to integrate directly with AWS Lambda for serverless backends.
- Use cases involving traffic throttling and authorization on API requests.
- Service positioned as the API front door between clients and backend.
- Integration with Amazon Cognito or IAM for API security management.

## 📝 Quick Revision

> Amazon API Gateway manages APIs by handling routing, security, and throttling for requests from clients to backend services. It is appropriate when building scalable, secure APIs especially in serverless architectures. Key fundamentals include configuring access control and understanding charges based on API calls and data transfer.

## 🏷 Keywords

`API Gateway` • `REST API` • `WebSocket API` • `API management` • `Throttling` • `Authorization` • `AWS Lambda integration` • `Amazon CloudWatch` • `Amazon Cognito` • `Usage plans` • `API lifecycle` • `Serverless architecture`
