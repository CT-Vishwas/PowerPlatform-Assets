# Lab 6: Relationships, Business Rules & Formulas

## Objectives
- Configure cascade delete behavior for referential integrity
- Implement server-side calculations
- Create rollup aggregations
- Build data validation rules

## Steps

### Step 1: Set Cascade Delete Behavior
1. Open the **IT Ticket** table.
2. Go to **Schema → Relationships**.
3. Find the 1:N relationship between `IT Asset` and `IT Ticket`.
4. Click to open and set Delete behavior to **Restrict**.
5. Click **Save**.

### Step 2: Create Calculated Column
6. Open the **`IT Asset`** table → **+ New column**.
7. Display Name: `Warranty Remaining (Days)`.
8. Data Type: **`Whole number`**, Behavior: **`Calculated`**.
9. Set formula to calculate days remaining until `Warranty Expiry`.
10. Click **Save**.

### Step 3: Create Rollup Column
11. Open the **`IT Asset`** table → **+ New column**.
12. Display Name: `Total Tickets Logged`.
13. Data Type: **`Whole number`**, Behavior: **`Rollup`**.
14. Configure to count child `IT Tickets`.
15. Click **Save**.

### Step 4: Create Business Rule
16. Open the **`IT Ticket`** table → **Business rules → + Add business rule**.
17. Create rule: *If `Priority` equals `Critical`, set `Ticket Status` to `Pending Approval`*.
18. Click **Save** and **Activate**.

**Time Allocation:** 40 Minutes
