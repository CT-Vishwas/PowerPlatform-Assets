# Lab 14: Self-Service "Request a Laptop" Form App

## Objectives
- Build a user-facing request form
- Teach Edit Forms and form lifecycle functions (NewForm, SubmitForm)
- Implement user context capture and data submission

## Steps

### Step 1: Create Canvas App
1. Inside your solution, click **+ New → App → Canvas app** → **Tablet** layout.
2. Name it `Laptop Request Portal`.
3. In the **Data** pane, click **+ Add data** and add the **`IT Tickets`** table.

### Step 2: Design Request Portal
4. Insert a **Header Label** with text `"HCL IT Hardware Request Portal"`.
5. Insert an **Edit Form** (`Insert → Edit form`) and set its **Data source** to **`IT Tickets`**.
6. Click **Edit fields** in the right pane and include:
   - `Ticket Title`
   - `Description`
   - `Priority`
   - `Related Asset`
   - `Requester Email`

### Step 3: Auto-Populate User Context
7. Select the **`Screen1`** object → set its **`OnVisible`** property to:
```powerfx
NewForm(Form1)
```
8. Unlock the **`Requester Email`** data card (select card → right pane **Advanced → Unlock**).
9. Set the text input's **`Default`** property to:
```powerfx
User().Email
```

### Step 4: Wire Submit Button
10. Insert a **Button** with `Text`: `"Submit Request"`.
11. Set its **`OnSelect`** to:
```powerfx
SubmitForm(Form1)
```
12. Select **`Form1`** → set its **`OnSuccess`** property to:
```powerfx
Notify("Request submitted to IT Support!", NotificationType.Success); ResetForm(Form1); NewForm(Form1)
```

### Step 5: Test
13. Preview the app, fill in a title and priority.
14. Click **Submit Request**.
15. Verify the new row appears in your Dataverse `IT Tickets` table.

**Time Allocation:** 25 Minutes
