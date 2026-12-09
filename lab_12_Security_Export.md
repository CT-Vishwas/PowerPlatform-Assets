# Lab 12: Security & PAC CLI Solution Export

## Objectives
- Verify row-level access controls
- Package schema for version control
- Inspect solution artifacts

## Steps

### Step 1: Configure Security Role
1. Open **Power Platform Admin Center**.
2. Go to **Security roles**.
3. Create or modify `IT Asset Technician` role:
   - Set **User-level Read/Write** on `IT Ticket`
   - Set **Organization-level Read** on `IT Asset`
4. Click **Save**.

### Step 2: Run Solution Checker
5. In `make.powerapps.com`, open your **`IT Asset and Helpdesk Hub`** solution.
6. Click **Solution checker** → **Run**.
7. Verify zero schema warnings.

### Step 3: Export Solution (Optional - Pro-Dev Challenge)
8. In your solution, click **Export**.
9. Choose **Unmanaged** format.
10. Download the `.zip` file.
11. Use `pac solution unpack` to inspect generated XML entity definitions.

**Time Allocation:** 35 Minutes
