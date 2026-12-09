# Project 1: Autonomous Multi-Agent Vendor Invoice & Anomaly Triage Hub

## Objectives
- Build complete ALM-ready Power Platform solution
- Implement relational Dataverse data model
- Create both model-driven and canvas apps
- Design automated workflow orchestration
- Integrate Copilot Studio with AI capabilities

## Steps

---

## Phase 1: ALM Foundation & Dataverse Schema (30 Minutes)

### Step 1.1: Create Publisher and Solution

1. Open **make.powerapps.com** and select your Sandbox environment.
2. Go to **Solutions** (left navigation) → **+ New solution**.
3. Click **+ New publisher**:
   - **Display Name:** `IT Operations Engineering`
   - **Name:** `itopseng`
   - **Prefix:** `itam`
   - Click **Save**

4. Complete solution creation:
   - **Display Name:** `IT Asset and Helpdesk Hub`
   - **Publisher:** `IT Operations Engineering`
   - **Version:** `1.0.0.0`
   - Click **Create**
   - Keep this solution open for all subsequent artifacts

### Step 1.2: Create Core Dataverse Tables

**Table 1: IT Asset (`itam_itasset`)**

1. Inside your solution, click **+ New → Table → Table (advanced properties)**.
2. Create **IT Asset** table with:

**Primary Column:**
- `Asset Tag` (`itam_assettag`, Single line of text) — e.g., `LAP-2026-001`

**Additional Columns:**
- `Device Model` (Single line of text, Required)
- `Category` (Choice: `Laptop`, `Monitor`, `Mobile`, `Accessory`)
- `Status` (Choice: `Available`, `Assigned`, `In Repair`, `Retired`)
- `Purchase Date` (Date only)
- `Warranty Expiry` (Date only)
- `Assigned To` (Lookup → User table)

3. Click **Save**.

**Table 2: IT Ticket (`itam_itticket`)**

4. Click **+ New → Table → Table**.
5. Create **IT Ticket** table with:

**Primary Column:**
- `Ticket Title` (`itam_tickettitle`, Single line of text)

**Additional Columns:**
- `Description` (Multiple lines of text)
- `Priority` (Choice: `Low`, `Medium`, `High`, `Critical`)
- `Ticket Status` (Choice: `Open`, `Pending Approval`, `In Progress`, `Resolved`)
- `Related Asset` (Lookup → IT Asset table)
- `Requester Email` (Single line of text, Format: Email)

6. Click **Save**.

### Step 1.3: Seed Sample Data

1. Open the `IT Asset` table → **Data** grid.
2. Add sample records:
   - `LAP-101 | MacBook Pro 16 | Assigned`
   - `LAP-102 | ThinkPad X1 Carbon | Available`
   - `MON-205 | Dell UltraSharp 27" | In Repair`

3. Open the `IT Ticket` table → **Data** grid.
4. Add 2-3 sample ticket records for testing.

---

## Phase 2: Power Apps (Back-Office + Front-Office) (25 Minutes)

### Step 2.1: Build IT Admin Model-Driven App

1. Inside your solution, click **+ New → App → Model-driven app**.
2. Name it `IT Asset Admin Console` → click **Create**.
3. Click **+ Add page** → **Dataverse table**.
4. Check **IT Asset** and **IT Ticket** → click **Add**.
5. *(Optional)* Expand **IT Asset** in designer:
   - Click **Forms → Main form**
   - Drag columns onto canvas: `Device Model`, `Category`, `Status`, `Warranty Expiry`, `Assigned To`
   - Click **Save and publish**

6. Back in App Designer, click **Save** and **Publish**.

### Step 2.2: Build Employee Self-Service Canvas App

1. Inside your solution, click **+ New → App → Canvas app** → **Tablet** layout.
2. Name it `Employee IT Portal`.
3. In **Data** pane, click **+ Add data**:
   - Add **IT Assets**
   - Add **IT Tickets**

4. **Screen 1 (`HomeScreen` — View Hardware & Raise Tickets):**
   - Insert **Vertical gallery** (`Insert → Vertical gallery`)
   - Set **Items** property to:
```powerfx
Filter('IT Assets', 'Assigned To'.'Primary Email' = User().Email || 'Status (itam_status)' = 'Status (IT Assets)'.Available)
```
   - Insert **Button** labeled `Report Issue` with `OnSelect`:
```powerfx
Set(varSelectedAsset, ThisItem); Navigate(TicketScreen, ScreenTransition.Fade)
```

5. **Screen 2 (`TicketScreen` — Submit Ticket):**
   - Insert text input for `Title` (`txtTitle`)
   - Insert multi-line text input for `Description` (`txtDesc`)
   - Insert dropdown for `Priority` (`ddPriority`, Items: `["Low", "Medium", "High", "Critical"]`)
   - Insert **Submit** button with `OnSelect`:
```powerfx
Patch(
    'IT Tickets',
    Defaults('IT Tickets'),
    {
        'Ticket Title': txtTitle.Text,
        Description: txtDesc.Text,
        'Requester Email': User().Email,
        'Related Asset': varSelectedAsset,
        'Ticket Status': 'Ticket Status (IT Tickets)'.Open,
        Priority: Switch(
            ddPriority.Selected.Value,
            "Low", 'Priority (IT Tickets)'.Low,
            "Medium", 'Priority (IT Tickets)'.Medium,
            "High", 'Priority (IT Tickets)'.High,
            'Priority (IT Tickets)'.Critical
        )
    }
);
Notify("IT Ticket logged successfully!", NotificationType.Success);
Navigate(HomeScreen)
```

