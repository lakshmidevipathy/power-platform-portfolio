# Excel and SharePoint Integration

## Purchase Order Creation Automation

### 1. Overview

The automation integrates Excel
and SharePoint Online with
Dynamics 365 Finance & Operations.

Excel provides structured procurement data,
while SharePoint supports centralized
file storage and accessibility.

---

### 2. Source Data Processing

Power Automate retrieves procurement
information from Excel files.

Relevant activities include:

1. Identify the source workbook.
2. Retrieve the required records.
3. Validate source information.
4. Prepare records for processing.
5. Pass valid data to ERP integration.

---

### 3. Excel Table Processing

Structured Excel tables support
record-level processing.

Relevant considerations include:

- Table identification
- Column mapping
- Pagination
- Empty values
- Data type consistency
- Row identification

---

### 4. Data Validation

The workflow validates source records
before ERP processing.

Relevant checks include:

1. Mandatory fields.
2. Valid numerical information.
3. Duplicate records.
4. Source record consistency.
5. Required ERP references.

---

### 5. Purchase Order Number Write-Back

After successful Purchase Order creation,
the generated Purchase Order number
is written back to the source Excel record.

### General Processing Pattern

1. Identify the source row.
2. Retrieve the generated Purchase Order number.
3. Match the correct Excel record.
4. Update the relevant column.
5. Validate the update outcome.

---

### 6. Record Identification

Reliable Excel updates require
a suitable record identifier.

Recommended considerations include:

- Unique row identifiers
- Consistent key values
- Duplicate key prevention
- Accurate row matching

---

### 7. SharePoint Integration

SharePoint supports storage and retrieval
of procurement source files.

Relevant operations include:

- File identification
- File retrieval
- Document storage
- Access permissions
- File metadata handling

---

### 8. Error Handling

Potential failure scenarios include:

- Workbook unavailable
- Table not found
- Missing columns
- Invalid source values
- Duplicate row identifiers
- Excel update failures
- SharePoint permission failures

---

### 9. Operational Reliability

Recommended practices include:

1. Validate source data.
2. Use consistent table structures.
3. Identify rows accurately.
4. Avoid unintended duplicate updates.
5. Handle file access failures.
6. Monitor processing outcomes.

---

### Confidentiality

Actual SharePoint URLs,
workbook contents, supplier information,
and production folder paths
are excluded.
