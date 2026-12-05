# Azure Certification Labs

A hands-on learning portfolio for Microsoft Azure certifications, focused on practical exercises, portal configuration, validation, troubleshooting, and safe resource management.

## Certification path

1. **AZ-900 – Microsoft Azure Fundamentals:** Build and validate practical familiarity with Azure architecture, compute, storage, networking, security, governance, and cost management.
2. **AZ-104 – Microsoft Azure Administrator:** Practice identity and governance, storage administration, compute, virtual networking, monitoring, and maintenance.

> Study sequence: Complete the AZ-900 syllabus, revision, and practice assessments before moving on to AZ-104.

## Repository structure

```text
AZ-900-Azure-Fundamentals/
  01-Azure-Architecture/
  02-Azure-Compute/
  03-Azure-Storage/
  04-Azure-Networking/
  05-Security-and-Governance/
  06-Cost-Management/

AZ-104-Azure-Administrator/
  01-Identity-and-Governance/
  02-Storage-Administration/
  03-Azure-Compute/
  04-Virtual-Networking/
  05-Monitoring-and-Maintenance/

Lab-Evidence/
```

## Lab documentation standard

Each completed lab should record:

- Objective and relevant certification skill area
- Prerequisites and services used
- Step-by-step implementation
- Important configuration choices (never credentials or secrets)
- Validation commands, screenshots, and observed results
- Troubleshooting notes and lessons learned
- Cleanup steps and cost considerations

## Cost and security principles

- Check the subscription, region, pricing, and Cost Analysis before creating resources.
- Obtain approval before any activity with a potential charge.
- Prefer free or low-cost options and reuse suitable existing resources.
- Deallocate or remove temporary resources when finished; remember that disks, public IPs, and other retained resources may continue to incur charges.
- Never commit passwords, access keys, tokens, subscription IDs, private IPs, public IPs, personal account details, or unredacted screenshots.
- Restrict management access and follow least-privilege practices.

## Evidence

Store only reviewed, redacted screenshots and sanitized outputs in `Lab-Evidence/` or the relevant lab folder. Do not upload raw portal screenshots before checking them for personal and subscription information.

## Disclaimer

This is an independent learning portfolio. It is not affiliated with or endorsed by Microsoft. Certification objectives and Azure services can change; consult Microsoft's current official documentation when preparing for an exam.
