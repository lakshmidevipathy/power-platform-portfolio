# SMTP Email Delivery: Sender Configuration Failure

**Category:** Production notification recovery  
**Role:** Automation Specialist / Production Support Engineer

## Technical Challenge

An Azure Logic Apps purchase-order completion workflow failed to deliver automated email notifications, interrupting communication about approval and completion outcomes.

## Technologies

- Azure Logic Apps
- SMTP email services
- Microsoft 365 mail infrastructure
- Purchase-order workflow integration

## My Responsibilities

1. Analyzed failed workflow runs and SMTP delivery behavior.
2. Reviewed sender account mappings and email configuration.
3. Identified a mismatch between the configured sender and the approved mailbox.
4. Corrected the sender configuration.
5. Tested email delivery and verified workflow recovery.
6. Documented the resolution for future support.

## Root Cause

The workflow used an incorrect sender email address instead of the approved, valid sending account.

## Technical Resolution

Updated the sender configuration to the authorized mailbox and retested the notification workflow.

## Outcome and Value

Automated email delivery was restored, improving reliability of purchase-order completion notifications.

## Key Learning

Email failures are not always transport outages. Check sender identity, mailbox authorization, and configured address mappings before changing broader workflow logic.

## Confidentiality

Actual internal sender addresses, mailbox names, authentication settings, and mail logs are intentionally omitted.
