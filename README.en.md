# AWOS Portable

[简体中文](README.md) · **English**

**AWOS helps AI agents divide a development task, work in parallel, and verify their combined output.** When adding a CLI command, for example, one Worker can implement the command while another writes integration tests against an interface agreed up front. The Lead decides how to split the work, when to bring the changes together, and whether the result meets the original requirements.

**[Open-source repository](https://github.com/tanshandz-netizen/awos-portable)** · **[Download v2.3.0](https://github.com/tanshandz-netizen/awos-portable/releases/tag/v2.3.0)**

**[See the two-Worker demo](DEMO.en.md)** · One Worker implements a command and another writes integration tests. The test exposes an output bug, and the Lead sends only the implementation back for rework.

## Roles from decision to delivery

**Muse supervises the workflow, ChatGPT develops the strategy, Claude and Codex execute the development work, and DeepSeek handles auxiliary tasks when needed.** AWOS turns authorized work into tasks the team can assign, verify, and hand over with a record of each delivery.

```mermaid
flowchart TD
    O["Owner · Sets the goal"]
    M["Muse · Supervision and coordination"]
    G["ChatGPT · Strategy"]
    A["Owner · Approves the plan and scope"]
    C["Claude · Development Lead"]
    W["Codex · Implementation and testing"]
    D["DeepSeek · Auxiliary execution"]
    V["Claude · Integration and independent acceptance"]
    R["Muse · Follows up and reports to the Owner"]
    X["AWOS · Task orders, preflight checks, ledger, and verdicts"]

    O --> M
    M -->|Summarizes goals, constraints, and open decisions| G
    G -->|Proposes priorities, options, and acceptance criteria| A
    A -->|Muse hands off the approved scope| C
    C -->|Assigns bounded tasks| W
    C -.->|Approved text-only tasks| D
    W -->|Returns code, tests, and delivery reports| V
    D -.->|Returns candidate cases or analysis| V
    C -->|Checks the original requirements| V
    V -->|Returns acceptance, rework, or blockers| R
    X -.-> C
    X -.-> V
```

| Role | Responsibility | Handoff |
| --- | --- | --- |
| **Owner** | Confirms the goal, scope, budget, and material changes | Verifiable authorization and acceptance goals |
| **Muse · Supervision and coordination** | Tracks milestones, blockers, and open decisions, and coordinates the handoff of approved work | Decision context for ChatGPT, the handoff for Claude, and progress and results for the Owner |
| **ChatGPT · Strategy** | Clarifies requirements, compares options, and proposes priorities, risks, and acceptance criteria | A proposed plan for the Owner's decision |
| **Claude · Development Lead** | Verifies authorization in T3 Code, splits the work, delegates to Codex, integrates changes, and verifies the result independently | Task orders, acceptance evidence, and rework decisions |
| **Codex · Development execution** | Implements features, writes tests, or fixes defects within the assigned scope. Separate tasks can go to different Workers | Code changes, test results, and delivery reports |
| **DeepSeek · Auxiliary execution** | Handles approved text-only work such as generating candidate tests from synthetic requirements or grouping edge cases | Candidate results for Claude to verify |

When an external advisor is involved, Muse can pass independent advice to ChatGPT for consideration. The Owner retains authorization authority. Claude handles formal dispatch and acceptance.

### Where AWOS fits

1. **Before dispatch**, Claude writes task orders from the approved plan, with dependencies, file scopes, acceptance criteria, and stop conditions. AWOS provides routing, planning, and preflight checks to help the Lead verify scope and authorization.
2. **During dispatch and delivery**, T3 Code starts the Workers. AWOS records tasks, dispatch state, and Worker reports in a project-local ledger that can be used to pick up the work in a new conversation.
3. **During acceptance and rework**, Claude runs the actual program and tests against the original criteria and records whether the delivery passed, was rejected, or still needs reconciliation. Muse uses those results to track blockers, affected deliverables, and decisions that need the Owner.

For example, ChatGPT proposes separate checks for a CLI command's exit status and exact output. Once the Owner approves the scope, Muse coordinates the handoff, and Claude gives implementation and integration tests to two Codex Workers. If authorized, DeepSeek can suggest edge cases using synthetic requirements. Claude verifies the actual CLI output, limits rework to the defective implementation, and sends the result to Muse to report. [See the two-Worker demo](DEMO.en.md)

The diagram describes the team's workflow. AWOS Portable 2.3.0 provides the project-local tools and records. The host or an approved channel runs models, and Muse and ChatGPT can exchange handoffs through their own conversations. The portable release has a verified same-project T3 pilot. Codex and DeepSeek collaboration within the same portable workflow remains unverified.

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

Project author: Zhoujun Ju. The portable source is available under the MIT License.
