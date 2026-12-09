# JSON Data Transformation and Validation

## Purchase Order Creation Automation

### 1. Overview

Power Automate processes structured
procurement data and prepares information
for Dynamics 365 F&O integration.

The implementation involves:

- Data cleansing
- Field mapping
- JSON processing
- Type conversion
- Validation
- Duplicate detection

---

### 2. Source Data Validation

Excel records may contain missing
or incorrectly formatted values.

Relevant checks include:

1. Missing mandatory fields.
2. Empty strings.
3. Null values.
4. Invalid numerical values.
5. Duplicate source records.

---

### 3. Null Handling

Illustrative Power Automate expression:

```text
coalesce(
    item()?['ItemNumber'],
    ''
)
```

This provides a fallback for null values.

It does not replace an existing empty string.

---

### 4. Empty Value Validation

```text
empty(
    item()?['ItemNumber']
)
```

Returns true when the value is empty
or null.

Whitespace-only strings require
additional validation.

---

### 5. Decimal Conversion

```text
float(
    item()?['UnitPrice']
)
```

Converts a compatible value to a number.

The source value must be validated
before conversion.

For financial calculations, decimal
precision and rounding requirements
must be considered.

---

### 6. Integer Conversion

```text
int(
    item()?['LineNumber']
)
```

Converts a compatible value to an integer.

The expression may fail when the
source value is invalid or missing.

---

### 7. Duplicate Detection

Illustrative expression:

```text
greater(
    length(body('Filter_Existing_Records')),
    0
)
```

Returns true when matching records exist.

The Filter Array action must use
an appropriate business identifier.

---

### 8. JSON Property Access

```text
body('Parse_JSON')?['PurchaseOrderNumber']
```

Retrieves the specified property
from a parsed JSON object.

The property must match the
actual response structure.

---

### 9. Field Mapping

An illustrative mapping table:

| Source Field | Target Concept |
|---|---|
| Item Number | ERP item reference |
| Quantity | Purchase quantity |
| Unit Price | Purchase unit price |
| Line Number | Purchase Order line reference |
| Purchase Order Number | Header association |

Actual field names and entity properties
must be verified against D365 F&O metadata.

---

### 10. Data Quality Principles

1. Validate mandatory information.
2. Use explicit type conversions.
3. Handle null and empty values.
4. Avoid unsupported assumptions.
5. Validate ERP entity requirements.
6. Prevent duplicate processing.
7. Record transformation failures.

---

### Confidentiality

All examples are illustrative.

Actual production payloads,
business mappings, supplier information,
and proprietary validation rules
are excluded.
