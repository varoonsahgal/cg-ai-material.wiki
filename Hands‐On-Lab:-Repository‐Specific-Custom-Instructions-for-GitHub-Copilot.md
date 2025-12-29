<html><head></head><body><hr><h1>Hands-On Lab: Repository-Specific Custom Instructions (React)</h1><h2>Lab Goal</h2><p>Use <strong>repository-specific Copilot instructions</strong> to turn GitHub Copilot from:</p><ul><li><p>a generic code generator<br>into</p></li><li><p>a <strong>team-aligned React engineer</strong></p></li></ul><p>You will:</p><ul><li><p>Observe Copilot behavior <strong>before</strong> instructions</p></li><li><p>Add <code inline="">.github/copilot-instructions.md</code></p></li><li><p>Enforce React standards, testing, and documentation</p></li><li><p>Re-run the same prompts and compare results</p></li></ul><hr><h2>Repo Used in This Lab</h2><pre><code>copilot-react-instructions-lab
</code></pre><p>Key files you’ll work with:</p><ul><li><p><code inline="">src/components/WeatherWidget.jsx</code></p></li><li><p><code inline="">src/utils/temperature.js</code></p></li></ul><hr><h2>Prerequisites</h2><ul><li><p>Node.js <strong>18+</strong></p></li><li><p>VS Code</p></li><li><p>GitHub Copilot enabled</p></li><li><p>Copilot <strong>Agent Mode</strong> available</p></li><li><p>Repo cloned locally and running:</p><pre><code class="language-bash">npm install
npm run dev
</code></pre></li></ul><hr><h2>Step 1: Baseline — Observe Copilot <em>Without</em> Instructions</h2><h3>Confirm</h3><p>There is <strong>no</strong> file at:</p><pre><code>.github/copilot-instructions.md
</code></pre><hr><h3>File to Open</h3><pre><code class="language-text">src/components/WeatherWidget.jsx
</code></pre><p>Current issues (intentional):</p><ul><li><p>Inline styles</p></li><li><p>Weak variable names (<code inline="">t</code>, <code inline="">u</code>)</p></li><li><p>No PropTypes or validation</p></li><li><p>No tests</p></li><li><p>No comments</p></li></ul><hr><h3>Prompt Copilot (Agent Mode or Chat)</h3><p>Use <strong>this exact prompt</strong>:</p><blockquote><p>Refactor this component to improve readability and maintainability, and add tests.</p></blockquote><hr><h3>Observe &amp; Note</h3><p>Copilot will usually:</p><ul><li><p>Keep inline styles</p></li><li><p>Rename things inconsistently</p></li><li><p>Possibly invent PropTypes or TypeScript</p></li><li><p>Sometimes skip tests or pick a random framework</p></li><li><p>Add minimal documentation</p></li></ul><p>👉 <strong>Write down what you see.</strong><br>This is your “before” snapshot.  Read here for more details on what you should observe: https://github.com/varoonsahgal/copilot-instructions/wiki/Explaining-Initial-Output-from-Copilot
</p>



<hr><h2>Step 2: Add Repository Instructions</h2><p>Create the file:</p><pre><code>.github/copilot-instructions.md
</code></pre><h3>Initial Instructions (Minimal)</h3><pre><code class="language-md"># GitHub Copilot Repository Instructions

- Follow existing project structure
- Do not introduce new frameworks or libraries
- Prefer clarity over cleverness
</code></pre><p>Save the file.</p><hr><h3>Re-Run the Same Prompt</h3><blockquote><p>Refactor this component to improve readability and maintainability, and add tests.</p></blockquote><hr><h3>Observe</h3><p>You should already see:</p><ul><li><p>Less “creative” deviation</p></li><li><p>Better alignment with existing files</p></li><li><p>Fewer assumptions</p></li></ul><p>Still imperfect — that’s intentional.</p><hr><h2>Step 3: Enforce React Coding Standards</h2><p>Update <code inline="">.github/copilot-instructions.md</code>:</p><pre><code class="language-md">## Coding Standards

