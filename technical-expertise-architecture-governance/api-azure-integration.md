# API Integration & Azure Services

## My Experience

My portfolio documents Azure Logic Apps orchestration for user provisioning and e-invoicing, Entra ID validation, Azure Table Storage configuration, and integrations involving Dynamics 365 F&O. The technical case studies include Microsoft Graph authorization, HTTP request payload correction, and credential-related connection recovery.

## Engineering Approach

1. Clarify the source of truth, integration contract, and expected response.
2. Distinguish authentication from authorization.
3. Validate JSON and other payload formats at system boundaries.
4. Use correlation references for cross-system traceability.
5. Design for duplicate prevention and partial failure recovery.
6. Protect credentials, tokens, and personal data.

## Recommended Practices (Not All Verified as Implemented)

- Use least-privilege service identities and approved secret storage.
- Apply bounded retries only for transient failures.
- Treat HTTP transport success separately from business acceptance.
- Version payload contracts and document breaking changes.
- Verify idempotency before retrying write operations.

## Portfolio Evidence

- [Automated User Provisioning & Security Role Assignment](../projects/automated-user-provisioning-security-roles/README.md)
- [E-Invoicing & Digital Signature Integration](../projects/e-invoicing-digital-signature-integration/README.md)
- [Microsoft Graph Authorization Failure](../technical-case-studies/digital-signature-authentication.md)
- [Released Product Alert HTTP Payload Correction](../technical-case-studies/released-product-alert.md)
- [Credential and Connection Recovery](../technical-case-studies/digital-signature-integration.md)

## Boundaries

No unverified Graph scopes, authentication flows, API endpoints, or gateway specifications are claimed.
