# Azure Storage Services – Blob Storage and Azure Files

> **Certification alignment:** AZ-900 – Azure Storage  
> **Lab date:** 8 December 2026  
> **Delivery style:** Azure Portal, guided hands-on implementation and validation  
> **Status:** Completed

## Executive summary

This lab deployed and validated two core Azure Storage services in one Standard general-purpose v2 storage account:

- **Azure Blob Storage** for object storage, using a private container and a test block blob.
- **Azure Files** for managed SMB file sharing, using a dedicated file share.

The same 266-byte text file, `Azure storage lab.txt`, was uploaded to and downloaded from both services. The lab also inspected Blob access tiers, storage redundancy, encryption, soft-delete settings, and file-share configuration.

**Outcome:** Storage account deployment succeeded; Blob upload/download succeeded; Azure Files upload/download succeeded; the AZ-900 knowledge check was completed with **5/5**.

---

## 1. Objectives

By completing this lab, the learner practised how to:

1. Create a Standard StorageV2 account in the Azure Portal.
2. Select a region, performance tier and redundancy option.
3. Create a private Blob container.
4. Upload, inspect and download a block blob.
5. Identify Blob properties such as access tier, content type, size and server-side encryption.
6. Compare Hot, Cool, Cold and Archive Blob access tiers without changing the test blob.
7. Inspect the storage account's LRS redundancy configuration.
8. Create an Azure Files share using SMB.
9. Upload, inspect and download a file from Azure Files.
10. Review security, data-protection and cost considerations before deployment.

## 2. Architecture and resource inventory

### 2.1 Logical architecture

```mermaid
flowchart TD
    RG[Resource group: rg-azure-certification-labs]
    SA[Storage account: stazcertlab2026\nStorageV2 · Standard · Canada East · LRS]
    BLOB[Blob service]
    CONT[Private container: lab-documents]
    FILE[Azure Files]
    SHARE[SMB share: shared-lab-files]
    TEST[Azure storage lab.txt\n266 bytes]

    RG --> SA
    SA --> BLOB
    BLOB --> CONT
    SA --> FILE
    FILE --> SHARE
    CONT --> TEST
    SHARE --> TEST
```

### 2.2 Deployed resources

| Resource | Configuration / observed state |
|---|---|
| Resource group | `rg-azure-certification-labs` |
| Storage account | `stazcertlab2026` |
| Region | Canada East |
| Account kind | StorageV2 (general-purpose v2) |
| Performance | Standard |
| Redundancy | Locally-redundant storage (LRS) |
| Default Blob access tier | Hot |
| Blob container | `lab-documents` |
| Container access | Private (no anonymous access) |
| Blob | `Azure storage lab.txt` – Block blob, 266 bytes |
| Azure Files share | `shared-lab-files` |
| File protocol | SMB |
| Azure Files access tier | Transaction optimized |
| File-share backup | Not configured |
| Soft delete | 7-day retention shown for Blob/container and file share |

### 2.3 Configuration boundaries

The following settings were observed during the lab and should be understood as the configuration of this learning environment, not as a universal production baseline:

- Public network access was enabled, with the scope set to all networks.
- Storage account key access was enabled.
- Microsoft Entra default authorization in the Azure Portal was not enabled.
- Identity-based access for the file share was not configured.
- No private endpoint connections were present.
- Secure transfer was enabled and the minimum TLS version was 1.2.
- Blob anonymous access was disabled.
- Encryption used Microsoft-managed keys.
- Blob versioning and Blob change feed were disabled.
- Azure Files backup was deliberately left unconfigured to avoid adding a Recovery Services vault and backup policy to this introductory exercise.

Do not expose storage keys, connection strings, SAS tokens or other credentials in documentation or screenshots.

---

## 3. Prerequisites and safety controls

### Prerequisites

- Access to the Azure Portal and an Azure subscription.
- Permission to create resources in the selected subscription.
- A small local text file named `Azure storage lab.txt`.
- An existing resource group named `rg-azure-certification-labs`.

### Cost and change controls

- Review the selected subscription, region and resource configuration before deployment.
- Storage capacity, transactions, file-share operations and data transfer may incur usage-based charges.
- The Azure Portal review screens did not provide a definitive monthly cost estimate for these deployments; no price is claimed in this report.
- Backup was disabled for the file-share lab. No backup vault or daily backup policy was created.
- The existing Windows Server lab VM was not modified as part of this storage exercise.
- Do not delete or change resources without reviewing dependencies and obtaining approval.

---

## 4. Implementation – Azure Storage account

### Step 1 – Open Storage accounts

1. Sign in to the Azure Portal.
2. Search for **Storage accounts**.
3. Open the Storage accounts service.
4. Confirm the selected subscription.
5. Start **Create**.