6. Click **Save** and **Publish**.

---

## Phase 3: Power Automate Orchestration (20 Minutes)

### Step 3.1: Automated Escalation & Approval Flow

1. Inside your solution, click **+ New → Automation → Cloud flow → Automated**.
2. Name: `ITAM - High Priority Ticket Escalation`.
3. **Trigger:** Microsoft Dataverse — **When a row is added, modified or deleted**:
   - **Change type:** `Added`
   - **Table name:** `IT Tickets`
   - **Scope:** `Organization`

4. **Add Condition** step:
   - Check if `Priority` equals `High` or `Critical`

5. **If Yes Branch:**
   - Add **Approvals → Start and wait for an approval** (`Approve/Reject - First to respond`)
   - Title: `High Priority IT Ticket: @{triggerOutputs()?['body/itam_tickettitle']}`
   - Assigned to: your admin email

   - Add **Dataverse → Update a row**:
     - Table: `IT Tickets`
     - Row ID: ticket ID from trigger
     - Set `Ticket Status` to `In Progress` (if approved)

   - Add **Microsoft Teams → Post message in a chat or channel**:
     - Post formatted summary to IT Support channel

6. Click **Save**.

### Step 3.2: Copilot Agent Action Flow (Check Asset Status)

1. Inside your solution, click **+ New → Automation → Cloud flow → Instant**.
2. Name: `Agent Action - Check Asset Status`.
3. **Trigger:** **When an agent calls the flow** (or *Run a flow from Copilot*):
   - Add **Text** input: `AssetTagInput`

4. **Action 1:** **Microsoft Dataverse → List rows**:
   - **Table name:** `IT Assets`
   - **Filter rows:** `itam_assettag eq '@{triggerBody()?['text']}'`

5. **Action 2:** **Compose** to format response:
   - Use: `first(outputs('List_rows')?['body/value'])?['itam_devicemodel']`
   - Include status and warranty expiry information

6. **Final Action:** **Respond to the agent** (or *Respond to Copilot*):
   - Add **Text** output: `AssetDetailsResponse`
   - Include formatted model, status, and warranty expiry date

7. Click **Save** and **Publish**.

---

## Phase 4: Copilot Studio Agent Integration (20 Minutes)

### Step 4.1: Create Copilot Agent

1. Open **copilotstudio.microsoft.com**.
2. Select your same Sandbox environment.
3. Create new agent: **`IT Helpdesk & Asset Copilot`**.
   - *(Tip: Go to **Solutions → your solution → + New → Agent** for solution packaging)*

### Step 4.2: Configure AI & Knowledge Grounding

1. Go to **Knowledge → + Add knowledge**.
2. Upload sample document: `IT_Hardware_Replacement_Policy.pdf`.
3. Include policy details (e.g., laptop refresh every 3 years, 4-hour SLA for high-priority tickets).
4. Enable **Generative answers** for RAG-based responses.

### Step 4.3: Wire Power Automate Flow as Agent Action

1. Go to **Actions** (or **Tools**) → **+ Add action**.
2. Search for and select: `Agent Action - Check Asset Status`.
3. Under **Inputs:**
   - Set `AssetTagInput` to **Dynamically fill with AI**
   - Description: *"The hardware asset tag ID provided by the user, such as LAP-101"*
4. Click **Save**.

### Step 4.4: Create Custom Topic for Logging Tickets

1. Go to **Topics → + Add a topic → From blank**.
2. Name: `Log IT Hardware Ticket`.
3. **Trigger phrases:**
   - `"My laptop is broken"`
   - `"I need to raise an IT ticket"`
   - `"Report hardware issue"`

4. **Question Nodes** to capture:
   - `varAssetTag` (*"What is the Asset Tag on your device?"*)
   - `varIssueSummary` (*"Briefly describe the issue."*)
   - `varUrgency` (Multiple choice: `Low`, `Medium`, `High`)

5. **Call an action node:**
   - Select **Dataverse connector → Add a new row**
   - Or call Power Automate flow to insert into `IT Tickets`

6. **Message node** (confirmation):
   - *"Your ticket for `{Topic.varAssetTag}` has been logged in Dataverse!"*

### Step 4.5: Test the Agent

**Test 1 (Knowledge RAG):**
- User: *"What is the company policy for laptop replacements?"*
- Expected: Agent cites uploaded policy document

**Test 2 (Dynamic Tool Calling):**
- User: *"Can you check the status of asset LAP-101?"*
- Expected: Agent invokes Power Automate flow, queries Dataverse, returns model/status

**Test 3 (Topic + Writeback):**
- User: *"My monitor is flickering and I need to log a high priority ticket"*
- Expected: Agent walks through topic, writes to Dataverse, triggers Escalation Flow

---

## Verification Checklist

- [ ] Dataverse tables created with all required columns
- [ ] Sample data seeded in both tables
- [ ] Model-driven app created and functional
- [ ] Canvas app created with 2+ screens
- [ ] Power Automate flows created and published
- [ ] Copilot agent created with knowledge and actions
- [ ] All test scenarios pass successfully
- [ ] Data flows end-to-end between all components

**Total Time Allocation:** 95 Minutes