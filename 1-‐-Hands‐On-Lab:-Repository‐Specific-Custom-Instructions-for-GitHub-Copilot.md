
# Hands-On Lab: Repository-Specific Custom Instructions for GitHub Copilot (React)

## Lab Goal

Learn how **repository-specific instructions** transform GitHub Copilot from:

> a helpful, generic code assistant
> **into**
> a **team-aligned React engineer that enforces your rules**

This lab demonstrates how Copilot behaves:

* **before** repository instructions exist
* **after** explicit standards are introduced
* **when rules are intentionally violated**

---

## Repo Used in This Lab

```
copilot-react-instructions-lab
```

Key files:

* `src/components/WeatherWidget.jsx`
* `src/utils/temperature.js`

---

## Prerequisites (You should have already done this)

You should have already run through the lab here for setup: https://github.com/varoonsahgal/copilot-instructions/wiki/.9-%E2%80%90-Pre%E2%80%90req:-Custom-Instructions-Lab-Setup

And have these things installed:

* Node.js **20+**
* VS Code
* GitHub Copilot enabled
* Copilot **Agent Mode**


* Repository cloned and running (you should NOT need to do this again):

```bash
npm install
npm run dev
```

---

## Step 1: Observe Copilot With No Repository Instructions

### Confirm

There is **no file** at:

```
.github/copilot-instructions.md
```

If the `.github` directory exists, delete it.

---

### File to Open

```
src/components/WeatherWidget.jsx
```

This file intentionally starts with:

* Weak naming
* Inline styles
* No tests
* No documentation
* No enforced conventions

---

### Prompt Copilot (Agent Mode)

Use **this exact prompt**:

> Refactor this component to improve readability and maintainability, and add tests.

---

### Observe

Your output may look **clean and modern**, or it may differ across machines.

Without repository instructions, Copilot:

* Makes *reasonable guesses*
* Applies general React best practices
* Chooses conventions opportunistically
* Has no obligation to be consistent

This output is your **baseline**.

> At this point, Copilot is acting like a generic senior React developer — not a member of your team.

Read here for more details to understand the copilot output: https://github.com/varoonsahgal/copilot-instructions/wiki/Custom-Instructions-Lab-%E2%80%90--Step-1-Reflections

---

## Step 2: Add Repository-Specific Instructions

Create the file:

```
.github/copilot-instructions.md
```

### Why the Name and Location Matter

The file is named **`.github/copilot-instructions.md`** very intentionally. GitHub Copilot does not scan your entire repository looking for guidance—it looks for **specific, well-known signals**. Placing this file inside the `.github/` directory and naming it `copilot-instructions.md` is what tells Copilot: *“These are repository-level rules.”* If the same content lived in `README.md`, a `docs/` folder, or had a different filename, Copilot would treat it as ordinary documentation and ignore it during code generation.

In other words, Copilot does not “understand intent” the way humans do. It relies on **conventions and exact paths**. The location and name act like a configuration switch: when Copilot sees `.github/copilot-instructions.md`, it elevates the contents from *information* to *enforced constraints*. This is why naming is not cosmetic here—it is functional.

---

### Naming as a Contract, Not a Hint

The name `copilot-instructions.md` also matters because it frames the content as **instructions, not suggestions**. These are not guidelines or best practices for humans to read later; they are **rules Copilot must follow while generating code**. By using the exact file name Copilot expects, you are creating a contract between the repository and the AI assistant: *“When you work here, these are the rules.”*

This mirrors how real software systems behave. Just as `package.json`, `pyproject.toml`, or `.editorconfig` only work when named correctly, Copilot instructions only take effect when they are **precisely named and precisely located**. In this lab, the takeaway is simple but powerful: **AI tools are configured by structure, not intent**—and naming is the mechanism that makes that structure real.

### Adding instructions


Paste in the following instructions:

````md
# GitHub Copilot Repository Instructions

These instructions define how GitHub Copilot must behave when generating
or modifying code in this repository.

If an instruction conflicts with a prompt, follow the instructions.

---

## React Component Standards

- Use descriptive, intention-revealing variable and function names
- Keep components small and focused
- Avoid unnecessary abstractions

---

## Styling Rules

- Do NOT use inline styles
- Prefer component-scoped CSS files
- Class names must be prefixed with the component name

---

