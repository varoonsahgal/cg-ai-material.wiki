# 📘 How GitHub Copilot Uses Repository Instructions by Mode

This repository includes a file named:

```
.github/copilot-instructions.md
```

This file defines rules GitHub Copilot must follow when working with code in this repository.
However, those rules are **not applied the same way in every Copilot mode**.

Understanding this difference is critical to using Copilot correctly.

---

## The Big Idea

Repository instructions are enforced **when Copilot writes code**, not when it only talks about code.

Different Copilot modes have different goals, and that directly affects whether instructions are applied.

---

## Ask Mode (Chat / Q&A)

Repository instructions are **not enforced**.

Ask Mode is used to:

* Ask questions
* Get explanations
* Discuss options
* Explore ideas

In this mode:

* Copilot may mention repository standards
* Copilot may explain tradeoffs
* Copilot may suggest alternatives

But:

* Copilot does not enforce rules
* Copilot may describe solutions that violate repository standards

Ask Mode is informational only.

---

## Plan Mode

Repository instructions are **read as context**, but **not enforced**.

Plan Mode is used to:

* Propose a set of changes
* Outline an approach
* Review or discuss a design
* Explain what would be done

In this mode:

* Copilot often acknowledges repository rules
* Copilot may reference standards in its plan
* Copilot may suggest compliant changes

But:

* The plan itself is not guaranteed to fully comply
* No rules are mechanically enforced

Plan Mode is descriptive, not authoritative.

---

## Edit Mode

Repository instructions are **partially applied**.

Edit Mode is used to:

* Make localized changes
* Refactor a specific file or selection
* Apply small updates

In this mode:

* Copilot often follows repository rules
* Copilot tries to avoid obvious violations
* Copilot may miss repo-wide requirements such as tests or documentation

Edit Mode respects rules, but does not rigorously enforce them.

---

## Agent Mode

Repository instructions are **fully enforced**.

Agent Mode is used to:

* Perform multi-step changes
* Modify or create files
* Add tests and documentation
* Act like a team member executing work

In this mode:

* Repository instructions are treated as hard constraints
* Copilot will fix or avoid violations
* Copilot will defend standards during changes
* Missing requirements are treated as errors

Agent Mode is where repository instructions truly matter.

---

## Practical Guidance

Use Ask Mode to understand code or explore ideas.
Use Plan Mode to discuss or propose changes.
Use Edit Mode for small, localized updates.
Use Agent Mode when rules must be followed, tests are required, and consistency matters.

---

## Key Takeaway

Repository instructions shape **how Copilot writes code**, not how it answers questions.

To turn Copilot into a rule-following team member, always use **Agent Mode** when applying changes.

---

This mirrors real teams:

* Design discussions are flexible
* Implementation is constrained by standards

Copilot behaves the same way.


<img width="949" height="331" alt="Screenshot 2026-01-11 at 6 44 46 PM" src="https://github.com/user-attachments/assets/1669ff77-1e46-47ad-91c1-33d5731a6a8d" />

