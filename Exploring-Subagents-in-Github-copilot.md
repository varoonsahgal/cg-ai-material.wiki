<html><head></head><body><h1>Hands-On Lab</h1><h1>Understanding Subagents in GitHub Copilot (VS Code)</h1><p>This lab explains how <strong>subagents work in GitHub Copilot in Visual Studio Code</strong> and gives you hands-on exercises to observe real behavior.</p><p>You will learn:</p><ul><li><p>what subagents are</p></li><li><p>why they exist</p></li><li><p>how they differ from normal chat interactions</p></li><li><p>how they support <strong>parallel reasoning</strong></p></li><li><p>how they help manage <strong>context windows and token usage</strong></p></li></ul><hr><h1>What Is a Subagent?</h1><p>A <strong>subagent</strong> is a temporary AI worker that a main agent spawns to handle a specific subtask.</p><p>Conceptually:</p><pre><code class="language-text">Main Agent
   |
   |-- Subagent: security review
   |-- Subagent: performance review
   |-- Subagent: accessibility review
</code></pre><p>Each subagent:</p><ul><li><p>runs in a <strong>separate model invocation</strong></p></li><li><p>has its own <strong>context window</strong></p></li><li><p>returns its findings to the main agent</p></li></ul><p>VS Code documentation explicitly states that subagents run in their own or isolated context window and do not add noise to the main conversation.</p><hr><h1>Why Subagents Exist</h1><p>Large tasks often involve <strong>multiple independent analyses</strong>.</p><p>Example:</p><pre><code class="language-text">Analyze this repository for:
- security issues
- performance problems
- accessibility violations
</code></pre><p>If one agent tries to do everything in one reasoning chain:</p><ul><li><p>the context window grows</p></li><li><p>reasoning becomes tangled</p></li><li><p>results become harder to structure</p></li></ul><p>Subagents let Copilot <strong>divide the work into focused tasks</strong> and then combine the results.</p><hr><h1>Independent Context Windows</h1><p>Each subagent receives its own prompt and context.</p><p>Example:</p><h3>Main Agent Context</h3><pre><code class="language-text">User prompt
Planning instructions
</code></pre><h3>Security Subagent Context</h3><pre><code class="language-text">User request
Security analysis instructions
Relevant files
</code></pre><h3>Performance Subagent Context</h3><pre><code class="language-text">User request
Performance analysis instructions
Relevant files
</code></pre><p>This isolation is one of the biggest advantages of subagents. Microsoft’s documentation says subagents operate in their own dedicated context window rather than expanding the main agent’s context window.</p><hr><h1>Parallel Execution</h1><p>Subagents can run <strong>in parallel</strong>.</p><p>Conceptually:</p><pre><code class="language-text">Main Agent
     |
     |--- Subagent A (security)
     |--- Subagent B (performance)
     |--- Subagent C (accessibility)
</code></pre><p>The main agent can delegate multiple analyses at once, wait for them all to finish, and then combine the results into one response. VS Code documentation describes parallel subagent execution for multi-part tasks.</p><hr><h1>Why Parallelization Matters</h1><p>Parallelization gives you three major benefits.</p><h3>Faster analysis</h3><p>Multiple tasks can complete at the same time instead of one after another.</p><h3>Better reasoning</h3><p>Each subagent stays focused on one concern.</p><h3>Better context control</h3><p>Instead of one large prompt, Copilot can use several smaller, isolated prompts.</p><hr><h1>Subagents vs Custom Agents</h1><p>These concepts are related, but they are not the same thing.</p>
Concept | Meaning
-- | --
Custom agent | A defined role such as Planner, Architect, or Coder
Subagent | A temporary delegated execution handling a subtask
Orchestrator | The agent coordinating the workflow

<p>A custom agent is the reusable definition. A subagent is the actual delegated run. VS Code’s agent docs distinguish agent definitions from delegated subagent execution.</p><hr><h1>Real-World Use Cases</h1><p>Subagents are especially useful for:</p><h3>Codebase analysis</h3><pre><code class="language-text">security review
performance review
dependency audit
</code></pre><h3>Documentation generation</h3><pre><code class="language-text">API documentation
architecture overview
deployment guide
</code></pre><h3>Refactoring analysis</h3><pre><code class="language-text">test coverage
dead code
dependency risks
</code></pre><p>These work well because each area can be analyzed independently and then summarized together.</p><hr><h1>Hands-On Exercises</h1><h2>Exercise 1 — Triggering Parallel Subagents</h2><p>Open Copilot Chat in <strong>Agent mode</strong>.</p><p>Use this prompt:</p><pre><code class="language-text">Analyze this project using three parallel subagents:

