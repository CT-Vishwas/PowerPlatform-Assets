# Lab 20: Instant Cloud Flow (Button) - Send Email from a Canvas App

**Objective:** Create a simple instant cloud flow that sends an email, and trigger it from a button in a canvas app.

## Prerequisites

* Access to Power Automate (`make.powerautomate.com`) and Power Apps (`make.powerapps.com`)
* An Office 365 Outlook mailbox
* A Power Apps solution (or use **My flows**) to store the flow

## Steps

### Step 1: Create an Instant Cloud Flow
1. Open `make.powerautomate.com` and verify you are in the correct environment
2. Click **+ Create** → **Instant cloud flow**
3. **Flow name:** `Send Email from App`
4. Select the trigger **PowerApps (V2)** and click **Create**

### Step 2: Add Trigger Inputs
5. In the trigger, click **+ Add an input** → **Text**
   - Name: `Recipient` (description: `Email address`)
6. Add another **Text** input:
   - Name: `Subject`
7. Add another **Text** input:
   - Name: `Message`

### Step 3: Add the Send Email Action
8. Click **+** → **Add an action**
9. Search for `send an email` and select **Office 365 Outlook — Send an email (V2)**
10. Configure the action using dynamic content from the trigger:
    - **To:** `Recipient`
    - **Subject:** `Subject`
    - **Body:** `Message`

### Step 4: Return a Response to the App (Optional)
11. Click **+** → **Add an action** → search `Respond to a PowerApp or flow`
12. Add a **Text** output:
    - Name: `Status`
    - Value: `Email sent`

### Step 5: Save the Flow
13. Click **Save** and wait for the confirmation

### Step 6: Build the Canvas App
14. Open `make.powerapps.com` → **+ Create** → **Blank app** → **Blank canvas app** (Tablet format)
15. **App name:** `Email Sender App`
16. Insert three **Text input** controls and rename them:
    - `txtRecipient`
    - `txtSubject`
    - `txtMessage` (set **Mode** to `Multiline`)
17. Insert a **Label** named `lblStatus` below them (clear its **Text** property)
18. Insert a **Button** and set its **Text** to `Send Email`

### Step 7: Connect the Flow to the Button
19. Select the button, then open the **Power Automate** pane from the left menu (or **Action** → **Power Automate**)
20. Click **Add flow** and select `Send Email from App`
21. Set the button's **OnSelect** property to:
    ```
    Set(
        varResult,
        SendEmailfromApp.Run(txtRecipient.Text, txtSubject.Text, txtMessage.Text)
    );
    Notify("Email sent successfully", NotificationType.Success)
    ```
    > The flow name in the formula has no spaces; use the name IntelliSense suggests.
    > If you added the optional response in Step 4, set `lblStatus.Text` to `varResult.status`.

### Step 8: Test
22. Press **F5** to preview the app
23. Enter your own email address, a subject, and a message
24. Click **Send Email**
25. Check your inbox for the email
26. In Power Automate, open the flow's **Run history** and confirm a successful run

**Time Allocation:** 20 Minutes

## Expected Outcome

✅ Button in the canvas app triggers the flow  
✅ Email is received with the subject and message typed in the app  
✅ Flow run history shows **Succeeded**

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Flow not listed in the Power Automate pane | Save the flow and make sure it uses the PowerApps (V2) trigger in the same environment |
| Formula error on `.Run` | Check the flow name and that the number of arguments matches the trigger inputs |
| Email not received | Check spam, the recipient address, and that the Outlook connection is authorized |
| Flow fails at the email step | Re-authenticate the Office 365 Outlook connection |

## Next Steps

- Add input validation (for example, `IsBlank(txtRecipient.Text)`) before calling the flow
- Send the email to the signed-in user with `User().Email`
- Add a second flow input such as a CC address
