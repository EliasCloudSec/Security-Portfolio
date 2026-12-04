
# Data & Secrets Trace
### Azure Storage Security | Identity, Networking, Secrets & Data Exposure

**Investigation Type:** End-to-End Data Access Trace / Security Posture Assessment  
**Platform:** Microsoft Azure  
**Access Level:** Reader (Read-Only)  
**Focus:** Azure Storage, RBAC, Managed Identity, Private Endpoints, Azure Key Vault, and Data Exposure

---

## 1. The Investigation

**The Ticket:**

> Operative, a developer asked how their app reaches the customer data. The connection string lives in a Key Vault secret, but that's all they know. Your job is to trace the full flow: from the storage account that holds the data, to how it's exposed on the network, back to the vault the secret lives in, and finally to the secret value itself.

**Objective:**

Trace how an application securely accesses its data and credentials within Azure, verify that the primary storage resource follows appropriate security practices, and investigate whether additional resources introduce unintended exposure.

This investigation examines five areas:

1. Storage account configuration and data location.
2. Authentication methods and identity permissions.
3. Private network connectivity.
4. Secure credential retrieval using Key Vault.
5. Additional storage resources and potential data exposure.

---

## 2. Investigation Findings

### Stop 1: The Data — Identifying the Storage Resource

**What I checked:**

I examined the primary Azure Storage account to identify where the application's data is stored, what storage services are configured, and which redundancy options are enabled.

**What I found:**

| Configuration | Value |
|---|---|
| Storage Account | Redacted |
| Resource Group | Redacted |
| Storage Type | StorageV2 (general purpose v2) |
| Performance Tier | Standard |
| Redundancy | GZRS |
| Supported Storage Services | Blob / File / Queue / Table |
| Location | centralus |

After examining the storage account overview and JSON configuration and the Endpoints blade, I identified a general-purpose v2 storage account supporting Azure Blob Storage and other storage services. The JSON configuration lists multiple service endpoints, including Blob, File, Queue, and Table, confirming the account's available storage capabilities.

**What this means:**

Understanding the storage account configuration establishes the foundation for investigating how the application accesses its data.

The storage type and redundancy settings determine how the data is stored and replicated, while the remaining security controls determine who can access it and through which network paths.

**Evidence:**

![Azure Storage Account Configuration](Images/Bucketlooting1.png)

<sub><i>Figure 1. Azure Storage account configuration showing the primary data resource, storage type, and redundancy settings.</i></sub>

---

### Stop 2: The Key Posture — Evaluating Authentication and Authorization

**What I checked:**

I reviewed the storage account's authentication settings and Azure role assignments to determine whether access relies on shared keys or Microsoft Entra ID identities.

**What I found:**

| Security Control | Observed Configuration |
|---|---|
| Shared Key Access | Disabled |
| Anonymous Blob Access | Disabled |
| Application Identity | Redacted |
| Assigned RBAC Role | Storage Blob Data Contributor |
| Assignment Scope | Storage account |

After examining the storage account's configuration and IAM role assignments, I confirmed that Shared Key Access is disabled, preventing authentication using storage account keys for supported services. The selected identity has the `Storage Blob Data Contributor` role assigned at the storage account level, granting permissions to read, write, and delete Blob data within that scope. Anonymous Blob access is also disabled, preventing unauthenticated access to Blob data.  

**What this means:**

Disabling shared-key authorization for supported storage services reduces reliance on long-lived account keys and requires supported requests to use identity-based authentication.  

Azure RBAC determines what operations an identity can perform and the scope where those permissions apply.  

The `Storage Blob Data Contributor` role grants read, write, and delete permissions for Blob data at the storage account scope. Whether this assignment follows the principle of least privilege depends on the application's operational requirements.

**Evidence:**

![Azure Storage Authentication and RBAC](Images/Bucketlooting2.png)
![Azure Storage Authentication and RBAC](Images/Bucketlooting3.png)
![Azure Storage Authentication and RBAC](Images/Bucketlooting4.png)


<sub><i>Figure 2. Storage authentication configuration and application identity permissions used to assess access controls.</i></sub>

---

### Stop 3: The Network — Tracing Private Connectivity

