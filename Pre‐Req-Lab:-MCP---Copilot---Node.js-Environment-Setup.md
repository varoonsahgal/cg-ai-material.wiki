
# Pre-Req Lab: MCP + Copilot + Node.js Environment Setup

## Purpose of This Lab

This lab prepares a **single Node.js project** that will be reused by the next lab
(**MCP with a Simple Database (SQLite)**).

You are setting up:

* One project root
* One `package.json`
* One MCP server location
* One `.mcp.json`

You will **not** add a database yet.
You will only verify that **MCP servers can be launched and invoked by Copilot**.

> **Outcome:** When this lab is complete, the next SQLite lab will work without any restructuring.

---

## What This Lab Enables

After completing this prereq, you will be able to:

* Run Node-based MCP servers locally
* Register MCP servers with VS Code
* Confirm Copilot can invoke MCP tools
* Verify Agent Mode behavior
* Avoid ES module, path, and workspace errors later

---

## Canonical Project Structure (Target State)

By the **end of this prereq**, your workspace **must** look like this:

```
mcp/
├── package.json        ← type: "module"
├── package-lock.json
├── node_modules/
├── mcp-server/
│   └── server.js       ← MCP server lives here
└── .mcp.json           ← MCP registration file
```

📌 **This `mcp/` directory is the workspace you open in VS Code**
📌 The SQLite lab will **add folders inside this same project**

---

## Architecture (What You Are Setting Up)

```
VS Code (opened at mcp/)
 ├─ GitHub Copilot (Agent Mode)
 │    ↓
 │  MCP Runtime
 │    ↓
 └─ Local Node.js MCP Server (mcp-server/server.js)
```

---

## Prerequisites

You need:

* A GitHub account with **Copilot enabled**
* VS Code (stable)
* Node.js **18+**
* Internet access for npm installs

You do **not** need:

* Docker
* A database
* Any cloud account

---

## Step 1: Verify VS Code

In VS Code:

* Press `Cmd/Ctrl + Shift + P`
* Search **About**

You should be on a recent **stable** release.

---

## Step 2: Install Node.js (Required)

Install **Node.js 18 or higher**.

### Verify installation

```bash
node -v
npm -v
```

Expected:

* Node ≥ 18.x
* npm ≥ 9.x

❌ If this fails, stop here.

---

## Step 3: Create the Lab Workspace (IMPORTANT)

You are creating **one project root** that will be reused by all MCP labs.

```bash
mkdir mcp-labs
cd mcp-labs
mkdir mcp
cd mcp
```

📌 **From now on, `mcp/` is your project root.**

---

### Initialize Node **in this directory**

```bash
npm init -y
```

You should now have:

```
mcp/
├── package.json
```

---

## Step 4: Configure Node for ES Modules (Required)

