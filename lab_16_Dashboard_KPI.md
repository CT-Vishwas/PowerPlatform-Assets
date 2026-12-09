# Lab 16: Executive Asset Health Dashboard using Collections & KPI Cards

## Objectives
- Build executive dashboards with dynamic KPI cards
- Implement in-memory collections for performance
- Create interactive filtering with variables

## Steps

### Step 1: Create Canvas App & Load Data
1. Click **+ New → App → Canvas app** → **Tablet** layout.
2. Name it `IT Asset Executive Summary`.
3. Connect the **`IT Assets`** Dataverse table in the **Data** pane.

### Step 2: Cache Data on Screen Load
4. Select `Screen1` and set its **`OnVisible`** property to:
```powerfx
ClearCollect(colAllAssets, 'IT Assets');
Set(varSelectedStatus, "All")
```

### Step 3: Build KPI Cards
5. Insert 3 **Buttons** (or styled Rectangles + Labels) side-by-side at the top:

**Card 1 (Total Assets):**
- `Text`: `"Total Assets: " & CountRows(colAllAssets)`
- `OnSelect`: `Set(varSelectedStatus, "All")`

**Card 2 (Available):**
- `Text`: `"Available: " & CountRows(Filter(colAllAssets, Status = 'Status (IT Assets)'.Available))`
- `OnSelect`: `Set(varSelectedStatus, "Available")`

**Card 3 (In Repair):**
- `Text`: `"In Repair: " & CountRows(Filter(colAllAssets, Status = 'Status (IT Assets)'.'In Repair'))`
- `OnSelect`: `Set(varSelectedStatus, "In Repair")`

### Step 4: Connect Filtered Gallery
6. Insert a **Vertical Gallery** below the KPI cards.
7. Set its **`Items`** property to:
```powerfx
Switch(
    varSelectedStatus,
    "Available", Filter(colAllAssets, Status = 'Status (IT Assets)'.Available),
    "In Repair", Filter(colAllAssets, Status = 'Status (IT Assets)'.'In Repair'),
    colAllAssets
)
```

### Step 5: Test
8. Click each KPI card at the top.
9. Watch the hardware list below dynamically filter in real time.

**Time Allocation:** 25 Minutes
