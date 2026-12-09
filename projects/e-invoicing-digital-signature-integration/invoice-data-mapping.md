# Invoice Data Mapping and Validation

## Purpose

Transform invoice data from the source ERP into the format required by the destination e-invoicing interface.

## Illustrative Field Mapping

| ERP concept | Destination concept |
|---|---|
| Invoice number | Document identifier |
| Issue date | Invoice issue date |
| Seller identity | Supplier party |
| Buyer identity | Customer party |
| Currency | Document currency |
| Line items | Invoice lines |
| Tax amounts | Tax breakdown |
| Total amount | Payable total |

These are generic concepts, not production field names.

## Validation Practices

1. Check required values and supported data types.
2. Validate arithmetic consistency between lines, taxes, and totals.
3. Check identifier formats against the applicable specification.
4. Normalize dates, currencies, and decimal precision.
5. Preserve original values for traceability.
6. Validate the final serialized payload before signing.

## Open Questions

Which jurisdiction, XML/JSON schema, document types, credit notes, and tax rules apply?
