# Lab 2: Create & Secure an Environment

## Objectives
- Provision an isolated environment for IT Asset Management project
- Configure environment security and access controls
- Understand environment maker privileges

## Steps

### Step 1: Create Sandbox Environment
1. Navigate to **Power Platform Admin Center** at `https://admin.powerplatform.microsoft.com`.
2. In the left sidebar, click on **Environments**.
3. You will see a list of all environments in your tenant:
   - **Default Environment** (usually production, managed by Microsoft)
   - Any previously created **Sandbox** or **Developer** environments

4. At the top-right of the **Environments** list, click the **+ New** button.
5. A new **Create environment** dialog will appear with the following fields:
   - **Name:** Enter `IT-Asset-Dev-` followed by your initials (e.g., `IT-Asset-Dev-JRK`)
   - **Region:** Select your closest geographic region (e.g., `United States`, `Europe`, `Asia Pacific`)
   - **Type:** Select **Sandbox** from the dropdown *(Sandbox is free for development; Production costs are higher)*
   - **Add a Dataverse database:** Set to **Yes** *(this enables the relational database)*

6. If additional settings appear:
   - **Language:** Keep as default (usually English)
   - **Currency:** Select the currency for financial transactions in this environment (e.g., USD, EUR, INR)
   - **Enable Dynamics 365 apps:** Leave as **No** unless specified otherwise

7. Click **Save** (or **Create**) at the bottom of the dialog.
8. The system will begin **provisioning** your environment. You will see a status message:
   - `Preparing` — The system is allocating resources
   - `Configuring` — Dataverse is being initialized
   - `Ready` — Environment is fully operational (usually 5–10 minutes)

9. Once the status shows **Ready**, your new sandbox environment is live.
10. The **Dataverse database URL** will appear in the environment details (e.g., `https://org123456.crm.dynamics.com`). Make note of this — you will use it to access the environment.

### Step 2: Configure Environment Security
11. With your new sandbox environment listed, click on its **name** to open the **Environment Details** page.
12. In the left sidebar of the environment details, navigate to **Settings → Users + permissions → Security roles**.
13. You will see a list of **pre-built security roles** provided by Power Platform:
    - **System Administrator** — Full control over all Dataverse tables and system settings
    - **System Customizer** — Can modify tables, columns, and solutions
    - **Environment Maker** — Can create apps, flows, and custom tables (limited system access)
    - **Basic User** — Can use apps and read/modify table records (no system configuration)
    - **Other roles** — Industry-specific roles (e.g., Sales Manager, Customer Service Representative)

14. Click on the **`Environment Maker`** role to inspect its privileges:
    - Open the role and review its **table privileges**:
      - You will see tabs like **Core Records**, **Customization**, **Business Management**
      - Each tab shows which actions (Create, Read, Write, Delete, Append, Assign) are allowed
      - **Example:** Environment Maker can typically:
        - **Create** custom tables (Org-level)
        - **Read/Write** apps and flows (User-level)
        - **Cannot access** certain sensitive system tables (Org-level restrictions)

15. Close the role inspector and return to the environment details.
16. Take note of the following environment properties for reference:
    - **Environment Name:** Your `IT-Asset-Dev-[Initials]`
    - **Environment Type:** Sandbox
    - **Region:** Your selected region
    - **Dataverse status:** Enabled
    - **Created date:** The provisioning date

17. Now **switch to your new sandbox environment** in the Maker Portal:
    - Return to `make.powerapps.com` in your browser.
    - In the **top-right corner**, you will see the **Environment Picker** (a dropdown with an icon and text like "Default Environment" or "Dev Environment").
    - Click the **Environment Picker**.
    - From the list of available environments, select your newly created **`IT-Asset-Dev-[YourInitials]`**.
    - The Maker Portal will refresh and display content specific to your new sandbox.
    - Verify the environment name is now showing in the Environment Picker.

18. Confirm you are in the correct environment by checking the **Solutions** list:
    - Click **Solutions** in the left sidebar.
    - You should see only the **Common Data Services Default Solution** (no custom solutions yet).
    - This confirms you are working in a fresh, isolated sandbox environment.

**Time Allocation:** 35 Minutes
