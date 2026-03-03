<html><head></head><body><h1>📘 Follow-Up Lab 1: MCP Inspector “Protocol Forensics”</h1><h2>Lab Goal</h2><p>Use the <strong>MCP Inspector</strong> to directly interact with your MCP server and <strong>observe how the MCP protocol actually works</strong>.</p><p>In the previous lab, GitHub Copilot was the MCP client. In this lab, the <strong>Inspector becomes the client</strong>, allowing you to manually send tool calls and inspect the responses.</p><p>By the end of this lab you will be able to:</p><ol><li><p>Connect directly to an MCP server using the <strong>MCP Inspector</strong></p></li><li><p>Observe the MCP lifecycle handshake</p></li><li><p>Discover tools exposed by a server</p></li><li><p>Manually execute MCP tool calls</p></li><li><p>Diagnose errors by inspecting responses and logs</p></li></ol><p>The MCP debugging documentation specifically highlights the Inspector as a tool for <strong>interactively testing MCP servers and debugging protocol issues</strong>.<br><a href="https://modelcontextprotocol.io/legacy/tools/debugging">https://modelcontextprotocol.io/legacy/tools/debugging</a></p><hr><h1>What You Are Testing</h1><p>You will connect the Inspector to the same MCP server you built previously.</p><p>Architecture:</p><pre><code>MCP Inspector (Client UI)
        ↓
MCP Protocol (JSON-RPC)
        ↓
Your MCP Server (Node.js)
        ↓
SQLite Database
</code></pre><p>The key idea:</p><blockquote><p>The Inspector lets you test the <strong>MCP protocol layer directly</strong>, without relying on Copilot or VS Code.</p></blockquote><hr><h1>Part A — Installing and Running MCP Inspector</h1><p>The Inspector is distributed as a Node tool and can be run directly with <strong>npx</strong>.</p><p>Official documentation:<br><a href="https://modelcontextprotocol.io/docs/tools/inspector">https://modelcontextprotocol.io/docs/tools/inspector</a></p><p>The GitHub repository for the Inspector also describes its architecture and default ports:<br><a href="https://github.com/modelcontextprotocol/inspector">https://github.com/modelcontextprotocol/inspector</a></p><hr><h2>Step A1 — Verify Node</h2><p>The Inspector requires <strong>Node.js 22 or newer</strong>.</p><h3>macOS / Linux</h3><pre><code class="language-bash">node -v
npm -v
</code></pre><h3>Windows (PowerShell)</h3><pre><code class="language-powershell">node -v
npm -v
</code></pre><p>If your Node version is below 22, install or switch to Node 22 before continuing.</p><hr><h2>Step A2 — Start the Inspector</h2><p>Run the Inspector using <code inline="">npx</code>.</p><p>Mac / Linux / Windows:</p><pre><code class="language-bash">npx @modelcontextprotocol/inspector
</code></pre><p>This launches two components:</p>
Component | Purpose
-- | --
MCPI | Browser UI
MCPP | Local proxy that connects to MCP servers

