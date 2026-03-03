

# 📘 Follow-Up Lab:  MCP Inspector “Protocol Forensics”

## Lab Goal

Use the **MCP Inspector** to *observe and prove* what your MCP server is doing at the protocol level—**without** Copilot in the loop.

By the end of this lab, you will be able to:

1. **Connect directly to an MCP server** using the Inspector’s Server Connection pane (choose transport, connect, and verify status). ([[Model Context Protocol](https://modelcontextprotocol.io/docs/tools/inspector)][1])
2. Confirm the MCP lifecycle “handshake” happens (at minimum):

   * `initialize` (client says “here’s what I support”)
   * `tools/list` (client discovers what you expose)
   * `tools/call` (client invokes your tool)
3. Use the Inspector’s **Tools tab** to run tool calls with controlled inputs and see schema + results. ([[Model Context Protocol](https://modelcontextprotocol.io/docs/tools/inspector)][1])
4. Use the **Notifications pane** as your “black box recorder” (server logs + protocol notifications) to build a transcript of what occurred. ([[Model Context Protocol](https://modelcontextprotocol.io/docs/tools/inspector)][1])
5. Reproduce failures (bad SQL, missing input) and explain them using evidence rather than guesswork.

Why this lab exists: MCP’s Debugging Guide explicitly calls out the Inspector as part of the debugging toolkit for MCP integrations. ([[Model Context Protocol](https://modelcontextprotocol.io/legacy/tools/debugging?utm_source=chatgpt.com)][2])

---

## What You’ll Produce

A short forensics report (`mcp-inspector-forensics.md`) containing:

* Proof the server completed **initialize**
* Proof the Inspector discovered tools via **tools/list**
* Proof a successful **tools/call** returned data
* Proof of **two failures** with screenshots/log excerpts and root-cause notes

---

## Prerequisites

You already have your previous lab working:

* Your SQLite DB is initialized
* Your MCP server is running at `http://localhost:3333/mcp`
* Your server supports JSON-RPC MCP calls (`initialize`, `tools/list`, `tools/call`) from the “fixed server” portion of the prior lab

---

# Part A — Install / Run MCP Inspector (macOS + Windows)

## A0) What “Inspector” actually is (important mental model)

The Inspector has **two parts**:

* **MCPI (Client UI):** a browser-based UI you interact with
* **MCPP (Proxy):** a local Node server that acts as a *protocol bridge* between the browser UI and the MCP server transports (stdio, SSE, streamable-http)

It is **not** a network proxy/sniffer; it’s a client+bridge so the browser can talk to MCP servers safely. ([[GitHub](https://github.com/modelcontextprotocol/inspector)][3])

---

## A1) Requirement: Node version

The Inspector repository lists **Node.js: ^22.7.5** as a requirement. ([[GitHub](https://github.com/modelcontextprotocol/inspector)][3])

Check your version:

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

If your Node major version is below 22, switch/upgrade to Node 22+ before continuing.

---

## A2) Start the Inspector (no install)

The MCP docs say the Inspector runs directly via `npx` without requiring installation. ([[Model Context Protocol](https://modelcontextprotocol.io/docs/tools/inspector)][1])

### macOS / Linux / Windows

```bash
npx @modelcontextprotocol/inspector
```

### Expected output and ports

The Inspector repo states:

* UI (MCPI) defaults to: **[http://localhost:6274/](http://localhost:6274)**
* Proxy (MCPP) defaults to: **[http://localhost:6277/](http://localhost:6277)** ([[GitHub](https://github.com/modelcontextprotocol/inspector)][3])

Open the UI in your browser:

* **[http://localhost:6274/](http://localhost:6274)** ([[GitHub](https://github.com/modelcontextprotocol/inspector)][3])

### 🔐 Important: the session token

The Inspector proxy requires authentication by default and prints a **session token** + a URL with the token prefilled. Use the printed URL (or keep the token handy) so the UI can talk to the proxy. ([[GitHub](https://github.com/modelcontextprotocol/inspector)][3])

---

# Part B — Run Your MCP Server (separate terminal)

Keep Inspector running in one terminal.

In a second terminal, start your MCP server:

```bash
node mcp-server/server.js
```

Expected:

```text
MCP server listening on http://localhost:3333/mcp
```

---

# Part C — Connect Inspector to Your Server

In the Inspector UI, go to the **Server connection pane**. The docs explicitly call out that this pane lets you select the **transport** and connect. ([[Model Context Protocol](https://modelcontextprotocol.io/docs/tools/inspector)][1])

### C1) Choose the transport

Your prior lab uses an HTTP endpoint. In MCP terms, the modern HTTP transport is **Streamable HTTP**. The MCP spec explains Streamable HTTP uses HTTP requests (POST/GET) and can optionally use SSE for streaming/notifications. ([[Model Context Protocol](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports?utm_source=chatgpt.com)][4])

So in the Inspector, select:

* **Transport:** `streamable-http` (or “Streamable HTTP”)

### C2) Enter the server URL

* **URL:** `http://localhost:3333/mcp`

Click **Connect**.

---

# Part D — Protocol Forensics (Build Your Transcript)

## D0) Tough concept: JSON-RPC “id” and “method”

MCP messages are JSON-RPC shaped:

* **method** = what the client is requesting (e.g., `initialize`, `tools/list`, `tools/call`)
* **id** = a correlation key so the client can match a response to a request

Your server must respond with the **same id** for each request, otherwise clients behave unpredictably (timeouts, “stuck initializing,” etc.). (You saw this in the prior lab’s failure mode.)

---

## D1) Evidence #1 — Initialize succeeded

Go to the **Notifications pane**.

The Inspector docs describe this pane as showing:

* logs recorded from the server
* notifications received from the server ([[Model Context Protocol](https://modelcontextprotocol.io/docs/tools/inspector)][1])

Your goal:

* capture evidence that an `initialize` exchange occurred successfully (screenshot or pasted log lines)

✅ Save as: `Initialize evidence`

---

## D2) Evidence #2 — Tools were discovered

Open the **Tools tab**.

The Inspector docs describe the Tools tab as an area for interacting with tools (and the overall page describes a “feature overview” including the Tools tab). ([[Model Context Protocol](https://modelcontextprotocol.io/docs/tools/inspector)][1])

Your goal:

* find `run_sql_query`
* click it and view:

  * its description
  * its input schema (this is your contract)

✅ Save as: `Tools/list evidence` (screenshot of tool + schema)

---

## D3) Evidence #3 — Known-good tools/call

From the Tools tab, run `run_sql_query` with:

```json
{
  "query": "SELECT * FROM services;"
}
```

Your goal:

* capture the returned rows in the Inspector result panel

✅ Save as: `Successful tools/call evidence`

---

# Part E — Controlled Failures (and How to Explain Them)

## Failure 1 — SQL syntax error

Run:

```json
{
  "query": "SELEC * FROM services;"
}
```

What this proves:

* your server returns a JSON-RPC error (or a tool error payload) correctly
* the Inspector surfaces the failure clearly (result panel + notifications)

✅ Save:

* screenshot of error result
* 1–2 sentences: “Why it failed”

---

## Failure 2 — Missing required input

Run:

```json
{}
```

What this proves:

* your tool schema vs server behavior is consistent (or not)
* you can diagnose “contract mismatch” problems quickly

✅ Save:

* screenshot of error result
* 1–2 sentences: “Where the validation happened (UI, server, or both)”

---

# Part F — Submit the Forensics Report

Create `mcp-inspector-forensics.md` with:

1. **Connection details**

   * transport selected
   * URL used
2. **Initialize evidence**

   * screenshot/log excerpt
3. **Tool discovery evidence**

   * screenshot of `run_sql_query` schema
4. **Success call evidence**

   * screenshot of returned rows
5. **Two failure cases**

   * input sent
   * screenshot
   * one-line root cause each

---

## References

* Inspector runs via `npx` and includes a Server connection pane with transport selection, plus Tools + Notifications panes. ([[Model Context Protocol](https://modelcontextprotocol.io/docs/tools/inspector)][1])
* Inspector architecture (UI + proxy bridge), Node requirement, default ports, and proxy auth token behavior. ([[GitHub](https://github.com/modelcontextprotocol/inspector)][3])
* Streamable HTTP transport overview in the MCP specification. ([[Model Context Protocol](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports?utm_source=chatgpt.com)][4])
* MCP Debugging Guide context for Inspector in the debugging toolkit. ([[Model Context Protocol](https://modelcontextprotocol.io/legacy/tools/debugging?utm_source=chatgpt.com)][2])

---


[1]: https://modelcontextprotocol.io/docs/tools/inspector "MCP Inspector - Model Context Protocol"
[2]: https://modelcontextprotocol.io/legacy/tools/debugging?utm_source=chatgpt.com "Debugging"
[3]: https://github.com/modelcontextprotocol/inspector "GitHub - modelcontextprotocol/inspector: Visual testing tool for MCP servers · GitHub"
[4]: https://modelcontextprotocol.io/specification/2025-03-26/basic/transports?utm_source=chatgpt.com "Transports"