# Hands-On Lab

# Production Incident Fix with GitHub Copilot Coding Agent

## Lab story

A Node.js service receives a traffic burst. A downstream shipping provider starts returning **HTTP 429 Too Many Requests**.
The current retry logic is buggy:

* it retries too aggressively
* it ignores `Retry-After`
* it can hammer the dependency even harder
* it increases latency and failure rates during the incident

The goal is to have **GitHub Copilot coding agent** fix it through a GitHub issue and return a PR.

---

# Why this lab is a great fit for coding agent

## Coding agent is appropriate when:

Use it when the task is:

* **well-scoped**
* can be described clearly in an issue
* large enough to deserve a PR
* something you want done **asynchronously**
* something that benefits from review/iteration in GitHub

That lines up with GitHub’s workflow: assign an issue or create a task, let Copilot work remotely, then review the PR and request changes in comments. ([[GitHub Docs](https://docs.github.com/enterprise-cloud%40latest/copilot/how-tos/use-copilot-agents/coding-agent/create-a-pr)][2])

## Most folks use coding agent for:

The most common patterns are:

* taking a **GitHub issue** and asking Copilot to implement it
* asking Copilot from chat to **create a PR**
* reviewing the PR and using **`@copilot`** to refine the result
* reducing time spent on **bounded engineering tasks**, refactors, test expansion, or backlog work

GitHub explicitly supports starting from **issues, Copilot Chat, GitHub.com, VS Code, CLI, MCP-based tools**, and more. ([[GitHub Docs](https://docs.github.com/enterprise-cloud%40latest/copilot/how-tos/use-copilot-agents/coding-agent/create-a-pr)][2])

## Coding agent is *not* the best choice when:

Avoid it for:

* tiny one-file edits
* exploratory architecture discussions
* vague “build me something cool” requests
* tasks that need constant human steering every minute
* risky changes where acceptance criteria are not clear

In those cases, regular chat/agent mode or human-led design is usually better.

---

# What this lab teaches

By the end, participants will:

* seed and understand a realistic production bug
* create a high-quality issue for Copilot coding agent
* assign the issue to Copilot
* review the PR created by Copilot
* request follow-up changes with `@copilot`
* evaluate whether the change is safe to merge

---

# Tech stack

* Node.js 20+
* Express
* Vitest
* Supertest

---

# Repository structure

```text
copilot-coding-agent-incident-lab/
├─ package.json
├─ .gitignore
├─ README.md
├─ .github/
│  ├─ copilot-instructions.md
│  └─ ISSUE_TEMPLATE/
│     └─ incident-fix.md
├─ src/
│  ├─ app.js
│  ├─ server.js
│  ├─ logger.js
│  ├─ shippingClient.js
│  └─ retry.js
└─ tests/
   ├─ retry.test.js
   └─ quote-route.test.js
```

---

# Step 1: Create the project

## `package.json`

```json
{
  "name": "copilot-coding-agent-incident-lab",
  "version": "1.0.0",
  "description": "Lab for GitHub Copilot coding agent: incident to fix",
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "test": "vitest run",
    "test:watch": "vitest",
    "dev": "node --watch src/server.js"
  },
  "engines": {
    "node": ">=20"
  },
  "dependencies": {
    "express": "^4.21.2"
  },
  "devDependencies": {
    "supertest": "^7.1.0",
    "vitest": "^3.2.4"
  }
}
```

## `.gitignore`

```gitignore
node_modules
coverage
.env
.DS_Store
```

---

# Step 2: Add the application code

## `src/logger.js`

```javascript
export function logInfo(message, meta = {}) {
  console.log(
    JSON.stringify({
      level: "info",
      message,
      ...meta,
      timestamp: new Date().toISOString()
    })
  );
}

export function logWarn(message, meta = {}) {
  console.warn(
    JSON.stringify({
      level: "warn",
      message,
      ...meta,
      timestamp: new Date().toISOString()
    })
  );
}

export function logError(message, meta = {}) {
  console.error(
    JSON.stringify({
      level: "error",
      message,
      ...meta,
      timestamp: new Date().toISOString()
    })
  );
}
```

## `src/retry.js`

This file contains the **seeded bug**.

```javascript
import { logWarn } from "./logger.js";

/**
 * BUGGY implementation on purpose for the lab.
 *
 * Problems:
 * 1. Retries immediately with no backoff.
 * 2. Ignores Retry-After entirely.
 * 3. Retries on every non-2xx status, including many cases where retrying is not useful.
 * 4. Produces noisy warning logs on every retry.
 */
export async function fetchWithRetry(requestFn, options = {}) {
  const retries = options.retries ?? 3;

  let lastResponse;
  let lastError;

  for (let attempt = 1; attempt <= retries + 1; attempt += 1) {
    try {
      const response = await requestFn();
      lastResponse = response;

      if (response.ok) {
        return response;
      }

      if (attempt <= retries) {
        logWarn("Retrying downstream request", {
          attempt,
          status: response.status
        });
        continue;
      }

      return response;
    } catch (error) {
      lastError = error;

      if (attempt <= retries) {
        logWarn("Retrying after thrown error", {
          attempt,
          error: error.message
        });
        continue;
      }

      throw error;
    }
  }

  if (lastResponse) {
    return lastResponse;
  }

  throw lastError ?? new Error("Unknown retry failure");
}
```

## `src/shippingClient.js`

```javascript
import { fetchWithRetry } from "./retry.js";
import { logError, logInfo } from "./logger.js";

export async function getShippingQuote(zip, deps = {}) {
  const fetchImpl = deps.fetchImpl ?? global.fetch;

  const requestFn = async () => {
    const response = await fetchImpl(
      `https://shipping.example.test/quote?zip=${encodeURIComponent(zip)}`
    );
    return response;
  };

  const response = await fetchWithRetry(requestFn, { retries: 3 });

  if (!response.ok) {
    logError("Shipping quote request failed", { status: response.status });
    throw new Error(`Downstream shipping provider failed with ${response.status}`);
  }

  const data = await response.json();

  logInfo("Shipping quote fetched", { zip, carrier: data.carrier });

  return data;
}
```

## `src/app.js`

```javascript
import express from "express";
import { getShippingQuote } from "./shippingClient.js";
import { logError } from "./logger.js";

export function createApp(deps = {}) {
  const app = express();

  app.use(express.json());

  app.get("/health", (_req, res) => {
    res.json({ ok: true });
  });

  app.get("/api/quote", async (req, res) => {
    const zip = req.query.zip;

    if (!zip) {
      return res.status(400).json({
        error: "zip is required"
      });
    }

    try {
      const data = await getShippingQuote(zip, deps);
      return res.json({
        quote: data
      });
    } catch (error) {
      logError("Quote endpoint failed", { error: error.message });

      return res.status(502).json({
        error: "Unable to fetch shipping quote"
      });
    }
  });

  return app;
}
```

## `src/server.js`

```javascript
import { createApp } from "./app.js";

const app = createApp();
const port = process.env.PORT || 3000;

app.listen(port, () => {
  console.log(`Server listening on http://localhost:${port}`);
});
```

---

# Step 3: Add the tests

These tests encode the desired behavior.
At first, at least one should fail because the retry logic is intentionally wrong.

## `tests/retry.test.js`

```javascript
import { describe, expect, it, vi } from "vitest";
import { fetchWithRetry } from "../src/retry.js";

function createResponse(status, headers = {}) {
  return {
    ok: status >= 200 && status < 300,
    status,
    headers: {
      get(name) {
        return headers[name] ?? headers[name.toLowerCase()] ?? null;
      }
    }
  };
}

describe("fetchWithRetry", () => {
  it("returns immediately on success", async () => {
    const requestFn = vi.fn().mockResolvedValue(createResponse(200));

    const result = await fetchWithRetry(requestFn, { retries: 3 });

    expect(result.status).toBe(200);
    expect(requestFn).toHaveBeenCalledTimes(1);
  });

  it("should honor Retry-After for 429 responses", async () => {
    const requestFn = vi
      .fn()
      .mockResolvedValueOnce(createResponse(429, { "Retry-After": "2" }))
      .mockResolvedValueOnce(createResponse(200));

    const start = Date.now();
    const result = await fetchWithRetry(requestFn, { retries: 1 });
    const elapsedMs = Date.now() - start;

    expect(result.status).toBe(200);

    // We expect a wait close to 2 seconds.
    // This will FAIL with the seeded buggy implementation.
    expect(elapsedMs).toBeGreaterThanOrEqual(1900);
  });

  it("should not retry for 400 bad request", async () => {
    const requestFn = vi.fn().mockResolvedValue(createResponse(400));

    const result = await fetchWithRetry(requestFn, { retries: 3 });

    expect(result.status).toBe(400);
    expect(requestFn).toHaveBeenCalledTimes(1);
  });
});
```

## `tests/quote-route.test.js`

```javascript
import request from "supertest";
import { describe, expect, it, vi } from "vitest";
import { createApp } from "../src/app.js";

function makeResponse(status, body = {}, headers = {}) {
  return {
    ok: status >= 200 && status < 300,
    status,
    headers: {
      get(name) {
        return headers[name] ?? headers[name.toLowerCase()] ?? null;
      }
    },
    async json() {
      return body;
    }
  };
}

describe("GET /api/quote", () => {
  it("returns 400 when zip is missing", async () => {
    const app = createApp();

    const response = await request(app).get("/api/quote");

    expect(response.status).toBe(400);
    expect(response.body.error).toBe("zip is required");
  });

  it("returns quote data when downstream succeeds", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(
      makeResponse(200, {
        carrier: "ParcelPro",
        price: 12.99,
        currency: "USD"
      })
    );

    const app = createApp({ fetchImpl });

    const response = await request(app).get("/api/quote?zip=33139");

    expect(response.status).toBe(200);
    expect(response.body.quote.carrier).toBe("ParcelPro");
    expect(fetchImpl).toHaveBeenCalledTimes(1);
  });

  it("returns 502 when downstream keeps failing", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(makeResponse(503));

    const app = createApp({ fetchImpl });

    const response = await request(app).get("/api/quote?zip=33139");

    expect(response.status).toBe(502);
    expect(response.body.error).toBe("Unable to fetch shipping quote");
  });
});
```

---

# Step 4: Add repository instructions for Copilot

GitHub supports **repository custom instructions** so Copilot has build, test, and repo-specific guidance. That is very useful in this lab because you want the coding agent to understand how to validate changes. ([[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot)][3])

## `.github/copilot-instructions.md`

```markdown
# Repository instructions

This repository is a Node.js Express service used for a GitHub Copilot coding agent lab.

## Goals
- Keep changes minimal and production-oriented.
- Prefer small, targeted fixes over broad rewrites.
- Preserve existing public API behavior unless issue requirements explicitly say otherwise.

## Build and validation
Before considering work complete:
1. Run `npm test`
2. Ensure retry behavior is covered with tests
3. Do not remove existing tests unless they are replaced with stronger ones

## Coding expectations
- Use modern ESM JavaScript
- Favor readable, maintainable code
- Add helper functions if they improve clarity
- Avoid excessive abstraction
- Include comments only where they add real value

## Incident-specific guidance
For retry logic:
- Respect `Retry-After` when handling 429 responses
- Avoid retrying on all 4xx responses
- Retry only where behavior is sensible and safe
- Keep logging useful but not excessively noisy
```

---

# Step 5: Add a GitHub issue template

## `.github/ISSUE_TEMPLATE/incident-fix.md`

```markdown
---
name: Incident fix
about: Track a production issue and request a targeted fix
title: "[INCIDENT] "
labels: ["incident", "copilot-lab"]
assignees: []
---

## Summary
Describe the production issue clearly.

## Symptoms
- What users see
- What logs/metrics show
- What degraded behavior is happening

## Suspected cause
Describe the likely code path involved.

## Acceptance criteria
List exact outcomes expected from the fix.

## Validation
How should the solution be tested?

## Notes
Any constraints or design guidance.
```

---

# Step 6: Add a README for participants

## `README.md`

````markdown
# Copilot Coding Agent Incident Lab

This lab simulates a production incident in a shipping quote service.

## Setup

```bash
npm install
npm test
npm start
````

Open:

* `GET /health`
* `GET /api/quote?zip=33139`

## Seeded bug

The retry logic in `src/retry.js` is intentionally flawed:

* it retries too aggressively
* it ignores `Retry-After`
* it retries some requests that should not be retried

## Lab objective

Use GitHub Copilot coding agent to fix the issue through a GitHub Issue, review the PR, and ask Copilot to refine it using PR comments.

## Expected good fix

A strong fix will:

* respect `Retry-After` on 429
* avoid retrying on 400 bad request
* keep tests green
* avoid overengineering

````

---

# Step 7: Run locally first

From the terminal:

```bash
npm install
npm test
````

Expected result:

* some tests pass
* the `Retry-After` test fails

That failure is intentional. It gives the coding agent a concrete defect to fix.

---

# Step 8: Create the GitHub repository

Initialize the repo and push it:

```bash
git init
git add .
git commit -m "Initial incident lab"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

---

# Step 9: Create the issue that coding agent will implement

Create a GitHub issue with text like this:

## Issue title

```text
[INCIDENT] Shipping quote service retries too aggressively on 429 responses
```

## Issue body

````markdown
## Summary
During a traffic burst, the shipping quote service experienced elevated latency and error rates.
The downstream shipping provider began returning HTTP 429 responses, and our service retried too aggressively.

## Symptoms
- Increased latency on `GET /api/quote`
- Higher-than-expected downstream request volume during rate limiting
- Repeated retry log messages
- Elevated 502s returned to clients

## Suspected cause
The retry logic in `src/retry.js` appears to:
- retry immediately without backoff
- ignore `Retry-After`
- retry too broadly on non-success responses

## Acceptance criteria
- Respect `Retry-After` when the downstream service returns HTTP 429
- Do not retry HTTP 400 bad request
- Keep retry behavior targeted and safe
- Reduce unnecessary noisy retry logging
- All tests pass
- Add or update tests if needed to cover the behavior

## Validation
Run:
```bash
npm test
````

## Notes

Please keep the fix focused. Do not rewrite the entire app.
Prefer a minimal production-oriented change.

````

This is the kind of issue where coding agent shines: clear scope, concrete acceptance criteria, and repo-based validation.

---

# Step 10: Assign the issue to Copilot coding agent

GitHub supports assigning an issue to Copilot, which starts work and creates a draft PR linked from the issue. When it finishes, the PR is updated and you are asked to review it. :contentReference[oaicite:4]{index=4}

Use the issue page and choose **Assign to Copilot**.

GitHub’s documented flow is:

- assign issue to Copilot
- Copilot starts work
- a draft PR link appears on the issue
- when done, Copilot removes the WIP marker and requests your review :contentReference[oaicite:5]{index=5}

---

# Step 11: What a good coding-agent fix will likely do

A strong solution will probably:

- add a helper to sleep for a delay
- parse `Retry-After`
- only retry on a narrower set of statuses such as `429`, maybe `502/503/504`
- avoid retrying `400`
- reduce log noise
- preserve the rest of the app

Here is an example of what a **good human-quality fix** could look like.

## Example improved `src/retry.js`

```javascript
import { logWarn } from "./logger.js";

function sleep(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

function parseRetryAfterMs(response) {
  const headerValue = response?.headers?.get?.("Retry-After");

  if (!headerValue) {
    return null;
  }

  const seconds = Number(headerValue);

  if (Number.isFinite(seconds) && seconds >= 0) {
    return seconds * 1000;
  }

  const dateMs = Date.parse(headerValue);
  if (!Number.isNaN(dateMs)) {
    const delta = dateMs - Date.now();
    return Math.max(0, delta);
  }

  return null;
}

function shouldRetryStatus(status) {
  return status === 429 || status === 502 || status === 503 || status === 504;
}

function computeDelayMs(response, attempt) {
  const retryAfterMs = parseRetryAfterMs(response);
  if (retryAfterMs !== null) {
    return retryAfterMs;
  }

  // Simple bounded exponential backoff
  return Math.min(250 * 2 ** (attempt - 1), 2000);
}

export async function fetchWithRetry(requestFn, options = {}) {
  const retries = options.retries ?? 3;

  let lastResponse;
  let lastError;

  for (let attempt = 1; attempt <= retries + 1; attempt += 1) {
    try {
      const response = await requestFn();
      lastResponse = response;

      if (response.ok) {
        return response;
      }

      const retryable = shouldRetryStatus(response.status);
      const hasMoreRetries = attempt <= retries;

      if (!retryable || !hasMoreRetries) {
        return response;
      }

      const delayMs = computeDelayMs(response, attempt);

      logWarn("Retrying downstream request", {
        attempt,
        status: response.status,
        delayMs
      });

      await sleep(delayMs);
    } catch (error) {
      lastError = error;

      const hasMoreRetries = attempt <= retries;
      if (!hasMoreRetries) {
        throw error;
      }

      const delayMs = Math.min(250 * 2 ** (attempt - 1), 2000);

      logWarn("Retrying after thrown error", {
        attempt,
        error: error.message,
        delayMs
      });

      await sleep(delayMs);
    }
  }

  if (lastResponse) {
    return lastResponse;
  }

  throw lastError ?? new Error("Unknown retry failure");
}
````

---

# Step 12: Review the Copilot PR like a tech lead

GitHub’s docs explicitly say to **review Copilot’s work thoroughly before merging**, and that you can mention **`@copilot`** in PR comments to request changes. GitHub also recommends **batching review comments**. ([[GitHub Docs](https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/reviewing-a-pull-request-created-by-copilot)][4])

## What to review

Check for:

* Did it honor `Retry-After`?
* Did it avoid retrying `400`?
* Did it keep changes focused?
* Did it add or update tests?
* Did it overengineer the fix?
* Did it change behavior outside the issue scope?

## Example review comment

```text
@copilot Nice first pass. Please make two follow-up improvements:

1. Add a test to verify Retry-After can be an HTTP-date value, not just numeric seconds.
2. Keep the retry logic narrowly scoped to safe retryable statuses only, and avoid broad retry behavior for general 4xx responses.

Please update the PR and keep the implementation minimal.
```

If you mention `@copilot` in PR comments and have write access, Copilot will pick up the request and continue working on that PR flow. ([[GitHub Docs](https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/reviewing-a-pull-request-created-by-copilot)][4])

---

# Step 13: Strong follow-up test you can ask for

Here is an additional test you can ask Copilot to add.

Append this to `tests/retry.test.js`:

```javascript
it("should honor Retry-After when provided as an HTTP date", async () => {
  const futureDate = new Date(Date.now() + 1500).toUTCString();

  const requestFn = vi
    .fn()
    .mockResolvedValueOnce(createResponse(429, { "Retry-After": futureDate }))
    .mockResolvedValueOnce(createResponse(200));

  const start = Date.now();
  const result = await fetchWithRetry(requestFn, { retries: 1 });
  const elapsedMs = Date.now() - start;

  expect(result.status).toBe(200);
  expect(elapsedMs).toBeGreaterThanOrEqual(1200);
});
```

That makes the lab better because it forces participants to notice that `Retry-After` is not always just an integer.

---

# Step 14: Debrief points

After the PR is complete, discuss:

## Why coding agent was appropriate here

Because this task was:

* bounded
* testable
* naturally reviewable in a PR
* not a tiny inline edit
* not pure architecture brainstorming

## Why issue quality mattered

The better the issue:

* the better the implementation focus
* the lower the chance of overbuilding
* the easier the PR is to review

## Why human review still matters

GitHub’s docs emphasize that Copilot output must still be reviewed carefully. That applies both to coding agent PRs and Copilot review feedback. ([[GitHub Docs](https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/reviewing-a-pull-request-created-by-copilot)][4])

---

# Optional “make it amazing” upgrades

These take the lab from good to memorable.

## Upgrade 1: Add fake incident evidence

Include these in the issue:

```text
Datadog summary:
- p95 latency: 220ms -> 2.8s
- downstream 429s increased 18x
- retries per request spiked during the same window
```

And add a sample log:

```json
{"level":"warn","message":"Retrying downstream request","attempt":1,"status":429,"timestamp":"2026-03-09T13:20:01.210Z"}
{"level":"warn","message":"Retrying downstream request","attempt":2,"status":429,"timestamp":"2026-03-09T13:20:01.211Z"}
{"level":"warn","message":"Retrying downstream request","attempt":3,"status":429,"timestamp":"2026-03-09T13:20:01.212Z"}
```

That makes the issue feel real.

## Upgrade 2: Use a custom agent

GitHub supports custom agents for coding agent workflows. If you create one specialized for backend reliability work, the same agent configuration continues when you later use `@copilot` on the PR. ([[GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents?utm_source=chatgpt.com)][5])

A good custom agent could emphasize:

* minimal changes
* tests first
* safe retry policies
* no unnecessary abstractions

## Upgrade 3: Add a second-round PR review

Have participants leave a second comment like:

```text
@copilot Please tighten logging so retries remain observable but do not flood logs during sustained 429s. Keep the change small and preserve debuggability.
```

That teaches iteration, not just first-pass generation.

---

# Instructor notes / talking points

## Key message

Do **not** pitch coding agent as “just ask AI to code.”
Pitch it as:

**“delegate a bounded engineering task asynchronously, then review the PR like a lead engineer.”**

That is much closer to how GitHub documents and positions the product. ([[GitHub Docs](https://docs.github.com/en/enterprise-cloud%40latest/copilot/responsible-use/copilot-coding-agent)][1])

## What participants should notice

* The issue quality changes the result quality.
* Coding agent is strongest when the task fits in a natural PR.
* The first PR is rarely the final one.
* Human review is still essential.

---

# 90-minute version

## Part 1 — Setup and incident briefing (15 min)

* clone repo
* run tests
* inspect seeded bug
* review incident evidence

## Part 2 — Create and assign issue (15 min)

* write issue
* assign to Copilot

## Part 3 — Review Copilot’s PR (25 min)

* inspect code
* inspect tests
* identify gaps

## Part 4 — Ask `@copilot` for improvements (20 min)

* leave batched review comment
* inspect second revision

## Part 5 — Debrief (15 min)

* when coding agent is appropriate
* what made the issue effective
* where human judgment mattered

---

# One-sentence rule of thumb

Use **coding agent** when the work is **clear, bounded, PR-shaped, and reviewable**.
Use normal chat/agent mode when the work is **exploratory, tiny, ambiguous, or highly interactive**.

If you want, I can turn this into a **student-ready handout** with cleaner formatting, callout boxes, expected observations, and facilitator notes.

[1]: https://docs.github.com/en/enterprise-cloud%40latest/copilot/responsible-use/copilot-coding-agent "Responsible use of GitHub Copilot coding agent on GitHub.com - GitHub Enterprise Cloud Docs"
[2]: https://docs.github.com/enterprise-cloud%40latest/copilot/how-tos/use-copilot-agents/coding-agent/create-a-pr "Asking GitHub Copilot to create a pull request - GitHub Enterprise Cloud Docs"
[3]: https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot "Adding repository custom instructions for GitHub Copilot - GitHub Docs"
[4]: https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/reviewing-a-pull-request-created-by-copilot "Reviewing a pull request created by GitHub Copilot - GitHub Docs"
[5]: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents?utm_source=chatgpt.com "Creating custom agents for Copilot coding agent"