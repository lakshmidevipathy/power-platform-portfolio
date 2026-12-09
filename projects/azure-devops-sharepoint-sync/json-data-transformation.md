# JSON Data Transformation

## Azure DevOps to SharePoint Synchronization

### 1. Overview

The integration processes structured
Azure DevOps work item information
and maps selected fields to SharePoint.

---

### 2. JSON Processing

Relevant activities include:

1. Parse API responses.
2. Extract required properties.
3. Handle missing values.
4. Transform field values.
5. Prepare SharePoint records.

---

### 3. Work Item Identifier

Illustrative expression:

```text
body('Parse_JSON')?['id']
```

Retrieves the work item identifier
from the parsed object.

---

### 4. Work Item Title

```text
body('Parse_JSON')?['fields']?['System.Title']
```

Retrieves the title from the
illustrative Azure DevOps structure.

---

### 5. Null Handling

```text
coalesce(
    body('Parse_JSON')?['fields']?['System.State'],
    ''
)
```

Provides an empty string fallback
when the state property is null.

---

### 6. Empty Value Validation

```text
empty(
    body('Parse_JSON')?['fields']?['System.Title']
)
```

Returns true when the title
is missing or empty.

---

### 7. Data Type Conversion

```text
string(
    body('Parse_JSON')?['id']
)
```

Converts the identifier to a string.

This can be useful when the destination
column expects text.

---

### 8. Duplicate Detection

```text
greater(
    length(body('Get_items')?['value']),
    0
)
```

Returns true when the SharePoint
Get items action returns records.

The Get items action must first
filter using the appropriate
source work item identifier.

---

### 9. Field Mapping Principles

1. Validate required properties.
2. Handle null values.
3. Preserve source identifiers.
4. Use appropriate destination types.
5. Avoid unnecessary transformations.
6. Validate SharePoint column requirements.

---

### Confidentiality

These examples are illustrative.

Actual production payloads,
work item information, internal
field mappings, and credentials
are excluded.
