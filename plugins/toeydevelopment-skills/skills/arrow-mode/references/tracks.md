# Tracks

Each track runs the same three stages. This file lists only what a track adds
to or changes in [contract.md](contract.md), [core.md](core.md), and
[shell.md](shell.md). Read your track's section only.

## Tier 1: simple

- **Contract.** Value types for the constrained inputs, explicit input and
  output types (no untyped maps), and pure signatures with example pairs. No
  states, commands, or events.
- **Core.** Example tests for every pair, plus rejection cases for each parser
  (empty, out of range, malformed). Property tests only where a law is obvious,
  such as a round trip or an ordering.
- **Shell.** Parse at the edge, call the core, map the result to the wire
  type. No locking or outbox unless the repo already uses them here.

## Tier 2: stateful core

- **Contract.** Model the lifecycle as a closed union of typestates. Then pick
  the transition style and name the choice in the Gate 1 summary:
  - **Transition functions** when no one consumes events. One function per
    legal transition, `pay(CreatedOrder, Payment, now) -> Result<PaidOrder, PayError>`.
    An illegal transition has no function, so it cannot be written.
  - **Decider** when events are themselves an output: an outbox, an audit log,
    event sourcing, or commands that arrive as data from a queue.
    `decide(State, Command) -> Result<[Event], DomainError>` and
    `evolve(State, Event) -> State`. Illegal transitions become typed errors,
    and property tests carry the proof the compiler no longer does.

  Above the transitions, write the transition table (`State + Command -> Event
  -> NextState`), the example pairs including rejected transitions, and the
  invariants as numbered sentences. Decide what a repeated command does (reject
  or no-op) and write it down. Money is an integer count of minor units plus a
  currency, never a float.
- **Core.** One property test per numbered invariant, over generated command
  sequences. Pick the invariants from this list that apply and add the domain's
  own:
  - A terminal state accepts no command.
  - A rejected command emits no events and leaves the state unchanged.
  - `evolve` is total: no (state, event) pair crashes it. Say in the contract what
    it returns for an event that does not fit the state.
  - Lifecycle order never runs backwards.
  - Conservation: a derived total never exceeds its source (refunded <= paid).
  - Event-sourced only: folding `evolve` over the stored events equals the
    state the shell would load.
- **Shell.** The full load, decide, persist cycle in [shell.md](shell.md),
  including concurrency control.

## Refactor slice

Callers and schemas stay as they are unless the user approves a break.

- **Before Stage 1.** Find the tests that cover the behaviour you will touch.
  If none do, write a characterization test at the legacy entry point first, in
  the repo's existing test style (doubles allowed, since this is a shell test),
  and watch it pass. This test is the regression net for Stage 3.
- **Contract.** List every hidden input (database reads, clock, environment,
  globals, RNG) and hidden output (writes, logs, receiver mutation, emitted
  events) of the legacy function in the Gate 1 summary. Each becomes a
  parameter or part of the return type. Use Tier 1 or Tier 2 depth as the slice
  needs. Document current behaviour as example pairs, then the changed
  behaviour, marked as changed.
- **Core.** Tests pin the preserved behaviour first, then the new or fixed
  behaviour.
- **Shell.** The legacy function keeps its signature and becomes the shell:
  parse its primitives, fetch, call the core, persist, return the old response
  shape. Leave unrelated legacy code alone. Run the characterization test and
  the existing suite.

## Refactor module

- **Before Stage 1.** Inventory the module: every status value and transition,
  every hidden input and output, every implicit call order ("call `init` before
  `process`"), every external caller, and every API or schema that must stay
  compatible. Put the legacy-to-new mapping in the Gate 1 summary.
- **Contract.** Status enums become typestates, call-order rules become types
  that only the previous step can produce, and each mutate-and-return-nothing
  method becomes a function with a return value.
- **Core.** Parity tests for every rule in the inventory, each either preserved
  or listed as an intended change. Property tests as in Tier 2 when stateful.
- **Shell.** Point every entry point at the new shell, then delete what the
  rewrite orphaned: the old imperative code, runtime checks the types now make
  impossible, and legacy tests whose assertions a parity test now makes. List
  every deleted file and test in the completion report. A legacy test with no
  parity equivalent stays, or its rule moves into the contract first.
