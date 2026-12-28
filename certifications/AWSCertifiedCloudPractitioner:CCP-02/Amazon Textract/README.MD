# Amazon Textract

`Amazon Textract is a managed machine learning service that automatically extracts text, handwriting, and data from scanned documents and images. It identifies not just characters but also document structure such as forms and tables. It is typically used as an input-processing component that turns unstructured documents into structured data for downstream applications and analytics.`

## 🗂 Resource Category

Artificial Intelligence and Machine Learning • Analytics

## 🧠 Exam Memory Hook

> **Think: "Scan of forms or invoices + automatic text and table extraction = Amazon Textract"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and patches the underlying infrastructure, machine learning models, and managed APIs that power Amazon Textract. AWS manages the scalability, availability characteristics, and performance of the Textract service endpoints within each supported Region. AWS is responsible for securing the underlying service platform, including physical infrastructure, networking, storage for transient processing, and the ML model runtimes used by Textract.

**Customer responsibilities:** The customer selects which documents or images to send to Amazon Textract, configures which extraction features to use (such as detecting forms or tables), and manages access control using IAM. The customer is responsible for the security classification of the documents, encryption settings on any storage services used before and after extraction, and integrating Textract output with other systems like databases or analytics tools. The customer must also monitor usage, configure logging through integrated services where applicable, and ensure that their applications correctly handle and validate extracted data.

**Patching responsibilities:** AWS patches the physical servers, networking equipment, storage, and the managed ML platform that runs Amazon Textract, including the service-side runtimes and libraries. There is no customer-managed operating system or runtime layer inside Textract itself, so customers do not patch the Textract service. Customers remain responsible for patching any client applications, libraries, SDKs, and compute environments (such as Amazon EC2 instances, containers, or serverless functions) that call Textract and process its responses.

## 🎯 Commonly Used With

- Amazon S3
- AWS Lambda
- Amazon Comprehend
- Amazon DynamoDB
- Amazon SQS

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["User or business application"]
    UP["User uploads document"]
    S3["Amazon S3 (document storage)"]
    EV["Event notification"]
    L["AWS Lambda (processing function)"]
    T["Amazon Textract (extract text and data)"]
    DB["Amazon DynamoDB (extracted data store)"]
    AN["Analytics or downstream apps"]

    U --> UP
    UP --> S3
    S3 --> EV
    EV --> L
    L --> T
    T --> L
    L --> DB
    DB --> AN
```

## 💡 Top 5 Features

- Automatic extraction of printed text and handwriting from documents and images using managed machine learning models.
- Form extraction that identifies key-value pairs so that fields like "Name" and their corresponding values can be programmatically retrieved.
- Table extraction that detects rows and columns in documents and outputs structured representations suitable for databases or spreadsheets.
- Support for asynchronous batch processing that lets you submit large document jobs and retrieve results when processing completes.
- APIs that return structured JSON outputs, enabling applications to post-process, validate, and route extracted text and data without building custom OCR models.

## ✅ Top 5 Use Cases

- Processing invoices and receipts so finance systems can automatically capture totals, dates, and vendor details instead of manual data entry.
- Digitising paper forms such as applications or registrations so that fields are extracted and stored as structured records for backend systems.
- Extracting tables from reports or statements to load them into analytics or business intelligence tools without manual retyping.
- Automating mailroom or back-office document workflows by scanning incoming documents and routing them based on extracted content.
- Building searchable archives of contracts or historical records by extracting text and key fields for indexing and compliance review.

## 🏗 Architecture Placement

Amazon Textract typically sits in the data-ingestion layer of an architecture, between raw document storage and downstream processing or storage systems. Applications or serverless functions send images or PDF documents, often stored in Amazon S3, to Textract through its APIs. Textract returns structured JSON with detected text, fields, and tables, which is then stored in databases, search services, or analytics systems. It operates as a regional managed API and does not run inside a VPC, but it can be called from resources in a VPC using supported connectivity options.

## 🌍 5 Real-World Examples

- A retail finance team scans supplier invoices to Amazon S3 and uses Amazon Textract to extract line items and totals for automatic posting into an accounts system.
- A healthcare organisation digitises patient intake forms and uses Amazon Textract to extract patient details into an electronic health record system, reducing manual transcription work.
- A logistics company scans delivery notes and uses Amazon Textract to capture tracking numbers and signatures, improving the speed and accuracy of shipment reconciliation.
- A government agency converts archived paper records to digital format and uses Amazon Textract to extract key fields so that staff can search and filter cases more easily.
- An education provider processes scholarship application PDFs with Amazon Textract to extract applicant information into a central database for review and reporting.

## 🎓 AWS Exam Clues

- Scenario involves extracting text or form data from scanned documents, PDFs, or images without building custom OCR models.
- Requirement mentions detecting tables, key-value pairs, or structured fields from forms and storing them in a database.
- Workload describes scanning large batches of documents into Amazon S3 and then automatically processing them into structured data.
- Question contrasts general text analytics or sentiment with low-level text extraction from document images, pointing toward Textract instead of Amazon Comprehend.
- Use case emphasises reducing manual data entry from physical or scanned documents using a managed machine learning service.

## 📝 Quick Revision

> Amazon Textract is a managed machine learning service that extracts text, handwriting, form fields, and tables from documents and images. Use it when you need to convert scanned or uploaded documents into structured data for storage, search, or downstream processing. Access is controlled with IAM, and costs are typically driven by the number and type of pages processed and which extraction features you use.

## 🏷 Keywords

`OCR` • `document text extraction` • `handwriting recognition` • `forms key-value pairs` • `table extraction` • `JSON output` • `scanned documents` • `PDF processing` • `structured data` • `batch processing` • `managed ML service` • `document workflow automation`
