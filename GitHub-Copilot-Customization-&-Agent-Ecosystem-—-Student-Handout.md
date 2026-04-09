<html><head></head><body><h1>Student Handout: GitHub Copilot Customization Options</h1><h2>Why this topic matters</h2><p>GitHub Copilot can be shaped in <strong>multiple different ways</strong>, but these mechanisms are not interchangeable. Some are just <strong>persistent instructions</strong>, some are <strong>reusable task templates</strong>, some are <strong>specialized agent profiles</strong>, and some actually <strong>extend what Copilot can do</strong> by adding tools, scripts, or integrations. GitHub’s own documentation separates these categories for exactly that reason. (<a href="https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com" title="Customization cheat sheet - GitHub Copilot">GitHub Docs</a>)</p><p>A useful mental model is:</p><ul><li><p><strong>Instructions</strong> tell Copilot how to behave.</p></li><li><p><strong>Prompt files</strong> help you launch repeatable tasks.</p></li><li><p><strong>Agent files and custom agents</strong> shape agentic workflows.</p></li><li><p><strong>Skills, hooks, and MCP</strong> extend what the agent can use or do.</p></li><li><p><strong>Memory</strong> reduces the need to keep repeating repository context over time. (<a href="https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com" title="Customization cheat sheet - GitHub Copilot">GitHub Docs</a>)</p></li></ul><hr><h2>1) Custom instructions</h2><p><strong>Custom instructions</strong> are persistent guidance you give Copilot so it responds in a preferred style or follows preferred conventions. GitHub documents both <strong>personal custom instructions</strong> and <strong>repository custom instructions</strong>, and also supports <strong>organization custom instructions</strong> in some GitHub.com surfaces. (<a href="https://docs.github.com/en/copilot/how-tos/configure-custom-instructions?utm_source=chatgpt.com" title="Configure custom instructions for GitHub Copilot">GitHub Docs</a>)</p><h3>What they are for</h3><p>Use them when you want Copilot to consistently follow preferences such as:</p><ul><li><p>coding style</p></li><li><p>testing expectations</p></li><li><p>architecture preferences</p></li><li><p>documentation conventions</p></li><li><p>review behavior</p></li></ul><p>GitHub describes custom instructions as a way to give Copilot <strong>persistent instructions</strong> and customize responses according to your needs. (<a href="https://docs.github.com/en/copilot/how-tos/configure-custom-instructions?utm_source=chatgpt.com" title="Configure custom instructions for GitHub Copilot">GitHub Docs</a>)</p><h3>Key idea</h3><p>This is the broadest and simplest form of customization. It is usually the right choice when the goal is:<br>“Whenever Copilot works with me or this repo, keep these preferences in mind.” (<a href="https://docs.github.com/copilot/using-github-copilot/code-review/using-copilot-code-review?utm_source=chatgpt.com" title="Using GitHub Copilot code review">GitHub Docs</a>)</p><hr><h2>2) <code inline="">.github/copilot-instructions.md</code></h2><p>This is the main <strong>repository-wide custom instructions file</strong>. GitHub says this file gives Copilot additional context on how to understand your project and how to build, test, and validate changes. (<a href="https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com" title="Adding repository custom instructions for GitHub Copilot">GitHub Docs</a>)</p><h3>What it is for</h3><p>Use this file when you want rules that apply across the repository, such as:</p><ul><li><p>“always run unit tests before suggesting completion”</p></li><li><p>“prefer React function components”</p></li><li><p>“use this folder structure”</p></li><li><p>“follow these logging conventions”</p></li></ul><h3>Important distinction</h3><p>This file is <strong>not</strong> a reusable task prompt and <strong>not</strong> a specialized agent profile. It is best thought of as shared repo guidance. GitHub’s docs position it under custom instructions, not under prompt files or custom agents. (<a href="https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com" title="Adding repository custom instructions for GitHub Copilot">GitHub Docs</a>)</p><h3>Good classroom phrasing</h3><p>A good explanation is:<br><strong><code inline="">.github/copilot-instructions.md</code> = the repo’s standing guidance for Copilot.</strong></p><hr><h2>3) <code inline="">AGENTS.md</code></h2><p><code inline="">AGENTS.md</code> is different from normal repo custom instructions. GitHub states that <strong>agent instructions are used by AI agents</strong>, and you can create one or more <code inline="">AGENTS.md</code> files anywhere in the repository. GitHub also says the <strong>nearest <code inline="">AGENTS.md</code> in the directory tree takes precedence</strong>. (<a href="https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com" title="Adding repository custom instructions for GitHub Copilot">GitHub Docs</a>)</p><h3>What it is for</h3><p>Use <code inline="">AGENTS.md</code> when you want to guide <strong>agentic behavior</strong>, especially in parts of the repository where the agent needs more local or path-specific direction.</p><p>Examples:</p><ul><li><p>“for files under <code inline="">/infra</code>, always validate Terraform plan output”</p></li><li><p>“for <code inline="">/frontend</code>, use the design system components before making new ones”</p></li><li><p>“for <code inline="">/data-pipelines</code>, never change schemas without adding migration notes”</p></li></ul><h3>Why it matters</h3><p>This is stronger as an <strong>agent-facing instruction surface</strong> than a general repo note because it can be placed at different points in the directory tree and applied by proximity. (<a href="https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com" title="Adding repository custom instructions for GitHub Copilot">GitHub Docs</a>)</p><h3>Good classroom phrasing</h3><p><strong><code inline="">AGENTS.md</code> = instructions aimed at agents, often with path-sensitive precedence.</strong></p><hr><h2>4) Prompt files</h2><p>GitHub says <strong>prompt files</strong> are reusable prompt examples for common development tasks. They are for tasks you <strong>invoke when needed</strong>, rather than always-on behavior. GitHub also notes that prompt files are in <strong>public preview</strong> and available in <strong>VS Code, Visual Studio, and JetBrains IDEs</strong>. (<a href="https://docs.github.com/en/copilot/tutorials/customization-library/prompt-files?utm_source=chatgpt.com" title="Prompt files">GitHub Docs</a>)</p><h3>What they are for</h3><p>Use a prompt file when you want a repeatable launch point for a specific task, such as:</p><ul><li><p>review code</p></li><li><p>create a README</p></li><li><p>generate onboarding material</p></li><li><p>document an API</p></li><li><p>create a plan for a feature</p></li></ul><h3>Important distinction</h3><p>GitHub explicitly contrasts prompt files with custom instructions:</p><ul><li><p><strong>custom instructions</strong> = ongoing guidance</p></li><li><p><strong>prompt files</strong> = reusable prompts for specific tasks invoked when needed (<a href="https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions/your-first-custom-instructions?utm_source=chatgpt.com" title="Your first custom instructions">GitHub Docs</a>)</p></li></ul><h3>Good classroom phrasing</h3><p><strong>Prompt files = saved task starters.</strong></p><hr><h2>5) Custom agents</h2><p>GitHub defines <strong>custom agents</strong> as specialized versions of Copilot that you tailor to unique workflows, coding conventions, and use cases. GitHub also says they maintain their configuration throughout the workflow and can include descriptions, tools, and prompts. (<a href="https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-custom-agents?utm_source=chatgpt.com" title="About custom agents">GitHub Docs</a>)</p><h3>What they are for</h3><p>Use a custom agent when you want a named specialist, such as:</p><ul><li><p>implementation planner</p></li><li><p>bug-fix teammate</p></li><li><p>docs maintainer</p></li><li><p>migration specialist</p></li><li><p>architecture reviewer</p></li></ul><h3>Important distinction</h3><p>A custom agent is broader than a prompt file. A prompt file is a reusable request; a custom agent is a reusable <strong>specialist persona/configuration</strong> for agentic work. GitHub’s docs explicitly distinguish custom agents from both custom instructions and prompt files. (<a href="https://docs.github.com/en/copilot/tutorials/customization-library/custom-agents/your-first-custom-agent?utm_source=chatgpt.com" title="Your first custom agent">GitHub Docs</a>)</p><h3>Support note</h3><p>GitHub’s reference says custom agents are in <strong>public preview</strong> for some environments including JetBrains IDEs, Eclipse, and Xcode. (<a href="https://docs.github.com/en/copilot/reference/custom-agents-configuration?utm_source=chatgpt.com" title="Custom agents configuration">GitHub Docs</a>)</p><h3>Good classroom phrasing</h3><p><strong>Custom agents = reusable specialists.</strong></p><hr><h2>6) Skills</h2><p>GitHub defines <strong>agent skills</strong> as folders of instructions, scripts, and resources that Copilot can load when relevant to improve performance on specialized tasks. GitHub also says skills work with <strong>Copilot cloud agent</strong>, the <strong>GitHub Copilot CLI</strong>, and <strong>agent mode in VS Code</strong>. (<a href="https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills?utm_source=chatgpt.com" title="Creating agent skills for GitHub Copilot">GitHub Docs</a>)</p><h3>What they are for</h3><p>Use a skill when you want to package know-how plus supporting assets for a type of task.</p><p>A skill may include:</p><ul><li><p>a <code inline="">SKILL.md</code></p></li><li><p>supporting markdown</p></li><li><p>scripts</p></li><li><p>task-specific resources</p></li></ul><p>GitHub says you create a skill by writing a <code inline="">SKILL.md</code> file and optionally additional referenced resources. (<a href="https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills?utm_source=chatgpt.com" title="Creating agent skills for GitHub Copilot">GitHub Docs</a>)</p><h3>Important distinction</h3><p>A skill is not just “instructions.” It can bundle <strong>instructions + resources + automation helpers</strong>. GitHub even has docs specifically comparing <strong>skills versus custom instructions</strong>. (<a href="https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills?utm_source=chatgpt.com" title="Creating agent skills for GitHub Copilot">GitHub Docs</a>)</p><h3>Good classroom phrasing</h3><p><strong>Skills = reusable task capability packs.</strong></p><hr><h2>7) Hooks</h2><p>GitHub says <strong>hooks</strong> let you extend and customize Copilot agent behavior by executing custom shell commands at key points during agent execution. (<a href="https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/use-hooks?utm_source=chatgpt.com" title="Using hooks with GitHub Copilot agents">GitHub Docs</a>)</p><h3>What they are for</h3><p>Use hooks when you want predictable automation around agent execution, such as:</p><ul><li><p>run a validator before or after work</p></li><li><p>enforce policy checks</p></li><li><p>log events</p></li><li><p>trigger external tooling</p></li><li><p>sanitize or verify output</p></li></ul><h3>Important distinction</h3><p>Hooks do not mainly tell Copilot “how to think.” They let you influence <strong>execution flow</strong> using commands and scripts. GitHub’s hook reference also covers input/output formats and patterns for security enforcement and external integrations. (<a href="https://docs.github.com/en/copilot/reference/hooks-configuration?utm_source=chatgpt.com" title="Hooks configuration">GitHub Docs</a>)</p><h3>Good classroom phrasing</h3><p><strong>Hooks = execution-time automation around the agent.</strong></p><hr><h2>8) MCP (Model Context Protocol)</h2><p>MCP is not just another instruction mechanism. GitHub describes MCP as an open standard that defines how applications share context with LLMs, and GitHub Copilot uses MCP to connect to tools and services. GitHub says Copilot CLI supports <strong>local and remote MCP servers</strong>, and Copilot cloud agent supports <strong>repository-level MCP servers</strong>. (<a href="https://docs.github.com/en/copilot/concepts/context/mcp?utm_source=chatgpt.com" title="About Model Context Protocol (MCP) - GitHub Copilot">GitHub Docs</a>)</p><h3>What it is for</h3><p>Use MCP when you want Copilot to access external tools or systems, such as:</p><ul><li><p>GitHub data</p></li><li><p>browser automation</p></li><li><p>documentation sources</p></li><li><p>issue trackers</p></li><li><p>internal systems</p></li></ul><p>GitHub also notes the <strong>GitHub MCP server is built into Copilot CLI</strong> and available without extra configuration. (<a href="https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers?utm_source=chatgpt.com" title="Adding MCP servers for GitHub Copilot CLI">GitHub Docs</a>)</p><h3>Important distinction</h3><p>MCP extends <strong>tool access and context plumbing</strong>, not just instructions. It is part of the agent’s tool ecosystem. (<a href="https://docs.github.com/en/copilot/concepts/context/mcp?utm_source=chatgpt.com" title="About Model Context Protocol (MCP) - GitHub Copilot">GitHub Docs</a>)</p><h3>Good classroom phrasing</h3><p><strong>MCP = the bridge that gives Copilot structured access to outside tools and context.</strong></p><hr><h2>9) Plugins (CLI-specific, but worth adding)</h2><p>Yes — this is something I would add to the list. GitHub says <strong>plugins for Copilot CLI</strong> are installable packages that extend Copilot CLI with reusable agents, skills, hooks, and integrations. GitHub also says a plugin can contain a <code inline="">plugin.json</code> manifest and any combination of agents, skills, hooks, and MCP server configurations. (<a href="https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-cli-plugins?utm_source=chatgpt.com" title="About plugins for GitHub Copilot CLI">GitHub Docs</a>)</p><h3>Why add it</h3><p>Plugins matter because they are a <strong>distribution and packaging mechanism</strong> for CLI extensions. They are not the same thing as a skill or hook themselves; they can package those things together. (<a href="https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-cli-plugins?utm_source=chatgpt.com" title="About plugins for GitHub Copilot CLI">GitHub Docs</a>)</p><h3>Good classroom phrasing</h3><p><strong>Plugins = installable bundles for Copilot CLI customization.</strong></p><hr><h2>10) Copilot Memory (also worth adding)</h2><p>I would also add <strong>Copilot Memory</strong>. GitHub describes it as persistent, repository-level memory that lets Copilot build knowledge of a codebase over time, reducing the need to repeatedly provide the same details and reducing regular manual maintenance of instruction files. (<a href="https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com" title="About agentic memory for GitHub Copilot">GitHub Docs</a>)</p><h3>Why add it</h3><p>Memory is important because it changes the workflow question from<br>“what instructions should I keep writing?”<br>to<br>“what should be stated explicitly versus learned and retained over time?” (<a href="https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com" title="About agentic memory for GitHub Copilot">GitHub Docs</a>)</p><h3>Important distinction</h3><p>Memory is not authored the same way as prompt files or skills. It is <strong>persistent repository knowledge</strong> Copilot develops and uses later. (<a href="https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com" title="About agentic memory for GitHub Copilot">GitHub Docs</a>)</p><h3>Good classroom phrasing</h3><p><strong>Memory = repository knowledge Copilot retains over time.</strong></p><hr><h2>11) Setup steps / environment customization (optional but useful to add)</h2><p>For cloud agent specifically, GitHub documents a way to customize Copilot’s development environment using a <strong>setup steps file</strong>. This can preinstall tools or dependencies in the ephemeral environment where Copilot cloud agent works. (<a href="https://docs.github.com/copilot/customizing-copilot/customizing-the-development-environment-for-copilot-coding-agent?utm_source=chatgpt.com" title="Customizing the development environment for ...">GitHub Docs</a>)</p><h3>Why add it</h3><p>It is not the same as instructions, skills, or hooks. It shapes the <strong>execution environment</strong> itself.</p><h3>Good classroom phrasing</h3><p><strong>Setup steps = environment preparation for cloud-agent work.</strong></p><hr><h1>Practical summary</h1><p>A simple way to teach this is:</p><ul><li><p>Use <strong>custom instructions</strong> for standing preferences.</p></li><li><p>Use <strong><code inline="">.github/copilot-instructions.md</code></strong> for repo-wide guidance.</p></li><li><p>Use <strong><code inline="">AGENTS.md</code></strong> for agent-focused, often path-sensitive instructions.</p></li><li><p>Use <strong>prompt files</strong> for reusable one-off task launches.</p></li><li><p>Use <strong>custom agents</strong> for named specialists.</p></li><li><p>Use <strong>skills</strong> for packaged expertise with resources/scripts.</p></li><li><p>Use <strong>hooks</strong> for execution-time automation and enforcement.</p></li><li><p>Use <strong>MCP</strong> for tool and system connectivity.</p></li><li><p>Use <strong>plugins</strong> to package CLI extensions.</p></li><li><p>Use <strong>memory</strong> to reduce repeated context over time. (<a href="https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com" title="Customization cheat sheet - GitHub Copilot">GitHub Docs</a>)</p></li></ul><hr><h1>Comparison Table</h1>
Item | What it is | Best use case | Scope | Persistent? | User invokes it directly? | Can include tools/scripts/resources? | Key distinction
-- | -- | -- | -- | -- | -- | -- | --
Custom instructions | Persistent guidance for Copilot behavior | Style, conventions, recurring preferences | Personal, repo, sometimes org depending on surface | Yes | Not usually; they apply automatically | Not primarily | Broad standing guidance (GitHub Docs)
.github/copilot-instructions.md | Repository-wide custom instructions file | Shared repo standards, build/test/validation expectations | Repository | Yes | No, applies automatically | No, mainly instructions | The standard repo-level guidance file (GitHub Docs)
AGENTS.md | Agent instructions file used by AI agents | Agent behavior, path-specific/local repo guidance | Directory-tree based within repo | Yes | No, used by agents | Not primarily | Nearest file in tree takes precedence (GitHub Docs)
Prompt files | Reusable prompts for specific tasks | Repeatable tasks like review, docs, README generation | Task-level | Reusable, but not always-on | Yes | Usually prompt content, not full tooling | Saved task starter, not persistent background guidance (GitHub Docs)
Custom agents | Specialized Copilot agent profiles | Planner, fixer, reviewer, domain specialist | Workflow/agent-level | Yes | Yes, by choosing/using the agent | Yes, via agent configuration and tools | Reusable specialist, not just a saved prompt (GitHub Docs)
Skills | Folders of instructions, scripts, and resources loaded when relevant | Specialized reusable capabilities | Agent task capability | Yes | Usually indirectly; loaded when relevant | Yes | Capability pack, not just instructions (GitHub Docs)
Hooks | Shell commands run at key execution points | Validation, policy enforcement, automation | Execution-time | Yes | Usually no; triggered by workflow | Yes | Controls execution flow rather than just prompting (GitHub Docs)
MCP | Standard for connecting Copilot to tools and data sources | External systems, structured tool access | Tool/context layer | Configured and reusable | Usually indirect after setup | Yes, via MCP servers | Context/tool bridge, not an instruction file (GitHub Docs)
Plugins | Installable CLI packages containing extensions | Share/distribute CLI customizations | CLI ecosystem | Yes | Installed/managed directly | Yes | Packaging/distribution layer for agents, hooks, skills, MCP configs (GitHub Docs)
Copilot Memory | Repository-level learned memory | Reduce repeated repo context over time | Repository | Yes | Usually no | Not authored as scripts/resources | Learned retained context, not a hand-written prompt asset (GitHub Docs)
Setup steps | Cloud-agent environment customization | Preinstall dependencies/tools in agent environment | Cloud-agent environment | Yes | Not usually | Yes | Changes environment setup, not agent reasoning instructions (GitHub Docs)

