<html><head></head><body>

<img width="490" height="778" alt="Screenshot 2026-01-04 at 4 18 09 PM" src="https://github.com/user-attachments/assets/d2c445b2-e689-433a-9cc7-52c5651d06f2" />

![alt](url)

<hr><h2>What “Plan” Is (Conceptually)</h2>

<p>When you select Plan in Copilot Agent Mode, you’re asking:

“Show me what you intend to do before you do it.”

That is identical in spirit to terraform plan.
</p>

<p><strong>Plan</strong> is an <strong>agent execution phase</strong>, not a different model and not a different Copilot product.</p><p>When you select <strong>Plan</strong>, you are telling the agent:</p><blockquote><p>“Before you do <em>anything</em> — think out loud about the steps, tools, and files you will touch.”</p></blockquote><p>It is a <strong>deliberate, visible planning step</strong> that happens <em>before</em>:</p><ul><li><p>editing files</p></li><li><p>running commands</p></li><li><p>invoking MCP tools</p></li><li><p>chaining actions</p></li></ul><hr><h2>Why This Was Added (Why It’s New)</h2><p>Historically, Copilot would:</p><ul><li><p>immediately start editing files</p></li><li><p>immediately call tools</p></li><li><p>sometimes surprise users with side effects</p></li></ul><p><strong>Plan mode exists to:</strong></p><ul><li><p>reduce surprise</p></li><li><p>increase trust</p></li><li><p>make agent behavior auditable</p></li><li><p>support regulated / enterprise workflows</p></li></ul><p>This aligns <em>perfectly</em> with MCP’s philosophy:</p><blockquote><p><strong>Separate reasoning from execution.</strong></p></blockquote><hr><h2>What Plan Actually Produces</h2><p>When you prompt in <strong>Plan</strong> mode, the agent returns:</p><ul><li><p>A <strong>step-by-step plan</strong></p></li><li><p>Which <strong>tools</strong> it intends to use (fetch, MCP, edit, runCommands)</p></li><li><p>Which <strong>files</strong> it will read or write</p></li><li><p>Where <strong>human approval</strong> might be needed</p></li></ul><p>Example output shape:</p><pre><code>Plan:
1. Query the MCP service-db server for production services
2. Parse returned rows
3. Identify high-criticality services
4. Generate a summary report
</code></pre><p><strong>Nothing executes yet.</strong></p><hr><h2>How Plan Differs from Ask and Edit</h2>
Mode | What Happens
-- | --
Ask | Answer-only, no actions
Plan | Explain intended actions (dry run)
Edit | Actually modify files
Agent (default) | Decide + act autonomously

<p>This is why <strong>Plan mode exists</strong> — governance.</p><hr><h2>Is This Replacing Anything?</h2><p>No — it complements:</p><ul><li><p>Agent Mode</p></li><li><p>Custom Agents</p></li><li><p>MCP tools</p></li></ul><p>Think of it as:</p><blockquote><p><strong>Agent Mode with a clutch pedal.</strong></p></blockquote><hr><h2>One-Line Answer</h2><p><strong>Plan is a new, explicit “think-first” phase that shows what the agent <em>will</em> do before it actually does anything — critical for MCP-driven, enterprise-safe agent workflows.</strong></p></body></html>