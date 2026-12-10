# Technical Implementation

## Confirmed Implementation Components

- A Microsoft Power App provides user input and action buttons.
- Updating information and clicking a button triggers an API call.
- There are three levels of approval.
- User-entered information is used to generate a PDF.
- The PDF is automatically uploaded to a SharePoint site.
- Information is also uploaded to Dynamics 365 Finance & Operations.

The precise sequencing, API endpoint, approval mechanism, and PDF-generation service are not yet confirmed. The conceptual workflow below is a recommended design pattern, not a verified runbook.

## Conceptual Workflow

1. Capture a payment request with a unique reference.
2. Validate the request, invoice references, and required supporting data.
3. Identify applicable review or approval steps.
4. Maintain a traceable record of the request and invoice.
5. Update request/payment status based on authorized events.
6. Provide visibility into pending, completed, rejected, and exception states.

## Design Principles

- Use stable request identifiers.
- Separate request approval from payment execution.
- Prevent duplicate invoice or request processing.
- Maintain a record of who changed status and when, subject to privacy controls.
- Reconcile status against the authoritative payment or ERP system.

## Not Yet Verified

Actual triggers, app UI, databases, connectors, workflow actions, and integrations. These are design recommendations, not production claims.
