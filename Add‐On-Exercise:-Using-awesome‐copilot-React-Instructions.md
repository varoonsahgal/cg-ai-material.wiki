# 🧠 Add-On Exercise: Using **awesome-copilot** React Instructions as Local Prompts

## 🎯 Goal

Experience the difference between:

* **Reusable prompt files** (awesome-copilot–style prompts)
* **Permanent repository rules** (`copilot-instructions.md`)

---

## Step A: Copy an awesome-copilot Instruction into Your Repo

1. Open the **awesome-copilot** React instructions file:
   [https://raw.githubusercontent.com/github/awesome-copilot/refs/heads/main/instructions/reactjs.instructions.md](https://raw.githubusercontent.com/github/awesome-copilot/refs/heads/main/instructions/reactjs.instructions.md)

   > **Note**: This file is technically an *instruction*, not a *prompt*.
   > For this exercise, we intentionally reuse it **as a local prompt** to demonstrate behavior differences.

2. Copy the **entire contents** of the file.

3. In your local repo, create:

   ```
   .github/prompts/react-awesome.prompt.md
   ```

4. Paste the copied content.

5. Confirm it includes YAML front matter (`description`, `applyTo`) exactly as copied.

6. Save the file.

---

## Step B: Invoke the Prompt Using `/`

1. Open the following React component:

   ```
   src/components/WeatherWidget.jsx
   ```

   > This should be the **original, intentionally flawed version** provided with the lab.

2. Open **Copilot Chat** (Agent Mode or Chat).

3. Type `/` and select the prompt you just added
   (it appears using the `description` field from the YAML).

4. Run the prompt against the file.

5. Observe the output.

You should see:

* Stronger React best-practice enforcement
* Improved structure and naming
* Tests added or expanded
* Explanatory comments or reasoning

All of this behavior comes from the **local prompt file**, not from defaults.

---

## Step C: Reset to the Original (Flawed) Component and Compare

Now we do a **clean comparison**.

1. **Revert `WeatherWidget.jsx` back to its original flawed version**.

   * Use `git checkout`, your editor’s local history, or paste the original code back in.
   * The file should now look exactly as it did **before Step B**.

2. Do **not** use `/` this time.

3. Run a plain prompt instead:

   > Refactor this component to improve readability and maintainability, and add tests.

4. Compare the result to Step B.

Notice the difference:

* Less structure and guidance
* Fewer React-specific best practices
* Reduced or missing test scaffolding
* More reliance on Copilot’s defaults

This is a true apples-to-apples comparison because both runs started from the **same flawed code**.

---

## Step D: Translate Prompt Intent into Repository Rules

Now take the *intent* of the awesome-copilot React instructions and make it permanent.

Create or update:

```
.github/copilot-instructions.md
```

Example translation:

```md
- Assume the role of a senior frontend engineer
- Apply idiomatic React patterns (hooks, composition, prop destructuring)
- Always include tests for React components
- Explain non-obvious design decisions in comments
- Prefer readability and maintainability over cleverness
```

Save the file.

---

## Step E: Re-Run with the Same Simple Prompt

Ensure `WeatherWidget.jsx` is still in its **original flawed state**, then run again:

> Refactor this component to improve readability and maintainability, and add tests.

Observe:

* Output quality now approaches Step B
* No `/` prompt required
* Behavior is consistent across the repo
* Guidance is enforced automatically

You’ve moved from **explicit prompting** to **institutionalized behavior**.

---

## 🧭 Key Takeaways

* **awesome-copilot files** demonstrate what “great” looks like
* **Prompt files** let you opt into that behavior temporarily
* **Repository instructions** make that behavior permanent

---

## 🪄 One-Line Summary

**Prompts are experiments. Repository instructions are policy.**

---

## 📘 Read This

For deeper understanding:
[https://github.com/varoonsahgal/copilot-instructions/wiki/Copilot-Instructions-vs-Copilot-Prompts](https://github.com/varoonsahgal/copilot-instructions/wiki/Copilot-Instructions-vs-Copilot-Prompts)

---
