# Lab 19: Simple Cloud Flow Basics - Your First Flow

**Objective:** Create your first automated cloud flow that sends a notification email whenever a new contact is added to Dataverse.

## Prerequisites

* Access to Power Automate (`make.powerautomate.com`)
* Access to a Dataverse environment with the **Contacts** table
* An Office 365 Outlook mailbox configured
* A Power Apps solution to store the flow

## Steps

### Step 1: Navigate to Power Automate
1. Open `make.powerautomate.com` in your browser
2. Ensure you are in the correct **Environment** (top-right dropdown)
3. Click **+ Create** in the left sidebar

### Step 2: Create an Automated Cloud Flow
4. Select **Cloud flow** → **Automated**
5. A dialog appears asking for the flow name and trigger
6. **Flow name:** `Simple Contact Notification Flow`
7. In the **Choose your cloud flow's trigger** search box, type: `Dataverse`
8. Select **Microsoft Dataverse — When a row is added, modified or deleted**
9. Click **Create**

### Step 3: Configure the Dataverse Trigger
10. The flow designer opens with a trigger step
11. **Change type:** Select `Added` (from dropdown)
12. **Table name:** Select `Contacts`
13. **Scope:** Select `Organization`
14. Leave other options as default
15. Click the trigger step title bar to collapse it (optional for cleaner view)

### Step 4: Add an Email Action
16. Click **+ New step** below the trigger
17. Search for `send email` in the action search box
18. Select **Office 365 Outlook — Send an email (V2)**
19. If prompted, sign in to your Outlook account

### Step 5: Configure Email Details
20. **To:** Enter your email address (or use dynamic content)
21. **Subject:** Type: `New Contact Added: `
22. Click on the subject field after the colon and select **Full Name** from dynamic content (it appears on the right panel)
23. **Body:** Type a message:
    ```
    A new contact has been added to the system:
    
    Name: [Click to add Full Name]
    Email: [Click to add Email Address]
    Phone: [Click to add Business Phone]
    Company: [Click to add Company Name]
    ```
24. Replace bracketed items by clicking in the field and selecting from **Dynamic content** panel on the right

### Step 6: Save Your Flow
25. Click **Save** button at the top-left
26. Wait for the flow to be published (green checkmark will appear)

### Step 7: Test the Flow
27. Click **Test** button (top-right)
28. Select **Manually** option
29. Click **Test**
30. Open a new tab and navigate to `make.powerapps.com`
31. Go to **Data** → **Tables** → **Contacts**
32. Click **+ New row**
33. Fill in sample data:
    - **Full Name:** Test Contact
    - **Email Address:** testcontact@example.com
    - **Business Phone:** (555) 123-4567
    - **Company Name:** Test Company
34. Click **Save**
35. Return to Power Automate tab and check for success confirmation
36. Check your email inbox for the notification

### Step 8: Review and Troubleshoot
37. If the email was not received:
    - Click **Run history** to view flow execution details
    - Check the error messages in the red-highlighted failed runs
    - Verify email address and permissions are correct
38. Click **Edit** to make changes if needed

**Time Allocation:** 15 Minutes

## Next Steps

- Try modifying the email subject to include the company name
- Add a second action to create a Teams notification
- Experiment with filtering to only notify for specific companies
