# Day 1 – Azure Cloud Shell and Azure CLI Validation

## Lab objective

Explore Azure Cloud Shell and use Azure CLI read-only commands to inspect the active subscription and resource groups. No Azure resources were created, modified, or deleted during this exercise.

## Environment

- Service: Azure Cloud Shell
- Shell: Bash
- Subscription: Azure subscription 1
- Cloud Shell storage: No storage account selected; session was ephemeral
- Azure CLI version reported: 2.91.0
- Resource group inspected: `rg-azure-certification-labs`
- Resource group location: Canada East (`canadaeast`)

## Commands and results

### 1. Check Azure CLI version

```bash
az version
```

**Observed:** Azure CLI version 2.91.0.

### 2. Inspect the active subscription

```bash
az account show --output table
```

**Observed:** `Azure subscription 1` was the default subscription and its state was `Enabled`.

### 3. List resource groups

```bash
az group list --output table
```

**Observed:** Four resource groups were returned:

- `NetworkWatcherRG`
- `rg-it-infrastructure-labs`
- `rg-it-infrastructure-labs1`
- `rg-azure-certification-labs`

The displayed location for each was `canadaeast`.

### 4. Select resource group names and locations with JMESPath

```bash
az group list --query "[].{Name:name, Location:location}" --output table
```

**Observed:** The command returned the resource group names and their locations in a simplified table.

### 5. Check resources in the certification resource group

```bash
az resource list --resource-group rg-azure-certification-labs --output table
```

**Observed:** No resources were listed. This was expected because the certification resource group was intentionally left empty.

### 6. Inspect resource group properties

```bash
az group show --name rg-azure-certification-labs --query "{Name:name, Location:location, ProvisioningState:properties.provisioningState}" --output table
```

**Observed:**

- Name: `rg-azure-certification-labs`
- Location: `canadaeast`
- Provisioning state: `Succeeded`

## Cloud Shell observations

- Cloud Shell initialized successfully in Bash.
- The setup used the **No storage account required** option.
- The terminal indicated that the session was ephemeral, so files and system changes would not persist after the session.
- A warning indicated that the subscription was not registered to the `Microsoft.CloudShell` namespace and that future Cloud Shell access may be restricted if it remains unregistered.
- No namespace registration change was made during this lab.

## Key learning

- `az` is the Azure command-line interface.
- `--output table` formats command output as a readable table.
- `--query` uses JMESPath to select and shape returned data.
- `az group list` lists resource groups in the active subscription.
- `az resource list` can inspect resources within a specified resource group.
- `az group show` retrieves details for one resource group.
- Resource group location metadata is distinct from the deployment location of individual resources.

## Validation and safety

- All six CLI commands completed and returned the expected results.
- The certification resource group remained empty.
- The resource group's provisioning state was `Succeeded`.
- All commands were read-only.
- No credentials, access keys, or secrets are included in this document.
- Existing IT Infrastructure resource groups and resources were not intentionally changed.

## Evidence to capture

1. Cloud Shell Bash terminal showing successful initialization and the ephemeral-session notice.
2. Terminal showing `az version`, `az account show`, and `az group list` results.
3. Terminal showing the empty resource listing and the successful resource group details.

Before adding screenshots to the repository, review them and redact account identifiers, tenant IDs, subscription IDs, public IP addresses, and other sensitive information.

## Completion

Day 1 Cloud Shell and Azure CLI validation completed successfully. The certification resource group is present in Canada East, has a successful provisioning state, and contains zero resources.
