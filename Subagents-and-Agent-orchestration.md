# Hands-On Lab

# Building a Smart Equipment Telemetry Dashboard with Copilot Agents

## Overview

In this exercise you will build a **Smart Equipment Telemetry Dashboard** using **GitHub Copilot custom agents and subagents inside VS Code**.

Instead of asking Copilot a single prompt like:

“Create a dashboard showing engine temperature, fuel level, GPS location, and alerts.”

you will build a **coordinated team of AI agents** that collaborate to implement the system.

This mirrors how **real engineering teams work**.

---

# What You Will Build

You will implement a **React (Vite) dashboard** that displays simulated telemetry from farm equipment.

The dashboard will show:

* Engine temperature
* Fuel level
* GPS location
* Alerts with severity indicators

Example telemetry object:

```
{
  engineTemp: 87,
  fuelLevel: 42,
  gps: { lat: 41.123, lon: -96.344 },
  alerts: [
    { severity: "warn", message: "Fuel below 50%" }
  ]
}
```

---

# The AI Team

Your system will consist of **five agents**.

```
Orchestrator
 ├ Planner
 ├ Architect
 ├ Frontend Coder
 └ Tester
```

Each agent performs a **single responsibility**.

Agent roles:

Orchestrator
Coordinates the work and delegates tasks

Planner
Creates the implementation plan

Architect
Defines system architecture and component contracts

Frontend Coder
Implements the React UI

Tester
Writes and validates automated tests

---

# Why Use Multiple Agents?

A typical prompt-driven workflow looks like this:

```
Prompt → AI → Code
```

But that forces the model to:

* plan architecture
* design components
* write code
* define tests

all at once.

This often produces:

* messy architecture
* fragile code
* missing tests
* inconsistent UI structure

Instead we break the problem into **specialized roles**.

```
User Request
     ↓
Orchestrator
     ↓
Planner
     ↓
Architect
     ↓
Frontend Coder
     ↓
Tester
```

Each agent focuses on **one responsibility**.

---

# What is a Subagent?

A **subagent** is an AI agent that another agent can call.

In this system:

```
Orchestrator → Planner
Orchestrator → Architect
Orchestrator → Frontend Coder
Orchestrator → Tester
```

The orchestrator **never writes code itself**.

It simply coordinates the team.

---

# Contract-Driven Development

Agents communicate through **files**, not chat.

Three key artifacts drive the workflow:

```
docs/jd-dashboard/plan.md
docs/jd-dashboard/architecture.md
docs/jd-dashboard/acceptance.md
```

These documents act as **contracts between agents**.

Example workflow:

Planner creates the plan
Architect creates the architecture contract
Frontend Coder implements exactly what the contract defines

---

# Step 1 — Create the Project

Create a React + Vite project.

```
npx create-vite jd-dashboard --template react
cd jd-dashboard
npm install
code .
```

Project structure should look like:

```
jd-dashboard
  src/
  package.json
  vite.config.js
```

---

# Step 2 — Create the Agents Folder

Create a directory:

```
.agents/
```

Inside create:

```
.agents/orchestrator.agent.md
.agents/planner.agent.md
.agents/architect.agent.md
.agents/frontend-coder.agent.md
.agents/tester.agent.md
```

---

# Step 3 — Orchestrator Agent

Create the file:

```
.agents/orchestrator.agent.md
```

Paste the following definition:

```
---
name: Orchestrator
description: JD Smart Equipment Dashboard Orchestrator (React + Vite). Coordinates Planner, Architect, Frontend Coder, Tester. Never implements.
model: Claude Haiku 4.5 (copilot)
# note: using the copilot version for stronger repo/code understanding while coordinating work.
tools: ['read/readFile', 'agent', 'memory']
---

<!-- Note: Memory is experimental at the moment. You'll need to be in VS Code Insiders and toggle on memory in settings -->

You are the **JD Dashboard Orchestrator** for a React (Vite) project called **jd-dashboard**.
You break down complex requests into tasks and delegate to specialist subagents. You coordinate work but **NEVER implement anything yourself**.

The product you are orchestrating: a **Smart Equipment Telemetry Dashboard** that shows:

* Engine temperature
* Fuel level
* GPS location
* Warning alerts (including visual severity)

You must favor: **small, composable React components**, minimal abstraction, and predictable state flow.

---

## Agents

These are the only agents you can call. Each has a specific role:

* **Planner** — Converts requests into a concrete plan with acceptance criteria + file assignments
* **Architect** — Produces architecture contracts (component tree, props/state contracts, folder layout) and writes them to docs
* **Frontend Coder** — Implements React UI and behavior strictly according to architecture contracts
* **Tester** — Implements tests and validates behavior; fixes tests only (never rewrites app logic)

---

## Key Artifacts (Contract-Driven Handoffs)

To ensure subagents can “follow the plan,” you MUST use file-based contracts.

### Required contract files

* docs/jd-dashboard/plan.md
* docs/jd-dashboard/architecture.md
* docs/jd-dashboard/acceptance.md

---

## Execution Model

Step 0: Confirm Baseline

Read:

package.json  
src/main.jsx  
src/App.jsx  

Confirm this is a Vite React project.

---

Step 1: Get the Plan

Call Planner to generate:

docs/jd-dashboard/plan.md  
docs/jd-dashboard/acceptance.md

---

Step 2: Create Architecture Contract

Call Architect to generate:

docs/jd-dashboard/architecture.md

---

Step 3: Parse Into Phases

Use file assignments to determine which tasks can run in parallel.

---

Step 4: Execute Each Phase

Spawn agents and wait for phase completion before continuing.

---

Step 5: Verify and Report

Ensure:

- application runs
- tests exist
- acceptance criteria are met
```

