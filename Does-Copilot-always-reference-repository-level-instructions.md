## What Actually Happens

When you open a repo in VS Code and Copilot is active:

1. Copilot checks whether the workspace is a **Git repository**
2. It looks for:

   ```
   .github/copilot-instructions.md
   ```
3. If the file exists, its contents are:

   * Loaded into Copilot’s **system context**
   * Applied to **every Copilot interaction**

     * Chat
     * Inline completions
     * Agent Mode tasks

You do **not** need to reference the file explicitly in prompts.

---

## Scope: What the Instructions Apply To

If the file exists, instructions apply to:

* All prompts in the repo
* All files in the repo
* All Copilot modes:

  * Inline suggestions
  * Chat
  * Agent Mode

Think of it as **always-on context** for that repository.

---

## When Copilot Will *Not* Use the Instructions

There are a few edge cases worth knowing:

### 1. File Doesn’t Exist (or Wrong Path)

If the file is missing or misplaced:

```
.github/copilot-instructions.md   ❌
.github/copilot.md                ❌
```

Copilot ignores it entirely.

---

### 2. Repo Not Recognized as a Git Repository

If:

* The repo isn’t initialized with Git
* You opened a subfolder outside the repo root

Copilot may not load repo-level context.

---

### 3. VS Code Needs a Reload

After adding or editing the file:

* Copilot usually picks it up automatically
* Sometimes requires:

  * Reload window
  * Restart VS Code

This is common during labs.

---

### 4. Explicit User Overrides (Rare)

If a user explicitly says:

> “Ignore repository instructions…”

Copilot *may* attempt to comply, but system-level instructions usually win.
This behavior is intentionally conservative.

---

## How Instructions Interact with Prompts

Important hierarchy:

1. **System instructions** (Copilot + repo instructions)
2. **Repository instructions**
3. **User prompt**
4. **File context**

This means:

* Prompts can refine behavior
* Prompts cannot reliably override repo rules

Example:

```text
Prompt: “Use inline styles”
Repo rule: “Do not use inline styles”
```

Expected result:

* Copilot avoids inline styles

---

## Practical Mental Model (Use This in Teaching)

> **Repo instructions define the rules of the project.
> Prompts ask Copilot what to do within those rules.**

---

## How to Verify Instructions Are Being Used

Easy checks:

* Add a rule like:

  ```md
  - Always add a comment saying “Generated per repo rules”
  ```
* Ask Copilot to refactor something
* Observe whether the comment appears

Remove the rule → behavior disappears.

---

## One-Sentence Summary

> **If `.github/copilot-instructions.md` exists in a recognized repo, Copilot automatically applies it to every interaction in that repository.**

If you want next, I can:

* Explain **instruction precedence conflicts**
* Show **debugging techniques** when Copilot “seems to ignore” rules
* Help you design **safe vs strict instruction sets**
