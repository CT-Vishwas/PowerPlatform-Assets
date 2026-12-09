# Lab 28: Building a Callable Agent Action Flow for Copilot Studio

**Objective:** Build a reusable micro-workflow that accepts natural-language parameters from a **Microsoft Copilot Studio** agent, queries Dataverse, and returns a structured response.

## Steps

### Step 1: Create an Agent-Triggered Flow
1. Inside your solution, click **+ New → Automation → Cloud flow → Instant**.
2. Flow Name: `Agent Action - Lookup Hardware Asset`.
3. Select the trigger: **Microsoft Copilot Studio — When an agent calls the flow** *(or **Skills — Run a flow from Copilot*)*.
4. Click **+ Add an input** → choose **Text**:
   - **Name:** `AssetTag`
   - **Description:** `The hardware asset tag identifier (e.g., LAP-101)`

### Step 2: Query Dataverse for the Matching Asset
5. Click **+ New step** → **Microsoft Dataverse — List rows**.
6. **Table name:** `IT Assets`
7. **Filter rows:**
```odata
itam_assettag eq '@{triggerBody()?['text']}'
```
8. **Row count:** `1`

### Step 3: Handle "Found" vs. "Not Found" Safely
9. Add a **Condition** control checking if `length(outputs('List_rows')?['body/value'])` is greater than `0`.
10. Initialize a String variable (`varAgentReply`) before the condition so both branches can populate it cleanly:

**If Yes (Set variable):**
```text
Asset @{first(outputs('List_rows')?['body/value'])?['itam_assettag']} is a @{first(outputs('List_rows')?['body/value'])?['itam_devicemodel']}. Warranty expires on @{first(outputs('List_rows')?['body/value'])?['itam_warrantyexpiry']}.
```

**If No (Set variable):**
```text
No hardware record was found matching that asset tag. Please verify the tag number and try again.
```

### Step 4: Return the Response to Copilot Studio
11. Below the Condition, click **+ New step** → **Microsoft Copilot Studio — Respond to the agent** *(or **Respond to Copilot*)*.
12. Click **+ Add an output** → choose **Text**:
    - **Name:** `AssetStatusSummary`
    - **Value:** Select **`varAgentReply`** from dynamic content.

### Step 5: Save, Publish, and Test
13. Click **Save** and ensure the flow status is **Turned on**.
14. Test the flow manually with a valid `AssetTag` (e.g., `LAP-101`) and an invalid tag (`LAP-000`), verifying that `AssetStatusSummary` returns a clean, human-readable sentence ready for conversational AI.

**Time Allocation:** 25 Minutes
