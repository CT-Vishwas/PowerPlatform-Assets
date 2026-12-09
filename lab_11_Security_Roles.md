# Lab 11: Security Roles for AB-410 Environment (IT Asset & Helpdesk Hub)

## Objectives
- Implement role-based access control for IT Asset and IT Ticket tables
- Configure table-level and row-level security
- Create custom roles aligned with AB-410 environment structure
- Apply column security for sensitive asset data

## Steps

### Step 1: Create Column Security Profile for Sensitive Asset Data

**Purpose:** Column security profiles restrict access to specific columns in a table, ensuring only authorized users can view sensitive information like purchase costs and warranty data.

1. Open a web browser and navigate to **Power Platform Admin Center** at `https://admin.powerplatform.microsoft.com`.
   - You should see the Power Platform Admin Center dashboard with a **Environments** option in the left sidebar.

2. In the **left navigation panel**, click on **Environments**.
   - You will see a list of all environments in your tenant (Default, any existing Sandbox/Dev environments).

3. Locate and click on your **Sandbox environment** (e.g., `IT-Asset-Dev-JRK` or `IT-Asset-Dev-[YourInitials]`).
   - The environment details page will open, showing:
     - Environment name, type (Sandbox), region, and status (usually "Ready")
     - **Settings** option in the left sidebar

4. In the **environment details left sidebar**, click on **Settings** (if not already expanded).
   - A dropdown menu will appear with multiple configuration options.

5. Navigate to **Settings → Users + permissions → Column security profiles**.
   - You will see a list of existing column security profiles (may be empty on first use).
   - At the top-right, there is a **+ New** button.

6. Click **+ New** to create a new column security profile.
   - A new form will open with the following fields:
     - **Name** (required text field)
     - **Description** (optional multi-line text field)

7. Fill in the profile details:
   - **Name:** `Finance & Asset Managers Only`
   - **Description:** `Restricts access to Purchase Cost and Warranty Expiry fields in IT Asset table. Only Finance team and senior Asset Managers can view these sensitive fields.`

