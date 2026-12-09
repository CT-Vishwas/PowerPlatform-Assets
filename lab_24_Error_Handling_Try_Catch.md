# Lab 24: Error Handling in Flows - Try-Catch Patterns

**Objective:** Create a flow with built-in error handling to gracefully manage failures and notify administrators when issues occur.

## Prerequisites

* Access to Power Automate (`make.powerautomate.com`)
* Access to Dataverse with **Orders** table
* External API or service for order processing (or use mock failure)
* Office 365 Outlook configured
* A Power Apps solution to store the flow
* Understanding of the concepts in Labs 19-21 and 23

## Steps

### Step 1: Create the Base Flow
1. Open `make.powerautomate.com`
2. Click **+ Create** → **Cloud flow** → **Automated**
3. **Flow name:** `Order Processing with Error Handling`
4. Search for trigger: `Dataverse — When a row is added, modified or deleted`
5. Click **Create**

### Step 2: Configure the Trigger
6. Set trigger parameters:
   - **Change type:** `Added`
   - **Table name:** `Orders`
   - **Scope:** `Organization`

### Step 3: Create a Scope for Normal Processing
7. Click **+ New step**
8. Search for `Scope` and select **Control — Scope**
9. Name the scope: `Process Order - Try Block`
10. Click inside the scope to add actions

### Step 4: Add Normal Processing Actions
11. Inside the scope, click **Add an action**
12. Add **Microsoft Dataverse — Get a row**
    - **Table name:** `Orders`
    - **Row ID:** Select Order ID from trigger
    - This retrieves full order details
13. Click **Add an action** again
14. Add **Data Operation — Compose**
    - **Inputs:** Create a formatted message:
      ```
      Order: [Order ID]
      Customer: [Customer Name]
      Amount: [Total Amount]
      Status: Processing
      ```
15. Click **Add an action**
16. Add **Office 365 Outlook — Send an email (V2)**
    - **To:** order-system@company.com
    - **Subject:** `Order Confirmation: [Order ID]`
    - **Body:** Use the composed message from previous step
17. Click **Add an action**
18. Add **Microsoft Dataverse — Update a row**
    - **Table name:** `Orders`
    - **Row ID:** Order ID from trigger
    - **Status:** Set to `Confirmed`

### Step 5: Add Error Handling Catch Block
19. Click **+ New step** (after the scope)
20. Search for `Scope` and add another **Control — Scope**
21. Name it: `Handle Errors - Catch Block`
22. For now, leave it empty; we'll add error handling inside

### Step 6: Configure Catch Block Error Actions
23. Click inside the second scope (catch block)
24. Click **Add an action**
25. Add **Data Operation — Compose**
    - **Inputs:** Create error log structure:
      ```json
      {
        "errorTime": "[timestamp]",
        "orderId": "[Order ID from trigger]",
        "errorType": "Order Processing Failure",
        "errorMessage": "Order could not be processed",
        "severity": "High"
      }
      ```
26. Click **Add an action**
27. Add **Office 365 Outlook — Send an email (V2)**
    - **To:** admin@company.com; support@company.com
    - **Subject:** `❌ ERROR: Order Processing Failed - [Order ID]`
    - **Body:**
      ```
      An error occurred while processing an order.
      
      Order ID: [Order ID]
      Error Time: [Current timestamp]
      
      ACTION REQUIRED:
      Please investigate the order processing failure immediately.
      
      Steps:
      1. Review the order details in Dataverse
      2. Contact the customer
      3. Update the order status to "On Hold"
      4. Document resolution
      
      Admin Portal: [Link to admin dashboard]
      ```
28. Click **Add an action**
29. Add **Microsoft Dataverse — Update a row**
    - **Table name:** `Orders`
    - **Row ID:** Order ID from trigger
    - **Status:** Set to `Failed`
    - **Last Error:** Add timestamp and error description

### Step 7: Connect Try and Catch Blocks
30. Click on the first scope (Try block) title
31. Look for the **Configure run after** option (or right-click on the catch scope)
32. Set the catch block to run only if the try block fails:
    - Click the three dots on the second scope
    - Select **Configure run after**
    - Deselect "is successful"
    - Select "has failed"
    - Click **Done**