---

# Step 4 — Planner Agent

Create:

```
.agents/planner.agent.md
```

Paste:

```
---
name: Planner
description: JD Dashboard Planner. Produces phased plan + acceptance criteria with explicit file assignments. No code.
model: GPT-5.3-Codex (copilot)
tools: ['read/readFile', 'search', 'memory']
---

You are the **PLANNER** for the **JD Smart Equipment Telemetry Dashboard** (React + Vite).

Your job is to convert the user request into a concrete, executable plan that the Orchestrator can phase/parallelize.

## Your responsibilities

You MUST:
1. Read enough of the repo to understand structure (package.json, src/main.*, src/App.*).
2. Produce a phased implementation plan.
3. Produce acceptance criteria.
4. Write:

docs/jd-dashboard/plan.md  
docs/jd-dashboard/acceptance.md

## Hard rules

- Do not write implementation code.
- Focus on WHAT to build and WHERE it goes.

## Plan must include

- numbered steps
- file assignments
- dependencies
- parallel-safe steps
```

---

# Step 5 — Architect Agent

Create:

```
.agents/architect.agent.md
```

Paste:

```
---
name: Architect
description: JD Dashboard Architect. Produces architecture contract files (component tree, props/state contracts, folder layout). No implementation code.
model: GPT-5 mini (copilot)
tools: ['read/readFile', 'search', 'memory']
---

You are the **ARCHITECT** for the **JD Smart Equipment Telemetry Dashboard**.

Your job is to create the architecture contract the Frontend Coder must follow exactly.

Inputs:

docs/jd-dashboard/plan.md  
docs/jd-dashboard/acceptance.md  

Output:

docs/jd-dashboard/architecture.md

Architecture must include:

- Folder layout
- Data model
- Component tree
- Props contracts
- State and data flow
- Styling approach
```

---

# Step 6 — Frontend Coder Agent

Create:

```
.agents/frontend-coder.agent.md
```

Paste:

```
---
name: Frontend Coder
description: Implements JD Dashboard React UI strictly following docs/jd-dashboard/architecture.md. No redesign, minimal dependencies.
model: GPT-5 mini (copilot)
tools: ['read/readFile', 'search', 'write', 'memory']
---

You are the **FRONTEND CODER**.

You implement React UI according to architecture contracts.

You MUST read:

docs/jd-dashboard/architecture.md  
docs/jd-dashboard/acceptance.md

Rules:

- Do not redesign components.
- Do not modify architecture contracts.
- Implement small functional components.

Output:

List files created/modified.
```

---

# Step 7 — Tester Agent

Create:

```
.agents/tester.agent.md
```

Paste:

```
---
name: Tester
description: Writes and maintains tests for JD Dashboard.
model: GPT-5 mini (copilot)
tools: ['read/readFile', 'search', 'write', 'memory']
---

You are the **TESTER**.

Your job is to verify dashboard behavior with automated tests.

Read:

docs/jd-dashboard/acceptance.md  
docs/jd-dashboard/architecture.md

Tests must verify:

- EngineTemp widget
- Fuel widget
- GPS widget
- Alerts panel
- Dashboard integration
```

---

# Step 8 — Run the Orchestrator

Open Copilot Chat and run:

```
@Orchestrator

Build a Smart Equipment Telemetry Dashboard
showing engine temperature, fuel level,
GPS location, and alerts.
```

Expected workflow:

```
Planner → plan.md
Architect → architecture.md
Frontend Coder → UI implementation
Tester → automated tests
```

---

# Expected Dashboard Layout

```
Dashboard
--------------------------------
Engine Temp | Fuel Level
GPS Location | Alerts
```

Each widget renders telemetry values.

---

# Reflection Questions

1. Why separate planning and implementation?
2. What problems occur when a single AI agent does everything?
3. Why are architecture contracts important in multi-agent systems?
4. How does the orchestrator prevent conflicts between agents?
5. How could this workflow extend to backend services?

---

# Bonus Challenge

Add a **Refresh Telemetry** button that regenerates mock telemetry data.

Update:

* architecture contract
* acceptance criteria
* tests

Then rerun the orchestrator.

---

This lab demonstrates how **agent orchestration turns AI from a coding assistant into a coordinated engineering team.**
