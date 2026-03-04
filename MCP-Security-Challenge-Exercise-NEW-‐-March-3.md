# 📘 Follow-Up Lab: Replacing Raw SQL with Safe MCP Tools

## Lab Goal


Our MCP tool still allows **raw SQL execution**.

Even if our MCP server has keyword filtering and table restrictions, this approach remains fragile. It relies on detecting dangerous queries rather than **eliminating the dangerous capability entirely**.

A safer architectural pattern is to **remove raw SQL from the tool interface** and instead expose **specific capabilities as separate MCP tools**.

In this exercise you will redesign the MCP server so that it exposes **structured tools** instead of a generic SQL executor.

By the end of this exercise you will:

* Replace the raw SQL tool with **purpose-built tools**
* Define **structured input schemas**
* Limit what queries can be performed
* Eliminate the possibility of destructive SQL entirely

---

# Why This Is Safer

Instead of this tool:

```
run_sql_query(query: string)
```

you will create tools such as:

```
list_services_by_criticality
list_services_by_environment
list_service_owners
```

Each tool represents a **specific capability** rather than a general database interface.

This removes the possibility of queries like:

```
DROP TABLE services
DELETE FROM services
PRAGMA table_info(...)
```

because those commands are **never exposed to the client at all**.

---

# Your Mission

Modify your MCP server so that the `run_sql_query` tool is replaced by **multiple narrowly scoped tools**.

You will implement three new MCP tools:

```
list_services_by_criticality
list_services_by_environment
list_service_owners
```

Each tool will:

* Define a **structured input schema**
* Run a **fixed SQL query inside the server**
* Return the results using the MCP tool result format

The MCP client will no longer be able to supply arbitrary SQL.

---

# Step 1 — Remove the Raw SQL Tool

Open your MCP server file:

```
mcp-server/server.js
```

Locate the `tools/list` response.

Right now it likely contains something like:

```
run_sql_query
```

Your first task is to **remove this tool** and replace it with the new tools.

### Hint

The `tools/list` method returns an array of tool definitions.

You will need to add **multiple objects** to this array.

Each tool definition includes:

* `name`
* `description`
* `inputSchema`

Use the existing tool definition as a template.

---

# Step 2 — Design the Input Schemas

Each tool should accept **structured parameters**, not raw SQL.

For example:

```
list_services_by_criticality
```

should accept something like:

```
criticality
```

Possible values in the database include:

```
low
medium
high
```

### Hint

Think about how the schema should enforce those allowed values.

Look at how JSON Schema supports **enumerations**.

You can use this to constrain inputs.

---

For the second tool:

```
list_services_by_environment
```

The database currently contains environments such as:

```
prod
staging
dev
```

Again, consider how to express those allowed values in the schema.

---

The third tool:

```
list_service_owners
```

This tool does **not require input**.

Instead it should return a list of unique service owners.

### Hint

In SQL there is a keyword that returns **distinct values** from a column.

---

# Step 3 — Update `tools/call`

Right now your server probably handles tool calls like this:

```
if (method === "tools/call")
```

and assumes there is **one tool**.

Now you must support **multiple tools**.

### Hint

Inside the request parameters you will find the tool name.

Something similar to:

```
params.name
```

You can use this to route the request.

Think about using a structure like:

```
if tool name equals X → run query A
if tool name equals Y → run query B
```

Each tool should execute **a fixed SQL query**, possibly inserting one parameter.

---

# Step 4 — Write the SQL Safely

Each tool will run a **controlled SQL query inside the server**.

Examples of the kinds of queries you might need:

```
SELECT * FROM services WHERE criticality = ?
```

```
SELECT * FROM services WHERE environment = ?
```

```
SELECT DISTINCT owner FROM services
```

### Hint

Look at how `better-sqlite3` supports **parameterized queries**.

Using parameters prevents injection issues and makes the query safer.

---

# Step 5 — Return the MCP Tool Result

All tools should return results using the MCP response format.

The result structure should include a **content array** with a text representation of the results.

### Hint

You already implemented this earlier when returning SQL results.

Reuse that logic.

---

# Step 6 — Test the New Tools

Use the **MCP Inspector** to confirm the new tools appear.

After reconnecting the Inspector:

* Run `tools/list`
* Verify the new tools appear
* Execute each tool

Example prompts you might test:

```
Show services with high criticality
```

```
List services running in production
```

```
Show all service owners
```

You should see that:

* Each request invokes the correct tool
* Only valid inputs are accepted
* Arbitrary SQL is no longer possible

---

# Reflection Question

Consider how the security model changed.

Before:

```
run_sql_query(query: string)
```

After:

```
list_services_by_criticality
list_services_by_environment
list_service_owners
```

Which design:

* limits risk
* simplifies validation
* makes tool behavior predictable

This pattern is widely used in **production MCP servers**.

---

# Key Takeaway

The safest MCP tools expose **specific capabilities**, not **general system access**.

Replacing raw SQL with structured tools eliminates entire classes of security risks.
