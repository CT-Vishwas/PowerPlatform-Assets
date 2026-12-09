# Lab 21: Flow Control Basics - Conditions and Branching

**Objective:** Create a flow that uses conditional logic to route customer support requests based on issue priority.

## Prerequisites

* Access to Power Automate (`make.powerautomate.com`)
* Access to Dataverse with **Support Cases** table
* Support Cases should have: Title, Description, Priority (Low/Medium/High/Critical), Status, Assigned Team
* Email configured for notifications
* A Power Apps solution to store the flow

## Steps

### Step 1: Create the Base Flow
1. Open `make.powerautomate.com`
2. Verify the correct environment
3. Click **+ Create** → **Cloud flow** → **Automated**
4. **Flow name:** `Support Case Priority Router`
5. Search for trigger: `Dataverse — When a row is added, modified or deleted`
6. Click **Create**

### Step 2: Configure the Trigger
7. Set the following trigger parameters:
   - **Change type:** `Added`
   - **Table name:** `Support Cases`
   - **Scope:** `Organization`
8. Click the step title to collapse it

### Step 3: Add the First Condition
9. Click **+ New step**
10. Search for `Condition` and select **Control — Condition**
11. The condition builder appears with three fields:
    - **Left field (Choose a value):** Click and select dynamic content
    - **Middle field (Operator):** Select comparison operator
    - **Right field (Value):** Enter or select the comparison value

### Step 4: Configure High-Priority Branch
12. Set up the first condition:
    - **Left:** Select `Priority` from dynamic content (from trigger)
    - **Operator:** `is equal to`
    - **Right:** Select from dynamic content or type the priority value
13. Under **If yes** section, add an action:
    - Click **Add an action**
    - Search for `send email`
    - Select **Office 365 Outlook — Send an email (V2)**
14. Configure the email:
    - **To:** Critical-Support-Team@company.com
    - **Subject:** `🔴 CRITICAL CASE: [Add case Title]`
    - **Body:** 
      ```
      URGENT SUPPORT CASE ESCALATION
      
      Case ID: [Add Case ID]
      Title: [Add Title]
      Description: [Add Description]
      Priority: CRITICAL
      Submitted By: [Add Customer Name]
      Contact: [Add Customer Email]
      
      This case requires immediate attention.
      Please respond within 1 hour.
      ```
15. Click **Add an action** again (still in If yes)
16. Add **Microsoft Dataverse — Update a row**
    - **Table name:** Support Cases
    - **Row ID:** Select the Case ID from trigger
    - **Assigned Team:** Select the high-priority support team
    - **Status:** Set to `In Progress`

### Step 5: Configure Medium-Priority Branch
17. Under **If no** section (at the bottom), click **Add an action**
18. Search for `Condition` and add another **Control — Condition**
19. Set second condition:
    - **Left:** `Priority`
    - **Operator:** `is equal to`
    - **Right:** `Medium`
20. In this condition's **If yes** section:
    - Add **Send an email (V2)** to: Medium-Support-Team@company.com
    - **Subject:** `🟡 MEDIUM PRIORITY: [Case Title]`
    - **Body:** Similar to above but with Medium priority messaging
    - Add **Update a row** to assign to Medium-priority team
    - Set Status to `Open`

### Step 6: Configure Low-Priority Branch
21. In the second condition's **If no** section:
    - Add **Send an email (V2)** to: General-Support@company.com
    - **Subject:** `🟢 Low Priority Case: [Case Title]`
    - **Body:** Standard support messaging
    - Add **Update a row** to assign to general support team

### Step 7: Add Logging/Tracking (Optional)
22. At the end of the flow (outside conditions), add:
    - **Data Operation — Compose**
    - Create a summary: "Case processed at [timestamp] with priority [priority]"
23. This provides an audit trail

### Step 8: Save the Flow
24. Click **Save**
25. Wait for the confirmation message

### Step 9: Test All Branches
26. Click **Test** → **Manually**
27. First test: Create a **Critical** priority case
    - Open Power Apps → Contacts table
    - Create a critical support case
    - Return to Power Automate and check flow execution
    - Verify email sent to critical team and status updated
28. Second test: Create a **Medium** priority case
    - Verify different email sent to medium-priority team
29. Third test: Create a **Low** priority case
    - Verify general support team received email

### Step 10: Verify Run History
30. Click **Run history** to view all test executions
31. Click on each run to see detailed execution trace
32. Verify the correct branch executed for each priority level
33. Check email logs to confirm all messages were delivered

**Time Allocation:** 30 Minutes

## Expected Outcome

✅ Automated routing based on case priority  
✅ Critical cases escalated to critical team immediately  
✅ Medium and low-priority cases routed appropriately  
✅ Case status updated based on priority  
✅ Email notifications sent to correct teams

## Flow Structure Diagram

```
Trigger: Case Added
    ↓
Condition 1: Priority = Critical?
    ├─ Yes → Send Critical Email + Update Status to Critical Team
    └─ No → Condition 2: Priority = Medium?
              ├─ Yes → Send Medium Email + Update Status to Medium Team
              └─ No → Send Low Email + Update Status to General Team
    ↓
Compose (Logging)
```

## Advanced Variations

- **Add Approval Step:** Critical cases require manager approval before assignment
- **Add Delay:** Add 2-hour delay before escalation if not acknowledged
- **Multiple Conditions:** Add 'AND' logic (Priority = High AND Department = IT)
- **Switch Statement:** Use Switch control instead of nested Conditions for cleaner design
- **Dynamic Email Recipients:** Pull team emails from a configuration table instead of hardcoding

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Condition not evaluating correctly | Verify priority values match Dataverse option set exact values |
| All cases go to wrong branch | Check priority comparison value (case-sensitive for text) |
| Email not sent to some teams | Verify email addresses are correct and Exchange permissions are set |

## Next Steps

After mastering this flow:
- Combine with approval workflows for escalations
- Add additional conditions based on department or customer segment
- Implement a feedback loop to track resolution times
- Create dashboard to visualize case routing patterns
