# Azure RBAC Administration, Scope Inheritance and Custom Roles

**Certification alignment:** AZ-104 – Azure Administrator  
**Date completed:** December 18, 2026  
**Environment:** Microsoft Azure Portal  
**Subscription:** Azure subscription 1  
**Resource group inspected:** `rg-azure-certification-labs`  
**Activity type:** Read-only inspection and conceptual study

## Objective

Understand how Azure role-based access control (RBAC) determines who can perform which actions at which scope. Inspect role assignments, built-in role definitions, JSON permissions, inherited access, custom-role availability, and deny assignments without changing the environment.

## 1. RBAC model

Azure RBAC role assignment connects three elements:

- **Security principal:** the identity receiving access, such as a user, group, service principal, or managed identity.
- **Role definition:** the set of permissions.
- **Scope:** where those permissions apply.

A role assignment grants the selected role to the principal at the selected scope.

## 2. Built-in roles inspected

| Role | Practical meaning |
|---|---|
| **Owner** | Manage resources and assign Azure RBAC roles within the assigned scope. |
| **Contributor** | Manage resources but cannot generally assign Azure RBAC roles. |
| **Reader** | View resources without making changes. |

The Owner role definition was opened and inspected in the Azure portal.

### Role definition JSON

The Owner role JSON showed an `Actions` wildcard (`*`) and empty `NotActions`, `DataActions`, and `NotDataActions` arrays in the displayed definition.

- **Actions:** management-plane operations.
- **NotActions:** exclusions from the role's Actions set; not a standalone deny assignment.
- **DataActions:** data-plane operations on supported service data.
- **NotDataActions:** exclusions from DataActions.

The Actions wildcard does not mean that every data-plane permission is automatically granted. Actions and DataActions are separate permission categories.

## 3. Scope hierarchy and inheritance

Azure RBAC scopes, from broadest to narrowest:

1. Management group
2. Subscription
3. Resource group
4. Individual resource

An applicable role assignment at a parent scope can be inherited by descendant scopes.

### Practical observation

On `rg-azure-certification-labs → Access control (IAM) → Role assignments`, the portal displayed the signed-in user with:

| Field | Observed result |
|---|---|
| Principal type | User |
| Role | Owner |
| Scope | Subscription (Inherited) |
| Condition | None |

This confirmed that the Owner assignment visible at the resource-group scope originated at subscription scope. No separate resource-group Owner assignment was created during the exercise.

## 4. Custom roles

A custom role is an organisation-defined role used when built-in roles do not provide the required permission granularity.

Example requirement: allow a support operator to read, start, and restart virtual machines without granting broad resource-management permissions.

A custom role definition can include:
- Name and description
- Actions and NotActions
- DataActions and NotDataActions
- AssignableScopes

**AssignableScopes** specifies where the custom role definition is available for assignment. It does not itself assign the role to a user.

### Practical observation

On the subscription IAM **Roles** tab, the **Custom role** filter returned **No results** for the selected subscription scope. This observation applies to the current view and scope; it does not establish that no custom roles exist anywhere else in the tenant.

No custom role was created.

## 5. Deny assignments

Deny assignments block specified actions for applicable principals and scopes, even where a role assignment would otherwise grant access, subject to Azure's authorization evaluation rules.

### Practical observation

The **Deny assignments** tab for the inspected resource group displayed **No results to display**. This is a scope-specific observation, not a claim that no deny assignments exist anywhere in the tenant.

No deny assignment was created or changed.

## 6. Related concepts studied

### Least privilege
Grant only the permissions required for a person's work. Prefer Reader for visibility, Contributor for resource management without role assignment, and a narrowly scoped custom role when built-in roles are too broad.

### Role assignment conditions
Conditions add restrictions to supported role assignments and operations. They are not supported for every role or operation.

### Privileged Identity Management (PIM)
PIM supports eligible, just-in-time privileged access. An eligible role can be activated when needed, subject to configured controls. PIM was studied conceptually; no PIM settings were changed.

### Azure Resource Manager (ARM)
Azure Resource Manager is Azure's management layer. ARM templates are JSON-based infrastructure definitions. ARM and JSON were discussed as supporting concepts; no template deployment was performed in this lab.

## 7. Practical evidence

The accompanying evidence PDF contains sanitized screenshots documenting:

1. Subscription overview and IAM entry point.
2. Subscription IAM overview and current role assignment.
3. Built-in role catalogue.
4. Owner role permissions and JSON definition.
5. Resource-group IAM showing inherited subscription Owner access.
6. Custom-role filter and no-results view.
7. Deny-assignments no-results view.

Evidence file: `Lab-Evidence/AZ104_Day14_Azure_RBAC_Evidence.pdf`

## 8. Validation and change control

- Inspected subscription IAM and the current Owner assignment.
- Inspected the Owner role definition and JSON.
- Confirmed subscription-level Owner inheritance at the selected resource group.
- Filtered custom roles at the subscription scope; no results were displayed.
- Inspected deny assignments at the selected resource-group scope; no results were displayed.
- Did not create, modify, or delete Azure resources.
- Did not create, modify, or remove role assignments, custom roles, or deny assignments.
- Did not deploy an ARM template or change PIM settings.

**Status: Read-only practical inspection completed.**

## 9. Key AZ-104 revision points

- Role assignment = principal + role definition + scope.
- Parent-scope assignments can be inherited by child scopes.
- Contributor manages resources but does not generally assign RBAC roles.
- Owner can manage resources and assign roles.
- Reader provides read-only resource access.
- Actions are management-plane permissions; DataActions are data-plane permissions.
- NotActions is not a deny assignment.
- Custom role AssignableScopes controls where the role is available.
- Deny assignments can block otherwise granted operations.
- Apply least privilege and use PIM for just-in-time privileged access where appropriate.
