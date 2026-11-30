# Arrow principles

Four rules. Cite the rule by name when it changes a design choice.

## 1. Types are sets

`e : T` means `e` is a member of the set `T`. Shrink each set until every
member is legal, and the compiler rejects the bugs before a test runs.

- **No raw primitives in core signatures.** An ID, amount, email, currency, or
  bounded number gets its own type that outside code cannot forge, with one
  parser that is the only way in. Swapped arguments then fail to compile.
- **Parse, don't validate.** Check raw input once, at the boundary, and return
  the narrower type. Core functions take the narrow type and re-check nothing.
- **One lifecycle stage, one type.** Replace a record with a `status` field and
  nullable columns by a closed union whose variants carry exactly the fields
  that exist in that stage. `PaidOrder` has a `paidAt`. `CreatedOrder` has no
  such field to leave null.
- **Compose at the type level.** Make the codomain of step N the domain of step
  N+1, so steps called out of order do not type-check.

Reject: `process(userId: string, orderId: string, amount: int)`. A check such
as `status == "PAID" && paidAt == null`. An alias (`type OrderID string`) that
any caller can cast into.

Do not wrap what has no invariant and no risk of being swapped. A free-text
note is a string.

## 2. Pure functions

Everything a core function reads is a parameter. Everything it produces is in
its return value. Same input, same output.

- **Inputs.** Time, randomness, generated IDs, and configuration arrive as
  arguments. No clock, RNG, environment, global, or singleton read in the core.
- **Outputs.** Return the new value, next state, events, or a typed error. No
  logging, no writes, no mutation of arguments or receivers. A core function
  that returns nothing is a bug.
- **Expected failures are values.** A business rejection is a typed error in
  the return type. Exceptions and panics are for broken invariants only.
- **Data in, not capabilities.** Pass the fetched rows, never a repository, a
  client, or a callback that performs I/O. A closure handed to the core may
  capture values and pure policy only.
- **When the core needs data it cannot know in advance**, split it. A pure step
  decides what is needed, the shell fetches it, a second pure step finishes.
  Pure, then I/O, then pure. Do not thread an interface through the core to
  avoid the split.

Reject: a method that mutates fields on `this` and returns nothing. A price
calculation that calls `now()`. A domain file that imports a database driver,
ORM, HTTP client, or logger.

## 3. Function before algorithm

A function is a set of (input, output) pairs. An algorithm is one way to
compute it. Fix the function before choosing an algorithm.

Declare three signals in code before any body:

- **Type.** The exact `Domain -> Codomain` signature.
- **Value.** Two to five concrete `(input) -> output` pairs in the doc-comment,
  rejected inputs included.
- **Name.** A domain term a domain expert would use. Never `process`,
  `handle`, or `doWork`.

Two bodies that satisfy the same signature, pairs, and invariants are
interchangeable. That is what lets a different session or model write Stage 2.

Reject: handler, service, and SQL written before the types exist. A function
you can only understand by reading its body.

## 4. Zero-mock core tests

A pure function is a lookup table, so testing it needs inputs and an equality
check and nothing else.

- **Build values, call, compare.** No mocking library, fake repository, HTTP
  stub, timer, sleep, or global setup.
- **A needed mock is a design alarm.** Do not add it. Move the I/O to the shell
  and pass its result in as data (rule 2).
- **Test properties, not only examples (Tier 2).** Generate random command
  sequences, valid and invalid, and assert each invariant in the contract after
  every step.
- **Integration tests belong to the shell.** SQL, locking, and transport
  parsing get a few focused tests there. Do not re-run the business-rule matrix
  through them.

Reject: `mockRepo.EXPECT().FindOrder(...)` in a test about discount math. A
domain test with setup and teardown.
