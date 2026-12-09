# Lab 25: Automated High-Priority Ticket Escalation & Approval Flow

**Objective:** Build an event-driven cloud flow triggered by Dataverse record creation that routes critical IT tickets for manager approval and updates record status automatically.

## Prerequisites

* A Dataverse table named **`IT Tickets`** (`itam_itticket`) containing columns: `Ticket Title`, `Description`, `Priority` (Choice: `Low`, `Medium`, `High`, `Critical`), `Ticket Status` (Choice: `Open`, `In Progress`, `Resolved`), and `Requester Email`.
* All flows should be created inside your **Solution** (`make.powerapps.com` → **Solutions** → open your solution).

## Steps

### Step 1: Create an Automated Cloud Flow
1. Inside your solution, click **+ New → Automation → Cloud flow → Automated**.
2. Flow Name: `ITAM - High Priority Ticket Escalation`.
3. Search for and select the trigger: **Microsoft Dataverse — When a row is added, modified or deleted**.
4. Click **Create**.

### Step 2: Configure the Dataverse Trigger
5. **Change type:** `Added`
6. **Table name:** `IT Tickets`
7. **Scope:** `Organization`
8. *(Optional optimization)* Expand **Show advanced options** and add a **Filter rows** OData condition so the flow only fires for High or Critical tickets (replace `<HighValue>` with your choice integer, e.g., `itam_priority eq 100000002`).

### Step 3: Add an Approval Step
9. Click **+ New step** → search for **Approvals** → select **Start and wait for an approval**.
10. **Approval type:** `Approve/Reject - First to respond`
11. **Title:** `Urgent IT Ticket Approval: ` *(insert dynamic content `Ticket Title` from the trigger)*
12. **Assigned to:** Enter your test admin email address.
13. **Details:** Include `Description` and `Requester Email` using dynamic content.

### Step 4: Evaluate the Approval Outcome
14. Click **+ New step** → add a **Condition** control.
15. Left box: Select **`Outcome`** (from the Approval step).
16. Operator: `is equal to`
17. Right box: `Approve`

### Step 5: Configure the "If Yes" Branch (Approved)
18. Click **Add an action** inside **If yes** → **Microsoft Dataverse — Update a row**.
19. **Table name:** `IT Tickets`
20. **Row ID:** Select the unique identifier **`IT Ticket`** from the trigger.
21. Set **Ticket Status** to `In Progress`.
22. Add another action: **Office 365 Outlook — Send an email (V2)** (or **Microsoft Teams — Post message in a chat or channel**) notifying the `Requester Email` that their ticket has been approved and assigned.

### Step 6: Configure the "If No" Branch (Rejected)
23. Inside **If no**, add **Microsoft Dataverse — Update a row**, set **Ticket Status** to `Resolved`, and send a notification to the requester explaining the rejection.

### Step 7: Save and Test
24. Click **Save** → click **Test** (top right) → **Manually**.
25. Add a new High-Priority row in the `IT Tickets` table and approve the request via email or Teams to verify the status updates automatically.

**Time Allocation:** 25 Minutes
