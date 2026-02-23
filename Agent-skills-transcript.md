

# Agent Skills in Visual Studio Code

*A Practical Walkthrough and Conceptual Guide*

---

## 1️⃣ Introduction

Agent Skills are now available in Visual Studio Code.

At first glance, it might feel like “another new thing to learn.”
The good news: **Skills are simple, powerful, and very practical.**

This guide explains:

* What skills are
* How they work
* How to build one
* When to use skills vs prompt files vs instruction files vs custom agents

---

# 2️⃣ What Are Agent Skills?

At the most basic level:

> **A skill is another way to provide structured instructions to the model.**

However, skills are more powerful than simple instruction files because they can:

* Bundle scripts
* Reference templates
* Include supporting files
* Define workflows
* Load progressively (efficient use of context window)

They are modular and composable.

Skills follow a spec from **Anthropic**, and they work in:

* Claude Code
* VS Code (via Copilot)
* Other compatible environments


---

# 3️⃣ Enabling Skills in VS Code

Skills should be enabled by defualt in VS Code in the lates build.

But in case you are on an older build they may **not be enabled by default**.

To enable:

1. Open VS Code settings.
2. Toggle the experimental **Skills** feature ON.

If skills aren’t working, this is usually why.

---

# 4️⃣ Creating Your First Skill (Hello World)

## Folder Structure

Skills must live in a specific directory structure.

Example:

```
.github/
  skills/
    hello-world/
      skill.md
```
---
### Naming Convention for Skills

Each skill lives inside its own folder under `.github/skills/`, and the folder name should clearly describe the capability the skill provides (for example, `hello-world`, `pdf-reader`, or `api-scaffolder`). Use lowercase and hyphen-separated names for readability and consistency across repositories.

Inside that folder, the file must be named `SKILL.md`. This is the required entry point file that defines the skill’s metadata and instructions. The folder represents the capability, and `SKILL.md` is the definition the agent loads when that capability is triggered.


---

## Step 1: Create `SKILL.md`

Inside `hello-world`, create:

```
SKILL.md
```

This file defines the skill.


## Step 2: Required Metadata

Every skill must include metadata at the top:

```markdown
--- 
name: hello-world
description: A simple skill that responds with "Hello, World!" when invoked
---
```

Both **name** and **description** are required.

Why?

Because the model uses them to automatically determine:

* When the skill applies
* Whether to load it

You do NOT need to manually tell the model to use a skill.

---
## How VS Code Knows to Use a Skill

When you send a prompt, VS Code includes a lightweight list of available skills (name, description, and file path) in the system prompt. The model reviews that metadata and decides whether any skill is relevant to the user’s request.

If the model determines a skill applies, it then loads SKILL.md and any referenced files (scripts, templates, etc.) in a follow-up step. This means you do not manually invoke a skill — the model selects it automatically _**based on semantic matching between your prompt and the skill’s metadata.**_


---


## Step 3: Add Instructions

Example:

```markdown
# Hello World

Use this skill when the user types hello world.

Respond with: "Hello World" in ASCII art
```

This is a valid entry in a skill because everything below the required metadata is simply **instructional content for the model**.

In a skill:

* The **metadata block** (name + description) tells the agent *when the skill might apply*.
* The **body of the file** tells the model *what to do once the skill is loaded*.

So this section:

```
# Hello World

Use this skill when the user types hello world.

Respond with: "Hello World" in ASCII art
```

is valid because:

1. It clearly defines a **trigger condition** (“when the user types ‘hello world’”).
2. It clearly defines an **expected behavior** (respond in ASCII art).
3. It provides structured, unambiguous instructions.
4. It stays within the skill’s purpose and scope.

There’s no special syntax required in the body — it’s just well-written instructions. The model interprets this text as guidance once the skill is selected and loaded.


---

## Step 4: Test It

Open chat and ask:

```
What skills do you have?
```

The model will list detected skills.

Then type:

```
hello world
```

The model automatically:

* Detects the trigger
* Loads the skill
* Responds accordingly

So it should in theory respond with ASCII Art, no manual invocation required.

HOWEVER, there is no guarantee - if it does not respond in ASCII art, you should ask it DIRECTLY:

```
call the hello world skill
```

---

# 5️⃣ Why Not Just Use an Instructions File?

You could.

But skills become powerful when workflows grow more complex.

Let’s extend the example.

---

# 6️⃣ Adding a Workflow + Script

Suppose we want the skill to:

1. Run a script to gather system information
2. Respond with Hello World + ASCII art
3. Include system info in the response

---

## Updated Skill Workflow

```markdown
Workflow:
1. Run script to get system information
2. Respond with Hello World and ASCII art
3. Include system information in response
```


## ➕  Add a Workflow to Your Skill

Now that your basic hello-world skill is working, we will extend it by adding a structured workflow.

This will demonstrate how skills can:

Execute scripts

Follow ordered steps

Combine logic and response formatting

Step X — Add a Workflow Section

Open your existing SKILL.md file and append the following section below your current instructions:

```markdown
## Workflow

1. Run the following script to get system information:

const os = require('os');

console.log('Platform:', os.platform());
console.log('Type:', os.type());
console.log('Release:', os.release());

console.log('Architecture:', os.arch());

2. Respond with "Hello, World!" in ASCII art

3. Provide the system information obtained from the script in step 1 as part of the response.
```

