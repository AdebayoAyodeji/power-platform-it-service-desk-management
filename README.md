# IT Service Desk Management System

**Microsoft Power Platform | Power Apps | Dataverse | Power Automate | ALM**

## Project Overview

The IT Service Desk Management System is a model-driven Power Apps application designed to manage IT support requests, automate ticket workflows, and monitor service-level deadlines.

The solution brings ticket management, employee records, support agent assignments, and automated notifications into a centralised application.

It was developed using Microsoft Power Platform and successfully deployed from a Development environment to a separate Test environment using a managed solution.

## Business Problem

IT support teams need a structured way to manage incoming requests, assign responsibility, track progress, and respond to issues within agreed service-level deadlines.

This project addresses those requirements through a Dataverse-backed application with automated ticket notifications, assignment workflows, SLA calculations, and overdue escalation.

## Technology Stack

| Technology | Implementation |
|---|---|
| Power Apps | Model-driven application |
| Microsoft Dataverse | Tables, relationships, and business data |
| Power Automate | Workflow automation and notifications |
| Business Rules | Form-level business logic |
| Business Process Flows | Ticket lifecycle management |
| Dataverse Security | Role-based access and record permissions |
| Power Platform Solutions | Application Lifecycle Management |

## Key Features

### Ticket Management
- Create and manage IT support tickets.
- Categorise requests and assign support agents.
- Track ticket status and resolution details.
- Maintain employee and ticket update records.

### Workflow Automation
Five Power Automate flows support the application:

1. **New Ticket Notification:** Sends confirmation when a ticket is created.
2. **Agent Assignment:** Notifies the assigned support agent.
3. **Ticket Resolution Notification:** Sends an update when a ticket is resolved.
4. **SLA Due Date Calculation:** Calculates deadlines based on ticket priority.
5. **Overdue Ticket Escalation:** Identifies overdue tickets and sends escalation notifications.

The escalation workflow also uses an escalation flag to prevent repeated notifications for previously escalated tickets.

### Security
- Custom IT Support Agent security role.
- Dataverse table privileges and access controls.
- Employee-to-Dataverse User relationship.
- Record-sharing automation for assigned tickets.

## Application Lifecycle Management

The solution was developed and deployed using a structured ALM approach.

**Development**
- Built and configured Dataverse components.
- Developed the model-driven application.
- Implemented business logic and Power Automate flows.
- Configured security roles.

**Test**
- Exported the solution as a managed package.
- Imported version 1.0.0.1 into the Test environment.
- Configured the required reference data.
- Validated the application and automated workflows.

### Deployment Validation

| Test | Result |
|---|---|
| Managed solution import | Passed |
| Model-driven application launch | Passed |
| Dataverse lookups | Passed |
| New ticket notification | Passed |
| Agent assignment notification | Passed |
| Ticket resolution notification | Passed |
| SLA deadline calculation | Passed |
| Overdue escalation | Passed |
| Duplicate escalation prevention | Passed |

## Challenges and Lessons Learned

**Dataverse data migration:** Managed solution deployment transferred the application components but not existing table records. Required reference data was created separately in Test.

**Missing lookup values:** A notification flow initially failed because the Requested By field was empty. Providing a valid Employee record resolved the issue.

**Flow validation:** Testing confirmed the importance of checking run history, action inputs, and lookup values when troubleshooting Power Automate.

## Governance and ALM

The project follows CoE-aligned practices, including environment separation, managed solution deployment, security configuration, and functional validation.

Production deployment, Power Platform Pipelines, and CI/CD automation are planned extensions.

## Project Status

**Completed:** Development, managed solution deployment to Test, and core functional testing, Production deployment, Power Platform Pipelines, and enhanced CoE-aligned governance.

## Solution Package

***A potentially unsafe link has been removed***

The package contains the Power Platform solution components, including:

- Dataverse tables, relationships, and configurations
- Model-driven app, forms, and views
- Power Automate workflows
- Business rules and business process flows
- Security roles and access configurations

The solution was deployed from Development to Test using a managed solution.

**Note:** Personal email addresses were replaced with example values. Connection settings may require reconfiguration, and the modified package has not been independently tested for importability.

## Author

**Adebayo Ayodeji**

Microsoft Power Platform Developer

[GitHub Profile](https://github.com/AdebayoAyodeji)
