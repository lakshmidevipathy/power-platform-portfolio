# Purchase Order Approval: Attachment Processing Failure

**Category:** Document integration troubleshooting  
**Role:** Automation Specialist / Production Support Engineer

## Technical Challenge

An Azure Logic Apps purchase-order approval workflow failed whenever a purchase-order header contained an attachment. File content could not be passed successfully to downstream actions.

## Technologies

- Azure Logic Apps
- SharePoint document management
- File-content actions
- Compose actions
- Base64 encoding
- Purchase-order approval integration

## My Responsibilities

1. Investigated failed approval runs and attachment-processing steps.
2. Reviewed file-content retrieval and downstream transmission logic.
3. Identified an incompatible direct content-handling pattern.
4. Changed the transformation path to use a string representation and Base64 encoding through Compose.
5. Tested attachment scenarios and documented the remediation.

## Root Cause

The workflow attempted to retrieve and transmit file content directly in a form that downstream processing did not handle correctly.

## Technical Resolution

Reworked the file-content path to obtain the content as a string, apply the required Base64 transformation using a Compose action, and pass the encoded result to the receiving step.

### Illustrative processing sequence

```text
Attachment content -> String representation -> Base64 transformation -> Downstream action
```

*Illustrative only. Exact conversion functions depend on the content type returned by the connector; avoid double-encoding already Base64-encoded content.*

## Outcome and Value

Approval processing for purchase orders with attachments was restored, improving document-handling reliability.

## Key Learning

Binary files and encoded strings have different downstream expectations. Validate content type and encoding at every integration boundary.

## Confidentiality

No purchase-order records, attachments, file URLs, or internal action configurations are included.
