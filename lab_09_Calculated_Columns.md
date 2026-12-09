# Lab 9: Server-Side Logic — Calculated & Rollup Columns

## Objectives
- Implement server-side calculations for data consistency
- Create rollup columns for child-record aggregations
- Offload spreadsheet-style math to Dataverse engine

## Steps

### Step 1: Create Calculated Column
1. Open the **`IT Asset`** table → **Schema → Columns → + New column**.
2. Display Name: `Warranty Days Remaining`, Data Type: **`Whole number`**, Behavior: **`Calculated`**.
3. Click **Save and edit** → Enter formula in Calculation editor:
   - **Condition:** `If Warranty Expiry contains data`
   - **Action:** `DIFFINDAYS(Now(), itam_warrantyexpiry)`
4. Click **Save and close**.

### Step 2: Create Rollup Column
5. Open the **`IT Asset`** table → **+ New column**.
6. Display Name: `Open Tickets Count`, Data Type: **`Whole number`**, Behavior: **`Rollup`**.
7. Click **Save and edit** → Configure in Rollup editor:
   - **Related Entity:** `IT Tickets (Related Asset)`
   - **Filter:** `Ticket Status` *Does not equal* `Resolved`
   - **Aggregation:** `COUNT of IT Ticket`
8. Click **Save and close**.

### Step 3: Test Calculations
9. Open the **`IT Asset`** data view (or your Model-Driven App).
10. Add both columns to the view.
11. Set a `Warranty Expiry` date 60 days out.
12. Click the calculator icon next to `Open Tickets Count` → **Recalculate** to verify server-side math.

**Time Allocation:** 25 Minutes
