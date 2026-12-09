# Lab 8: IT Admin Model-Driven App with Charts & Business Rules

## Objectives
- Create enterprise back-office applications declaratively
- Implement business rules for data validation
- Add interactive charts and views

## Steps

### Step 1: Create Business Rule
1. Inside your solution, open the **`IT Ticket`** table.
2. Click **Business rules → + Add business rule**.
3. Name: `Require Description for High Priority`.
4. **Condition:** Set Field = `Priority`, Operator = `Equals`, Value = `High` (or `Critical`).
5. **Action (True branch):** Drag **Set Business Required** onto the canvas.
6. Set Field = `Description`, Status = `Business Required`.
7. Click **Save** and **Activate**.

### Step 2: Build Model-Driven App
8. Inside your solution, click **+ New → App → Model-driven app**.
9. Name it `IT Operations Command Center`.
10. Click **+ Add page → Dataverse table**.
11. Select **`IT Asset`** and **`IT Ticket`** → click **Add**.

### Step 3: Enable Charts & Views
12. Select **`IT Tickets`** in the navigation tree.
13. Ensure **Show charts** is enabled in the top command bar.
14. Click **Save** and **Publish**, then click **Play**.

### Step 4: Test
15. Create a new ticket in the app.
16. Change `Priority` to `High`.
17. Watch the red required asterisk (`*`) appear automatically on `Description` — zero code written!

**Time Allocation:** 25 Minutes
