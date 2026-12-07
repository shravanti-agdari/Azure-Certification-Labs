# Azure High Availability and Disaster Recovery — Concepts and Portal Validation

## 1. Purpose

This document records the concepts studied and the read-only Azure portal exploration completed for high availability, fault tolerance, resilience, backup, and disaster recovery.

The exercise used an existing lab VM and deliberately stopped before enabling backup or starting replication. No paid protection or recovery configuration was deployed.

## 2. Core concepts

### High availability

High availability (HA) is the design goal of keeping a service accessible with minimal interruption. A single component whose failure can make the whole service unavailable is a single point of failure (SPOF).

Redundancy reduces dependence on one component. For an application, multiple instances behind a suitable load-balancing layer can improve availability, provided the application, network, identity, and data layers are also designed to tolerate failures.

### Reliability, availability, redundancy, fault tolerance, and resilience

- **Reliability:** the ability of a system to operate correctly and consistently.
- **Availability:** the proportion of time a service is accessible.
- **Redundancy:** additional components or paths that can provide service when another component fails.
- **Fault tolerance:** the ability to continue operating despite specified component failures.
- **Resilience:** the ability to withstand disruption, recover, and adapt.

A common availability calculation is:

`Availability = Uptime / (Uptime + Downtime) × 100`

### Availability Sets

An Availability Set groups Azure VMs to improve resilience against localized infrastructure failures and planned maintenance.

- **Fault domain (FD):** separates VMs across groups of underlying infrastructure that may share common hardware dependencies. It is intended to reduce the impact of localized hardware failures.
- **Update domain (UD):** groups VMs for sequencing planned platform maintenance so that all VMs are not restarted at the same time.

Remember: FD relates to unplanned hardware failure isolation; UD relates to planned maintenance sequencing. Availability Sets do not protect against an entire Azure region becoming unavailable.

### Availability Zones

Availability Zones are physically separate groups of datacenters within a supported Azure region. Deploying application instances across zones can protect against a datacenter-level outage, when the application and its dependencies are designed for zone resilience.

- **Zonal deployment:** a resource is placed in a selected zone.
- **Zone-redundant deployment:** a supported service distributes or replicates resources across zones according to that service's design.

A single VM in one zone is not, by itself, a highly available multi-zone application. Multiple instances, traffic routing, and an appropriate data strategy are normally required.

### Region pairs and multi-region recovery

Azure region pairs associate certain regions, generally within the same geography. Some Azure services use paired regions for geo-replication or recovery features, but a region pair does not automatically configure disaster recovery for a workload.

A multi-region recovery design must explicitly address replication, failover, networking, identity, application dependencies, data consistency, recovery testing, and failback. A regional recovery environment should be selected based on business requirements, data residency, service/VM-size support, capacity, latency, and cost—not simply by accepting a portal default.

During this exercise, Canada Central was visible as a target-region option when inspecting the Site Recovery workflow for the VM in Canada East. This observation does not prove that every target VM size or configuration is supported.

## 3. Recovery objectives

### Recovery Time Objective (RTO)

RTO is the target maximum time to restore a service after a disruption.

Example: an RTO of two hours means the service recovery target is within two hours of the disruption.

### Recovery Point Objective (RPO)

RPO is the maximum acceptable data-loss window, expressed as time.

Example: an RPO of 30 minutes means the recovered data should be no more than 30 minutes behind the disruption point, subject to the solution's actual replication/backup behavior.

| Metric | Measures | Business question |
|---|---|---|
| RTO | Time to restore service | How long can the service be unavailable? |
| RPO | Acceptable data-loss window | How much recent data can the business lose? |

## 4. Azure Backup versus Azure Site Recovery

### Azure Backup

Azure Backup provides backup and recovery points for supported workloads. It is used to restore files, data, or workloads to a selected recovery point. It supports operational recovery use cases such as accidental deletion and data corruption, provided a suitable clean recovery point exists.

### Azure Site Recovery

Azure Site Recovery (ASR) supports disaster recovery through replication and failover/failback workflows for supported workloads. It is designed to help recover workloads in a secondary location, including another Azure region, when configured and tested.

| Area | Azure Backup | Azure Site Recovery |
|---|---|---|
| Primary purpose | Data protection and point-in-time restore | Workload disaster recovery |
| Main mechanism | Backup recovery points | Replication and failover |
| Typical scenario | Restore deleted or corrupted files from a clean recovery point | Recover a workload in a secondary region |
| Replaces the other service? | No | No |

Replication is not a substitute for backup. Corruption or unwanted changes can also be replicated. A resilient design may use both backup and disaster recovery, with separate recovery objectives and testing.

## 5. Azure portal exploration

### Environment observed

