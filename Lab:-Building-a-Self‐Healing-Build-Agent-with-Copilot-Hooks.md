# Notes before you start

This lab incorporates a **CRITICAL KEY THING **:

> The validator must return structured feedback that the agent can use to **fix the problem automatically**, creating a **closed-loop workflow**.

In other words:

```text
Agent action
↓
Hook runs deterministic validator
↓
Validator returns structured error
↓
Agent fixes the issue
↓
Hook runs again → passes
```

This is a TRUE **“self-validating agent” pattern** .

---


# Building a Self-Healing Build Agent with Copilot Hooks

In the previous lab you built a **Smart Equipment Telemetry Dashboard** using multiple Copilot agents.

Your AI team looked like this:

```
Orchestrator
 ├ Planner
 ├ Coder
 └ Designer
```

The agents could collaborate to implement features in your React dashboard.

However, one important problem still exists.

AI agents can introduce **build errors**.

For example:

* missing imports
* syntax errors
* invalid React components

In real software teams this is caught by **CI pipelines**.

In this lab you will move that validation **inside the agent workflow itself**.

The result will be a **self-healing agent system**.

---

# Lab Goal

Teach your AI agents to automatically verify that the project still builds.

Every time the agent edits code:

```
Agent edits code
↓
Hook runs build validator
↓
If build fails → agent receives error
↓
Agent fixes code
↓
Build passes
```

This introduces **deterministic validation** into the agent loop.

---

# Why This Matters

Normally development looks like this:

```
Developer writes code
↓
CI pipeline runs build
↓
Developer fixes errors
```

With AI agents the workflow becomes:

```
Agent writes code
↓
Validator runs automatically
↓
Agent fixes errors
```

This creates a **closed-loop system** where the agent validates its own work.

---

# Step 1 — Create the Hooks Directory

Create this folder in your repository:

```
.github/hooks
```

Hooks allow VS Code Copilot to run scripts at certain lifecycle events.

We will use:

```
PostToolUse
```

This means:

> Run validation **after an agent successfully uses a tool** such as editing a file.

---

# Step 2 — Create the Hook Configuration

Create this file:

```
.github/hooks/build-validation.json
```

Add the following configuration:

```
{
  "version": 1,
  "hooks": {
    "PostToolUse": [
      {
        "toolNames": ["editFile", "writeFile"],
        "command": "node .github/scripts/run-build-validator.cjs",
        "cwd": ".",
        "timeoutSec": 20
      }
    ]
  }
}
```

This tells Copilot:

```
Whenever an agent edits code
↓
run our build validator
```

---

# Step 3 — Create the Build Validator Script

Create this file:

```
.github/scripts/run-build-validator.cjs
```

Add the following script.

```
const { execSync } = require("child_process");

function output(obj) {
  process.stdout.write(JSON.stringify(obj));
}

try {

  execSync("npm run build", { stdio: "pipe" });

  output({
    continue: true
  });

} catch (error) {

  const message = error.stdout?.toString() || error.message;

  output({
    decision: "block",
    reason: "Build failed",
    hookSpecificOutput: {
      hookEventName: "PostToolUse",
      additionalContext:
        "The project build failed. Fix the following errors:\n\n" + message
    },
    systemMessage: "Build validation failed. The agent must fix the build."
  });

}
```

---

# Why This Script Works

This script runs:

```
npm run build
```

If the build fails:

1. the hook blocks completion
2. the build error is injected into the agent conversation
3. the agent fixes the code

This is a **critical trick**:

The validator returns **structured feedback** that the agent can use to repair the problem.

---

# Step 4 — Verify Your Build Script

Ensure your project has a build script.

In `package.json`:

```
"scripts": {
  "dev": "vite",
  "build": "vite build"
}
```

Test it manually:

```
npm run build
```

It should succeed before continuing.

---

# Step 5 — Force a Build Failure

To demonstrate the validation loop we will intentionally create an error.

Open:

```
src/App.jsx
```

Add this broken import:

```
import BatteryWidget from "./BatteryWidget"
```

Do **not** create the component.

This guarantees a build error.

---

# Step 6 — Trigger the Agent

Open Copilot Chat, create a new chat window to get a clean new context (and save tokens), and select the **Orchestrator** agent.

Run the following prompt:

```
Add a battery health widget to the telemetry dashboard.

Requirements:
- show battery percentage
- show warning below 20%
- integrate into existing dashboard layout
```

The agent will begin modifying the code.

---

# Step 7 — Observe the Hook Trigger

When the agent edits files:

```
editFile tool runs
↓
PostToolUse hook triggers
↓
build validator runs
```

The validator runs:

```
npm run build
```

The build fails with an error like:

```
Module not found: BatteryWidget
```

The hook sends that error back to the agent.

---

# Step 8 — Watch the Agent Fix the Problem

The agent will respond by:

1. creating the missing component
2. fixing the import
3. updating the dashboard layout

The hook runs again automatically.

Now the build succeeds.

---

# What Students Should See

Students should observe the full loop:

```
Agent writes code
↓
Build validator runs
↓
Build fails
↓
Agent fixes error
↓
Build succeeds
```

This is a **self-healing agent system**.

---

# Why This Lab Is Powerful

This pattern mirrors real engineering systems.

Companies already run validation like this:

```
lint
typecheck
build
tests
```

Hooks allow those validations to run **inside the AI workflow itself**.

The agent becomes responsible for fixing its own mistakes.

---

# Reflection Questions

1. Why is a deterministic validator more reliable than telling the agent to “check its work”?

2. What part of this system is deterministic and what part is probabilistic?

3. How does this compare to a traditional CI pipeline?

4. What other validations could you add to this workflow?

5. How would this approach scale to large codebases?

---

# Key Insight

The main lesson of this lab is:

```
Prompts guide AI behavior
Hooks enforce engineering rules
Validators create reliable AI systems
```

Or more simply:

```
LLM reasoning + deterministic validation
```

This is the foundation of **self-validating agent workflows**.
