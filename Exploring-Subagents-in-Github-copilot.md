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