**What I checked:**

I examined the storage account's networking configuration and associated private endpoint to determine how the application reaches its data without using a publicly accessible storage endpoint.

**What I found:**

| Configuration | Value |
|---|---|
| Public Network Access | Disabled |
| Private Endpoint | Redacted |
| Private IP Address | 10.70.1.36 |
| VNet | Redacted |

After examining the storage account's associated private endpoint, I identified the private IP address 10.70.1.36 and confirmed that the DNS configuration references the same hostname associated with the storage account. This establishes the relationship between the storage service and its private endpoint.

**What this means:**

Azure Private Link allows the application to reach the storage service using a private endpoint associated with a virtual network.  

Private DNS can resolve the storage account's hostname to the private endpoint address `10.70.1.36`, allowing authorized workloads to connect without using the storage account's public endpoint.  

The configuration supports this private connectivity path, although application-side DNS resolution and traffic flow were not independently tested.  


**Evidence:**

![Azure Private Endpoint Networking](Images/Bucketlooting5.png)

<sub><i>Figure 3. Storage networking configuration showing the private endpoint and applicable public network access restrictions.</i></sub>

---

### Stop 4: The Secret — Securing Application Credentials

**What I checked:**

I reviewed Azure Key Vault and the application's managed identity configuration to determine how the application obtains its connection information at runtime.

**What I found:**

| Configuration | Value |
|---|---|
| Key Vault | Redacted |
| Application Identity | User-Assigned Managed Identity |
| Secret | app-db-connection (value redacted) |
| Authorization Model | Azure RBAC |
| Assigned Permissions | Key Vault Secrets User |
| Secret Retrieval Method | Managed Identity → Microsoft Entra ID → Azure Key Vault (configured flow; runtime not tested) |

The application is configured with a user-assigned managed identity
and the `Key Vault Secrets User` role through Azure RBAC.  

This configuration allows the identity to authenticate through
Microsoft Entra ID and retrieve authorized secrets from Key Vault.  

The secret was inspected through an authorized Azure portal session.
Application-side secret retrieval was not independently tested.  

**What this means:**

A managed identity allows an Azure workload to authenticate to supported services without storing a separate application credential in its source code or configuration.

Azure Key Vault provides centralized storage and access control for sensitive application secrets.

This reduces the risk of credential exposure through hardcoded values, configuration files, or source repositories.

The application still requires the appropriate Key Vault permissions, and the retrieved secret must be handled securely at runtime.

**Evidence:**

![Azure Key Vault and Managed Identity](Images/Bucketlooting6.png)
![Azure Key Vault and Managed Identity](Images/Bucketlooting7.png)
![Azure Key Vault and Managed Identity](Images/Bucketlooting8.png)



<sub><i>Figure 4. Azure Key Vault and managed identity configuration used to evaluate the application's secret retrieval process. Secret values have not been included.</i></sub>

---

### Stop 5: The Second Copy — Investigating Unintended Exposure

**What I checked:**

After reviewing the primary storage account, I expanded the investigation to inspect other resources within the same resource group.

The objective was to identify additional data locations that might not follow the same security controls as the primary resource.

**What I found:**

I discovered a second storage account containing a customer-data export. Unlike the primary storage account, which had public network access disabled, the secondary account allowed connections from all networks.

The following table compares the security configurations of both storage accounts:

| Security Control | Primary Storage | Secondary Storage |
|---|---|---|
| Shared Key Access | Disabled | Not verified |
| Public Network Access | Disabled | Enabled from all networks |
| Anonymous Blob Access | Disabled | Confirmed — anonymous Blob read |
| Private Endpoint | Configured | Not verified |
| Identity-Based Access | Storage Blob Data Contributor assigned | Not verified |
| Data Contents | Primary application data | Customer-data export (JSON) |


Further investigation revealed an XML Blob listing containing `customers-export-2026.json`. I opened the listed Blob URL in a separate, unauthenticated browser session without providing credentials or a SAS token.

The request successfully returned a JSON file containing customer records, including names, email addresses, and subscription plans. This confirmed that the individual Blob was accessible anonymously through the secondary storage account's public endpoint.

