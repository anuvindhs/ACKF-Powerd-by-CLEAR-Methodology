# Amazon AppStream 2.0

`A fully managed application and desktop streaming service that delivers Windows applications and desktops to users through a browser or client. It runs streaming instances in the customer account and streams rendered application UI and audio to end users while user input is sent back to the instance. It typically sits at the application delivery layer and integrates with identity, networking, storage, and monitoring services in an AWS architecture.`

## 🗂 Resource Category

End User Computing • Compute

## 🧠 Exam Memory Hook

> **Think: "Centralized app images + streamed sessions to users = Amazon AppStream 2.0"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS operates and manages the AppStream 2.0 control plane, service orchestration, streaming infrastructure, and the underlying AWS physical infrastructure and service platform. AWS secures and maintains the managed service components that deliver streaming sessions and is responsible for patching AWS-owned infrastructure and the managed platform. AWS provides integration points and APIs but does not manage customer image contents or customer application data.

**Customer responsibilities:** The customer configures and manages images, application installation and updates inside those images, fleet and stack configuration, access control, networking (VPC/subnet configuration), storage connectors, and monitoring of usage and session metrics. The customer secures application credentials, user data, identity provider configuration, encryption settings, and session policies, and is responsible for backing up or persisting user data according to their requirements.

**Patching responsibilities:** AWS patches the underlying physical infrastructure and the AppStream 2.0 managed service platform. The customer is responsible for patching the guest operating system and installed applications, libraries, dependencies, and configuration inside the AppStream image that is used to create streaming instances; the customer also updates images and redeploys fleets when required.

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["End users"]
    IDP["Identity provider"]
    AS2["Amazon AppStream 2.0"]
    VPC["Amazon VPC (backend resources)"]
    S3["Amazon S3 (user storage)"]
    CW["Amazon CloudWatch"]
    U --> IDP
    U --> AS2
    IDP --> AS2
    AS2 --> VPC
    AS2 --> S3
    AS2 --> CW
```

## 💡 Top 5 Features

- Managed streaming of Windows applications and desktops to web browsers or AppStream clients.
- Image builder and image management to create, update, and version streaming images containing OS and applications.
- Fleets with different instance types that can be configured for on-demand or always-on streaming capacity.
- Integration with identity providers and directory services for user authentication and Single Sign-On.
- Storage connectors and configurable user settings persistence to allow user data and profiles to be stored externally.

## ✅ Top 5 Use Cases

- Provide secure, managed access to Windows applications for users on unmanaged or BYOD devices without installing software locally.
- Deliver graphics-intensive applications to remote users using GPU-capable streaming instances for CAD, media, or visualization workloads.
- Offer temporary lab or training environments where instructors provide identical application images to many students.
- Centralize application management by maintaining applications in AppStream images to simplify updates and ensure consistent runtime environments.
- Enable contractor or third-party access to internal applications without placing those applications on external devices by controlling network and session access through VPC and identity integration.

## 🏗 Architecture Placement

AppStream 2.0 sits at the application delivery layer inside a customer's AWS account and region where fleets are deployed; end users connect to it via a browser or client after authenticating through an identity provider. It typically connects to resources in a VPC for backend access, uses storage connectors such as Amazon S3 for persistent user data, and emits metrics and logs to monitoring services for operational visibility. Placement depends on fleet configuration, network connectivity, and identity integration choices.

## 🎯 Commonly Used With

```
- Amazon VPC
- AWS Identity and Access Management
- AWS Directory Service
- Amazon S3
- Amazon CloudWatch
```

## 🌍 5 Real-World Examples

- A financial services team streams a proprietary Windows trading application to remote analysts to avoid local installations while controlling access through the corporate directory.
- A healthcare imaging group streams GPU-accelerated diagnostic viewers to radiologists in multiple locations to centralize software updates and protect patient data.
- A university provides preconfigured lab environments for students by streaming desktop applications for coursework, removing the need for lab machines.
- A media production group delivers a graphics workstation image with GPU support to remote editors so they can run video editing tools without moving large files to local devices.
- A manufacturing engineering team provides contractors temporary access to CAD software via streamed sessions to control IP and avoid installing licensed tools on contractor machines.

## 🎓 AWS Exam Clues

- Used when users must access managed Windows apps or desktops without installing software locally and images are centrally managed.
- Consider AppStream when the requirement includes session isolation, centralized image management, and controlled network access to backend resources.
- Look for SAML, AD, or IAM integration requirements to determine how AppStream will authenticate and authorize users.
- When graphics or GPU acceleration is needed for remote applications, verify support for GPU-capable instance types in the chosen fleet.
- Operational planning must include image maintenance, session storage or persistence, and monitoring of streaming capacity for performance and cost control.

## 📝 Quick Revision

> Amazon AppStream 2.0 streams managed Windows applications and desktops from AWS to users without local installation. Use it when you need centralized image management, controlled access via identity providers, and optional GPU-backed streaming; plan for image patching, VPC access, and user data persistence.

## 🏷 Keywords

`application streaming` • `image builder` • `fleets` • `stacks` • `streaming instances` • `on-demand capacity` • `always-on instances` • `GPU instances` • `storage connector` • `user settings persistence` • `SAML integration` • `session isolation`
