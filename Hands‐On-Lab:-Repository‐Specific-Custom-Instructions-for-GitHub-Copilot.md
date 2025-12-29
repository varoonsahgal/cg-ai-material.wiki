<html><head></head><body><hr><h1>Hands-On Lab: Repository-Specific Custom Instructions for GitHub Copilot</h1><h2>Goal</h2><p>Use <strong>repository-level custom instructions</strong> to shape GitHub Copilot’s behavior so it:</p><ul><li><p>Follows team coding standards</p></li><li><p>Uses the correct framework patterns</p></li><li><p>Always includes tests</p></li><li><p>Produces consistent documentation</p></li></ul><p>You will <strong>observe Copilot behavior before and after</strong> adding <code inline="">.github/copilot-instructions.md</code>.</p><hr><h2>Prerequisites</h2><ul><li><p>VS Code with GitHub Copilot enabled</p></li><li><p>Copilot <strong>Agent Mode</strong> available</p></li><li><p>Any small JavaScript or TypeScript repo<br>(a simple React or Node repo works well)</p></li></ul><hr><h2>Lab Structure</h2><ol><li><p>Observe Copilot behavior <em>without</em> repo instructions</p></li><li><p>Add <code inline="">.github/copilot-instructions.md</code></p></li><li><p>Incrementally enforce standards</p></li><li><p>Re-run the same prompts</p></li><li><p>Compare outputs</p></li></ol><hr><h2>Step 1: Baseline — No Repository Instructions</h2><p>Ensure <strong>no</strong> <code inline="">.github/copilot-instructions.md</code> exists.</p><p>Open an existing file, for example:</p><pre><code class="language-ts">src/utils/validation.ts
</code></pre><h3>Prompt Copilot (Agent or Chat)</h3><p>Use <strong>this exact prompt</strong>:</p><blockquote><p>Refactor this file to improve readability and add tests.</p></blockquote><h3>Observe and Note</h3><p>Pay attention to:</p><ul><li><p>Code style (naming, formatting)</p></li><li><p>Whether tests are included</p></li><li><p>Test framework choice</p></li><li><p>Documentation/comments</p></li><li><p>Assumptions Copilot makes</p></li></ul><p><strong>Write down observations</strong> — you’ll compare later.</p><hr><h2>Step 2: Add Repository Instructions</h2><p>Create the following file:</p><pre><code class="language-text">.github/copilot-instructions.md
</code></pre><h3>Initial Minimal Instructions</h3><pre><code class="language-md"># GitHub Copilot Repository Instructions

- Follow existing project structure and conventions
- Do not introduce new libraries or frameworks
- Prefer clarity over cleverness
</code></pre><p>Save the file.</p><hr><h2>Step 3: Re-Run the Same Prompt</h2><p>Run the <strong>exact same prompt again</strong>:</p><blockquote><p>Refactor this file to improve readability and add tests.</p></blockquote><h3>Observe Changes</h3><p>Look for:</p><ul><li><p>Reduced randomness</p></li><li><p>Better alignment with existing patterns</p></li><li><p>Fewer assumptions</p></li></ul><p>At this stage, changes are usually <strong>subtle but noticeable</strong>.</p><hr><h2>Step 4: Enforce Coding Standards (Inspired by awesome-copilot)</h2><p>Extend the instructions:</p><pre><code class="language-md">## Coding Standards

- Use descriptive variable and function names
- Prefer early returns
- Avoid deeply nested conditionals
- Use async/await instead of promise chains
</code></pre><p>Save the file.</p><h3>Re-Run Prompt</h3><p>Same prompt again:</p><blockquote><p>Refactor this file to improve readability and add tests.</p></blockquote><h3>Observe</h3><ul><li><p>Function structure</p></li><li><p>Control flow</p></li><li><p>Readability improvements</p></li><li><p>Reduced stylistic variance</p></li></ul><hr><h2>Step 5: Enforce Framework Conventions</h2><p>Add framework-specific rules.</p><h3>Example: React Repo</h3><pre><code class="language-md">## Framework Conventions