**Observed initial state:** The Storage Center view showed no storage accounts in the selected subscription filter.

### Step 2 – Configure the Basics tab

Enter and review the following values:

| Field | Selected value |
|---|---|
| Subscription | Azure subscription 1 |
| Resource group | `rg-azure-certification-labs` |
| Storage account name | `stazcertlab2026` |
| Region | (Canada) Canada East |
| Primary service | Azure Blob Storage or Azure Data Lake Storage |
| Primary workload | General purpose |
| Performance | Standard |
| Redundancy | Locally-redundant storage (LRS) |

**Why these settings were selected**

- **Standard:** appropriate for a basic general-purpose learning workload.
- **StorageV2:** general-purpose v2 supports Blob Storage and Azure Files, as well as other storage services.
- **LRS:** selected to keep the introductory lab configuration simple. It does not provide regional disaster recovery.
- **Canada East:** selected as the lab's Azure region.

### Step 3 – Review Advanced, Networking, Data protection, Security and Encryption

The review summary showed the following relevant choices:

| Area | Observed configuration |
|---|---|
| Hierarchical namespace | Disabled |
| SFTP | Disabled |
| NFS v3 | Disabled |
| Cross-tenant replication | Disabled |
| Default Blob access tier | Hot |
| Public network access | Enabled – all networks |
| Routing preference | Microsoft network routing |
| Blob soft delete | Enabled – 7 days |
| Container soft delete | Enabled – 7 days |
| File-share soft delete | Enabled – 7 days |
| Blob versioning | Disabled |
| Blob change feed | Disabled |
| Secure transfer | Enabled |
| Blob anonymous access | Disabled |
| Storage account key access | Enabled |
| Minimum TLS | Version 1.2 |
| Encryption | Microsoft-managed keys |
| Infrastructure encryption | Disabled |

### Step 4 – Review and deploy

1. Open **Review + create**.
2. Check the resource group, region, account name, performance and redundancy.
3. Review security and data-protection settings.
4. Confirm validation passed.
5. Deploy only after reviewing possible usage-based charges and approving the deployment.
6. Open **Go to resource** after the deployment reports success.

**Validation result:** Azure displayed **Your deployment is complete**. The storage account overview later showed provisioning state **Succeeded**.

---

## 5. Implementation – Azure Blob Storage

### Step 5 – Create a private Blob container

1. Open the deployed storage account.
2. Under **Data storage**, open **Containers**.
3. Select **Add container**.
4. Enter `lab-documents`.
5. Keep the anonymous access level set to **Private (no anonymous access)**.
6. Create the container.

**Validation:** The Containers page showed `lab-documents` with **Private** anonymous access. The system-created `$logs` container was also visible; it was not the container created for the test.

### Step 6 – Prepare the test file

Create a local text file named `Azure storage lab.txt` with the following lab information:

```text
Azure Storage Practical Lab

Project: Azure Certification Labs
Service: Azure Blob Storage
Storage Account: stazcertlab2026
Container: lab-documents

Purpose:
Testing blob upload, download and access operations.

Status: Upload and download successfully verified.
```

The file used in the upload was 266 bytes. The text file was also reused later for the Azure Files exercise.

### Step 7 – Upload the Blob

1. Open the `lab-documents` container.
2. Select **Upload**.
3. Browse to the local `Azure storage lab.txt` file.
4. Keep the container private.
5. Upload the file.
6. Confirm the portal reports that one blob was successfully uploaded.

**Validation result:** The container listed `Azure storage lab.txt` as a **Block blob**, with a displayed size of **266 B** and access tier **Hot (Inferred)**.

### Step 8 – Inspect Blob properties

1. Select `Azure storage lab.txt`.
2. Review the Overview / Properties panel.
3. Record the Blob type, size, access tier, content type and encryption status.

| Property | Observed value |
|---|---|
| Blob type | Block blob |
| Size | 266 B |
| Access tier | Hot (Inferred) |
| Content type | `text/plain` |
| Server encrypted | `true` |
| Lease state | Available |
| Version ID | Not present |

**Technical note:** Block blobs are commonly used for files and unstructured object data. The `Server encrypted = true` property confirmed server-side encryption for the uploaded Blob.

### Step 9 – Download and verify the Blob

1. Select the Blob.
2. Choose **Download**.
3. Open the downloaded file locally.
4. Compare the content with the original text file.

**Validation result:** The downloaded text file opened successfully and its content was verified.

### Step 10 – Inspect Blob access tiers (no tier change)

Open **Change tier** for the test Blob and inspect the available choices. Keep the file on Hot; do not apply a tier change for this small test object.

