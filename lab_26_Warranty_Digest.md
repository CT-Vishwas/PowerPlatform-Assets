# Lab 26: Scheduled Warranty Expiry Digest with OData Filtering & HTML Tables

**Objective:** Build a scheduled batch-processing flow that queries Dataverse using server-side OData filters, formats records into a clean HTML table, and emails a weekly summary report.

## Prerequisites

* A Dataverse table named **`IT Assets`** (`itam_itasset`) with columns: `Asset Tag`, `Device Model`, `Status`, and `Warranty Expiry` (Date).

## Steps

### Step 1: Create a Scheduled Cloud Flow
1. Inside your solution, click **+ New → Automation → Cloud flow → Scheduled**.
2. Flow Name: `ITAM - Weekly Warranty Expiry Digest`.
3. Set **Repeat every** `1` `Week` (e.g., Monday at 8:00 AM) → click **Create**.

### Step 2: Calculate the 30-Day Lookahead Date
4. Click **+ New step** → search for **Data Operation** → select **Compose**.
5. Rename the step to `Compose - Target Date`.
6. In **Inputs**, click the **Expression** (`fx`) tab and enter:
```powerfx
addDays(utcNow(), 30, 'yyyy-MM-dd')
```
7. Click **OK**.

### Step 3: Query Expiring Assets from Dataverse
8. Click **+ New step** → **Microsoft Dataverse — List rows**.
9. **Table name:** `IT Assets`
10. Expand **Show advanced options**:
11. **Select columns:** `itam_assettag,itam_devicemodel,itam_warrantyexpiry` *(improves performance by fetching only required fields)*
12. **Filter rows:**
```odata
itam_warrantyexpiry le @{outputs('Compose_-_Target_Date')} and itam_warrantyexpiry ne null
```

### Step 4: Check if Any Expiring Assets Were Found
13. Add a **Condition** control.
14. Left box (Expression tab): `length(outputs('List_rows')?['body/value'])`
15. Operator: `is greater than`
16. Right box: `0`

### Step 5: Format Results into an HTML Table (Inside "If Yes")
17. Add **Data Operation — Create HTML table**.
18. **From:** Select **`value`** from the `List rows` step.
19. **Columns:** Switch to `Custom` and map clean headers:
    - `Asset Tag` → `item()?['itam_assettag']`
    - `Device Model` → `item()?['itam_devicemodel']`
    - `Warranty Expiry` → `item()?['itam_warrantyexpiry']`

### Step 6: Email the Executive Report
20. Add **Office 365 Outlook — Send an email (V2)** below the HTML table step.
21. **To:** Your test admin email.
22. **Subject:** `Action Required: IT Assets Expiring Within 30 Days`
23. **Body:** Add introductory text and insert the **`Output`** from `Create HTML table`.

### Step 7: Save and Test
24. Click **Save** → **Test → Manually → Run flow**.
25. Inspect the run history and verify the formatted table arrives in your inbox.

**Time Allocation:** 25 Minutes
