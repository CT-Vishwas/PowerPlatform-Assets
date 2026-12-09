# Lab 5: Relational Modeling, Alternate Keys & Cascade Rules

## Objectives
- Implement database-level uniqueness using Alternate Keys
- Configure parent-child referential integrity with Cascade behaviors
- Understand key constraints in Dataverse

## Steps

### Step 1: Create Parent Vendor Table
1. Open `make.powerapps.com` → go to your **`IT Asset and Helpdesk Hub`** solution → **+ New → Table → Table**.
2. Create **IT Vendor** table (`itam_itvendor`) with Primary Column: `Vendor Name`.
3. Add columns:
   - `Vendor Code` (Single line of text, Required) — e.g., `VND-DELL`, `VND-LENOVO`
   - `Support Email` (Single line of text, Format: Email)

### Step 2: Configure Alternate Key
4. Open the **`IT Vendor`** table → **Schema → Keys → + New key**.
5. Display Name: `Unique Vendor Code`, check **`Vendor Code`**, click **Save**.
6. This creates a unique database index and enables `UPSERT` operations via OData APIs.

### Step 3: Create Cascade Relationship
7. Open your **`IT Asset`** table → **Schema → Columns → + New column**.
8. Display Name: `Hardware Vendor`, Data Type: **`Lookup`**, Related Table: **`IT Vendor`**.
9. Expand **Advanced options** → open **Relationship** settings → change **Delete** behavior to **Restrict**.
10. This prevents accidental deletion of vendors with active linked assets.

### Step 4: Test Constraints
11. Add two vendors (e.g., `Dell India` with code `VND-DELL`).
12. Try adding a second row with duplicate `VND-DELL` code — verify the duplicate-key error.
13. Link a laptop to `Dell India`, then try deleting it — verify Dataverse blocks the deletion.
14. Inspect the OData API response in the browser.

**Time Allocation:** 25 Minutes
