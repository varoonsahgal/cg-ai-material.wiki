# Hands-On Lab

# Building a Self-Validating Telemetry Data Agent with Copilot Hooks

> **Lab theme**
> In the first lab, your agents built a telemetry dashboard.
> In this lab, you will teach the agents to **validate their own telemetry data automatically**.

In the original lab, your AI team built a **Smart Equipment Telemetry Dashboard** using custom agents:

```text
Orchestrator
 ├ Planner
 ├ Coder
 └ Designer
```

That gave you a coordinated multi-agent workflow.

Now you will add a new layer:

```text
Agent work
↓
Hook runs validator
↓
Agent receives deterministic feedback
↓
Agent fixes invalid data
```

This is powerful because hooks are **deterministic**. Unlike prompts and instructions, hooks run your code at specific lifecycle points with guaranteed behavior. VS Code explicitly positions hooks for automation, validation, audit trails, approvals, and policy enforcement. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

## Lab Goal

Add a **PostToolUse hook** that validates telemetry data files any time the agent edits them.

Your validator will check rules such as:

* `fuelLevel` must be between `0` and `100`
* `engineTemp` must be numeric or `null`
* `gps` must contain `lat` and `lon`
* `alerts` must use only `info`, `warn`, or `critical`
* telemetry files must have the expected shape

If the telemetry is invalid, the hook will send structured feedback back into the agent conversation so the agent can fix it. VS Code’s `PostToolUse` hook supports exactly this pattern by adding context back to the model and optionally blocking further processing. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

## What You Will Learn

By the end of this lab, you will understand:

* what Copilot hooks are
* how `PostToolUse` works
* how to add deterministic self-validation to agent workflows
* why “agents + code” is stronger than agent prompting alone

---

## Before You Begin

You should already have the original dashboard lab working.

You also need hooks to be available in your VS Code environment. Hooks are configured from JSON files in locations such as `.github/hooks/*.json`, and VS Code loads workspace hook files from that folder by default. Hooks are currently in Preview, and an organization can disable them. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

## What You Will Build

You will add:

* a telemetry data folder
* a sample telemetry JSON file
* a hook configuration file
* a Node.js validator script
* a dashboard change that reads telemetry from JSON
* a proof step where the hook catches bad telemetry and the agent fixes it

By the end, your repo will include:

```text
.github/
  hooks/
    telemetry-validation.json
    scripts/
      validate-telemetry-posttool.js

src/
  data/
    telemetry/
      current-telemetry.json
```

---

# Step 1 — Create a Telemetry Data Folder

Create this folder:

```text
src/data/telemetry
```

Create this file:

```text
src/data/telemetry/current-telemetry.json
```

Paste the following:

```json
{
  "scenarioId": "normal-operation",
  "label": "Normal Operation",
  "engineTemp": 87,
  "fuelLevel": 42,
  "gps": { "lat": 41.123, "lon": -96.344 },
  "alerts": [
    { "severity": "warn", "message": "Fuel below 50%" }
  ],
  "lastUpdated": "2026-03-05T18:00:00Z"
}
```

> **Why this step matters**
> The validator in this lab checks JSON telemetry files. That gives the hook a clean, deterministic input to validate.

---

# Step 2 — Create the Hooks Folder

Create this folder structure:

```text
.github/hooks/
.github/hooks/scripts/
```

VS Code looks for hook configuration files in `.github/hooks/*.json` by default. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

# Step 3 — Create the Hook Configuration File

Create:

```text
.github/hooks/telemetry-validation.json
```

Paste the following:

```json
{
  "version": 1,
  "hooks": {
    "PostToolUse": [
      {
        "type": "command",
        "command": "node .github/hooks/scripts/validate-telemetry-posttool.js",
        "cwd": ".",
        "timeoutSec": 15
      }
    ]
  }
}
```

This tells VS Code to run your validator script every time a tool completes successfully. `PostToolUse` fires after successful tool execution and can inject validation feedback back into the conversation. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

# Step 4 — Create the Telemetry Validator Script

Create:

```text
.github/hooks/scripts/validate-telemetry-posttool.js
```

Paste the following:

```js
const fs = require("fs");
const path = require("path");

function output(obj) {
  process.stdout.write(JSON.stringify(obj, null, 2));
}

function findTelemetryFiles(dir) {
  if (!fs.existsSync(dir)) return [];
  return fs
    .readdirSync(dir)
    .filter((file) => file.endsWith(".json"))
    .map((file) => path.join(dir, file));
}

function isValidSeverity(value) {
  return ["info", "warn", "critical"].includes(value);
}

function validateTelemetry(data, filePath) {
  const issues = [];

  if (typeof data !== "object" || data === null || Array.isArray(data)) {
    issues.push(`${filePath}: telemetry root must be an object`);
    return issues;
  }

  if (!("scenarioId" in data) || typeof data.scenarioId !== "string") {
    issues.push(`${filePath}: scenarioId must be a string`);
  }

  if (!("label" in data) || typeof data.label !== "string") {
    issues.push(`${filePath}: label must be a string`);
  }

  if (!("engineTemp" in data) || !(typeof data.engineTemp === "number" || data.engineTemp === null)) {
    issues.push(`${filePath}: engineTemp must be a number or null`);
  }

  if (!("fuelLevel" in data) || !(typeof data.fuelLevel === "number" || data.fuelLevel === null)) {
    issues.push(`${filePath}: fuelLevel must be a number or null`);
  } else if (typeof data.fuelLevel === "number" && (data.fuelLevel < 0 || data.fuelLevel > 100)) {
    issues.push(`${filePath}: fuelLevel must be between 0 and 100`);
  }

  if (!("gps" in data) || typeof data.gps !== "object" || data.gps === null || Array.isArray(data.gps)) {
    issues.push(`${filePath}: gps must be an object`);
  } else {
    const { lat, lon } = data.gps;
    const latOk = typeof lat === "number" || lat === null;
    const lonOk = typeof lon === "number" || lon === null;
    if (!latOk) issues.push(`${filePath}: gps.lat must be a number or null`);
    if (!lonOk) issues.push(`${filePath}: gps.lon must be a number or null`);
  }

  if (!("alerts" in data) || !Array.isArray(data.alerts)) {
    issues.push(`${filePath}: alerts must be an array`);
  } else {
    data.alerts.forEach((alert, index) => {
      if (typeof alert !== "object" || alert === null || Array.isArray(alert)) {
        issues.push(`${filePath}: alerts[${index}] must be an object`);
        return;
      }
      if (!isValidSeverity(alert.severity)) {
        issues.push(`${filePath}: alerts[${index}].severity must be info, warn, or critical`);
      }
      if (typeof alert.message !== "string" || !alert.message.trim()) {
        issues.push(`${filePath}: alerts[${index}].message must be a non-empty string`);
      }
    });
  }

  if (!("lastUpdated" in data) || typeof data.lastUpdated !== "string") {
    issues.push(`${filePath}: lastUpdated must be a string timestamp`);
  }

  return issues;
}

function main() {
  let input = {};
  try {
    input = JSON.parse(fs.readFileSync(0, "utf8") || "{}");
  } catch {
    output({ continue: true });
    return;
  }

  const telemetryDir = path.join(process.cwd(), "src", "data", "telemetry");
  const telemetryFiles = findTelemetryFiles(telemetryDir);

  if (telemetryFiles.length === 0) {
    output({ continue: true });
    return;
  }

  const allIssues = [];

  for (const filePath of telemetryFiles) {
    try {
      const raw = fs.readFileSync(filePath, "utf8");
      const data = JSON.parse(raw);
      allIssues.push(...validateTelemetry(data, filePath));
    } catch (err) {
      allIssues.push(`${filePath}: invalid JSON (${err.message})`);
    }
  }

  if (allIssues.length === 0) {
    output({ continue: true });
    return;
  }

  output({
    decision: "block",
    reason: "Telemetry validation failed",
    hookSpecificOutput: {
      hookEventName: "PostToolUse",
      additionalContext:
        "Fix the telemetry data files. Validation errors:\n- " +
        allIssues.join("\n- ")
    },
    systemMessage: "Telemetry validation failed. The agent should correct the telemetry data."
  });
}

main();
```

> **Why this works**
> `PostToolUse` hooks receive structured input after successful tool use, and they can return a blocking decision plus `additionalContext` to tell the model what needs to be fixed. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

# Step 5 — Update the Dashboard Prompt to Use JSON Telemetry

Now open Copilot Chat and select the **Orchestrator** agent.

Use this prompt:

```text
Refactor this dashboard so it loads telemetry from src/data/telemetry/current-telemetry.json instead of hardcoding the telemetry object in the component.

Requirements:
- Keep the UI and behavior the same
- Read the telemetry data from the JSON file
- Keep components small and readable
- Preserve graceful handling for missing values
```

