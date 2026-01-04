<html><head></head><body><p>Below is the exact, end-to-end answer: <strong>how Copilot discovers MCP servers, what “registration” really means, and how to validate it beyond guesswork</strong>.</p><p><img src="https://code.visualstudio.com/assets/docs/copilot/mcp-servers/mcp-server-config-lenses.png" alt="Image"></p><p><img src="https://miro.medium.com/1%2AqvyGqGiaskueKIUhtxLaRw.png" alt="Image"></p><p><img src="https://code.visualstudio.com/assets/docs/copilot/mcp-servers/chat-agent-mode-tool-invocation.png" alt="Image"></p><hr><h2>Short Answer (Mental Model)</h2><p><strong>Copilot does not “register” MCP servers dynamically.</strong><br>VS Code <strong>loads them at workspace startup</strong> by reading <code inline="">.mcp.json</code>.</p><p>If VS Code can launch the process <strong>and</strong> parse its capability schema, the server is considered <em>registered</em>.</p><hr><h2>What “Registering an MCP Server” Actually Means</h2><p>There are <strong>three distinct layers</strong> involved:</p><pre><code>.mcp.json
   ↓
VS Code MCP Runtime
   ↓
Copilot Agent Tool Registry
</code></pre><p>Copilot itself never scans your filesystem.</p><p>Instead:</p><ol><li><p><strong>VS Code</strong> reads <code inline="">.mcp.json</code></p></li><li><p>VS Code <strong>starts the MCP server process</strong></p></li><li><p>VS Code <strong>reads the server’s declared capabilities</strong></p></li><li><p>Those capabilities become <strong>tools available to the agent</strong></p></li></ol><hr><h2>Step 1: How Copilot Knows an MCP Server Exists</h2><h3>The Only Mechanism: <code inline="">.mcp.json</code></h3><p>Copilot looks <strong>indirectly</strong> via VS Code at:</p><pre><code class="language-json">{
  "servers": {
    "service-db": {
      "command": "node",
      "args": ["mcp-server/server.js"]
    }
  }
}
</code></pre><p>Key rules (these matter):</p>
Rule | Why
-- | --
File must be named .mcp.json | Hard-coded
Must be in workspace root | No recursion
Paths are workspace-relative | No cwd guessing
Server starts on VS Code launch | No hot reload

<blockquote><p><strong>Rule:</strong> MCP servers must print <em>only</em> protocol JSON.</p></blockquote><hr><h2>Step 5: How This Ties Back to Your Labs (Important)</h2><p>This explains <em>why</em> your prereq lab was necessary:</p><ul><li><p>Node verified</p></li><li><p>ES modules configured</p></li><li><p>Clean stdout enforced</p></li><li><p>Agent Mode confirmed</p></li></ul><p>Without that:</p><ul><li><p>MCP looks flaky</p></li><li><p>But the issue is always <strong>registration mechanics</strong></p></li></ul><hr><h2>One-Sentence Summary (Slide-Ready)</h2><p><strong>Copilot doesn’t discover MCP servers dynamically — VS Code loads them from <code inline="">.mcp.json</code> at startup, parses their declared capabilities, and exposes those as agent tools. Validation means confirming the process runs, the schema parses, and the agent can actually invoke the tool.</strong></p><p>If you want next:</p><ul><li><p>a <strong>registration checklist</strong></p></li><li><p>a <strong>broken MCP lab</strong> (on purpose)</p></li><li><p>or a <strong>Plan-vs-Agent validation exercise</strong></p></li></ul><p>that fits perfectly after this topic.</p></body></html>