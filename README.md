# Power Platform Assets

A collection of demonstrations, hands-on labs, quick references, project guides, and supporting data for learning Microsoft Power Platform.

The materials use Dataverse and the Power Platform tools to build IT asset management, automation, analytics, custom integration, and Copilot Studio solutions.

## Repository contents

| Category | Description |
| --- | --- |
| [Demonstrations](#demonstrations) | Short guided walkthroughs of Maker Portal, Dataverse, apps, and solutions |
| [Hands-on labs](#hands-on-labs) | Step-by-step exercises covering Dataverse, apps, Power Automate, connectors, AI, and Copilot Studio |
| [Projects](#projects) | Larger, end-to-end solution-building exercises |
| [Supporting assets](#supporting-assets) | Seed data, reference documents, images, and Power Fx examples |

## Prerequisites

- A Microsoft 365 tenant or Power Platform training environment
- Access to Power Apps and the Power Platform Admin Center
- An appropriate environment maker or administrator role
- A Dataverse-enabled development or sandbox environment
- A licensed tenant with the features required by the selected lab

Some labs also require Power Automate Desktop, Copilot Studio, Power Pages, Dataverse capacity, or a connection to a service such as Microsoft 365 or Outlook.

## Getting started

1. Open the [environment validation lab](lab_01_Environment_Validation.md).
2. Confirm that the required portal, environment, and permissions are available.
3. Create a development environment or use the environment assigned by your instructor.
4. Follow the labs in numerical order where dependencies are required.
5. Save your work in a solution so that components can be grouped, exported, and managed with application lifecycle management (ALM).

The example IT asset solution uses a naming prefix such as `itam` and the solution name **IT Asset and Helpdesk Hub**.

## Demonstrations

| Demo | Topic |
| --- | --- |
| [Demo 1](demo_01_Maker_Portal.md) | Maker Portal and Plan Designer |
| [Demo 2](demo_02_Admin_Center.md) | Admin Center and data-loss prevention |
| [Demo 3](demo_03_Solution_Management.md) | Solution management |
| [Demo 4](demo_04_ITAM_Schema.md) | IT asset management schema |
| [Demo 5](demo_05_MDA_Designer.md) | Model-driven app designer |
| [Demo 6](demo_06_Canvas_App.md) | Employee self-service canvas app |
| [Demo 7](demo_07_MDA_Quick_Ref.md) | Model-driven app quick reference |
| [Demo 8](demo_08_Canvas_Quick_Ref.md) | Canvas app quick reference |

## Hands-on labs

### Environment and Dataverse

- [Lab 1: Validate Lab Environment](lab_01_Environment_Validation.md)
- [Lab 2: Create and Secure an Environment](lab_02_Environment_Security.md)
- [Lab 3: Publisher and Solution Setup](lab_03_Publisher_Solution.md)
- [Lab 4: Build Core Dataverse Tables](lab_04_Core_Tables.md)
- [Lab 5: Relational Modeling, Alternate Keys, and Cascade Rules](lab_05_Relational_Modeling.md)
- [Lab 6: Relationships, Business Rules, and Formulas](lab_06_Relationships_Rules.md)
- [Lab 9: Calculated and Rollup Columns](lab_09_Calculated_Columns.md)
- [Lab 10: Formula Columns and Auditing History](lab_10_Formula_Columns.md)

### Apps and security

- [Lab 7: IT Asset Admin Console](lab_07_MDA_Admin_Console.md)
- [Lab 8: Model-Driven App with Charts and Business Rules](lab_08_MDA_Charts_BusinessRules.md)
- [Lab 11: Security Roles](lab_11_Security_Roles.md)
- [Lab 12: Security and PAC CLI Solution Export](lab_12_Security_Export.md)
- [Lab 13: Canvas App Quick Start](lab_13_Canvas_QuickStart.md)
- [Lab 14: Self-Service Laptop Request Form](lab_14_Request_Form.md)
- [Lab 15: Employee Self-Service Portal](lab_15_Employee_Portal.md)
- [Lab 16: Executive Asset Health Dashboard](lab_16_Dashboard_KPI.md)
- [Lab 17: Analytics and AI Polish](lab_17_Analytics_AI.md)

### Power Automate

- [Lab 18: Power Automate Desktop First Flow](lab_18_Power_Automate_Desktop_First_Flow.md)
- [Lab 19: Simple Cloud Flow Basics](lab_19_Simple_Cloud_Flow_Basics.md)
- [Lab 20: Instant Cloud Flow Button](lab_20_Instant_Cloud_Flow_Button.md)
- [Lab 21: Flow Conditions and Branching](lab_21_Flow_Control_Conditions_Branching.md)
- [Lab 22: Apply to Each and Bulk Operations](lab_22_Loop_Automation_Bulk_Operations.md)
- [Lab 23: Scheduled Daily Task Flow](lab_23_Scheduled_Cloud_Flow_Daily_Tasks.md)
- [Lab 24: Error Handling Try-Catch Patterns](lab_24_Error_Handling_Try_Catch.md)
- [Lab 25: Automated Ticket Escalation and Approval](lab_25_Escalation_Flow.md)
- [Lab 26: Scheduled Warranty Expiry Digest](lab_26_Warranty_Digest.md)
- [Lab 27: Enterprise Error Handling](lab_27_Error_Handling.md)
- [Lab 28: Callable Agent Action Flow](lab_28_Copilot_Flow.md)
- [Lab 29: Custom Connector Challenge](lab_29_Custom_Connector.md)

### Copilot Studio and agent deployment

- [Hands-on Lab 1: Create an Agent and Add Knowledge](lab_30_building_knowledge_assistant.md)
- [Hands-on Lab 2: Agent Actions and Ticket Topic](lab_31_agent_actions.md)
- [Hands-on Lab 3: Publish an Agent and Portal Preview](lab32_publish_agent_portal.md)

## Projects

- [Project 1: Autonomous Multi-Agent Vendor Invoice and Anomaly Triage Hub](project01.md)
- [Project 2: Contact Manager and Welcome Aboard Email](project02.md)

## Supporting assets

- [IT asset seed data](itasset-seed.csv) for initializing sample device records
- [Canvas App button formulas](Canvas%20App%20Buttons) for navigation and submission examples
- [IT Hardware Replacement Policy](IT%20Hardware%20Replacement%20Policy-1.pdf) for knowledge and policy exercises
- [Copilot credits guide](CopilotCreditsGuide.pdf)
- [Project screenshots](images/) used in the project materials

## Usage and cleanup

Use separate development and test environments when possible. Before running destructive exercises, verify the environment and solution are not shared with production users.

After the labs:

- Export the solution for backup or source control
- Remove trial connections and sharing permissions
- Turn off scheduled flows
- Delete test environments or solutions according to your organization's retention policy