<p>MCP is built <strong>on top of JSON-RPC</strong>, which is why your server must respond using the JSON-RPC format rather than arbitrary JSON.</p><hr><h1>Part D — Inspect the Tools</h1><p>After connecting, look at the <strong>Tools panel</strong> in the center of the Inspector.</p><p>Click:</p><pre><code>List Tools
</code></pre><p>You should see your tool:</p><pre><code>run_sql_query
</code></pre><p>This confirms that the Inspector successfully called:</p><pre><code>tools/list
</code></pre><p>on your MCP server and received the tool definitions.</p><hr><h1>Part E — Running Tool Calls</h1><p>Now you will manually execute the tool using the Inspector.</p><p>This corresponds to the MCP method:</p><pre><code>tools/call
</code></pre><hr><h1>D3 — Run a Tool Call (Incorrect Input First)</h1><p>In the right panel, you will see an input box labeled <strong>query</strong>.</p><p>First, intentionally enter this:</p><pre><code>{
  "query": "SELECT * FROM services;"
}
</code></pre><p>Then click:</p><pre><code>Run Tool
</code></pre><p>You should see an <strong>error</strong> appear in the result panel.</p><h3>Why this error happens</h3><p>The Inspector already knows the schema for the tool argument:</p><pre><code>query: string
</code></pre><p>So the field labeled <strong>query</strong> expects <strong>only the SQL string</strong>.</p><p>When you paste this:</p><pre><code>{
  "query": "SELECT * FROM services;"
}
</code></pre><p>the Inspector sends something like:</p><pre><code>arguments: {
  query: {
    query: "SELECT * FROM services;"
  }
}
</code></pre><p>Your server receives:</p><pre><code>query = { query: "SELECT * FROM services;" }
</code></pre><p>Then your server runs:</p><pre><code>db.prepare(query).all()
</code></pre><p>But SQLite expects a <strong>string containing SQL</strong>, not a JSON object.</p><p>So SQLite attempts to execute something like:</p><pre><code>{ "query": "SELECT * FROM services;" }
</code></pre><p>which is not valid SQL, producing the error:</p><pre><code>SqliteError: unrecognized token
</code></pre><p>The error appears in red in the Inspector result panel.</p><hr><h1>D4 — Run the Tool Correctly</h1><p>Now replace the input with <strong>just the SQL query</strong>:</p><pre><code>SELECT * FROM services;
</code></pre><p>Click:</p><pre><code>Run Tool
</code></pre><p>This time the query should execute successfully.</p><p>The tool result should return the rows from the <code inline="">services</code> table.</p><p>Your MCP server is now successfully handling:</p><pre><code>tools/call
</code></pre><p>requests from the Inspector.</p><hr><h1>What You Just Proved</h1><p>Using the MCP Inspector you confirmed that your server correctly supports the MCP lifecycle:</p><ol><li><p><strong>initialize</strong> — connection handshake</p></li><li><p><strong>tools/list</strong> — discovery of available tools</p></li><li><p><strong>tools/call</strong> — executing a tool</p></li></ol><p>This demonstrates that your server is correctly implementing <strong>MCP over JSON-RPC</strong>, not just a generic HTTP API.</p><hr><h1>Key Takeaway</h1><p>The MCP Inspector allows you to debug <strong>protocol-level behavior</strong>.</p><p>Instead of guessing whether Copilot is calling your server correctly, you can:</p><p>• manually call tools<br>• inspect schemas<br>• observe errors<br>• test inputs directly</p><p>This makes the Inspector an essential tool when building or debugging MCP servers.</p><hr><h1>References</h1><p>MCP Debugging Guide<br><a href="https://modelcontextprotocol.io/legacy/tools/debugging">https://modelcontextprotocol.io/legacy/tools/debugging</a></p><p>MCP Inspector Documentation<br><a href="https://modelcontextprotocol.io/docs/tools/inspector">https://modelcontextprotocol.io/docs/tools/inspector</a></p><p>MCP Inspector GitHub Repository<br><a href="https://github.com/modelcontextprotocol/inspector">https://github.com/modelcontextprotocol/inspector</a></p></body></html># 📘 Follow-Up Lab 1: MCP Inspector “Protocol Forensics”

## Lab Goal

Use the **MCP Inspector** to directly interact with your MCP server and **observe how the MCP protocol actually works**.

In the previous lab, GitHub Copilot was the MCP client. In this lab, the **Inspector becomes the client**, allowing you to manually send tool calls and inspect the responses.

By the end of this lab you will be able to:

1. Connect directly to an MCP server using the **MCP Inspector**
2. Observe the MCP lifecycle handshake
3. Discover tools exposed by a server
4. Manually execute MCP tool calls
5. Diagnose errors by inspecting responses and logs