8. Click the **Save** button at the bottom-right of the form.
   - You should see a confirmation message: "Column security profile saved successfully."
   - The profile is now created and ready for column assignments (which we'll do in Step 3).

---

### Step 2: Add Purchase Cost Column with Security Enabled

**Purpose:** Add a new column to the IT Asset table that will store purchase cost information and enable column security on this field.

1. Open a new browser tab and navigate to **Power Apps Maker Portal** at `https://make.powerapps.com`.
   - You should see the Maker Portal home page.

2. In the **top-right corner**, verify you are in the correct environment by checking the **Environment Picker**.
   - Click the **Environment Picker** (dropdown showing current environment name) and ensure your **Sandbox environment** is selected (e.g., `IT-Asset-Dev-JRK`).
   - If not, select it from the list and wait for the page to refresh.

3. In the **left navigation panel**, click on **Solutions**.
   - You should see a list of solutions in your Sandbox environment.

4. Find and click on **`IT Asset and Helpdesk Hub`** solution.
   - The solution will open, showing its contents (tables, apps, flows, etc.).
   - You should see the **IT Asset** table and **IT Ticket** table listed.

5. Click on the **`IT Asset`** table in the solution.
   - The table design view will open, showing:
     - **Columns** tab (currently active, showing existing columns like Asset Tag, Device Model, Category, Status, Purchase Date, Warranty Expiry, Assigned To)
     - **Data** tab (to view sample records)
     - **Forms**, **Views**, **Keys** tabs for other configurations

6. At the top of the **Columns** section, locate and click the **+ New column** button.
   - A new column creation panel will appear on the right side, with the following fields:
     - **Display Name** (required)
     - **Data Type** (dropdown, default: "Text")
     - **Required** (toggle)
     - **Searchable** (toggle)
     - **Advanced options** (expandable section)

7. Fill in the column details:
   - **Display Name:** `Purchase Cost`
   - **Data Type:** Click the dropdown and select **`Currency`** (not "Text" or "Number").
     - Once selected, additional currency options will appear below.

8. For the **Currency** field:
   - A dropdown will appear asking you to select the currency type.
   - Select your environment's currency (e.g., **`USD`** for United States Dollars, **`INR`** for Indian Rupees, etc.).
   - The precision will default to 2 decimal places (e.g., 1,000.00), which is standard for currency.

9. Scroll down in the column creation panel to find **Advanced options**.
   - Click on **Advanced options** to expand the section.
   - You will see additional settings:
     - **Description** (optional text field)
     - **Enable column security** (toggle switch — currently OFF/unchecked)
     - **Field level security** (another security option)
     - **Duplicate detection** (optional)

10. Check the **Enable column security** toggle to turn it ON.
    - You should see a blue checkmark or indicator showing it's enabled.
    - A note may appear: "Users without column permissions will not see this field."

11. Click **Save** at the bottom of the column creation panel.
    - You should see a confirmation message: "Purchase Cost column added successfully."
    - The column will now appear in the **Columns** list for the IT Asset table.
    - The table schema is automatically updated with the new column (`itam_purchasecost`).

---

### Step 3: Assign Column Permissions to the Security Profile

**Purpose:** Configure which columns are protected by the column security profile and assign access permissions.

1. Return to the **Power Platform Admin Center** tab (from Step 1).
   - If you've closed it, navigate to `https://admin.powerplatform.microsoft.com` again.

2. Ensure you are still viewing your **Sandbox environment**.
   - In the left sidebar, click **Environments** if needed, then select your environment again.

3. Navigate to **Settings → Users + permissions → Column security profiles**.
   - You should see the list of profiles, including the **`Finance & Asset Managers Only`** profile you created in Step 1.

4. Click on the **`Finance & Asset Managers Only`** profile to open it.
   - The profile details page will open, showing:
     - **Name:** Finance & Asset Managers Only
     - **Description:** (the description you entered)
     - **Column permissions** section (may be empty)
     - **+ Add column permission** button

5. Click **+ Add column permission**.
   - A new row will appear in the Column permissions section with dropdown fields:
     - **Table** (dropdown showing available tables)
     - **Column** (dropdown showing columns from the selected table)
     - **Read** (dropdown: Allowed/Denied)
     - **Update** (dropdown: Allowed/Denied)
     - **Create** (dropdown: Allowed/Denied)

6. In the **Table** dropdown, search for and select **`IT Asset (itam_itasset)`**.
   - The dropdown will filter tables as you type.
   - Once selected, the **Column** dropdown will refresh to show only columns from the IT Asset table.

7. In the **Column** dropdown, search for and select **`Purchase Cost (itam_purchasecost)`**.
   - The column you just created should appear in the list.
   - Once selected, the permission fields below will become active.

8. Set the column permissions for **Purchase Cost**:
   - **Read:** Click the dropdown and select **`Allowed`** (users with this profile can view the Purchase Cost)
   - **Update:** Click the dropdown and select **`Allowed`** (users with this profile can edit the Purchase Cost)
   - **Create:** Click the dropdown and select **`Allowed`** (users with this profile can set Purchase Cost when creating a new asset)

9. Click **Save** (or **+ Add column permission** if adding more).
   - The column permission is now configured.
   - **Important:** Users who do NOT have this column security profile assigned will not see the Purchase Cost field in forms — it will appear as `[Restricted]` or `xxxxxxxx` (masked).

10. *(Optional)* Add a second column permission for **`Warranty Expiry`** column:
    - Click **+ Add column permission** again.
    - Select **Table:** `IT Asset (itam_itasset)`
    - Select **Column:** `Warranty Expiry (itam_warrantyexpiry)`
    - Set **Read:** `Allowed`, **Update:** `Allowed`, **Create:** `Allowed`
    - Click **Save**.

---

### Step 4: Create Custom Security Role - "Asset Technician"

**Purpose:** Define a security role with limited permissions for IT Asset Technicians who can view and update assets but cannot delete them.

1. In the **Power Platform Admin Center**, navigate to **Settings → Users + permissions → Security roles**.
   - You will see a list of system security roles:
     - **System Administrator** (full access)
     - **System Customizer** (can customize system)
     - **Environment Maker** (can create apps and flows)
     - **Basic User** (can use apps)
     - Any other pre-built or custom roles in your environment
   - At the top-right, click **+ New role** button.

2. A new **Create security role** dialog will open.
   - You will see a text field for the **Role Name**.
   - There may also be a **Description** field.

3. Enter the role details:
   - **Role Name:** `Asset Technician`
   - **Description:** `Can view, create, and update IT Assets; cannot delete records; restricted from sensitive financial data (Purchase Cost)`

4. Click **Create** (or **Save & Continue**).
   - The role creation page will load with multiple tabs and sections.
   - You will see tabs at the top: **Core Records**, **Customization**, **Business Management**, **IT**, etc.
   - Each tab contains specific table privilege configurations.

5. Click on the **Customization** tab.
   - This tab contains privileges for custom entities (tables) you created.
   - You should see sections for:
     - **Custom Entities** (a collapsed section showing all your custom tables)

6. In the **Custom Entities** section, locate **`IT Asset (itam_itasset)`**.
   - You may need to scroll down to find it, or search using Ctrl+F.
   - For the IT Asset table, you will see a row with the following privilege columns:
     - **Create**
     - **Read**
     - **Write** (or **Update**)
     - **Delete**
     - **Append**
     - **Append To**
     - **Assign**
     - **Share**

7. For the **IT Asset (itam_itasset)** table, set the following privileges:

   | Privilege | Setting | Reason |
   |-----------|---------|--------|
   | **Create** | `Business Unit` | Technicians can create assets but only within their own business unit |
   | **Read** | `Organization` | Technicians can view all company assets |
   | **Write** (Update) | `User` | Technicians can only update assets they own or are assigned to them |
   | **Delete** | `None` | Technicians CANNOT delete assets (only managers can) |
   | **Append** | `User` | Technicians can relate/link assets to records they own |

   **How to set each privilege:**
   - Each privilege field shows a colored circle or dropdown:
     - `None` = Red/grey circle (no access)
     - `User` = Blue circle (can access only own records)
     - `Business Unit` = Purple circle (can access own business unit records)
     - `Parent: Business Unit` = Purple with arrow (cascading access)
     - `Organization` = Green circle (can access all organization records)

   - Click on the privilege field and select the appropriate level from the dropdown or circle menu.

8. Scroll down in the **Custom Entities** section to locate **`IT Ticket (itam_itticket)`**.
   - Set the following privileges for IT Ticket:

   | Privilege | Setting | Reason |
   |-----------|---------|--------|
   | **Create** | `User` | Can only create their own tickets |
   | **Read** | `Organization` | Can view all tickets for visibility and coordination |
   | **Write** | `User` | Can only update their own tickets |
   | **Delete** | `None` | Cannot delete tickets |
   | **Append** | `User` | Can link tickets to records they own |

9. After configuring both tables, scroll to the top or bottom of the page and click **Save**.
   - You should see a confirmation message: "Security role 'Asset Technician' saved successfully."
   - The role is now created and ready to be assigned to users.

---

### Step 5: Create Custom Security Role - "Asset Manager"

**Purpose:** Define a security role with broad permissions for Asset Managers who have full CRUD (Create, Read, Update, Delete) access to both tables.

1. In **Power Platform Admin Center**, navigate to **Settings → Users + permissions → Security roles**.
   - You should see the list of roles, including the **Asset Technician** role you just created.

2. At the top-right, click **+ New role**.

3. Enter the role details:
   - **Role Name:** `Asset Manager`
   - **Description:** `Can manage IT Assets and IT Tickets; full CRUD access within organization. Responsible for asset lifecycle, ticket resolution, and financial tracking.`

4. Click **Create**.
   - The role creation page will open.

5. Click on the **Customization** tab.

6. In the **Custom Entities** section, locate and configure **`IT Asset (itam_itasset)`** with the following privileges:

   | Privilege | Setting | Reason |
   |-----------|---------|--------|
   | **Create** | `Organization` | Can create assets for any part of the organization |
   | **Read** | `Organization` | Can view all assets in the organization |
   | **Write** | `Organization` | Can update any asset record |
   | **Delete** | `Organization` | Can delete retired or obsolete assets |
   | **Append** | `Organization` | Can relate assets to any records in the organization |

7. Locate and configure **`IT Ticket (itam_itticket)`** with the following privileges:

   | Privilege | Setting | Reason |
   |-----------|---------|--------|
   | **Create** | `Organization` | Can create tickets for any requester |
   | **Read** | `Organization` | Can view all tickets for management and analytics |
   | **Write** | `Organization` | Can update any ticket (status, priority, assignment) |
   | **Delete** | `Organization` | Can delete invalid or duplicate tickets |
   | **Append** | `Organization` | Can relate tickets to any asset or component |

8. After configuring both tables, scroll to the top and click **Save**.
   - Confirmation message: "Security role 'Asset Manager' saved successfully."

---

### Step 6: Assign Roles to Test Users

**Purpose:** Assign the custom security roles to test users and verify the permissions work as expected.

1. In **Power Platform Admin Center**, navigate to **Settings → Users + permissions → Users**.
   - You will see a list of all users in your environment.
   - Each user shows their name, email, and current assigned roles.

2. Identify a **test user account** (not your own admin account).
   - If you don't have test users yet, ask your administrator to create them or use temporary test accounts.
   - For this lab, let's assume you have a user named **Test User 1** (e.g., `testuser1@yourtenant.onmicrosoft.com`).

3. Click on the **test user** to open their details.
   - You will see:
     - **User name** and **Email**
     - **Roles** section showing currently assigned roles
     - **Manage roles** option or button

4. Click **Manage roles** (or the pencil icon next to Roles).
   - A panel or dialog will appear showing available security roles in checkboxes or a list.
   - You will see:
     - System Administrator
     - System Customizer
     - Environment Maker
     - Basic User
     - **Asset Technician** (your custom role)
     - **Asset Manager** (your custom role)

5. For the first test, **check the box** next to **`Asset Technician`**.
   - Uncheck any other roles if they are selected (to test a clean role assignment).
   - Leave **`Basic User`** checked if it's already assigned (many systems require this).

6. Click **Save** to assign the role.
   - You should see a confirmation: "User roles updated successfully."

7. Now **test the Asset Technician role** in the actual application:
   - Have the test user log in to `make.powerapps.com` (or the specific environment URL).
   - Navigate to the **IT Asset Admin Console** model-driven app.
   - Verify the following:

     **Expected Behavior for Asset Technician:**
     - ✅ **Can view** IT Asset records (all assets in the organization)
     - ✅ **Can create** new asset records
     - ✅ **Can edit** asset records they own
     - ❌ **Cannot delete** any asset record (should see "Access Denied" or no delete button)
     - ✅ **Can view** IT Ticket records (all tickets)
     - ✅ **Can create** tickets
     - ❌ **Cannot edit** tickets created by others
     - ❌ **Cannot see** the **Purchase Cost** column (should appear as restricted/masked)

   - Try to delete an asset record:
     - Right-click on an asset row and select **Delete**, or use the **Delete** button if visible.
     - You should see an error message: "You do not have permission to delete this record" or similar.

8. After testing Asset Technician, **change the role to Asset Manager**:
   - Return to **Power Platform Admin Center → Settings → Users + permissions → Users**.
   - Click on the test user again and click **Manage roles**.
   - Uncheck **Asset Technician** and check **Asset Manager**.
   - Click **Save**.

9. Have the test user **refresh their browser** and test the **Asset Manager role**:
   - Navigate to the **IT Asset Admin Console** again.
   - Verify the following:

     **Expected Behavior for Asset Manager:**
     - ✅ **Can view** all IT Assets and IT Tickets
     - ✅ **Can create** assets and tickets for any part of the organization
     - ✅ **Can edit** any asset or ticket record
     - ✅ **Can delete** asset and ticket records
     - ✅ **Can see** the **Purchase Cost** column (if the column security profile is not explicitly assigned to them)

   - Try to delete an asset record:
     - You should be able to delete successfully (or see a warning, but be able to proceed).

---

### Step 7: Apply Column Security Profile to Test User

**Purpose:** Further restrict access by assigning the column security profile to specific users, preventing them from seeing sensitive financial fields.

1. Return to **Power Platform Admin Center → Settings → Users + permissions → Users**.
   - Click on a test user (e.g., test user with **Asset Manager** role).

2. Look for the **Column security profiles** section in the user's details.
   - You should see an option to **+ Add profile** or a list of assigned profiles (may be empty).

3. Click **+ Add profile** (or similar option).
   - A dialog will appear showing available column security profiles:
     - **Finance & Asset Managers Only** (the profile you created in Step 1)
     - Any other profiles in the system

4. Select **`Finance & Asset Managers Only`** profile.
   - Click the profile name or checkbox to select it.

5. Click **Save** or **Add**.
   - The profile is now assigned to this user.
   - **Result:** This user can now view the **Purchase Cost** column (and **Warranty Expiry** if you added it).

6. Create a test scenario:
   - **User A (Asset Technician):** No column security profile → Cannot see Purchase Cost
   - **User B (Asset Manager):** With Finance & Asset Managers profile → Can see Purchase Cost

7. Test the difference:
   - Have both users log in and open the same asset record.
   - User A should see the form without the Purchase Cost field (or as restricted).
   - User B should see the Purchase Cost field with the actual value visible.

---

### Step 8: Verify All Permissions with a Comprehensive Test

**Purpose:** Conduct a final test to ensure all roles and column security work correctly.

1. Create a **test asset** in the system:
   - Log in as an Admin user.
   - Open the **IT Asset Admin Console** model-driven app.
   - Create a new IT Asset record:
     - **Asset Tag:** `TEST-001`
     - **Device Model:** `Test Laptop`
     - **Category:** `Laptop`
     - **Status:** `Available`
     - **Purchase Date:** (Today's date)
     - **Warranty Expiry:** (6 months from today)
     - **Purchase Cost:** `1,500.00` (or your currency)
   - Click **Save**.

2. Create a **test ticket** in the system:
   - Create a new IT Ticket record:
     - **Ticket Title:** `TEST-TICKET-001`
     - **Description:** `Test ticket for security role verification`
     - **Priority:** `Medium`
     - **Ticket Status:** `Open`
     - **Related Asset:** Link to the TEST-001 asset
     - **Requester Email:** `testuser@yourdomain.com`
   - Click **Save**.

3. Test with **Asset Technician** user:
   - Have the Asset Technician user log in.
   - Open the **IT Asset Admin Console**.
   - View the TEST-001 record:
     - ✅ Should see all fields except **Purchase Cost**
     - Purchase Cost field should be blank or show `[Restricted]`
   - Attempt to update the **Device Model** field:
     - ✅ Should be able to edit and save
   - Attempt to delete the record:
     - ❌ Should fail with "Access Denied" or similar error
   - Open the TEST-TICKET-001:
     - ✅ Should be able to view
     - Should NOT be able to edit if created by another user

4. Test with **Asset Manager** user:
   - Have the Asset Manager user log in (without the Finance profile first).
   - Open the **IT Asset Admin Console**.
   - View the TEST-001 record:
     - ✅ Should see all fields including **Purchase Cost**
     - Purchase Cost should display the value: `1,500.00`
   - Attempt to delete the record:
     - ✅ Should be able to delete successfully

5. Test with **Asset Manager + Finance Profile**:
   - Assign the **Finance & Asset Managers Only** profile to the Asset Manager user.
   - Have them refresh the browser and open the TEST-001 record again:
     - ✅ Should still see **Purchase Cost** (access allowed by the profile)

**Time Allocation:** 60 Minutes

---

## Verification Checklist

- [ ] Column security profile **`Finance & Asset Managers Only`** created in Admin Center
- [ ] **Purchase Cost** column added to IT Asset table with column security enabled
- [ ] Column permissions assigned: Read, Update, Create all set to "Allowed"
- [ ] **Asset Technician** role created with correct table privileges:
  - [ ] IT Asset: Create (Business Unit), Read (Organization), Write (User), Delete (None)
  - [ ] IT Ticket: Create (User), Read (Organization), Write (User), Delete (None)
- [ ] **Asset Manager** role created with organization-wide privileges:
  - [ ] IT Asset: All privileges set to "Organization"
  - [ ] IT Ticket: All privileges set to "Organization"
- [ ] Test user assigned **Asset Technician** role and verified:
  - [ ] Can view all assets and tickets
  - [ ] Cannot delete any record
  - [ ] Cannot see Purchase Cost field (restricted)
- [ ] Test user assigned **Asset Manager** role and verified:
  - [ ] Can view, create, update, delete assets and tickets
  - [ ] Can see Purchase Cost field (without Finance profile)
- [ ] Column security profile assigned to test user and verified:
  - [ ] User can now see Purchase Cost field
- [ ] IT Asset Admin Console respects all role-based access controls
- [ ] No errors or unexpected behavior encountered during testing