<hr><h1>What else should be added to the original list?</h1><p>Yes. I would add these three:</p><ol><li><p><strong>MCP</strong> — because it is central to how modern Copilot agents access tools and external systems. (<a href="https://docs.github.com/en/copilot/concepts/context/mcp?utm_source=chatgpt.com" title="About Model Context Protocol (MCP) - GitHub Copilot">GitHub Docs</a>)</p></li><li><p><strong>Copilot Memory</strong> — because it affects whether repeated repo context should live in files or be retained over time. (<a href="https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com" title="About agentic memory for GitHub Copilot">GitHub Docs</a>)</p></li><li><p><strong>Plugins</strong> — especially if you are teaching Copilot CLI, since plugins are how agents, hooks, skills, and integrations can be packaged and installed. (<a href="https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/overview?utm_source=chatgpt.com" title="Overview of customizing GitHub Copilot CLI">GitHub Docs</a>)</p></li></ol><p>A fourth optional addition is <strong>setup steps / environment customization</strong> for Copilot cloud agent, because it matters in realistic automation workflows. (<a href="https://docs.github.com/copilot/customizing-copilot/customizing-the-development-environment-for-copilot-coding-agent?utm_source=chatgpt.com" title="Customizing the development environment for ...">GitHub Docs</a>)</p><hr><h1>A concise “which one do I use?” guide</h1><p>Use:</p><ul><li><p><strong>custom instructions</strong> when the rule should always apply</p></li><li><p><strong>prompt files</strong> when you want a repeatable task template</p></li><li><p><strong><code inline="">AGENTS.md</code></strong> when you want agent-oriented repo guidance, especially path-sensitive guidance</p></li><li><p><strong>custom agents</strong> when you want named specialists</p></li><li><p><strong>skills</strong> when you want reusable expertise plus supporting assets</p></li><li><p><strong>hooks</strong> when you want execution-time checks or automation</p></li><li><p><strong>MCP</strong> when Copilot needs external tools or systems</p></li><li><p><strong>plugins</strong> when you want installable CLI bundles</p></li><li><p><strong>memory</strong> when you want Copilot to retain repository knowledge over time (<a href="https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com" title="Customization cheat sheet - GitHub Copilot">GitHub Docs</a>)</p></li></ul><hr><h1>One-sentence takeaway</h1><p>The cleanest way to teach this is:<br><strong>Instructions shape behavior, prompt files launch repeatable tasks, custom agents provide specialists, and skills/hooks/MCP/plugins extend what the agent can actually do.</strong> (<a href="https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com" title="Customization cheat sheet - GitHub Copilot">GitHub Docs</a>)</p><p>I can also turn this into a cleaner course-handout version with headings, a “common misconceptions” section, and a simplified classroom-ready table.</p></body></html>Below is a student-ready handout that distinguishes the major GitHub Copilot customization mechanisms in a way that is accurate to the current docs.

