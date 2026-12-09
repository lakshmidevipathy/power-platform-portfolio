# Foreign Currency Revaluation Automation

## Project Overview

An enterprise RPA solution developed using Microsoft Power Automate Cloud, Power Automate Desktop, and Dynamics 365 Finance & Operations.

The project involved migrating an existing UiPath automation to Microsoft Power Platform to streamline foreign currency revaluation processes.

### Solution Architecture Diagram

![Foreign Currency Revaluation Architecture](./foreign-currency-revaluation-architecture.png)

*Conceptual architecture illustrating Power Automate Cloud orchestration, Power Automate Desktop execution on a virtual machine, D365 F&O integration, and reporting and monitoring.*

## Business Problem

Foreign currency revaluation is an important financial process that requires consistent execution, monitoring, and accurate processing within Dynamics 365 Finance & Operations.

The existing process relied on UiPath automation, creating a dependency on third-party RPA technology.

The objective was to migrate the automation to Microsoft's Power Platform ecosystem while maintaining operational reliability.

## Solution

Developed a cloud-to-desktop automation solution that:

1. Orchestrates execution using Power Automate Cloud.
2. Triggers Power Automate Desktop workflows.
3. Uses virtual machines to execute desktop automation.
4. Automates D365 F&O navigation and revaluation processing.
5. Supports automated report generation.
6. Monitors processing outcomes.
7. Sends notifications when exceptions occur.

## Technologies Used

- Microsoft Power Automate Cloud
- Microsoft Power Automate Desktop
- Dynamics 365 Finance & Operations
- Virtual Machines
- Robotic Process Automation (RPA)

## Technical Architecture

The solution uses cloud-to-desktop orchestration.

### High-Level Workflow

1. Power Automate Cloud initiates the automation.
2. The cloud workflow invokes Power Automate Desktop.
3. Desktop automation runs on a configured virtual machine.
4. Power Automate Desktop interacts with D365 F&O.
5. Foreign currency revaluation activities are executed.
6. Processing results are monitored.
7. Reports and exception notifications are generated.

## Key Technical Features

### 1. Cloud-to-Desktop Orchestration

Integrated Power Automate Cloud with Power Automate Desktop to coordinate automated financial processing.

### 2. ERP User Interface Automation

Automated D365 F&O navigation and execution of foreign currency revaluation activities.

### 3. RPA Migration

Replaced the existing UiPath automation with a Microsoft Power Platform implementation.

### 4. Monitoring and Notifications

Implemented automated monitoring and exception notifications to improve operational visibility.

### 5. Operational Reliability

Designed the automation to support repeatable financial processing and ongoing production support.

## My Responsibilities

1. Requirements gathering and analysis.
2. Evaluation of the existing UiPath automation.
3. Solution design and development.
4. Power Automate Cloud workflow development.
5. Power Automate Desktop automation development.
6. D365 F&O integration and testing.
7. User Acceptance Testing coordination.
8. Production deployment and monitoring.
9. Ongoing maintenance and troubleshooting.

## Business Outcome

The solution reduced dependency on third-party RPA technology by migrating foreign currency revaluation automation to Microsoft Power Platform.

It also centralized automation capabilities within the Microsoft ecosystem and improved monitoring, exception handling, and maintainability.

## Application Lifecycle Management

The solution was delivered through a structured lifecycle covering:

1. Requirements gathering
2. Solution design
3. Development
4. Integration testing
5. User Acceptance Testing
6. Production deployment
7. Post-deployment monitoring
8. Ongoing operational support

## Confidentiality

This repository contains a high-level technical description of the solution.

Production credentials, financial data, internal configurations, and proprietary business logic are excluded.

---

## Technical Documentation

1. [Technical Implementation](./technical-implementation.md)
2. [Error Handling](./rpa-error-handling.md)
3. [UI Path Migration](./uipath-migration.md)
4. [D365 Browser Automation](./d365-browser-automation.md)
5. [ALM Deployment](./alm-deployment.md)
