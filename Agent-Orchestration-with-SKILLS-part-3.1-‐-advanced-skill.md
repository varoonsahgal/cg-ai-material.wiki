# Hands-On Lab

# Building a Telemetry Scenario Generator Skill

> **Lab theme**
> In the first lab, the agents built a dashboard.
> In this lab, you will build a **reusable capability** the agents can use again and again.

In the previous lab, your AI team built a **Smart Equipment Telemetry Dashboard** using:

```text
Orchestrator
 ├ Planner
 ├ Coder
 └ Designer
```

That was a strong first step.

But the dashboard still depends on **simple mock telemetry**. Real systems need richer data behavior:

* normal operation
* low fuel
* overheating
* GPS drift
* missing sensors
* multiple simultaneous alerts

Instead of hardcoding those situations directly into the app, this lab takes the next step:

> You will build a reusable **Agent Skill** that teaches Copilot how to generate and work with realistic telemetry scenarios.

---

## Lab Goal

Build a reusable skill called **Telemetry Scenario Generator** that your agent team can use to:

* generate realistic telemetry scenarios
* switch the dashboard between scenarios
* surface meaningful UI states and edge cases
* make future work faster and more consistent

By the end of this lab, your repo will contain a reusable AI capability under:

```text
.github/skills/telemetry-scenarios/
```

This is where the repo starts evolving from a project into a small internal AI platform.

---

## What You Will Learn

By the end of this exercise, you will understand how to use a more advanced skill that includes:

* `SKILL.md`
* scenario JSON files
* helper scripts
* domain rules documentation
* example outputs

---

## What You Will Build

You will add a new dashboard capability:

## Scenario Mode

The dashboard will allow users to view telemetry in multiple predefined states such as:

* Normal Operation
* Low Fuel
* Engine Overheating
* GPS Drift
* Sensor Failure
* Multi-Alert Incident

Instead of editing mock data by hand every time, the skill will provide structured scenarios and helper logic.

---

> **Why this skill fits the use case**
> This skill directly supports the dashboard’s core purpose: rendering meaningful equipment states from telemetry data.

It will also support future work such as:

* widget development
* alert testing
* demo scenarios
* edge-case validation
* design review
* automated tests

---

## Before You Begin

You should already have the original dashboard lab working, including:

* React + Vite dashboard
* Orchestrator agent
* Planner agent
* Coder agent
* Designer agent
* `.github/agents` folder set up in the repo

---

## Final Deliverable

By the end of the lab, you should have:

1. A new skill folder at `.github/skills/telemetry-scenarios`
2. Scenario JSON files for multiple telemetry states
3. A helper script that can list or load scenarios
4. A documentation file describing telemetry rules
5. A dashboard update that adds scenario selection
6. A working demo showing at least 4 scenarios

---

## Target Skill Folder Structure

Create this structure inside your repo:

```text
.github/
  skills/
    telemetry-scenarios/
      SKILL.md
      docs/
        telemetry-rules.md
      scenarios/
        normal-operation.json
        low-fuel.json
        overheating.json
        gps-drift.json
        sensor-failure.json
        multi-alert-incident.json
      scripts/
        listScenarios.js
        loadScenario.js
      examples/
        scenario-output-example.json
```

This is intentionally more advanced than a one-file skill.

---

# Step 1 — Create the Skill Folder

Inside your repo, create:

```text
.github/skills/telemetry-scenarios
```

Then create these subfolders:

```text
docs
scenarios
scripts
examples
```

Your structure should now look like:

```text
.github/skills/telemetry-scenarios/
  SKILL.md
  docs/
  scenarios/
  scripts/
  examples/
```

---

# Step 2 — Create the Skill Definition

Create:

```text
.github/skills/telemetry-scenarios/SKILL.md
```

Paste the following:

````md
---
name: telemetry-scenarios
description: Generates and manages realistic telemetry scenarios for the JD Smart Equipment Telemetry Dashboard, including normal operation, degraded operation, sensor failure, and multi-alert incidents.
---

# Telemetry Scenario Generator Skill

Use this skill whenever work involves:

- mock telemetry generation
- realistic telemetry states
- dashboard edge cases
- telemetry demos
- alert-triggering scenarios
- scenario switching or replay preparation

