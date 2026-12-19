# Enterprise Azure Identity & Cloud Governance Platform

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-blue)
![Identity](https://img.shields.io/badge/Identity-Microsoft%20Entra%20ID-purple)
![Governance](https://img.shields.io/badge/Governance-Azure%20Policy-green)
![Status](https://img.shields.io/badge/Project-Implemented-success)

## Project Overview

A practical enterprise-style Azure project demonstrating identity management, access control, cloud governance, resource protection and cost monitoring.

The project simulates an organization with four departments:

- Human Resources
- Information Technology
- Finance
- Operations

## Objectives

- Centralized identity management.
- Department-based security groups.
- Azure Role-Based Access Control (RBAC).
- Management Group hierarchy.
- Azure Policy governance.
- Resource protection using locks.
- Resource classification using tags.
- Cost monitoring and budget alerts.

## Azure Services

| Azure Service | Purpose |
|---|---|
| Microsoft Entra ID | Identity management |
| Azure RBAC | Access control |
| Management Groups | Subscription organization |
| Azure Policy | Governance and compliance |
| Resource Locks | Resource protection |
| Resource Tags | Resource classification |
| Cost Management | Spending visibility |

## Project Architecture

See [Architecture Documentation](documentation/architecture.md).

Architecture diagram: `architecture/architecture-diagram.png`

## Implementation Phases

1. Environment Preparation
2. Microsoft Entra ID
3. Azure RBAC
4. Management Groups
5. Azure Policy
6. Resource Locks
7. Resource Tags
8. Cost Management and Budgets
9. Final Review and Cleanup

## Repository Structure

```text
.
├── architecture/
├── documentation/
│   ├── project-overview.md
│   ├── architecture.md
│   ├── implementation.md
│   ├── security-decisions.md
│   └── lessons-learned.md
├── screenshots/
│   ├── 01-environment/
│   ├── 02-entra-id/
│   ├── 03-azure-rbac/
│   ├── 04-management-groups/
│   ├── 05-azure-policy/
│   ├── 06-resource-locks/
│   ├── 07-resource-tags/
│   └── 08-cost-management/
└── README.md
```

## Security Principles

- Least privilege access.
- Group-based permission management.
- Separation of identity and resource permissions.
- Governance through Azure Policy.
- Resource protection.
- Cost monitoring.

## Documentation

- [Project Overview](documentation/project-overview.md)
- [Architecture](documentation/architecture.md)
- [Implementation](documentation/implementation.md)
- [Security Decisions](documentation/security-decisions.md)
- [Lessons Learned](documentation/lessons-learned.md)

## Project Limitations

Some Azure capabilities depend on subscription type, permissions and licensing. Unsupported features are documented honestly.

## Future Improvements

- Terraform or Bicep automation.
- Infrastructure as Code.
- GitHub Actions CI/CD.
- Azure Landing Zones.
- Automated governance and monitoring.

## Disclaimer

This is an educational and portfolio project using a fictional organization and synthetic test identities.