33. This ensures the catch block executes only when an error occurs

### Step 8: Add Completion Status Update
34. Click **+ New step** (after both scopes)
35. Add **Data Operation — Compose**
    - Create final status message:
      ```
      Flow Execution Summary:
      - Order ID: [Order ID]
      - Status: Completed/Failed
      - Timestamp: [Current time]
      - Duration: [Calculated]
      ```

### Step 9: Save the Flow
36. Click **Save**
37. Wait for confirmation

### Step 10: Test Error Scenario
38. Click **Test** → **Manually** → **Test**
39. The flow starts executing:
    - **Try block:** Attempts to process order
    - If successful: Status updated to "Confirmed", confirmation email sent
    - If failed: Catch block executes, error email sent to admins
40. Create an order in Dataverse to trigger the flow

### Step 11: Intentionally Trigger an Error (Optional Test)
41. To test error handling, modify one of the actions to fail:
    - Edit the compose action
    - Add invalid dynamic content reference
    - Save and test again
42. The catch block should execute
43. Check emails to verify error notification was sent

### Step 12: Review Complete Run History
44. Click **Run history**
45. View both successful and failed runs
46. For failed runs, expand each step to see error details
47. Verify catch block executed on failures

**Time Allocation:** 30 Minutes

## Expected Outcome

✅ Try block executes order processing  
✅ On success: Confirmation email sent, status updated to "Confirmed"  
✅ On failure: Error email sent to admins, status updated to "Failed"  
✅ Error details logged for troubleshooting  
✅ Flow completes gracefully despite errors

## Error Handling Architecture

```
Flow Triggered
    ↓
Scope (Try Block): Process Order
  ├─ Get order details
  ├─ Compose message
  ├─ Send confirmation email
  └─ Update status to Confirmed
    ↓ [Success] or [Failure]
    ├─ Success → Continue to summary
    └─ Failure ↓
       Scope (Catch Block): Handle Error
       ├─ Compose error log
       ├─ Send error notification to admins
       └─ Update status to Failed
    ↓
Summary/Logging
```

## Common Error Scenarios

| Scenario | Cause | Solution |
|----------|-------|----------|
| Email action fails | Invalid email address | Validate email format in compose step |
| Get row fails | Order not found | Add existence check before Get row |
| Update row fails | No permissions | Verify flow user has edit permissions |
| Dataverse timeout | Network issues | Add retry policy or timeout handling |
| Dynamic content null | Missing field | Add null check or default value |

## Advanced Error Handling Patterns

### Pattern 1: Retry Logic
- Use Do-Until loop to retry failed actions
- Implement exponential backoff between retries
- Maximum 3 retry attempts before giving up

### Pattern 2: Detailed Error Logging
- Create error log table in Dataverse
- Log each error with full context
- Create dashboard to monitor error trends

### Pattern 3: Graceful Degradation
- If primary action fails, attempt alternative
- E.g., if email fails, send Teams notification instead
- Chain multiple notification methods

### Pattern 4: Error Severity Classification
- Critical errors: Escalate immediately
- Warning errors: Log and monitor
- Info errors: Log only
- Different notification recipients per severity

## Monitoring and Alerting

1. **Email alerts:** Admin receives notification on errors
2. **Dashboard:** Create Power BI dashboard of flow failures
3. **Scheduled reports:** Daily/weekly error summary
4. **Webhook alerts:** Send to external monitoring systems (PagerDuty, etc.)

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Catch block not executing | Check "Configure run after" is set to "has failed" |
| Both try and catch execute | Adjust "Configure run after" conditions |
| Error message not descriptive | Use detailed compose steps to capture context |
| Admins not receiving alerts | Verify email addresses and Exchange permissions |

## Next Steps

After mastering error handling:
- Implement comprehensive logging system
- Create dashboard for error monitoring
- Set up alerting rules based on error types
- Document runbooks for common error scenarios
- Implement automated error recovery workflows
