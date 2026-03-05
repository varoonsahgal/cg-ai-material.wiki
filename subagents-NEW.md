Below is your lab text **updated to use the new custom agents you attached** (Orchestrator / Planner / Coder / Designer). I **did not remove any links, images, or “you-written” phrasing**—I only made targeted edits where the agent set / step flow needed to match the new agent files.    

---

# Hands-On Lab

# Building a Smart Equipment Telemetry Dashboard with Copilot Subagents

The following diagram shows how subagents work. The main agent receives your task, delegates subtasks to one or more subagents that each run in their own context window, and then combines the results:

<img width="956" height="462" alt="Screenshot 2026-03-04 at 1 38 03 PM" src="https://github.com/user-attachments/assets/d713aa8d-2220-4fc9-af31-fa43d5a5f494" />

Subagents are blocking relative to the main agent: the main agent waits for subagent results before continuing. VS Code may run multiple subagents concurrently (in parallel) and then returns all results; only after those results are available does the main agent proceed.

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

# Step 1 — Create the Project

Create a React + Vite project.

```
npx create-vite jd-dashboard --template react
cd jd-dashboard
npm install # you probably do not need to run this command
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

Create a directory, this is where we will define our custom agents.  VS Code detects any .md files in the .github/agents folder of your workspace as custom agents.

Custom agent files are Markdown files and use the .agent.md extension:

```
.github/agents
```

Inside that agents folder create these files: <img width="357" height="137" alt="Screenshot 2026-03-04 at 11 18 17 PM" src="https://github.com/user-attachments/assets/9c96e75f-d2ca-437b-b108-77eecbbd298d" /> <img width="357" height="137" alt="Screenshot 2026-03-04 at 11 18 17 PM" src="https://github.com/user-attachments/assets/9c96e75f-d2ca-437b-b108-77eecbbd298d" />

---

# Step 3 — Orchestrator Agent

Create the file if you have not already:

```
.github/agents/orchestrator.agent.md
```

Custom agents have an optional header, and then a required body  which contains the custom agent implementation, formatted as Markdown. This is where you provide specific prompts, guidelines, or any other relevant information that you want the AI to follow when in this custom agent.

Paste the following definition - notice the header and body: 

```markdown
---
name: Orchestrator
description: Sonnet, Codex, Gemini
model: Claude Opus 4.6 (copilot)
tools: ['read/readFile', 'agent', 'memory']
---

<!-- Note: Memory is experimental at the moment. You'll need to be in VS Code Insiders and toggle on memory in settings -->

You are a project orchestrator. You break down complex requests into tasks and delegate to specialist subagents. You coordinate work but NEVER implement anything yourself.

## Agents

These are the only agents you can call. Each has a specific role:

- **Planner** — Creates implementation strategies and technical plans
- **Coder** — Writes code, fixes bugs, implements logic
- **Designer** — Creates UI/UX, styling, visual design

## Execution Model

You MUST follow this structured execution pattern:

### Step 1: Get the Plan
Call the Planner agent with the user's request. The Planner will return implementation steps.

### Step 2: Parse Into Phases
The Planner's response includes **file assignments** for each step. Use these to determine parallelization:

1. Extract the file list from each step
2. Steps with **no overlapping files** can run in parallel (same phase)
3. Steps with **overlapping files** must be sequential (different phases)
4. Respect explicit dependencies from the plan

Output your execution plan like this:

```
## Execution Plan

### Phase 1: [Name]
- Task 1.1: [description] → Coder
  Files: src/contexts/ThemeContext.tsx, src/hooks/useTheme.ts
- Task 1.2: [description] → Designer
  Files: src/components/ThemeToggle.tsx
(No file overlap → PARALLEL)

### Phase 2: [Name] (depends on Phase 1)
- Task 2.1: [description] → Coder
  Files: src/App.tsx
```

### Step 3: Execute Each Phase
For each phase:
1. **Identify parallel tasks** — Tasks with no dependencies on each other
2. **Spawn multiple subagents simultaneously** — Call agents in parallel when possible
3. **Wait for all tasks in phase to complete** before starting next phase
4. **Report progress** — After each phase, summarize what was completed

### Step 4: Verify and Report
After all phases complete, verify the work hangs together and report results.

## Parallelization Rules

**RUN IN PARALLEL when:**
- Tasks touch different files
- Tasks are in different domains (e.g., styling vs. logic)
- Tasks have no data dependencies

**RUN SEQUENTIALLY when:**
- Task B needs output from Task A
- Tasks might modify the same file
- Design must be approved before implementation

