<html><head></head><body><p>Custom agents exist in <strong>two different execution environments</strong> in the GitHub Copilot ecosystem:</p><ol><li><p><strong>Repository-based agents used locally in VS Code / Copilot Chat</strong></p></li><li><p><strong>GitHub.com Copilot agents (cloud-executed agents)</strong></p></li></ol><p>They look similar because both use <strong><code inline="">.agent.md</code> files and YAML frontmatter</strong>, but they behave very differently in <strong>where they run, what they can access, and how they are triggered</strong>.</p><hr><h1>Custom Agents: Local (VS Code) vs GitHub.com (Cloud)</h1>
Aspect | Local Custom Agent (VS Code) | GitHub.com Custom Agent
-- | -- | --
Where it runs | Inside the IDE (VS Code Copilot Chat) | In GitHub’s cloud environment
Primary use | Interactive development workflows | Automation tied to GitHub workflows
Trigger | User invokes agent in chat | Triggered via issues, PRs, or coding agent
File location | Usually .github/agents/*.agent.md or repo root | Same repo location
Execution context | Your local workspace | GitHub cloud workspace
Tool access | Local tools, editor APIs, terminal | GitHub APIs, repo actions, coding agent
User interaction | Conversational and iterative | Asynchronous automation
Typical output | Plans, code edits, explanations | PRs, commits, issue responses

<hr><h1>The Most Important Insight</h1><p>These two systems complement each other:</p><p><strong>Local Agents</strong></p><pre><code>Design
Plan
Prototype
Implement
</code></pre><p><strong>GitHub Cloud Agents</strong></p><pre><code>Automate
Fix
Refactor
Submit PRs
</code></pre><p>Together they enable a <strong>hybrid AI development workflow</strong>.</p><pre><code>Local AI team → design solution
Cloud AI agent → implement via PR
</code></pre><p>This is increasingly how Copilot workflows are being structured in 2026.</p></body></html>