| Item | Observed value |
|---|---|
| VM | `vm-day04-scaling-lab` |
| Resource group | `rg-day04-scaling-lab` |
| Source region | Canada East |
| VM size | `Standard_B2ts_v2` |
| VM state during inspection | Stopped (deallocated) |
| Public IP | None shown |
| Private IP | `172.16.0.4` shown in VM overview |
| Candidate target region | Canada Central |

The VM was intentionally left deallocated; it was not started for this inspection.

### Azure Backup page

The VM's Backup configuration page was opened and inspected.

Portal observations included:
- A proposed Recovery Services vault name, `vault963`.
- Vault region shown as Canada East.
- Resource group shown as `rg-day04-scaling-lab`.
- Enhanced policy subtype selected in the displayed workflow.
- Multiple backups per day and an operational-tier retention option were visible.

The page also displayed a notice that the Recovery Services resource provider needed registration. The configuration was not submitted. No provider registration, vault creation, policy enablement, or backup operation was performed.

**Cost consideration:** Enabling backup can introduce protected-instance and backup-storage/snapshot charges. Pricing depends on workload, data, redundancy, retention, and region. Review the current Azure pricing calculator and subscription settings before enabling it.

### Azure Site Recovery page

The Disaster Recovery workflow was opened from the VM.

The portal initially displayed a validation message stating that the VM was deallocated and that the workflow required the VM power state to be Running and provisioning state to be Succeeded at that validation stage.

The wizard was subsequently available for inspection. The source region was Canada East, and East US appeared as the initial target-region selection. The target-region dropdown was inspected, and Canada Central was visible and selected as a candidate.

The Advanced settings page showed proposed recovery-side configuration, including:
- A proposed target resource group: `rg-day04-scaling-lab-asr`.
- A proposed target virtual network: `vnet-canadaeast-4-asr`.
- A single-instance availability choice.
- The existing VM size displayed as `Standard_B2ts_v2`.
- Additional replication-related resources/settings, including cache storage and replica disk configuration.

No final review or start-replication action was submitted. No target resource group, network, cache storage, replica disk, vault, or recovery VM was created.

**Cost consideration:** Site Recovery can incur charges for protected instances, replicated storage, cache storage, and other supporting resources. Validate pricing and all target-region requirements before starting replication.

## 6. Practical validation and outcomes

| Check | Result |
|---|---|
| Existing VM and resource group identified | Completed |
| Backup configuration page inspected | Completed |
| Backup policy/vault deployment | Not performed |
| Site Recovery workflow inspected | Completed |
| Canada Central seen in target-region options | Yes |
| Advanced settings inspected | Completed |
| Replication started | No |
| New recovery resources deployed | No |
| Existing VM modified or deleted | No |

The portal inspection was successful as a learning exercise. It was not a functional backup restore test or an ASR failover test.

## 7. Scenario practice and knowledge assessment

Three architecture scenarios were answered correctly:

1. **VM hardware failure:** multiple VM instances behind a load balancer, with application and data layers designed for availability.
2. **Regional outage:** Azure Site Recovery for configured workload replication and failover to a recovery region.
3. **Accidental file deletion:** Azure Backup, using a suitable recovery point.

The final five-question knowledge assessment was completed with **5/5 correct**.

Topics assessed:
- Fault domains and shared hardware failure isolation.
- Availability Zones and datacenter-level failure protection.
- RPO and acceptable data loss.
- Azure Site Recovery and regional workload recovery.
- Azure Backup and clean recovery points.

## 8. Operational and cost controls

- The existing VM was not started solely for this exercise.
- No backup was enabled.
- No Recovery Services vault was created.
- No resource provider registration was performed.
- No Site Recovery replication was started.
- No additional compute or networking resources were deployed.
- The existing VM and resource group were retained.

When not in use, deallocate the VM to avoid VM compute charges. Managed disks and other retained resources can still incur charges. Auto-shutdown should be checked periodically rather than assumed to have run.

## 9. Evidence to capture

If adding screenshots to the repository, use sanitized images showing only relevant portal configuration and status:

1. VM overview showing the VM name, region, size, and deallocated state.
2. Backup configuration page showing the proposed policy/vault options, with no enablement.
3. Site Recovery validation message for the deallocated VM.
4. Target-region dropdown showing Canada Central.
5. Advanced settings page showing proposed target-side settings, before submission.

Do not include subscription IDs, tenant IDs, personal account details, credentials, tokens, or other secrets. The screenshots from this exercise have not been uploaded to this project folder.

## 10. Further study

- Microsoft Learn — Availability sets overview: https://learn.microsoft.com/azure/virtual-machines/availability-set-overview
- Microsoft Learn — Reliability in Azure Virtual Machines: https://learn.microsoft.com/azure/reliability/reliability-virtual-machines
- Microsoft Learn — Azure Backup documentation: https://learn.microsoft.com/azure/backup/
- Microsoft Learn — Azure Site Recovery documentation: https://learn.microsoft.com/azure/site-recovery/

Always check current Microsoft documentation and regional service availability before implementing a production design.