- Use functional React components only
- Do not use inline styles
- Prefer hooks over class lifecycle methods
- Follow existing folder conventions
</code></pre><h3>Example: Node / Backend Repo</h3><pre><code class="language-md">## Framework Conventions

- Use Express-style middleware patterns
- Keep route handlers thin
- Move logic into services
</code></pre><p>Re-run the same prompt.</p><h3>Observe</h3><p>Copilot should now:</p><ul><li><p>Stop suggesting invalid patterns</p></li><li><p>Align with framework idioms</p></li><li><p>Reduce “creative” deviations</p></li></ul><hr><h2>Step 6: Enforce Testing Expectations</h2><p>Add explicit testing rules (this is where behavior changes dramatically):</p><pre><code class="language-md">## Testing Requirements

- Every new or modified function must include tests
- Use the existing test framework only
- Prefer behavior-based tests
- Include at least one edge case
</code></pre><p>Re-run the same prompt.</p><h3>Observe</h3><ul><li><p>Tests now consistently appear</p></li><li><p>Test structure matches repo norms</p></li><li><p>Edge cases are included without asking</p></li></ul><hr><h2>Step 7: Enforce Documentation Requirements</h2><p>Add structured documentation rules:</p><pre><code class="language-md">## Documentation

When generating or modifying code:
- Add JSDoc for public functions
- Include a brief file-level comment if missing
- Summarize changes in a short bullet list
</code></pre><p>Re-run the same prompt.</p><h3>Observe</h3><ul><li><p>Predictable documentation format</p></li><li><p>Reduced need for follow-up prompts</p></li><li><p>More review-ready output</p></li></ul><hr><h2>Step 8: Compare Before vs After</h2><p>Have learners explicitly compare:</p>
Aspect | Before Instructions | After Instructions
-- | -- | --
Code style | Inconsistent | Aligned
Tests | Optional | Always included
Framework usage | Sometimes wrong | Correct
Documentation | Minimal | Structured
Prompt retries | High | Low

<hr><h2>Step 9: Translate awesome-copilot Prompts → Repo Instructions</h2><p>Show this transformation explicitly.</p><h3>Example Prompt from awesome-copilot (Conceptual)</h3><blockquote><p>“Act as a senior engineer. Think step by step. Include tests.”</p></blockquote><h3>Converted Repo Instruction</h3><pre><code class="language-md">- Assume the role of a senior engineer
- Favor maintainability over brevity
- Always include tests unless explicitly told not to
</code></pre><p><strong>Teaching point:</strong></p><ul><li><p>Prompts are <em>one-off</em></p></li><li><p>Repo instructions are <em>institutional memory</em></p></li></ul><hr><h2>Optional Challenge</h2><p>Ask learners to add <strong>one temporary rule</strong>, such as:</p><pre><code class="language-md">## Migration Rule (Temporary)

- Do not introduce new APIs
- Use existing v2 interfaces only
</code></pre><p>Then observe how Copilot respects project-specific constraints.</p><hr><h2>Key Takeaways (Make These Explicit)</h2><ul><li><p>Repo instructions influence Copilot <strong>more than prompts</strong></p></li><li><p>They reduce review churn</p></li><li><p>They encode team norms permanently</p></li><li><p>They turn good prompts into shared behavior</p></li></ul><hr><h2>One-Line Summary for Learners</h2><blockquote><p><strong>Repository instructions turn Copilot from a smart intern into a team-aligned engineer.</strong></p></blockquote><p>If you want, next I can:</p><ul><li><p>Convert this into a <strong>printed lab handout</strong></p></li><li><p>Add a <strong>“bad instructions” anti-pattern exercise</strong></p></li><li><p>Or adapt it specifically for <strong>React, Spring, or Node</strong></p></li></ul></body></html>