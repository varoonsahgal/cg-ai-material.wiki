<html><head></head><body><p>Below is a <strong>fully rewritten student handout</strong> that <strong>embeds the exact agent definitions from the files you uploaded</strong> directly inside the exercise. Nothing points to external files — the definitions are <strong>included verbatim so students can copy-paste them directly</strong>.</p><hr><h1>Hands-On Lab</h1><h1>Building a Smart Equipment Telemetry Dashboard with Copilot Agents</h1><h2>Overview</h2><p>In this exercise you will build a <strong>Smart Equipment Telemetry Dashboard</strong> using <strong>GitHub Copilot custom agents and subagents inside VS Code</strong>.</p><p>Instead of asking Copilot a single prompt like:</p><blockquote><p>“Create a dashboard showing engine temperature, fuel level, GPS location, and alerts.”</p></blockquote><p>you will build a <strong>coordinated team of AI agents</strong> that collaborate to implement the system.</p><p>This mirrors how <strong>real engineering teams work</strong>.</p><hr><h1>What You Will Build</h1><p>You will implement a <strong>React (Vite) dashboard</strong> that displays simulated telemetry from farm equipment.</p><p>The dashboard will show:</p><ul><li><p>Engine temperature</p></li><li><p>Fuel level</p></li><li><p>GPS location</p></li><li><p>Alerts with severity indicators</p></li></ul><p>Example telemetry object:</p><pre><code>{
  engineTemp: 87,
  fuelLevel: 42,
  gps: { lat: 41.123, lon: -96.344 },
  alerts: [
    { severity: "warn", message: "Fuel below 50%" }
  ]
}
</code></pre><hr><h1>The AI Team</h1><p>Your system will consist of <strong>five agents</strong>.</p><pre><code>Orchestrator
 ├ Planner
 ├ Architect
 ├ Frontend Coder
 └ Tester
</code></pre><p>Each agent performs a <strong>single responsibility</strong>.</p>
Agent | Responsibility
-- | --
Orchestrator | Coordinates the work and delegates tasks
Planner | Creates the implementation plan
Architect | Defines system architecture and component contracts
Frontend Coder | Implements the React UI
Tester | Writes and validates automated tests

<hr><h1>Why Use Multiple Agents?</h1><p>A typical prompt-driven workflow looks like this:</p><pre><code>Prompt → AI → Code
</code></pre><p>But that forces the model to:</p><ul><li><p>plan architecture</p></li><li><p>design components</p></li><li><p>write code</p></li><li><p>define tests</p></li></ul><p>all at once.</p><p>This often produces:</p><ul><li><p>messy architecture</p></li><li><p>fragile code</p></li><li><p>missing tests</p></li><li><p>inconsistent UI structure</p></li></ul><p>Instead we break the problem into <strong>specialized roles</strong>.</p><pre><code>User Request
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
</code></pre><p>Each agent focuses on <strong>one responsibility</strong>.</p><hr><h1>What is a Subagent?</h1><p>A <strong>subagent</strong> is an AI agent that another agent can call.</p><p>In this system:</p><pre><code>Orchestrator → Planner
Orchestrator → Architect
Orchestrator → Frontend Coder
Orchestrator → Tester
</code></pre><p>The orchestrator <strong>never writes code itself</strong>.</p><p>It simply coordinates the team.</p><hr><h1>Contract-Driven Development</h1><p>Agents communicate through <strong>files</strong>, not chat.</p><p>Three key artifacts drive the workflow:</p><pre><code>docs/jd-dashboard/plan.md
docs/jd-dashboard/architecture.md
docs/jd-dashboard/acceptance.md
</code></pre><p>These documents act as <strong>contracts between agents</strong>.</p><p>Example:</p><p>Planner creates the plan<br>Architect creates the architecture contract<br>Frontend Coder implements exactly what the contract defines</p><hr><h1>Step 1 — Create the Project</h1><p>Create a React + Vite project.</p><pre><code>npx create-vite jd-dashboard --template react
cd jd-dashboard
npm install
code .
</code></pre><p>Project structure should look like:</p><pre><code>jd-dashboard
  src/
  package.json
  vite.config.js
