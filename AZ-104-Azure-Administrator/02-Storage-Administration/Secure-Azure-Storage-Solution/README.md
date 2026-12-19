# Project 1 – Secure Azure Storage Solution

## Overview
A practical assessment of an existing Azure Storage account, covering storage administration, data access, network security, encryption, redundancy, lifecycle management, and recovery controls.

**Project status:** Practical inspection completed (read-only)  
**Inspection period:** 18–19 December 2026  
**Storage account:** `stazcertlab2026`  
**Resource group:** `rg-azure-certification-labs`  
**Region:** Canada East

## Objectives
- Inspect an existing StorageV2 account and its Blob and Azure Files resources.
- Review storage access tiers and file-share configuration.
- Understand SAS types and safe storage-account key rotation.
- Inspect network access, private endpoints, routing, and encryption.
- Review redundancy, lifecycle management, and data-protection settings.
- Identify production security improvements without changing the lab environment.

## Observed baseline
| Area | Observed configuration |
|---|---|
| Account type | Standard StorageV2 (general-purpose v2) |
| Redundancy | Locally redundant storage (LRS) |
| Primary region | Canada East |
| Public network access | Enabled from all networks |
| Private endpoints | None displayed |
| Network routing | Microsoft network routing |
| Encryption | Microsoft-managed keys |
| Infrastructure encryption | Disabled |
| Defender for Storage | Not enabled |
| Lifecycle management | No rules configured |
| Blob soft delete | Enabled; 7-day retention |
| Container soft delete | Enabled; 7-day retention |
| Blob versioning | Disabled |
| Blob change feed | Disabled |
| Azure Backup for blobs | Disabled in inspected view |
| Point-in-time restore for containers | Disabled in inspected view |
| Access keys | Key1 and Key2 available; values kept masked |

## Security assessment and production recommendations
The following are recommendations only; they were not applied to the lab account.

1. **Network isolation:** Restrict public network access to approved networks and evaluate private endpoints with private DNS.
2. **Identity:** Prefer Microsoft Entra ID authentication and least-privilege RBAC where supported. If shared keys remain necessary, store them securely and rotate them using a staged two-key process.
3. **Encryption:** Microsoft-managed keys are the observed baseline. Evaluate customer-managed keys only where regulatory or key-control requirements justify the added operational responsibility.
4. **Resilience:** LRS is the observed baseline. Select ZRS or geo-redundancy based on recovery objectives, regional requirements, supported service capabilities, and cost.
5. **Data protection:** Review whether seven-day soft-delete retention, blob versioning, backup, and point-in-time recovery meet business recovery requirements.
6. **Lifecycle and cost:** Define lifecycle rules from actual access patterns and retention obligations. Account for tier minimum-duration charges and archive rehydration.
7. **Threat protection:** Assess Microsoft Defender for Storage requirements and pricing before enabling it. The portal displayed a $10/storage-account/month base price and $0.15/GB for on-upload malware scanning at inspection time; verify current pricing before deployment.

## Practical safety and scope
- Practical work was read-only.
- No storage settings or resources were created, modified, or deleted.
- No access-key values were revealed, copied, or regenerated.
- Defender for Storage was not enabled.
- No billable deployment was performed.

## Evidence
The consolidated evidence PDF contains the actual portal screenshots and an observation summary.

**Evidence file to upload:** `Lab-Evidence/Project_1_Secure_Azure_Storage_Solution_Evidence.pdf`

After uploading the PDF to that path, it will be available at:
[Project 1 evidence PDF](../../../Lab-Evidence/Project_1_Secure_Azure_Storage_Solution_Evidence.pdf)

## Learning outcomes
This project demonstrates practical familiarity with Azure Storage account administration, Blob and Azure Files concepts, redundancy, SAS, key rotation, network controls, encryption, lifecycle management, and data-protection assessment.
