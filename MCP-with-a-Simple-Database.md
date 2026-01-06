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

## Step 6: Implement a Minimal MCP Server (SQLite-backed)

In this step, you will create a **persistent MCP server** that:

* Stays running
* Accepts MCP tool calls from Copilot
* Executes SQL against a local SQLite database
* Returns raw, structured results
* Performs **no reasoning or interpretation**

This server is the bridge between **Copilot (reasoning)** and **SQLite (ground truth)**.

---

### 6.1 Create the MCP Server Directory

From the project root (`mcp/`):

```bash
mkdir mcp-server
```

---

### 6.2 Create the MCP Server File

Create the file:

```
mcp-server/server.js
```

Paste the following code:

```js
import Database from 'better-sqlite3';

// Open the SQLite database file
const db = new Database('data/services.db');

// MCP server manifest
const serverManifest = {
  name: "service-db",
  version: "1.0.0",
  capabilities: {
    run_sql_query: {
      description: "Execute a SQL query against the service database",
      input_schema: {
        type: "object",
        properties: {
          query: {
            type: "string",
            description: "SQL query to execute"
          }
        },
        required: ["query"]
      },
      handler: async ({ query }) => {
        // Execute the query and return raw rows
        const rows = db.prepare(query).all();
        return rows;
      }
    }
  }
};

// Print the MCP manifest to stdout
console.log(JSON.stringify(serverManifest));

// Keep the process alive so Copilot can invoke capabilities
process.stdin.resume();
```

---

### 6.3 Why This Is an MCP Server

This file is an MCP server because it follows the **MCP contract**:

1. **On startup**, it prints a JSON manifest to stdout
2. That manifest declares:

   * The server’s name and version
   * The capabilities (tools) it exposes
   * The input schema for each capability
3. The process **remains alive**, allowing Copilot to invoke those capabilities later

VS Code reads this manifest at startup and registers the server’s capabilities as **agent tools**.

---

### 6.4 Understanding the `run_sql_query` Capability

The server exposes exactly **one capability**:

```
run_sql_query(query: string) → rows
```

What it does:

* Accepts a SQL string from Copilot
* Executes it against SQLite
* Returns the raw result set as JSON

What it deliberately does **not** do:

* No validation of intent
* No filtering of results
* No aggregation or summarization
* No business rules

This separation is intentional:

> **MCP servers supply facts.
> Copilot supplies reasoning.**

---

### 6.5 Why There Is No Business Logic Here

This server does not:

* Decide which queries are “important”
* Interpret results
* Generate summaries
* Assess risk

All of that happens **inside Copilot**.

This makes the system:

* Safer
* Easier to audit
* Easier to extend
* More predictable

---

### 6.6 Directory Checkpoint

At this point, your project should look like this:

```
mcp/
├── data/
│   └── services.db
├── mcp-server/
│   └── server.js
├── scripts/
│   ├── init-db.js
│   └── verify-db.js
├── package.json
├── package-lock.json
├── node_modules/
```

---

### 6.7 What Happens Next

In the next step, you will:

* Register this server in `.mcp.json`
* Restart VS Code
* Let Copilot discover the `run_sql_query` capability
* Use **Agent Mode** to query real data and reason over it

This is where MCP becomes tangible.

---

### One-Line Summary

**This step creates a real MCP server that exposes SQLite as a tool, returning raw data while leaving all reasoning to Copilot.**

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