## Purpose

This project uses telemetry data to drive dashboard widgets and alerts.

This skill provides reusable telemetry scenarios so the dashboard can demonstrate meaningful operational states without requiring a backend.

## What this skill contains

- predefined telemetry scenario files
- helper scripts for listing and loading scenarios
- telemetry rules documentation
- example scenario output

## Required telemetry shape

Each scenario should produce telemetry in this general shape:

```json
{
  "engineTemp": 87,
  "fuelLevel": 42,
  "gps": { "lat": 41.123, "lon": -96.344 },
  "alerts": [
    { "severity": "warn", "message": "Fuel below 50%" }
  ],
  "lastUpdated": "2026-03-05T18:00:00Z"
}
````

## Scenario design rules

Scenarios must be realistic and clearly distinct.

Supported scenario categories include:

* Normal operation
* Low fuel
* Engine overheating
* GPS drift or instability
* Sensor failure / missing data
* Multi-alert incident

## Behavior rules

* Do not crash if fields are missing
* Missing or invalid values should still allow the dashboard to render
* Alert severity should use only: info, warn, critical
* Scenario data should be easy to inspect and modify

## When implementing with this skill

Prefer:

* small composable utilities
* explicit scenario selection
* predictable data shape
* clear naming based on scenario purpose

When asked to add scenario-based dashboard behavior:

1. inspect the scenario files in `scenarios/`
2. use helper scripts if helpful
3. keep the dashboard implementation simple
4. preserve graceful handling for missing values

````

---

# Step 3 — Add Telemetry Rules Documentation

Create:

```text
.github/skills/telemetry-scenarios/docs/telemetry-rules.md
````

Paste:

```md
# Telemetry Rules

This document defines the scenario rules for the telemetry dashboard.

## Core fields

- `engineTemp`: numeric temperature value
- `fuelLevel`: percentage from 0 to 100
- `gps.lat`: latitude
- `gps.lon`: longitude
- `alerts`: array of alert objects
- `lastUpdated`: ISO timestamp

## Alert severities

Allowed severities:
- `info`
- `warn`
- `critical`

## Scenario guidance

### Normal operation
- engineTemp in healthy range
- fuelLevel above warning threshold
- stable GPS
- no alerts or only informational alert

### Low fuel
- fuelLevel below threshold
- optional warn alert
- other values remain stable

### Overheating
- engineTemp above threshold
- critical or warn alert
- other values may remain healthy

### GPS drift
- GPS values present but unstable or suspicious
- optional location warning
- no crash if precision varies

### Sensor failure
- one or more fields missing, null, or unknown
- UI must still render gracefully

### Multi-alert incident
- at least two simultaneous alerts
- mixed severities allowed
```

> **Why this file exists**
> This gives the skill reusable domain guidance without stuffing everything into `SKILL.md`.

---

# Step 4 — Create the Scenario Files

Create the following scenario JSON files.

## 4A — Normal Operation

Create:

```text
.github/skills/telemetry-scenarios/scenarios/normal-operation.json
```

Paste:

```json
{
  "scenarioId": "normal-operation",
  "label": "Normal Operation",
  "engineTemp": 86,
  "fuelLevel": 78,
  "gps": { "lat": 41.123, "lon": -96.344 },
  "alerts": [],
  "lastUpdated": "2026-03-05T18:00:00Z"
}
```

## 4B — Low Fuel

Create:

```text
.github/skills/telemetry-scenarios/scenarios/low-fuel.json
```

Paste:

```json
{
  "scenarioId": "low-fuel",
  "label": "Low Fuel",
  "engineTemp": 88,
  "fuelLevel": 14,
  "gps": { "lat": 41.123, "lon": -96.344 },
  "alerts": [
    { "severity": "warn", "message": "Fuel level below 15%" }
  ],
  "lastUpdated": "2026-03-05T18:05:00Z"
}
```

## 4C — Overheating

Create:

```text
.github/skills/telemetry-scenarios/scenarios/overheating.json
```

Paste:

