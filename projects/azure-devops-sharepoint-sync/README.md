# Azure DevOps to SharePoint Synchronization

## Project Overview

Developed an automated integration between Azure DevOps
and SharePoint Online using Microsoft Power Automate.

The solution synchronizes selected Azure DevOps work item
information into SharePoint to support centralized project
tracking and reporting.

## Solution Architecture

![Azure DevOps to SharePoint Synchronization Architecture](./azure-devops-sharepoint-architecture.png)

*Conceptual architecture illustrating scheduled Power Automate execution, Azure DevOps REST API integration, JSON transformation, duplicate detection, and SharePoint record creation and updates.*

---

## Business Problem

Project information maintained in Azure DevOps may also
be required in SharePoint for operational visibility.

Manual updates across systems introduce repetitive work,
potential inconsistencies, and administrative overhead.

## Solution

Developed a synchronization workflow that:

1. Executes on a scheduled basis.
2. Retrieves work item information from Azure DevOps.
3. Extracts and transforms relevant fields.
4. Identifies corresponding SharePoint records.
5. Creates records when they do not exist.
6. Updates existing records when required.
7. Prevents unnecessary duplicate creation.
8. Supports centralized project reporting.

## Solution Architecture

./azure-devops-sharepoint-architecture.png

*Conceptual architecture showing scheduled synchronization,
Azure DevOps data retrieval, transformation, and SharePoint updates.*

## Technologies Used

- Microsoft Power Automate
- Azure DevOps
- Azure DevOps REST APIs
- SharePoint Online
- JSON
- REST API Integration
- Microsoft 365

## Key Technical Features

### Scheduled Synchronization

Automated retrieval and processing of work item information.

### API Integration

Integration with Azure DevOps for work item retrieval.

### Data Transformation

Mapping of source work item information to SharePoint fields.

### Duplicate Prevention

Checking existing SharePoint records before creating new entries.

### SharePoint Integration

Automated record creation and updates.

## My Responsibilities

1. Solution design.
2. Power Automate workflow development.
3. Azure DevOps integration.
4. SharePoint integration.
5. Data mapping and transformation.
6. Duplicate prevention.
7. Testing and validation.
8. Troubleshooting and support.

## Business Outcome

The solution reduces manual synchronization activities
and supports consistent project information across systems.

It improves accessibility and visibility of project data
through SharePoint.

## Governance Alignment

The solution demonstrates governance-related practices
including data consistency, duplicate prevention,
controlled synchronization, and maintainable integration design.

These practices align with broader Power Platform
Centre of Excellence objectives.

Formal CoE ownership is not claimed.


## Confidentiality

This repository contains a sanitized technical overview.

Production credentials, organization identifiers,
internal endpoints, proprietary work item data,
and confidential configurations are excluded.

---

## Technologies Used

- Microsoft Power Automate
- Azure DevOps
- Azure DevOps REST APIs
- SharePoint Online
- Microsoft 365
- JSON Data Transformation
- REST API Integration
- Power Automate Expressions
- OData Filtering

---

## Technical Documentation

1. [Technical Implementation](./technical-implementation.md)
2. [Azure DevOps API Integration](./azure-devops-api-integration.md)
3. [SharePoint Data Synchronization](./sharepoint-data-synchronization.md)
4. [JSON Data Transformation](./json-data-transformation.md)
5. [Error Handling and Monitoring](./error-handling-monitoring.md)
6. [ALM and Deployment](./alm-deployment.md)
7. [Power Platform Governance](./power-platform-governance.md)
8. [Business Impact](./business-impact.md)

---

