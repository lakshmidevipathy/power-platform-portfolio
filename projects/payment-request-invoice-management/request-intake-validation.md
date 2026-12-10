# Payment Request Intake and Validation

## Confirmed User Interaction

Users enter or update request information directly in Microsoft Power Apps and initiate actions using app buttons. Those actions trigger an API call. Exact field names, formulas, and validation rules have not been provided.

## Potential Input Fields

| Field | Purpose |
|---|---|
| Request ID | Unique request correlation |
| Requestor | Responsible requester |
| Invoice reference | Link to source invoice |
| Supplier reference | Payee identity correlation |
| Amount and currency | Requested payment value |
| Due date | Timing context |
| Supporting document reference | Evidence location |

**Illustrative fields only.**

## Validation Recommendations

1. Require essential values and validate data types.
2. Verify invoice identity and amount consistency.
3. Check for duplicate request/invoice combinations.
4. Protect sensitive payment and supplier data.
5. Route exceptions for review rather than guessing missing values.

## Open Questions

Who submits requests, what UI is used, and which source system owns invoice data?