```json
{
  "scenarioId": "overheating",
  "label": "Engine Overheating",
  "engineTemp": 112,
  "fuelLevel": 52,
  "gps": { "lat": 41.126, "lon": -96.340 },
  "alerts": [
    { "severity": "critical", "message": "Engine temperature above safe threshold" }
  ],
  "lastUpdated": "2026-03-05T18:10:00Z"
}
```

## 4D — GPS Drift

Create:

```text
.github/skills/telemetry-scenarios/scenarios/gps-drift.json
```

Paste:

```json
{
  "scenarioId": "gps-drift",
  "label": "GPS Drift",
  "engineTemp": 84,
  "fuelLevel": 64,
  "gps": { "lat": 41.980, "lon": -95.420 },
  "alerts": [
    { "severity": "info", "message": "GPS readings may be unstable" }
  ],
  "lastUpdated": "2026-03-05T18:15:00Z"
}
```

## 4E — Sensor Failure

Create:

```text
.github/skills/telemetry-scenarios/scenarios/sensor-failure.json
```

Paste:

```json
{
  "scenarioId": "sensor-failure",
  "label": "Sensor Failure",
  "engineTemp": null,
  "fuelLevel": null,
  "gps": { "lat": null, "lon": null },
  "alerts": [
    { "severity": "critical", "message": "Telemetry sensor failure detected" }
  ],
  "lastUpdated": "2026-03-05T18:20:00Z"
}
```

## 4F — Multi-Alert Incident

Create:

```text
.github/skills/telemetry-scenarios/scenarios/multi-alert-incident.json
```

Paste:

```json
{
  "scenarioId": "multi-alert-incident",
  "label": "Multi-Alert Incident",
  "engineTemp": 108,
  "fuelLevel": 9,
  "gps": { "lat": 41.401, "lon": -96.890 },
  "alerts": [
    { "severity": "critical", "message": "Engine overheating detected" },
    { "severity": "warn", "message": "Fuel critically low" },
    { "severity": "info", "message": "Unexpected route deviation detected" }
  ],
  "lastUpdated": "2026-03-05T18:25:00Z"
}
```

---

# Step 5 — Add an Example Output File

Create:

```text
.github/skills/telemetry-scenarios/examples/scenario-output-example.json
```

Paste:

```json
{
  "selectedScenario": "low-fuel",
  "telemetry": {
    "engineTemp": 88,
    "fuelLevel": 14,
    "gps": { "lat": 41.123, "lon": -96.344 },
    "alerts": [
      { "severity": "warn", "message": "Fuel level below 15%" }
    ],
    "lastUpdated": "2026-03-05T18:05:00Z"
  }
}
```

This gives the skill an explicit example to inspect if needed.

---

# Step 6 — Create the Helper Scripts

These scripts make the skill feel real and reusable.

## 6A — List Scenarios

Create:

```text
.github/skills/telemetry-scenarios/scripts/listScenarios.js
```

Paste:

```js
const fs = require("fs");
const path = require("path");

const scenariosDir = path.join(__dirname, "..", "scenarios");

const files = fs.readdirSync(scenariosDir).filter((file) => file.endsWith(".json"));

const scenarios = files.map((file) => {
  const fullPath = path.join(scenariosDir, file);
  const content = JSON.parse(fs.readFileSync(fullPath, "utf8"));
  return {
    file,
    scenarioId: content.scenarioId,
    label: content.label
  };
});

console.log(JSON.stringify(scenarios, null, 2));
```

## 6B — Load Scenario

Create:

```text
.github/skills/telemetry-scenarios/scripts/loadScenario.js
```

Paste:

```js
const fs = require("fs");
const path = require("path");

const scenarioId = process.argv[2];

if (!scenarioId) {
  console.error("Usage: node loadScenario.js <scenarioId>");
  process.exit(1);
}

const scenariosDir = path.join(__dirname, "..", "scenarios");
const files = fs.readdirSync(scenariosDir).filter((file) => file.endsWith(".json"));

const match = files.find((file) => {
  const fullPath = path.join(scenariosDir, file);
  const content = JSON.parse(fs.readFileSync(fullPath, "utf8"));
  return content.scenarioId === scenarioId;
});

if (!match) {
  console.error(`Scenario not found: ${scenarioId}`);
  process.exit(1);
}

const fullPath = path.join(scenariosDir, match);
const scenario = JSON.parse(fs.readFileSync(fullPath, "utf8"));

console.log(JSON.stringify(scenario, null, 2));
```

