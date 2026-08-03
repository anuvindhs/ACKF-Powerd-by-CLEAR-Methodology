# Amazon Fraud Detector

`Amazon Fraud Detector is a managed machine learning service that helps identify potentially fraudulent online activities by providing model training, hosting, and a rules engine for decisioning. It operates by ingesting event features, producing risk scores and labels from hosted models and rules, and returning outcomes via APIs for real-time or batch workflows. It typically sits at the application decision layer to evaluate transactions, logins, or claims and integrates with event pipelines, preprocessing compute, and data stores.`

## 🗂 Resource Category

Artificial Intelligence and Machine Learning • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Transactional events + managed ML scoring + rules engine = Amazon Fraud Detector"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and patches the underlying service platform, control plane, hosted model training and hosting infrastructure, service APIs, and the physical infrastructure and managed runtime that run the service. AWS is responsible for the availability of the managed endpoints, underlying compute and storage used by the service platform, and basic service-level security controls for that platform. AWS maintains and patches the infrastructure and managed runtime components used to provide the service.

**Customer responsibilities:** The customer provides and secures training and event data, configures event types and entity types, creates and evaluates models and rules, manages model versions and outcomes, and configures IAM policies, VPC endpoints, logging, and monitoring. The customer is responsible for data preprocessing, feature engineering, model quality validation, retraining schedules, operational monitoring, alerting, and any remediation actions triggered by scores or outcomes. The customer must also ensure compliance and privacy controls for the data used by the service.

**Patching responsibilities:** AWS patches the physical infrastructure, hypervisor, and managed runtime components that host the Amazon Fraud Detector platform. There is no guest operating system or service software for customers to patch within the managed Fraud Detector platform; however, customers must patch and maintain any external compute they run (for example EC2 instances, containers, or Lambda functions used for preprocessing or orchestration) including operating systems, runtimes, libraries, dependencies, and applications.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    APP["Application backend"]
    S3["Amazon S3 (training & batch data)"]
    LAMBDA["AWS Lambda (preprocess)"]
    AFD["Amazon Fraud Detector"]
    EVENTB["Amazon EventBridge"]
    DB["Amazon DynamoDB (transactions)"]
    APP --> LAMBDA
    S3 --> LAMBDA
    LAMBDA --> AFD
    AFD --> APP
    AFD --> EVENTB
    APP --> DB
```

## 💡 Top 5 Features

- Real-time synchronous fraud scoring through managed API endpoints.
- Native rules engine to combine ML scores with business logic and return outcomes.
- Hosted model training, versioning, and managed model deployment.
- Event type and entity type schema management plus labelled dataset support for training.
- Integration support for batch data workflows and dataset import/export to Amazon S3.

## ✅ Top 5 Use Cases

- Real-time transaction scoring at checkout to decide whether to decline, challenge, or allow a payment.
- Account takeover detection during authentication flows by scoring login events and applying business rules.
- Claims fraud screening in insurance workflows by scoring submitted claims events before payout approval.
- Promotion and coupon abuse detection by evaluating redemption events against behavioral features and rules.
- Post-transaction batch scoring for retrospective analysis and model retraining using stored event data in S3.

## 🏗 Architecture Placement

Amazon Fraud Detector typically sits in the application decisioning layer as a regional managed service that receives event data from application backends, preprocessing compute, or event buses and returns risk scores and outcomes via API. It commonly connects to data sources such as Amazon S3 for training data, invokes or is invoked by Lambda or other compute for preprocessing, and publishes outcomes or alerts to EventBridge or logging/monitoring services. Placement can be synchronous in the request path or asynchronous for batch scoring depending on latency and throughput requirements.

## 🎯 Commonly Used With

```
- Amazon S3
- AWS Lambda
- Amazon EventBridge
- Amazon CloudWatch
- AWS Identity and Access Management
```

## 🌍 5 Real-World Examples

- A payments platform sends checkout events for real-time scoring to reduce fraudulent card-not-present transactions before authorisation.
- A retail website scores account login and password-reset requests to detect possible account takeover attempts and trigger step-up authentication.
- An insurance claims pipeline scores incoming claims to flag suspicious claims for manual review before settlement.
- A gaming operator evaluates in-game purchase events to detect stolen payment methods or abuse of promotional credits.
- A telecom provisioning system scores new subscriber applications to identify potential identity fraud before service activation.

## 🎓 AWS Exam Clues

- Use when you need a managed ML service that provides both model scoring and a rules engine for fraud decisioning.
- Choose Amazon Fraud Detector when you require low-latency, API-based scoring integrated into transaction or authentication flows.
- Consider external custom ML workflows (for example full SageMaker lifecycles) when you need highly custom model architectures outside the managed templates.
- Ownership of training data, feature engineering, model validation, and retraining schedules remains with the customer.
- Integrates commonly with Lambda for preprocessing, S3 for training data, EventBridge for outcomes, and CloudWatch for monitoring.

## 📝 Quick Revision

> Amazon Fraud Detector provides managed ML-based fraud scoring with a native rules engine for real-time and batch decisioning. Use it when you need an integrated scoring+rules decision point; production considerations include data quality and labeling, model monitoring and retraining, IAM and logging configuration, and integration with preprocessing or orchestration compute.

## 🏷 Keywords

`real-time scoring` • `rules engine` • `event type` • `entity type` • `model versioning` • `training dataset` • `API inference` • `feature engineering` • `outcome` • `score threshold` • `Amazon S3 integration` • `CloudWatch metrics`
