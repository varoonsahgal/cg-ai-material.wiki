

The raw files used:

Orchestrator
[https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/orchestrator.agent.md](https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/orchestrator.agent.md)

Planner
[https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/planner.agent.md](https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/planner.agent.md)

Coder
[https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/coder.agent.md](https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/coder.agent.md)

Designer
[https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/designer.agent.md](https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/designer.agent.md)

---

# Hands-On Lab

# Building a Smart Equipment Telemetry Dashboard with Copilot Subagents

The following diagram shows how subagents work. The main agent receives your task, delegates subtasks to one or more subagents that each run in their own context window, and then combines the results:

<img width="956" height="462" alt="Screenshot 2026-03-04 at 1 38 03 PM" src="https://github.com/user-attachments/assets/d713aa8d-2220-4fc9-af31-fa43d5a5f494" />

Subagents are blocking relative to the main agent: the main agent waits for subagent results before continuing. VS Code may run multiple subagents concurrently (in parallel) and then returns all results; only after those results are available does the main agent proceed.

---

# Overview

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

Your system will consist of **four agents**.

```
Orchestrator
 ├ Planner
 ├ Coder
 ├ Designer
```

Each agent performs a **single responsibility**.

Agent roles:

Orchestrator
Coordinates the work and delegates tasks

Planner
Creates the implementation plan (planning only, no code)

Coder
Implements the core logic for our codebase (and follows mandatory coding principles)

Designer
Handles UI/UX design tasks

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

all at once.

This often produces:

* messy architecture
* fragile code
* inconsistent UI structure

Instead we break the problem into **specialized roles**.

```
User Request
     ↓
Orchestrator
     ↓
Planner
     ↓
Designer
     ↓
Coder
```

Each agent focuses on **one responsibility**.

---

# What is a Subagent?

A **subagent** is an AI agent that another agent can call.

In this system:

```
Orchestrator → Planner
Orchestrator → Designer
Orchestrator → Coder
```

The orchestrator **never writes code itself**.

It simply coordinates the team.

---

# Step 0 - Enable custom agents as subagents

In order for your Custom Agents to be used as Subagents, you need to enable a setting in VSCODE.  Go to Settings and enable this setting here, you can do it for both workspace and user for now:


<img width="583" height="277" alt="Screenshot 2026-03-05 at 1 38 07 PM" src="https://github.com/user-attachments/assets/3f7890a8-fc82-4886-9a90-98069392114a" />

You will also need to enable memory as well (2 settings for that):

<img width="686" height="453" alt="Screenshot 2026-03-05 at 1 58 52 PM" src="https://github.com/user-attachments/assets/1568722c-7821-40a2-806d-36b862143cbb" />

# Step 0.1 - Add context7 MCP Server:

In extensions, search for `@mcp context7`.  Go ahead and install it - note that you do NOT need an API key in order for it to work:

<img width="590" height="313" alt="Screenshot 2026-03-05 at 2 07 28 PM" src="https://github.com/user-attachments/assets/47534bc1-592b-4fc5-a90b-020a8d75d67c" />


This MCP server will allow some of our custom agents to get up to date documentation for its programming tasks.  Quite useful!

# Step 0.2 - note on models
You will note that in our custom agents we actually use different models.  Why?  Simply because some models are better at certain things - like Gemini is quite good as a designer, Claude is quite good as an orchestrator (although we dont use it to save on tokens), and GPT Codex is a specialized model for coding hence we use it as our coder.


# Step 1 — Create the Project

Create a React + Vite project.  Note that you can probably skip the `npm install` - the scaffolding of the project should be ready to run once you run npx

```
npx create-vite jd-dashboard --template react
cd jd-dashboard
npm install # you can probably skip npm install 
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

Create a directory where we will define our custom agents.

VS Code detects any `.md` files in the `.github/agents` folder of your workspace as custom agents.

```
.github/agents
```

Custom agent files are Markdown files and use the `.agent.md` extension.

Inside that folder we will add the agents used by this lab.

<img width="357" height="137" alt="Screenshot 2026-03-04 at 11 18 17 PM" src="https://github.com/user-attachments/assets/9c96e75f-d2ca-437b-b108-77eecbbd298d" />

---

# Step 3 — Orchestrator Agent

Create this file:

```
.github/agents/orchestrator.agent.md
```

Instead of manually typing the agent definition, copy the contents from the repository below and paste it into this file.

Raw file:

https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/orchestrator.agent.md

This file defines the **central coordinating agent** that:

* receives the user request
* calls the Planner
* determines parallel work phases
* delegates tasks to Designer and Coder agents

---

# Step 4 — Planner Agent

Create:

```
.github/agents/planner.agent.md
```

Copy the contents from:

https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/planner.agent.md

The Planner agent:

* researches the codebase
* checks documentation using Context7
* identifies edge cases
* produces a structured implementation plan

The planner **never writes code**.

---

# Step 5 — Coder Agent

Create:

```
.github/agents/coder.agent.md
```

Copy the contents from:

https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/coder.agent.md

The Coder agent:

* implements features
* follows mandatory coding principles
* uses Context7 documentation before writing code
* keeps code flat, explicit, and regenerable

---

# Step 6 — Designer Agent

Create:

```
.github/agents/designer.agent.md
```

Copy the contents from:


https://raw.githubusercontent.com/varoonsahgal/copilot-instructions/refs/heads/main/designer.agent.md

The Designer agent:

* owns UI/UX decisions
* focuses on usability and visual design
* ensures the interface is intuitive and accessible

---

# Step 7 — Run the Orchestrator

Open Copilot Chat and select the **Orchestrator** custom agent.

<img width="545" height="317" alt="Screenshot 2026-03-04 at 2 59 47 PM" src="https://github.com/user-attachments/assets/f8cdace6-b801-40b2-ae02-3ea695dee6ca" />

Then simply prompt:

```
Build a JD-style Smart Equipment Telemetry Dashboard in this React (Vite) repo.

Requirements:
- Dashboard UI with four widgets:
  - Engine temperature: show value + unit; warning state above a threshold
  - Fuel level: show percentage; warning state below a threshold
  - GPS location: show lat/long + “last updated” time for location
  - Alerts panel: empty state + multiple alerts; severity levels info/warn/critical with clear visual indicators
- Use mock telemetry data (no backend).
- Keep components small and composable, minimal abstraction, predictable state flow.
- Handle missing values gracefully (“—” / “Unknown”).
- Include an overall “Last updated” timestamp for the dashboard.

```

You don't need to provide detailed instructions on which agents to call (our MOCK dev team)...

The Orchestrator already knows how to coordinate the team.

Expected workflow:

```
Planner → returns plan (steps, edge cases, open questions)

Designer → UI/UX decisions + styling direction

Coder → implementation work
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

1. How could YOU use this paradigm in your own projects?

1. Why separate planning and implementation into different agents?

1. Why is it valuable to have an orchestrator coordinating multiple specialist agents instead of a single AI writing all the code?

1. How does the orchestrator prevent agents from conflicting with each other when working in parallel?

1. What advantages does file-based scoping and delegation have compared to putting all instructions into a single chat prompt?

1. How could this multi-agent workflow scale to larger systems or teams?


Also read here: https://github.com/varoonsahgal/copilot-instructions/wiki/Agent-orchestration:-Why-Our-Coder-Agent-Uses-Context7


