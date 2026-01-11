Below is a **student-ready handout**, rewritten cleanly, with **no assumed prior labs**, **explicit prerequisites**, **exact shell commands (`mkdir`, `touch`)**, and **sample prompts that explicitly reference the MCP server**.

You can hand this out standalone.

---

# 📘 Hands-On Lab: MCP with a Simple Database (SQLite, HTTP-Based)

## Lab Goal

Use **Model Context Protocol (MCP)** over **HTTP** to connect GitHub Copilot to a **real external data source (SQLite)**.

By the end of this lab, you will use Copilot to:

* Query real, structured data through an MCP server
* Interpret raw database results
* Generate summaries and recommendations
* Chain multiple steps using **Agent Mode**
* Explicitly invoke an MCP server as a tool

This lab demonstrates how MCP grounds Copilot in **facts**, not assumptions.

---

## What You Are Building

You will build:

* A local SQLite database
* An **HTTP-based MCP server** that exposes the database
* A Copilot workflow that queries that server and reasons over the results

---

## Architecture

```
GitHub Copilot (VS Code)
        ↓  HTTP (MCP)
MCP Server (Node.js)
        ↓
SQLite Database (file)
```

---

## Prerequisites (Read Carefully)

You need the following **before starting**:

### Required Software

* **Node.js 18 or higher**

  ```bash
  node -v
  ```
* **npm** (comes with Node)
* **VS Code**
* **GitHub Copilot enabled**
* Copilot **Agent Mode** available

No database installation is required.

---

## Step 0: Create the Project Directory

From a terminal:

```bash
mkdir mcp
cd mcp
npm init -y
```

Edit `package.json` to enable ES modules.

```bash
code package.json
```

Add:

```json
{
  "type": "module"
}
```

(Keep the rest of the file as-is.)

---

## Step 1: Install Dependencies

From the project root (`mcp/`):

```bash
npm install express better-sqlite3
```

---

## Step 2: Create Project Folders

Run:

```bash
mkdir data scripts mcp-server
```

Your directory should now look like:

```
mcp/
├── data/
├── scripts/
├── mcp-server/
├── package.json
└── node_modules/
```

---

## Step 3: Initialize the SQLite Database

Create the database initialization script:

```bash
touch scripts/init-db.js
```

Open it:

```bash
code scripts/init-db.js
```

Paste:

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

Run it:

```bash
node scripts/init-db.js
```

---

## Step 4: Verify the Database

Create a verification script:

```bash
touch scripts/verify-db.js
code scripts/verify-db.js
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

You should see four services printed in a table.

---

## Step 5: Create the HTTP-Based MCP Server

Create the server file:

```bash
touch mcp-server/server.js
code mcp-server/server.js
```

Paste:

```js
import express from 'express';
import Database from 'better-sqlite3';

const app = express();
app.use(express.json());

const db = new Database('data/services.db');

const manifest = {
  name: "service-db",
  version: "1.0.0",
  capabilities: {
    run_sql_query: {
      description: "Execute a SQL query against the service database",
      input_schema: {
        type: "object",
        properties: {
          query: { type: "string" }
        },
        required: ["query"]
      }
    }
  }
};

// MCP manifest endpoint
app.get('/mcp', (req, res) => {
  res.json(manifest);
});

// MCP tool invocation endpoint
app.post('/mcp/call', (req, res) => {
  const { tool, arguments: args } = req.body;

  if (tool === 'run_sql_query') {
    const rows = db.prepare(args.query).all();
    res.json(rows);
    return;
  }

  res.status(400).json({ error: 'Unknown tool' });
});

const PORT = 3333;
app.listen(PORT, () => {
  console.log(`MCP server running at http://localhost:${PORT}`);
});
```

---

## Step 6: Start the MCP Server

From the project root:

```bash
node mcp-server/server.js
```

Leave this terminal running.

---

## Step 7: Register the MCP Server with Copilot

Create the MCP config file:

```bash
touch .mcp.json
code .mcp.json
```

Paste:

```json
{
  "servers": {
    "service-db": {
      "url": "http://localhost:3333"
    }
  }
}
```

---

## Step 8: Restart VS Code

MCP servers are loaded when VS Code starts.

* Close VS Code completely
* Reopen the `mcp/` directory

---

## Step 9: Query the Database Using Copilot (Agent Mode)

Open **Copilot Chat**
Switch to **Agent Mode**

Use this prompt:

> Using the MCP server **service-db**, list all services running in the production environment and include their owners.

Copilot should:

1. Call the `service-db` MCP server
2. Execute a SQL query
3. Receive raw rows
4. Interpret the results

---

## Step 10: Summarize Using MCP Data

Prompt:

> Using the MCP server **service-db**, summarize production service ownership and highlight any high-criticality services.

---

## Step 11: Agentic Chaining with MCP

Single prompt:

> Using the MCP server **service-db**, identify all production services, summarize ownership, assess operational risk, and generate a short report for leadership.

Copilot will:

* Query the database
* Reuse results
* Add reasoning
* Produce a structured report

---

## Reflection

* Which facts came from the database?
* Which insights came from Copilot?
* What would change if the database changed?
* Why is this safer than hard-coded context?

---

## Key Takeaways

* MCP provides **ground truth**
* SQLite is just a local data source
* Copilot performs reasoning, not data storage
* HTTP-based MCP behaves like a real service
* Agent Mode enables multi-step workflows

---

## One-Line Summary

**HTTP-based MCP allows Copilot to reason over real data exposed by a real service, instead of guessing.**


