# Azure High Availability and Disaster Recovery

This project documents Azure resilience concepts and a cost-conscious portal exploration of Azure Backup and Azure Site Recovery.

## Objectives

- Distinguish high availability, reliability, redundancy, fault tolerance, and resilience.
- Understand Availability Sets, fault domains, update domains, Availability Zones, and region pairs.
- Interpret Recovery Time Objective (RTO) and Recovery Point Objective (RPO).
- Compare Azure Backup with Azure Site Recovery.
- Inspect backup and disaster recovery configuration workflows without deploying paid resources.

## Lab environment

- Existing VM: `vm-day04-scaling-lab`
- Resource group: `rg-day04-scaling-lab`
- Source region: Canada East
- VM size: `Standard_B2ts_v2`
- VM state during inspection: Stopped (deallocated)
- Candidate recovery region inspected: Canada Central

The existing VM and resource group were preserved. No new VM, Recovery Services vault, backup policy, replication configuration, or recovery infrastructure was deployed.

## Activities and outcomes

| Activity | Outcome |
|---|---|
| High availability and resilience concepts | Reviewed |
| Availability Sets and fault/update domains | Reviewed |
| Availability Zones | Reviewed |
| Region pairs and multi-region recovery | Reviewed |
| RTO and RPO | Reviewed |
| Azure Backup configuration page | Inspected; not enabled |
| Azure Site Recovery workflow | Inspected; replication not started |
| Recovery region selection | Canada Central observed as an available option |
| Advanced replication settings | Inspected; no resources created |
| Scenario assessment | 3 scenarios completed |
| Final knowledge assessment | 5/5 correct |

## Documentation

- [Concepts, portal observations, and validation record](High-Availability-and-Disaster-Recovery.md)

## Cost and safety controls

- No backup was enabled.
- No Recovery Services vault was created.
- No Site Recovery replication was started.
- No new compute, storage, networking, or automation resources were deployed.
- The existing VM remains a reusable lab resource. It was not modified or deleted during this exercise.

A stopped/deallocated VM avoids VM compute charges while deallocated, but managed disks and other retained resources can continue to incur charges. Review current Azure pricing and the subscription's cost settings before any future deployment.

## Important scope note

The portal screens were used for learning and configuration inspection only. Availability of a target region in a wizard does not guarantee that every VM size, feature, or recovery configuration is supported there. A production design requires validation of regional/service support, capacity, networking, identity, data replication, recovery objectives, and cost.
