# Azure Identity & Cloud Governance — Implementation

## 1. Environment Preparation

- Accessed Microsoft Azure Portal.
- Verified the Microsoft Entra tenant.
- Checked the active Azure subscription.
- Verified available permissions.

## 2. Microsoft Entra ID

- Created organizational test users.
- Created four department security groups.
- Organized users according to department.
- Verified group memberships.
- Inspected directory role assignments.
- Reviewed guest user functionality where supported.

## 3. Azure RBAC

- Created a test Resource Group.
- Inspected available Azure roles.
- Configured Reader access for the Finance security group.
- Reviewed role assignments and access scope.
- Verified permissions.

## 4. Management Groups

- Inspected the Azure Management Group hierarchy.
- Reviewed subscription organization.
- Explored management group creation where permissions allowed.

## 5. Azure Policy

- Inspected built-in Azure Policy definitions.
- Explored policy assignments.
- Reviewed required-tag governance.
- Checked compliance information where available.

## 6. Resource Locks

- Created a temporary Delete lock on the test Resource Group.
- Verified the lock configuration.
- Removed the temporary lock after verification.

## 7. Resource Tags

Configured the following Resource Group tags:

| Tag | Value |
|---|---|
| Department | IT |
| Environment | Development |
| Owner | Cloud-Admin |
| Project | Azure-Governance |
| CostCenter | IT-001 |

Verified the saved tag configuration.

## 8. Cost Management

- Opened Cost Management.
- Inspected Cost Analysis.
- Reviewed available subscription cost information.
- Explored monthly budget configuration and alert thresholds where supported.

## 9. Verification and Cleanup

- Reviewed identity configurations.
- Checked department group memberships.
- Reviewed Azure RBAC assignments.
- Inspected governance configurations.
- Verified temporary locks were removed.
- Reviewed resources for unexpected charges.

## 10. Evidence

Implementation evidence is stored in the `screenshots/` directory.

## 11. Implementation Notes

Actual implementation status, subscription limitations, permission restrictions and troubleshooting observations should be recorded accurately.

Only configurations successfully implemented and verified are considered completed.