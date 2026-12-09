# Power Automate Expressions & Data Processing

## AI-Powered Credit Limit Automation

This document demonstrates Power Automate expression patterns
relevant to intelligent document processing, financial validation,
and Dynamics 365 Finance & Operations integration.

All examples are illustrative and use generic action names.

---

## 1. Null and Empty Value Handling

### Scenario

AI Builder OCR may return missing or empty values when
processing financial documents.

### Expression

```text
coalesce(
    outputs('Extract_Document_Data')?['body/customerNumber'],
    ''
)
```

### Purpose

Provides a fallback when the extracted customer number is null.

For values that may also contain empty strings, an additional
empty-value check is required.

---

## 2. Customer Number Validation

### Scenario

Before processing a credit limit update, the workflow must
verify that a customer number has been extracted.

### Expression

```text
not(
    empty(
        outputs('Extract_Document_Data')?['body/customerNumber']
    )
)
```

### Purpose

Returns true when the customer number contains a value.

This validates the presence of the extracted value, not whether
the customer exists in D365 F&O.

---

## 3. Duplicate Detection

### Scenario

Prevent the same credit limit document from being processed
multiple times.

### Expression

```text
greater(
    length(body('Filter_Existing_Records')),
    0
)
```

### Purpose

Checks whether the filtered array contains existing records.

Returns true when one or more matching records are found.

The Filter Existing Records action must first compare an
appropriate unique business identifier.

---

## 4. Foreign Exchange Conversion

### Scenario

Convert a credit limit amount using an applicable exchange rate.

### Expression

```text
mul(
    float(outputs('Credit_Limit_Amount')),
    float(outputs('Exchange_Rate'))
)
```

### Purpose

Multiplies the credit limit amount by the exchange rate.

The direction of conversion and applicable exchange rate
must be established by the business rules.

Financial rounding and precision requirements must also
be validated before updating the ERP.

---

## 5. Credit Limit Comparison

### Scenario

Determine whether a proposed credit limit exceeds
the customer's existing credit limit.

### Expression

```text
greater(
    float(outputs('Proposed_Credit_Limit')),
    float(outputs('Existing_Credit_Limit'))
)
```

### Purpose

Returns true when the proposed credit limit is greater
than the existing credit limit.

This is an illustrative comparison, not an approval rule.

---

## 6. JSON Property Extraction

### Scenario

Retrieve a customer account number from a parsed JSON response.

### Expression

```text
body('Parse_JSON')?['customerAccount']
```

### Purpose

Accesses the customerAccount property from a parsed JSON object.

The property name must match the actual response schema.

---

## 7. Validate an ERP Response

### Scenario

Check whether an HTTP-based ERP update returned
a successful response.

### Expression

```text
and(
    greaterOrEquals(outputs('Update_Credit_Limit')?['statusCode'], 200),
    less(outputs('Update_Credit_Limit')?['statusCode'], 300)
)
```

### Purpose

Checks whether the returned HTTP status code is in the
2xx success range.

In production, failed HTTP actions should also be handled
using configured Run After conditions or Scopes.

---

## 8. Generate a Processing Timestamp

### Scenario

Record when a document was processed.

### Expression

```text
utcNow()
```

### Purpose

Generates the current UTC timestamp.

This can support processing history, audit records,
and operational troubleshooting.

---

## 9. Exception Handling

### Scenario

Capture the execution results of actions inside
a Power Automate Scope.

### Expression

```text
result('Try_Scope')
```

### Purpose

Returns execution results for the actions within the
specified Scope.

The returned array can be inspected to identify failed
actions and relevant error details.

---

## Technical Considerations

When implementing these patterns in production:

1. Validate OCR output before converting data types.
2. Handle missing, null, and empty values.
3. Use appropriate identifiers for duplicate detection.
4. Validate currency conversion rules and decimal precision.
5. Prevent unauthorized or invalid ERP updates.
6. Implement structured exception handling.
7. Maintain processing history for auditability.
8. Monitor failed 
