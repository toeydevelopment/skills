# Stage 3: imperative shell and audit

Connect the approved core to transport, storage, and side effects. The core
and contract files do not change in this stage.

## Steps

1. **Read the contract and the repo's existing shell.** Copy how the repo
   already writes handlers, repositories, transactions, migrations, and error
   responses. Arrow adds no framework.

2. **Parse at the edge.** In the outermost handler, turn the raw payload into
   value types and a command or function input, once. Reject malformed input
   with the transport's error before opening a transaction. Capture the impure
   values here (`now`, new IDs, configuration) and pass them in.

3. **Keep wire and storage shapes in the shell.** Request and response DTOs
   and row structs live here with their JSON, SQL, and ORM tags. Map them to
   and from domain types explicitly.

4. **Load strictly.** Mapping a stored row to a typestate goes through the
   same parsers. A row that fits no state is an error to surface, never a
   default to fill in.

5. **Run the cycle.** For a stateful write:

   `begin -> load state -> core -> persist -> commit`

   With a Decider, the core step is `decide`, then a fold of `evolve` over the
   events it returned. Map each domain error to a transport error.

   - **Concurrency.** Use the repo's existing mechanism. If it has none and two
     writers can race, propose optimistic locking (`WHERE version = ?`, retry
     or conflict on zero rows). It needs a schema change, so get the user's
     approval before writing the migration.
   - **Events.** If something outside the transaction consumes them, write
     them to an outbox table in the same transaction. Otherwise skip the
     outbox.

6. **Side effects stay here.** Logging, metrics, external calls, publishing.

7. **Test the shell lightly.** A few integration tests in the repo's style for
   what the core cannot cover: the parser wiring, the row mapping round trip,
   the conflict path. Do not replay the business rules.

## Audit

Run every line. A failed line is fixed, or reported as an exception for the
user to accept.

**Types**
- [ ] No core signature takes a raw primitive for an ID, amount, or status.
- [ ] Outside the domain package, a value type can be built only through its
      parser, within what the language allows (see the idiom sheet's limits).
- [ ] Tier 2: no status field paired with nullable stage-dependent fields.
- [ ] The contract doc-comments still match the behaviour.

**Purity**
- [ ] The purity grep from the idiom sheet prints nothing for core files.
- [ ] No serialization, SQL, or ORM tag on a domain type.
- [ ] No core function mutates an argument or returns nothing.

**Tests**
- [ ] Core tests use no test doubles.
- [ ] Every documented example pair has a test.
- [ ] Tier 2: every numbered invariant has a property test.

**Shell**
- [ ] Raw input is parsed once, at the edge.
- [ ] Row-to-state mapping rejects rows that fit no state.
- [ ] Racing writers are handled, or the gap is reported.
- [ ] `ARROW-STUB` appears nowhere.
- [ ] Build, lint or type-check, and the full test suite pass.

## Completion report

Shell files written or changed, the audit with any exceptions, deleted files
and tests (refactor tracks), and the final build and test commands with their
last lines.
