<html><head></head><body><hr><h1>Copilot Instructions vs Copilot Prompts</h1><h3>Where Different Kinds of Guidance Belong</h3><p>In this lab, you’ve worked with <strong>repository-level Copilot instructions</strong>.<br>You may also encounter longer files that look like this:</p><pre><code class="language-yaml">---
description: 'ReactJS development standards and best practices'
applyTo: '**/*.jsx, **/*.tsx, **/*.js, **/*.ts, **/*.css, **/*.scss'
---
</code></pre><p>These two formats serve <strong>different purposes</strong> and live in <strong>different locations</strong>.</p><p>This handout explains <strong>when to use each</strong> and <strong>where they should live</strong>.</p><hr><h2>Two Different Copilot Features</h2><p>GitHub Copilot supports <strong>two distinct ways</strong> of guiding behavior:</p><ol><li><p><strong>Repository Instructions</strong> (always on)</p></li><li><p><strong>Prompt Files</strong> (opt-in, reusable)</p></li></ol><p>They are complementary — not interchangeable.</p><hr><h2>Repository Instructions</h2><h3><code inline="">.github/copilot-instructions.md</code></h3><h3>What They Are</h3><ul><li><p>Always-on rules for the repository</p></li><li><p>Automatically applied to <strong>every Copilot interaction</strong></p></li><li><p>Enforce <strong>team standards</strong></p></li></ul><h3>Where They Live</h3><pre><code>.github/copilot-instructions.md
</code></pre><h3>Key Characteristics</h3><ul><li><p>No YAML front matter</p></li><li><p>No <code inline="">applyTo</code></p></li><li><p>Short and opinionated</p></li><li><p>Enforceable rules</p></li></ul><h3>Example</h3><pre><code class="language-md">- Do not use inline styles
- Always include tests
- Use Vitest for testing
- Use functional React components only
</code></pre><h3>Mental Model</h3><blockquote><p><strong>Repository instructions define the rules of the project.</strong></p></blockquote><p>Copilot follows these whether you mention them or not.</p><hr><h2>Copilot Prompt Files</h2><h3><code inline="">.github/prompts/*.prompt.md</code></h3><h3>What They Are</h3><ul><li><p>Reusable, optional prompts</p></li><li><p>Invoked manually by developers</p></li><li><p>Provide <strong>guidance</strong>, not enforcement</p></li><li><p>Ideal for best practices and education</p></li></ul><h3>Where They Live</h3><pre><code>.github/prompts/react-standards.prompt.md
</code></pre><h3>Required Characteristics</h3><ul><li><p>YAML front matter (<code inline="">description</code>, <code inline="">applyTo</code>)</p></li><li><p>Long-form guidance is encouraged</p></li><li><p>Can be scoped to file types</p></li></ul><h3>Example Use Cases</h3><ul><li><p>React best practices</p></li><li><p>Architecture guidelines</p></li><li><p>Accessibility checklists</p></li><li><p>Performance optimization advice</p></li></ul><h3>How Developers Use Them</h3><ol><li><p>Open Copilot Chat</p></li><li><p>Type <code inline="">/</code></p></li><li><p>Select the prompt by name</p></li><li><p>Copilot applies it <strong>for that interaction only</strong></p></li></ol><h3>Mental Model</h3><blockquote><p><strong>Prompt files offer advice when you want it.</strong></p></blockquote><hr><h2>Why the Example File Belongs in <code inline="">/prompts</code></h2><p>The React standards file you saw includes:</p><ul><li><p>YAML front matter</p></li><li><p><code inline="">applyTo</code> file patterns</p></li><li><p>Extensive best practices</p></li><li><p>Explanations, not strict rules</p></li></ul><p>That makes it a <strong>Copilot Prompt</strong>, not a repository instruction.</p><p>Correct location:</p><pre><code>.github/prompts/react-standards.prompt.md
</code></pre><hr><h2>How These Work Best Together</h2><p>A recommended pattern:</p><h3>Put <strong>rules</strong> in repository instructions</h3><pre><code class="language-md">- No inline styles
- Tests required
- Use functional components
</code></pre><h3>Put <strong>guidance</strong> in prompt files</h3><pre><code class="language-md">React architecture
Hooks best practices
Accessibility considerations
Performance patterns
</code></pre><p>This gives you:</p><ul><li><p>Consistency by default</p></li><li><p>Flexibility when needed</p></li></ul><hr><h2>Quick Comparison</h2>
Question | Repository Instructions | Prompt Files
-- | -- | --
Always applied? | Yes | No
Developer-triggered? | No | Yes
Enforces standards? | Yes | No
Long-form guidance? | No | Yes
Uses YAML front matter? | No | Yes
File location | .github/copilot-instructions.md | .github/prompts/*.prompt.md

<hr><h2>Key Takeaway</h2><blockquote><p><strong>Repository instructions enforce how your team works.<br>Prompt files teach and assist when developers ask for help.</strong></p></blockquote><p>Both are valuable — they just solve different problems.</p><hr><h3>One-Line Summary</h3><blockquote><p><strong>If it’s a rule, put it in <code inline="">copilot-instructions.md</code>.<br>If it’s guidance, put it in <code inline="">prompts/*.prompt.md</code>.</strong></p></blockquote><p>This distinction is essential for using GitHub Copilot effectively at scale.</p></body></html>