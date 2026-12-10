# Approval and Payment Status Management

## Confirmed Approval Structure

The solution has **three approval levels**. The approver identities, routing rules, conditions, and relationship between approvals, PDF generation, and ERP upload have not yet been specified. Payment status tracking remains a conceptual recommendation, not a confirmed feature.

## Conceptual Approval Flow

1. Determine whether a request requires approval.
2. Identify authorized reviewer(s) based on configured rules.
3. Capture approval, rejection, or request-for-information outcome.
4. Record the decision and update the request status.
5. Permit downstream payment processing only under the required controls.

## Example Status Model

`Draft` → `Submitted` → `Under review` → `Approved` → `Payment processing` → `Paid`

Alternative states: `Rejected`, `On hold`, `Failed`, `Cancelled`.

**This is a suggested status model, not an observed production workflow.**

## Safety and Controls

Approval is not proof of payment. Payment completion should be verified against the authoritative finance or banking system. Avoid implying that this platform executes payments unless confirmed.
