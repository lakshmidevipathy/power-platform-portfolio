# Purchase Order Creation Automation

## Project Overview

Designed and developed an enterprise automation solution
integrating Microsoft Power Automate, SharePoint Online,
Excel, and Dynamics 365 Finance & Operations.

The solution automates Purchase Order creation,
including Purchase Order Headers and Lines,
through D365 F&O integration.

## Solution Architecture

![Purchase Order Creation Automation Architecture](./purchase-order-architecture.png)

*Conceptual architecture illustrating SharePoint and Excel integration, Power Automate orchestration, data validation, D365 F&O Purchase Order creation, and automated Excel updates.*

---


## Business Problem

Manual Purchase Order creation involves repetitive
data entry, validation, and coordination between
source documents and enterprise ERP systems.

The process requires:

1. Extracting procurement information.
2. Validating mandatory fields.
3. Mapping source data to ERP fields.
4. Creating Purchase Order Headers.
5. Creating Purchase Order Lines.
6. Recording generated Purchase Order numbers.
7. Preventing duplicate processing.

## Solution

Developed an automated workflow that:

1. Retrieves structured procurement data from Excel.
2. Processes source files stored in SharePoint.
3. Validates and transforms incoming information.
4. Performs duplicate detection.
5. Creates Purchase Order Headers in D365 F&O.
6. Creates associated Purchase Order Lines.
7. Retrieves generated Purchase Order numbers.
8. Updates source Excel records.
9. Supports exception handling and monitoring.

## Solution Architecture

./purchase-order-architecture.png

*Conceptual architecture illustrating Excel processing,
Power Automate orchestration, D365 F&O integration,
and Purchase Order creation.*

## Technologies Used

- Microsoft Power Automate
- Dynamics 365 Finance & Operations
- D365 F&O OData APIs
- SharePoint Online
- Microsoft Excel
- JSON
- REST API Integration

## Key Technical Capabilities

### ERP Integration

Automated Purchase Order Header and Line creation
using D365 F&O integration.

### Data Transformation

Implemented data cleansing, field mapping,
and transformation between Excel and ERP structures.

### Duplicate Prevention

Implemented validation mechanisms to reduce
unintended duplicate Purchase Order processing.

### Excel Integration

Automatically updated source Excel records
with generated Purchase Order numbers.

### Operational Reliability

Supported validation, exception handling,
and production troubleshooting.

## My Responsibilities

1. Requirements analysis.
2. Solution design.
3. Power Automate development.
4. Excel and SharePoint integration.
5. D365 F&O API integration.
6. Data mapping and transformation.
7. Integration testing.
8. UAT coordination.
9. Production deployment.
10. Operational support.

## Business Outcome

The automation reduced manual ERP data entry
and improved procurement processing efficiency.

It also improved data consistency and
traceability between source records and D365 F&O.

## Governance and ALM

The project demonstrates governance-related
engineering practices including:

- Data validation
- Duplicate prevention
- Controlled releases
- Integration testing
- UAT
- Production monitoring
- Technical documentation

These practices support Power Platform
Centre of Excellence objectives.

Formal tenant-wide CoE ownership is not claimed.

## Technical Documentation

1. ./technical-implementation.md
2. ./d365-odata-integration.md
3. ./json-data-transformation.md
4. ./excel-sharepoint-integration.md
5. ./error-handling-monitoring.md
6. ./alm-deployment.md
7. ./power-platform-governance.md
8. ./business-impact.md

## Confidentiality

This repository contains a sanitized technical
overview of the solution.

Production credentials, internal endpoints,
supplier information, financial records,
and proprietary configurations are excluded.

## Technologies Used

- Microsoft Power Automate
- Azure Logic Apps
- Microsoft Power BI
- SharePoint Online
- Microsoft 365
- Digital Signature Integration
- REST APIs
- JSON
- HTTP Connectors

---

## Technical Documentation

1. [Technical Implementation](./technical-implementation.md)
2. [Document Generation](./power-bi-pdf-generation.md)
3. [Document Management](./sharepoint-document-management.md)
4. [Approval Digital Signature](./approval-digital-signature.md)
5. [Error Handling Monitoring](./error-handling-monitoring.md)
6. [ALM Deployment](./alm-deployment.md)
