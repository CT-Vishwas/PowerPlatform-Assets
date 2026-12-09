# Lab 15: Employee Self-Service Portal

## Objectives
- Build a user-friendly frontend app for employees
- Enable employees to view assets and report issues
- Implement form submission workflow

## Steps

### Step 1: Create Canvas App
1. Inside `IT Asset and Helpdesk Hub`, click **+ New → App → Canvas app**.
2. Choose **Tablet** layout.
3. Name it `Employee IT Portal`.

### Step 2: Connect Data Sources
4. In the **Data** pane, click **+ Add data**.
5. Add **IT Assets** and **IT Tickets**.

### Step 3: Build Home Screen
6. Add a **Vertical Gallery** showing `IT Assets` with columns:
   - `Asset Tag`
   - `Device Model`
   - `Status`

7. Add a **Report Issue** button that:
   - Stores `Set(varAsset, ThisItem)`
   - Navigates to `TicketScreen`

### Step 4: Build Ticket Screen
8. Create **Screen 2 (`TicketScreen`)**:
   - Add text input for `Title`
   - Add text input for `Description`
   - Add dropdown for `Priority` (`Low`, `Medium`, `High`, `Critical`)

9. Add a **Submit** button using:
```powerfx
Patch('IT Tickets', Defaults('IT Tickets'), {
    'Ticket Title': txtTitle.Value,
    'Description': txtDesc.Value,
    'Priority': ddPriority.Selected.Value
})
```

### Step 5: Publish & Test
10. Click **Save** and **Publish**.
11. Test by filling in the form and submitting.

**Time Allocation:** 60 Minutes
