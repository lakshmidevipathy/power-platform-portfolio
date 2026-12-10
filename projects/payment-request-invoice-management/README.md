# Payment Request & Invoice Management Platform

## Project Overview

A Power Apps-based payment request and invoice management platform where users enter or update information and initiate actions through buttons. The app triggers an API call, supports three approval levels, generates PDF documents, automatically uploads PDFs to a SharePoint site, and uploads information into Dynamics 365 Finance & Operations.

## Business Challenge

Payment requests and invoice documents may require coordinated intake, validation, review, tracking, and reporting. Fragmented processes can make it difficult to understand request status and supporting evidence.

## Confirmed Solution Features

1. Users enter and update payment-request and invoice information in a Power App.
2. Buttons in the app initiate an API call.
3. The solution includes three levels of approval.
4. A PDF is generated from the supplied information.
5. The generated PDF is automatically uploaded to a SharePoint site.
6. Information is also uploaded into Dynamics 365 Finance & Operations.

The exact order of API calls, approvals, PDF generation, and ERP upload is not yet confirmed.

## Solution Architecture

![Conceptual payment request and invoice management architecture](./payment-request-architecture.png)

*Conceptual architecture based on confirmed components; exact workflow sequence, API implementation, and PDF-generation mechanism remain to be verified.*

## Technologies Used

- Microsoft Power Apps
- API integration (specific connector and endpoint not yet provided)
- SharePoint Online for generated PDF storage
- Microsoft Dynamics 365 Finance & Operations
- PDF document generation (mechanism not yet provided)
- Three-level approval workflow (implementation mechanism not yet provided)

## Technical Documentation

1. [Technical implementation](./technical-implementation.md)
2. [Request intake and validation](./request-intake-validation.md)
3. [Invoice data and document management](./invoice-document-management.md)
4. [Approvals and payment status](./approval-payment-status.md)
5. [Error handling and monitoring](./error-handling-monitoring.md)
6. [ALM and deployment](./alm-deployment.md)
7. [Security and governance](./security-governance.md)
8. [Business impact](./business-impact.md)

## Confidentiality

This repository excludes real payment instructions, bank details, invoice records, personal information, credentials, and internal URLs.