---

# Student Handout: GitHub Copilot Customization Options

## Why this topic matters

GitHub Copilot can be shaped in **multiple different ways**, but these mechanisms are not interchangeable. Some are just **persistent instructions**, some are **reusable task templates**, some are **specialized agent profiles**, and some actually **extend what Copilot can do** by adding tools, scripts, or integrations. GitHub’s own documentation separates these categories for exactly that reason. ([[GitHub Docs](https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com)][1])

A useful mental model is:

* **Instructions** tell Copilot how to behave.
* **Prompt files** help you launch repeatable tasks.
* **Agent files and custom agents** shape agentic workflows.
* **Skills, hooks, and MCP** extend what the agent can use or do.
* **Memory** reduces the need to keep repeating repository context over time. ([[GitHub Docs](https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com)][1])

---

## 1) Custom instructions

**Custom instructions** are persistent guidance you give Copilot so it responds in a preferred style or follows preferred conventions. GitHub documents both **personal custom instructions** and **repository custom instructions**, and also supports **organization custom instructions** in some GitHub.com surfaces. ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions?utm_source=chatgpt.com)][2])

### What they are for

Use them when you want Copilot to consistently follow preferences such as:

* coding style
* testing expectations
* architecture preferences
* documentation conventions
* review behavior

GitHub describes custom instructions as a way to give Copilot **persistent instructions** and customize responses according to your needs. ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions?utm_source=chatgpt.com)][2])

