# Building Your First AI Agent Skill

In the previous lab you built a **multi-agent development team** using:

```
Orchestrator
 ├ Planner
 ├ Designer
 └ Coder
```

The Orchestrator coordinates work while the specialist agents execute tasks.

However, real development teams rely on **shared knowledge and standards**.

For example:

* UI component standards
* coding patterns
* error-handling rules
* architecture conventions

In AI systems, these reusable knowledge modules are implemented as **Agent Skills**.

In this lab you will create your **first Agent Skill** and watch your AI development team automatically use it.

---

# What You Will Learn

By the end of this exercise you will understand:

* what **Agent Skills** are
* how skills differ from prompts
* how skills are automatically discovered by agents
* how skills allow teams to encode **engineering standards**

---

# What Is an Agent Skill?

An **Agent Skill** is a reusable capability that extends what an AI agent can do.

A skill typically contains:

```
SKILL.md
(optional scripts)
(optional templates)
(optional documentation)
```

Skills are stored inside your repository so that agents can discover them.

Example location:

```
.github/skills/
```

When an agent encounters a task related to the skill, it can automatically load the instructions from the skill.

Think of skills as **reusable playbooks for AI agents**.

---

# Example Analogy

Without skills:

```
Prompt → AI → code
```

With skills:

```
Prompt
  ↓
Orchestrator
  ↓
Coder Agent
  ↓
React Widget Skill
  ↓
Consistent widget implementation
```

Instead of inventing a new design every time, the AI follows the **defined pattern inside the skill**.

---

# The Goal of This Lab

You will create a skill that teaches the AI how to build **dashboard widgets**.

Once the skill exists, the AI development team will automatically use it when creating new widgets.

---

# Step 1 — Create the Skills Folder

Inside your repository create the following directory:

```
.github/skills
```

Your project structure should now include:

```
jd-dashboard
  src/
  .github/
    agents/
    skills/
```

---

# Step 2 — Create Your First Skill

Create a new skill folder:

```
.github/skills/react-widget
```

Inside it create:

```
SKILL.md
```

Full path:

```
.github/skills/react-widget/SKILL.md
```

---

# Step 3 — Define the Skill

Add the following content to your **SKILL.md** file.

```
---
name: react-widget
description: Standard pattern for building telemetry dashboard widgets in this repository
---

# React Dashboard Widget Skill

Use this skill whenever creating a new dashboard widget.

This project uses a consistent widget design pattern.

All telemetry widgets must follow this structure.

## Widget Structure

Every widget should contain:

1. Widget container (card layout)
2. Widget title
3. Primary telemetry value
4. Optional warning state
5. Graceful handling of missing values

Example structure:

Widget
 ├ Title
 ├ Value
 └ Status indicator

## Visual Style

Widgets should:

- use a card layout
- maintain consistent padding
- clearly display the primary value
- include warning or critical indicators when thresholds are exceeded

## Error Handling

Telemetry values may be missing.

Always display:

"—" or "Unknown"

instead of crashing the component.

## Accessibility

Widgets must:

- support readable color contrast
- provide clear visual hierarchy
- avoid relying only on color for alerts

## Example Widget Types

This pattern should be used for:

- Engine Temperature
- Fuel Level
- Tire Pressure
- Oil Level
- Battery Status
```

---

# Step 4 — Verify the Skill Exists

Your project should now look like this:

```
.github
 ├ agents
 │   ├ orchestrator.agent.md
 │   ├ planner.agent.md
 │   ├ coder.agent.md
 │   └ designer.agent.md
 │
 └ skills
     └ react-widget
         └ SKILL.md
```

---

# Step 5 — Ask the AI Development Team to Add a Widget

Now return to **Copilot Chat** and select the **Orchestrator agent**.

Prompt:

```
Add a Tire Pressure widget to the dashboard.
```

Do **not** explain how the widget should be implemented.

---

# What Should Happen

The AI development team should coordinate work:

```
Planner
  ↓
Designer
  ↓
Coder
```

During implementation the **Planner subagent should automatically discover the `react-widget` skill** and follow the widget pattern defined inside it.

You may see something like this:

<img width="558" height="312" alt="Screenshot 2026-03-05 at 6 38 12 PM" src="https://github.com/user-attachments/assets/b26e06e8-71bd-4cc0-9496-9a798b1f1e84" />

Notice at the bottom it says `Read skill react-widget` - this tells us that it did indeed find the skill.  

---

# Step 6 — Observe the Output

Look for signs that the skill influenced the implementation.

Examples:

* consistent widget layout
* similar structure to other telemetry widgets
* graceful handling of missing telemetry values

The agent is now using **shared project knowledge** stored in the skill.

You may see something like this output at the end: 
<img width="585" height="224" alt="Screenshot 2026-03-05 at 6 44 10 PM" src="https://github.com/user-attachments/assets/b0bbfd77-dfef-47f5-9e02-5ed353b27c71" />

This is clearly in line with what we defined in the SKILL:
<img width="384" height="269" alt="Screenshot 2026-03-05 at 6 44 37 PM" src="https://github.com/user-attachments/assets/edbcb634-d358-4223-a6a1-f7d87ba5bfb8" />

---

# Why This Matters

Without skills, AI systems must invent patterns every time they generate code.

This leads to:

* inconsistent UI
* architectural drift
* duplicated logic

Skills allow teams to encode **engineering standards directly into the AI workflow**.  

Basically we get more DETERMINISTIC results with skills!

Instead of repeating instructions in prompts, the knowledge lives in the repository.

---

# Advanced Challenge

Extend the skill to include **threshold rules**.

Update the skill with rules like:

```
Temperature warning above 100°C
Fuel warning below 25%
```

Then ask the Orchestrator:

```
Add an Oil Temperature widget.
```

Observe how the AI implements warning states using the updated skill.

---

# Reflection Questions

1. How did the AI behavior change after the skill was added?

2. Why are skills better than repeatedly including instructions in prompts?

3. How could a company use skills to enforce coding standards?

4. What types of engineering knowledge would be valuable to encode as skills?

5. How might skills improve consistency across large AI-generated codebases?

---

# Key Insight

Agents coordinate tasks.

Skills encode expertise.

```
Orchestrator → coordination
Agents → execution
Skills → reusable knowledge
```

This pattern is becoming a **core architecture for AI-assisted software development systems**.
