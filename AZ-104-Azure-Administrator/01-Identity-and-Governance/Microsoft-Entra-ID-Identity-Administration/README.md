# Microsoft Entra ID – Users, Groups, Guests and Licences

## Overview
Completed the Day 13 AZ-104 learning module on Microsoft Entra ID identity administration, including theory, portal inspection and exam revision.

## Objectives covered
- Inspect Entra users and user properties, including UPN, Object ID, user type, account status and Usage Location.
- Distinguish Member and Guest identities.
- Compare Security groups and Microsoft 365 groups.
- Compare Assigned and Dynamic membership.
- Interpret dynamic membership rules using `-eq`, `-ne`, `-and` and `-or`.
- Inspect licence assignments and understand Usage Location prerequisites.
- Review external collaboration, guest invitation and domain restriction settings.
- Understand Self-Service Password Reset (SSPR) and password writeback.

## Practical environment and observations
Read-only inspection was performed in the existing Microsoft Entra tenant on 14 December 2026.

Observed portal state:
- Tenant overview displayed one user and one group.
- The inspected user was shown as a Member and the account was enabled.
- Usage Location was shown as Canada.
- The user Licences page displayed no licence assignments.
- The inspected group, `SG-Azure-Lab-Users`, was a cloud-source Security group with Assigned membership.
- The group overview displayed one direct user member and zero group members.
- External collaboration settings showed limited guest directory access.
- Guest invitations were permitted for anyone in the organisation, including guests and non-administrators.
- Guest self-service sign-up was disabled.
- External users were allowed to leave the organisation.
- Collaboration restrictions allowed invitations to any domain.

These are observations from the captured portal screens, not recommended production settings.

## Key administration concepts
### User identities
A UPN is commonly used as the sign-in name. The Object ID is the stable unique identifier for the directory object. User type and UPN are separate properties; do not infer Guest status from an identifier format alone.

### Groups
Security groups are commonly used to organise identities for access management. Azure RBAC roles can be assigned to groups at supported scopes. Group membership alone does not grant Azure resource permissions.

Assigned membership is manually maintained. Dynamic membership is evaluated using directory attributes and requires an appropriate qualifying licence.

### External collaboration
Guest access restrictions govern what guests can see in the directory. Guest invitation settings govern who may invite guests. Collaboration restrictions govern which external domains may receive invitations. These are distinct controls.

### Password management
SSPR lets users reset their own passwords after configured identity verification. Password writeback is a separate hybrid capability that can write supported cloud-initiated password resets back to on-premises Active Directory when configured and appropriately licensed.

## Validation and safety
- All portal activities for this lab were read-only.
- No users, groups, licences, invitations or tenant settings were created, changed or deleted.
- No Azure resources were deployed.
- Tenant identifiers, object identifiers, account names and other personal details must remain redacted in public evidence.

## Evidence
Upload the single redacted evidence PDF to:

[AZ104_Day13_Microsoft_Entra_ID_Evidence.pdf](../../../../Lab-Evidence/AZ104_Day13_Microsoft_Entra_ID_Evidence.pdf)

The PDF contains the nine screenshots captured during the Day 13 portal inspection, with identifying fields masked.

## Certification revision
Reviewed 25 AZ-104-style questions covering user properties, groups, dynamic membership, licensing, guest access, collaboration restrictions, SSPR and password writeback.

## Outcome
Day 13 completed. Next topic: **Day 14 – Azure RBAC, Roles, Assignments and Scopes**.

## References
- [Microsoft AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/)
