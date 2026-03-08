# Hands-On Lab

# Understanding Subagents in GitHub Copilot (VS Code)

This lab explains how **subagents work in GitHub Copilot in Visual Studio Code** and gives you hands-on exercises to observe real behavior.

You will learn:

* what subagents are
* why they exist
* how they differ from normal chat interactions
* how they support **parallel reasoning**
* how they help manage **context windows and token usage**

Subagents in VS Code are independent AI workers that can be delegated focused subtasks. Official VS Code docs state that each subagent runs in **its own context window**, and VS Code can run multiple subagents **in parallel** for multi-part tasks. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

---

## What Is a Subagent?

A **subagent** is a temporary AI worker that a main agent spawns to handle a specific subtask.

Conceptually:

```text
Main Agent
   |
   |-- Subagent: security review
   |-- Subagent: performance review
   |-- Subagent: accessibility review
```

Each subagent:

* runs in a **separate model invocation**
* has its own **context window**
* returns its findings to the main agent

VS Code documentation explicitly says subagents run in their own context window and do not add noise to the main conversation. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

---

## Why Subagents Exist

Large tasks often involve **multiple independent analyses**.

Example:

```text
Analyze this repository for:
- security issues
- performance problems
- accessibility violations
```

If one agent tries to do everything in one reasoning chain:

* the context window grows
* reasoning becomes tangled
* results become harder to structure

Subagents let Copilot **divide the work into focused tasks** and then combine the results. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

---

## Independent Context Windows

Each subagent receives its own prompt and context.

Example:

### Main Agent Context

```text
User prompt
Planning instructions
```

### Security Subagent Context

```text
User request
Security analysis instructions
Relevant files
```

### Performance Subagent Context

```text
User request
Performance analysis instructions
Relevant files
```

This isolation is one of the biggest advantages of subagents. Microsoft’s documentation says subagents operate in their own dedicated context window rather than expanding the main agent’s context window. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

---

## Parallel Execution

Subagents can run **in parallel**.

Conceptually:

```text
Main Agent
     |
     |--- Subagent A (security)
     |--- Subagent B (performance)
     |--- Subagent C (accessibility)
```

The main agent can delegate multiple analyses at once, wait for them all to finish, and then combine the results into one response. VS Code documentation describes parallel subagent execution for independent tasks. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

---

## Why Parallelization Matters

Parallelization gives you three major benefits.

### Faster analysis

Multiple tasks can complete at the same time instead of one after another.

### Better reasoning

Each subagent stays focused on one concern.

### Better context control

Instead of one large prompt, Copilot can use several smaller, isolated prompts.

---

## Subagents vs Custom Agents

These concepts are related, but they are not the same thing.

* **Custom agent**: a defined role such as Planner, Architect, or Coder
* **Subagent**: a temporary delegated execution handling a subtask
* **Orchestrator**: the agent coordinating the workflow

A custom agent is the reusable definition. A subagent is the actual delegated run. VS Code’s docs distinguish agent definitions from delegated subagent execution. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/overview?utm_source=chatgpt.com)][2])

---

## Real-World Use Cases

Subagents are especially useful for:

### Codebase analysis

```text
security review
performance review
dependency audit
```

### Documentation generation

```text
API documentation
architecture overview
deployment guide
```

### Refactoring analysis

```text
test coverage
dead code
dependency risks
```

These work well because each area can be analyzed independently and then summarized together. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

---

## Exercise 1 — Triggering Parallel Subagents

Open Copilot Chat in **Agent mode**.

Use this prompt:

```text
Analyze this project using three parallel subagents:

1. Security risks
2. Performance bottlenecks
3. Code maintainability

Return a summarized report.
```

Observe:

* how Copilot divides the analysis
* whether results are grouped by category
* whether the final answer feels like a combined report rather than one long stream of reasoning

Discussion questions:

* Did Copilot treat each analysis independently?
* Did the results appear aggregated afterward?
* Did the final structure feel cleaner than a normal one-pass answer?

---

## Exercise 2 — Sequential vs Parallel Reasoning

Run these two prompts separately.

### Prompt A

```text
Analyze this repository for security issues.
Then analyze it for performance issues.
Then analyze maintainability problems.
```

### Prompt B

```text
Run three parallel subagents analyzing:

security
performance
maintainability
```

Compare the outputs for:

* response structure
* reasoning clarity
* output organization
* how much the sections feel blended versus separated

Discussion question:

* Which prompt produced a clearer and more structured report?

Expected insight:

Prompt A often produces a more linear, single-threaded answer. Prompt B often produces cleaner separation between categories because each analysis can be handled independently before aggregation. This matches Microsoft’s description of subagents as context-isolated workers that can run in parallel. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])


---

## Key Takeaways

1. Subagents break large problems into smaller reasoning tasks.

2. Each subagent runs with its **own context window**. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

3. The main agent waits for subagent results before continuing. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

4. Subagents can run **in parallel**, which can improve speed and structure. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

5. Parallel reasoning often produces **clearer, more organized outputs**.

6. Subagents are **temporary executions**, not permanent roles.

7. Custom agents define roles; subagents perform delegated work. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/overview?utm_source=chatgpt.com)][2])

8. Subagents help control **context size and token usage**. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][1])

9. Orchestrator agents coordinate subagent workflows.

10. Prompt structure affects reasoning architecture: one long prompt encourages one long reasoning chain, while delegated prompts encourage more modular analysis.

[1]: https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com "Subagents in Visual Studio Code"
[2]: https://code.visualstudio.com/docs/copilot/agents/overview?utm_source=chatgpt.com "Using agents in Visual Studio Code"


