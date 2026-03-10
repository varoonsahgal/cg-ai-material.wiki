# Hands-On Lab

# Production Incident Fix with GitHub Copilot Coding Agent

## Overview

In this lab, you will use **GitHub Copilot coding agent** to fix a realistic production issue in a small Node.js service.

The service receives a traffic burst, and a downstream shipping provider begins returning **HTTP 429 Too Many Requests** responses. The current retry logic is flawed:

* it retries too aggressively
* it ignores the `Retry-After` header
* it can overload the downstream dependency even further
* it increases latency and failure rates during an incident

Instead of fixing the code manually, you will create a **GitHub issue**, assign it to **Copilot coding agent**, review the pull request it generates, and request follow-up improvements using **`@copilot`** in PR comments.

---

## Learning Goals

By the end of this lab, you will be able to:

* identify a realistic production bug in application code
* create a high-quality GitHub issue for Copilot coding agent
* assign an implementation task to Copilot
* review a PR created by Copilot
* request follow-up changes through PR comments
* decide whether the resulting fix is safe and ready to merge

---

## When Coding Agent Is a Good Fit

GitHub Copilot coding agent works best when the task is:

* clearly scoped
* easy to describe in an issue
* large enough to justify a pull request
* suitable for asynchronous execution
* something that benefits from review and iteration in GitHub

