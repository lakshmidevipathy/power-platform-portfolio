# Security & Governance

## My Experience

The user-provisioning project includes Microsoft Entra ID integration and role-based access assignment for Dynamics 365 F&O. Production support work includes investigating missing Microsoft Graph application permissions and expired integration credentials. These experiences are relevant to secure enterprise automation.

## Engineering Approach

1. Identify the system and identity authorized to perform each operation.
2. Apply least privilege to service identities and application roles.
3. Keep identity validation separate from business authorization.
4. Review sensitive data exposure in logs, documents, and API payloads.
5. Make role mappings and configuration changes traceable.
6. Document operational ownership and access review expectations.

## Governance Concepts to Apply Where Relevant

- Power Platform environment strategy and access controls
- Data Loss Prevention connector policies
- Managed identity and secret lifecycle management
- Dataverse role-based access controls
- Segregation of duties for approvals and financial workflows
- Monitoring, audit trails, and retention
- Centre of Excellence guidance and reusable standards

**Governance alignment is not equivalent to formal CoE ownership or proof that a policy was configured in a particular tenant.**

## Portfolio Evidence

- [Automated User Provisioning](../projects/automated-user-provisioning-security-roles/README.md)
- [Identity and Power Platform Governance](../projects/automated-user-provisioning-security-roles/identity-power-platform-governance.md)
- [Microsoft Graph Authorization Case](../technical-case-studies/digital-signature-authentication.md)
- [Digital Signature Credential Recovery](../technical-case-studies/digital-signature-integration.md)