The MCP debugging documentation specifically highlights the Inspector as a tool for **interactively testing MCP servers and debugging protocol issues**.
[https://modelcontextprotocol.io/legacy/tools/debugging](https://modelcontextprotocol.io/legacy/tools/debugging)

---

# What You Are Testing

You will connect the Inspector to the same MCP server you built previously.

Architecture:

```
MCP Inspector (Client UI)
        ↓
MCP Protocol (JSON-RPC)
        ↓
Your MCP Server (Node.js)
        ↓
SQLite Database
```

The key idea:

> The Inspector lets you test the **MCP protocol layer directly**, without relying on Copilot or VS Code.

---

# Part A — Installing and Running MCP Inspector

The Inspector is distributed as a Node tool and can be run directly with **npx**.

Official documentation:
[https://modelcontextprotocol.io/docs/tools/inspector](https://modelcontextprotocol.io/docs/tools/inspector)

The GitHub repository for the Inspector also describes its architecture and default ports:
[https://github.com/modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)

---

## Step A1 — Verify Node

The Inspector requires **Node.js 22 or newer**.

### macOS / Linux

```bash
node -v
npm -v
```

### Windows (PowerShell)

```powershell
node -v
npm -v
```

If your Node version is below 22, install or switch to Node 22 before continuing.

---

## Step A2 — Start the Inspector

Run the Inspector using `npx`.

Mac / Linux / Windows:

```bash
npx @modelcontextprotocol/inspector
```

This launches two components:

| Component | Purpose                                  |
| --------- | ---------------------------------------- |
| **MCPI**  | Browser UI                               |
| **MCPP**  | Local proxy that connects to MCP servers |

By default:

| Service         | Port                                           |
| --------------- | ---------------------------------------------- |
| Inspector UI    | [http://localhost:6274/](http://localhost:6274) |
| Inspector Proxy | [http://localhost:6277/](http://localhost:6277) |

Open the UI in your browser:

```
http://localhost:6274
```

---

# Part B — Run Your MCP Server

In another terminal, start the MCP server from the previous lab.

```
node mcp-server/server.js
```

Expected output:

```
MCP server listening on http://localhost:3333/mcp
```

---

# Part C — Connect Inspector to Your Server

In the Inspector UI you will see the **Server Connection panel**.

Set the following values.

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

If the connection succeeds you will see the **Connected indicator** at the bottom of the panel.

The Inspector is now acting as an **MCP client**, just like Copilot did in the previous lab.

---

# Important Concept — JSON vs JSON-RPC

You will see JSON messages flowing through the Inspector. It is important to understand the difference between **JSON** and **JSON-RPC**.

### JSON

JSON is simply a **data format**.

Example JSON:

```
{
  "query": "SELECT * FROM services;"
}
```

This is just structured data.

---

### JSON-RPC

JSON-RPC is a **protocol that uses JSON messages to represent remote procedure calls**.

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

| Field     | Meaning                    |
| --------- | -------------------------- |
| `jsonrpc` | protocol version           |
| `method`  | the action being requested |
| `id`      | request identifier         |
| `params`  | input arguments            |

MCP is built **on top of JSON-RPC**, which is why your server must respond using the JSON-RPC format rather than arbitrary JSON.

---

# Part D — Inspect the Tools

After connecting, look at the **Tools panel** in the center of the Inspector.

Click:

```
List Tools
```

You should see your tool:

```
run_sql_query
```

This confirms that the Inspector successfully called:

```
tools/list
```

on your MCP server and received the tool definitions.

---

# Part E — Running Tool Calls

Now you will manually execute the tool using the Inspector.

This corresponds to the MCP method:

```
tools/call
```

---

# D3 — Run a Tool Call (Incorrect Input First)

In the right panel, you will see an input box labeled **query**.

First, intentionally enter this:

```
{
  "query": "SELECT * FROM services;"
}
```

Then click:

```
Run Tool
```

You should see an **error** appear in the result panel.

### Why this error happens

The Inspector already knows the schema for the tool argument:

```
query: string
```

So the field labeled **query** expects **only the SQL string**.

When you paste this:

```
{
  "query": "SELECT * FROM services;"
}
```

the Inspector sends something like:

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

Then your server runs:

```
db.prepare(query).all()
```

But SQLite expects a **string containing SQL**, not a JSON object.

So SQLite attempts to execute something like:

```
{ "query": "SELECT * FROM services;" }
```

which is not valid SQL, producing the error:

```
SqliteError: unrecognized token
```

The error appears in red in the Inspector result panel.

---

# D4 — Run the Tool Correctly

Now replace the input with **just the SQL query**:

```
SELECT * FROM services;
```

Click:

```
Run Tool
```

This time the query should execute successfully.

The tool result should return the rows from the `services` table.

Your MCP server is now successfully handling:

```
tools/call
```

requests from the Inspector.

---

# What You Just Proved

Using the MCP Inspector you confirmed that your server correctly supports the MCP lifecycle:

1. **initialize** — connection handshake
2. **tools/list** — discovery of available tools
3. **tools/call** — executing a tool

This demonstrates that your server is correctly implementing **MCP over JSON-RPC**, not just a generic HTTP API.

---

# Key Takeaway

The MCP Inspector allows you to debug **protocol-level behavior**.

Instead of guessing whether Copilot is calling your server correctly, you can:

• manually call tools
• inspect schemas
• observe errors
• test inputs directly

This makes the Inspector an essential tool when building or debugging MCP servers.

---

# References

MCP Debugging Guide
[https://modelcontextprotocol.io/legacy/tools/debugging](https://modelcontextprotocol.io/legacy/tools/debugging)

MCP Inspector Documentation
[https://modelcontextprotocol.io/docs/tools/inspector](https://modelcontextprotocol.io/docs/tools/inspector)

MCP Inspector GitHub Repository
[https://github.com/modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)<html><head></head><body><h1>📘 Follow-Up Lab 1: MCP Inspector “Protocol Forensics”</h1><h2>Lab Goal</h2><p>Use the <strong>MCP Inspector</strong> to directly interact with your MCP server and <strong>observe how the MCP protocol actually works</strong>.</p><p>In the previous lab, GitHub Copilot was the MCP client. In this lab, the <strong>Inspector becomes the client</strong>, allowing you to manually send tool calls and inspect the responses.</p><p>By the end of this lab you will be able to:</p><ol><li><p>Connect directly to an MCP server using the <strong>MCP Inspector</strong></p></li><li><p>Observe the MCP lifecycle handshake</p></li><li><p>Discover tools exposed by a server</p></li><li><p>Manually execute MCP tool calls</p></li><li><p>Diagnose errors by inspecting responses and logs</p></li></ol><p>The MCP debugging documentation specifically highlights the Inspector as a tool for <strong>interactively testing MCP servers and debugging protocol issues</strong>.<br><a href="https://modelcontextprotocol.io/legacy/tools/debugging">https://modelcontextprotocol.io/legacy/tools/debugging</a></p><hr><h1>What You Are Testing</h1><p>You will connect the Inspector to the same MCP server you built previously.</p><p>Architecture:</p><pre><code>MCP Inspector (Client UI)
        ↓
MCP Protocol (JSON-RPC)
        ↓
Your MCP Server (Node.js)
        ↓
SQLite Database
</code></pre><p>The key idea:</p><blockquote><p>The Inspector lets you test the <strong>MCP protocol layer directly</strong>, without relying on Copilot or VS Code.</p></blockquote><hr><h1>Part A — Installing and Running MCP Inspector</h1><p>The Inspector is distributed as a Node tool and can be run directly with <strong>npx</strong>.</p><p>Official documentation:<br><a href="https://modelcontextprotocol.io/docs/tools/inspector">https://modelcontextprotocol.io/docs/tools/inspector</a></p><p>The GitHub repository for the Inspector also describes its architecture and default ports:<br><a href="https://github.com/modelcontextprotocol/inspector">https://github.com/modelcontextprotocol/inspector</a></p><hr><h2>Step A1 — Verify Node</h2><p>The Inspector requires <strong>Node.js 22 or newer</strong>.</p><h3>macOS / Linux</h3><pre><code class="language-bash">node -v
npm -v
</code></pre><h3>Windows (PowerShell)</h3><pre><code class="language-powershell">node -v
npm -v
</code></pre><p>If your Node version is below 22, install or switch to Node 22 before continuing.</p><hr><h2>Step A2 — Start the Inspector</h2><p>Run the Inspector using <code inline="">npx</code>.</p><p>Mac / Linux / Windows:</p><pre><code class="language-bash">npx @modelcontextprotocol/inspector
</code></pre><p>This launches two components:</p>
Component | Purpose
-- | --
MCPI | Browser UI
MCPP | Local proxy that connects to MCP servers

<p>MCP is built <strong>on top of JSON-RPC</strong>, which is why your server must respond using the JSON-RPC format rather than arbitrary JSON.</p><hr><h1>Part D — Inspect the Tools</h1><p>After connecting, look at the <strong>Tools panel</strong> in the center of the Inspector.</p><p>Click:</p><pre><code>List Tools
</code></pre><p>You should see your tool:</p><pre><code>run_sql_query
</code></pre><p>This confirms that the Inspector successfully called:</p><pre><code>tools/list
</code></pre><p>on your MCP server and received the tool definitions.</p><hr><h1>Part E — Running Tool Calls</h1><p>Now you will manually execute the tool using the Inspector.</p><p>This corresponds to the MCP method:</p><pre><code>tools/call
</code></pre><hr><h1>D3 — Run a Tool Call (Incorrect Input First)</h1><p>In the right panel, you will see an input box labeled <strong>query</strong>.</p><p>First, intentionally enter this:</p><pre><code>{
  "query": "SELECT * FROM services;"
}
</code></pre><p>Then click:</p><pre><code>Run Tool
</code></pre><p>You should see an <strong>error</strong> appear in the result panel.</p><h3>Why this error happens</h3><p>The Inspector already knows the schema for the tool argument:</p><pre><code>query: string
</code></pre><p>So the field labeled <strong>query</strong> expects <strong>only the SQL string</strong>.</p><p>When you paste this:</p><pre><code>{
  "query": "SELECT * FROM services;"
}
</code></pre><p>the Inspector sends something like:</p><pre><code>arguments: {
  query: {
    query: "SELECT * FROM services;"
  }
}
</code></pre><p>Your server receives:</p><pre><code>query = { query: "SELECT * FROM services;" }
</code></pre><p>Then your server runs:</p><pre><code>db.prepare(query).all()
</code></pre><p>But SQLite expects a <strong>string containing SQL</strong>, not a JSON object.</p><p>So SQLite attempts to execute something like:</p><pre><code>{ "query": "SELECT * FROM services;" }
</code></pre><p>which is not valid SQL, producing the error:</p><pre><code>SqliteError: unrecognized token
</code></pre><p>The error appears in red in the Inspector result panel.</p><hr><h1>D4 — Run the Tool Correctly</h1><p>Now replace the input with <strong>just the SQL query</strong>:</p><pre><code>SELECT * FROM services;
</code></pre><p>Click:</p><pre><code>Run Tool
</code></pre><p>This time the query should execute successfully.</p><p>The tool result should return the rows from the <code inline="">services</code> table.</p><p>Your MCP server is now successfully handling:</p><pre><code>tools/call
</code></pre><p>requests from the Inspector.</p><hr><h1>What You Just Proved</h1><p>Using the MCP Inspector you confirmed that your server correctly supports the MCP lifecycle:</p><ol><li><p><strong>initialize</strong> — connection handshake</p></li><li><p><strong>tools/list</strong> — discovery of available tools</p></li><li><p><strong>tools/call</strong> — executing a tool</p></li></ol><p>This demonstrates that your server is correctly implementing <strong>MCP over JSON-RPC</strong>, not just a generic HTTP API.</p><hr><h1>Key Takeaway</h1><p>The MCP Inspector allows you to debug <strong>protocol-level behavior</strong>.</p><p>Instead of guessing whether Copilot is calling your server correctly, you can:</p><p>• manually call tools<br>• inspect schemas<br>• observe errors<br>• test inputs directly</p><p>This makes the Inspector an essential tool when building or debugging MCP servers.</p><hr><h1>References</h1><p>MCP Debugging Guide<br><a href="https://modelcontextprotocol.io/legacy/tools/debugging">https://modelcontextprotocol.io/legacy/tools/debugging</a></p><p>MCP Inspector Documentation<br><a href="https://modelcontextprotocol.io/docs/tools/inspector">https://modelcontextprotocol.io/docs/tools/inspector</a></p><p>MCP Inspector GitHub Repository<br><a href="https://github.com/modelcontextprotocol/inspector">https://github.com/modelcontextprotocol/inspector</a></p></body></html># 📘 Follow-Up Lab 1: MCP Inspector “Protocol Forensics”

## Lab Goal

Use the **MCP Inspector** to directly interact with your MCP server and **observe how the MCP protocol actually works**.

In the previous lab, GitHub Copilot was the MCP client. In this lab, the **Inspector becomes the client**, allowing you to manually send tool calls and inspect the responses.

By the end of this lab you will be able to:

1. Connect directly to an MCP server using the **MCP Inspector**
2. Observe the MCP lifecycle handshake
3. Discover tools exposed by a server
4. Manually execute MCP tool calls
5. Diagnose errors by inspecting responses and logs

The MCP debugging documentation specifically highlights the Inspector as a tool for **interactively testing MCP servers and debugging protocol issues**.
[https://modelcontextprotocol.io/legacy/tools/debugging](https://modelcontextprotocol.io/legacy/tools/debugging)

---

# What You Are Testing

You will connect the Inspector to the same MCP server you built previously.

Architecture:

```
MCP Inspector (Client UI)
        ↓
MCP Protocol (JSON-RPC)
        ↓
Your MCP Server (Node.js)
        ↓
SQLite Database
```

The key idea:

> The Inspector lets you test the **MCP protocol layer directly**, without relying on Copilot or VS Code.

---

# Part A — Installing and Running MCP Inspector

The Inspector is distributed as a Node tool and can be run directly with **npx**.

Official documentation:
[https://modelcontextprotocol.io/docs/tools/inspector](https://modelcontextprotocol.io/docs/tools/inspector)

The GitHub repository for the Inspector also describes its architecture and default ports:
[https://github.com/modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)

---

## Step A1 — Verify Node

The Inspector requires **Node.js 22 or newer**.

### macOS / Linux

```bash
node -v
npm -v
```

### Windows (PowerShell)

```powershell
node -v
npm -v
```

If your Node version is below 22, install or switch to Node 22 before continuing.

---

## Step A2 — Start the Inspector

Run the Inspector using `npx`.

Mac / Linux / Windows:

```bash
npx @modelcontextprotocol/inspector
```

This launches two components:

| Component | Purpose                                  |
| --------- | ---------------------------------------- |
| **MCPI**  | Browser UI                               |
| **MCPP**  | Local proxy that connects to MCP servers |

By default:

| Service         | Port                                           |
| --------------- | ---------------------------------------------- |
| Inspector UI    | [http://localhost:6274/](http://localhost:6274) |
| Inspector Proxy | [http://localhost:6277/](http://localhost:6277) |

Open the UI in your browser:

```
http://localhost:6274
```

---

# Part B — Run Your MCP Server

In another terminal, start the MCP server from the previous lab.

```
node mcp-server/server.js
```

Expected output:

```
MCP server listening on http://localhost:3333/mcp
```

---

# Part C — Connect Inspector to Your Server

In the Inspector UI you will see the **Server Connection panel**.

Set the following values.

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

If the connection succeeds you will see the **Connected indicator** at the bottom of the panel.

The Inspector is now acting as an **MCP client**, just like Copilot did in the previous lab.

---

# Important Concept — JSON vs JSON-RPC

You will see JSON messages flowing through the Inspector. It is important to understand the difference between **JSON** and **JSON-RPC**.

### JSON

JSON is simply a **data format**.

Example JSON:

```
{
  "query": "SELECT * FROM services;"
}
```

This is just structured data.

---

### JSON-RPC

JSON-RPC is a **protocol that uses JSON messages to represent remote procedure calls**.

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

| Field     | Meaning                    |
| --------- | -------------------------- |
| `jsonrpc` | protocol version           |
| `method`  | the action being requested |
| `id`      | request identifier         |
| `params`  | input arguments            |

MCP is built **on top of JSON-RPC**, which is why your server must respond using the JSON-RPC format rather than arbitrary JSON.

---

# Part D — Inspect the Tools

After connecting, look at the **Tools panel** in the center of the Inspector.

Click:

```
List Tools
```

You should see your tool:

```
run_sql_query
```

This confirms that the Inspector successfully called:

```
tools/list
```

on your MCP server and received the tool definitions.

---

# Part E — Running Tool Calls

Now you will manually execute the tool using the Inspector.

This corresponds to the MCP method:

```
tools/call
```

---

# D3 — Run a Tool Call (Incorrect Input First)

In the right panel, you will see an input box labeled **query**.

First, intentionally enter this:

```
{
  "query": "SELECT * FROM services;"
}
```

Then click:

```
Run Tool
```

You should see an **error** appear in the result panel.

### Why this error happens

The Inspector already knows the schema for the tool argument:

```
query: string
```

So the field labeled **query** expects **only the SQL string**.

When you paste this:

```
{
  "query": "SELECT * FROM services;"
}
```

the Inspector sends something like:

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

Then your server runs:

```
db.prepare(query).all()
```

But SQLite expects a **string containing SQL**, not a JSON object.

So SQLite attempts to execute something like:

```
{ "query": "SELECT * FROM services;" }
```

which is not valid SQL, producing the error:

```
SqliteError: unrecognized token
```

The error appears in red in the Inspector result panel.

---

# D4 — Run the Tool Correctly

Now replace the input with **just the SQL query**:

```
SELECT * FROM services;
```

Click:

```
Run Tool
```

This time the query should execute successfully.

The tool result should return the rows from the `services` table.

Your MCP server is now successfully handling:

```
tools/call
```

requests from the Inspector.

---

# What You Just Proved

Using the MCP Inspector you confirmed that your server correctly supports the MCP lifecycle:

1. **initialize** — connection handshake
2. **tools/list** — discovery of available tools
3. **tools/call** — executing a tool

This demonstrates that your server is correctly implementing **MCP over JSON-RPC**, not just a generic HTTP API.

---

# Key Takeaway

The MCP Inspector allows you to debug **protocol-level behavior**.

Instead of guessing whether Copilot is calling your server correctly, you can:

• manually call tools
• inspect schemas
• observe errors
• test inputs directly

This makes the Inspector an essential tool when building or debugging MCP servers.

---

# References

MCP Debugging Guide
[https://modelcontextprotocol.io/legacy/tools/debugging](https://modelcontextprotocol.io/legacy/tools/debugging)

MCP Inspector Documentation
[https://modelcontextprotocol.io/docs/tools/inspector](https://modelcontextprotocol.io/docs/tools/inspector)

MCP Inspector GitHub Repository
[https://github.com/modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)