The file's metadata indicated that it was created for a temporary migration test and was intended to be deleted. The export also contained a connection string field, raising additional concerns about potential credential exposure.


**What this means:**

The primary storage account's security controls cannot protect copies of the same data stored in separately configured resources.


The secondary storage account provided a confirmed anonymous read path to the customer-data export, bypassing the protections applied to the primary storage resource.


This demonstrates why security assessments must consider the full data footprint rather than evaluating only the resource named in the original ticket.

The finding also highlights the risks associated with temporary storage accounts, backups, and duplicated data that remain accessible after their original purpose has ended.

**Evidence:**

![Azure Resource Group Inventory](Images/Bucketlooting9.png)

<sub><i>Figure 5. Resource group inventory identifying an additional storage account alongside the primary storage resource.</i></sub>

![Secondary Storage Network Configuration](Images/Bucketlooting10.png)

![Secondary Storage Public Access Settings](Images/Bucketlooting11.png)

<sub><i>Figure 6. Secondary storage networking configuration showing public network access enabled from all networks.</i></sub>

![Blob Enumeration Results](Images/Bucketlootingend.png)

![Customer Data Export](Images/Bucketlootingend2.png)

<sub><i>Figure 7. Blob enumeration response and redacted customer-data export containing records and metadata associated with a temporary migration test.</i></sub>

---

## 3. Security Architecture — Primary vs. Secondary Storage

The diagram illustrates the security contrast described by the lab.

```mermaid
flowchart LR
    subgraph PRIMARY["PRIMARY STORAGE — PROTECTED"]
        direction TB
        A["Application"]
        B["Managed Identity"]
        C["Azure Key Vault"]
        D["Private Endpoint"]
        E["Primary Storage"]
        A --> B
        B -->|"Authorized secret retrieval"| C
        A -->|"Private connection"| D
        D --> E
    end

    subgraph SECONDARY["SECONDARY STORAGE — EXPOSED"]
        direction TB
        F["Anonymous Client"]
        G["Publicly Accessible Copy"]
        F -->|"Anonymous blob request"| G
    end

    E -. "Related customer-data export" .-> G

    style E fill:#176449,color:#fff,stroke:#176449
    style G fill:#9B3030,color:#fff,stroke:#9B3030
    style F fill:#5E3030,color:#fff,stroke:#5E3030
    style D fill:#1F5A87,color:#fff
    style C fill:#1F5A87,color:#fff
```


<sub><i>Figure 8. Conceptual comparison of the primary storage account's security controls and the secondary account's anonymously accessible customer-data export. The diagram represents verified configuration findings and an observed anonymous Blob retrieval, not a captured application traffic flow.</i></sub>


---

## 4. Key Finding — Security Controls Do Not Follow Duplicated Data

The most significant finding was not a failure in the primary storage account's configuration.

The primary resource had multiple security controls intended to protect access to its data, including identity-based authentication, private networking, and controlled secret retrieval.

However, a separate copy of the data existed in another storage resource without equivalent protections.

This created a potential alternative access path that did not require an attacker to defeat the primary storage account's security controls.

**Investigation takeaway:**

Securing a resource does not automatically secure every copy of its data.

A complete security assessment must identify where sensitive data exists, how it is accessed, and whether consistent security controls protect each location.

---

## 5. The Answer — Investigation Summary

> **To: Application / Security Team**
>
> **Subject: Azure Data Access Investigation — Security Posture and Additional Exposure**
>
> I reviewed the application's Azure data-access configuration, including storage authentication, identity permissions, private networking, and Key Vault.
>
> The primary storage account has Shared Key Access and public network access disabled, with identity-based Blob permissions and a configured private endpoint. The application also has a user-assigned managed identity with Key Vault secret retrieval permissions.
>
> However, expanding the investigation revealed a secondary storage account containing a customer-data export with public network access enabled from all networks.
>
> I identified an XML Blob listing and successfully retrieved the customer-data export through a separate, unauthenticated browser session without providing credentials or a SAS token. This confirmed anonymous read access to the exported Blob.
>
> I recommend restricting unnecessary public and anonymous access, reviewing the secondary account's business purpose and data retention requirements, and assessing potential exposure of customer information and connection credentials.
>
> The primary storage account's security controls do not automatically protect additional copies of its data.

