Absolutely — below is a **much clearer, tighter rewrite** that:

* Makes **one canonical project root** explicit
* Shows **exact directory structure at every step**
* Aligns **perfectly** with the SQLite lab that follows
* Removes ambiguity about *where* the MCP server lives
* Prevents the ES module + path issues you just hit

This version is designed so someone can follow it **mechanically** and end up with the *exact* structure the SQLite lab expects.

---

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

This server:

* Prints a valid MCP manifest
* Exposes one capability: `ping`
* Has no logic, no HTTP, no database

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

## Step 11: Verify MCP Server Invocation

In Copilot Chat (Agent Mode), ask:

> Can you ping the prereq MCP server?

Expected behavior:

* Copilot selects an MCP tool
* The `ping` capability is invoked
* Copilot receives `{ status: "ok" }`
* Copilot confirms the server is reachable

If this fails:

* Confirm `.mcp.json` is in `mcp/`
* Confirm `server.js` prints **only JSON**
* Restart VS Code again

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
