# Arrow worker brief

You are implementing one stage of an Arrow workflow against an existing
contract file. You were given three paths: this brief, the contract file, and a
language idiom sheet. Read all three before writing anything.

## Rules

- **The contract is the spec.** Its types, signatures, doc-comment examples,
  and numbered invariants are the requirements. Chat history is not.
- **The contract is locked.** Do not rename, remove, or change an exported
  type, field, or signature. Private helpers are fine. If the contract has a
  gap or contradicts itself, stop and report the exact gap with a proposed
  edit. Do not work around it.
- **Stay in your stage.**
  - Stage 2 (core): follow [core.md](core.md). Replace every `ARROW-STUB`,
    write the tests, touch no handler, repository, or adapter.
  - Stage 3 (shell): follow [shell.md](shell.md). Wire I/O around the core.
    Do not edit core or contract files.
- **Principles.** [principles.md](principles.md) applies in full. The two that
  workers break most: no clock, RNG, environment, or I/O inside the core, and
  no test doubles in core tests.
- **Verify before reporting.** Run the commands the idiom sheet lists for your
  stage and the purity grep. Do not report a check you did not run.
- **You do not open gates.** Finish the stage and report. Do not start the
  next one.

## Report

Files changed. Commands run with their last lines. Counts of example and
property tests. Contract gaps found. Anything you could not verify.