---

## 6. Security Recommendations

### Immediate Remediation

1. **Validate the exposed copy:** Confirm whether the secondary resource contains sensitive, production, or otherwise protected data.
2. **Restrict anonymous access:** Disable unnecessary anonymous blob access and validate related storage access settings.
3. **Review network exposure:** Determine whether public network access is required and restrict it according to business needs.
4. **Evaluate data retention:** Remove unnecessary duplicate data after confirming ownership, retention requirements, and dependencies.
5. **Assess potential exposure:** Review available access logs and monitoring evidence to determine whether the resource was accessed unexpectedly.
6. **Validate Remediation:** After restricting access, verify that unauthenticated requests can no longer retrieve or enumerate the customer-data export. Confirm that legitimate application access continues to function through its intended identity and network configuration.


### Preventive Controls

- Use Azure Policy to audit or deny storage configurations that permit unauthorized public or anonymous access.
- Maintain visibility into storage accounts and data copies across resource groups and subscriptions.
- Establish lifecycle and expiration procedures for temporary storage resources.
- Monitor configuration changes that affect network exposure and storage authorization.
- Periodically review storage permissions, anonymous access settings, and unused resources.

---

## 7. What I Learned

**Lesson 1 — Security Requires Data Visibility**

I learned that identifying where data is stored requires investigating beyond the primary resource to include backups, temporary copies, and other storage locations. It's also important to trace the network paths, identities, roles, and secrets associated with accessing that data. Otherwise, overlooked copies or misconfigured permissions can create unintended exposure, even when the primary resource is properly secured.

**Lesson 2 — Secure Access Requires Multiple Controls**

I learned how identity-based authentication, private networking, managed identities, and Azure Key Vault work together to secure application access. Managed identities allow applications to authenticate through Microsoft Entra ID without hardcoded credentials, while Azure RBAC determines their permissions. Key Vault securely stores sensitive information and controls which identities can retrieve it, while private networking restricts the paths used to access resources. This investigation reinforced that securing data requires multiple layers of protection working together rather than relying on a single security control.

### What Surprised Me

What surprised me was discovering that the primary storage account could have properly configured security controls while the same data remained potentially exposed through a secondary storage account. I learned that evaluating security posture requires looking beyond individual resources and assessing every location where sensitive data exists.

---

## 8. Investigation Outcome

This investigation combined storage configuration analysis, identity and authorization review, private networking, and Key Vault inspection to assess the application's data-access architecture.  

Expanding the investigation beyond the original resource revealed a secondary storage account with weaker security restrictions and an anonymously accessible customer-data export, demonstrating the importance of assessing the complete data footprint.  

**Skills Demonstrated:**

- Azure Storage security posture assessment
- Microsoft Entra ID and Azure RBAC analysis
- Managed identity authorization review
- Private Endpoint and network access validation
- Azure Key Vault configuration analysis
- Cloud resource inventory and data exposure identification
- Security misconfiguration detection
- Remediation and preventive control recommendations
- Technical investigation documentation

**Investigation Limitations:**

This investigation was conducted within an authorized Azure lab environment using read-only configuration access and an unauthenticated Blob retrieval test.

The test confirmed anonymous read access to the identified customer-data export but did not establish whether other Blobs were publicly accessible or whether the exposed connection string contained functional credentials.

No configuration changes or remediation actions were performed.

---

## 9. References

- [Microsoft Learn — Azure Storage Security Overview](https://learn.microsoft.com/en-us/azure/storage/blobs/security-recommendations)
- [Microsoft Learn — Prevent Anonymous Read Access to Blob Data](https://learn.microsoft.com/en-us/azure/storage/blobs/anonymous-read-access-prevent)
- [Microsoft Learn — Authorize Access to Blob Data](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory)
- [Microsoft Learn — Azure Private Endpoints for Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints)
- [Microsoft Learn — Managed Identities for Azure Resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- [Microsoft Learn — Azure Key Vault Overview](https://learn.microsoft.com/en-us/azure/key-vault/general/overview)

