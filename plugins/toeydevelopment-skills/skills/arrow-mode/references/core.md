# Stage 2: pure core and tests (ends at Gate 2)

Replace every `ARROW-STUB` with a pure implementation and prove it against the
contract's examples and invariants. Touch no handler, repository, or adapter.

## Steps

1. **Read the whole contract.** Types, signatures, example pairs, transition
   table, invariants. They are the only requirements.

2. **Honour the lock.** Exported types, fields, and signatures do not change.
   Private helpers and types are free. On a gap (a missing field, a transition
   the table omits, two examples that disagree) stop and report the gap with a
   proposed contract edit. Do not patch around it.

3. **Write the tests first, from the contract.**
   - One example test per documented pair, values copied from the doc-comment.
   - Rejection tests for every parser and every illegal transition.
   - Tier 2: one property test per numbered invariant (see
     [tracks.md](tracks.md)), using the library the idiom sheet names. Generate
     sequences that mix valid and invalid commands, and assert after each step.
   - No test doubles (principle 4). If a test seems to need one, the contract
     leaked I/O into the core. That is a lock gap; report it.

   Run them and watch them fail on the stubs.

4. **Implement.** Parsers first, then the functions.
   - Pure (principle 2): explicit inputs only, results returned, nothing
     mutated.
   - Exhaustive: every variant handled by name. Where the compiler does not
     enforce it, the default branch fails loudly.
   - Total over the declared domain: every input the types admit yields a
     value or a typed error.

5. **Check until green.**
   - The Gate 2 test command from the idiom sheet passes.
   - The purity grep from the idiom sheet prints nothing for the core files.
   - `ARROW-STUB` no longer appears in the package.
   - Contract lock: `git diff <Gate 1 commit> -- <contract file>` shows changed
     bodies and new imports only. If the contract was never committed, copy it
     aside before editing and diff against the copy.

## Gate 2 summary

End your turn with:

- Files written, and any dependency or toolchain version the stage added or
  bumped.
- Example test count and property test count, each property named by the
  invariant number it proves.
- The test command and its last lines.
- Purity grep result and contract-lock check result.
- Any contract gap you hit and how it was resolved.

Then ask the user to approve before any shell work, and stop.
