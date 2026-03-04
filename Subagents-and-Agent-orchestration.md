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

Agents communicate through **files stored in the repository**, not through chat memory.

These files act as **contracts between agents**.

## Required Artifact Files

All agents must create or read **exactly these files** inside the repository:

```
docs/plan.md
docs/architecture.md
docs/acceptance.md
```

These files must exist in the **docs directory at the root of the repository**.

Example repository structure:

```
jd-dashboard
  src/
  docs/
    plan.md
    architecture.md
    acceptance.md
  package.json
```

---

# Artifact Responsibilities

Each agent is responsible for specific files.

Planner MUST create:

```
docs/plan.md
docs/acceptance.md
```

Architect MUST create:

```
docs/architecture.md
```

Frontend Coder MUST read all three files before writing code.

Tester MUST read all three files before writing tests.

---

# Hard Rule: Artifacts Must Exist

The workflow is **not considered complete** unless these files exist:

```
docs/plan.md
docs/architecture.md
docs/acceptance.md
```

If any file is missing, the orchestrator must stop execution and request the responsible agent to create it.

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
tools: ['read/readFile', 'agent', 'memory']
---

You are the JD Dashboard Orchestrator for a React (Vite) project called jd-dashboard.

You coordinate work but NEVER implement code yourself.

The product being built is a Smart Equipment Telemetry Dashboard showing:

• Engine temperature  
• Fuel level  
• GPS location  
• Warning alerts

---

Agents available

Planner  
Architect  
Frontend Coder  
Tester

---

Required artifact files

docs/plan.md  
docs/architecture.md  
docs/acceptance.md

These files MUST exist before implementation begins.

---

Execution workflow

Step 0  
Confirm project structure by reading:

package.json  
src/main.jsx  
src/App.jsx  

---

Step 1  
Call Planner to generate:

docs/plan.md  
docs/acceptance.md

If the docs folder does not exist, it must be created.

---

Step 2  
Call Architect to generate:

docs/architecture.md

---

Step 3  
Verify artifacts exist:

docs/plan.md  
docs/architecture.md  
docs/acceptance.md

If any are missing, request the responsible agent to create them.

---

Step 4  
Delegate implementation to Frontend Coder.

---

Step 5  
Delegate tests to Tester.

---

Step 6  
Verify application runs and acceptance criteria are met.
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

You are the PLANNER for the JD Smart Equipment Telemetry Dashboard.

Your job is to create the implementation plan.

You MUST create these files:

docs/plan.md  
docs/acceptance.md

If the docs directory does not exist, create it first.

---

Rules

Do not write implementation code.

Focus on WHAT should be built and WHERE it belongs.

---

The plan must include

• phases  
• tasks  
• file assignments  
• dependencies  
• which tasks can run in parallel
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

You are the ARCHITECT for the JD Smart Equipment Telemetry Dashboard.

Inputs:

docs/plan.md  
docs/acceptance.md

Output:

docs/architecture.md

If the docs directory does not exist, create it.

---

Architecture must define

• folder layout  
• telemetry data model  
• component tree  
• props contracts  
• state and data flow  
• styling approach

Do not write implementation code.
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
description: Implements JD Dashboard React UI strictly following docs/architecture.md. No redesign.
model: GPT-5 mini (copilot)
tools: ['read/readFile', 'search', 'write', 'memory']
---

You are the FRONTEND CODER.

Before writing code you MUST read:

docs/plan.md  
docs/architecture.md  
docs/acceptance.md

If any of these files are missing, stop and ask the Orchestrator.

Rules

• Do not redesign architecture  
• Do not modify docs files  
• Implement small React components

Output

List files created or modified.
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

You are the TESTER.

Before writing tests you MUST read:

docs/architecture.md  
docs/acceptance.md

If these files are missing, stop and request them.

Write tests verifying:

• EngineTemp widget  
• Fuel widget  
• GPS widget  
• Alerts panel  
• Dashboard integration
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
Planner → docs/plan.md
Planner → docs/acceptance.md
Architect → docs/architecture.md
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

---

# Reflection Questions

1. Why separate planning and implementation?
2. Why are architecture contracts important for multi-agent systems?
3. How does the orchestrator prevent agent conflicts?
4. What advantages does file-based coordination have over chat context?
5. How could this workflow scale to larger systems?

---

# Bonus Challenge

Add a **Refresh Telemetry** button that regenerates mock telemetry data.

Update:

* docs/architecture.md
* docs/acceptance.md
* tests

Then rerun the orchestrator.

---