### Key idea

This is the broadest and simplest form of customization. It is usually the right choice when the goal is:
“Whenever Copilot works with me or this repo, keep these preferences in mind.” ([[GitHub Docs](https://docs.github.com/copilot/using-github-copilot/code-review/using-copilot-code-review?utm_source=chatgpt.com)][3])

---

## 2) `.github/copilot-instructions.md`

This is the main **repository-wide custom instructions file**. GitHub says this file gives Copilot additional context on how to understand your project and how to build, test, and validate changes. ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com)][4])

### What it is for

Use this file when you want rules that apply across the repository, such as:

* “always run unit tests before suggesting completion”
* “prefer React function components”
* “use this folder structure”
* “follow these logging conventions”

### Important distinction

This file is **not** a reusable task prompt and **not** a specialized agent profile. It is best thought of as shared repo guidance. GitHub’s docs position it under custom instructions, not under prompt files or custom agents. ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com)][4])

### Good classroom phrasing

A good explanation is:
**`.github/copilot-instructions.md` = the repo’s standing guidance for Copilot.**

---

## 3) `AGENTS.md`

`AGENTS.md` is different from normal repo custom instructions. GitHub states that **agent instructions are used by AI agents**, and you can create one or more `AGENTS.md` files anywhere in the repository. GitHub also says the **nearest `AGENTS.md` in the directory tree takes precedence**. ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com)][4])

