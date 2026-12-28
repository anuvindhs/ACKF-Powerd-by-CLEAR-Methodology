# Amazon Kinesis

`Amazon Kinesis is a set of AWS services for collecting, processing, and analyzing streaming data in near real time. It is commonly used as the data ingestion layer between producers such as applications, devices, and logs, and downstream consumers such as analytics, storage, and monitoring systems. Different Kinesis services fit different parts of the streaming pipeline.`

## 🗂 Resource Category

Analytics • Application Integration

## 🧠 Exam Memory Hook

> **Think: streaming data in motion + real-time ingestion = Amazon Kinesis**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates, secures, maintains, and patches the underlying infrastructure and managed service platform for the Kinesis service you use. AWS manages the control plane and the service-side components that deliver the stream, firehose, or analytics capability, while the customer does not manage servers or operating systems for the managed service. AWS also patches the physical infrastructure and the managed platform components that are part of the service.

**Customer responsibilities:** The customer configures data sources, stream settings, permissions, encryption options, monitoring, retention-related settings where applicable, and downstream consumers or destinations. The customer is responsible for the data sent into Kinesis, application code that produces or consumes the stream, access control, and any processing logic built on top of the service. The customer also monitors usage, throughput needs, delivery outcomes, and the behaviour of connected applications.

**Patching responsibilities:** AWS patches the physical infrastructure and the managed Kinesis platform components. There is no customer-managed guest operating system for the service itself, so OS patching is not applicable to the managed service layer. The customer patches any producers, consumers, custom applications, dependencies, and libraries that run on their own compute such as Amazon EC2, containers, or AWS Lambda code packages.

## 🎯 Commonly Used With

- Amazon S3
- Amazon CloudWatch
- AWS Lambda
- AWS Identity and Access Management
- Amazon Redshift

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    P["Applications and devices"]
    K["Amazon Kinesis"]
    L["AWS Lambda"]
    S["Amazon S3"]
    A["Amazon CloudWatch"]
    R["Amazon Redshift"]
    P --> K
    K --> L
    K --> S
    K --> A
    K --> R
```

## 💡 Top 5 Features

- Supports ingesting streaming data from multiple producers for near real-time processing.
- Provides managed delivery of streaming data to downstream destinations or consumers.
- Can process streaming records with serverless functions or stream-processing applications.
- Integrates monitoring and metrics for observing data flow and service usage.
- Supports configurable access control and encryption features for protecting streaming data.

## ✅ Top 5 Use Cases

- Capturing clickstream events from a web or mobile application for near real-time analysis.
- Collecting application or infrastructure logs for centralized streaming analysis and alerting.
- Streaming IoT sensor data into analytics pipelines for operational visibility.
- Delivering event data to storage or analytics systems for reporting and dashboards.
- Feeding real-time data into custom applications that need low-latency event ingestion.

## 🏗 Architecture Placement

Amazon Kinesis typically sits between event-producing systems and downstream analytics, storage, or processing services. Producers such as applications, devices, and logs send streaming data into Kinesis, and consumers such as AWS Lambda, Amazon S3, Amazon Redshift, or analytics applications read from it or receive delivered data. It is a regional managed service, and the exact architecture depends on whether you use streams, delivery, or analytics components.

## 🌍 5 Real-World Examples

- A retail website sends clickstream events to Kinesis so analysts can review customer behaviour as the events arrive.
- A bank streams transaction-related events into Kinesis for downstream fraud-monitoring and operational analysis.
- A healthcare platform captures device telemetry in Kinesis to support near real-time monitoring and reporting.
- A logistics system publishes shipment status updates to Kinesis so multiple downstream services can consume the same event feed.
- A media platform ingests application events through Kinesis and stores them in Amazon S3 for later analysis.

## 🎓 AWS Exam Clues

- You need to move and process data that arrives continuously rather than as a batch file.
- The requirement mentions real-time or near real-time ingestion from many sources.
- The solution needs a managed streaming pipeline rather than simple storage or message queuing.
- The architecture may send streaming data to analytics, storage, or serverless processing consumers.
- If the question focuses on event ingestion and stream processing, Kinesis is more likely than services designed primarily for durable object storage or application queuing.

## 📝 Quick Revision

> Amazon Kinesis is used for streaming data ingestion and, depending on the Kinesis service chosen, delivery or processing of that data. Use it when data arrives continuously from applications, devices, or logs and must be handled in near real time. Remember that AWS manages the service platform, while the customer controls producers, consumers, access, and configuration, and charges are driven by the Kinesis service and usage pattern.

## 🏷 Keywords

`streaming data` • `real-time ingestion` • `data producers` • `data consumers` • `clickstream` • `telemetry` • `log streaming` • `event pipeline` • `Kinesis Data Streams` • `Kinesis Data Firehose` • `Kinesis Data Analytics` • `managed streaming`
