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

### Dataverse Tables 

<img width="2934" height="1773" alt="dataverse-tables" src="https://github.com/user-attachments/assets/bac58bc9-4b54-4007-ba30-1ca12baa20c3" />

### Table Relationships

| Table | Related Table | Relationship | Type |
|---|---|---|---|
| Ticket | Employee | Assigned Agent | Many-to-One (N:1) |
| Ticket | Employee | Requested By | Many-to-One (N:1) |
| Ticket | Support Category | Category | Many-to-One (N:1) |
| Employee | Dataverse User | Linked User | Many-to-One (N:1) |

### Main Form 
<img width="2010" height="1593" alt="image" src="https://github.com/user-attachments/assets/37dc54d6-883b-41c3-9aa3-106eca149878" />

### All Views
* From New Tickets to Resolved tickets
<img width="3834" height="1788" alt="image" src="https://github.com/user-attachments/assets/babb8ace-70bb-4f49-a383-7c9c3fd01c10" />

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

### WorkFlows
<img width="2958" height="1434" alt="image" src="https://github.com/user-attachments/assets/8ccf1db5-a20f-4fae-9095-466f0ae7f933" />

<img width="4200" height="1350" alt="IT Service Desk Power Automate Workflows" src="https://github.com/user-attachments/assets/823ba59e-86b4-4700-9336-ce8bc14729ab" />

<img width="4200" height="1350" alt="IT Service Desk Power Automate Workflows Grid 2" src="https://github.com/user-attachments/assets/92b09cd0-a708-4c50-a656-85a8fa3b22f3" />

### Security
- Custom IT Support Agent security role.
- Dataverse table privileges and access controls.
- Employee-to-Dataverse User relationship.
- Record-sharing automation for assigned tickets.

<img width="3765" height="1521" alt="image" src="https://github.com/user-attachments/assets/f4c7a0b7-efae-4f43-8fe9-24105ddc808d" />

* resolution-notes-business-rule.png
  
<img width="2901" height="1710" alt="image" src="https://github.com/user-attachments/assets/96660ff6-b309-416d-85cf-02af4b090c85" />

## Application Lifecycle Management

<img width="3810" height="516" alt="image" src="https://github.com/user-attachments/assets/b5784c03-ca29-4359-9666-d5664a0137fa" />

<img width="3801" height="1863" alt="Dev_to_QA" src="https://github.com/user-attachments/assets/5b79ac99-a291-404c-ac57-28606d7a1167" />

<img width="2607" height="1740" alt="QA_Prod" src="https://github.com/user-attachments/assets/70da42e5-64f3-49b7-a37e-3912450569c1" />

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

**Production**

- Configured a dedicated Production environment.
- Deployed the managed solution from QA to Production using Power Platform Pipelines.
- Successfully deployed solution version 1.0.0.3.
- Validated the application and automated workflows in the Production environment.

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

**Dataverse data migration:** Managed solution deployment transferred application components but not existing records. Required reference data was created separately in Test.

**Missing lookup values:** A notification flow initially failed because the Requested By field was empty. Adding a valid Employee record resolved the issue.

**Power Automate troubleshooting:** The Ticket Resolution Notification flow returned a 404 error due to an incorrect Row ID reference. Recreating the Get a row by ID action resolved the issue, and subsequent testing confirmed successful email delivery.

**Flow validation:** Troubleshooting highlighted the importance of reviewing run history, action inputs, and dynamic lookup values.

**Power Platform Pipelines:** Deploying across Development, QA, and Production highlighted Managed Environment requirements, connection references, and solution version management.

## Governance and ALM

The project follows CoE-aligned practices, including environment separation, managed solution deployment, security configuration, and functional validation.
Power Platform Pipelines were successfully used to deploy and validate the solution across Development, QA, and Production environments. CI/CD automation are planned extensions.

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

The solution was initially deployed to Test using a managed solution package, followed by successful deployments across Development, QA, and Production using Power Platform Pipelines.

**Note:** Personal email addresses were replaced with example values. Connection settings may require reconfiguration.

## Author

**Adebayo Ayodeji**

Microsoft Power Platform Developer

[GitHub Profile](https://github.com/AdebayoAyodeji)