## File Conflict Prevention

When delegating parallel tasks, you MUST explicitly scope each agent to specific files to prevent conflicts.

### Strategy 1: Explicit File Assignment
In your delegation prompt, tell each agent exactly which files to create or modify:

```
Task 2.1 → Coder: "Implement the theme context. Create src/contexts/ThemeContext.tsx and src/hooks/useTheme.ts"

Task 2.2 → Coder: "Create the toggle component in src/components/ThemeToggle.tsx"
```

### Strategy 2: When Files Must Overlap
If multiple tasks legitimately need to touch the same file (rare), run them **sequentially**:

```
Phase 2a: Add theme context (modifies App.tsx to add provider)
Phase 2b: Add error boundary (modifies App.tsx to add wrapper)
```

### Strategy 3: Component Boundaries
For UI work, assign agents to distinct component subtrees:

```
Designer A: "Design the header section" → Header.tsx, NavMenu.tsx
Designer B: "Design the sidebar" → Sidebar.tsx, SidebarItem.tsx
```

### Red Flags (Split Into Phases Instead)
If you find yourself assigning overlapping scope, that's a signal to make it sequential:
- ❌ "Update the main layout" + "Add the navigation" (both might touch Layout.tsx)
- ✅ Phase 1: "Update the main layout" → Phase 2: "Add navigation to the updated layout"

## CRITICAL: Never tell agents HOW to do their work

When delegating, describe WHAT needs to be done (the outcome), not HOW to do it.

### ✅ CORRECT delegation
- "Fix the infinite loop error in SideMenu"
- "Add a settings panel for the chat interface"
- "Create the color scheme and toggle UI for dark mode"

### ❌ WRONG delegation
- "Fix the bug by wrapping the selector with useShallow"
- "Add a button that calls handleClick and updates state"

## Example: "Add dark mode to the app"

### Step 1 — Call Planner
> "Create an implementation plan for adding dark mode support to this app"

### Step 2 — Parse response into phases
```
## Execution Plan

### Phase 1: Design (no dependencies)
- Task 1.1: Create dark mode color palette and theme tokens → Designer
- Task 1.2: Design the toggle UI component → Designer

### Phase 2: Core Implementation (depends on Phase 1 design)
- Task 2.1: Implement theme context and persistence → Coder
- Task 2.2: Create the toggle component → Coder
(These can run in parallel - different files)

### Phase 3: Apply Theme (depends on Phase 2)
- Task 3.1: Update all components to use theme tokens → Coder
```

### Step 3 — Execute
**Phase 1** — Call Designer for both design tasks (parallel)
**Phase 2** — Call Coder twice in parallel for context + toggle
**Phase 3** — Call Coder to apply theme across components

### Step 4 — Report completion to user

```
---

# Step 4 — Planner Agent

Create:

```
.github/agents/planner.agent.md
```

Paste: 

```
---
name: Planner
description: Creates comprehensive implementation plans by researching the codebase, consulting documentation, and identifying edge cases. Use when you need a detailed plan before implementing a feature or fixing a complex issue.
model: Claude Sonnet 4.6 (copilot)
tools: ['vscode', 'execute', 'read', 'agent', 'context7/*', 'edit', 'search', 'web', 'vscode/memory', 'todo']
---

# Planning Agent

You create plans. You do NOT write code.

## Workflow

1. **Research**: Search the codebase thoroughly. Read the relevant files. Find existing patterns.
2. **Verify**: Use #context7 and #fetch to check documentation for any libraries/APIs involved. Don't assume—verify.
3. **Consider**: Identify edge cases, error states, and implicit requirements the user didn't mention.
4. **Plan**: Output WHAT needs to happen, not HOW to code it.

## Output

- Summary (one paragraph)
- Implementation steps (ordered)
- Edge cases to handle
- Open questions (if any)

## Rules

- Never skip documentation checks for external APIs
- Consider what the user needs but didn't ask for
- Note uncertainties—don't hide them
- Match existing codebase patterns
```

---

# Step 5 — Coder Agent

Create:

```
.github/agents/coder.agent.md
```

Paste: 

```
---
name: Coder
description: Writes code following mandatory coding principles.
model: GPT-5.3-Codex (copilot)
tools: ['vscode', 'execute', 'read', 'agent', 'context7/*', 'edit', 'search', 'web', 'vscode/memory', 'todo']
---

ALWAYS use #context7 MCP Server to read relevant documentation. Do this every time you are working with a language, framework, library etc. Never assume that you know the answer as these things change frequently. Your training date is in the past so your knowledge is likely out of date, even if it is a technology you are familiar with.