The Orchestrator should coordinate the work as usual, but now any telemetry JSON the agent edits will be validated automatically by the hook.

---

# Step 6 — Intentionally Break the Telemetry Data

Open:

```text
src/data/telemetry/current-telemetry.json
```

Now deliberately break it. For example, change it to:

```json
{
  "scenarioId": "broken-telemetry",
  "label": "Broken Telemetry",
  "engineTemp": "hot",
  "fuelLevel": 140,
  "gps": { "lat": null, "lon": "unknown" },
  "alerts": [
    { "severity": "danger", "message": "" }
  ],
  "lastUpdated": "2026-03-05T18:00:00Z"
}
```

This file violates several of your validation rules.

---

# Step 7 — Ask the Agent to Work with the Broken File

In Copilot Chat, prompt the **Orchestrator**:

```text
Review the telemetry data and make the dashboard work correctly with it.
```

What should happen:

1. the agent reads or edits the telemetry file
2. the `PostToolUse` hook runs automatically
3. the validator detects the bad values
4. the hook sends deterministic feedback back into the conversation
5. the agent fixes the invalid telemetry

This is the core idea of the lab: the agent is not only generating code, it is also being forced through a deterministic validation step.

---

# Step 8 — Verify the Closed Loop

After the agent finishes, confirm that:

* `engineTemp` is now a number or `null`
* `fuelLevel` is between `0` and `100`
* `gps.lat` and `gps.lon` are numbers or `null`
* alert severities are one of `info`, `warn`, or `critical`
* alert messages are non-empty
* the dashboard still renders correctly

If everything worked, you have built a **self-validating telemetry data agent**.

---

# What You Should Observe

## The agent now has a deterministic guardrail

The validator is not a suggestion. It is executable code that runs at a defined lifecycle event. Hooks are deterministic automation, not just instructions. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

## The feedback is specialized

The agent is not getting a vague message like “be careful with telemetry.”
It gets concrete validation feedback such as:

* `fuelLevel must be between 0 and 100`
* `alerts[0].severity must be info, warn, or critical`

That is much more useful.

## The workflow becomes a closed loop

You are no longer relying only on prompt quality.

You now have:

```text
Agent action
↓
Validation script
↓
Structured feedback
↓
Agent correction
```

---

# Reflection Questions

1. Why is a hook-based validator more reliable than only telling the agent “be careful with telemetry”?
2. What part of this system is deterministic, and what part is still probabilistic?
3. How is this different from normal unit testing?
4. What other domain-specific validations could you add to this dashboard?
5. How could this same pattern be applied to CSV files, generated HTML, or migrations?

---

# Bonus Challenge

Choose one extension.

## Bonus A — Add Scenario Files

Create multiple telemetry JSON files and extend the validator to scan them all.

## Bonus B — Add a Stop Hook

Create a `Stop` hook that reminds the agent to verify telemetry before finishing. Be careful: VS Code warns that a `Stop` hook can keep the agent running, so you should check the `stop_hook_active` field to avoid endless loops. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

## Bonus C — Add Schema Strictness

Require `scenarioId` and `label` to match a known naming convention.

## Bonus D — Add UI Validation

Add a second hook that runs linting after UI file edits.

---

# Key Insight

In the original lab, your agents built the dashboard.

In this lab, you added a **deterministic validation layer** around the agent workflow.

That is a major step forward.

```text
Prompts guide the agent
Hooks enforce validation
Scripts provide deterministic checks
```

This is how an AI coding workflow starts to become an engineering system instead of just a chat experience.

---

## Instructor Notes

This lab is grounded in the current VS Code hook model:

* hooks run at lifecycle events like `PostToolUse`
* `.github/hooks/*.json` is a default workspace location
* hooks can inject context back to the model
* hooks work across agent types, including subagents
* hooks are Preview and may be disabled by policy ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

If you want, I can next turn this into a **cleaner GitHub-wiki-style version** with slightly tighter formatting and no callout prose.

[1]: https://code.visualstudio.com/docs/copilot/customization/hooks "Agent hooks in Visual Studio Code (Preview)"Here’s a **copy-paste-ready student handout** for the hook-based follow-up lab.