Edit `package.json` in **mcp/** so it looks like this:

```json
{
  "name": "mcp",
  "type": "module",
  "private": true
}
```

### Why this matters

* MCP examples use `import`, not `require`
* SQLite scripts in the next lab depend on this
* MCP servers will fail silently without it

---

### Directory Checkpoint

```
mcp/
├── package.json
```

---

## Step 5: Install a Minimal Dependency (Sanity Check)

This confirms npm installs work correctly.

```bash
npm install express
```

(You will not use Express yet.)

---

### Directory Checkpoint

```
mcp/
├── node_modules/
├── package.json
├── package-lock.json
```

---

## Step 6: Create the MCP Server Directory (CRITICAL)

The MCP server **always lives here**:

```bash
mkdir mcp-server
```

This location is reused by the SQLite lab later.

---

### Directory Checkpoint

```
mcp/
├── mcp-server/
├── package.json
├── node_modules/
```

---
## Step 7: Create a Minimal MCP Server (Smoke Test)

Create the server file:

```
mcp-server/server.js
```

Paste the following:

```js
console.log(JSON.stringify({
  name: "mcp-prereq-server",
  version: "1.0.0",
  capabilities: {
    ping: {
      description: "Verify MCP connectivity",
      input_schema: {},
      handler: async () => {
        return { status: "ok" };
      }
    }
  }
}));
```

---

### What Makes This an MCP Server?

An MCP server is **not** defined by a framework, a port, or an HTTP API.

It is defined by **what it writes to standard output** when it starts.

When VS Code launches an MCP server (based on `.mcp.json`), it expects the process to immediately print a **machine-readable JSON document** that describes:

* The server’s identity
* The capabilities (tools) it exposes
* The input schema for each capability

That JSON document is called the **MCP manifest**.

This file is doing exactly that — nothing more.

---

### Why `console.log(JSON.stringify(...))` Matters

`console.log` writes to **stdout**, which is how MCP servers communicate with the MCP runtime inside VS Code.

`JSON.stringify(...)` converts a JavaScript object into **pure JSON text**, which is required because:

* MCP is language-agnostic
* VS Code must be able to parse the output reliably
* Any extra logging or text would break protocol parsing

> **Important rule:** An MCP server must print **only valid JSON** at startup.
> No debug logs. No banners. No extra output.

If this JSON is parsed successfully, VS Code considers the server **registered**.

---

### Understanding the Manifest Fields

```js
name: "mcp-prereq-server"
```

A human-readable identifier for the server.
This is how Copilot refers to it internally.

```js
version: "1.0.0"
```

A semantic version string.
Useful for upgrades and debugging, but not functionally required.

---

### What “Capabilities” Mean in MCP

```js
capabilities: {
  ping: { ... }
}
```

Each entry under `capabilities` becomes a **tool** that Copilot can invoke.

In this case, the server exposes exactly **one capability** called `ping`.

This is the MCP equivalent of saying:

> “Here is one thing I can do.”

---

### The `ping` Capability (Why It Exists)

```js
ping: {
  description: "Verify MCP connectivity",
  input_schema: {},
  handler: async () => {
    return { status: "ok" };
  }
}
```

This capability is intentionally trivial:

* It takes no input
* It returns a simple JSON object
* It has no side effects

Its only purpose is to answer one question:

> **Can Copilot see, invoke, and receive a response from this MCP server?**

If `ping` works, everything else in the MCP pipeline works.

---

### Why There Is No HTTP, No Database, No Logic

This is a **smoke test**, not a real service.

There is:

* No web server
* No network port
* No persistence
* No business logic

That is intentional.

At this stage, you are validating:

* Process launch
* JSON parsing
* Tool registration
* Agent invocation

Nothing else.

---

### How This Ties into the Bigger MCP Picture

In later labs:

* This same `mcp-server/` directory will host **real capabilities**
* Instead of `ping`, you’ll expose things like `run_sql_query`
* Instead of returning static JSON, handlers will:

  * Query databases
  * Call APIs
  * Fetch system metadata

But the **core contract never changes**:

> MCP servers declare what they can do.
> Copilot decides when to use them.
> Reasoning lives in the model.
> Ground truth lives outside the model.

This file is the smallest possible example of that contract.

---

### Key Takeaway

**An MCP server is just a process that describes its capabilities via JSON and waits for Copilot to call them.**

This step proves that the entire MCP pipeline is wired correctly — before you introduce real data or real risk.

---

### Directory Checkpoint

```
mcp/
├── mcp-server/
│   └── server.js
├── package.json
├── node_modules/
```

---

## Step 8: Register the MCP Server

Create this file **in the project root (`mcp/`)**:

```
.mcp.json
```

Contents:

```json
{
  "servers": {
    "prereq-test": {
      "command": "node",
      "args": ["mcp-server/server.js"]
    }
  }
}
```

📌 Paths are **relative to `mcp/`**
📌 This file must be named **exactly** `.mcp.json`

---

### Directory Checkpoint

```
mcp/
├── .mcp.json
├── mcp-server/
│   └── server.js
├── package.json
├── node_modules/
```

---

## Step 9: Restart VS Code (Required)

MCP servers are loaded **at workspace startup**.

1. Close VS Code completely
2. Reopen VS Code
3. Open the **`mcp/` directory** (not `mcp-labs/`)

---

## Step 10: Verify Copilot Agent Mode

* Open Copilot Chat
* Switch to **Agent Mode**

If Agent Mode is missing:

* Copilot plan may not support it
* VS Code may be outdated

---
## Step 11: Validate MCP Server Registration (Not Invocation)

In this prereq lab, the MCP server is **registration-only**.
It is **not a persistent, invokable server**, so it cannot be “pinged” like a running service.

This step verifies that VS Code and Copilot have **successfully registered** the MCP server and discovered its capabilities.

---

### 11.1 Restart VS Code (Required)

MCP servers are discovered **only at workspace startup**.

1. Close VS Code completely
2. Reopen VS Code
3. Open the **`mcp/` directory** as the workspace root

---

### 11.2 Confirm Copilot Can Discover MCP Context

Open **Copilot Chat** and switch to **Agent** or **Plan** mode.

Ask:

> **How would you verify MCP connectivity using the prereq MCP server?**

Expected behavior:

* Copilot reasons about MCP usage
* Copilot references the prereq MCP server
* Copilot describes invoking the `ping` capability
* Copilot does **not** attempt to fetch data from the web

This confirms that the MCP server’s **manifest was parsed successfully**.

---

### 11.3 Confirm MCP Influences Agent Reasoning

Switch to **Plan** mode and ask:

> **What steps would you take to verify that MCP is wired correctly in this workspace?**

Expected output should include steps similar to:

```
1. Use the prereq-test MCP server
2. Invoke the ping capability
3. Confirm the status response
```

Even though the server is not invokable yet, the **selection of the MCP server in the plan** is the validation.

---

### 11.4 Negative Test (Optional but Recommended)

To prove `.mcp.json` is the registration mechanism:

1. Temporarily rename the file:

   ```bash
   mv .mcp.json .mcp.json.bak
   ```
2. Restart VS Code
3. Ask the same Plan-mode question again

Expected behavior:

* The MCP server is no longer referenced
* Copilot falls back to assumptions or built-in tools

Restore the file and restart VS Code to continue.

---

### What This Step Proves

By completing this step, you have verified that:

* `.mcp.json` was read by VS Code
* The MCP server process launched successfully
* The MCP manifest was parsed
* The server’s capabilities are visible to the agent
* Copilot can reason about MCP-backed tools

You have **not** yet verified tool invocation — that happens in the next lab.

---

### Why Invocation Is Not Tested Here

This prereq MCP server exits immediately after printing its manifest.
It exists only to validate **registration and discovery**, not execution.

In the SQLite lab, the MCP server will:

* Stay running
* Accept tool calls
* Execute real logic
* Return live data

That is when invocation becomes meaningful.

---

### One-Line Summary

**Step 11 confirms MCP server registration by observing agent reasoning and planning—not by “pinging” a running service.**

---

## Final Validation Checklist (Must Pass)

Before continuing:

* ✅ `node -v` ≥ 18
* ✅ One `package.json` with `"type": "module"`
* ✅ `mcp-server/server.js` exists
* ✅ `.mcp.json` exists at project root
* ✅ Copilot Agent Mode can invoke MCP

If **any** fail → fix before continuing.

---

## Transition to the SQLite Lab

You are now ready for:

> **Hands-On Lab: MCP with a Simple Database (SQLite)**

That lab will **extend this same project** by adding:

```
mcp/
├── data/
├── scripts/
```

No restructuring required.

---

## One-Line Summary

**This prereq establishes a single, correctly structured MCP project so the SQLite lab can focus on data grounding and agentic reasoning—not filesystem or module errors.**
