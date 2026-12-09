# Lab 7: IT Asset Admin Console

## Objectives
- Build a back-office management portal for IT Operations
- Create model-driven app with Dataverse tables
- Customize forms and views

## Steps

### Step 1: Create Model-Driven App
1. Open your solution `IT Asset and Helpdesk Hub` in `make.powerapps.com`.
2. Click **+ New → App → Model-driven app**.
3. Name it `IT Asset Admin Console`.

### Step 2: Add Dataverse Tables
4. Click **+ Add page → Dataverse table**.
5. Select **`IT Asset`** and **`IT Ticket`**.
6. Click **Add**.

### Step 3: Customize Main Form
7. Customize the **`IT Asset` Main Form** to display:
   - `Asset Tag`
   - `Device Model`
   - `Category`
   - `Status`
   - `Warranty Expiry`
   - `Assigned To`

### Step 4: Create Custom View
8. Create a custom **`IT Ticket` View** filtered to `Ticket Status != Resolved`.

### Step 5: Publish & Test
9. Click **Save** and **Publish**.
10. Test creating/editing records in the live app!

**Time Allocation:** 45 Minutes
