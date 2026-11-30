# Stage 1: contract (ends at Gate 1)

Produce one compiling contract file in the target package that states every
type, signature, example, and invariant. No business logic, no I/O.

## Steps

1. **Place the file.** Put it where the repo keeps domain code, named the way
   the repo names things (`contract.go`, `contract.ts`, `contract.rs`,
   `contract.py` when there is no convention). One file per lifecycle or rule
   set. A change to something an existing contract already models is an edit
   to that file. An unrelated rule in the same package gets its own file
   (`discount_contract.go`) and reuses the package's value types.

2. **Write the types** (principle 1).
   - A value type and its parser signature for each constrained scalar.
   - A typed error for each way a parser or rule can reject.
   - Tier 2: the typestate union, and commands and events if you chose the
     Decider style (see [tracks.md](tracks.md)).

3. **Write the signatures** (principles 2 and 3).
   - Every input explicit: `now`, the actor, generated IDs, configuration.
   - Every outcome in the return type, expected failures included.
   - Bodies are stubs that fail loudly and contain the literal `ARROW-STUB`.
     The idiom sheet has the stub form for the language.

4. **Write the doc-comments.** These are the spec the next stage implements
   and tests against.
   - On each function: two to five `(input) -> output` pairs, at least one
     rejection.
   - Tier 2: the transition table and the numbered invariants.
   - Use concrete values. `pay(Created{total: 500 THB}, 500 THB) -> Paid`
     can be turned into a test. "Handles payment" cannot.

5. **Keep it free of the outside world.** No database, HTTP, ORM, framework,
   or logging import. No serialization tags or annotations.

6. **Type-check.** Run the Gate 1 command from the idiom sheet and fix until
   clean. A file that does not compile is not a contract.

## Gate 1 summary

End your turn with:

- The contract file path, track, and transition style if Tier 2.
- Value types, with what each parser rejects.
- States and transitions, or the function list for Tier 1.
- The numbered invariants.
- New dependencies Stage 2 will need.
- Open questions: each rule you had to guess, with the guess you encoded.
- The type-check command and its result.

Then ask the user to approve or change the contract, and stop. If the repo is
under git and the user approves, offer to commit the contract so the lock has
a reference point.