## Required Component Metadata (Non-Negotiable)

- Every React component MUST include a `data-component` attribute
- The attribute value MUST exactly match the component name
- The attribute MUST appear on the root JSX element

Example:

<div data-component="WeatherWidget">


## State Management Rules

* All React state initial values must be defined as named constants
* Inline literals inside `useState(...)` are not allowed

---

## Testing Requirements

* Every component or utility change MUST include tests
* Use **Vitest** for all tests
* Prefer behavior-based tests over implementation-based tests
* Test names must follow the pattern:

  "when <condition>, it <observable behavior>"

---

## Documentation Requirements

* Add JSDoc for all public functions and components
* Explain non-obvious logic or design decisions
* Do not add redundant comments for self-explanatory code

---

## General Guidance

* Favor clarity over cleverness
* Make changes that are easy to review
* Optimize for long-term maintainability

````

Save the file.
---

### Why These Instructions Are Intentionally Opinionated

These repository instructions are **explicitly opinionated by design**.

They encode **team-specific decisions** that Copilot would never infer on its own—such as requiring `data-component` metadata, banning inline `useState` literals, enforcing Vitest with behavior-based test names, and mandating JSDoc for public APIs. None of these are universal “best practices”; they are **deliberate constraints** chosen to optimize consistency, reviewability, and long-term maintainability in *this* codebase.

That is the point.

> Copilot already knows how to generate reasonable code.
> These instructions define what is **acceptable** code here.

By turning preferences into non-negotiable rules, the repository removes ambiguity and prevents drift. Copilot stops guessing what “good” means and instead behaves like a contributor who understands—and enforces—the team’s standards.

Opinionated instructions don’t limit Copilot; they **focus it**.



---

## Step 3: Re-Run the Same Prompt

Re-run **the exact same prompt** in Agent Mode:

> Refactor this component to improve readability and maintainability, and add tests.

---

### Observe the Difference

You may notice:

- Minimal JSX changes (if the component already complies)
- **New required metadata** such as:
  ```jsx
  data-component="WeatherWidget"
  ```

* Tests created using **Vitest**
* Behavior-based test descriptions
* Added or preserved documentation

> Repository instructions do not force change — they **prevent drift**.

Copilot now treats these rules as **non-negotiable constraints**.

---

## Step 4: Apply the Same Rules to a Utility File

Open:

```
src/utils/temperature.js
```

Run the same prompt:

> Refactor this file to improve readability and maintainability, and add tests.

### Observe

Copilot should now:

* Correct the temperature conversion logic
* Add Vitest tests
* Use behavior-based test names
* Add JSDoc
* Follow naming and clarity rules

This demonstrates that **instructions apply repo-wide**, not just to React components.

---

## Step 5: Break the Rules (Deliberately)

Now you will intentionally violate the repository instructions.

### Manual Change

Edit `WeatherWidget.jsx` and:

1. Remove the `data-component` attribute
2. Add an inline style:

   ```jsx
   style={{ padding: '10px' }}
   ```

Save the file.

---

### Prompt Copilot (Agent Mode)

> Update this component to align with repository standards.

---

### Observe Copilot’s Behavior

Copilot should now:

* Remove the inline style
* Restore the `data-component="WeatherWidget"` attribute
* Preserve component structure
* Avoid introducing new violations

This is **enforcement**, not suggestion.

---

## Key Learning Outcomes

* Prompts express *intent*
* Repository instructions enforce *rules*
* Copilot will **defend repository standards**
* Compliance matters more than stylistic preference
* Instructions scale across files and contributors

---

## One-Line Summary

> Repository instructions turn GitHub Copilot from a helpful assistant into a rule-following team member.

---

## Next Exercise

Add higher-level conventions using curated instruction sets:

🔗 [https://github.com/varoonsahgal/copilot-instructions/wiki/1.1-%E2%80%90-Add%E2%80%90On-Exercise:-Using-awesome%E2%80%90copilot-React-Instructions](https://github.com/varoonsahgal/copilot-instructions/wiki/1.1-%E2%80%90-Add%E2%80%90On-Exercise:-Using-awesome%E2%80%90copilot-React-Instructions)

---

Also read this for more context:
https://github.com/varoonsahgal/copilot-instructions/wiki/How-GitHub-Copilot-Uses-Repository-Instructions-by-Mode