| Blob tier | Intended access pattern | Important consideration |
|---|---|---|
| Hot | Frequently accessed data | Higher storage cost relative to cooler tiers; lower access cost |
| Cool | Infrequently accessed data | Lower storage cost; access and early-deletion charges may apply |
| Cold | Rarely accessed online data | Lower storage cost than Hot/Cool; access and early-deletion charges may apply |
| Archive | Long-term, rarely accessed data | Offline tier; rehydration is required before reading |

The portal displayed Hot, Cool, Cold and Archive. The Smart option was visible but unavailable in the observed selection list.

**Learning point:** Choose an access tier based on access frequency, retrieval requirements and total cost—not storage price alone.

---

## 6. Implementation – Storage redundancy inspection

### Step 11 – Verify LRS

1. Return to the storage account.
2. Open **Overview**.
3. Find **Replication**.
4. Confirm the account uses **Locally-redundant storage (LRS)**.
5. Do not change the redundancy setting.

**Observed configuration:** Standard performance, StorageV2 account kind, Canada East region and LRS replication.

### Redundancy concepts

| Option | Protection model |
|---|---|
| LRS | Maintains multiple copies within a single datacenter in the primary region |
| ZRS | Replicates across availability zones in the primary region |
| GRS | Combines local replication in the primary region with asynchronous replication to a secondary region |
| GZRS | Combines zone redundancy in the primary region with geo-replication to a secondary region |
| RA-GRS / RA-GZRS | Read-access variants that provide read access to the secondary region |

**Lab boundary:** Only LRS was configured and verified. ZRS, GRS and GZRS were studied conceptually; no redundancy migration or change was performed.

---

## 7. Implementation – Azure Files

### Step 12 – Inspect the File shares area

1. Return to the storage account.
2. Under **Data storage**, open **Classic file shares** in the portal view used for this lab.
3. Confirm that no file share existed before the exercise.
4. Select **+ Classic file share**.

### Step 13 – Configure the file share

Enter the following:

| Field | Selected value |
|---|---|
| File share name | `shared-lab-files` |
| Access tier | Transaction optimized |
| Protocol | SMB |

The portal displayed these tier choices:

- **Transaction optimized:** transaction-oriented workloads where transaction pricing is important.
- **Hot:** balanced storage and transaction pricing for frequently accessed file data.
- **Cool:** storage-oriented workloads where data is accessed less frequently.
- **Premium:** unavailable for this Standard file-storage account; Premium file shares require a Premium file storage account.

**Selection rationale:** Transaction optimized was selected for the introductory file-operation exercise. This is not a claim that it is the least expensive tier for every workload.

### Step 14 – Review Backup options

The Backup tab initially offered to enable Azure Backup and create a Recovery Services vault with a daily backup policy.

For this introductory lab:

1. Clear **Enable backup**.
2. Confirm the vault and policy fields are no longer required.
3. Continue to Review + create.

**Validation:** The created file-share overview later showed **Backup: Not configured** and zero snapshots. No Recovery Services vault or backup policy was created for this share.

### Step 15 – Review and create the file share

1. Review the file share name, access tier and SMB protocol.
2. Check that backup is disabled.
3. Review possible usage-based charges.
4. Create the file share only after approval.
5. Wait for the portal's success notification.

**Validation result:** Azure displayed **Successfully created storage file share** for `shared-lab-files`.

### Step 16 – Inspect the file-share overview

The file-share Overview showed:

| Property | Observed value |
|---|---|
| Storage account | `stazcertlab2026` |
| Resource group | `rg-azure-certification-labs` |
| Region | Canada East |
| Redundancy | LRS |
| Access tier | Transaction optimized |
| Maximum storage shown | 102,400 GiB (100 TiB) |
| Used storage at initial overview | 0 GiB |
| Soft delete | 7 days |
| Identity-based access | Not configured |
| Backup | Not configured |
| SMB security profile | Maximum compatibility (Recommended) |

The maximum capacity displayed is a share limit, not evidence that this amount of storage was provisioned or consumed.

### Step 17 – Upload a file to Azure Files

1. Open the `shared-lab-files` share.
2. Select **Browse**.
3. Choose **Upload**.
4. Select the same local `Azure storage lab.txt` file.
5. Upload and wait for the status to show completion.

**Validation result:** The upload panel showed `Azure storage lab.txt` with **266 B / 266 B** and a successful completion indicator.

### Step 18 – Inspect file properties

Select the uploaded file and inspect its properties.

Observed properties included:

- Name: `Azure storage lab.txt`
- Size: 266 B
- Creation time and last modified time displayed by the portal
- ETag value present

