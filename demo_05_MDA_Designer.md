# Demo 5: Model-Driven App Designer

## Objectives
- Create model-driven app from Dataverse tables
- Customize main forms and organize sections
- Create custom views and charts
- Understand app designer capabilities

## Steps

### Step 1: Create Model-Driven App
1. Navigate back to the **`IT Asset and Helpdesk Hub`** solution in `make.powerapps.com`.
2. Ensure you are viewing the solution contents (you should see the IT Asset and IT Ticket tables listed).
3. Click the **+ New** button at the top of the page.
4. From the dropdown menu, select **App** → **Model-driven app**.
5. A new page will open with the **Model-driven app designer**. Enter these details in the app creation dialog:
   - **Name:** `IT Asset Admin Console`
   - **Description:** `Administrative portal for IT operations to manage assets, track tickets, and monitor hardware lifecycle`
6. Click **Create** to generate the new app structure.
7. Wait for the app designer to fully load (usually 10-15 seconds). You will see the app designer with a navigation panel on the left.

### Step 2: Add Dataverse Tables to App Navigation
8. In the **Model-driven app designer**, locate the left sidebar showing the **Navigation** structure.
9. You should see an empty navigation tree. Click **+ Add page** at the top of the navigation section.
10. A dialog will appear asking you to select the page type. Choose **Dataverse table** (this creates a page that lists and manages records).
11. In the next screen, you will see a list of available tables. Find and **check the boxes** for:
    - ✓ **IT Asset** (this adds a page for managing IT Asset records)
    - ✓ **IT Ticket** (this adds a page for managing IT Ticket records)
12. Click **Add** to include both tables in the app navigation.
13. You should now see both tables listed in the left navigation panel:
    - **IT Asset** (with an icon and navigation link)
    - **IT Ticket** (with an icon and navigation link)

### Step 3: Customize Main Form for IT Asset Table
14. In the left navigation, right-click on **IT Asset** (or click the **...** menu next to it).
15. Select **Edit table** or **Customize forms** to open the table customization interface.
16. Look for and click on **Main form** in the forms list (this is the default form used when opening a record).
17. The form designer will open in the center panel showing the current form layout.
18. You should see sections already on the form. Now organize them by **dragging and rearranging**:

**Step 3a: Create/Reorganize "Device Info" Section**
   - If not already present, click **+ New section** in the form designer
   - Set the **Section name** to `Device Information`
   - In this section, add/drag these fields:
     - `Asset Tag` (the unique identifier for the device)
     - `Device Model` (the manufacturer and model name)
     - `Category` (Laptop, Monitor, Mobile, etc.)
   - Arrange these fields vertically in a logical order

**Step 3b: Create/Reorganize "Assignment & Warranty" Section**
   - Click **+ New section** to create another section
   - Set the **Section name** to `Assignment & Warranty`
   - In this section, add/drag these fields:
     - `Assigned To` (shows which employee the device is assigned to)
     - `Status` (Current status: Available, In Repair, etc.)
     - `Warranty Expiry` (Shows when warranty expires)
     - `Purchase Date` (Shows when device was purchased)
   - Arrange these fields in a logical order for quick visibility

19. As you add fields, you can:
   - **Change column layout** — Make some fields wider than others
   - **Add labels and descriptions** — Help users understand each field
   - **Set read-only fields** — Prevent accidental modifications to key data
   - **Add field-level security** — Restrict visibility based on roles

20. Click **Save** to persist all form changes.
21. Click **Publish** to make the form changes live (users will see these changes next time they open the app).

### Step 4: Create Custom View "Warranties Expiring Soon"
22. While still in the app designer, click on **IT Asset** in the left navigation.
23. Look for a **Views** section or option to manage table views.
24. Click **+ New view** or **Create a new view** to create a custom view.
25. Name the view: `Warranties Expiring Soon`
26. Set up the **columns to display**:
   - **Asset Tag** (primary column for identification)
   - **Device Model** (what device it is)
   - **Assigned To** (who has it)
   - **Warranty Expiry** (most important — the warranty date)
   - **Status** (current status)

27. Now add **filters** to show only assets expiring soon:
   - Click **Edit filters** or **Filter rows**
   - Add a filter condition:
     - **Column:** `Warranty Expiry`
     - **Operator:** `is less than or equal to` (or `is within`)
     - **Value:** Select a date range function that equals "today + 30 days"
   - This filter ensures the view only shows assets with warranties expiring within the next month

28. Click **Save** and **Publish** to make this view available.
29. Explain to participants: "This view helps IT administrators quickly identify assets needing warranty renewals or replacements before they expire."

### Step 5: Add Interactive Chart "Tickets by Priority"
30. While still in the app designer, click on **IT Ticket** in the left navigation.
31. Look for **Charts** section and click **+ New chart** or **Add chart**.
32. Name the chart: `Tickets by Priority`
33. Configure the chart properties:
   - **Chart type:** Select **Bar chart** (shows counts as vertical or horizontal bars)
   - **X-axis (Category):** Select **Priority** (from IT Ticket table)
   - **Y-axis (Value):** Select **Count of records** (this counts how many tickets for each priority level)
34. The chart will automatically show:
   - X-axis: `Low`, `Medium`, `High`, `Critical`
   - Y-axis: Number of tickets in each priority category

35. This provides a quick visual dashboard showing ticket distribution by severity:
   - **High bars** = Many critical/high-priority tickets (attention needed)
   - **Low bars** = Fewer low-priority tickets (backlog can be deferred)

36. Click **Save** and **Publish**.

### Step 6: Publish the App and Test Live
37. After all customizations are complete, look for the **Save** button at the top of the app designer.
38. Click **Save** to save all app configuration changes.
39. Click **Publish** (or **Publish changes**) to push all customizations to the production environment.
   - Publishing typically takes 30-60 seconds
   - You should see a confirmation message when complete

40. Click **Play** (or **Preview**) to open the app in live mode and test:
   - **Navigation:** Verify you can click on **IT Asset** and **IT Ticket** in the navigation menu
   - **Main Form:** Click on an IT Asset record and verify the form displays correctly with the Device Information and Assignment & Warranty sections organized as designed
   - **Custom View:** Navigate to the **Warranties Expiring Soon** view and verify it displays only assets with warranties expiring soon
   - **Chart:** Look for the **Tickets by Priority** chart and verify it shows bars representing ticket counts by priority level

41. Test interactions:
   - Try opening a record and editing a field
   - Try filtering or sorting in a view
   - Verify the chart updates as you create/modify test tickets

42. Close the preview (click the back arrow or close the preview tab) to return to the designer.

**Time Allocation:** 15 Minutes
