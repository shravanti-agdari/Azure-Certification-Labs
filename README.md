# Azure Certification Labs

A hands-on learning portfolio for Microsoft Azure certifications, combining AZ-900 foundations, AZ-104 administration, practical exercises, validation, troubleshooting and exam preparation in one repository.

## Certification path
1. **AZ-900 – Microsoft Azure Fundamentals:** Understand cloud concepts, Azure architecture and services, and management and governance.
2. **AZ-104 – Microsoft Azure Administrator:** Practise identity and governance, storage, compute, networking, monitoring and maintenance.

The learning plan integrates fundamentals and administrator-level practice. Completed practicals are reused as a foundation; advanced AZ-104 objectives are still covered in depth.

## Repository structure
```text
AZ-900-Azure-Fundamentals/
AZ-104-Azure-Administrator/
  01-Identity-and-Governance/
    Microsoft-Entra-ID-Identity-Administration/
  02-Storage-Administration/
  03-Azure-Compute/
  04-Virtual-Networking/
  05-Monitoring-and-Maintenance/
  06-Azure-Management-Tools/
Lab-Evidence/
```

## Completed AZ-104 topics
- [Identity and governance: Microsoft Entra ID users, groups, guests and licences](AZ-104-Azure-Administrator/01-Identity-and-Governance/Microsoft-Entra-ID-Identity-Administration/README.md) – Day 13.
- [Azure management tools: Azure CLI, Azure PowerShell and Cloud Shell](AZ-104-Azure-Administrator/06-Azure-Management-Tools/README.md) – Day 12 practical.
- [Azure VM Administration and High Availability](AZ-104-Azure-Administrator/03-Azure-Compute/Azure-VM-Administration-and-High-Availability/README.md) – Project 2, Days 18–20.

## Lab documentation standard
Each completed topic should record:
- Objective and certification alignment
- Technical explanation and simple explanation
- Prerequisites and services used
- Step-by-step implementation and commands
- Configuration choices (never credentials or secrets)
- Validation results, screenshots and observed outputs
- Troubleshooting notes, learning outcomes and cleanup considerations

## Cost and security principles
- Check subscription, region, pricing and Cost Analysis before deploying resources.
- Obtain explicit approval before any activity that may incur charges.
- Prefer free or low-cost exercises and reuse suitable existing resources.
- Remove temporary resources after verification where safe; remember that retained disks, public IPs and other resources may continue to incur charges.
- Never commit passwords, access keys, tokens, subscription IDs, tenant IDs, personal account details or unredacted screenshots.
- Follow least-privilege access practices.

## Evidence
Store reviewed, redacted screenshots and sanitized outputs in `Lab-Evidence/` or the relevant topic folder. Review screenshots before uploading to ensure identifiers and personal details are masked.

## Disclaimer
This is an independent learning portfolio and is not affiliated with or endorsed by Microsoft. Verify certification objectives and service behaviour against Microsoft's current official documentation.
