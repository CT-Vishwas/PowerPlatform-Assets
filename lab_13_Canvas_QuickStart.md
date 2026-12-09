# Lab 13: Quick-Start Canvas App from Dataverse

## Objectives
- Create a working 3-screen mobile app from Dataverse data
- Build without initial formulas for quick confidence
- Add filtering functionality with simple expressions

## Steps

### Step 1: Generate Base App
1. Open `make.powerapps.com` → go to your **`IT Asset and Helpdesk Hub`** solution.
2. Click **+ New → App → Canvas app** (or from home screen, click **Start with data → Select an existing table → `IT Asset`**).
3. Name it `IT Asset Quick Scanner` and click **Create**.

### Step 2: Customize Browse Screen
4. Select **BrowseGallery1** in the left Tree View.
5. Change the layout (right Properties pane → **Layout**) to **Title, subtitle, and body**.
6. Map the fields:
   - **Title:** `ThisItem.'Asset Tag'`
   - **Subtitle:** `ThisItem.'Device Model'`
   - **Body:** `Text(ThisItem.Status)`

### Step 3: Add Status Filter
7. Insert a **Toggle** control (`Insert → Toggle`) above the gallery.
8. Set its `Text` property to `"Show Available Only"`.
9. Update the gallery's **`Items`** formula to:
```powerfx
If(
    Toggle1.Value,
    Filter('IT Assets', Status = 'Status (IT Assets)'.Available),
    'IT Assets'
)
```

### Step 4: Test
10. Click **Play (F5)**.
11. Toggle the switch on/off, click a record to view details, and edit a status.

**Time Allocation:** 15 Minutes