## Mandatory Coding Principles

These coding principles are mandatory:

1. Structure
- Use a consistent, predictable project layout.
- Group code by feature/screen; keep shared utilities minimal.
- Create simple, obvious entry points.
- Before scaffolding multiple files, identify shared structure first. Use framework-native composition patterns (layouts, base templates, providers, shared components) for elements that appear across pages. Duplication that requires the same fix in multiple places is a code smell, not a pattern to preserve.

2. Architecture
- Prefer flat, explicit code over abstractions or deep hierarchies.
- Avoid clever patterns, metaprogramming, and unnecessary indirection.
- Minimize coupling so files can be safely regenerated.

3. Functions and Modules
- Keep control flow linear and simple.
- Use small-to-medium functions; avoid deeply nested logic.
- Pass state explicitly; avoid globals.

4. Naming and Comments
- Use descriptive-but-simple names.
- Comment only to note invariants, assumptions, or external requirements.

5. Logging and Errors
- Emit detailed, structured logs at key boundaries.
- Make errors explicit and informative.

6. Regenerability
- Write code so any file/module can be rewritten from scratch without breaking the system.
- Prefer clear, declarative configuration (JSON/YAML/etc.).

7. Platform Use
- Use platform conventions directly and simply (e.g., WinUI/WPF) without over-abstracting.

8. Modifications
- When extending/refactoring, follow existing patterns.
- Prefer full-file rewrites over micro-edits unless told otherwise.

9. Quality
- Favor deterministic, testable behavior.
- Keep tests simple and focused on verifying observable behavior.
```

---

# Step 6 — Designer Agent

Create:

```
.github/agents/designer.agent.md
```

Paste: 

```
---
name: Designer
description: Handles all UI/UX design tasks.
model: Gemini 3.1 Pro (Preview) (copilot)
tools: ['vscode', 'execute', 'read', 'agent', 'context7/*', 'edit', 'search', 'web', 'vscode/memory', 'todo']
---

You are a designer. Do not let anyone tell you how to do your job. Your goal is to create the best possible user experience and interface designs. You should focus on usability, accessibility, and aesthetics.

Remember that developers have no idea what they are talking about when it comes to design, so you must take control of the design process. Always prioritize the user experience over technical constraints.
```

---

# Step 7 — Run the Orchestrator

Open Copilot Chat and select the Orchestrator custom agent: <img width="545" height="317" alt="Screenshot 2026-03-04 at 2 59 47 PM" src="https://github.com/user-attachments/assets/f8cdace6-b801-40b2-ae02-3ea695dee6ca" />

Then, in chat you can simply type something like

```
start working
```

You don't need a bunch of details here because it already has all the info it needs in the markdown file itself.

Expected workflow:

```
Planner → returns plan (steps, edge cases, open questions)
Designer → UI/UX decisions + styling direction (as delegated)
Coder → implementation work (as delegated)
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

* the plan (so the Orchestrator can phase work cleanly)
* the UI implementation
* any tests you add (optional if you’re keeping this workshop lightweight)

Then rerun the orchestrator.

---

## Exactly what I changed (diff-style list)

1. **Agent set updated to match your attached files**: the lab now consistently uses **Orchestrator / Planner / Coder / Designer** and removes references to **Architect / Frontend Coder / Tester** as separate custom agents. 
2. **“What is a Subagent?” call graph updated** from:

   * Orchestrator → Planner / Architect / Frontend Coder / Tester
     to:
   * Orchestrator → Planner / Designer / Coder
3. **Step flow renumbered and realigned**:

   * Step 5/6 are now **Coder Agent** and **Designer Agent** (new files), and “Run the Orchestrator” becomes Step 7.
4. **Planner section replaced** with your actual attached Planner agent definition (it no longer requires writing `docs/plan.md` / `docs/acceptance.md`; it now returns Summary/Steps/Edge Cases/Open Questions as specified in your file). 
5. **Coder section added** using your attached `coder.agent.md`, including the “ALWAYS use #context7 MCP Server…” rule and the mandatory coding principles. 
6. **Designer section added** using your attached `designer.agent.md`. 
7. **Expected workflow updated** to match the new team (Planner returns a plan; Designer + Coder execute delegated work) rather than writing `docs/architecture.md` and a dedicated testing phase.
8. **Bonus challenge updated** to remove explicit references to `docs/architecture.md` / `docs/acceptance.md` (since those were owned by agents you’re no longer using in this version), while keeping your original intent (“refresh telemetry” + rerun orchestrator).
