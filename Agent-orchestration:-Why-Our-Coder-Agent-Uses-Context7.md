# Why Our Coder Agent Uses Context7

During the agent orchestration lab you may have noticed something unusual in the **Coder agent definition**.

It includes the rule:

```
ALWAYS use #context7 MCP Server to read relevant documentation.
Never assume you know the answer because libraries and frameworks change frequently.
```

This rule exists for a very important reason: **LLMs are often out of date.**

This handout explains:

1. Why AI coding models can produce outdated code
2. What **Context7** is
3. What the **Model Context Protocol (MCP)** does
4. Whether using tools like Context7 is considered a best practice

---

# The Problem: AI Models Are Trained on Static Data

Large language models like the ones used in **GitHub Copilot** are trained on large datasets of code and documentation.

However, those datasets represent a **snapshot in time**.

That means the model may not know about:

* new library versions
* changed APIs
* deprecated functions
* new framework conventions

For example, a model might generate code using an API that was **valid two years ago but no longer exists today**.

This is why developers sometimes see:

* outdated imports
* incorrect library usage
* hallucinated APIs

Without external information, the model can only rely on what it learned during training.

---

# The Solution: External Documentation Tools

Modern AI development environments solve this problem by allowing models to access **external tools and documentation sources at runtime**.

Instead of relying only on training data, the model can retrieve **live documentation** before writing code.

This is where **Context7** comes in.

---

# What Is Context7?

Context7 is a documentation retrieval tool designed specifically for coding agents.

It provides:

* up-to-date library documentation
* version-specific API references
* real code examples from official docs

When an agent calls Context7, the documentation is inserted into the model’s context window before the model generates code.

The workflow looks like this:

```
Developer request
      ↓
Coder agent
      ↓
Context7 retrieves documentation
      ↓
Documentation added to model context
      ↓
Model writes code using current information
```

This greatly reduces the chances of:

* outdated APIs
* incorrect usage patterns
* hallucinated functions

---

# How Context7 Works: The Model Context Protocol (MCP)

Context7 is not directly built into the AI model.

Instead, it runs as an **MCP server**.

MCP stands for **Model Context Protocol**.

The Model Context Protocol is an open standard that allows AI systems to interact with external tools and data sources.

Examples of MCP tools include:

* documentation providers (Context7)
* databases
* APIs
* file systems
* internal company tools

The architecture typically looks like this:

```
LLM
 ↓
MCP Client (Copilot)
 ↓
MCP Server (Context7)
 ↓
Live documentation
```

This allows AI agents to access **information that did not exist during model training**.

---

# Is Using Context7 a Best Practice?

Using documentation tools like Context7 is becoming increasingly common in **agentic development workflows**.

Many teams now consider it a **recommended practice** because it improves code accuracy.

Benefits include:

### More accurate code

Agents reference real documentation rather than relying on memory.

### Fewer hallucinations

The model is less likely to invent APIs.

### Version-aware answers

The model can retrieve documentation for specific library versions.

### Less prompt engineering

Developers do not need to manually paste documentation into prompts.

---

# Important: MCP Servers Must Be Trusted

Although MCP servers are powerful, they also introduce potential risks.

Because MCP servers run code and access external systems, a malicious or poorly designed server could:

* expose sensitive data
* run unsafe commands
* inject misleading instructions

For this reason, development tools typically recommend:

**Only connect MCP servers from trusted sources.**

Just like installing software packages, MCP servers should be treated as part of your **development infrastructure**.

---

# The Emerging Pattern for AI Coding Systems

Modern agent-based development systems often combine several types of context.

```
Agent
 ↓
Repository context
(read files, search code)

 ↓
Documentation tools
(Context7)

 ↓
External systems
(APIs, databases, internal tools)
```

This allows the model to combine:

* reasoning ability
* live documentation
* project context
* external data

Instead of relying only on its training data.

---

# Key Takeaway

Tools like Context7 represent an important shift in how AI coding assistants work.

Rather than treating the model as a **complete source of knowledge**, modern systems treat it as a **reasoning engine that retrieves the information it needs**.

This combination of:

```
LLM reasoning
+ external documentation
+ repository context
+ tools
```

is a core principle of **agentic software development**.

---

# Reflection Questions

1. Why might relying only on an AI model’s training data lead to incorrect code?

2. How does Context7 improve the reliability of AI-generated code?

3. What role does MCP play in connecting AI models to external tools?

4. Why should developers only use MCP servers from trusted sources?

5. How might companies build their own MCP servers for internal tools or documentation?

---

If you'd like, I can also give you a **second short handout that visually explains MCP with diagrams** — that tends to help students grasp it much faster than text alone.