It is designed as a direct follow-up to your **original telemetry dashboard lab**, and it uses **Copilot hooks in VS Code** to create a **self-validating telemetry agent**. Hooks in VS Code can run shell commands at lifecycle points like `PostToolUse`, can inject context back into the conversation, and work across agent types including subagents. Hooks are still in Preview, and some organizations may disable them via policy. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

# Hands-On Lab

# Building a Self-Validating Telemetry Data Agent with Copilot Hooks

> **Lab theme**
> In the first lab, your agents built a telemetry dashboard.
> In this lab, you will teach the agents to **validate their own telemetry data automatically**.

In the original lab, your AI team built a **Smart Equipment Telemetry Dashboard** using custom agents:

```text
Orchestrator
 ├ Planner
 ├ Coder
 └ Designer
```

That gave you a coordinated multi-agent workflow.

Now you will add a new layer:

```text
Agent work
↓
Hook runs validator
↓
Agent receives deterministic feedback
↓
Agent fixes invalid data
```

This is powerful because hooks are **deterministic**. Unlike prompts and instructions, hooks run your code at specific lifecycle points with guaranteed behavior. VS Code explicitly positions hooks for automation, validation, audit trails, approvals, and policy enforcement. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

## Lab Goal

Add a **PostToolUse hook** that validates telemetry data files any time the agent edits them.

Your validator will check rules such as:

* `fuelLevel` must be between `0` and `100`
* `engineTemp` must be numeric or `null`
* `gps` must contain `lat` and `lon`
* `alerts` must use only `info`, `warn`, or `critical`
* telemetry files must have the expected shape

If the telemetry is invalid, the hook will send structured feedback back into the agent conversation so the agent can fix it. VS Code’s `PostToolUse` hook supports exactly this pattern by adding context back to the model and optionally blocking further processing. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

## What You Will Learn

By the end of this lab, you will understand:

* what Copilot hooks are
* how `PostToolUse` works
* how to add deterministic self-validation to agent workflows
* why “agents + code” is stronger than agent prompting alone

---

## Before You Begin

You should already have the original dashboard lab working.

You also need hooks to be available in your VS Code environment. Hooks are configured from JSON files in locations such as `.github/hooks/*.json`, and VS Code loads workspace hook files from that folder by default. Hooks are currently in Preview, and an organization can disable them. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

## What You Will Build

You will add:

* a telemetry data folder
* a sample telemetry JSON file
* a hook configuration file
* a Node.js validator script
* a dashboard change that reads telemetry from JSON
* a proof step where the hook catches bad telemetry and the agent fixes it

By the end, your repo will include:

```text
.github/
  hooks/
    telemetry-validation.json
    scripts/
      validate-telemetry-posttool.js

src/
  data/
    telemetry/
      current-telemetry.json
```

---

# Step 1 — Create a Telemetry Data Folder

Create this folder:

```text
src/data/telemetry
```

Create this file:

```text
src/data/telemetry/current-telemetry.json
```

Paste the following:

```json
{
  "scenarioId": "normal-operation",
  "label": "Normal Operation",
  "engineTemp": 87,
  "fuelLevel": 42,
  "gps": { "lat": 41.123, "lon": -96.344 },
  "alerts": [
    { "severity": "warn", "message": "Fuel below 50%" }
  ],
  "lastUpdated": "2026-03-05T18:00:00Z"
}
```

> **Why this step matters**
> The validator in this lab checks JSON telemetry files. That gives the hook a clean, deterministic input to validate.

---

# Step 2 — Create the Hooks Folder

Create this folder structure:

```text
.github/hooks/
.github/hooks/scripts/
```

VS Code looks for hook configuration files in `.github/hooks/*.json` by default. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

# Step 3 — Create the Hook Configuration File

Create:

```text
.github/hooks/telemetry-validation.json
```

Paste the following:

```json
{
  "version": 1,
  "hooks": {
    "PostToolUse": [
      {
        "type": "command",
        "command": "node .github/hooks/scripts/validate-telemetry-posttool.js",
        "cwd": ".",
        "timeoutSec": 15
      }
    ]
  }
}
```

This tells VS Code to run your validator script every time a tool completes successfully. `PostToolUse` fires after successful tool execution and can inject validation feedback back into the conversation. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

# Step 4 — Create the Telemetry Validator Script

Create:

```text
.github/hooks/scripts/validate-telemetry-posttool.js
```

Paste the following:

```js
const fs = require("fs");
const path = require("path");

function output(obj) {
  process.stdout.write(JSON.stringify(obj, null, 2));
}

function findTelemetryFiles(dir) {
  if (!fs.existsSync(dir)) return [];
  return fs
    .readdirSync(dir)
    .filter((file) => file.endsWith(".json"))
    .map((file) => path.join(dir, file));
}

function isValidSeverity(value) {
  return ["info", "warn", "critical"].includes(value);
}

function validateTelemetry(data, filePath) {
  const issues = [];

  if (typeof data !== "object" || data === null || Array.isArray(data)) {
    issues.push(`${filePath}: telemetry root must be an object`);
    return issues;
  }

  if (!("scenarioId" in data) || typeof data.scenarioId !== "string") {
    issues.push(`${filePath}: scenarioId must be a string`);
  }

  if (!("label" in data) || typeof data.label !== "string") {
    issues.push(`${filePath}: label must be a string`);
  }

  if (!("engineTemp" in data) || !(typeof data.engineTemp === "number" || data.engineTemp === null)) {
    issues.push(`${filePath}: engineTemp must be a number or null`);
  }

  if (!("fuelLevel" in data) || !(typeof data.fuelLevel === "number" || data.fuelLevel === null)) {
    issues.push(`${filePath}: fuelLevel must be a number or null`);
  } else if (typeof data.fuelLevel === "number" && (data.fuelLevel < 0 || data.fuelLevel > 100)) {
    issues.push(`${filePath}: fuelLevel must be between 0 and 100`);
  }

  if (!("gps" in data) || typeof data.gps !== "object" || data.gps === null || Array.isArray(data.gps)) {
    issues.push(`${filePath}: gps must be an object`);
  } else {
    const { lat, lon } = data.gps;
    const latOk = typeof lat === "number" || lat === null;
    const lonOk = typeof lon === "number" || lon === null;
    if (!latOk) issues.push(`${filePath}: gps.lat must be a number or null`);
    if (!lonOk) issues.push(`${filePath}: gps.lon must be a number or null`);
  }

  if (!("alerts" in data) || !Array.isArray(data.alerts)) {
    issues.push(`${filePath}: alerts must be an array`);
  } else {
    data.alerts.forEach((alert, index) => {
      if (typeof alert !== "object" || alert === null || Array.isArray(alert)) {
        issues.push(`${filePath}: alerts[${index}] must be an object`);
        return;
      }
      if (!isValidSeverity(alert.severity)) {
        issues.push(`${filePath}: alerts[${index}].severity must be info, warn, or critical`);
      }
      if (typeof alert.message !== "string" || !alert.message.trim()) {
        issues.push(`${filePath}: alerts[${index}].message must be a non-empty string`);
      }
    });
  }

  if (!("lastUpdated" in data) || typeof data.lastUpdated !== "string") {
    issues.push(`${filePath}: lastUpdated must be a string timestamp`);
  }

  return issues;
}

function main() {
  let input = {};
  try {
    input = JSON.parse(fs.readFileSync(0, "utf8") || "{}");
  } catch {
    output({ continue: true });
    return;
  }

  const telemetryDir = path.join(process.cwd(), "src", "data", "telemetry");
  const telemetryFiles = findTelemetryFiles(telemetryDir);

  if (telemetryFiles.length === 0) {
    output({ continue: true });
    return;
  }

  const allIssues = [];

  for (const filePath of telemetryFiles) {
    try {
      const raw = fs.readFileSync(filePath, "utf8");
      const data = JSON.parse(raw);
      allIssues.push(...validateTelemetry(data, filePath));
    } catch (err) {
      allIssues.push(`${filePath}: invalid JSON (${err.message})`);
    }
  }

  if (allIssues.length === 0) {
    output({ continue: true });
    return;
  }

  output({
    decision: "block",
    reason: "Telemetry validation failed",
    hookSpecificOutput: {
      hookEventName: "PostToolUse",
      additionalContext:
        "Fix the telemetry data files. Validation errors:\n- " +
        allIssues.join("\n- ")
    },
    systemMessage: "Telemetry validation failed. The agent should correct the telemetry data."
  });
}

main();
```

> **Why this works**
> `PostToolUse` hooks receive structured input after successful tool use, and they can return a blocking decision plus `additionalContext` to tell the model what needs to be fixed. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

---

# Step 5 — Update the Dashboard Prompt to Use JSON Telemetry

Now open Copilot Chat and select the **Orchestrator** agent.

Use this prompt:

```text
Refactor this dashboard so it loads telemetry from src/data/telemetry/current-telemetry.json instead of hardcoding the telemetry object in the component.

Requirements:
- Keep the UI and behavior the same
- Read the telemetry data from the JSON file
- Keep components small and readable
- Preserve graceful handling for missing values
```

The Orchestrator should coordinate the work as usual, but now any telemetry JSON the agent edits will be validated automatically by the hook.

---

# Step 6 — Intentionally Break the Telemetry Data

Open:

```text
src/data/telemetry/current-telemetry.json
```

Now deliberately break it. For example, change it to:

```json
{
  "scenarioId": "broken-telemetry",
  "label": "Broken Telemetry",
  "engineTemp": "hot",
  "fuelLevel": 140,
  "gps": { "lat": null, "lon": "unknown" },
  "alerts": [
    { "severity": "danger", "message": "" }
  ],
  "lastUpdated": "2026-03-05T18:00:00Z"
}
```

This file violates several of your validation rules.

---

# Step 7 — Ask the Agent to Work with the Broken File

In Copilot Chat, prompt the **Orchestrator**:

```text
Review the telemetry data and make the dashboard work correctly with it.
```

What should happen:

1. the agent reads or edits the telemetry file
2. the `PostToolUse` hook runs automatically
3. the validator detects the bad values
4. the hook sends deterministic feedback back into the conversation
5. the agent fixes the invalid telemetry

This is the core idea of the lab: the agent is not only generating code, it is also being forced through a deterministic validation step.

---

# Step 8 — Verify the Closed Loop

After the agent finishes, confirm that:

* `engineTemp` is now a number or `null`
* `fuelLevel` is between `0` and `100`
* `gps.lat` and `gps.lon` are numbers or `null`
* alert severities are one of `info`, `warn`, or `critical`
* alert messages are non-empty
* the dashboard still renders correctly

If everything worked, you have built a **self-validating telemetry data agent**.

---

# What You Should Observe

## The agent now has a deterministic guardrail

The validator is not a suggestion. It is executable code that runs at a defined lifecycle event. Hooks are deterministic automation, not just instructions. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

## The feedback is specialized

The agent is not getting a vague message like “be careful with telemetry.”
It gets concrete validation feedback such as:

* `fuelLevel must be between 0 and 100`
* `alerts[0].severity must be info, warn, or critical`

That is much more useful.

## The workflow becomes a closed loop

You are no longer relying only on prompt quality.

You now have:

```text
Agent action
↓
Validation script
↓
Structured feedback
↓
Agent correction
```

---

# Reflection Questions

1. Why is a hook-based validator more reliable than only telling the agent “be careful with telemetry”?
2. What part of this system is deterministic, and what part is still probabilistic?
3. How is this different from normal unit testing?
4. What other domain-specific validations could you add to this dashboard?
5. How could this same pattern be applied to CSV files, generated HTML, or migrations?

---

# Bonus Challenge

Choose one extension.

## Bonus A — Add Scenario Files

Create multiple telemetry JSON files and extend the validator to scan them all.

## Bonus B — Add a Stop Hook

Create a `Stop` hook that reminds the agent to verify telemetry before finishing. Be careful: VS Code warns that a `Stop` hook can keep the agent running, so you should check the `stop_hook_active` field to avoid endless loops. ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

## Bonus C — Add Schema Strictness

Require `scenarioId` and `label` to match a known naming convention.

## Bonus D — Add UI Validation

Add a second hook that runs linting after UI file edits.

---

# Key Insight

In the original lab, your agents built the dashboard.

In this lab, you added a **deterministic validation layer** around the agent workflow.

That is a major step forward.

```text
Prompts guide the agent
Hooks enforce validation
Scripts provide deterministic checks
```

This is how an AI coding workflow starts to become an engineering system instead of just a chat experience.

---

## Instructor Notes

This lab is grounded in the current VS Code hook model:

* hooks run at lifecycle events like `PostToolUse`
* `.github/hooks/*.json` is a default workspace location
* hooks can inject context back to the model
* hooks work across agent types, including subagents
* hooks are Preview and may be disabled by policy ([[Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/hooks)][1])

If you want, I can next turn this into a **cleaner GitHub-wiki-style version** with slightly tighter formatting and no callout prose.

[1]: https://code.visualstudio.com/docs/copilot/customization/hooks "Agent hooks in Visual Studio Code (Preview)"