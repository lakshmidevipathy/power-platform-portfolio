# AI-Powered Credit Limit Automation

## Project Overview

An enterprise automation solution developed using Microsoft Power Platform, AI Builder OCR, and Dynamics 365 Finance & Operations.

The solution automates the processing of customer credit limit decisions received from financial institutions.

## Solution Architecture

![Credit Limit Automation Architecture](credit-limit-architecture.png)

*Conceptual architecture illustrating document processing, AI-powered extraction, validation, Dynamics 365 F&O integration, and exception handling.*

## Business Problem

Credit limit processing required manual extraction of information from banking documents, validation against customer records, and updates within Dynamics 365 Finance & Operations.

These activities involved repetitive processing and manual verification.

## Solution

Developed an automated workflow that:

1. Retrieves PDF documents from shared mailboxes.
2. Extracts relevant information using AI Builder OCR.
3. Validates customer information against D365 F&O.
4. Performs credit limit and payment method validations.
5. Calculates foreign exchange conversions where applicable.
6. Updates customer credit limits in D365 F&O.
7. Prevents duplicate processing.
8. Maintains historical records and audit tracking.
9. Sends automated notifications and exception alerts.

## Technologies Used

- Microsoft Power Automate
- Microsoft AI Builder OCR
- Dynamics 365 Finance & Operations
- SharePoint Online
- REST APIs

## Key Technical Features

- Intelligent document processing
- Automated data validation
- ERP integration
- Foreign exchange conversion
- Duplicate detection
- Exception handling
- Audit logging
- Automated notifications

## My Responsibilities

1. Requirements gathering and solution design.
2. End-to-end workflow development.
3. AI Builder OCR integration.
4. D365 F&O integration and data validation.
5. Integration testing and UAT coordination.
6. Production deployment.
7. Monitoring and ongoing support.

## Business Outcome

The solution reduced manual processing requirements by automating document extraction, financial validation, and customer credit limit updates.

It also improved process consistency, traceability, and exception management.

## Confidentiality

This repository contains a high-level description of the solution.

Production configurations, proprietary business logic, credentials, and confidential organizational information are excluded.

---

## Technical Documentation

1. [Technical Implementation](./technical-implementation.md)
2. [Power Automate Expressions](./power-automate-expressions.md)
3. [Error Handling & Monitoring](./error-handling.md)
