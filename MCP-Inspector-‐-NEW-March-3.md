# MCP Inspector Lab: Protocol Forensics

## Lab Goal

In the previous lab, GitHub Copilot acted as the **MCP client** that connected to your server. In this lab, you will use the **MCP Inspector** to interact with your MCP server directly.

The goal of this lab is to understand what is happening **at the protocol level** when a client communicates with an MCP server.

By the end of this lab you will be able to:

* Connect to an MCP server using the **MCP Inspector**
* Observe the MCP lifecycle handshake
* Discover tools exposed by a server
* Execute tool calls manually
* Understand common tool invocation errors
* Diagnose MCP response validation warnings

The MCP debugging documentation highlights the Inspector as the primary tool for **interactively testing MCP servers and diagnosing protocol issues**.

Reference:
[https://modelcontextprotocol.io/legacy/tools/debugging](https://modelcontextprotocol.io/legacy/tools/debugging)

---

# What You Are Testing

You will connect the Inspector to the same MCP server you built earlier.

Architecture:

MCP Inspector (Client)
↓
MCP Protocol (JSON-RPC)
↓
Your MCP Server (Node.js)
↓
SQLite Database

The key idea is that the Inspector allows you to test the **MCP protocol layer directly**, without involving Copilot or VS Code.

---

# 1. Install and Run the MCP Inspector

The MCP Inspector is distributed as a Node tool and can be run directly using **npx**.

Documentation:
[https://modelcontextprotocol.io/docs/tools/inspector](https://modelcontextprotocol.io/docs/tools/inspector)

Inspector repository:
[https://github.com/modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)

---

## Step 1.1 Verify Node

The Inspector requires **Node.js 22 or newer**.

Mac or Linux:

```
node -v
npm -v
```

Windows (PowerShell):

```
node -v
npm -v
```

If your Node version is below 22, install or switch to Node 22 before continuing.

---

## Step 1.2 Start the Inspector

Run the Inspector using `npx`.

Mac, Linux, or Windows:

```
npx @modelcontextprotocol/inspector
```

This launches two components:

MCPI – the browser interface
MCPP – a local proxy that communicates with MCP servers

By default the Inspector runs on:

Inspector UI
[http://localhost:6274/](http://localhost:6274)

Inspector Proxy
[http://localhost:6277/](http://localhost:6277)

Open the UI in your browser:

[http://localhost:6274/](http://localhost:6274)

---

# 2. Run Your MCP Server

In a separate terminal, start the MCP server from the previous lab.

```
node mcp-server/server.js
```

Expected output:

```
MCP server listening on http://localhost:3333/mcp
```

---

# 3. Connect the Inspector to Your Server

In the Inspector interface, locate the **Server Connection panel**.

Configure the following settings.

Transport Type:

```
Streamable HTTP
```

URL:

```
http://localhost:3333/mcp
```

Click:

```
Reconnect
```

If the connection succeeds, the interface will display a **Connected indicator**.

At this point, the Inspector is acting as an **MCP client**, similar to GitHub Copilot in the previous lab.

---

# 4. Important Concept: JSON vs JSON-RPC

You will see messages formatted as JSON when the Inspector communicates with the server. It is important to understand the difference between **JSON** and **JSON-RPC**.

JSON is simply a **data format** used to represent structured data.

Example JSON:

```
{
  "query": "SELECT * FROM services;"
}
```

This is just structured data.

JSON-RPC is a **protocol built on top of JSON** that defines how remote procedure calls are made between systems.

Example JSON-RPC request:

```
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "run_sql_query",
    "arguments": {
      "query": "SELECT * FROM services;"
    }
  }
}
```

Key fields:

jsonrpc – protocol version
method – the action being requested
id – identifier used to match requests with responses
params – input arguments for the request

MCP uses **JSON-RPC as its communication protocol**, which means servers must respond using the correct JSON-RPC structure.

---

# 5. Discover Available Tools

After connecting to the server, go to the **Tools panel**.

Click:

```
List Tools
```

You should see the tool exposed by your server:

```
run_sql_query
```

This confirms that the Inspector successfully executed the MCP method:

```
tools/list
```

and received the tool definitions from your server.

---

# 6. Run Tool Calls

Now you will manually execute a tool call using the Inspector.

This corresponds to the MCP method:

```
tools/call
```

---

## Step 6.1 Run the Tool with Incorrect Input

In the right panel, locate the field labeled **query**.

First enter the following:

```
{
  "query": "SELECT * FROM services;"
}
```

Then click:

```
Run Tool
```

You should see an error appear.

### Why this error occurs

The Inspector already understands the schema for the tool argument:

```
query: string
```

This means the input box expects **only the SQL query string**, not a JSON object.

When you paste:

```
{
  "query": "SELECT * FROM services;"
}
```

the Inspector constructs a request similar to:

```
arguments: {
  query: {
    query: "SELECT * FROM services;"
  }
}
```

Your server receives:

```
query = { query: "SELECT * FROM services;" }
```

Your server then attempts to execute:

```
db.prepare(query).all()
```

But SQLite expects a **string containing SQL**, not a JSON object.

SQLite therefore tries to interpret something like:

```
{ "query": "SELECT * FROM services;" }
```

as SQL and produces the error:

```
SqliteError: unrecognized token
```

This demonstrates how incorrect argument formatting can break a tool call.

---

## Step 6.2 Run the Tool with Correct Input

Now replace the input with only the SQL query:

```
SELECT * FROM services;
```

Click:

```
Run Tool
```

The query should now execute successfully and return the rows from the `services` table.

This confirms that your MCP server correctly handles the `tools/call` method.

---

# 7. Understanding the “Invalid Tool Result” Warning

After successfully running the tool, you may still see a warning in the Inspector that says:

```
Invalid Tool Result
```

even though the query worked and the data is displayed.

This happens because the Inspector validates the **structure of the tool response** returned by your server.

In the original implementation, the server returned a response like this:

```
return res.json(
  ok(id, {
    content: [{ type: "text", text: JSON.stringify(rows, null, 2) }],
    structuredContent: rows
  })
);
```

Although the data is correct, the Inspector's validator does not recognize the `structuredContent` field as part of the standard tool result schema. As a result, the Inspector flags the response as **Invalid Tool Result**, even though it can still display the output.

### Fixing the Issue

To resolve the warning, remove the `structuredContent` field so that the response strictly follows the MCP tool result schema.

Update the `tools/call` section of `server.js` as follows:

```
if (method === "tools/call") {
  const { query } = params.arguments;

  try {
    const rows = db.prepare(query).all();

    return res.json(
      ok(id, {
        content: [
          {
            type: "text",
            text: JSON.stringify(rows, null, 2)
          }
        ]
      })
    );
  } catch (e) {
    return res.json(err(id, e.message));
  }
}
```

After making this change and restarting the server, the Inspector will no longer display the **Invalid Tool Result** warning.

---

# Key Takeaway

This exercise highlights an important concept when working with MCP:

MCP is a **protocol**, not just a way to send arbitrary JSON.

Even when the data itself is correct, the response must still match the **exact protocol schema** expected by MCP clients.

The MCP Inspector helps detect these subtle protocol issues early when building MCP servers.