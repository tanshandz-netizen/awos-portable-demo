# AWOS Portable

[简体中文](README.md) · **English**

**AWOS helps AI agents divide a development task, work in parallel, and verify their combined output.** When adding a CLI command, for example, one Worker can implement the command while another writes integration tests against an interface agreed up front. The Lead decides how to split the work, when to bring the changes together, and whether the result meets the original requirements.

**[See the two-Worker demo](DEMO.en.md)** · One Worker implements a command and another writes integration tests. The test exposes an output bug, and the Lead sends only the implementation back for rework.

## Roles from decision to delivery

**Muse coordinates execution.** The Owner sets the goal and authorizes the scope. Muse hands the approved work to the Lead and follows up on milestones, progress, and blockers. The Lead uses AWOS to split the work, dispatch Workers, integrate their deliverables, and verify the result independently. Muse then reports the verdict and open decisions back to the Owner.

```mermaid
flowchart TD
    A["External Advisor"] -.->|Offers independent advice| S["Internal Strategy Expert"]
    S -.->|Presents options and risks| O["Owner · Decisions and authorization"]
    O -->|Hands off the approved goal| M["Muse · Execution Coordinator"]
    M -->|Relays the task and tracks progress| L["Lead · Planning and dispatch"]
    L --> W1["Worker A · Implementation"]
    L --> W2["Worker B · Testing"]
    W1 --> V["Lead · Integration and independent verification"]
    W2 --> V
    V -->|Returns the verdict or a blocker| R["Muse · Reports back to the Owner"]
```

Dashed arrows show advisory input. Solid arrows show the handoffs for approved work and its results.

| Role | Responsibility | What they hand off |
| --- | --- | --- |
| **External Advisor** | Offers an independent perspective, flags risks, and suggests alternatives | Advice, evidence, and alternative approaches |
| **Internal Strategy Expert** | Evaluates the advice against the project's needs and weighs priorities and trade-offs | Options and risks for the Owner to consider |
| **Owner** | Sets the goal, scope, and budget, and approves material changes | Authorization, limits, and acceptance goals |
| **Muse · Execution Coordinator** | Relays Owner-approved work, coordinates phase starts, and tracks progress, blockers, and review feedback | A task handoff for the Lead and a status and acceptance summary for the Owner |
| **Lead** | Verifies authorization, defines file scopes and acceptance criteria, dispatches Workers, and integrates their work | A result ready for review, test evidence, and any rework decision |
| **Worker · Task Execution** | Implements, tests, or documents work within the assigned scope | File changes, checks run, and a delivery report |

For example, the External Advisor suggests checking real CLI output, and the Internal Strategy Expert turns that advice into an acceptance check. Once the Owner approves the scope, Muse follows up on the handoff, and the Lead assigns implementation to one Worker and integration tests to another. If verification finds a defect, the Lead records which delivery needs rework. Muse reports the reason and any open decisions back to the Owner. [See the two-Worker demo](DEMO.en.md)

This diagram describes how the team works together. AWOS Portable 2.3.0 supplies project-local planning, preflight checks, a ledger, and acceptance tools. The External Advisor, Internal Strategy Expert, and Muse participate through the team's agreed channels.

## Where multi-agent collaboration helps

| Common problem | How AWOS handles it | What the project gains |
| --- | --- | --- |
| Implementation, tests, and documentation queue behind one another | The Lead defines the interface and acceptance criteria first, then identifies tasks that can run in parallel | Test work can begin before the implementation is ready. Tasks that need an upstream deliverable are scheduled later |
| Agents interpret the requirements differently, and their changes fail to fit together | Each task order specifies the shared interface, file ownership, deliverables, and acceptance criteria | Fewer overlapping edits, with a common contract for integration |
| The implementation passes unit tests but fails in actual use | A testing Worker checks the public interface, and the Lead independently runs the checks and inspects the output | Integration checks catch behavior that the implementation's own tests may miss |
| A defect in one deliverable causes the whole task to be assigned again | The Lead evaluates each deliverable separately, limits rework to the affected task, and preserves the first attempt's evidence | Accepted tests or documentation can be reused, and each change and decision remains traceable |

Parallel work pays off when a task can be split cleanly. Time savings depend on task dependencies and coordination overhead. For a small fix or a sequence of changes to the same files, the Lead can work directly or schedule the steps in order.

## From requirements to acceptance

1. **The Owner sets the goal and authorizes the scope.** This covers what should be built, which files may change, and which operations need separate approval.
2. **The Lead splits the work and defines acceptance criteria.** The Lead sets interfaces, dependencies, file boundaries, and checks before selecting eligible Workers. Each Worker receives the context relevant to its task.
3. **Workers deliver against their task orders.** They implement, test, or document the assigned work and report their changes, the checks they ran, and any remaining issues.
4. **The Lead integrates and verifies independently.** The Lead checks deliverables against the original requirements and runs the project tests. Defects can be sent back for rework within the authorized scope. If dispatch status is unclear, the Lead reconciles the records before proceeding.
5. **The ledger preserves each attempt.** Task records link authorization, dispatch, Worker reports, and the Lead's verdict.

## What's included in 2.3.0

| Component | Purpose |
| --- | --- |
| Local CLI | `init` sets up the workflow in a project, `doctor` checks the installation, and `status` lists tasks |
| Routing and planning | Schedule work around dependencies and select Workers based on authorization and model availability |
| Dispatch checks and file-based ledger | Check task scope, authorization expiry, and runtime permissions before dispatch, then record Worker reports and acceptance decisions |
| Task-order template and Routing Skill | Give the Lead a repeatable process for planning, dispatch, verification, and rework |
| T3 and manual modes | In T3 mode, the Lead dispatches through the host. In manual mode, the operator assigns work and records Worker reports |

Same-project dispatch and rework were piloted on **T3 Code 0.1.12 on macOS**. The 2.3.0 release record reports **1,543 of 1,543** portable-package tests passing. Installation on another device and collaboration across providers remain unverified. File access isolation is the host's responsibility.

Project author: Zhoujun Ju. This repository contains the project overview and a synthetic demo. Access to the source and installation package is private.