### What it is for

Use `AGENTS.md` when you want to guide **agentic behavior**, especially in parts of the repository where the agent needs more local or path-specific direction.

Examples:

* “for files under `/infra`, always validate Terraform plan output”
* “for `/frontend`, use the design system components before making new ones”
* “for `/data-pipelines`, never change schemas without adding migration notes”

### Why it matters

This is stronger as an **agent-facing instruction surface** than a general repo note because it can be placed at different points in the directory tree and applied by proximity. ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com)][4])

### Good classroom phrasing

**`AGENTS.md` = instructions aimed at agents, often with path-sensitive precedence.**

---

## 4) Prompt files

GitHub says **prompt files** are reusable prompt examples for common development tasks. They are for tasks you **invoke when needed**, rather than always-on behavior. GitHub also notes that prompt files are in **public preview** and available in **VS Code, Visual Studio, and JetBrains IDEs**. ([[GitHub Docs](https://docs.github.com/en/copilot/tutorials/customization-library/prompt-files?utm_source=chatgpt.com)][5])

### What they are for

Use a prompt file when you want a repeatable launch point for a specific task, such as:

* review code
* create a README
* generate onboarding material
* document an API
* create a plan for a feature

### Important distinction

GitHub explicitly contrasts prompt files with custom instructions:

* **custom instructions** = ongoing guidance
* **prompt files** = reusable prompts for specific tasks invoked when needed ([[GitHub Docs](https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions/your-first-custom-instructions?utm_source=chatgpt.com)][6])

### Good classroom phrasing

**Prompt files = saved task starters.**

---

## 5) Custom agents

GitHub defines **custom agents** as specialized versions of Copilot that you tailor to unique workflows, coding conventions, and use cases. GitHub also says they maintain their configuration throughout the workflow and can include descriptions, tools, and prompts. ([[GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-custom-agents?utm_source=chatgpt.com)][7])

### What they are for

Use a custom agent when you want a named specialist, such as:

* implementation planner
* bug-fix teammate
* docs maintainer
* migration specialist
* architecture reviewer

### Important distinction

A custom agent is broader than a prompt file. A prompt file is a reusable request; a custom agent is a reusable **specialist persona/configuration** for agentic work. GitHub’s docs explicitly distinguish custom agents from both custom instructions and prompt files. ([[GitHub Docs](https://docs.github.com/en/copilot/tutorials/customization-library/custom-agents/your-first-custom-agent?utm_source=chatgpt.com)][8])

### Support note

GitHub’s reference says custom agents are in **public preview** for some environments including JetBrains IDEs, Eclipse, and Xcode. ([[GitHub Docs](https://docs.github.com/en/copilot/reference/custom-agents-configuration?utm_source=chatgpt.com)][9])

### Good classroom phrasing

**Custom agents = reusable specialists.**

---

## 6) Skills

GitHub defines **agent skills** as folders of instructions, scripts, and resources that Copilot can load when relevant to improve performance on specialized tasks. GitHub also says skills work with **Copilot cloud agent**, the **GitHub Copilot CLI**, and **agent mode in VS Code**. ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills?utm_source=chatgpt.com)][10])

### What they are for

Use a skill when you want to package know-how plus supporting assets for a type of task.

A skill may include:

* a `SKILL.md`
* supporting markdown
* scripts
* task-specific resources

GitHub says you create a skill by writing a `SKILL.md` file and optionally additional referenced resources. ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills?utm_source=chatgpt.com)][10])

### Important distinction

A skill is not just “instructions.” It can bundle **instructions + resources + automation helpers**. GitHub even has docs specifically comparing **skills versus custom instructions**. ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills?utm_source=chatgpt.com)][10])

