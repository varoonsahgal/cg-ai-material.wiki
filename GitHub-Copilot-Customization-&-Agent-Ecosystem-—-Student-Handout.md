# 🎓 Student Handout: Understanding GitHub Copilot Customization Options

GitHub Copilot can be customized in several different ways, but these options are **not all the same thing**. Some are for ongoing guidance, some are reusable prompts, some define specialized agents, and some extend what Copilot can actually do with tools, scripts, or external systems. GitHub’s documentation treats these as separate categories, and that is the best way to understand them.

## 🧠 Big idea

A simple way to think about these options is:

* **Instructions** shape how Copilot behaves.
* **Prompt files** help you start repeatable tasks.
* **Custom agents** give you specialized agent personas.
* **Skills, hooks, and MCP** extend what the agent can use or do.
* **Memory** helps Copilot retain repository knowledge over time.
* **Plugins** package and distribute CLI extensions.

---

## 1) ✍️ Custom instructions

Custom instructions are **persistent guidance** you give Copilot so it follows preferred conventions or behaves in a preferred way. GitHub documents personal custom instructions and repository custom instructions, and also supports organization custom instructions in some GitHub.com surfaces.

### Use custom instructions when you want:

* a certain coding style
* specific documentation habits
* consistent testing expectations
* architecture preferences
* preferred review behavior

### Best short definition

**Custom instructions = standing guidance for how Copilot should generally behave.**

---

## 2) 📁 `.github/copilot-instructions.md`

This is the main **repository-wide custom instructions file**. GitHub says this file gives Copilot additional context about the project and how to build, test, and validate changes.

### Use this when you want:

* repo-wide coding rules
* shared build and test expectations
* common patterns everyone in the repo should follow
* consistent guidance for how Copilot should work in that codebase

### Best short definition

**`.github/copilot-instructions.md` = repo-wide standing guidance for Copilot.**

### Important note

This is **not** the same as a reusable task prompt and **not** the same as a custom agent. It is repository guidance.

---

## 3) 🤖 `AGENTS.md`

`AGENTS.md` is different from ordinary repository custom instructions. GitHub says agent instructions are used by AI agents, and you can place one or more `AGENTS.md` files throughout a repository. GitHub also says the **nearest `AGENTS.md` in the directory tree takes precedence**.

### Use this when you want:

* agent-specific behavior
* instructions that apply to one part of a repo
* path-sensitive guidance
* different rules for frontend, backend, infra, or data folders

### Best short definition

**`AGENTS.md` = instructions specifically for agents, often scoped by folder or path.**

### Example idea

A repo might have one `AGENTS.md` under `/infra` telling the agent to validate Terraform carefully, and another under `/frontend` telling it to use approved UI components first. That folder-based precedence is one of the main reasons `AGENTS.md` is useful.

---

## 4) 📝 Prompt files

GitHub says prompt files are **reusable prompt examples for common development tasks**. They are intended for tasks you invoke when needed, not always-on guidance. GitHub also notes that prompt files are in public preview and available in VS Code, Visual Studio, and JetBrains IDEs.

### Use prompt files when you want:

* a reusable code review prompt
* a repeatable documentation prompt
* a feature-planning prompt
* a prompt for release notes, onboarding docs, or refactoring tasks

### Best short definition

**Prompt files = saved task starters.**

### Important note

Prompt files are different from custom instructions:

* custom instructions are always-on guidance
* prompt files are reusable prompts you launch for a specific task

---

## 5) 🧩 Custom agents

GitHub defines custom agents as **specialized versions of Copilot** that you tailor to unique workflows, coding conventions, and use cases. GitHub also says they maintain their configuration throughout the workflow and can include descriptions, tools, and prompts.

### Use custom agents when you want:

* a bug-fixing specialist
* an implementation planner
* a documentation specialist
* a migration assistant
* an architecture reviewer

### Best short definition

**Custom agents = reusable specialists.**

### Important note

A custom agent is broader than a prompt file. A prompt file is a repeatable request. A custom agent is a reusable specialist configuration for agentic work.

---

## 6) 🛠️ Skills

GitHub defines agent skills as **folders of instructions, scripts, and resources** that Copilot can load when relevant to improve performance on specialized tasks. GitHub also says skills work with Copilot cloud agent, the GitHub Copilot CLI, and agent mode in VS Code.

### Use skills when you want:

* reusable task expertise
* packaged instructions plus helper scripts
* specialized workflows the agent can use repeatedly
* a capability that includes both guidance and supporting assets

### Best short definition

**Skills = reusable capability packs.**

### Important note

A skill is more than just instructions. It can bundle:

* instructions
* markdown resources
* scripts
* other task-specific assets

---

## 7) ⚙️ Hooks

GitHub says hooks let you **extend and customize Copilot agent behavior by executing custom shell commands at key points during agent execution**.

### Use hooks when you want:

* validation before or after a step
* policy enforcement
* automatic checks
* logging or workflow automation
* external commands run during agent activity

### Best short definition

**Hooks = execution-time automation around the agent.**

### Important note

Hooks do not mainly tell Copilot how to think. They affect **what happens during execution**.

---

## 8) 🔌 MCP

MCP stands for **Model Context Protocol**. GitHub describes MCP as an open standard that defines how applications share context with LLMs, and GitHub Copilot uses MCP to connect to tools and services. GitHub says Copilot CLI supports local and remote MCP servers, and Copilot cloud agent supports repository-level MCP servers.

### Use MCP when you want Copilot to access:

* external tools
* GitHub data
* documentation systems
* browser automation
* internal company systems
* issue trackers and other services

### Best short definition

**MCP = the bridge between Copilot and external tools/services.**

