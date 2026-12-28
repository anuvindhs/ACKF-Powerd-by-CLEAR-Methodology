# Amazon WorkSpaces Secure Browser

`Amazon WorkSpaces Secure Browser is a fully managed remote browser service that runs web sessions in an isolated AWS environment instead of on local devices. Users access internal or external web applications through a browser delivered as a service, helping to reduce exposure of corporate networks and data. It typically sits between users and web applications to provide secure, controlled access without a traditional VPN or full virtual desktop.`

## 🗂 Resource Category

End User Computing • Security, Identity, and Compliance

## 🧠 Exam Memory Hook

> **Think: "Isolated managed browser to protect users and apps = Amazon WorkSpaces Secure Browser"**

---

## 📖 Ownership

**Classification:** AWS Managed Service

**AWS responsibilities:** AWS designs, operates, and patches the managed browser service platform, including the underlying physical infrastructure, virtualization layer, and service runtime that hosts browser sessions. AWS manages the control plane APIs, scaling of the browser environment, service availability, and security of the AWS-managed environment "of the cloud". AWS is also responsible for protecting the infrastructure where browser sessions execute and applying platform-level security updates and patches.

**Customer responsibilities:** The customer defines who can access the service using identity and access controls, configures which internal and external web applications can be reached, and sets policies such as network access rules where available. The customer remains responsible for protecting their data inside the web applications, configuring authentication and authorization to those applications, and monitoring usage and logs through integrated services. Customers must ensure compliance with their own corporate policies, manage integration with existing identity providers, and handle incident response based on logs and security findings.

**Patching responsibilities:** AWS patches the physical hosts, network infrastructure, hypervisor, and the managed browser service platform that runs user sessions. Because the browser environment is delivered as a managed service, customers do not patch the guest operating system or the browser runtime itself. The customer is responsible for patching and maintaining any web applications, APIs, or back-end systems that users reach through the browser, including their operating systems, libraries, and application code outside of the Secure Browser environment.

## 🎯 Commonly Used With

- AWS Identity and Access Management
- Amazon VPC
- AWS Directory Service
- AWS CloudTrail
- Amazon CloudWatch

---

## 🏗 Typical Architecture

```mermaid
flowchart LR
    U["End user device"]
    IDP["Identity provider / SSO"]
    SB["Amazon WorkSpaces Secure Browser"]
    VPC["Amazon VPC (private subnets)"]
    APP["Internal web app"]
    INTNET["Internet web app"]

    U --> IDP
    IDP --> SB
    U --> SB
    SB --> VPC
    VPC --> APP
    SB --> INTNET
```

## 💡 Top 5 Features

- Managed remote browser sessions run in an isolated AWS environment instead of on the user's local device, reducing exposure of endpoints to web threats.
- Support for accessing internal web applications without exposing them directly to the public internet when network rules are configured appropriately.
- Centralized access control using AWS identity and policy mechanisms so administrators can define who can launch and use the secure browser.
- No need to deploy or manage traditional virtual desktop infrastructure for users who only require secure web access, simplifying operations for that use case.
- Integration with AWS logging and monitoring services so that browser usage and administrative actions can be audited and observed for security and compliance.

## ✅ Top 5 Use Cases

- Providing contractors or third parties with secure web-based access to internal applications without issuing corporate laptops or installing VPN clients.
- Allowing remote employees to access sensitive web applications through an isolated browser so corporate data is less exposed on personal devices.
- Supporting bring-your-own-device scenarios where users can reach internal or SaaS applications through a managed browser instead of installing corporate software locally.
- Reducing the risk from browsing potentially risky external websites by confining activity to a remote browser environment rather than the endpoint.
- Enabling regulated or security-sensitive teams to access web tools while keeping data processing within a controlled AWS-hosted browser environment.

## 🏗 Architecture Placement

Amazon WorkSpaces Secure Browser sits between end users and the web applications they access, acting as a managed, isolated browser running in AWS. Users connect from their own devices to the Secure Browser service endpoint, often after authenticating through an identity provider or AWS access controls. The Secure Browser then connects onward to internal applications hosted in an Amazon VPC or to external internet sites, depending on configured network policies. Logs, metrics, and administrative events can be sent to monitoring and logging services for oversight and compliance.

## 🌍 5 Real-World Examples

- A financial services firm lets external auditors review a web-based reporting portal through Amazon WorkSpaces Secure Browser so no client data is stored on auditor laptops.
- A healthcare provider enables clinicians to access an internal electronic records web app from home using a managed browser, reducing the need to manage home devices.
- A retail organization allows temporary seasonal staff to use personal devices to reach inventory and scheduling web applications through Secure Browser instead of issuing hardware.
- A government agency provides secure browser-based access to internal document management portals for partner organizations without opening a full VPN connection.
- A technology company isolates high-risk web research activity for its security team by running it in Amazon WorkSpaces Secure Browser rather than on corporate endpoints.

## 🎓 AWS Exam Clues

- Requirement to provide secure access to web applications via a remote browser without deploying full virtual desktops points toward Amazon WorkSpaces Secure Browser.
- Scenario describes isolating browsing activity from user devices to reduce malware or data exfiltration risk using a managed browser service.
- Use case focuses on browser-only access for contractors, partners, or BYOD users instead of full desktop environments like Amazon WorkSpaces or Amazon AppStream 2.0.
- Need to reach internal web apps without exposing them publicly while avoiding traditional VPN deployment suggests an isolated browser running in AWS.
- Question mentions centrally controlling who can launch secure browser sessions and auditing their web access through AWS logging and monitoring services.

## 📝 Quick Revision

> Amazon WorkSpaces Secure Browser is a fully managed, isolated browser service that runs web sessions in AWS instead of on local devices. Use it when you need secure, controlled browser-only access to internal or external web applications, especially for contractors, BYOD users, or high-risk browsing. Costs are typically driven by how many users or sessions you run and how long they are used, while access control and network policies remain customer responsibilities.

## 🏷 Keywords

`remote browser` • `isolated browsing` • `managed browser service` • `secure web access` • `internal web apps` • `BYOD access` • `contractor access` • `no VPN for browser` • `end user computing` • `session isolation` • `AWS-managed platform` • `browser-only access`
