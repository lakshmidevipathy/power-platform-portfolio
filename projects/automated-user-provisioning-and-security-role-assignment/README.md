# Automated User Provisioning & Security Role Assignment

## Project Overview

Automated user validation, provisioning, and security-role assignment for Microsoft Dynamics 365 Finance & Operations (F&O), orchestrated with Azure Logic Apps and integrated with Microsoft Entra ID. Azure Table Storage supports configuration-driven processing.

> **Portfolio note:** This is a sanitized conceptual overview based on the technologies and capabilities provided. Exact triggers, APIs, approvals, role mappings, and production configurations have not been verified.

## Business Problem

Manual user onboarding and security-role administration can require repetitive identity checks, application-user validation, and role assignment. Inconsistent execution may increase delays and access-management risks.

## Solution

The integration coordinates identity validation, F&O user lookup, creation where required, and role assignment. Configuration stored in Azure Table Storage can support maintainable mappings and decision logic.

## Solution Architecture

![Conceptual automated user provisioning and security role assignment architecture](./user-provisioning-architecture.png)

*Conceptual architecture, not a verified production flow. The approval and logging stages are recommended controls to validate against the actual implementation.*

## Technologies Used

- Azure Logic Apps
- Microsoft Entra ID
- Microsoft Dynamics 365 Finance & Operations
- Azure Table Storage
- Azure integration and identity services
- Role-based access control (RBAC) principles

## Key Technical Features

1. Orchestration of provisioning steps with Azure Logic Apps.
2. Identity validation using Microsoft Entra ID.
3. Configuration-driven processing using Azure Table Storage.
4. Validation of existing F&O users before creation.
5. Assignment of application security roles.

## Implementation Scope

The documented solution highlights orchestration, identity integration, configuration, user validation/creation, and role assignment. Specific APIs, connectors, schedules, approval chains, and deployment methods are not asserted without supporting evidence.

## Business Value

The approach reduces repetitive administrative processing, encourages consistent access provisioning, and supports maintainable security-role assignment. Quantified outcomes have not been provided.

## Technical Documentation

1. [Technical implementation](./technical-implementation.md)
2. [Entra ID integration](./entra-id-integration.md)
3. [Azure Table Storage configuration](./azure-table-storage-configuration.md)
4. [F&O user provisioning and security roles](./fo-user-provisioning-security-roles.md)
5. [Error handling and monitoring](./error-handling-monitoring.md)
6. [ALM and deployment](./alm-deployment.md)
7. [Identity and Power Platform governance](./identity-power-platform-governance.md)
8. [Business impact](./business-impact.md)

## Confidentiality

No tenant IDs, environment URLs, credentials, production user details, role identifiers, or internal configuration values are included.
