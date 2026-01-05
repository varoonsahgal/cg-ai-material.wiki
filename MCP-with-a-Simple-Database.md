# Hands-On Lab: MCP with a Simple Database (SQLite)

## Lab Goal

Use **Model Context Protocol (MCP)** to connect GitHub Copilot to a **real external data source** (SQLite), then use Copilot to:

* Query structured data
* Interpret raw results
* Generate summaries or recommendations
* Chain multiple steps using **Agent Mode**

This lab demonstrates how MCP grounds Copilot in **real, queryable data** instead of assumptions.

---

## Scenario

You work on a system with multiple services deployed across environments.

Service ownership and deployment context live in a database — **not in the code**.

Copilot does not know this information.

In this lab, you will:

* Create a SQLite database
* Expose it via an MCP server
* Let Copilot query it
* Use the results to generate insights

---

## Architecture

```
Copilot (VS Code)
   ↓
MCP Server (Node.js)
   ↓
SQLite Database (file-based)
```

---

## Prerequisites

* Node.js **18+**
* VS Code
* GitHub Copilot enabled
* Copilot **Agent Mode**
* No system-level database installation required

---

## Important Project Structure Rule (Read This First)

This lab assumes **ONE Node.js project** with:

* A single `package.json`
* `"type": "module"` enabled
* All scripts and servers living **under that directory**

You should open **this directory** in VS Code.

---

## Starting Directory Structure (Before the Lab)

Your project root should look like this:

```
mcp/
├── package.json        ← must contain "type": "module"
├── package-lock.json
└── node_modules/
```

If your structure does not look like this, fix it **before continuing**.

---

## Step 1: Install SQLite (via npm)

SQLite will run **inside Node.js**.
You do **not** install SQLite globally.

### Verify Node.js

```bash
node -v
```

Must be **18 or higher**.

---

### Install SQLite Dependency

From the **project root (`mcp/`)**:

```bash
npm install better-sqlite3
```

---

### Directory Checkpoint

```
mcp/
├── package.json
├── package-lock.json
├── node_modules/
```

---

## Step 2: Create Database Folders

From the **project root (`mcp/`)**:

```bash
mkdir data
mkdir scripts
```

---

### Directory Checkpoint

```
mcp/
├── data/
├── scripts/
├── package.json
├── node_modules/
```

---

## Step 3: Create the Database Initialization Script

Create the file:

```
scripts/init-db.js
```

Paste the following **exactly**:

```js
import Database from 'better-sqlite3';

const db = new Database('data/services.db');

db.exec(`
  CREATE TABLE IF NOT EXISTS services (
    id INTEGER PRIMARY KEY,
    name TEXT,
    owner TEXT,
    environment TEXT,
    criticality TEXT
  );

  DELETE FROM services;

  INSERT INTO services (name, owner, environment, criticality) VALUES
    ('billing-api', 'Payments Team', 'prod', 'high'),
    ('orders-api', 'Orders Team', 'prod', 'high'),
    ('email-service', 'Messaging Team', 'staging', 'medium'),
    ('analytics-worker', 'Data Team', 'dev', 'low');
`);

console.log('Database initialized successfully');
```

---

## Step 4: Initialize the Database

From the **project root (`mcp/`)**:

```bash
node scripts/init-db.js
```

Expected output:

```
Database initialized successfully
```

This creates:

```
data/services.db
```

---

### Directory Checkpoint

```
mcp/
├── data/
│   └── services.db
├── scripts/
│   └── init-db.js
├── package.json
├── node_modules/
```

---

## Step 5: Verify the Database (Required)

Create:

```
scripts/verify-db.js
```

Paste:

```js
import Database from 'better-sqlite3';

const db = new Database('data/services.db');
const rows = db.prepare('SELECT * FROM services').all();

console.table(rows);
```

Run:

```bash
node scripts/verify-db.js
```

Expected output:

```
┌─────────┬───────────────────┬──────────────────┬────────────┬─────────────┐
│ (index) │ name              │ owner            │ environment│ criticality │
├─────────┼───────────────────┼──────────────────┼────────────┼─────────────┤
│ 0       │ billing-api       │ Payments Team    │ prod       │ high        │
│ 1       │ orders-api        │ Orders Team      │ prod       │ high        │
│ 2       │ email-service     │ Messaging Team   │ staging    │ medium      │
│ 3       │ analytics-worker  │ Data Team        │ dev        │ low         │
└─────────┴───────────────────┴──────────────────┴────────────┴─────────────┘
```

If this works, your database is ready.

---

## Step 6: Implement a Minimal MCP Server

Create the directory:

```bash
mkdir mcp-server
```

Create the file:

```
mcp-server/server.js
```

Responsibilities of this server:

* Accept SQL queries
* Execute them against SQLite
* Return structured JSON
* **No business logic**
* **No interpretation**

The MCP server exposes **one capability**:

```
run_sql_query(query: string) → rows
```

Copilot handles all reasoning.

---

### Directory Checkpoint

```
mcp/
├── data/
│   └── services.db
├── scripts/
│   ├── init-db.js
│   └── verify-db.js
├── mcp-server/
│   └── server.js
├── package.json
├── node_modules/
```

---

## Step 7: Register the MCP Server

Create this file in the **project root (`mcp/`)**:

```
.mcp.json
```

Contents:

```json
{
  "servers": {
    "service-db": {
      "command": "node",
      "args": ["mcp-server/server.js"]
    }
  }
}
```

---

### Directory Checkpoint

```
mcp/
├── .mcp.json
├── data/
├── scripts/
├── mcp-server/
├── package.json
```

---

### Restart VS Code

MCP servers are loaded **on workspace startup**.

Close VS Code completely and reopen the `mcp/` directory.

---

## Step 8: Query the Database via Copilot

Open **Copilot Chat** and switch to **Agent Mode**.

Prompt:

> List all services running in production and who owns them.

Copilot should:

1. Decide it needs external data
2. Call the MCP server
3. Issue a SQL query
4. Interpret the returned rows
5. Present a readable answer

---

## Step 9: Interpretation & Summarization

Prompt:

> Summarize production service ownership and highlight high-criticality services.

Copilot:

* Reuses query results
* Groups services logically
* Adds reasoning not present in the database

---

## Step 10: Generate Recommendations

Prompt:

> Based on this data, what operational risks should we be aware of?

Copilot:

* Identifies concentration of critical services
* Produces human-level insights
* Does **not** make additional database calls

---

## Step 11: Agentic Mode — Chain Multiple Steps

Run **one prompt**:

> Identify all production services, summarize ownership, assess risk, and generate a short report suitable for leadership.

Copilot will:

1. Query the database
2. Interpret results
3. Assess risk
4. Generate a structured report

This demonstrates **agentic chaining**.

---

## Reflection Questions

* Why couldn’t Copilot answer this without MCP?
* What information came from SQLite vs the model?
* What happens if the database changes?
* Why is this safer than hard-coding context?

---

## Key Takeaways

* SQLite is **just a file**
* MCP supplies **ground truth**
* Copilot supplies **reasoning**
* Agent Mode enables multi-step workflows
* This pattern scales to real enterprise systems

---

## One-Line Summary

**MCP lets Copilot reason over real data instead of guessing — and SQLite makes that possible with zero setup.**
