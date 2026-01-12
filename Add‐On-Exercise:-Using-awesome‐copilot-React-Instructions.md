# Add-On Exercise: Using **awesome-copilot** React Instructions as Local Prompts

## Goal

Experience the difference between:

* **Reusable prompt files** (awesome-copilot–style prompts)
* **Permanent repository rules** (`copilot-instructions.md`)

---

## Step A: Copy an awesome-copilot Prompt into Your Repo

1. Open the **awesome-copilot** repository:
   [https://github.com/github/awesome-copilot](https://raw.githubusercontent.com/github/awesome-copilot/refs/heads/main/instructions/reactjs.instructions.md)

NOTE: Although this is technically an "instruction", we can still use it as a prompt for illustration purposes...

2. Copy the **entire prompt content**.

3. In your local repo, create a new file:

```
.github/prompts/react-awesome.prompt.md
```

4. Paste the copied content into that file.

5. Ensure the file includes the YAML front matter (`description`, `applyTo`) exactly as copied.

Save the file.

---

## Step B: Invoke the Prompt Using `/`

1. Open the file:

```
src/components/WeatherWidget.jsx
```

2. Open **Copilot Chat** (Agent Mode or Chat).

3. Type `/` and select the prompt you just added
   (it will appear using the `description` from the file).

4. Run the prompt against the file.

5. Observe the output.

You may notice:

* More detailed guidance
* Stronger React best-practice enforcement
* Tests added or expanded
* Verbose explanations and commentary

This behavior comes entirely from the **prompt file you added**.

---

## Step C: Remove the Prompt and Compare

1. Do **not** delete the prompt file.
2. Simply run a plain prompt instead:

> Refactor this component to improve readability and maintainability, and add tests.

3. Compare the result to Step B.

Notice:

* Less verbosity
* Fewer explanations
* More reliance on defaults or repo instructions

---

## Step D: Translate Prompt Intent into Repository Rules

Now take the **intent** of the awesome-copilot prompt and encode it into:

```
.github/copilot-instructions.md
```

Example translation:

```md
- Assume the role of a senior engineer
- Follow React best practices
- Always include tests
- Explain non-obvious decisions in comments
```

Save the file.

---

## Step E: Re-Run with a Simple Prompt

Re-run the same simple prompt:

> Refactor this component to improve readability and maintainability, and add tests.

Observe:

* Similar quality to the awesome-copilot prompt
* Fewer words required
* More consistent output
* Behavior now applies across the entire repo

---

## Key Takeaway

* **awesome-copilot prompts show what’s possible**
* **Prompt files make behavior reusable**
* **Repository instructions make behavior permanent**

---

## One-Line Summary

**Prompts are reusable. Repository instructions are team memory.**

---

## Read This

For deeper understanding:
[https://github.com/varoonsahgal/copilot-instructions/wiki/Copilot-Instructions-vs-Copilot-Prompts](https://github.com/varoonsahgal/copilot-instructions/wiki/Copilot-Instructions-vs-Copilot-Prompts)
