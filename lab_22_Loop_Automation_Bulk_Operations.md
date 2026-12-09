# Lab 22: Loop Automation - Apply to Each and Bulk Operations

**Objective:** Create a flow that iterates through multiple records and performs bulk operations (sending emails to all contacts in an account).

## Prerequisites

* Access to Power Automate (`make.powerautomate.com`)
* Access to Dataverse with **Accounts** and **Contacts** tables
* Contacts table linked to Accounts via lookup field
* Office 365 Outlook configured
* A Power Apps solution to store the flow

## Steps

### Step 1: Create the Base Flow
1. Open `make.powerautomate.com`
2. Click **+ Create** → **Cloud flow** → **Instant cloud flow**
3. **Flow name:** `Bulk Notify Account Contacts`
4. Select trigger: **Power Apps (V2) — Power Apps button**
5. Click **Create**

### Step 2: Get Input from Power Apps
6. The trigger is configured to accept input from a Power Apps button
7. Add an input parameter (optional for this lab):
   - In the Power Apps button trigger, you can configure inputs
   - For this lab, we'll manually specify the account

### Step 3: Query Contacts for Selected Account
8. Click **+ New step**
9. Search for `list rows` and select **Microsoft Dataverse — List rows from a table**
10. Configure:
    - **Table name:** `Contacts`
    - **Filter rows:** Add an OData condition to filter by Account
      - Syntax: `_parentcustomerid_value eq [Account ID]`
      - Replace [Account ID] with dynamic content from Power Apps input OR a test value
    - **Number of rows:** `100`
    - Leave sort as default
11. This retrieves all contacts associated with the selected account

### Step 4: Add Apply to Each Loop
12. Click **+ New step**
13. Search for `Apply to each` and select **Control — Apply to each**
14. **Select an output from previous steps:** Choose `value` from the List rows action
    - This is the array of contacts to loop through
15. Click inside the loop area

### Step 5: Configure Email Action Inside Loop
16. Inside the Apply to each loop, click **Add an action**
17. Search for `send email` and select **Office 365 Outlook — Send an email (V2)**
18. Configure the email:
    - **To:** Click to add dynamic content → select `Email Address` from the loop
      - This sends an individual email to each contact
    - **Subject:** `Account Update: [Add Account Name]`
    - **Body:**
      ```
      Hello [Add First Name],
      
      We wanted to notify you of an important update regarding your account.
      
      Account: [Add Account Name from trigger/input]
      Contact Name: [Add Full Name]
      Email: [Add Email Address]
      Phone: [Add Business Phone]
      
      If you have any questions, please contact your account manager.
      
      Best regards,
      Support Team
      ```
19. Click each bracketed item and select corresponding dynamic content from the Contact record

### Step 6: Add a Count Action (Optional)
20. Click **+ New step** (outside the loop, after Apply to each)
21. Add **Data Operation — Compose**
22. **Inputs:** Use the expression: `length(body('List_rows_from_a_table')?['value'])`
23. This counts total contacts processed

### Step 7: Send Summary Email
24. Click **+ New step**
25. Add **Office 365 Outlook — Send an email (V2)**
26. Configure:
    - **To:** Your email address
    - **Subject:** `✅ Bulk Notification Complete`
    - **Body:**
      ```
      Bulk notification campaign completed successfully!
      
      Summary:
      - Total Contacts Notified: [Add output from Compose action]
      - Account: [Account Name]
      - Sent At: [Add expression: utcNow('dddd, MMMM dd, yyyy HH:mm:ss')]
      
      All contacts have been individually notified.
      ```

### Step 8: Save the Flow
27. Click **Save**
28. Wait for confirmation

### Step 9: Test the Flow
29. Click **Test** → **Manually** → **Test**
30. The flow begins execution:
    - Lists all contacts for the specified account
    - Loops through each contact
    - Sends individual email to each contact
    - Sends summary email
31. Verify in your mailbox:
    - Individual emails received for each contact
    - Summary email confirming completion
    - Total count matches expected number

### Step 10: Review Run History
32. Click **Run history**
33. Click on the successful execution
34. Expand **Apply to each** to see individual iterations
35. Click on each email send action to verify email details
36. Confirm all contacts received their emails

**Time Allocation:** 25 Minutes

## Expected Outcome

✅ Flow successfully loops through all contacts  
✅ Each contact receives individual email  
✅ Summary email confirms all notifications sent  
✅ Run history shows all iterations completed

## Loop Output Example

```
Input: Account with 5 contacts
  ↓
List rows retrieves:
  - Contact 1: john@example.com
  - Contact 2: jane@example.com
  - Contact 3: bob@example.com
  - Contact 4: alice@example.com
  - Contact 5: charlie@example.com
  ↓
Apply to each loops and sends:
  Iteration 1 → Email to john@example.com
  Iteration 2 → Email to jane@example.com
  Iteration 3 → Email to bob@example.com
  Iteration 4 → Email to alice@example.com
  Iteration 5 → Email to charlie@example.com
  ↓
Summary email: "5 contacts notified"
```

## Performance Considerations

| Factor | Impact |
|--------|--------|
| Number of contacts | Each iteration adds ~2-3 seconds |
| Email size | Larger templates increase execution time |
| Attachments | Significantly increase per-email send time |
| External API calls | May cause throttling with large batches |

## Loop Optimization Tips

1. **Limit rows initially:** Use smaller batches for testing (5-10 records)
2. **Batch Processing:** For large datasets (1000+), split into multiple flow runs
3. **Parallel Branches:** Use "For a parallel action" instead of "Apply to each" for better performance
4. **Filter early:** Only retrieve contacts that need notification in the List rows step
5. **Conditional sends:** Add conditions inside loop to skip certain contacts

## Advanced Variations

- **Filter by condition:** Only email contacts in specific cities or departments
- **Add delay between emails:** Use Delay action to avoid email throttling
- **Error handling:** Add Try-Catch to handle failed emails gracefully
- **Dynamic templates:** Pull email templates from a configuration table
- **Tracking:** Log each sent email to an audit table for compliance

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Some emails not sent | Check if loop encountered error mid-execution |
| Loop takes too long | Reduce number of rows or add parallel processing |
| Duplicate emails | Verify filter doesn't retrieve same contact twice |
| Email format broken | Test dynamic content references match field names |

## Next Steps

After mastering Apply to Each:
- Combine loops with conditions (email only if status = active)
- Nest loops for multi-level operations (Accounts → Contacts → Send emails)
- Use Do-Until loops for conditional processing
- Implement error handling with Try-Catch patterns
