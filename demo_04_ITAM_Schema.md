# Demo 4: Designing the ITAM Schema

## Objectives
- Create core IT Asset table in Dataverse
- Configure columns with appropriate data types
- Understand schema naming conventions
- View OData JSON responses and API structure

## Steps

### Step 1: Create IT Asset Table
1. Open `make.powerapps.com` in your browser and ensure you are logged in with your lab credentials.
2. In the top-right corner, verify you are in your **`IT Asset Dev`** sandbox environment (not Default environment).
3. Click **Solutions** in the left navigation pane.
4. Find and click **`IT Asset and Helpdesk Hub`** to open your solution.
5. Inside the solution, click the **+ New** button at the top of the main panel.
6. From the dropdown menu, select **Table** → **Table** (choose "Table" to create a new custom table).
7. In the right panel that opens, enter the following details:
   - **Display name:** `IT Asset`
   - **Plural name:** `IT Assets` (auto-filled based on display name)
   - **Description:** `Core table for tracking IT hardware assets including laptops, monitors, and mobile devices`
8. Leave other options as default and click **Create**.
9. Wait for the table to be created (usually 5-10 seconds). You should see a confirmation message.

### Step 2: Add Columns with Appropriate Data Types
10. After the **`IT Asset`** table is created, the **Columns** view automatically opens.
11. You will see the **Primary column** `Name` already created by default. This needs to be renamed to `Asset Tag`:
    - Click on the **`Name`** column header to select it
    - Click the **...** (more options) menu next to it
    - Select **Edit** to modify the column
    - Change **Display name** from `Name` to `Asset Tag`
    - Verify **Data type** is set to **Single line of text**
    - Click **Save**

12. Now add additional columns by clicking **+ New** in the top-left of the Columns section. For each column, enter the details and click **Save**:

**Column 1: Device Model**
   - **Display name:** `Device Model`
   - **Data type:** `Single line of text`
   - **Required:** Yes (toggle the switch to enable)
   - **Description:** `The model name of the hardware device`
   - Click **Save**

**Column 2: Category**
   - **Display name:** `Category`
   - **Data type:** `Choice`
   - In the **Choices** section, click **+ New choice** and add: `Laptop`, `Monitor`, `Mobile`, `Accessory`
   - **Default choice:** Select `Laptop` as default
   - Click **Save**

**Column 3: Status**
   - **Display name:** `Status`
   - **Data type:** `Choice`
   - In the **Choices** section, click **+ New choice** and add: `Available`, `Assigned`, `In Repair`, `Retired`
   - **Default choice:** Select `Available` as default
   - Click **Save**

**Column 4: Purchase Date**
   - **Display name:** `Purchase Date`
   - **Data type:** `Date only` (not "Date and time", just date)
   - **Description:** `The date when this asset was purchased`
   - Click **Save**

**Column 5: Warranty Expiry**
   - **Display name:** `Warranty Expiry`
   - **Data type:** `Date only`
   - **Description:** `The date when the asset warranty expires`
   - Click **Save**

**Column 6: Assigned To**
   - **Display name:** `Assigned To`
   - **Data type:** `Lookup`
   - **Related table:** Select **`User`** (this is the system User table)
   - This creates a many-to-one relationship between IT Assets and Users
   - Click **Save**

### Step 3: Understand Schema Naming Conventions
13. After all columns are created, notice the internal schema names in the **Name** column (shown in parentheses or in the properties panel):
   - `Asset Tag` becomes `itam_assettag`
   - `Device Model` becomes `itam_devicemodel`
   - `Warranty Expiry` becomes `itam_warrantyexpiry`
   - etc.

14. These names follow the pattern: `[PublisherPrefix]_[ColumnName]` where:
   - **Publisher Prefix** = `itam` (defined when you created the publisher)
   - **Column Name** = The column's logical name (lowercase, no spaces)

15. This naming convention ensures:
   - Namespace isolation (no conflicts with other solutions)
   - Consistency across environments
   - Proper OData API endpoint naming

