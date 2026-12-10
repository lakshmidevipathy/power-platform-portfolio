# Power Platform Solution Architecture

## My Experience

My portfolio includes a Power Apps payment request and invoice platform that initiates API actions, supports three approval levels, generates PDFs, uploads documents to SharePoint, and sends information to Dynamics 365 F&O. It also includes a project management application built with Power Apps, Dataverse, and Power Automate, with project planning, tasks, milestones, dashboards, and enterprise integrations.

## Engineering Approach

1. Identify user journeys, data ownership, and integration boundaries.
2. Separate user-interface responsibilities from automation and data storage.
3. Define stable identifiers and validation rules for business records.
4. Model lifecycle states and exception paths before implementation.
5. Document dependencies and operational ownership.

## Recommended Practices (Not All Verified as Implemented)

- Prefer reusable, well-scoped components and clear naming conventions.
- Keep connector credentials and environment configuration outside app logic.
- Use role-appropriate access and least-privilege data permissions.
- Avoid unnecessary duplicate data across Dataverse, SharePoint, and ERP systems.
- Plan for accessibility, maintainability, and supportability.

## Portfolio Evidence

- [Payment Request & Invoice Management Platform](../projects/payment-request-invoice-management/README.md)
- [End-to-End Project Management Application](../projects/end-to-end-project-management-application/README.md)
- [Azure DevOps to SharePoint Synchronization](../projects/azure-devops-sharepoint-sync/README.md)

## Boundaries

Exact Power Apps formulas, Dataverse schemas, connector types, and environment configurations have not been provided.
