# Lab 10: Formula Columns (Power Fx) & Auditing History

## Objectives
- Implement Power Fx formula columns in Dataverse
- Enable field-level audit logging for compliance
- Track data changes and user actions

## Steps

### Step 1: Create Power Fx Formula Column
1. Open the **`IT Asset`** table → **+ New column**.
2. Display Name: `Warranty Health`, Data Type: **`Formula`** (Power Fx).
3. Enter the formula:
```powerfx
If(
    IsBlank('Warranty Expiry'), "Unknown",
    'Warranty Expiry' < Today(), "Expired - Action Needed",
    'Warranty Expiry' <= DateAdd(Today(), 30, TimeUnit.Days), "Expiring Soon",
    "Healthy"
)
```
4. Click **Save**. Note: Power Fx Formula columns evaluate instantaneously on read (unlike classic Calculated columns).

### Step 2: Enable Audit Logging
5. Open **`IT Asset` → Properties** → expand **Advanced options** → check **Audit changes to its data** → **Save**.
6. Go to **Schema → Columns → `Status`** → expand **Advanced options** → ensure **Enable auditing** is checked.

### Step 3: Test Audit Trail
7. Change a laptop's `Status` from `Available` to `In Repair`, then change it to `Retired`.
8. Open the record in your Model-Driven App → click **Related → Audit History**.
9. Verify the exact timestamp, user, old value, and new value trail.

**Time Allocation:** 20 Minutes
