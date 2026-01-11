# 📘 Do Repository Instructions Apply on Every Agent Mode Prompt?

Yes — **with an important clarification.**

In **Agent Mode**, GitHub Copilot consistently uses the repository’s custom instructions file:

```text
.github/copilot-instructions.md
```

However, how those instructions are applied depends on **what you ask Copilot to do**.

---

## How Agent Mode Uses Repository Instructions

In Agent Mode, repository instructions act as **active rules** whenever Copilot is about to:

* Create new code
* Modify existing files
* Refactor components or utilities
* Add tests
* Update documentation

Before making changes, Copilot evaluates the request **against the repository instructions** and adjusts its actions to comply.

If a change would violate a rule, Copilot will:

* Modify the solution to meet the standard
* Add required elements (tests, metadata, documentation)
* Avoid or correct violations

---

## What “Reference” Means in Practice

Copilot does **not**:

* Re-read the file out loud
* Quote the instructions in every response
* Explain the rules unless there is a conflict

Instead, the instructions operate silently as **constraints** that shape the output.

Think of them as rules that are always “on” in the background.

---

## When Instructions Are Not Applied

Repository instructions are **not enforced** when:

* You ask for explanations only
* You are not changing or generating code
* The prompt is purely informational

Example:

> “Explain what this component does”

In this case, there is nothing to enforce, so the instructions do not affect the response.

---

## A Helpful Mental Model

* Instructions are loaded once as part of the repository context
* They remain active throughout the Agent Mode session
* They are checked **only when code is being written or changed**

This is similar to a compiler:

* Rules are always present
* Errors only appear when code violates them

---

## Key Takeaway

> In Agent Mode, repository instructions are always active —
> but they only matter when Copilot is writing or changing code.

If you want rules enforced, use **Agent Mode** and make sure your prompt involves real code changes.
