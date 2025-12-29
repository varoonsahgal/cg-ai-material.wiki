# Add-On Exercise: Using **awesome-copilot** React Instructions

## Goal

Experience the difference between:

* **One-off prompt guidance** (awesome-copilot)
* **Permanent repository rules** (`copilot-instructions.md`)

---

## Step A: Use a React Prompt from awesome-copilot

1. Open the **awesome-copilot** repository:
   [https://github.com/github/awesome-copilot](https://github.com/github/awesome-copilot)

2. Navigate to the **Prompts** section and locate a **React / Frontend / Refactoring** prompt
   (any React-focused prompt is fine).

3. **Copy the entire prompt text**.

4. In VS Code:

   * Open `src/components/WeatherWidget.jsx`
   * Open Copilot Chat (Agent Mode or Chat)
   * **Paste the copied prompt verbatim**
   * Run it against the file

5. Observe the output.

You may notice:

* Improved structure and explanations
* Tests added or expanded
* Styling or architectural suggestions
* Verbose guidance and commentary

This behavior is driven entirely by the **prompt text you pasted**.

---

## Step B: Remove the Prompt and Compare

1. Delete the pasted prompt from Copilot Chat.

2. Run a **simple prompt** instead:

   > Refactor this component to improve readability and maintainability, and add tests.

3. Compare the result to Step A.

Notice:

* Less verbosity
* Fewer explanations
* More reliance on defaults or repo rules

---

## Step C: Translate the Prompt into Repository Rules

Now take the **intent** of the awesome-copilot prompt you used and encode it into:

```
.github/copilot-instructions.md
```

Example translation:

**From prompt language like:**

* “Act as a senior engineer”
* “Follow React best practices”
* “Include tests and explain decisions”

**Into repository rules like:**

```md
- Assume the role of a senior engineer
- Follow React best practices
- Always include tests
- Explain non-obvious decisions in comments
```

Save the file.

---

## Step D: Re-Run with a Simple Prompt

Re-run the same simple prompt:

> Refactor this component to improve readability and maintainability, and add tests.

Observe:

* Similar quality to the awesome-copilot prompt
* Fewer words needed
* More consistent output
* Behavior now applies across the entire repo

---

## Key Takeaway

* **awesome-copilot prompts show what’s possible**
* **Repository instructions make that behavior permanent**
* The best prompt is the one you don’t have to paste again

---

## One-Line Summary

**Prompts are temporary. Repository instructions are team memory.**

---

## Read this
For more understanding, read here: 
https://github.com/varoonsahgal/copilot-instructions/wiki/Copilot-Instructions-vs-Copilot-Prompts