This lab is a strong fit because the work is **bounded, testable, PR-shaped, and reviewable**. That matches GitHub’s intended workflow for coding agent: define the task, let Copilot work remotely, then review and refine the resulting PR. [[GitHub Docs](https://docs.github.com/enterprise-cloud%40latest/copilot/how-tos/use-copilot-agents/coding-agent/create-a-pr)][2]

---

## When Coding Agent Is Not the Best Choice

Coding agent is usually **not** the right choice for:

* tiny one-file edits
* vague “build something cool” requests
* exploratory design or architecture discussions
* highly interactive work that needs constant steering
* risky changes with unclear acceptance criteria

In those cases, normal Copilot chat, local agent workflows, or human-led design are usually a better fit.

---

## Common Real-World Uses of Coding Agent

Typical coding agent usage patterns include:

* assigning a GitHub issue and asking Copilot to implement it
* asking Copilot from chat to create a PR
* reviewing the PR and refining it with `@copilot`
* delegating bounded engineering work such as:

  * bug fixes
  * refactors
  * test expansion
  * backlog tasks

GitHub supports starting coding-agent workflows from issues, Copilot Chat, GitHub.com, VS Code, CLI, MCP-enabled tools, and more. [[GitHub Docs](https://docs.github.com/enterprise-cloud%40latest/copilot/how-tos/use-copilot-agents/coding-agent/create-a-pr)][2]

---

## Tech Stack

This lab uses:

* Node.js 20+
* Express
* Vitest
* Supertest

---

## Repository Structure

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

# Step 0: Create the files
You dont need to create these files manually - a smart approach is just copy paste steps 1-6 into copilot and use a 0x model to create the files (tell it to just create and do nothing else).

# Step 1: Create the Project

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

# Step 2: Add the Application Code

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

# Step 3: Add the Tests

These tests define the expected behavior. At the beginning of the lab, at least one test should fail because the retry implementation is intentionally incorrect.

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

    // This should fail with the buggy implementation.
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

# Step 4: Add Repository Instructions for Copilot

GitHub supports repository custom instructions so Copilot has project-specific guidance on validation, coding style, and behavior. That is especially helpful here because the coding agent should understand how to verify its work. [[GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot)][3]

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

# Step 5: Add a GitHub Issue Template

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
- What logs or metrics show
- What degraded behavior is happening

## Suspected cause
Describe the likely code path involved.

## Acceptance criteria
List the exact outcomes expected from the fix.

## Validation
How should the solution be tested?

## Notes
Any constraints or design guidance.
```

---

# Step 6: Add a README

## `README.md`

````markdown
# Copilot Coding Agent Incident Lab

This lab simulates a production incident in a shipping quote service.

## Setup

```bash
npm install
npm test
npm start
```

Open:
- `GET /health`
- `GET /api/quote?zip=33139`

## Seeded bug

The retry logic in `src/retry.js` is intentionally flawed:
- it retries too aggressively
- it ignores `Retry-After`
- it retries some requests that should not be retried

## Lab objective

Use GitHub Copilot coding agent to fix the issue through a GitHub issue, review the PR, and ask Copilot to refine it using PR comments.

## Expected good fix

A strong fix will:
- respect `Retry-After` on 429
- avoid retrying on 400 bad request
- keep tests green
- avoid overengineering
````

---

# Step 7: Run the Project Locally

From the terminal:

```bash
npm install
npm test
```

### Expected result

* some tests pass
* the `Retry-After` test fails

That failure is intentional. It provides a concrete bug for coding agent to fix.

---

# Step 8: Create the GitHub Repository

You could run commands to do this (shown below) but easier option is just use the buttons here to initialize the repo and then publish to github:


<img width="681" height="544" alt="Screenshot 2026-03-09 at 8 41 06 PM" src="https://github.com/user-attachments/assets/8f2649da-1028-4b41-9252-7880e832da6f" />

Initialize the repository and push it to GitHub:

```bash
git init
git add .
git commit -m "Initial incident lab"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

---

# Step 9: Create the GitHub Issue

Create an issue that Copilot coding agent will implement.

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
```

## Notes
Please keep the fix focused. Do not rewrite the entire app.
Prefer a minimal production-oriented change.
````

This is exactly the kind of issue where coding agent performs well: the scope is clear, the acceptance criteria are concrete, and the repository includes tests for validation.

---

# Step 10: Assign the Issue to Copilot Coding Agent

GitHub supports assigning an issue to Copilot, which starts work and creates a draft PR linked from the issue. When the work is complete, the PR is updated and ready for review. [[GitHub Docs](https://docs.github.com/enterprise-cloud%40latest/copilot/how-tos/use-copilot-agents/coding-agent/create-a-pr)][2]

On the issue page, choose **Assign to Copilot**.

### Expected workflow

* assign the issue to Copilot
* Copilot begins working remotely
* a draft PR appears and is linked from the issue
* when finished, Copilot updates the PR and requests review [[GitHub Docs](https://docs.github.com/enterprise-cloud%40latest/copilot/how-tos/use-copilot-agents/coding-agent/create-a-pr)][2]

---

# Step 11: Understand What a Good Fix Should Do

A strong implementation will likely:

* add a helper for delay or sleep
* parse the `Retry-After` header
* retry only on a narrow set of safe statuses such as `429`, `502`, `503`, or `504`
* avoid retrying on `400`
* reduce noisy logging
* preserve the rest of the application behavior

Below is an example of what a good human-quality fix could look like.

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
```

---

# Step 12: Review the PR Like a Lead Engineer

GitHub recommends reviewing Copilot-generated pull requests carefully before merging. You can also use **`@copilot`** in PR comments to request follow-up changes. GitHub further recommends batching comments where possible. [[GitHub Docs](https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/reviewing-a-pull-request-created-by-copilot)][4]

## What to review

Check for the following:

* Does the change honor `Retry-After`?
* Does it avoid retrying `400`?
* Are the changes focused and minimal?
* Were tests added or updated appropriately?
* Did Copilot overengineer the solution?
* Did it modify behavior outside the issue scope?

## Example review comment

```text
@copilot Nice first pass. Please make two follow-up improvements:

1. Add a test to verify Retry-After can be an HTTP-date value, not just numeric seconds.
2. Keep the retry logic narrowly scoped to safe retryable statuses only, and avoid broad retry behavior for general 4xx responses.

Please update the PR and keep the implementation minimal.
```

If you mention `@copilot` in the PR comments and have the right access, Copilot will continue working on that PR. [[GitHub Docs](https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/reviewing-a-pull-request-created-by-copilot)][4]

---

# Step 13: Add a Stronger Follow-Up Test

You can also ask Copilot to add the following test to improve coverage.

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

This strengthens the lab by surfacing an important detail: `Retry-After` may be expressed either as **seconds** or as an **HTTP date**.

---

# Step 14: Debrief

After the PR is complete, reflect on the following:

## Why coding agent was appropriate here

This task was:

* bounded
* testable
* naturally reviewable in a PR
* not a tiny edit
* not an architecture brainstorming exercise

## Why issue quality mattered

A better issue produces:

* more focused implementation
* less overengineering
* easier review
* clearer success criteria

## Why human review still matters

GitHub explicitly advises reviewing Copilot-generated code and Copilot-generated review suggestions carefully before merging. [[GitHub Docs](https://docs.github.com/en/enterprise-cloud%40latest/copilot/responsible-use/copilot-coding-agent)][1] [[GitHub Docs](https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/reviewing-a-pull-request-created-by-copilot)][4]

---

# Optional Upgrades

These upgrades make the lab feel even more realistic and memorable.

## Upgrade 1: Add incident evidence

Add this to the issue description:

```text
Datadog summary:
- p95 latency: 220ms -> 2.8s
- downstream 429s increased 18x
- retries per request spiked during the same window
```

Add a sample log snippet:

```json
{"level":"warn","message":"Retrying downstream request","attempt":1,"status":429,"timestamp":"2026-03-09T13:20:01.210Z"}
{"level":"warn","message":"Retrying downstream request","attempt":2,"status":429,"timestamp":"2026-03-09T13:20:01.211Z"}
{"level":"warn","message":"Retrying downstream request","attempt":3,"status":429,"timestamp":"2026-03-09T13:20:01.212Z"}
```

This gives the issue a more realistic incident-response feel.

## Upgrade 2: Use a custom agent

GitHub supports custom agents for coding-agent workflows. A custom backend reliability agent could emphasize:

* minimal changes
* tests first
* safe retry policies
* no unnecessary abstractions

That same agent setup can continue to influence later `@copilot` follow-up work on the PR. [[GitHub Docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents?utm_source=chatgpt.com)][5]

## Upgrade 3: Add a second review cycle

Ask for a second round of refinement with a comment like this:

```text
@copilot Please tighten logging so retries remain observable but do not flood logs during sustained 429s. Keep the change small and preserve debuggability.
```

This reinforces that coding agent workflows are iterative, not one-shot.

---

# Key Takeaway

Do not think of coding agent as:

**“ask AI to write code.”**

Think of it as:

**“delegate a bounded engineering task asynchronously, then review the PR like a lead engineer.”**

That framing is much closer to how GitHub positions the product and how it is most useful in practice. [[GitHub Docs](https://docs.github.com/en/enterprise-cloud%40latest/copilot/responsible-use/copilot-coding-agent)][1]

---

# What to Notice During the Lab

As you work through the exercise, pay attention to these patterns:

* issue quality strongly affects result quality
* coding agent works best when the task naturally fits a PR
* the first PR is often not the final PR
* human review remains essential

---

# 90-Minute Version

## Part 1 — Setup and incident briefing (15 min)

* clone the repo
* run the tests
* inspect the seeded bug
* review the incident evidence

## Part 2 — Create and assign the issue (15 min)

* write the issue
* assign it to Copilot

## Part 3 — Review the PR (25 min)

* inspect the code
* inspect the tests
* identify gaps

## Part 4 — Request improvements with `@copilot` (20 min)

* leave a batched review comment
* inspect the updated PR

## Part 5 — Debrief (15 min)

* discuss when coding agent is appropriate
* discuss what made the issue effective
* discuss where human judgment mattered

---

# Rule of Thumb

Use **coding agent** when the work is **clear, bounded, PR-shaped, and reviewable**.
Use normal chat or local agent workflows when the work is **exploratory, tiny, ambiguous, or highly interactive**.

---

## References

[1]: https://docs.github.com/en/enterprise-cloud%40latest/copilot/responsible-use/copilot-coding-agent "Responsible use of GitHub Copilot coding agent on GitHub.com - GitHub Enterprise Cloud Docs"
[2]: https://docs.github.com/enterprise-cloud%40latest/copilot/how-tos/use-copilot-agents/coding-agent/create-a-pr "Asking GitHub Copilot to create a pull request - GitHub Enterprise Cloud Docs"
[3]: https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot "Adding repository custom instructions for GitHub Copilot - GitHub Docs"
[4]: https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/reviewing-a-pull-request-created-by-copilot "Reviewing a pull request created by GitHub Copilot - GitHub Docs"
[5]: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents?utm_source=chatgpt.com "Creating custom agents for Copilot coding agent"