**Technical note:** An ETag is an entity tag used to identify a resource representation and help detect changes. It is not a password or access token.

### Step 19 – Download and verify the Azure Files object

1. Select `Azure storage lab.txt`.
2. Open its file properties.
3. Choose **Download**.
4. Open the downloaded file locally.
5. Verify the text content.

**Validation result:** The file opened successfully after download. Azure Files upload and download were both verified.

---

## 8. Validation summary

| Test | Expected result | Observed result |
|---|---|---|
| Storage account deployment | Provisioning succeeds | Succeeded |
| Private Blob container | Container exists with private access | Verified |
| Blob upload | Upload completes | Successful |
| Blob properties | Block blob and 266 B | Verified |
| Blob encryption | Server-side encryption enabled | `true` |
| Blob download | File opens and content is readable | Successful |
| Access-tier inspection | Hot, Cool, Cold and Archive visible | Inspected; no tier change |
| Redundancy inspection | LRS displayed in Overview | Verified |
| Azure Files creation | Share creation succeeds | Successful |
| Azure Files upload | 266 B file uploads | Successful |
| Azure Files download | File opens and content is readable | Successful |
| Knowledge assessment | Correct answers | 5/5 |

## 9. Troubleshooting and observations

### No storage accounts appeared initially
The Storage Center list showed zero accounts under the selected subscription and filters. The lab proceeded by creating a new storage account in the intended resource group.

### Storage account name availability
Storage account names must be globally unique and follow Azure naming rules. The selected name `stazcertlab2026` was accepted by the portal and deployed successfully.

### Azure Files SMB connectivity
The creation page displayed an advisory to check outbound TCP port 445 connectivity when mounting an SMB share from a client. This lab validated file upload and download through the Azure Portal; it did **not** validate mounting the share over SMB from Windows or Linux.

### Backup prompt
The file-share creation workflow preselected backup and proposed a new vault and daily policy. Backup was deliberately disabled to avoid creating additional resources and possible costs. Backup and restore operations remain part of the separate backup and disaster recovery learning work.

### Pricing
No exact price estimate was captured in the review screens. Actual charges depend on region, capacity, transactions, redundancy, access tier and data transfer. Check Azure Cost Analysis and the Azure pricing calculator before scaling or retaining resources.

---

## 10. Security review and production considerations

This lab intentionally used a simple portal workflow. A production deployment should receive a separate security design review.

Recommended areas for further hardening:

1. Restrict public network access where the application architecture allows it.
2. Prefer Microsoft Entra ID authorization and role-based access control where supported instead of distributing storage account keys.
3. Use private endpoints and private DNS when private connectivity is required.
4. Apply least-privilege permissions and review access regularly.
5. Keep secure transfer required and enforce current TLS settings.
6. Keep anonymous Blob access disabled unless a documented business requirement exists.
7. Define data-protection requirements, including soft delete, versioning, backup and recovery objectives.
8. Monitor transactions, capacity, availability and cost.
9. Never publish subscription identifiers, access keys, SAS tokens, connection strings, tenant details or personal account information.

---

## 11. Key takeaways

- Blob Storage and Azure Files solve different storage problems: object storage versus managed file shares.
- A StorageV2 account supports both services.
- Blob containers can be configured for private access.
- Block blobs are appropriate for common file and object-storage scenarios.
- Blob access tiers are a cost and access-pattern decision.
- LRS is a local redundancy option and does not provide regional disaster recovery.
- Azure Files provides managed SMB file shares.
- Soft delete can provide a recovery window for deleted data.
- Encryption at rest and secure transport are separate security controls.
- Review cost and security implications before deploying or changing resources.

## 12. Evidence

The Day 7 evidence pack is prepared as a consolidated PDF containing the portal screenshots captured during the lab.

**Repository evidence destination:** `Lab-Evidence/Day7_Azure_Storage_Evidence.pdf`

Before adding the PDF to this public repository, inspect and redact any visible subscription identifiers, signed-in account or tenant details, IP addresses, correlation identifiers and other information that should not be public. Add the reviewed PDF to the path above, then link it here.

## 13. Completion record

- **Lab status:** Completed
- **Storage services:** Azure Blob Storage and Azure Files
- **Upload/download validation:** Passed for both services
- **AZ-900 knowledge assessment:** 5/5
- **Deployment scope:** One Standard StorageV2 account, one private Blob container and one SMB file share
- **Unperformed activities:** No SMB client mount test, no tier migration, no redundancy migration, and no backup/restore test were performed in this lab.

---

*This is an independent learning exercise and is not affiliated with or endorsed by Microsoft. Consult current Microsoft Learn documentation for up-to-date service limits, feature availability and certification objectives.*
