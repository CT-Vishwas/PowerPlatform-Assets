# Demo 6: Employee Self-Service Canvas App

## Objectives
- Create canvas app connected to Dataverse
- Implement gallery with dynamic filtering
- Build form submission workflow
- Understand data binding and formulas

## Steps

### Step 1: Create Canvas App from Scratch
1. Navigate back to the **`IT Asset and Helpdesk Hub`** solution in `make.powerapps.com`.
2. Click the **+ New** button at the top.
3. From the dropdown menu, select **App** → **Canvas app**.
4. A dialog will appear asking you to choose a **Layout**:
   - Select **Tablet** (this gives you a 1024x768 screen size, good for internal apps)
   - Alternatively, you could select **Phone** for mobile-first design
5. Enter the **App name:** `Employee IT Portal`
6. Click **Create**.
7. The Canvas App Designer will open with a blank tablet-sized canvas.
8. You should see three main areas:
   - **Left panel:** Screen/component tree and properties
   - **Center:** The blank canvas where you design the UI
   - **Right panel:** Properties and data sources

### Step 2: Connect Dataverse Data Sources to the Canvas App
9. In the **right panel**, click on the **Data** tab (or look for the data icon).
10. Click **+ Add data** to add a Dataverse table as a data source.
11. A search box will appear. Type `IT Asset` and click on **IT Assets** table to add it.
   - This establishes a connection so you can display and filter IT Asset records
12. Click **+ Add data** again.
13. Type `IT Ticket` and click on **IT Tickets** table to add it.
   - Now both tables are available as data sources in your app

14. Verify both data sources appear in the **Data** panel:
   - ✓ **IT Assets**
   - ✓ **IT Tickets**

### Step 3: Design the Home Screen (Browse Hardware)
15. The **Screen1** (default screen) is now your **HomeScreen** where employees will view their assigned devices.
16. Add a **Title Label** at the top of the screen:
   - Click **Insert** in the top menu → select **Text** → select **Label**
   - Drag it to the top of the screen to create a header
   - Set the **Text** property to: `"My IT Assets & Support Hub"`
   - Set **Font size** to `24` and make it **Bold**
   - Set **Color** to your brand color (e.g., dark blue)

17. Add a **Subtitle/Instructions Label**:
   - Insert another Label below the title
   - Set the **Text** property to: `"View your assigned devices and report issues"`
   - Set **Font size** to `14`
   - Set **Color** to gray

18. Now add a **Vertical Gallery** to display IT Assets:
   - Click **Insert** in the top menu → select **Gallery** → select **Vertical gallery**
   - Drag it to the center of the screen, below the labels
   - Resize it to fill most of the screen (leaving room for buttons below)

19. Configure the gallery data source and layout:
   - With the gallery selected, in the **right panel**, find the **Data** property
   - Click **Select a data source** and choose **IT Assets**
   - The gallery will now display IT Asset records
   - In the gallery properties, find **Layout** and select: **Title, subtitle, and body**
     - This template shows three lines of text per record

20. Map the gallery fields to display the right data:
   - **Title field:** Set to `ThisItem.'Asset Tag'`
   - **Subtitle field:** Set to `ThisItem.'Device Model'`
   - **Body field:** Set to `ThisItem.'Status'`

21. The gallery now displays each IT Asset with:
   - **Top line:** The asset tag (e.g., "LAP-2026-001")
   - **Middle line:** The device model (e.g., "MacBook Pro 16")
   - **Bottom line:** Current status (e.g., "Available")

22. Test the gallery by clicking **Preview** (or pressing F5). You should see your sample IT Asset records appear in the gallery.

### Step 4: Add "Report Issue" Button to Gallery Items
23. Exit preview mode (click the **X** or press Escape).
24. Add a **Button** inside the gallery item template:
   - In the gallery, click on a gallery item record
   - You should see the template elements (Title, Subtitle, Body labels)
   - Right-click and select **Edit template** to customize the gallery item template
   - Click **Insert** → select **Button**
   - Drag the button below the gallery item data
   - Set the button **Text** to: `"Report Issue"`
   - Set the button **Color** to something noticeable (e.g., orange or red)

25. Configure the button's **OnSelect** action to store the selected asset and navigate to a ticket form:
   - With the button selected, in the **right panel**, find the **OnSelect** property
   - Click in the formula bar and enter this formula:
```powerfx
Set(varSelectedAsset, ThisItem); 
Navigate(TicketScreen, ScreenTransition.Fade)
```
   - This formula:
     - **`Set(varSelectedAsset, ThisItem)`** — Stores the currently selected gallery item (the asset record) in a variable
     - **`Navigate(TicketScreen, ScreenTransition.Fade)`** — Navigates to the TicketScreen with a fade transition animation
   - Press Enter to save the formula

26. Exit the gallery template edit mode (click **Edit template** again or click outside the template).
27. Test the button by clicking **Preview** and clicking "Report Issue" on one of the asset items.

### Step 5: Create Ticket Submission Screen
28. Exit preview mode.
29. Create a new screen for ticket submission:
   - Click **New screen** or the **+** button in the left Screen panel
   - Name this new screen: `TicketScreen` (by clicking the screen name and editing)

30. Add a **Back button** to return to HomeScreen:
   - Click **Insert** → select **Button** (or use the **Back** button control)
   - Set the **Text** to: `"← Back to Assets"`
   - Set the **OnSelect** property to: `Navigate(HomeScreen)`

31. Add a **Title label** for the form:
   - Insert a **Label** at the top
   - Set **Text** to: `"Report IT Issue"`
   - Set **Font size** to `20` and make it **Bold**

