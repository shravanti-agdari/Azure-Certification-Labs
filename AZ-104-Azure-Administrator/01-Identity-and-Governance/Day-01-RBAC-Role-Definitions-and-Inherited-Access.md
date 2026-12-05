# Day 1 Lab: Azure RBAC Role Definitions and Inherited Access

**Certification alignment:** AZ-104 – Azure Administrator  
**Date completed:** December 5, 2026  
**Environment:** Azure Portal  
**Scope inspected:** `rg-azure-certification-labs`

## Objective

Inspect the resource group's role assignments and compare the built-in Owner, Contributor, and Reader role definitions without changing access permissions.

## Part 1: Inspect the resource group's role assignments

Opened **Access control (IAM) → Role assignments** on `rg-azure-certification-labs`.

The portal showed one role assignment for the signed-in user:

| Field | Observed value |
|---|---|
| Principal type | User |
| Role | Owner |
| Scope | Subscription (Inherited) |
| Condition | None |

### What inherited access means

The Owner assignment is inherited from the subscription scope. It was not created specifically at the resource-group scope. Azure RBAC assignments at a parent scope can be inherited by child scopes, including resource groups and resources within them.

Simplified hierarchy:

```text
Azure subscription
  └── rg-azure-certification-labs
        └── Resources in the resource group
```

An assignment at the subscription scope can flow down to the resource group and its resources, subject to Azure authorization controls.

## Part 2: Inspect built-in role definitions

Opened **Access control (IAM) → Roles** and inspected the built-in role definitions.

| Built-in role | Portal description / practical meaning |
|---|---|
| **Owner** | Grants full access to manage all resources, including the ability to assign roles in Azure RBAC. |
| **Contributor** | Grants full access to manage all resources, but does not allow assigning roles in Azure RBAC. |
| **Reader** | Allows viewing resources, but does not allow making changes. |

### Important distinction: role definition vs. role assignment

- **Role definition:** The collection of permissions that describes what a role can do.
- **Role assignment:** Connects a security principal (such as a user, group, or managed identity) to a role at a particular scope.

Example: Contributor is a role definition. Assigning Contributor to a user at a resource-group scope is a role assignment.

### Actions and DataActions

The role-definition details page exposes two permission categories:

- **Actions:** Management-plane operations on Azure resources, such as reading or changing resource configurations.
- **DataActions:** Data-plane operations on data held by supported Azure services.

The inspection was performed on the Permissions tab with **Actions** selected. No role definition was edited.

## Practical comparison

| Capability | Owner | Contributor | Reader |
|---|:---:|:---:|:---:|
| View resources | Yes | Yes | Yes |
| Create and manage resources | Yes | Yes | No |
| Delete resources | Yes | Yes | No |
| Assign Azure RBAC roles | Yes | No | No |

This is a high-level comparison of the built-in roles. Effective access can also depend on scope, deny assignments, conditions, and other Azure authorization controls.

## Knowledge check completed

| Scenario | Correct role |
|---|---|
| View resources without changing them | Reader |
| Manage resources without assigning access to others | Contributor |
| Manage resources and assign Azure RBAC roles | Owner |

**Result:** 3 out of 3 answers correct.

## Validation and changes

- Successfully inspected the resource-group Role assignments tab.
- Observed the inherited subscription-level Owner assignment.
- Opened and inspected the Owner, Contributor, and Reader role definitions.
- Did not add, remove, or modify any role assignments.
- Did not change any permissions or security settings.

**Status: Inspection completed successfully.**

## Security and least-privilege notes

- Use the least-privileged role that allows a person to complete their work.
- Contributor is generally more appropriate than Owner when a user needs resource management but not access management.
- Reader is appropriate for users who only need visibility.
- Owner grants broad permissions and should be assigned carefully.
- Never share passwords, access keys, tokens, or other credentials in screenshots or repository documentation.

## Evidence to capture

Save sanitized screenshots showing:

1. The resource-group Role assignments tab with the inherited scope visible.
2. The Owner role description and permissions page.
3. The Contributor role description.
4. The Reader role description.

Blur account identifiers and other sensitive details before publishing screenshots.

## Next step

Continue the AZ-104 identity and governance learning sequence with practical role-assignment exercises in a controlled scope. Any future permission changes must be reviewed before applying them.
