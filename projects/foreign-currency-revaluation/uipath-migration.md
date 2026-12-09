# UiPath to Microsoft Power Platform Migration

## Foreign Currency Revaluation Automation

### 1. Project Overview

Migrated an existing UiPath-based foreign currency
revaluation automation to Microsoft Power Platform.

The replacement solution was developed using:

- Microsoft Power Automate Cloud
- Microsoft Power Automate Desktop
- Dynamics 365 Finance & Operations
- Virtual Machines

I was responsible for developing both the cloud
and desktop automation components.

---

## 2. Migration Objective

The objective was to replace the existing UiPath
automation with a Microsoft Power Platform solution.

The migration aimed to:

1. Reduce dependency on third-party RPA tooling.
2. Centralize automation within Microsoft technologies.
3. Maintain automated financial processing.
4. Support operational monitoring.
5. Improve long-term maintainability.

---

## 3. Solution Modernization

### Previous Technology

UiPath was used to automate foreign currency
revaluation activities.

### Replacement Technology

The solution was redesigned using:

**Power Automate Cloud**
- Workflow orchestration
- Desktop flow invocation
- Execution monitoring
- Exception notifications

**Power Automate Desktop**
- Browser-based ERP automation
- D365 F&O navigation
- Financial processing activities
- Execution result handling

**Virtual Machines**
- Desktop automation execution environment

---

## 4. Migration Architecture

The replacement solution follows a
cloud-to-desktop orchestration model.

### High-Level Process

1. Power Automate Cloud initiates execution.
2. The cloud flow invokes Power Automate Desktop.
3. Desktop automation executes on a virtual machine.
4. Power Automate Desktop interacts with D365 F&O.
5. Foreign currency revaluation activities are performed.
6. Execution outcomes are monitored.
7. Reports and exception notifications are generated.

---

## 5. Technical Responsibilities

My responsibilities included:

1. Developing the Power Automate Cloud workflow.
2. Developing the Power Automate Desktop automation.
3. Implementing D365 F&O browser interactions.
4. Integrating cloud and desktop execution.
5. Supporting testing and validation.
6. Coordinating UAT activities.
7. Supporting production deployment.
8. Troubleshooting automation failures.

---

## 6. Migration Considerations

The following are important considerations
when migrating enterprise RPA solutions:

### Functional Equivalence

Verify that the replacement automation performs
the required business activities.

### Execution Reliability

Ensure desktop automation can handle application
loading times and unexpected execution conditions.

### Integration

Validate communication between cloud and desktop
automation components.

### Operational Monitoring

Provide sufficient visibility into execution
outcomes and failures.

### Production Readiness

Complete testing and validation before deployment.

These are general migration considerations and
do not represent a claim that every technique
was used in the production implementation.

---

## 7. Business Outcome

The project successfully replaced the existing
UiPath automation with Microsoft Power Platform.

Key outcomes included:

- Reduced dependency on third-party RPA tooling.
- Centralized automation within Microsoft technologies.
- Automated foreign currency revaluation processing.
- Supported reporting and exception notifications.
- Improved maintainability and operational visibility.

---

## 8. Confidentiality

This document contains a high-level description
of the migration.

It excludes proprietary workflows, production
credentials, internal configurations, and
confidential financial information.