### Good classroom phrasing

**Skills = reusable task capability packs.**

---

## 7) Hooks

GitHub says **hooks** let you extend and customize Copilot agent behavior by executing custom shell commands at key points during agent execution. ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/use-hooks?utm_source=chatgpt.com)][11])

### What they are for

Use hooks when you want predictable automation around agent execution, such as:

* run a validator before or after work
* enforce policy checks
* log events
* trigger external tooling
* sanitize or verify output

### Important distinction

Hooks do not mainly tell Copilot “how to think.” They let you influence **execution flow** using commands and scripts. GitHub’s hook reference also covers input/output formats and patterns for security enforcement and external integrations. ([[GitHub Docs](https://docs.github.com/en/copilot/reference/hooks-configuration?utm_source=chatgpt.com)][12])

### Good classroom phrasing

**Hooks = execution-time automation around the agent.**

---

## 8) MCP (Model Context Protocol)

MCP is not just another instruction mechanism. GitHub describes MCP as an open standard that defines how applications share context with LLMs, and GitHub Copilot uses MCP to connect to tools and services. GitHub says Copilot CLI supports **local and remote MCP servers**, and Copilot cloud agent supports **repository-level MCP servers**. ([[GitHub Docs](https://docs.github.com/en/copilot/concepts/context/mcp?utm_source=chatgpt.com)][13])

### What it is for

Use MCP when you want Copilot to access external tools or systems, such as:

* GitHub data
* browser automation
* documentation sources
* issue trackers
* internal systems

GitHub also notes the **GitHub MCP server is built into Copilot CLI** and available without extra configuration. ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers?utm_source=chatgpt.com)][14])

### Important distinction

MCP extends **tool access and context plumbing**, not just instructions. It is part of the agent’s tool ecosystem. ([[GitHub Docs](https://docs.github.com/en/copilot/concepts/context/mcp?utm_source=chatgpt.com)][13])

### Good classroom phrasing

**MCP = the bridge that gives Copilot structured access to outside tools and context.**

---

## 9) Plugins (CLI-specific, but worth adding)

Yes — this is something I would add to the list. GitHub says **plugins for Copilot CLI** are installable packages that extend Copilot CLI with reusable agents, skills, hooks, and integrations. GitHub also says a plugin can contain a `plugin.json` manifest and any combination of agents, skills, hooks, and MCP server configurations. ([[GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-cli-plugins?utm_source=chatgpt.com)][15])

### Why add it

Plugins matter because they are a **distribution and packaging mechanism** for CLI extensions. They are not the same thing as a skill or hook themselves; they can package those things together. ([[GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-cli-plugins?utm_source=chatgpt.com)][15])

### Good classroom phrasing

**Plugins = installable bundles for Copilot CLI customization.**

---

## 10) Copilot Memory (also worth adding)

I would also add **Copilot Memory**. GitHub describes it as persistent, repository-level memory that lets Copilot build knowledge of a codebase over time, reducing the need to repeatedly provide the same details and reducing regular manual maintenance of instruction files. ([[GitHub Docs](https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com)][16])

### Why add it

Memory is important because it changes the workflow question from
“what instructions should I keep writing?”
to
“what should be stated explicitly versus learned and retained over time?” ([[GitHub Docs](https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com)][16])

### Important distinction

Memory is not authored the same way as prompt files or skills. It is **persistent repository knowledge** Copilot develops and uses later. ([[GitHub Docs](https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com)][16])

### Good classroom phrasing

**Memory = repository knowledge Copilot retains over time.**

---

## 11) Setup steps / environment customization (optional but useful to add)

For cloud agent specifically, GitHub documents a way to customize Copilot’s development environment using a **setup steps file**. This can preinstall tools or dependencies in the ephemeral environment where Copilot cloud agent works. ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/customizing-the-development-environment-for-copilot-coding-agent?utm_source=chatgpt.com)][17])

### Why add it

It is not the same as instructions, skills, or hooks. It shapes the **execution environment** itself.

### Good classroom phrasing

**Setup steps = environment preparation for cloud-agent work.**

---

# Practical summary

A simple way to teach this is:

* Use **custom instructions** for standing preferences.
* Use **`.github/copilot-instructions.md`** for repo-wide guidance.
* Use **`AGENTS.md`** for agent-focused, often path-sensitive instructions.
* Use **prompt files** for reusable one-off task launches.
* Use **custom agents** for named specialists.
* Use **skills** for packaged expertise with resources/scripts.
* Use **hooks** for execution-time automation and enforcement.
* Use **MCP** for tool and system connectivity.
* Use **plugins** to package CLI extensions.
* Use **memory** to reduce repeated context over time. ([[GitHub Docs](https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com)][1])

---

# Comparison Table

| Item                              | What it is                                                           | Best use case                                             | Scope                                              | Persistent?                 | User invokes it directly?                | Can include tools/scripts/resources?     | Key distinction                                                                         |
| --------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- | -------------------------------------------------- | --------------------------- | ---------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------- |
| Custom instructions               | Persistent guidance for Copilot behavior                             | Style, conventions, recurring preferences                 | Personal, repo, sometimes org depending on surface | Yes                         | Not usually; they apply automatically    | Not primarily                            | Broad standing guidance ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions?utm_source=chatgpt.com)][2])                                              |
| `.github/copilot-instructions.md` | Repository-wide custom instructions file                             | Shared repo standards, build/test/validation expectations | Repository                                         | Yes                         | No, applies automatically                | No, mainly instructions                  | The standard repo-level guidance file ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com)][4])                                |
| `AGENTS.md`                       | Agent instructions file used by AI agents                            | Agent behavior, path-specific/local repo guidance         | Directory-tree based within repo                   | Yes                         | No, used by agents                       | Not primarily                            | Nearest file in tree takes precedence ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com)][4])                                |
| Prompt files                      | Reusable prompts for specific tasks                                  | Repeatable tasks like review, docs, README generation     | Task-level                                         | Reusable, but not always-on | Yes                                      | Usually prompt content, not full tooling | Saved task starter, not persistent background guidance ([[GitHub Docs](https://docs.github.com/en/copilot/tutorials/customization-library/prompt-files?utm_source=chatgpt.com)][5])               |
| Custom agents                     | Specialized Copilot agent profiles                                   | Planner, fixer, reviewer, domain specialist               | Workflow/agent-level                               | Yes                         | Yes, by choosing/using the agent         | Yes, via agent configuration and tools   | Reusable specialist, not just a saved prompt ([[GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-custom-agents?utm_source=chatgpt.com)][7])                         |
| Skills                            | Folders of instructions, scripts, and resources loaded when relevant | Specialized reusable capabilities                         | Agent task capability                              | Yes                         | Usually indirectly; loaded when relevant | Yes                                      | Capability pack, not just instructions ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills?utm_source=chatgpt.com)][10])                              |
| Hooks                             | Shell commands run at key execution points                           | Validation, policy enforcement, automation                | Execution-time                                     | Yes                         | Usually no; triggered by workflow        | Yes                                      | Controls execution flow rather than just prompting ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/use-hooks?utm_source=chatgpt.com)][11])                  |
| MCP                               | Standard for connecting Copilot to tools and data sources            | External systems, structured tool access                  | Tool/context layer                                 | Configured and reusable     | Usually indirect after setup             | Yes, via MCP servers                     | Context/tool bridge, not an instruction file ([[GitHub Docs](https://docs.github.com/en/copilot/concepts/context/mcp?utm_source=chatgpt.com)][13])                        |
| Plugins                           | Installable CLI packages containing extensions                       | Share/distribute CLI customizations                       | CLI ecosystem                                      | Yes                         | Installed/managed directly               | Yes                                      | Packaging/distribution layer for agents, hooks, skills, MCP configs ([[GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-cli-plugins?utm_source=chatgpt.com)][15]) |
| Copilot Memory                    | Repository-level learned memory                                      | Reduce repeated repo context over time                    | Repository                                         | Yes                         | Usually no                               | Not authored as scripts/resources        | Learned retained context, not a hand-written prompt asset ([[GitHub Docs](https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com)][16])           |
| Setup steps                       | Cloud-agent environment customization                                | Preinstall dependencies/tools in agent environment        | Cloud-agent environment                            | Yes                         | Not usually                              | Yes                                      | Changes environment setup, not agent reasoning instructions ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/customizing-the-development-environment-for-copilot-coding-agent?utm_source=chatgpt.com)][17])         |

