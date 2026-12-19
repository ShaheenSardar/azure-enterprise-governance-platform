# Enterprise Azure Identity & Cloud Governance Architecture

## 1. Architecture Overview

This architecture demonstrates how Microsoft Azure services work together to provide centralized identity management, access control, resource governance, security and cost monitoring.

## 2. Architecture Components

### Microsoft Entra ID
- Manages organizational users.
- Organizes users into department security groups.
- Provides centralized identity management.

### Azure Subscription
- Provides the main boundary for Azure resources and billing.
- Contains resource groups and deployed resources.

### Azure Management Groups
- Organize subscriptions into a hierarchy.
- Support centralized governance when configured and permitted.

### Azure RBAC
- Controls who can access Azure resources.
- Uses role assignments such as Reader.
- Supports group-based access management.

### Azure Policy
- Evaluates resource configurations against organizational rules.
- Supports governance and compliance monitoring.

### Resource Groups
- Organize related Azure resources.
- Provide a scope for access control, policies and resource management.

### Resource Locks
- Help prevent accidental resource deletion or modification.

### Resource Tags
- Classify resources by department, environment, owner, project and cost center.

### Cost Management
- Provides spending visibility.
- Supports budget monitoring and spending alerts.

## 3. Architecture Diagram

The architecture follows these relationships:

```text
       Microsoft Entra ID
               |
        Users and Groups
               |
         Azure RBAC
               |
       Azure Subscription
               |
       Management Groups
               |
         Resource Groups
               |
         Azure Resources
               |
       -------------------
       |        |        |
     Policy   Locks    Tags
               |
        Cost Management
```

Note: Azure RBAC and Azure Policy can apply at different supported scopes. Management Groups organize subscriptions, while Entra ID manages identities separately.

## 4. Security Architecture

The implementation follows these principles:

- Least privilege access.
- Department-based security groups.
- Controlled Azure resource permissions.
- Governance through Azure Policy.
- Protection using Resource Locks.
- Monitoring and cost visibility.

## 5. Architecture Objective

The objective is to demonstrate how enterprise organizations can manage identities, permissions, cloud resources and governance through Microsoft Azure.

## 6. Architecture Diagram Location

The exported architecture diagram is stored in:

`architecture/architecture-diagram.png`