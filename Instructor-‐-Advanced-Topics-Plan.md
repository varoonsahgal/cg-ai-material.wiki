<div align="center">

# 🎓 Instructor · Advanced Topics Plan

![For](https://img.shields.io/badge/For-Instructors-8250df?style=flat-square) ![Updated](https://img.shields.io/badge/Updated-Oct%202026-6e7781?style=flat-square)

</div>

> **What this is:** a menu of follow‑up modules that build directly on Modules 2–4. Each entry lists *why it's a natural next step*, prerequisites, learning objectives, a lab outline, a less‑guided challenge, and timing. Pick 3–5 for a two‑day advanced workshop, or run them as a "Module 5" series.

## 🗺️ How the topics connect

```mermaid
flowchart LR
    M2["Module 2<br/>Agents · Skills · Hooks"] --> A1["5.1 Context engineering"] & A2["5.2 Evaluating agents"] & A4["5.4 Plugins & distribution"]
    M3["Module 3–4<br/>MCP"] --> A6["5.6 MCP Apps"] & A7["5.7 MCP auth with OAuth"] & A8["5.8 Long-running work (Tasks)"]
    M2 & M3 --> A3["5.3 Headless & cloud automation"] --> A10["5.10 Governance at scale"]
    A1 & A2 --> A5["5.5 Multi‑harness teams"]
    A3 & A7 --> A9["5.9 Observability"]
```

## 📅 Suggested two‑day workshop

| Day | Morning | Afternoon |
|---|---|---|
| **1 · Quality & cost** | 5.1 Context engineering · 5.2 Evaluating agents | 5.4 Plugins & distribution · mini capstone |
| **2 · Production** | 5.3 Headless & cloud automation · 5.7 MCP auth | 5.9 Observability · 5.10 Governance · final demos |

---

## 5.1 · Context engineering and cost control
**Why next:** students saw in Labs 2.04 and .19 that tokens = AI credits and that long agent loops degrade quality. This turns that observation into a skill.
**Prereqs:** 2.02, 2.04, .19.
**Objectives:** explain the context window budget; use `/compact`, `/fork`, Explore subagents, memory files and narrow skills to keep context small; measure the effect.
**Lab outline (75 min)**
1. Baseline: run the 2.15 feature request; record tokens from the Agent Debug Logs Summary.
2. Apply five techniques, one at a time: shorter instructions, Explore subagent for research, Lightweight model for subagents, progressive‑disclosure skill files, fresh chats per phase.
3. Plot tokens vs output quality (rubric score).
**Challenge:** cut credits ≥ 40 % without dropping the rubric score.
**Resources:** VS Code *Context engineering guide* and *Optimize usage* guide (docs → Agents → Guides).

## 5.2 · Evaluating agents, skills and prompts
**Why next:** every lab ended with "did it work?" judged by eye. Real teams need repeatable evals before changing an agent file.
**Prereqs:** 2.02, 2.09, 4.05.
**Objectives:** build a small golden‑task set; score outputs with deterministic checks (build, tests, lint) plus a rubric reviewer agent; detect regressions when instructions change.
**Lab outline (90 min)**
1. Write 5 golden tasks for the dashboard (e.g. "add a widget for X").
2. A script runs each task via Copilot CLI in a scratch branch and collects build/test results.
3. A read‑only Reviewer agent scores against a rubric with `VERDICT` lines.
4. Change one line in `coder.agent.md` and compare scores.
**Challenge:** make the eval run in GitHub Actions on PRs that touch `.github/agents/**` or `.github/skills/**`.

## 5.3 · Headless and cloud automation
**Why next:** 2.14 introduced the cloud agent; 2026 added Copilot CLI GA, automations and agent merge.
**Prereqs:** 2.12, 2.14.
**Objectives:** run agents non‑interactively (Copilot CLI); start cloud sessions from issues, schedules and failing workflows; configure `copilot-setup-steps.yml`; review and merge agent PRs safely.
**Lab outline (90 min)**
1. Copilot CLI: run a skill headlessly with an explicit tool allow‑list.
2. VS Code **Automations** (preview): a weekly "dependency bump + tests" task.
3. Cloud agent triggered by a failing Actions run; steer with `@copilot`; use agent merge for review feedback.
**Challenge:** an end‑to‑end "nightly maintenance" pipeline with a human approval gate before merge.

## 5.4 · Packaging and distributing: agent plugins
**Why next:** students built agents, skills, hooks and MCP configs. Teams need to share them as one unit.
**Prereqs:** 2.09, 2.12, 3.08.
**Objectives:** structure an **Agent Plugins 1.0** package (`plugin.json` + agents/skills/hooks/MCP); install from a local path and a marketplace; version and update it; understand enterprise‑managed plugins.
**Lab outline (60 min):** package the Module 2 team → install in a fresh repo → ship v1.1 with a changed skill → observe the update.
**Challenge:** a plugin for the 4.06 capstone that a classmate installs with zero manual steps.

## 5.5 · Multi‑harness teams: Copilot, Claude and Codex
**Why next:** VS Code 1.140+ runs Copilot, Claude and Codex harnesses side by side; AGENTS.md and skills are portable.
**Prereqs:** 2.06, 2.07.
**Objectives:** compare harness behavior (hooks format, subagents, instructions files); keep one portable setup (AGENTS.md, `.agents/skills`); choose a harness per task.
**Lab outline (60 min):** run the same task in three harnesses from the Agents window; diff results, cost and logs; move harness‑specific rules into the right files.
**Challenge:** a repo layout where all three harnesses follow the same project rules without duplication.

## 5.6 · MCP Apps: interactive UI from servers
**Why next:** Lab 4.01 showed resources and prompts; MCP Apps (extension `io.modelcontextprotocol/ui`) let a tool return an interactive view.
**Prereqs:** 4.01, 4.02. Enable `chat.mcp.apps.enabled` (experimental).
**Objectives:** understand the Apps extension model (UI resources, sandboxed iframe, host bridge); build a tool that renders a chart of fleet alerts; test it in the Inspector's **Apps** tab.
**Lab outline (90 min):** start from the SDK's Apps example → render `evaluate_alerts` output as a table → wire a button that calls back into a tool.
**Challenge:** an "acknowledge alert" form that updates the server and re‑renders.

## 5.7 · MCP authorization with OAuth 2.1
**Why next:** 4.04 used a static API key and asked students to research OAuth.
**Prereqs:** 4.04.
**Objectives:** explain Protected Resource Metadata, authorization servers, scopes, `iss` validation and Client ID Metadata Documents; protect a server with `requireBearerAuth`; map scopes to tool visibility.
**Lab outline (90 min):** run a local identity provider (any OIDC dev server) → configure the SDK's bearer middleware → connect from VS Code → reader vs admin scopes.
**Challenge:** step‑up authorization when a reader calls an admin tool.

## 5.8 · Long‑running work with the Tasks extension
**Why next:** real operations (backups, deployments, bulk migrations) outlive a single tool call.
**Prereqs:** 4.00, 4.03.
**Objectives:** use the `io.modelcontextprotocol/tasks` extension (create, poll with `tasks/get`, cancel); report progress; combine with elicitation for approvals mid‑task.
**Lab outline (60 min):** a `rebuild_search_index` tool that runs as a task; watch it in the Inspector's **Tasks** tab.
**Challenge:** resumable tasks that survive a server restart (persist state under a handle).

## 5.9 · Observability for agents and MCP servers
**Why next:** debug logs (2.04) are per‑session; production needs fleet‑wide visibility.
**Prereqs:** 2.04, 4.04.
**Objectives:** emit OpenTelemetry traces from MCP servers (the SDK propagates `traceparent` in `_meta`); correlate agent sessions with tool calls; build a cost and latency dashboard.
**Lab outline (75 min):** add OTel to the remote server → run a local collector + Jaeger → trace one agent request end to end.
**Challenge:** an alert when any tool's p95 latency or error rate crosses a threshold.

## 5.10 · Governance at scale
**Why next:** everything students built must be rolled out to many developers safely.
**Prereqs:** most of Modules 2–4.
**Objectives:** organization custom agents and instructions; MCP allow‑lists (`chat.mcp.access`); requiring sandboxing via managed settings; AI‑credit budgets per cost center; usage metrics for the Agents window; a review process for new skills and MCP servers.
**Lab outline (60 min, discussion‑heavy):** draft a one‑page "AI agent platform policy" for a 200‑developer org using a provided template; peer review.
**Challenge:** a checklist‑driven review of a third‑party MCP server and skill (publisher, permissions, network access, data handling, update policy) before approving it.

---

## 🧰 Instructor prep checklist
- [ ] VS Code ≥ 1.140 on every machine; Node 24 LTS; Copilot plan with enough AI credits (budget ~300 credits per student per day of agent labs)
- [ ] Pre‑pull `npx @modelcontextprotocol/inspector@2` and the SDK packages to a local npm cache for flaky Wi‑Fi
- [ ] A sandbox GitHub org with the cloud agent enabled for 2.14 and 5.3
- [ ] Re‑check model names in `.agent.md` frontmatter the week before class (models are retired often)
- [ ] Skim the latest VS Code release notes (weekly) for renamed settings
