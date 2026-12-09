# Lab 27: Enterprise Error Handling with Try-Catch Scopes

**Objective:** Implement production-grade reliability patterns using **Scope** containers and **Configure run after** settings so failures are caught, logged, and alerted gracefully.

## Steps

### Step 1: Create an Instant Cloud Flow
1. Inside your solution, click **+ New → Automation → Cloud flow → Instant**.
2. Flow Name: `ITAM - Resilient Asset Sync (Try-Catch Pattern)`.
3. Trigger: **Manually trigger a flow** → add a **Text** input named `AssetTagInput` → click **Create**.

### Step 2: Create the `Try` Scope
4. Click **+ New step** → search for **Control** → select **Scope**.
5. Rename the container to `Scope - Try`.
6. Inside `Scope - Try`, add **Microsoft Dataverse — Get a row by ID**:
   - **Table name:** `IT Assets`
   - **Row ID:** Select `AssetTagInput` from the trigger *(passing a non-GUID string like `LAP-999` will intentionally trigger a runtime 404/400 error during testing)*.

### Step 3: Create the `Catch` Scope
7. Below `Scope - Try` (outside the container), add a second **Scope** control and rename it `Scope - Catch`.
8. Click the **three dots (`...`)** on `Scope - Catch` → select **Configure run after**.
9. Uncheck **is successful** and check **has failed**, **is skipped**, and **has timed out** → click **Done**.

### Step 4: Log & Alert Inside the `Catch` Block
10. Inside `Scope - Catch`, add a **Compose** action named `Compose - Error Details`.
11. Use the `result()` expression to capture exact failure diagnostics from the `Try` block:
```powerfx
result('Scope_-_Try')
```
12. Add an email or Teams alert action inside `Scope - Catch` with Subject: `ALERT: Flow Failure in ITAM Asset Sync` and include the `Outputs` of `Compose - Error Details` in the body.

### Step 5: Create a `Finally` Scope (Optional Best Practice)
13. Below `Scope - Catch`, add a third **Scope** named `Scope - Finally`.
14. Set **Configure run after** to run whether `Scope - Catch` **is successful** OR **is skipped** (so cleanup/audit steps always execute).

### Step 6: Save and Test
15. Run the flow manually and enter `INVALID-GUID-TEST` as the input.
16. Observe how `Scope - Try` fails cleanly, `Scope - Catch` catches the exception, captures the JSON error payload, and sends an alert instead of failing silently.

**Time Allocation:** 20 Minutes