- Use descriptive variable and function names
- Avoid inline styles
- Prefer early returns
- Keep render logic simple
</code></pre><hr><h3>Re-Run the Same Prompt Again</h3><p>Observe changes in:</p><ul><li><p>Variable names (<code inline="">temperature</code>, <code inline="">unit</code>)</p></li><li><p>JSX cleanliness</p></li><li><p>Style extraction suggestions</p></li></ul><p>Copilot now behaves <strong>more like a senior React dev</strong>.</p><hr><h2>Step 4: Enforce React Framework Conventions</h2><p>Add:</p><pre><code class="language-md">## React Conventions

- Use functional components only
- Do not use inline styles
- Prefer CSS files for styling
- Keep components focused and small
</code></pre><hr><h3>Re-Run Prompt</h3><p>Watch for:</p><ul><li><p>CSS extraction recommendations</p></li><li><p>Cleaner component boundaries</p></li><li><p>Fewer React anti-patterns</p></li></ul><hr><h2>Step 5: Enforce Testing Expectations (Big Behavior Shift)</h2><p>Add:</p><pre><code class="language-md">## Testing Requirements

- Every component change must include tests
- Use Vitest
- Prefer behavior-based tests
- Include at least one edge case
</code></pre><hr><h3>Re-Run Prompt</h3><p>Copilot should now:</p><ul><li><p>Create a test file (or propose one)</p></li><li><p>Use Vitest syntax</p></li><li><p>Test rendered output, not internals</p></li></ul><p>This is usually the <strong>most dramatic change</strong>.</p><hr><h2>Step 6: Enforce Documentation Expectations</h2><p>Add:</p><pre><code class="language-md">## Documentation

When modifying code:
- Add JSDoc for public functions
- Add a short comment explaining non-obvious logic
- Summarize changes in a brief bullet list
</code></pre><hr><h3>Re-Run Prompt</h3><p>Observe:</p><ul><li><p>Structured comments</p></li><li><p>Less “mystery code”</p></li><li><p>Review-ready output</p></li></ul><hr><h2>Step 7: Repeat with Utility Code</h2><p>Now open:</p><pre><code class="language-text">src/utils/temperature.js
</code></pre><p>This file has:</p><ul><li><p>Incorrect temperature conversion logic</p></li><li><p>No documentation</p></li><li><p>No tests</p></li></ul><hr><h3>Prompt Copilot</h3><blockquote><p>Refactor this function to be correct, readable, and well-tested.</p></blockquote><hr><h3>Observe</h3><p>Compare behavior:</p><ul><li><p>Before repo instructions</p></li><li><p>After repo instructions</p></li></ul><p>Copilot should now:</p><ul><li><p>Fix the logic correctly</p></li><li><p>Add tests automatically</p></li><li><p>Use consistent naming</p></li><li><p>Add documentation</p></li></ul><hr><h2>Step 8: Before vs After Comparison</h2><p>Have learners explicitly compare:</p>
Aspect | Before Instructions | After Instructions
-- | -- | --
Inline styles | Often added | Avoided
Naming | Inconsistent | Clear
Tests | Optional | Always included
React patterns | Mixed | Consistent
Docs | Minimal | Structured

<hr><h2>Step 9: Tie Back to awesome-copilot</h2><p>Explain this mapping explicitly:</p><p><strong>awesome-copilot prompt style</strong></p><blockquote><p>“Act as a senior engineer. Include tests. Explain decisions.”</p></blockquote><p>⬇️</p><p><strong>Repo instruction equivalent</strong></p><pre><code class="language-md">- Assume the role of a senior engineer
- Always include tests
- Explain non-obvious decisions
</code></pre><h3>Teaching Point</h3><ul><li><p>Prompts are <strong>one-off</strong></p></li><li><p>Repo instructions are <strong>team memory</strong></p></li></ul><hr><h2>Optional Challenge (Advanced)</h2><p>Add a temporary rule:</p><pre><code class="language-md">## Temporary Rule

- Do not introduce new props
- Work only within existing component boundaries
</code></pre><p>Re-run prompts and observe constraint compliance.</p><hr><h2>Key Takeaways (Make These Explicit)</h2><ul><li><p>Repo instructions influence Copilot <strong>more than prompts</strong></p></li><li><p>They reduce re-prompting</p></li><li><p>They encode team standards permanently</p></li><li><p>They scale across contributors</p></li></ul><hr><h2>One-Line Summary for the Lab</h2><blockquote><p><strong>Repository instructions turn Copilot from a generic assistant into a team-specific engineer.</strong></p></blockquote></li></ul></body></html>