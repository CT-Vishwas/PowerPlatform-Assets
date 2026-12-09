# Lab 29: Custom Connector Challenge

## Objectives
- Wrap a public REST API into a reusable Custom Connector
- Configure authentication and API definitions
- Test live API calls from Power Apps

## Steps

### Step 1: Create Custom Connector
1. In `make.powerapps.com` (inside `IT-Asset-Dev`), go to **More → Discover all → Custom connectors**.
2. Click **+ New custom connector → Create from blank** (or import an OpenAPI JSON URL).
3. Use a public REST endpoint such as JSONPlaceholder or Weather API.

### Step 2: Configure Connector
4. Configure the **General** tab (Host URL), **Security** tab (No Auth / API Key), and **Definition** tab (Create a `GET` Action + Import sample response).

### Step 3: Test Connector
5. Click **Create connector**, navigate to the **Test** tab.
6. Create a connection and execute a live `200 OK` API call.

**Time Allocation:** 45 Minutes