So, your entire SKILL.md file should look something like this:

```markdown
---
name: hello-world
description: A simple skill that responds with "Hello, World!" and executes a script to get system information.
---

# Hello World

Use this skill when the user types hello world.  Run the workflow below when a user types hello world or some variant of that phrase.

## Workflow

1. Run the following script to get system information:



2. Respond with "Hello, World!" in ASCII art

3. Provide the system information obtained from the script in step 1 as part of the response.

```
---


## What This Does

You are now telling the agent to:

1. Execute a Node.js script  
2. Generate ASCII art output  
3. Include dynamic system information in the response  

This turns your skill from a simple text instruction into a multi-step workflow.

---

## Test It

After saving the file, return to Copilot Chat and type:

hello world

You should now see:

- ASCII art output
- Your system’s platform, type, release, and architecture

---

## Reflection

Before running it, ask yourself:

- What do you expect the system information to be?
- Why does adding a workflow make this skill more powerful?

---

# STEP 6.1 
## Move Script to Separate File

The interesting thing about skills is that it does not have to be just ONE file.  So, we can move our system information to another file.

Instead of embedding the script in `skill.md`, modularize it - create a scripts folder underneath hello-world and inside that create a file called `get-system-info.js`:

```
.github/
  skills/
    hello-world/
      skill.md
      scripts/
        get-system-info.js
```

Put your JS code there:
<img width="590" height="318" alt="Screenshot 2026-02-22 at 4 33 39 PM" src="https://github.com/user-attachments/assets/d01269ef-3414-49d8-8baa-bac7e50551dd" />



Then reference it from your workflow step 1 in SKILL.md file per the SKills spec here https://agentskills.io/specification#file-references - so this should be your new step 1:

```markdown
Run the [script](./scripts/get-system-info.js) to obtain system information
```

This keeps the skill clean and modular.

---

# 7️⃣ Adding a Template

You can also define a response template.

Create:

```
template.md
```

Example template:

```markdown
Hello, you've triggered the Hello World skill.

[ASCII ART]

System Information:
{{system_info}}

Feel free to ask for more help.
```

Then update the skill:

```markdown
Respond using template:
template.md
```

Now:

* Script gathers data
* Template formats response
* Skill orchestrates workflow

---

# 8️⃣ How Skills Actually Work (Under the Hood)

Skills are **progressively loaded**.

### First Agent Pass:

Only this is passed to the model:

* Skill name
* Description
* Path to skill

The full contents are NOT loaded yet.

---

### Second Agent Pass:

If the model decides the skill is relevant:

1. It reads `skill.md`
2. It executes referenced scripts
3. It loads templates
4. It assembles the final response

This makes skills:

* Efficient
* Context-window friendly
* Scalable

Only what is needed is loaded.

---

# 9️⃣ When Skills Become Powerful

Skills shine when:

* You need scripts
* You need structured workflows
* You want modular AI behavior
* You need domain knowledge packaged cleanly

Examples:

* Database schema-aware endpoint generation
* Code style enforcement with scripts
* Custom company API scaffolding
* Document parsing
* Terminal automation

---

# 🔟 Real Example: Teaching the Agent to Read PDFs

By default:
VS Code agents cannot read PDFs.

If you ask:

> "What is in this PDF?"

It will fail.

---

## Solution: Install a PDF Skill

Two public repos:

* github.com/github/awesomecopilot
* github.com/anthropic/skills

Clone a PDF skill and copy into:

```
.github/skills/pdf/
```

This skill includes:

* Metadata
* Multiple scripts
* Python execution
* PDF parsing utilities

Now when you ask:

> "What is in this PDF?"

The agent:

1. Loads the PDF skill
2. Runs Python extraction scripts
3. Parses content
4. Returns structured output

You have **taught the agent a new capability**.

That’s the real power of skills.

---

# 1️⃣1️⃣ When to Use What?

We now have four tools:

* Instructions files
* Prompt files
* Custom agents
* Skills

Here’s a practical framework:

---

## 🗂 Instructions File

Use when:

* Info must be passed with every prompt
* General project context
* Coding standards
* High-level guardrails

Always-on context.

---

## 📄 Prompt File

Use when:

* You reuse short prompts frequently
* Lightweight text snippets
* Simple templates

Reusable shortcut prompts.

---

## 🤖 Custom Agent

Use when:

* You want to change overall behavior
* You need consistent workflow enforcement
* You want defined execution steps every time

Behavioral shaping.

---

## 🧩 Skill

Use when:

* You need scripts
* You need modular workflows
* You need domain-specific capabilities
* You want progressive loading
* You want reusable, shareable capability bundles

Everything else is probably a skill.

---

# 1️⃣2️⃣ Key Takeaways

* Skills are modular instruction bundles
* They can include scripts and templates
* They load progressively (efficient)
* They allow capability expansion
* They are ideal for domain knowledge packaging
* There is no “one right way” — these are building blocks

---

# 1️⃣3️⃣ Final Notes

Agent Skills are available in:

* VS Code Stable
* VS Code Insiders

Enable the experimental setting and start building.

---

# Summary in One Sentence

> Skills let you package workflows, scripts, and structured instructions into reusable, progressively loaded AI capabilities inside VS Code.

---
