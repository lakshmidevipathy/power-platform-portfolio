# Security and Governance

## Confirmed Technology Context

The platform handles payment request and invoice information through Power Apps, APIs, SharePoint, and D365 F&O, with three approval levels. Appropriate access control and separation of duties are important recommendations, but specific security policies have not been provided.

## Governance Principles

- Apply least-privilege access to request, invoice, and approval records.
- Segregate request creation, approval, and payment execution where required.
- Protect supplier and banking information.
- Keep an auditable history of approvals and status changes.
- Review access and retention rules with finance/security owners.
- Use controlled configuration and release processes.

## Platform Considerations

If implemented on Power Platform, environment strategy, connector DLP, connection references, and solution packaging may be relevant. Their use in this project is **not confirmed**.

## Boundary

This documentation does not assert financial, tax, privacy, or audit compliance certification.
