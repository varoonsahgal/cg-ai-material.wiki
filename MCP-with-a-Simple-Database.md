# Hands-On Lab: MCP with a Simple Database (SQLite)

## Lab Goal

Use **Model Context Protocol (MCP)** to connect GitHub Copilot to a **real external data source** (SQLite), then use Copilot to:

* Query structured data
* Interpret raw results
* Generate human-readable summaries and recommendations
* Chain multiple steps together using **Agent Mode**

This lab demonstrates how MCP turns Copilot from a text generator into a **context-aware assistant grounded in real data**.

---

## Scenario

You work on a system with multiple services deployed across environments.
Ownership and deployment details live in a database — **not in the code**.

Copilot does *not* know this information.

You will:

* Expose the database via an MCP server
* Let Copilot query it
* Use the results to generate insights

---

## Architecture Overview

```
Copilot (VS Code)
   ↓
MCP Server (Node.js)
   ↓
SQLite Database
```

---

## Prerequisites

* Node.js 18+
* VS Code
* GitHub Copilot enabled
* Copilot **Agent Mode**
* SQLite (bundled via npm, no local install)

---

## Step 1: Create the Sample Database

Create a file at the project root:

```
data/services.db
```

Use this schema and seed data (provided for the lab):

```sql
CREATE TABLE services (
  id INTEGER PRIMARY KEY,
  name TEXT,
  owner TEXT,
  environment TEXT,
  criticality TEXT
);

INSERT INTO services (name, owner, environment, criticality) VALUES
('billing-api', 'Payments Team', 'prod', 'high'),
('orders-api', 'Orders Team', 'prod', 'high'),
('email-service', 'Messaging Team', 'staging', 'medium'),
('analytics-worker', 'Data Team', 'dev', 'low');
```

This represents a **very realistic internal catalog**.

---

## Step 2: Implement a Minimal MCP Server

Create:

```
mcp-server/server.js
```

Responsibilities:

* Accept SQL queries
* Execute them against SQLite
* Return structured JSON

Key constraints:

* **One capability**
* **No auth**
* **No ORM**
* **No business logic**

Conceptually, your MCP server exposes:

```
run_sql_query(query: string) → result rows
```

This keeps the server intentionally dumb — Copilot does the thinking.

---

## Step 3: Register the MCP Server

Create:

```
.mcp.json
```

Example:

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

Restart VS Code if needed so Copilot discovers the server.

---

## Step 4: Query the Database via Copilot

Open Copilot Chat (Agent Mode).

Prompt:

> List all services running in production and who owns them.

What happens:

* Copilot realizes it does **not** have this data
* It detects an MCP tool that can help
* It issues a SQL query through the MCP server
* It receives structured results
* It formats a readable answer

You should see Copilot:

* Write a SQL query
* Call the MCP server
* Interpret the returned rows

---

## Step 5: Interpretation & Summarization

Now ask:

> Summarize production service ownership and highlight any high-criticality services.

Observe:

* Copilot reuses MCP results
* Groups services logically
* Adds context that is *not* in the database

This shows the division of labor:

* **MCP provides facts**
* **The model provides reasoning**

---

## Step 6: Generate Recommendations

Prompt:

> Based on this data, what operational risks should we be aware of?

Copilot:

* Uses the same data
* Identifies concentration of critical services
* Generates human insights

No additional MCP calls required.

---

## Step 7: Agentic Mode — Chain Multiple Steps

Now run this **single prompt** in Agent Mode:

> Identify all production services, summarize ownership, assess risk, and generate a short report I can share with leadership.

Copilot will:

1. Query the database
2. Interpret results
3. Generate a structured report
4. Format it for humans

This is **agentic chaining**, not just a single response.

---

## Step 8: Reflection Questions (Make These Explicit)

Ask learners:

* Why couldn’t Copilot answer this without MCP?
* What parts came from the database vs the model?
* What happens if the data changes?
* Why is this safer than hard-coding context?

---

## Key Takeaways

* MCP supplies **ground truth**
* Models supply **reasoning**
* SQLite is enough to demonstrate real-world value
* Agent Mode enables multi-step workflows
* This pattern scales directly to:

  * Service catalogs
  * Incident systems
  * Deployment metadata
  * Compliance data

---

## One-Line Summary

> **MCP lets Copilot reason over real data instead of guessing — and agent mode lets it do that across multiple steps.**

---

