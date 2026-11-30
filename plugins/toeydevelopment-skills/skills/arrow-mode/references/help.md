# Arrow help

Answer the user's question from this file and [SKILL.md](../SKILL.md), then
hand them a prompt they can send. Do not start the work. They asked how.

A message that asks for work ("use arrow to add refunds") is not a help
question. Run the workflow.

## What to tell a new user

1. Run `/arrow-mode setup` once per repo. After that, tasks that touch
   business logic route to Arrow without a command.
2. Describe what you want in plain words. Arrow picks the depth.
3. You get asked to approve twice: once for the types and rules, once for the
   logic and its tests. Reply in your own words.

## Word the prompt

Put in:

- **The goal**, in the domain's words. "A paid order can be refunded in parts
  until the refunds reach what was paid."
- **The rules you already know**, edge cases included. "A fully refunded order
  is closed. Refunds on unpaid orders are rejected."
- **What must not break.** "Existing callers of `OrderService.pay` stay as
  they are."
- **Who consumes the result.** "Billing reads refund events from a queue."
  This decides whether events are modelled.

Leave out:

- The track or tier. Classification is Arrow's job, and it is stated back for
  you to correct.
- Types, function names, and the algorithm. Gate 1 is where you review those.
- A list of steps.

## Prompts to hand over

| The user wants to | Prompt |
|---|---|
| Build a feature | `/arrow-mode <goal and rules in plain words>` |
| See only the design first | `/arrow-mode contract <goal>` |
| Fix or change legacy code safely | `/arrow-mode fix <behaviour> in <file>, callers must keep working` |
| Rewrite a module | `/arrow-mode rewrite <module> as contract, pure core, and shell` |
| Continue in a new session | `/arrow-mode` |
| Hand Stage 2 to another model or session | `/arrow-mode core <contract-file>` |
| Change an approved contract | "change the contract: <what and why>" |
| Go faster on small work | "one gate" in the prompt: contract, core, and tests are reviewed together. "no gates" skips both. The default is always two. |
| Stop Arrow from triggering | Delete the `arrow-mode` block from `AGENTS.md` or `CLAUDE.md`. |

## At a gate

- **Gate 1** shows the contract file. Check the states, the example pairs, and
  the open questions. The examples become tests verbatim, so a wrong example
  here is a wrong test later. Answer the open questions, then approve or ask
  for changes.
- **Gate 2** shows the pure logic and its test results. Check that each
  invariant has a property test and that nothing was mocked. Approve to start
  the wiring.

## When a run goes wrong

| Symptom | Say |
|---|---|
| Too much ceremony for the task | "this is Tier 0" or "this is Tier 1" |
| Too little: a lifecycle was missed | "this is Tier 2" |
| It changed a signature after Gate 1 | "restore the contract and report the gap" |
| A core test uses a mock | "move that I/O to the shell and pass the data in" |
| It wrote a design document | "put it in the contract file's doc-comments" |