16. Point out to participants: This is why we set the publisher prefix to `itam` earlier—it now appears in every table and column name we create!

### Step 4: Add Sample Data to the Table
17. After all columns are created, click the **Data** tab (or look for a **Data grid** view).
18. Click **+ New row** to add your first asset record. Fill in the following information:

**Record 1:**
   - **Asset Tag:** `LAP-2026-001`
   - **Device Model:** `MacBook Pro 16`
   - **Category:** `Laptop`
   - **Status:** `Available`
   - **Purchase Date:** Select a date from 2 years ago (e.g., 2024-11-17)
   - **Warranty Expiry:** Select a date 60 days from today (e.g., 2027-01-16)
   - **Assigned To:** Leave blank (or select a user if testing assignment)
   - Click **Save row**

**Record 2:**
   - **Asset Tag:** `LAP-2026-002`
   - **Device Model:** `ThinkPad X1 Carbon`
   - **Category:** `Laptop`
   - **Status:** `In Repair`
   - **Purchase Date:** 2024-06-15
   - **Warranty Expiry:** 2026-12-20
   - **Assigned To:** Leave blank
   - Click **Save row**

**Record 3:**
   - **Asset Tag:** `MON-2026-005`
   - **Device Model:** `Dell UltraSharp 27-inch`
   - **Category:** `Monitor`
   - **Status:** `Available`
   - **Purchase Date:** 2023-01-10
   - **Warranty Expiry:** 2026-01-10
   - **Assigned To:** Leave blank
   - Click **Save row**

19. Verify all three records appear in the data grid with the correct information.

### Step 5: View OData JSON Response and Understand API Structure
20. Now demonstrate how this data is exposed via the OData REST API:
   - Open a new browser tab and navigate to your environment's OData endpoint. The URL format is:
   ```
   https://[environment-name].crm.dynamics.com/api/data/v9.2/itam_itassets?$select=itam_assettag,itam_devicemodel,itam_category,itam_status
   ```
   - Replace `[environment-name]` with your actual environment name (e.g., `orgd1a2b3c4d5e6f7g8h`)

21. When you navigate to this URL, you will see the **JSON response** in your browser:
```json
{
  "value": [
    {
      "@odata.type": "#Microsoft.Dynamics.CRM.itam_itasset",
      "itam_assettag": "LAP-2026-001",
      "itam_devicemodel": "MacBook Pro 16",
      "itam_category": 100000000,
      "itam_status": 100000000,
      "itam_itassetid": "a1b2c3d4-e5f6-7g8h-i9j0-k1l2m3n4o5p6"
    },
    {
      "@odata.type": "#Microsoft.Dynamics.CRM.itam_itasset",
      "itam_assettag": "LAP-2026-002",
      "itam_devicemodel": "ThinkPad X1 Carbon",
      "itam_category": 100000000,
      "itam_status": 100000001,
      "itam_itassetid": "b2c3d4e5-f6g7-8h9i-j0k1-l2m3n4o5p6q7"
    }
  ]
}
```

22. Explain the key parts of the JSON response:
   - **`value` array:** Contains all records returned
   - **`@odata.type`:** Shows the entity type (in this case, `itam_itasset`)
   - **Column values:** Each column appears with its schema name (e.g., `itam_assettag`, `itam_devicemodel`)
   - **Choice field values:** Appear as integers (100000000, 100000001) representing the choice option index
   - **Record ID:** Each record has a GUID (`itam_itassetid`) for unique identification

23. This demonstrates that:
   - **Data is queryable via REST API** — Any external system can fetch this data
   - **Dataverse applies security** — Users can only see records they have permission to access
   - **Formulas and calculations happen server-side** — Not just in the UI
   - **Choice values are encoded** — The API uses numeric codes that map to choice labels

24. Show the participants how to modify the query:
   - To filter only `Available` assets: add `&$filter=itam_status eq 100000000`
   - To order by Asset Tag: add `&$orderby=itam_assettag asc`
   - To get only 2 records: add `&$top=2`

**Time Allocation:** 15 Minutes