1. Security risks
2. Performance bottlenecks
3. Code maintainability

Return a summarized report.
</code></pre><p>Observe:</p><ul><li><p>how Copilot divides the analysis</p></li><li><p>whether results are grouped by category</p></li><li><p>whether the final answer feels like a combined report rather than one long stream of reasoning</p></li></ul><p>Discussion questions:</p><ul><li><p>Did Copilot treat each analysis independently?</p></li><li><p>Did the results appear aggregated afterward?</p></li><li><p>Did the final structure feel cleaner than a normal one-pass answer?</p></li></ul><hr><h2>Exercise 2 — Sequential vs Parallel Reasoning</h2><p>Run these two prompts separately.</p><h3>Prompt A</h3><pre><code class="language-text">Analyze this repository for security issues.
Then analyze it for performance issues.
Then analyze maintainability problems.
</code></pre><h3>Prompt B</h3><pre><code class="language-text">Run three parallel subagents analyzing:

security
performance
maintainability
</code></pre><p>Compare the outputs for:</p><ul><li><p>response structure</p></li><li><p>reasoning clarity</p></li><li><p>output organization</p></li><li><p>how much the sections feel blended versus separated</p></li></ul><p>Discussion question:</p><ul><li><p>Which prompt produced a clearer and more structured report?</p></li></ul><p>Expected insight:</p><p>Prompt A often produces a more linear, single-threaded answer. Prompt B often produces cleaner separation between categories because each analysis can be handled independently before aggregation.</p><hr><h2>Exercise 3 — Forcing Structured Delegation</h2><p>Use this prompt:</p><pre><code class="language-text">Break this task into subagents:

- repository architecture analysis
- dependency risk review
- test coverage analysis

Return a combined report.
</code></pre><p>Observe whether Copilot:</p><ul><li><p>explicitly mentions subagents or separate analysis steps</p></li><li><p>organizes the response by category</p></li><li><p>summarizes findings at the end</p></li><li><p>produces a more methodical structure than a generic “analyze this repo” prompt</p></li></ul><p>Discussion questions:</p><ul><li><p>Did the response look like delegated work?</p></li><li><p>Did the categories remain distinct?</p></li><li><p>Was the final synthesis useful?</p></li></ul><hr><h2>Exercise 4 — Context Window Experiment</h2><p>Run this prompt first:</p><pre><code class="language-text">Analyze the repository for:
security
performance
accessibility
architecture
documentation
test coverage
dependency risks
</code></pre><p>Then run this prompt:</p><pre><code class="language-text">Run separate subagents analyzing each of these areas independently.
Return a combined summary.
</code></pre><p>Compare the two outputs.</p><p>Discussion points:</p><ul><li><p>Which result was more structured?</p></li><li><p>Which was easier to read?</p></li><li><p>Which felt more thorough?</p></li><li><p>Which one looked more like a synthesized report from multiple focused analyses?</p></li></ul><p>Expected insight:</p><p>The single large prompt may feel broader but less organized. The delegated version often produces clearer sections and better separation of concerns because the work is split across isolated reasoning contexts.</p><hr><h1>Key Takeaways</h1><h3>1. Subagents break large problems into smaller reasoning tasks.</h3><h3>2. Each subagent runs with its <strong>own context window</strong>.</h3><h3>3. The main agent waits for subagent results before continuing.</h3><h3>4. Subagents can run <strong>in parallel</strong>, which can improve speed and structure.</h3><h3>5. Parallel reasoning often produces <strong>clearer, more organized outputs</strong>.</h3><h3>6. Subagents are <strong>temporary executions</strong>, not permanent roles.</h3><h3>7. Custom agents define roles; subagents perform delegated work.</h3><h3>8. Subagents help control <strong>context size and token usage</strong>.</h3><h3>9. Orchestrator agents coordinate subagent workflows.</h3><h3>10. Prompt structure affects reasoning architecture: one long prompt encourages one long reasoning chain, while delegated prompts encourage more modular analysis.</h3><p>If you want, I can turn this into a more polished student-ready handout with callout boxes and a cleaner training-material style.</p></body></html>