---

# What else should be added to the original list?

Yes. I would add these three:

1. **MCP** — because it is central to how modern Copilot agents access tools and external systems. ([[GitHub Docs](https://docs.github.com/en/copilot/concepts/context/mcp?utm_source=chatgpt.com)][13])
2. **Copilot Memory** — because it affects whether repeated repo context should live in files or be retained over time. ([[GitHub Docs](https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com)][16])
3. **Plugins** — especially if you are teaching Copilot CLI, since plugins are how agents, hooks, skills, and integrations can be packaged and installed. ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/overview?utm_source=chatgpt.com)][18])

A fourth optional addition is **setup steps / environment customization** for Copilot cloud agent, because it matters in realistic automation workflows. ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/customizing-the-development-environment-for-copilot-coding-agent?utm_source=chatgpt.com)][17])

---

# A concise “which one do I use?” guide

Use:

* **custom instructions** when the rule should always apply
* **prompt files** when you want a repeatable task template
* **`AGENTS.md`** when you want agent-oriented repo guidance, especially path-sensitive guidance
* **custom agents** when you want named specialists
* **skills** when you want reusable expertise plus supporting assets
* **hooks** when you want execution-time checks or automation
* **MCP** when Copilot needs external tools or systems
* **plugins** when you want installable CLI bundles
* **memory** when you want Copilot to retain repository knowledge over time ([[GitHub Docs](https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com)][1])