> **Why the scripts are simple**
> They are intentionally transparent so you can inspect them, understand them, and reuse them easily.

---

# Step 7 — Ask the Orchestrator to Use the Skill

Now return to Copilot Chat and select the **Orchestrator** agent.

Prompt:

```text
Enhance this dashboard with Scenario Mode.

Requirements:
- Add a scenario selector to the UI
- Load telemetry from the telemetry-scenarios skill
- Support these scenarios:
  - Normal Operation
  - Low Fuel
  - Engine Overheating
  - GPS Drift
  - Sensor Failure
  - Multi-Alert Incident
- Changing the selected scenario should update the dashboard widgets and alerts
- Keep the implementation simple and readable
- Handle missing values gracefully
```

---

## What You Should Observe

As the Orchestrator coordinates the work, watch for three things:

### 1. The Planner gets smarter

The Planner now has a richer source of domain information to inspect.

### 2. The Coder has reusable assets

The Coder is not inventing mock data from scratch. It now has:

* scenario files
* example output
* helper scripts
* rules documentation

### 3. The Designer now has meaningful states to design for

The UI is no longer built around one happy-path object. It now needs to handle:

* normal
* degraded
* broken
* alarming

That makes the design work much more realistic.

---

## Expected Implementation Shape

You do not need to force an exact implementation, but a strong result will likely include:

* a dropdown or selector for choosing a scenario
* a small utility to load scenario data
* dashboard state driven by the selected scenario
* widgets re-rendering based on the current scenario
* graceful handling for `null` and missing values

A typical UI might look like:

```text
Dashboard
[ Scenario: Low Fuel ▼ ]

Engine Temp | Fuel Level
GPS Location | Alerts
```

---

# Step 8 — Verify the Skill Is Actually Valuable

After Scenario Mode works, switch through all scenarios and verify the dashboard behaves correctly.

## Normal Operation

* dashboard looks healthy
* few or no alerts

## Low Fuel

* fuel warning appears
* fuel widget shows degraded state

## Overheating

* temperature warning or critical state appears

## GPS Drift

* GPS values render
* alert indicates instability

## Sensor Failure

* dashboard does not crash
* missing values show as `—` or `Unknown`

## Multi-Alert Incident

* multiple alerts render clearly
* severity distinctions are visible

> **This is the payoff**
> Without the skill, you would be faking all of these conditions manually.

---

# Step 9 — Reflection and Debrief

## Reflection Questions

1. Why is a scenario skill more valuable than a single hardcoded mock telemetry object?
2. How did adding scenario files improve development, demo quality, or testing potential?
3. Why is this skill a better fit as a folder of files rather than just one prompt?
4. Which part of the skill was most valuable?

   * `SKILL.md`
   * scenario JSON files
   * helper scripts
   * telemetry rules documentation
5. What future features become easier now that Scenario Mode exists?

---

## Expected Takeaways

By the end of the lab, you should recognize that this skill:

* creates reusable domain knowledge
* improves consistency
* supports realistic edge cases
* gives future agents structured resources to inspect
* turns a toy mock setup into a reusable internal capability

---

# Bonus Challenge

Choose one extension.

## Bonus A — Random Scenario Button

Add a button that randomly selects one of the scenario files.

## Bonus B — Incident Replay Preparation

Add a second script that outputs a sequence of scenarios to prepare for a future replay-mode lab.

## Bonus C — Equipment Variants

Add separate scenario files for different machine types such as tractor vs. combine.

## Bonus D — Test Data Foundation

Use the scenario files as the basis for future widget tests.

---

## Key Insight

In the first lab, the agents built a dashboard.

In this lab, you built a **reusable capability** that the agents can use again and again.

That is the real value of skills.

```text
Agents coordinate work
Skills encode reusable expertise
The repo becomes a reusable AI development system
```

Add on reading here: https://github.com/varoonsahgal/copilot-instructions/wiki/Agent-Skills-3.1-Add-on-Reading