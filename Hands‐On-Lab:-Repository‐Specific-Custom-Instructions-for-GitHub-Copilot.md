
## Hands-On Lab: Repository-Specific Custom Instructions (React)

### Lab Goal

Use **repository-specific Copilot instructions** to turn GitHub Copilot from:

* a generic code generator
  **into**
* a **team-aligned React engineer**

---

## Repo Used in This Lab

```
copilot-react-instructions-lab
```

Key files:

* `src/components/WeatherWidget.jsx`
* `src/utils/temperature.js`

---

## Prerequisites

* Node.js **20+**
* VS Code
* GitHub Copilot enabled
* Copilot **Agent Mode**
* Repo cloned and running:

  ```bash
  npm install
  npm run dev
  ```

---

## Step 1: Run Copilot With *No* Repository Instructions

### Confirm

There is **no file** at:

```
.github/copilot-instructions.md
```

### File to Open

```
src/components/WeatherWidget.jsx
```

This file intentionally contains:

* Inline styles
* Weak naming
* No tests
* No documentation

### Prompt Copilot (Agent Mode)

Use **this exact prompt**:

> Refactor this component to improve readability and maintainability, and add tests.

### Observe

With no repository instructions, Copilot may:

* Use inline style objects
* Introduce PropTypes
* Make generic React assumptions
* Choose its own test structure
* Add documentation inconsistently

👉 **This is expected.**
Copilot is using *industry defaults*, not team standards.

For a deeper explanation of why this happens, review:
https://github.com/varoonsahgal/copilot-instructions/wiki/Custom-Instructions-Lab-%E2%80%90--Step-1-Reflections


<!--
[https://github.com/varoonsahgal/copilot-instructions/wiki/Explaining-Initial-Output-from-Copilot](https://github.com/varoonsahgal/copilot-instructions/wiki/Explaining-Initial-Output-from-Copilot)
-->
This is your **baseline**.

---

## Step 2: Add Repository Instructions and Re-Run

Create the file:

```
.github/copilot-instructions.md
```

Add the following:

```md
# GitHub Copilot Repository Instructions

## React & Coding Standards
- Use descriptive variable and function names
- Do not use inline styles
- Prefer CSS files for styling
- Keep components focused and small

## Testing Requirements
- Every component change must include tests
- Use Vitest
- Prefer behavior-based tests

## Documentation
- Add JSDoc for public functions
- Explain non-obvious logic
```

Save the file.

### Re-run the Same Prompt

> Refactor this component to improve readability and maintainability, and add tests.

### Observe the Difference

Copilot now:

* Avoids inline styles
* Aligns with React conventions
* Produces predictable test files
* Uses consistent naming
* Adds structured documentation

Repeat the same prompt for:

```
src/utils/temperature.js
```

You should see:

* Corrected logic
* Tests added automatically
* Clear documentation

---

## Key Learning Outcome

> **Prompts describe intent.
> Repository instructions enforce standards.**

Without instructions, Copilot guesses.
With instructions, Copilot conforms.

---

## One-Line Summary

> **Repository instructions turn Copilot from a generic assistant into a team-specific engineer.**

## Next Exercise
This is the next exercise we will be doing: https://github.com/varoonsahgal/copilot-instructions/wiki/Add%E2%80%90On-Exercise:-Using-awesome%E2%80%90copilot-React-Instructions