---

# One-sentence takeaway

The cleanest way to teach this is:
**Instructions shape behavior, prompt files launch repeatable tasks, custom agents provide specialists, and skills/hooks/MCP/plugins extend what the agent can actually do.** ([[GitHub Docs](https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com)][1])

I can also turn this into a cleaner course-handout version with headings, a “common misconceptions” section, and a simplified classroom-ready table.

[1]: https://docs.github.com/en/copilot/reference/customization-cheat-sheet?utm_source=chatgpt.com "Customization cheat sheet - GitHub Copilot"
[2]: https://docs.github.com/en/copilot/how-tos/configure-custom-instructions?utm_source=chatgpt.com "Configure custom instructions for GitHub Copilot"
[3]: https://docs.github.com/copilot/using-github-copilot/code-review/using-copilot-code-review?utm_source=chatgpt.com "Using GitHub Copilot code review"
[4]: https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot?utm_source=chatgpt.com "Adding repository custom instructions for GitHub Copilot"
[5]: https://docs.github.com/en/copilot/tutorials/customization-library/prompt-files?utm_source=chatgpt.com "Prompt files"
[6]: https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions/your-first-custom-instructions?utm_source=chatgpt.com "Your first custom instructions"
[7]: https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-custom-agents?utm_source=chatgpt.com "About custom agents"
[8]: https://docs.github.com/en/copilot/tutorials/customization-library/custom-agents/your-first-custom-agent?utm_source=chatgpt.com "Your first custom agent"
[9]: https://docs.github.com/en/copilot/reference/custom-agents-configuration?utm_source=chatgpt.com "Custom agents configuration"
[10]: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills?utm_source=chatgpt.com "Creating agent skills for GitHub Copilot"
[11]: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/use-hooks?utm_source=chatgpt.com "Using hooks with GitHub Copilot agents"
[12]: https://docs.github.com/en/copilot/reference/hooks-configuration?utm_source=chatgpt.com "Hooks configuration"
[13]: https://docs.github.com/en/copilot/concepts/context/mcp?utm_source=chatgpt.com "About Model Context Protocol (MCP) - GitHub Copilot"
[14]: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers?utm_source=chatgpt.com "Adding MCP servers for GitHub Copilot CLI"
[15]: https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-cli-plugins?utm_source=chatgpt.com "About plugins for GitHub Copilot CLI"
[16]: https://docs.github.com/copilot/concepts/agents/copilot-memory?utm_source=chatgpt.com "About agentic memory for GitHub Copilot"
[17]: https://docs.github.com/copilot/customizing-copilot/customizing-the-development-environment-for-copilot-coding-agent?utm_source=chatgpt.com "Customizing the development environment for ..."
[18]: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/overview?utm_source=chatgpt.com "Overview of customizing GitHub Copilot CLI"