<html><head></head><body><p><strong>Subagents in GitHub Copilot for VS Code were introduced in late 2025.</strong></p><h3>Timeline (most accurate public milestones)</h3><p><strong>Oct 28, 2025 — Introduced</strong></p><ul><li><p>GitHub added <strong>context-isolated subagents</strong> to Copilot in VS Code.</p></li><li><p>The feature allows the main agent to <strong>delegate focused tasks (research, testing, analysis, refactoring)</strong> to separate agents running in isolated contexts. (<a href="https://github.blog/changelog/2025-10-28-github-copilot-in-visual-studio-code-gets-upgraded/?utm_source=chatgpt.com" title="GitHub Copilot in Visual Studio Code gets upgraded">The GitHub Blog</a>)</p></li></ul><p><strong>Late 2025 — Expanded documentation and usage</strong></p><ul><li><p>Documentation and tutorials describing subagents started appearing around <strong>Nov–Dec 2025</strong>, explaining them as mini-agents that execute a task in their own context window and return results to the main agent. (<a href="https://imaginet.com/2025/mastering-subagents-in-vs-code-copilot-how-to-actually-use-them/?utm_source=chatgpt.com" title="Mastering Subagents in VS Code + Copilot - Imaginet">Imaginet</a>)</p></li></ul><h3>What subagents actually changed</h3><p>Subagents added a <strong>multi-agent architecture inside Copilot</strong>:</p><ul><li><p>A <strong>main agent</strong> receives the task.</p></li><li><p>It <strong>spawns subagents</strong> for focused subtasks.</p></li><li><p>Each subagent runs in its <strong>own context window</strong>, preventing the main chat from getting overloaded.</p></li><li><p>VS Code can run <strong>multiple subagents in parallel</strong>, then aggregate their results. (<a href="https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com" title="Subagents in Visual Studio Code">Visual Studio Code</a>)</p></li></ul><p>Example pattern:</p><pre><code>Main Agent (orchestrator)

 ├─ Subagent: security analysis
 ├─ Subagent: performance analysis
 └─ Subagent: code quality review
</code></pre><p>Each runs independently → results are returned → the main agent synthesizes them.</p><h3>Where this fits in the Copilot evolution</h3>
Year | Feature
-- | --
2021 | Copilot code completion
2023 | Copilot Chat
Early 2025 | Agent Mode introduced
Oct 2025 | Subagents + multi-agent workflows
2026 | Multi-agent orchestration, custom agents, Codex/Claude agents

<h3>Key architectural insight</h3><p>Subagents were introduced primarily to solve <strong>context window problems</strong> and enable <strong>parallel task delegation</strong> inside agent workflows. (<a href="https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com" title="Subagents in Visual Studio Code">Visual Studio Code</a>)</p><p>This is why complex prompts like:</p><blockquote><p>“Analyze security, performance, and maintainability”</p></blockquote><p>can now run <strong>three parallel subagents</strong> instead of forcing one model to reason through everything sequentially.</p><hr><p>If you want, I can also show the <strong>exact VS Code version where subagents first appeared (1.10x range)</strong> and how it evolved into <strong>custom agents + orchestrator workflows</strong> you’re using in your labs.</p></body></html>**Subagents in GitHub Copilot for VS Code were introduced in late 2025.**

### Timeline (most accurate public milestones)

**Oct 28, 2025 — Introduced**

* GitHub added **context-isolated subagents** to Copilot in VS Code.
* The feature allows the main agent to **delegate focused tasks (research, testing, analysis, refactoring)** to separate agents running in isolated contexts. ([[The GitHub Blog](https://github.blog/changelog/2025-10-28-github-copilot-in-visual-studio-code-gets-upgraded/?utm_source=chatgpt.com)][1])

**Late 2025 — Expanded documentation and usage**

* Documentation and tutorials describing subagents started appearing around **Nov–Dec 2025**, explaining them as mini-agents that execute a task in their own context window and return results to the main agent. ([[Imaginet](https://imaginet.com/2025/mastering-subagents-in-vs-code-copilot-how-to-actually-use-them/?utm_source=chatgpt.com)][2])

### What subagents actually changed

Subagents added a **multi-agent architecture inside Copilot**:

* A **main agent** receives the task.
* It **spawns subagents** for focused subtasks.
* Each subagent runs in its **own context window**, preventing the main chat from getting overloaded.
* VS Code can run **multiple subagents in parallel**, then aggregate their results. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][3])

Example pattern:

```
Main Agent (orchestrator)

 ├─ Subagent: security analysis
 ├─ Subagent: performance analysis
 └─ Subagent: code quality review
```

Each runs independently → results are returned → the main agent synthesizes them.

### Where this fits in the Copilot evolution

| Year       | Feature                                                       |
| ---------- | ------------------------------------------------------------- |
| 2021       | Copilot code completion                                       |
| 2023       | Copilot Chat                                                  |
| Early 2025 | **Agent Mode** introduced                                     |
| Oct 2025   | **Subagents + multi-agent workflows**                         |
| 2026       | Multi-agent orchestration, custom agents, Codex/Claude agents |

### Key architectural insight

Subagents were introduced primarily to solve **context window problems** and enable **parallel task delegation** inside agent workflows. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/subagents?utm_source=chatgpt.com)][3])

This is why complex prompts like:

> “Analyze security, performance, and maintainability”

can now run **three parallel subagents** instead of forcing one model to reason through everything sequentially.

