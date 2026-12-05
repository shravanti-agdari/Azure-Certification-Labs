# Day 1 Lab: Azure Resource Groups and Resource Organization

**Certification alignment:** AZ-900 – Azure Fundamentals  
**Date completed:** December 5, 2026  
**Environment:** Azure Portal  
**Subscription:** Azure subscription 1  
**Resource group:** `rg-azure-certification-labs`  
**Region selected for resource-group metadata:** Canada East

## Objective

Create a dedicated resource group for Azure certification practice, separate from the existing IT Infrastructure training environment, and inspect its properties.

## Environment organization

The subscription contains separate resource groups for separate learning environments:

| Resource group | Purpose | Handling |
|---|---|---|
| `rg-it-infrastructure-labs1` | Existing Windows Server VM and IT Infrastructure exercises | Preserve; do not modify as part of this certification lab |
| `rg-azure-certification-labs` | AZ-900 and AZ-104 practical exercises | Dedicated certification lab container |

**Important:** Resource groups belong to an Azure subscription; they are not created under a virtual machine. A VM belongs to one resource group at a time. A resource group can contain multiple Azure resources.

## Procedure completed

1. Opened **Resource groups** in the Azure Portal.
2. Selected the existing subscription, **Azure subscription 1**.
3. Created resource group `rg-azure-certification-labs`.
4. Selected **Canada East** as the resource-group location.
5. Left tags blank.
6. Reviewed the configuration and created the resource group.
7. Opened the resource group's **Overview** and **Properties** pages.

## Configuration and verification

| Property | Verified result |
|---|---|
| Resource group name | `rg-azure-certification-labs` |
| Subscription | Azure subscription 1 |
| Location | Canada East |
| Location ID | `canadaeast` |
| Tags | None |
| Deployments shown on Overview | No deployments |
| Resources shown immediately after creation | 0 |

The Azure Portal displayed a successful **Resource group created** notification.

### Understanding the resource-group location

The selected location identifies where Azure stores the resource group's metadata. It does not force every resource placed in the group to use the same Azure region. Each resource's supported location is selected when that resource is created.

### Resource ID structure

Azure displays a resource ID for the group in this general format:

```text
/subscriptions/{subscription-id}/resourceGroups/{resource-group-name}
```

Resource IDs are used to identify resources in Azure management tools, APIs, Azure CLI, and PowerShell. The actual subscription identifier is intentionally not copied into this portfolio document.

## Key concepts learned

- An Azure subscription can contain multiple resource groups.
- A resource group is a logical container for related Azure resources.
- Resource groups help organize, manage, and apply access controls to resources.
- The resource group itself does not create a VM or other workload.
- Creating an empty resource group does not deploy compute resources.
- The resource group's metadata location is distinct from the location selected for an individual resource.

## Cost and safety notes

- Creating the resource group itself has no direct resource-consumption charge.
- Resources deployed inside it may incur charges.
- Existing IT Infrastructure resources must remain separate and untouched during these labs.
- Check the subscription's available credit and estimated cost before deploying billable resources.
- Do not expose subscription IDs, credentials, keys, or other sensitive information in public screenshots or documentation.

## Validation result

**Status: Successful.** The resource group was visible in the Azure Portal with the expected name, subscription, and Canada East location. Its Overview showed no resources or deployments immediately after creation.

## Evidence to capture

Save sanitized screenshots showing:

1. The resource-group creation Review + create page.
2. The successful resource-group creation notification.
3. The resource-group Overview page.
4. The Properties page showing the name, location, and location ID.

Blur account identifiers and any other sensitive details before adding screenshots to the repository.

## Next step

Continue Day 1 by exploring Azure resource organization and Azure Cloud Shell. No VM deployment is required for this resource-group exercise.
