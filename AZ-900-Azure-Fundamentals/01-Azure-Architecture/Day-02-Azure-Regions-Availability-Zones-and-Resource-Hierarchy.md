# Day 2 – Azure Regions, Availability Zones and Resource Hierarchy

**Roadmap:** 25-day Azure practical roadmap  
**Day:** 2  
**Focus:** AZ-900 Azure architecture concepts  
**Environment:** Azure Portal and Microsoft Learn  
**Execution mode:** Read-only inspection; no resources created, modified, moved, or deleted

## Objectives

- Understand Azure regions, region pairs, and Availability Zones.
- Distinguish regional resilience from zone-level fault isolation.
- Understand the Azure management hierarchy.
- Inspect the certification and infrastructure resource groups in the Azure subscription.

## 1. Azure regions

An Azure region is a geographical area containing Azure datacenters. Resource deployment is associated with a region, subject to the service's regional availability.

The certification resource group created on Day 1 is located in **Canada East**. The existing infrastructure resource groups inspected during this lab are also in **Canada East**.

## 2. Region pairs

Microsoft associates some Azure regions as pairs, usually within the same geography. Certain Azure services use region pairs for geo-replication, geo-redundancy, and aspects of disaster recovery.

Key points:
- Regions are independent of one another.
- Not every Azure region is paired.
- A region pair does not automatically replicate every resource or fail over an application.
- Replication and recovery behavior depends on the Azure service and the architecture configured.

The Canada regions reviewed for this lab were **Canada Central** and **Canada East**. Consult Microsoft's current region-pairs documentation when designing a solution because regional capabilities and service behavior can change.

Reference: [Azure region pairs and nonpaired regions](https://learn.microsoft.com/en-us/azure/reliability/regions-paired)

## 3. Availability Zones

Availability Zones are physically separate locations within a supported Azure region. They are designed to provide fault isolation through independent datacenter infrastructure, including power, cooling, and networking.

Key distinction:
- **Availability Zones:** fault isolation within a region.
- **Region pairs:** an association between two geographically separate regions.

Zone redundancy is not automatic for every resource. The service and workload must support the relevant zone configuration, and the architecture must be designed to use it.

Reference: [What are Azure Availability Zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)

## 4. Azure resource hierarchy

The management hierarchy reviewed:

1. **Management Groups** – optional organizational layer for managing multiple subscriptions.
2. **Subscriptions** – billing and management boundaries.
3. **Resource Groups** – logical containers for related Azure resources.
4. **Resources** – individual Azure services such as virtual machines, virtual networks, network security groups, and storage accounts.

A resource group is a logical management container. Its metadata location does not force every resource inside it to be deployed in that same region.

## 5. Portal inspection and observed environment

### Subscription overview

Inspected **Azure subscription 1** in the Azure Portal.

Observed in the screenshot during this lab:
- Status: Active
- My role: Owner
- Plan: Azure Plan
- Subscription cost displayed: CA$3.28
- Remaining credit displayed: CA$197.71
- Credit expiry displayed: 25 days

These are point-in-time values from the portal screenshot, not guaranteed current balances. The Subscription ID and personal account details are intentionally excluded from this documentation.

### Certification resource group

Inspected `rg-azure-certification-labs`.

| Property | Observed value |
|---|---|
| Subscription | Azure subscription 1 |
| Location | Canada East |
| Deployments | No deployments |
| Resources | 0 |

The group was empty during inspection. No resources were deployed during Day 2.

### Existing infrastructure resource group

Inspected `rg-it-infrastructure-labs`.

| Property | Observed value |
|---|---|
| Subscription | Azure subscription 1 |
| Location | Canada East |
| Deployments | 1 Succeeded |
| Resources shown in screenshot | 3 |

Resources visible in the screenshot:
- `vm-windows-server-lab01-ip` – Public IP address
- `vm-windows-server-lab01-nsg` – Network Security Group
- `vnet-canadaeast-1` – Virtual network

The existing infrastructure is kept separate from the certification resource group. The user also has a separate resource group named `rg-it-infrastructure-labs1` for the Windows Server lab environment. Existing infrastructure was not modified.

## 6. Knowledge check

**Result: 5/5**

1. Management Groups organize multiple subscriptions – Correct.
2. Resource Groups logically organize Azure resources – Correct.
3. Availability Zones provide datacenter fault isolation within a region – Correct.
4. Region pairs do not automatically replicate every Azure resource – Correct.
5. Subscriptions provide billing and management boundaries – Correct.

## 7. Safety and cost notes

- Day 2 was a read-only inspection exercise.
- No Azure resources were created, modified, moved, stopped, or deleted.
- Existing Windows Server infrastructure was left unchanged.
- Subscription credit and cost values are point-in-time observations only.
- Budget alerts are notifications, not spending caps.
- Continue checking estimated costs before creating billable resources.

## 8. Evidence checklist

Capture and store sanitized screenshots showing:
- [ ] Subscription Overview (redact Subscription ID and personal account details).
- [ ] Microsoft Learn region-pairs article, including the relevant Canada region information.
- [ ] Availability Zones documentation showing the Canada regional availability information.
- [ ] `rg-azure-certification-labs` Overview showing Canada East and zero resources.
- [ ] `rg-it-infrastructure-labs` Overview showing the existing network resources.

Do not upload screenshots containing subscription IDs, tenant identifiers, email addresses, public IP addresses, or other sensitive account/network details to a public repository.

## 9. Completion

**Day 2 status:** Completed  
**Next lab:** Day 3 – Cloud computing models (IaaS, PaaS, SaaS) and deployment models.
