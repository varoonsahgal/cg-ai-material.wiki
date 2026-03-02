

> 🌾 Smart Equipment Dashboard (React)
> Using orchestration with
>
> ```
> Orchestrator
>  ├ Planner
>  ├ Architect
>  ├ Frontend coder
>  ├ Tester
> ```

---

# Exercise — Agent Orchestration with Copilot

## Build a Smart Equipment Dashboard using Custom Agents

### Goal

Use GitHub Copilot custom agents in VS Code to build a React dashboard using an orchestration workflow.

You will create:

* Orchestrator agent
* Planner agent
* Architect agent
* Frontend coder agent
* Tester agent

These agents will work together to generate a React application that displays equipment telemetry.

---

# Scenario

John Deere engineers need a dashboard showing telemetry from field equipment.

The dashboard must show:

* Engine temperature
* Fuel level
* GPS location
* Warning alerts

The system should be built using:

* React
* Functional components
* Clean architecture
* Unit tests

You will use **agent orchestration** instead of writing the code yourself.

---

# Part 1 — Create the project

Create a React project.

```
npx create-vite jd-dashboard --template react
cd jd-dashboard
npm install
code .
```

Open in VS Code.

Make sure Copilot Agents are enabled.

---

# Part 2 — Create agent folder

You can do this one by one if you like by doing CMD SHIFT P and then create custom agent and give each one a name:

Create:

```
.agents/
```

Inside:

```
.agents/orchestrator.agent.md
.agents/planner.agent.md
.agents/architect.agent.md
.agents/frontend.agent.md
.agents/tester.agent.md
```

---

# Part 3 — Orchestrator agent

.agents/orchestrator.agent.md

```
---
name: orchestrator
description: Coordinates work between planner, architect, frontend, and tester agents
tools: ['agent']
agents: ['planner','architect','frontend','tester']
model: claude-sonnet-4.5
---

You are the ORCHESTRATOR.

You do not write code.

You coordinate work between agents.

Workflow:

1. Understand request
2. Call planner
3. Call architect
4. Call frontend
5. Call tester
6. Report result

Rules:

- Never implement code
- Never design UI
- Never write tests
- Always delegate
```

---

# Part 4 — Planner agent

.agents/planner.agent.md

```
---
name: planner
description: Creates implementation plan
model: gpt-5.2
tools: ['read','search']
---

You are the PLANNER.

Your job:

- Analyze request
- Create detailed plan
- Break into tasks

Rules:

- Do not write code
- Do not design UI
- Only plan

Output format:

Plan:
Components:
Data model:
Steps:
```

---

# Part 5 — Architect agent

.agents/architect.agent.md

```
---
name: architect
description: Defines React architecture
model: gpt-5.2
tools: ['read','search']
---

You are the ARCHITECT.

Your job:

- Define folder structure
- Define components
- Define state model
- Define props
- Define hooks

Rules:

- Do not write full code
- Do not write tests
- Only design structure

Prefer:

- functional components
- hooks
- simple state
- clear naming
```

---

# Part 6 — Frontend agent

.agents/frontend.agent.md

```
---
name: frontend
description: Writes React UI code
model: gpt-5.2-codex
tools: ['read','write','search']
---

You are the FRONTEND CODER.

Your job:

- Implement React components
- Follow architecture
- Write clean code

Rules:

- Follow architect plan
- Do not redesign
- Do not change structure

Guidelines:

- functional components
- simple props
- no unnecessary abstraction
- readable code
```

---

# Part 7 — Tester agent

.agents/tester.agent.md

```
---
name: tester
description: Writes tests for React components
model: gpt-5.2
tools: ['read','write']
---

You are the TESTER.

Your job:

- Write tests
- Verify components
- Check props

Use:

- vitest
- react testing library

Rules:

- Do not change code
- Only test
```

---

# Part 8 — Run orchestration

Open Copilot chat.

Use:

```
@orchestrator

Build a React dashboard for equipment telemetry.

Features:

- Engine temperature
- Fuel level
- GPS location
- Warning alerts

Use clean architecture.
```

Watch:

* planner runs
* architect runs
* frontend runs
* tester runs

Students should see:

✔ multiple agent calls
✔ different models
✔ different prompts
✔ delegation

This is the wow moment.

---

# Part 9 — Improve orchestration

Ask students to refine:

```
@orchestrator

Improve the dashboard.

Add:

- status colors
- warning banner
- refresh button
```

Then:

```
@orchestrator

Fix failing tests
```

Then:

```
@orchestrator

Refactor UI to be more modular
```

Now they see real workflow.

---

# Part 10 — Discussion questions

Ask:

* Why not one agent?
* Why planner?
* Why architect?
* Why tester?
* Why orchestration?

Expected answers:

* better structure
* less hallucination
* better code
* reusable workflow
* closer to real dev team

---

# Part 11 — Optional JD realism upgrade

Prompt:

```
@orchestrator

Add tractor speed, PTO status, and field mode.
```

Feels real.

Students love this.

---

# If you want next

We can make this even more impressive:

* add MCP server
* add repo rules
* add skill
* add external signal → agent
* add PR workflow

Just say:

> make this exercise ADVANCED version

and we go next level.
