# Two-Worker demo: parallel delivery and targeted rework

[简体中文](DEMO.md) · **English** · [Back to the project overview](README.en.md)

A to-do CLI needs a `count` command. One Worker implements the command while another writes integration tests against the agreed interface. The example draws on a newline bug found in an AWOS pilot. The task, Worker reports, and test results below are synthetic.

In the full workflow, Muse supervises delivery, ChatGPT develops the strategy, and Claude uses AWOS to assign work to Codex and record acceptance. When authorized, DeepSeek can contribute text-only test ideas. This page focuses on how two development Workers divide the work and handle rework. [See the full workflow](README.en.md#roles-from-decision-to-delivery)

## 1. Agree on the interface, then split the work

The Owner sets the requirement. Given three to-do items, `count` should exit with code `0` and write the digit `3` followed by an LF newline to standard output. The Lead records the interface and acceptance criteria in the task orders before dispatch.

| Role | Write scope | Deliverable |
| --- | --- | --- |
| Worker A · Implementation | CLI entry point and implementation unit tests | Implement `count`, verify the counting logic, and report the changes and test results |
| Worker B · Integration tests | Separate CLI integration tests | Run the CLI as a process and check its exit code and raw stdout bytes |
| Lead · Integration and acceptance | Review both deliverables against the original requirements | Bring the implementation and tests together, run the actual command, and record acceptance or rework |

```mermaid
flowchart TD
    S["Owner sets the requirement, Lead defines the interface"]
    A["Worker A implements the command"]
    B["Worker B writes integration tests"]
    C["Lead integrates and runs acceptance checks"]
    R["Send only the implementation back for rework"]
    D["Lead reruns the checks and accepts the fix"]
    S --> A
    S --> B
    A --> C
    B --> C
    C -->|Newline check fails| R
    R --> D
```

B can write the tests from the agreed inputs and outputs while A is still working. Once A delivers, the Lead runs both contributions together. Separate write scopes let both Workers make progress without editing the same test files.

## 2. Unit tests pass, but independent verification finds a bug

A reports that the counting unit tests pass. B's integration test starts the CLI process, checks the raw output, and pinpoints an output formatting problem. The Lead integrates both deliverables, runs the test, and confirms the output.

| Check | First attempt |
| --- | --- |
| Count | Returns the digit `3`. Pass |
| Process exit code | Returns `0`. Pass |
| Exact stdout bytes | Expected `33 0A`, got `33 5C 6E`. Fail |

The bytes `33 0A` represent the character `3` and a newline. The last two bytes of the actual output are a literal backslash and the letter `n`, so a downstream tool reading line by line never receives the expected line ending. The Lead confirms B's test matches the task order and marks A's implementation **REJECTED**.

## 3. Send back only the implementation

The Lead keeps A's original report and verdict. After confirming authorization, the Lead records a new attempt for A, limited to correcting the CLI output. B's integration test and the original acceptance criteria carry forward, so the same check can demonstrate the difference before and after the fix.

After A's fix, the Lead reruns the actual command, B's integration tests, and the implementation regression tests. The command now writes `33 0A` and still exits with code `0`. The Lead records the second attempt as **ACCEPTED**.

| Ledger entry | Result |
| --- | --- |
| A's first delivery | **REJECTED**. The stdout byte evidence is retained |
| B's test delivery | Retained for acceptance and regression checks |
| A's revised delivery | **ACCEPTED**. The same acceptance checks pass |

**Parallel work** let testing start before implementation was complete. **Independent verification** exposed a gap in the implementation's unit tests. **Task-specific rework** kept the correction focused on the failed deliverable. A new maintainer can reconstruct the decisions from the task orders, Worker reports, and test results.
