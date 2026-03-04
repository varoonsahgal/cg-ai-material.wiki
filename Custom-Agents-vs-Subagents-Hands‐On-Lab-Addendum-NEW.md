# Hands-On Lab Addendum: Custom Agents vs Subagents (and what this lab uses)

This lab uses **both custom agents and subagents** — they’re related, but they’re not the same thing.

You’ll define **custom agents** in your repo (the five agent profiles), and then you’ll **run them as subagents** when the Orchestrator delegates work.

---

## What this lab uses (clear answer)

### ✅ Custom agents (you define these)

You create five agent profiles as files:

* `Orchestrator`
* `Planner`
* `Architect`
* `Frontend Coder`
* `Tester`

These are **custom agents** because they are **user-defined agent profiles** with explicit instructions, tool access, model selection, and behavior constraints, stored as files in the repo. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/custom-agents?utm_source=chatgpt.com)][1])

### ✅ Subagents (Copilot runs these)

When you do:

* `Orchestrator → Planner`
* `Orchestrator → Architect`
* `Orchestrator → Frontend Coder`
* `Orchestrator → Tester`

…the Orchestrator is **invoking subagents**: separate agent runs that do focused work and report back. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][2])

So in plain terms:

* **Custom agents** = the *roles you configure*
* **Subagents** = the *delegated runs Copilot spins up* to execute a role on a task

---

## Custom agents: what they are (and what they control)

A **custom agent** is a reusable, named agent profile you configure (instructions + behavior) so you can pick it from the agent dropdown or invoke it in chat.

Custom agents typically define things like:

* **name / description** (what it’s for)
* **model** (which model Copilot should use for that agent)
* **tools** (what it can/can’t do: read, write, search, run terminal tools, etc.)
* **handoffs** (guided transitions to other agents) ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/custom-agents?utm_source=chatgpt.com)][1])

In this lab:

* The Orchestrator’s “never implement” rule is a **custom agent constraint**
* The Planner’s “write docs/plan.md + docs/acceptance.md, no code” rule is a **custom agent constraint**
* Tool restrictions (like Planner not having `write`) are **custom agent controls**

---

## Subagents: what they are (and why they matter)

A **subagent** is an **independent agent execution** spawned to handle a delegated subtask.

VS Code describes subagents as independent agents that can do focused work and report results back. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][2])

### The key benefit: subagents run in their own context window

When the Orchestrator spawns a subagent, that subagent runs in a **separate context window**. This matters because:

* It **doesn’t “pollute”** the Orchestrator’s main chat context with all the intermediate reasoning, scanning output, or exploration.
* The subagent can do “heavy” work (analyzing files, producing a plan, drafting contracts) and then return a **condensed result** back to the caller. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][2])

VS Code’s documentation is explicit about this: subagents run in their **own context window** so they don’t add noise to the main conversation. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][2])

### Parallelism (why you phase + parallelize)

VS Code also supports running **multiple subagents in parallel** when tasks are independent, which is why your Orchestrator definition includes explicit “file overlap” rules and phases. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][2])

---

## How to recognize “custom agent” vs “subagent” while you work

Use this mental model:

### If you’re editing `.agents/*.agent.md`

You’re working on **custom agent definitions** (configuration artifacts).

### If you see Orchestrator delegating work

You’re using **subagents at runtime** (execution artifacts).

Example:

* **Custom agent definition**: `Planner` is defined with “write docs/plan.md and docs/acceptance.md”
* **Subagent execution**: Orchestrator spawns a Planner run to produce those docs for this specific dashboard request

---

## Why this lab intentionally uses both

This lab is designed to show a production-style pattern:

1. **Stabilize behavior** with custom agents (repeatable roles + guardrails)
2. **Scale execution** with subagents (delegation + context isolation + parallelism)
3. **Prevent drift** with file-based contracts (`docs/plan.md`, `docs/architecture.md`, `docs/acceptance.md`)

That combination is what makes multi-agent work reliable instead of “one giant prompt” chaos.

---

## Quick mapping to this lab’s workflow

**Custom agents (configured):**

* Orchestrator (coordination-only)
* Planner (plan + acceptance)
* Architect (architecture contract)
* Frontend Coder (implementation)
* Tester (tests)

**Subagents (executed):**

* Every time Orchestrator calls one of the other four agents to do real work, that run is a subagent execution in an isolated context window. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][2])

[1]: https://code.visualstudio.com/docs/copilot/customization/custom-agents?utm_source=chatgpt.com "Custom agents in VS Code"
[2]: https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com "Subagents in Visual Studio Code"