32. Add a **Text Input** for the ticket title:
   - Click **Insert** → select **Input** → select **Text input**
   - Drag it below the title
   - Set the **Hint text** (placeholder) to: `"Brief description of the issue"`
   - In the left panel, rename this control to: `txtTitle`
   - Above the input, add a **Label** that says: `"Issue Title (Required)"`

33. Add a **Multi-line Text Input** for the issue description:
   - Click **Insert** → select **Input** → select **Text input** again
   - Drag it below the title input
   - Set the **Mode** to: `Multiline`
   - Increase the **Height** so it's larger (e.g., 150 pixels)
   - Set the **Hint text** to: `"Describe the issue in detail..."`
   - Rename this control to: `txtDesc`
   - Add a **Label** above it that says: `"Issue Description (Required)"`

34. Add a **Dropdown** for Priority selection:
   - Click **Insert** → select **Input** → select **Dropdown**
   - Drag it below the description input
   - Rename this control to: `ddPriority`
   - Set the **Items** property to this formula:
```powerfx
["Low", "Medium", "High", "Critical"]
```
   - Set the **Default** value to: `"Medium"`
   - Add a **Label** above it that says: `"Priority Level"`

35. Add a **Submit button** to create the ticket:
   - Click **Insert** → select **Button**
   - Set the **Text** to: `"Submit Ticket"`
   - Set the button **Color** to green (indicates a positive action)
   - Set the **OnSelect** property to this formula:
```powerfx
Patch(
    'IT Tickets',
    Defaults('IT Tickets'),
    {
        'Ticket Title': txtTitle.Value,
        Description: txtDesc.Value,
        'Requester Email': User().Email,
        'Related Asset': varSelectedAsset,
        'Ticket Status': 'Ticket Status (IT Tickets)'.Open,
        Priority: Switch(
            ddPriority.Selected.Value,
            "Low", 'Priority (IT Tickets)'.Low,
            "Medium", 'Priority (IT Tickets)'.Medium,
            "High", 'Priority (IT Tickets)'.High,
            'Priority (IT Tickets)'.Critical
        )
    }
);
Notify("✓ IT Ticket logged successfully!", NotificationType.Success, 3000);
Reset(txtTitle);
Reset(txtDesc);
Reset(ddPriority);
Navigate(HomeScreen)
```

   - **Explanation of this formula:**
     - **`Patch('IT Tickets', Defaults('IT Tickets'), {...})`** — Creates a new IT Ticket record with the specified field values
     - **`'Ticket Title': txtTitle.Value`** — Uses the value from the title text input
     - **`'Requester Email': User().Email`** — Automatically captures the current user's email
     - **`'Related Asset': varSelectedAsset`** — Links the ticket to the asset selected earlier
     - **`'Ticket Status': 'Ticket Status (IT Tickets)'.Open`** — Sets status to "Open" initially
     - **`Priority: Switch(...)`** — Converts the dropdown selection to the appropriate choice value
     - **`Notify(...)`** — Shows a success message for 3 seconds
     - **`Reset(...)`** — Clears the form fields after submission
     - **`Navigate(HomeScreen)`** — Returns the user to the main screen

36. Add a **Cancel button** (optional) to discard the form:
   - Insert another **Button**
   - Set **Text** to: `"Cancel"`
   - Set **OnSelect** to: `Navigate(HomeScreen)`
   - Set **Color** to gray

### Step 6: Test the Complete Workflow
37. Click **Save** at the top to save your app.
38. Click **Preview** (or press F5) to enter preview/test mode.
39. Test the entire workflow:

**Test Scenario 1: Navigate to Ticket Form**
   - On **HomeScreen**, you should see the gallery of IT Assets
   - Click the **Report Issue** button on one of the assets
   - Verify you navigate to **TicketScreen** with a fade animation

**Test Scenario 2: Fill and Submit a Ticket**
   - On **TicketScreen**, fill in the form:
     - **Issue Title:** `"Laptop keyboard not working"`
     - **Issue Description:** `"The spacebar is stuck and sometimes doesn't register key presses. I've tried cleaning it but the issue persists."`
     - **Priority:** Select `"High"`
   - Click **Submit Ticket**
   - Verify:
     - A success notification appears (green checkmark message)
     - The form clears
     - You return to **HomeScreen**

**Test Scenario 3: Verify Data in Dataverse**
   - Exit the app preview
   - Navigate to your Dataverse environment
   - Open the **IT Tickets** table
   - Find the ticket you just created and verify all fields populated correctly:
     - Ticket Title, Description, Priority, Status
     - Requester Email shows your email
     - Related Asset links to the asset you selected

40. If everything works as expected, click **Save** and **Publish** to make the app live for other users.

**Time Allocation:** 15 Minutes

---

## Troubleshooting Tips

**If gallery doesn't show records:**
- Verify data sources are connected (check Data panel)
- Ensure IT Asset table has sample records
- Check the gallery's **Items** formula is set to the IT Assets table

**If button navigation doesn't work:**
- Verify screen names are spelled correctly in Navigate() formula
- Check that TicketScreen actually exists
- Review formula syntax in OnSelect property

**If Patch() doesn't create a record:**
- Verify field names match the actual Dataverse column names
- Ensure choice values are correct (use the numeric codes if needed)
- Check user has permission to create IT Ticket records
- Review any validation rules on the IT Tickets table

**If User().Email is empty:**
- Verify you're logged in with an Azure AD account
- Some test accounts may not have email configured
- Use User().FullName as an alternative if needed