### Important note

MCP is not just another prompt or instruction file. It gives Copilot structured access to outside tools and context.

---

## 9) 🧠 Copilot Memory

GitHub describes Copilot Memory as **persistent, repository-level memory** that lets Copilot build knowledge of a codebase over time, reducing the need to repeatedly provide the same information and reducing manual instruction maintenance.

### Use memory when you want:

* less repeated repo explanation
* less repeated setup context
* better continuity over time in a codebase
* Copilot to retain useful repository knowledge

### Best short definition

**Memory = repository knowledge Copilot retains over time.**

### Important note

Memory is not the same as writing a prompt file or creating a skill. It is retained repository knowledge rather than a hand-authored prompt asset.

---

## 10) 📦 Plugins

Plugins are especially important in **Copilot CLI**. GitHub says plugins for Copilot CLI are **installable packages** that extend Copilot CLI with reusable agents, skills, hooks, and integrations. GitHub also says a plugin can contain a `plugin.json` manifest and any combination of agents, skills, hooks, and MCP server configurations.

### Use plugins when you want:

* installable Copilot CLI extensions
* shared packages of customization
* reusable bundles for teams
* a way to distribute skills, hooks, agents, or integrations together

### Best short definition

**Plugins = installable bundles for Copilot CLI extensions.**

### Important note

A plugin is not the same thing as a skill or hook. It is a **packaging and distribution mechanism** that can bundle those things together.

---

## 11) 🚀 Setup steps / environment customization

For Copilot cloud agent, GitHub also documents setup steps that customize the development environment used by the agent. This can preinstall dependencies or tools in the environment where the cloud agent works.

### Use setup steps when you want:

* tools preinstalled
* dependencies prepared automatically
* a consistent cloud-agent environment
* the agent to start in a more ready-to-work state

### Best short definition

**Setup steps = environment preparation for cloud-agent work.**

### Important note

This changes the **environment** the agent runs in, not just its instructions.

---

# 🔍 Comparison at a glance

## Custom instructions

* Best for: ongoing preferences
* Scope: personal, repo, or sometimes org
* Always on: yes
* Main idea: general behavior guidance

## `.github/copilot-instructions.md`

* Best for: repo-wide standards
* Scope: whole repository
* Always on: yes
* Main idea: shared project guidance

## `AGENTS.md`

* Best for: agent-specific or path-specific rules
* Scope: folder or directory-tree area
* Always on: yes, where it applies
* Main idea: instructions specifically for agents, with nearest-file precedence

## Prompt files

* Best for: repeatable tasks
* Scope: task-level
* Always on: no
* Main idea: saved task starter

## Custom agents

* Best for: reusable specialists
* Scope: workflow/agent level
* Always on: used when selected
* Main idea: named specialist configuration

## Skills

* Best for: reusable expertise plus assets
* Scope: specialized capabilities
* Always on: loaded when relevant
* Main idea: capability pack with instructions, scripts, and resources

## Hooks

* Best for: automation and policy checks
* Scope: execution-time workflow
* Always on: triggered as configured
* Main idea: run commands during agent execution

## MCP

* Best for: external tools and services
* Scope: tool/context integration
* Always on: available after setup
* Main idea: bridge to outside systems

## Copilot Memory

* Best for: retained repository knowledge
* Scope: repository level
* Always on: yes
* Main idea: reduces repeated context over time

## Plugins

* Best for: packaging CLI extensions
* Scope: Copilot CLI ecosystem
* Always on: installed and reusable
* Main idea: bundle agents, skills, hooks, and integrations together

## Setup steps

* Best for: preparing cloud-agent environments
* Scope: environment level
* Always on: used in configured environments
* Main idea: preps the runtime environment itself

---

# ❗ Common misconceptions

## “Custom instructions and prompt files are basically the same.”

They are not. GitHub distinguishes them clearly:

* custom instructions are persistent guidance
* prompt files are reusable prompts for specific tasks you invoke when needed

## “`AGENTS.md` is just another name for `.github/copilot-instructions.md`.”

Not quite. Both give guidance, but GitHub specifically describes `AGENTS.md` as agent instructions and notes that the nearest file in the directory tree takes precedence. That makes it especially useful for folder-specific agent behavior.

## “Skills and hooks are just fancy prompts.”

No. Skills can include scripts and resources, while hooks run shell commands during execution. Both go beyond prompting alone.

## “MCP is just another instruction file.”

No. MCP is a protocol for connecting Copilot to tools and services. It is part of the tool/context layer, not just a prompt layer.

## “Plugins are the same thing as skills.”

No. A skill is one capability package. A plugin is an installable CLI package that can bundle skills, hooks, agents, and MCP server configurations together.

---

# ✅ Practical rule of thumb

Use:

* **custom instructions** when a rule should generally always apply
* **`.github/copilot-instructions.md`** when the whole repository needs shared guidance
* **`AGENTS.md`** when agents need folder-specific or agent-specific rules
* **prompt files** when you want a reusable task starter
* **custom agents** when you want a reusable specialist
* **skills** when you want reusable know-how plus assets
* **hooks** when you want execution-time automation
* **MCP** when Copilot needs outside tools or services
* **memory** when you want Copilot to retain repository knowledge over time
* **plugins** when you want installable Copilot CLI bundles

---

# 🎯 Final takeaway

The easiest way to remember this is:

* **Instructions** shape behavior.
* **Prompt files** start repeatable tasks.
* **Custom agents** give you specialists.
* **Skills, hooks, and MCP** extend what the agent can do.
* **Memory** helps Copilot remember the repo.
* **Plugins** package extensions for Copilot CLI.
