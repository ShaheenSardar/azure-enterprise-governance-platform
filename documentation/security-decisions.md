# Security Decisions — Azure Identity & Cloud Governance

## 1. Overview

This document describes the security principles and decisions followed during the Azure governance project.

## 2. Least Privilege Access

- Assign only the permissions required for each department.
- Avoid unnecessary Owner permissions.
- Prefer Reader access when write permissions are not required.

## 3. Group-Based Access Management

- Organize employees into department security groups.
- Assign Azure permissions to groups instead of individual users wherever practical.
- Review group memberships regularly.

## 4. Identity and Access Separation

- Use Microsoft Entra ID for identity management.
- Use Azure RBAC for Azure resource authorization.
- Avoid confusing directory roles with Azure resource roles.

## 5. Resource Protection

- Use Delete locks to reduce accidental deletion risks.
- Remove temporary locks after testing.
- Maintain appropriate backups for important resources.

## 6. Azure Policy Governance

- Inspect policy definitions before assignment.
- Apply policies at the appropriate scope.
- Review compliance results.
- Document unsupported governance features.

## 7. Resource Classification

Use consistent resource tags:

- Department
- Environment
- Owner
- Project
- CostCenter

## 8. Cost Management

- Monitor Azure expenditure.
- Configure budget alerts where supported.
- Review unexpected resource charges.
- Remember that budgets do not automatically stop spending.

## 9. Security Limitations

Some advanced security features depend on subscription permissions and licensing. These limitations must be documented honestly.

## 10. Conclusion

The project demonstrates fundamental enterprise security practices through identity management, least privilege, access governance, resource protection and cost monitoring.