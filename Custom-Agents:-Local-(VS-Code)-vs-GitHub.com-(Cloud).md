<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>

<meta http-equiv="Content-Style-Type" content="text/css">
<title></title>
<meta name="Generator" content="Cocoa HTML Writer">
<meta name="CocoaVersion" content="2685.3">
<style type="text/css">
p.p1 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
p.p2 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 15.0px}
p.p3 {margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'}
p.p4 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: center; font: 13.0px 'Helvetica Neue'}
p.p5 {margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Helvetica Neue'}
p.p6 {margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px '.AppleSystemUIFontMonospaced'}
p.p7 {margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px '.AppleSystemUIFontMonospaced'; min-height: 15.0px}
li.li1 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
span.s1 {font: 12.0px 'Helvetica Neue'}
span.s2 {font: 13.0px 'Helvetica Neue'}
table.t1 {border-collapse: collapse}
td.td1 {border-style: solid; border-width: 1.0px 1.0px 1.0px 1.0px; border-color: #9a9a9a #9a9a9a #9a9a9a #9a9a9a; padding: 1.0px 5.0px 1.0px 5.0px}
ol.ol1 {list-style-type: decimal}
ul.ul1 {list-style-type: disc}
</style>
</head>
<body>
<p class="p1">Custom agents exist in <b>two different execution environments</b> in the GitHub Copilot ecosystem:</p>
<ol class="ol1">
<li class="li1"><b>Repository-based agents used locally in VS Code / Copilot Chat</b><b></b></li>
<li class="li1"><b>GitHub.com Copilot agents (cloud-executed agents)</b><b></b></li>
</ol>
<p class="p1">They look similar because both use <span class="s1"><b>.agent.md</b></span><b> files and YAML frontmatter</b>, but they behave very differently in <b>where they run, what they can access, and how they are triggered</b>.</p>
<p class="p2"><br></p>
<p class="p3"><b>Custom Agents: Local (VS Code) vs GitHub.com (Cloud)</b></p>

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


<p class="p3"><b>The Most Important Insight</b></p>
<p class="p1">These two systems complement each other:</p>
<p class="p1"><b>Local Agents</b><b></b></p>
<p class="p6">Design</p>
<p class="p6">Plan</p>
<p class="p6">Prototype</p>
<p class="p6">Implement</p>
<p class="p1"><b>GitHub Cloud Agents</b><b></b></p>
<p class="p6">Automate</p>
<p class="p6">Fix</p>
<p class="p6">Refactor</p>
<p class="p6">Submit PRs</p>
<p class="p1">Together they enable a <b>hybrid AI development workflow</b>.</p>
<p class="p6">Local AI team → design solution</p>
<p class="p6">Cloud AI agent → implement via PR</p>
<p class="p1">This is increasingly how Copilot workflows are being structured in 2026.</p>
</body>
</html>
