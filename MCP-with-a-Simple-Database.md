<html><head></head><body>
<hr><h1>Hands-On Lab: MCP with a Simple Database (SQLite)</h1><h2>Lab Goal</h2><p>Use <strong>Model Context Protocol (MCP)</strong> to connect GitHub Copilot to a <strong>real external data source</strong> (SQLite), then use Copilot to:</p><ul><li><p>Query structured data</p></li><li><p>Interpret raw results</p></li><li><p>Generate summaries or recommendations</p></li><li><p>Chain multiple steps together using <strong>Agent Mode</strong></p></li></ul><p>This lab demonstrates how MCP grounds Copilot in <strong>real, queryable data</strong> instead of assumptions.</p><hr><h2>Scenario</h2><p>You work on a system with multiple services deployed across environments.<br>Service ownership and deployment context live in a database — <strong>not in the code</strong>.</p><p>Copilot does not know this information.</p><p>You will:</p><ul><li><p>Create a SQLite database</p></li><li><p>Expose it via an MCP server</p></li><li><p>Let Copilot query it</p></li><li><p>Use the results to generate insights</p></li></ul><hr><h2>Architecture</h2><pre><code>Copilot (VS Code)
   ↓
MCP Server (Node.js)
   ↓
SQLite Database (file-based)
</code></pre><hr><h2>Prerequisites</h2><ul><li><p>Node.js <strong>18+</strong></p></li><li><p>VS Code</p></li><li><p>GitHub Copilot enabled</p></li><li><p>Copilot <strong>Agent Mode</strong></p></li><li><p>No system database installation required</p></li></ul><hr><h2>Step 1: Install SQLite (Zero Setup via npm)</h2><p>SQLite will run <strong>inside Node.js</strong>.<br>You do <strong>not</strong> install SQLite globally.</p><h3>Verify Node.js</h3><pre><code class="language-bash">node -v
</code></pre><p>Must be <strong>18 or higher</strong>.</p><hr><h3>Install SQLite Dependency</h3><p>From the repo root:</p><pre><code class="language-bash">npm install better-sqlite3
</code></pre><p>This package bundles SQLite and works cross-platform.</p><hr><h2>Step 2: Create and Initialize the Database</h2><h3>Create Folders</h3><pre><code class="language-bash">mkdir data
mkdir scripts
</code></pre><hr><h3>Create Database Initialization Script</h3><p>Create:</p><pre><code>scripts/init-db.js
</code></pre><p>Paste the following:</p><pre><code class="language-js">import Database from 'better-sqlite3';

const db = new Database('data/services.db');

db.exec(`
  CREATE TABLE IF NOT EXISTS services (
    id INTEGER PRIMARY KEY,
    name TEXT,
    owner TEXT,
    environment TEXT,
    criticality TEXT
  );

  DELETE FROM services;

  INSERT INTO services (name, owner, environment, criticality) VALUES
    ('billing-api', 'Payments Team', 'prod', 'high'),
    ('orders-api', 'Orders Team', 'prod', 'high'),
    ('email-service', 'Messaging Team', 'staging', 'medium'),
    ('analytics-worker', 'Data Team', 'dev', 'low');
`);

console.log('Database initialized successfully');
</code></pre><hr><h3>Run the Script</h3><pre><code class="language-bash">node scripts/init-db.js
</code></pre><p>You should see:</p><pre><code>Database initialized successfully
</code></pre><p>This creates:</p><pre><code>data/services.db
</code></pre><hr><h2>Step 3: Verify the Database (Required)</h2><p>Create a quick verification script:</p><pre><code>scripts/verify-db.js
</code></pre><p>Paste:</p><pre><code class="language-js">import Database from 'better-sqlite3';

const db = new Database('data/services.db');
const rows = db.prepare('SELECT * FROM services').all();

console.table(rows);
</code></pre><p>Run:</p><pre><code class="language-bash">node scripts/verify-db.js
</code></pre><p>You should see output similar to:</p>
id | name | owner | environment | criticality
-- | -- | -- | -- | --
1 | billing-api | Payments Team | prod | high
2 | orders-api | Orders Team | prod | high
3 | email-service | Messaging Team | staging | medium
4 | analytics-worker | Data Team | dev | low

<p>If this works, your database is ready.</p><hr><h2>Step 4: Implement a Minimal MCP Server</h2><p>Create:</p><pre><code>mcp-server/server.js
</code></pre><p>Responsibilities:</p><ul><li><p>Accept SQL queries</p></li><li><p>Execute them against SQLite</p></li><li><p>Return structured JSON</p></li><li><p><strong>No business logic</strong></p></li></ul><p>The MCP server exposes <strong>one capability</strong>:</p><pre><code>run_sql_query(query: string) → rows
</code></pre><p>The server does <em>no interpretation</em>.<br>Copilot handles reasoning.</p><hr><h2>Step 5: Register the MCP Server</h2><p>Create:</p><pre><code>.mcp.json
</code></pre><pre><code class="language-json">{
  "servers": {
    "service-db": {
      "command": "node",
      "args": ["mcp-server/server.js"]
    }
  }
}
</code></pre><p>Restart VS Code if Copilot does not immediately detect the server.</p><hr><h2>Step 6: Query the Database via Copilot</h2><p>Open <strong>Copilot Chat (Agent Mode)</strong>.</p><p>Prompt:</p><blockquote><p>List all services running in production and who owns them.</p></blockquote><p>Copilot should:</p><ul><li><p>Decide it needs external data</p></li><li><p>Call the MCP server</p></li><li><p>Issue a SQL query</p></li><li><p>Interpret the returned rows</p></li><li><p>Present a readable answer</p></li></ul><hr><h2>Step 7: Interpretation &amp; Summarization</h2><p>Prompt:</p><blockquote><p>Summarize production service ownership and highlight high-criticality services.</p></blockquote><p>Copilot:</p><ul><li><p>Reuses the query results</p></li><li><p>Groups services logically</p></li><li><p>Adds reasoning not present in the database</p></li></ul><hr><h2>Step 8: Generate Recommendations</h2><p>Prompt:</p><blockquote><p>Based on this data, what operational risks should we be aware of?</p></blockquote><p>Copilot:</p><ul><li><p>Identifies concentration of critical services</p></li><li><p>Produces human-level insights</p></li><li><p>Does not make additional database calls</p></li></ul><hr><h2>Step 9: Agentic Mode — Chain Multiple Steps</h2><p>Run <strong>one prompt</strong>:</p><blockquote><p>Identify all production services, summarize ownership, assess risk, and generate a short report suitable for leadership.</p></blockquote><p>Copilot will:</p><ol><li><p>Query the database</p></li><li><p>Interpret results</p></li><li><p>Assess risk</p></li><li><p>Generate a structured report</p></li></ol><p>This demonstrates <strong>agentic chaining</strong>.</p><hr><h2>Reflection Questions</h2><ul><li><p>Why couldn’t Copilot answer this without MCP?</p></li><li><p>What information came from SQLite vs the model?</p></li><li><p>What happens if the database changes?</p></li><li><p>Why is this safer than hard-coding context?</p></li></ul><hr><h2>Key Takeaways</h2><ul><li><p>SQLite is <strong>just a file</strong></p></li><li><p>MCP supplies <strong>ground truth</strong></p></li><li><p>Copilot supplies <strong>reasoning</strong></p></li><li><p>Agent Mode enables multi-step workflows</p></li><li><p>This pattern scales to real enterprise systems</p></li></ul><hr><h2>One-Line Summary</h2><p><strong>MCP lets Copilot reason over real data instead of guessing — and SQLite makes that possible with zero setup.</strong></p></body></html>