# Student Handout

# How GitHub Copilot Uses Subagents in VS Code

## Overview

Modern versions of **GitHub Copilot in VS Code** support a capability called **subagents**. Subagents allow the main Copilot agent to **break a complex task into smaller specialized tasks** and delegate those tasks to separate agents.

This creates a **multi-agent workflow**, where a primary agent coordinates work performed by multiple subordinate agents.

Understanding how subagents are triggered is important when designing **structured prompts, custom agents, or orchestrator workflows**.

---

# What Is a Subagent?

A **subagent** is a temporary agent that performs a specific subtask on behalf of the main agent.

Typical responsibilities might include:

* analyzing security risks
* reviewing architecture
* checking performance bottlenecks
* examining test coverage
* researching dependencies

The main agent gathers the results from each subagent and then **combines the findings into a final response**.

Conceptually:

```
User Prompt
      ↓
Main Copilot Agent
      ↓
 ├─ Subagent: Security Review
 ├─ Subagent: Performance Review
 └─ Subagent: Maintainability Review
      ↓
Aggregated Report
```

Each subagent operates independently and returns results to the main agent.

---

# When Are Subagents Used?

There are **two ways subagents can be used**.

## 1. The Agent Decides Automatically

Copilot may automatically spawn subagents when it detects that a task can be **decomposed into independent analyses**.

Example prompt:

```
Analyze this repository for:
- security issues
- performance problems
- maintainability concerns
```

Because these tasks are independent, Copilot may run them as **parallel analyses**.

Typical scenarios where Copilot may create subagents automatically:

* analyzing multiple aspects of a codebase
* reviewing different types of technical risks
* performing separate research tasks
* evaluating multiple design concerns

In these situations, Copilot recognizes that the work can be **performed concurrently**.

---

## 2. You Explicitly Request Subagents

You can also instruct Copilot to use subagents directly.

Example:

```
Use three parallel subagents to analyze this repository:

1. Security risks
2. Performance bottlenecks
3. Code maintainability

Return a combined report.
```

This approach often produces:

* clearer structure
* more consistent analysis sections
* more predictable reasoning

Explicit delegation is particularly useful when you want **consistent workflow behavior**.

---

# Subagents in Custom Agent Workflows

Subagents become even more important when building **custom Copilot agents**.

In this case, an orchestrator agent can explicitly delegate tasks to other agents using the **agent tool**.

Example orchestrator structure:

```
User
  ↓
Orchestrator Agent
  ├─ Planner Agent
  ├─ Architect Agent
  ├─ Frontend Agent
  └─ Tester Agent
```

The orchestrator coordinates work across multiple agents, each with a specific responsibility.

This pattern is commonly used in **structured AI development workflows**.

---

# Parallel vs Sequential Execution

When multiple subagents are created, VS Code may run them **in parallel**.

Example workflow:

```
Main Agent
   ↓
Spawn Subagents
   ↓
Run Analyses in Parallel
   ↓
Wait for Results
   ↓
Aggregate Findings
```

Even when subagents run concurrently, the **main agent waits for all results** before continuing.

This ensures that the final response is based on the complete set of findings.

---

# Important Detail: Structured Output vs Real Subagents

Sometimes Copilot produces output that **looks like separate analyses**:

```
Security Analysis
Performance Analysis
Maintainability Analysis
```

However, this does not always mean that true subagents were used.

In some cases, the model simply structured its reasoning internally within a single agent execution.

True subagents involve **separate agent runs with isolated context windows**.

---

# Key Takeaways

• Subagents allow Copilot to break complex tasks into smaller tasks.

• The main agent coordinates subagents and aggregates results.

• Subagents can be created **automatically** or **explicitly requested**.

• VS Code may run multiple subagents **in parallel**.

• Custom Copilot agents often rely on explicit subagent delegation.

Understanding when and how subagents are used helps you design **more structured and reliable AI workflows**.

---

# References

GitHub Copilot

* Visual Studio Code Documentation — *Copilot Agents and Subagents*
  [https://code.visualstudio.com/docs/copilot/agents/subagents](https://code.visualstudio.com/docs/copilot/agents/subagents)

* GitHub Changelog — *Copilot in VS Code agent capabilities*
  [https://github.blog/changelog/](https://github.blog/changelog/)

* GitHub Copilot Documentation — *Agent mode and multi-agent workflows*
  [https://docs.github.com/en/copilot](https://docs.github.com/en/copilot)

---
