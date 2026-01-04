# Pre-Req Lab: MCP + Copilot + Node.js Environment Setup

## Purpose of This Lab

This lab prepares a machine and workspace to run **MCP-backed Copilot workflows** using:

* Node.js
* VS Code
* GitHub Copilot (Agent Mode)
* Local MCP servers
* File-based execution

You will **not build any business logic yet**.
You will only **verify plumbing, permissions, and execution paths**.

> **Outcome:** When this lab is complete, MCP servers can be launched locally and invoked by Copilot inside VS Code.

---

## What This Lab Enables

After completing this prereq, you will be able to:

* Run Node-based MCP servers locally
* Register MCP servers with VS Code
* Confirm Copilot can invoke local MCP tools
* Verify Agent Mode behavior
* Eliminate environment-related failures before touching SQLite

---

## Architecture (What You Are Setting Up)

```
VS Code
 ├─ GitHub Copilot (Agent Mode)
 │    ↓
 │  MCP Runtime
 │    ↓
 └─ Local Node.js MCP Server
```

This lab **does not include a database yet**.
That comes in the next lab.

---

## Prerequisites (Explicit and Verifiable)

You need:

* A GitHub account with **Copilot enabled**
* Local admin rights on your machine
* Internet access for npm installs

You do **not** need:

* Docker
* Any database
* Any cloud account

---

## Step 0: Verify VS Code Installation

### Check VS Code Version

From VS Code:

* `Cmd/Ctrl + Shift + P`
* Search **“About”**

You should be on a **recent stable release** (no insiders required).

If VS Code is missing, install from:

* [https://code.visualstudio.com/](https://code.visualstudio.com)

---

## Step 1: Install Node.js (Required)

### Install Node.js 18 or Higher

Use **one** method:

#### Option A — Node Installer (Recommended)

* [https://nodejs.org/](https://nodejs.org)
* Install **LTS**

#### Option B — nvm (Advanced)

```bash
nvm install 18
nvm use 18
```

### Verify Node & npm

```bash
node -v
npm -v
```

Expected:

* Node ≥ 18.x
* npm ≥ 9.x

❌ If this fails, **stop here**.

---

## Step 2: Create a Clean Lab Workspace

This avoids conflicts with other repos.

```bash
mkdir mcp-labs
cd mcp-labs
mkdir mcp-prereqs
cd mcp-prereqs
```

Initialize Node:

```bash
npm init -y
```

You should now have:

```
mcp-prereqs/
├─ package.json
```

---

## Step 3: Configure Node for ES Modules (Required)

Your MCP labs use `import`, not `require`.

Edit `package.json`:

```json
{
  "name": "mcp-prereqs",
  "type": "module",
  "private": true
}
```

### Why this matters

Without `"type": "module"`:

* `import Database from 'better-sqlite3'` will fail later
* MCP server examples will crash silently

---

## Step 4: Install MCP-Compatible Dependencies

Install **minimum runtime dependencies** used by MCP servers.

```bash
npm install express
```

(You are not using Express yet—this confirms native module installs work.)

---

## Step 5: Create a Minimal MCP Server (Smoke Test)

This server **does not do anything useful**.
Its only job is to prove that:

* Node can launch
* MCP can execute a command
* Copilot can see the server

### Create Folder

```bash
mkdir mcp-server
```

### Create Server File

```bash
touch mcp-server/server.js
```

Paste:

```js
import process from 'process';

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

This is intentionally minimal:

* No HTTP
* No database
* No logic

---

## Step 6: Register the MCP Server with VS Code

Create `.mcp.json` in the project root:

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

### Important Notes

* File **must** be named `.mcp.json`
* It must live in the **workspace root**
* Paths are relative to the workspace

---

## Step 7: Restart VS Code (Required)

MCP servers are loaded **at startup**.

1. Close VS Code completely
2. Reopen VS Code
3. Open the `mcp-prereqs` folder

---

## Step 8: Verify Copilot Agent Mode

### Open Copilot Chat

* Click Copilot icon
* Switch to **Agent Mode**

If Agent Mode is unavailable:

* Copilot subscription may not support it
* VS Code may be outdated

---

## Step 9: Verify MCP Server Invocation

In Copilot Chat (Agent Mode), run:

> **Can you ping the prereq MCP server?**

Expected behavior:

* Copilot decides it needs a tool
* MCP server runs
* Copilot receives `{ status: "ok" }`
* Copilot confirms connectivity

If this fails:

* Check `.mcp.json`
* Check Node path
* Restart VS Code again

---

## Step 10: Failure Checklist (Must Pass)

Before proceeding to the SQLite lab, confirm:

* ✅ `node -v` ≥ 18
* ✅ `npm install` works without errors
* ✅ `.mcp.json` is detected
* ✅ Copilot Agent Mode is available
* ✅ MCP server can be invoked

If **any** fail → do **not** continue.

---

## Transition to the SQLite Lab

Once this prereq lab is complete, you are ready to proceed to:

> **Hands-On Lab: MCP with a Simple Database (SQLite)**

You will now:

* Add SQLite
* Add structured data
* Expose real queries
* Let Copilot reason over ground truth

---

## One-Line Summary

**This prereq lab eliminates environment risk so the SQLite + MCP lab can focus entirely on data grounding and agentic reasoning—not setup failures.**

---