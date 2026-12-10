# Released Product Alert: HTTP Payload Correction

**Category:** API integration troubleshooting  
**Role:** Automation Specialist / Production Support Engineer

## Technical Challenge

An Azure Logic Apps workflow for Released Product Alerts failed during HTTP POST requests to an external web application, disrupting automated alert delivery.

## Technologies

- Azure Logic Apps
- HTTP actions / REST integration
- JSON payload processing
- Compose action
- External web application

## My Responsibilities

1. Examined Logic App execution history and HTTP failures.
2. Reviewed request construction, payload placement, and external application behavior.
3. Investigated the effect of a platform update on the existing request pattern.
4. Tested an alternative request-body construction.
5. Implemented and validated the revised HTTP action.
6. Documented the root cause and remediation.

## Root Cause

The existing integration constructed the payload using a query-based approach that no longer behaved correctly after a platform update.

## Technical Resolution

Changed the request so that the generated payload was passed directly in the **HTTP request body** using the output of a Compose action, rather than relying on the previous query-based construction.

### Illustrative pattern

```text
Compose (construct payload) -> HTTP POST Body = outputs('Compose')
```

*This is pseudocode illustrating the design change, not an exported production workflow.*

## Outcome and Value

The integration was restored, improving the reliability of alert payload transmission to the external application.

## Key Learning

When HTTP integrations break after platform changes, inspect the precise location and serialization of request data: query parameters and request bodies are not interchangeable.

## Confidentiality

No external application URLs, authentication headers, real product data, or production JSON are included.
