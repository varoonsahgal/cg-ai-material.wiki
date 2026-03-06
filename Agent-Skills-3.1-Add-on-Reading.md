<html><head></head><body><h1>Student Handout</h1><h1>Should This Be Done With Tests and Mocks Instead?</h1><p>During the <strong>Telemetry Scenario Generator Skill</strong> lab, some students may wonder:</p><blockquote><p>“Wouldn’t this normally be handled with test cases, mock APIs, or a mocking library instead?”</p></blockquote><p>That’s an excellent question — and the answer is <strong>yes. In traditional software engineering workflows this behavior is usually handled with tests and mocks.</strong></p><p>However, the <strong>skill in this lab is solving a different problem</strong>.</p><p>This handout explains the difference.</p><hr><h1>The Traditional Engineering Approach</h1><p>In a normal frontend or backend system, telemetry scenarios would typically be handled using testing and mocking tools.</p><p>For example:</p><h2>Unit Tests</h2><p>A unit test might verify that the UI behaves correctly when fuel is low.</p><pre><code class="language-js">test("shows warning when fuel &lt; 20%", () =&gt; {
  render(&lt;FuelWidget fuelLevel={10} /&gt;);
  expect(screen.getByText("Fuel critically low")).toBeVisible();
});
</code></pre><p>Unit tests ensure that <strong>individual components behave correctly under specific conditions</strong>.</p><hr><h2>Mock Data Fixtures</h2><p>Developers often define reusable test fixtures.</p><p>Example:</p><pre><code class="language-js">const lowFuelScenario = {
  engineTemp: 88,
  fuelLevel: 14,
  gps: { lat: 41.123, lon: -96.344 },
  alerts: [{ severity: "warn", message: "Fuel level below 15%" }]
};
</code></pre><p>Fixtures allow developers to reuse the same scenario across multiple tests.</p><hr><h2>Mock APIs</h2><p>Tools like <strong>MSW (Mock Service Worker)</strong> simulate backend responses.</p><p>Example:</p><pre><code class="language-js">msw.get("/api/telemetry", () =&gt; {
  return HttpResponse.json(lowFuelScenario);
});
</code></pre><p>This allows the UI to behave as if a real backend were returning telemetry data.</p><hr><h2>Storybook UI States</h2><p>In UI-driven development, teams often use Storybook to render components in different states.</p><p>Example:</p><pre><code class="language-js">export const LowFuel = {
  args: { fuelLevel: 14 }
};
</code></pre><p>This allows designers and developers to visually inspect component behavior.</p><hr><h1>So Why Create a Skill?</h1><p>If all these tools already exist, why build a <strong>Telemetry Scenario Skill</strong>?</p><p>Because the skill solves a <strong>different problem</strong>.</p><p>The skill exists to help <strong>AI agents understand the domain</strong> when generating or modifying code.</p><hr><h1>What the Skill Is Actually Doing</h1><p>The skill encodes <strong>domain knowledge</strong> about telemetry systems.</p><p>For example:</p><ul><li><p>what telemetry data looks like</p></li><li><p>what realistic sensor failures look like</p></li><li><p>how alerts should behave</p></li><li><p>what values are considered normal or dangerous</p></li></ul><p>Without that information, an AI system might generate unrealistic telemetry.</p><p>Example of incorrect output:</p><pre><code class="language-json">{
  "fuelLevel": -10,
  "engineTemp": "hot",
  "alerts": ["engine problem"]
}
</code></pre><p>This data shape is incorrect and unusable.</p><p>The skill prevents this by defining:</p><ul><li><p>valid telemetry fields</p></li><li><p>expected value ranges</p></li><li><p>realistic equipment states</p></li><li><p>proper alert severity values</p></li></ul><hr><h1>A Better Mental Model</h1><p>Think of the skill as a <strong>domain playbook</strong>, not a testing tool.</p><p>Tests verify that your code works correctly.</p><p>Skills help AI agents <strong>generate realistic systems and data</strong>.</p><hr><h1>Where the Skill Becomes Valuable</h1><p>The skill becomes especially useful in these scenarios.</p><h2>AI-Assisted Code Generation</h2><p>Example request:</p><blockquote><p>“Add a coolant pressure widget.”</p></blockquote><p>Because the skill exists, the AI already understands:</p><ul><li><p>telemetry structure</p></li><li><p>alert thresholds</p></li><li><p>typical failure conditions</p></li></ul><p>This leads to <strong>much more realistic generated code</strong>.</p><hr><h2>Demo and Simulation Environments</h2><p>Engineering teams often need demo scenarios such as:</p><ul><li><p>overheating equipment</p></li><li><p>low fuel incidents</p></li><li><p>multi-alert failures</p></li><li><p>degraded sensor behavior</p></li></ul><p>The skill provides ready-made telemetry scenarios for those demonstrations.</p><hr><h2>AI-Assisted Prototyping</h2><p>When engineers are exploring ideas quickly, they may ask for scenarios like:</p><blockquote><p>“Simulate an overheating tractor.”</p></blockquote><p>The skill provides a structured way to generate those conditions.</p><hr><h1>Where Tests Still Belong</h1><p>Even with this skill, <strong>tests are still essential</strong>.</p><p>You should still use traditional testing tools.</p><h2>Unit Tests</h2><p>Example:</p><pre><code class="language-js">expect(alertSeverity("fuel", 10)).toBe("warn");
</code></pre><p>These tests verify alert logic.</p><hr><h2>Integration Tests</h2><p>Example:</p><pre><code class="language-js">expect(screen.getByText("Fuel critically low")).toBeVisible();
</code></pre><p>These tests verify UI behavior.</p><hr><h2>Mock APIs</h2><p>Mock APIs simulate backend responses during development and testing.</p><p>Example:</p><pre><code class="language-js">msw.get("/telemetry");
</code></pre><hr><h1>The Three Layers of a Modern AI-Assisted System</h1><p>In an AI-assisted development workflow, you now have <strong>three distinct layers</strong>:</p><pre><code>Domain knowledge
↓
Skills

Correctness
↓
Tests

Runtime simulation
↓
Mock APIs / test fixtures
</code></pre><p>Each layer solves a different problem.</p>
Layer | Purpose
-- | --
Skills | Teach AI agents the domain
Tests | Verify correctness
Mock APIs | Simulate runtime behavior

<hr><h1>Key Insight</h1><p>If you were not using AI agents, you probably would not need this skill.</p><p>However, once AI agents start <strong>generating and modifying code</strong>, you need a way to encode <strong>domain knowledge and engineering patterns</strong> that guide the AI.</p><p>That is exactly what skills provide.</p><hr><h1>Reflection Question</h1><p>Consider the following:</p><blockquote><p>If you were building this dashboard without AI agents, how would you implement telemetry scenarios using tests, fixtures, or mocking tools?</p></blockquote><p>Then ask yourself:</p><ul><li><p>What advantages does the <strong>skill approach</strong> introduce?</p></li><li><p>What tradeoffs does it create?</p></li></ul><p>Understanding that distinction is an important step in learning how <strong>agent-based development systems</strong> work.</p></body></html>