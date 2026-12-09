# Lab 4: Build Core Dataverse Tables

## Objectives
- Implement relational data foundation for IT Asset Management
- Create core tables with appropriate columns and relationships
- Seed sample data for testing

## Steps

### Step 1: Create IT Asset Table
1. Inside `IT Asset and Helpdesk Hub`, click **+ New → Table → Table**.
2. Name: **`IT Asset`** with Primary Column: `Asset Tag`.
3. Add columns:
   - `Device Model` (Single line of text, Required)
   - `Category` (Choice: Laptop/Monitor/Mobile)
   - `Status` (Choice: Available/Assigned/In Repair)
   - `Warranty Expiry` (Date)
   - `Assigned To` (Lookup to User)
4. Click **Save**.

### Step 2: Create IT Ticket Table
5. Click **+ New → Table → Table**.
6. Name: **`IT Ticket`** with Primary Column: `Ticket Title`.
7. Add columns:
   - `Description` (Multiline text)
   - `Priority` (Choice: Low/Medium/High/Critical)
   - `Ticket Status` (Choice: Open/Pending Approval/Resolved)
   - `Related Asset` (Lookup to IT Asset)
8. Click **Save**.

### Step 3: Seed Sample Data
9. Open the **`IT Asset`** table → **Data** grid.
10. Add 4 sample records:
    - `LAP-101 | MacBook Pro 16 | Assigned`
    - `LAP-102 | ThinkPad X1 Carbon | Available`
    - `MON-205 | Dell UltraSharp 27 | In Repair`
    - `LAP-103 | HP Pavilion | Available`
11. Add 2 sample tickets in the **`IT Ticket`** table.

**Time Allocation:** 45 Minutes
