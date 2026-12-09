# Lab 1: Validate Lab Environment

## Objectives
- Verify tenant access and licensing
- Confirm maker portal readiness
- Understand environment and solution organization (AB-410 Prep)

## Steps

### Step 1: Verify Tenant Access
1. Open a web browser and navigate to **Power Apps Maker Portal** at `https://make.powerapps.com`.
2. You will be redirected to sign in with your Azure AD (Entra ID) credentials.
3. Enter your lab email address (e.g., `yourname@labtenantname.onmicrosoft.com`).
4. Enter your password and complete any MFA challenges if required.
5. Once logged in, you should see the **Maker Portal homepage** with:
   - **Recent apps** section (empty on first login)
   - **Trending apps** cards
   - **Create** section with options for Canvas Apps, Cloud Flows, etc.
   - **Left navigation pane** with **Apps**, **Solutions**, **Flows**, **Power Pages**, etc.

6. Open a **second browser tab** and navigate to **Power Platform Admin Center** at `https://admin.powerplatform.microsoft.com`.
7. You should see the **Power Platform Administration** interface with:
   - **Environments** section in the left sidebar
   - **Resources** section showing overall tenant capacity
   - **Admin center** main dashboard

8. Verify your **assigned Entra ID / Security Roles**:
   - In the Admin Center, go to **Resources → Users** (or similar tenant administration section).
   - Search for your user account and confirm your role is set to **Environment Maker**, **System Administrator**, or **Power Platform Administrator**.
   - Note your assigned role — this determines what you can create, modify, and delete in environments.

9. Inspect the **default environment properties**:
   - Go back to the Admin Center and click on **Environments** in the left pane.
   - You should see at least one **Default Environment** listed.
   - Click on the **Default Environment** to open its settings.
   - Review the following properties:
     - **Environment Type:** Shows `Production` or `Sandbox`
     - **Region:** Geographic location of the environment
     - **Created:** Date the environment was provisioned
     - **Dataverse status:** Shows whether a Dataverse database is provisioned (usually `Enabled`)
   - Do NOT make any changes to this environment yet — we will work in a sandbox.

### Step 2: Understand Solution Structure
10. Return to the **Maker Portal** tab.
11. Click **Solutions** in the left navigation pane.
12. You should see a list of existing solutions, including:
    - **Common Data Services Default Solution** — a pre-built solution containing platform-managed tables (do not edit this)
    - **Default Solution** — often empty; this is where unmanaged customizations go by default
    - Any **custom solutions** already created in your tenant

13. Click on **Default Solution** to open it.
14. Review the contents:
    - If empty, you'll see a prompt: `"This solution doesn't contain any components yet."`
    - If populated, you may see tables, apps, flows, and other components

15. Understand why **we never build in the Default Solution**:
    - **Lack of ALM (Application Lifecycle Management):** The Default Solution has no publisher prefix, making it impossible to track who created what or manage dependencies
    - **No Version Control:** You cannot track solution versions or rollback changes
    - **No Deployment Strategy:** Moving code from dev to test to production becomes difficult
    - **Mixed Customizations:** Multiple developers might add conflicting components
    - **Poor Practice for Enterprise:** Industry best practice is to create a custom solution with a defined publisher, naming convention, and version
    - **We will create a dedicated solution** named `IT Asset and Helpdesk Hub` in the next labs, which will serve as the container for all our work

16. Close the Default Solution view.

**Time Allocation:** 25 Minutes
