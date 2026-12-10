# Invoice and Document Management

## Confirmed Document Flow

The platform generates a PDF based on information entered in Power Apps and automatically uploads the PDF to a SharePoint site. The solution also uploads information into Dynamics 365 Finance & Operations. Exact document template, library structure, and PDF generation method are not yet confirmed.

## Objectives

Maintain a consistent relationship between payment requests, invoice records, and supporting documents.

## Recommended Data Relationships

- One payment request has a stable request ID.
- Each invoice has a stable source invoice reference.
- Supporting files are linked by reference rather than embedded in log messages.
- Status changes are recorded with a timestamp and reason where appropriate.

## Controls

- Validate file type and access permissions.
- Avoid unnecessary copies of sensitive invoice documents.
- Use consistent naming and retention policies.
- Prevent duplicate records using authoritative identifiers.

## To Confirm

Whether SharePoint, Dataverse, SQL, D365 F&O, or another system was used for invoice records and files.