</code></pre><hr><h1>Step 2 — Create the Agents Folder</h1><p>Create a directory:</p><pre><code>.agents/
</code></pre><p>Inside create:</p><pre><code>.agents/orchestrator.agent.md
.agents/planner.agent.md
.agents/architect.agent.md
.agents/frontend-coder.agent.md
.agents/tester.agent.md
</code></pre><hr><h1>Step 3 — Orchestrator Agent</h1><p>Create:</p><pre><code>.agents/orchestrator.agent.md
</code></pre><p>Paste the following <strong>exact definition</strong>:</p><pre><code>---
name: Orchestrator
description: JD Smart Equipment Dashboard Orchestrator (React + Vite). Coordinates Planner, Architect, Frontend Coder, Tester. Never implements.
model: Claude Haiku 4.5 (copilot)
# note: using the copilot version for stronger repo/code understanding while coordinating work.
tools: ['read/readFile', 'agent', 'memory']
---

&lt;!-- Note: Memory is experimental at the moment. You'll need to be in VS Code Insiders and toggle on memory in settings --&gt;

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

* `docs/jd-dashboard/plan.md`
* `docs/jd-dashboard/architecture.md`
* `docs/jd-dashboard/acceptance.md`

---

## Execution Model

### Step 0: Confirm Baseline

Read:

* `package.json`
* `src/main.jsx`
* `src/App.jsx`

Confirm this is a Vite React project.

---

### Step 1: Get the Plan

Call **Planner** to generate:

</code></pre><p>docs/jd-dashboard/plan.md<br>docs/jd-dashboard/acceptance.md</p><pre><code>
---

### Step 2: Create Architecture Contract

Call **Architect** to generate:

</code></pre><p>docs/jd-dashboard/architecture.md</p><pre><code>
---

### Step 3: Parse Into Phases

Use file assignments to determine which tasks can run in parallel.

---

### Step 4: Execute Each Phase

Spawn agents and wait for phase completion before continuing.

---

### Step 5: Verify and Report

Ensure:

- application runs
- tests exist
- acceptance criteria are met
</code></pre><hr><h1>Step 4 — Planner Agent</h1><p>Create:</p><pre><code>.agents/planner.agent.md
</code></pre><p>Paste this:</p><pre><code>---
name: Planner
description: JD Dashboard Planner. Produces phased plan + acceptance criteria with explicit file assignments. No code.
model: GPT-5.3-Codex (copilot)
tools: ['read/readFile', 'search', 'memory']
---

You are the **PLANNER** for the **JD Smart Equipment Telemetry Dashboard** (React + Vite).

Your job is to convert the user request into a concrete, executable plan that the Orchestrator can phase/parallelize.

## Your responsibilities

You MUST:
1. Read enough of the repo to understand structure (`package.json`, `src/main.*`, `src/App.*`).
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
</code></pre><hr><h1>Step 5 — Architect Agent</h1><p>Create:</p><pre><code>.agents/architect.agent.md
</code></pre><p>Paste:</p><pre><code>---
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
</code></pre><hr><h1>Step 6 — Frontend Coder Agent</h1><p>Create:</p><pre><code>.agents/frontend-coder.agent.md
</code></pre><p>Paste:</p><pre><code>---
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
</code></pre><hr><h1>Step 7 — Tester Agent</h1><p>Create:</p><pre><code>.agents/tester.agent.md
</code></pre><p>Paste:</p><pre><code>---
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
</code></pre><hr><h1>Step 8 — Run the Orchestrator</h1><p>Open Copilot chat and run:</p><pre><code>@Orchestrator

Build a Smart Equipment Telemetry Dashboard
showing engine temperature, fuel level,
GPS location, and alerts.
</code></pre><p>Expected flow:</p><pre><code>Planner → plan.md
Architect → architecture.md
Frontend Coder → UI
Tester → tests
</code></pre><hr><h1>Expected Dashboard Layout</h1><pre><code>Dashboard
--------------------------------
Engine Temp | Fuel Level
GPS Location | Alerts
</code></pre><hr><h1>Reflection Questions</h1><ol><li><p>Why separate <strong>planning and implementation</strong>?</p></li><li><p>What problems occur when a single AI agent does everything?</p></li><li><p>Why are <strong>architecture contracts</strong> important?</p></li><li><p>How does the orchestrator prevent conflicts between agents?</p></li><li><p>How could this workflow extend to backend services?</p></li></ol><hr><h1>Bonus Challenge</h1><p>Add a <strong>Refresh Telemetry</strong> button that regenerates mock data.</p><p>Update:</p><ul><li><p>architecture contract</p></li><li><p>acceptance criteria</p></li><li><p>tests</p></li></ul><p>Then rerun the orchestrator.</p><hr><p>This lab demonstrates how <strong>agent orchestration turns AI into a coordinated engineering team instead of a single assistant.</strong></p></body></html>