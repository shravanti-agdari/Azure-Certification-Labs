# Azure Management Tools: Azure CLI, Azure PowerShell and Cloud Shell

## Certification alignment
- Certification: AZ-104 – Microsoft Azure Administrator
- Topic: Azure management tools and command-line administration
- Practical session: Day 12
- Date completed: 12 December 2026
- Duration: 45 minutes

## Objective
Use Azure Cloud Shell to inspect the active Azure subscription context, enumerate resource groups and Azure resources with Azure CLI, and inspect the Azure PowerShell context.

## Concepts
- **Azure CLI:** Cross-platform command-line tool for managing Azure resources. Commands use the `az` command group.
- **Azure PowerShell:** PowerShell module for Azure administration. Cmdlets commonly follow the `Verb-AzNoun` naming convention.
- **Azure Cloud Shell:** Browser-based shell environment that provides Bash (for Azure CLI) and PowerShell (for Azure PowerShell).
- **Azure context:** The account, tenant, subscription and environment currently selected for Azure PowerShell operations. Azure CLI maintains its own active account/subscription context.

## Practical commands verified

### Azure CLI – Bash
```bash
az version
az account show --output table
az group list --output table
az resource list --query "[].{Name:name, Type:type, Location:location, ResourceGroup:resourceGroup}" --output table
```

### Azure PowerShell
```powershell
Get-AzResourceGroup | Select-Object ResourceGroupName, Location
Get-AzContext
```

## Observed results
- Azure CLI version reported by Cloud Shell: **2.91.0**.
- Azure CLI displayed the active AzureCloud subscription context with state **Enabled**.
- The resource-group query returned **five** resource groups; all displayed **Succeeded** and the location **Canada East**.
- The resource inventory output showed Azure resource types including virtual machines, virtual networks, network security groups, storage accounts, managed disks, network interfaces, public IP resources, VM extensions and DevTest Lab schedules.
- Azure PowerShell returned the same five resource groups and displayed the current context with the AzureCloud environment.
- The PowerShell context screenshot also showed the selected subscription name. Account, tenant and subscription identifiers are intentionally excluded from this documentation.

## Technical notes
- `az account show` displays the Azure CLI account/subscription context.
- `Get-AzContext` displays the current Azure PowerShell context.
- `az group list` and `Get-AzResourceGroup` perform equivalent resource-group inventory tasks using different command interfaces.
- A resource group's location identifies where its metadata is stored; it does not prove that every resource in that group is deployed in the same region.
- Cloud Shell displayed an ephemeral-session notice. Persistent Cloud Shell storage was not configured during this lab.

## Simple explanation
Azure CLI and Azure PowerShell are two different ways to give Azure instructions by typing commands. Cloud Shell is the browser window where either tool can be used. The context tells the tool which Azure account and subscription it is working with.

## Safety and cost
- The commands documented here were read-only.
- No resources were created, modified, resized, stopped or deleted during this practical.
- No persistent Cloud Shell storage was configured.
- Tenant IDs, subscription IDs and account identifiers must not be included in public evidence.

## Evidence
Upload the redacted single-PDF evidence file to:

`Lab-Evidence/AZ104-Day12-Azure-CLI-PowerShell-Cloud-Shell.pdf`

After upload, this link will display the evidence:
[Day 12 practical evidence PDF](../../Lab-Evidence/AZ104-Day12-Azure-CLI-PowerShell-Cloud-Shell.pdf)

## Validation checklist
- [x] Opened Cloud Shell in Bash.
- [x] Checked Azure CLI version.
- [x] Inspected Azure CLI account context.
- [x] Listed resource groups.
- [x] Listed Azure resources.
- [x] Switched to Azure PowerShell.
- [x] Listed resource groups with Azure PowerShell.
- [x] Inspected Azure PowerShell context.
- [x] Completed the Day 12 knowledge-check question correctly.

## Microsoft Learn references
- [Azure CLI documentation](https://learn.microsoft.com/cli/azure/)
- [Azure PowerShell documentation](https://learn.microsoft.com/powershell/azure/)
- [Azure Cloud Shell overview](https://learn.microsoft.com/azure/cloud-shell/overview)
