# Demo 8: Employee Self-Service Canvas App (Quick Reference)

## Objectives
- Create canvas app connected to Dataverse
- Implement gallery with filtering
- Build form submission workflow

## Steps

### Step 1: Create Canvas App
1. Navigate to `IT Asset and Helpdesk Hub` solution.
2. Click **+ New → App → Canvas app**.
3. Choose **Tablet** layout.
4. Name it `Employee IT Portal`.

### Step 2: Connect Data Sources
5. Add **IT Assets** and **IT Tickets** in the Data pane.

### Step 3: Build Asset Gallery
6. Insert a **Vertical Gallery**.
7. Configure to show:
   - Devices assigned to `User().Email`
   - Available devices

8. Set Items formula to display user-specific and available assets.

### Step 4: Add Report Issue Button
9. Add button with logic to:
   - Store selected asset in variable
   - Navigate to ticket submission screen

### Step 5: Build Ticket Screen
10. Create ticket submission form with:
    - Text input for title
    - Multi-line text for description
    - Dropdown for priority

11. Wire Submit button to write ticket to Dataverse using `Patch()`.

### Step 6: Test
12. Navigate between screens.
13. Create a sample ticket.
14. Verify it appears in Dataverse.

**Time Allocation:** 15 Minutes
