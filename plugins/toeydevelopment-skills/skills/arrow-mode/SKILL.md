---
name: arrow-mode
description: >
  Contract-first, pure-core workflow for features and refactors. Writes the
  types and pure Domain -> Codomain signatures first as a compiling contract
  file, then a pure core with zero-mock and property-based tests, then the
  imperative shell, with a human review gate after the contract and after the
  core. Sizes itself to the task so simple CRUD is not over-engineered. Trigger
  when the user invokes /arrow-mode, or asks for type-driven design,
  functional core / imperative shell, "parse, don't validate", typestate, a
  Decider (decide/evolve), making illegal states unrepresentable, or refactoring
  legacy code into a pure core. Not for styling, copy, config, or dependency
  bumps.
---

# Arrow Mode

A function is an arrow from a domain to a codomain. Arrow fixes the arrows
first (types, signatures, example pairs, invariants) in compiling code, fills
in a pure core behind them, then wires I/O around the core.

## Invocation

| Form | Does |
|---|---|
| `/arrow-mode <goal>` | Classify, then run the pipeline from Stage 1. |
| `/arrow-mode` | Find unfinished Arrow work in the repo and say what is next (see Resume). |
| `/arrow-mode setup` | Make this repo route to Arrow by itself. Follow [references/setup.md](references/setup.md). |
| `/arrow-mode help` | Answer from [references/help.md](references/help.md). Edit nothing, run nothing. |
| `/arrow-mode contract <goal>` | Stage 1 only. |
| `/arrow-mode core <contract-file>` | Stage 2 against an existing contract. |
| `/arrow-mode shell <contract-file>` | Stage 3 around an existing core. |

The user never has to name a track or a stage. A goal in plain words is
enough, and between stages "approve", "continue", or a requested change is a
whole prompt. The stage words exist for fresh sessions and for overriding the
classification.

## Invariants

1. **Code is the only spec.** Contracts, example pairs, and invariants live in
   the contract file and its doc-comments. Write no separate design document.
2. **Two gates.** End your turn after Stage 1 and after Stage 2. Only the
   user's explicit approval opens a gate. Green tests, a subagent's report, or
   your own confidence do not. Two gates is the default for every track. Only
   when the user says "one gate" do you run Stages 1 and 2 together and stop
   once, presenting both summaries. Only when the user says "no gates" do you
   skip both. Never choose either yourself, however small the task.
3. **Contract lock.** After Gate 1 the exported types and signatures are
   frozen. A gap found later (missing field, unhandled state, ambiguous rule)
   goes back to the user as a proposed contract change. Never edit a signature
   to make an implementation fit.
4. **The core is pure, and its tests use no test doubles.** No mocks, fakes,
   stubs, containers, clocks, or network in core tests. Needing one means I/O
   leaked into the core; move the I/O to the shell.
5. **The repo's conventions win.** Follow its layout, naming, error and Result
   types, and test runner over anything in the idiom sheets. Name every new
   dependency (a property-testing or Result library) in the Gate 1 summary.
6. **The steps are the todo list.** Copy the numbered steps of the stage file
   into your task list before starting it. A step you do not do stays in the
   list as `skip: <reason>`.
7. **Disk is the handoff.** Every stage leaves the work resumable by a fresh
   session with no chat history. Unimplemented bodies carry the literal marker
   `ARROW-STUB`.

## Step 1: classify

Read the target code, find the language and the build and test commands (an
`arrow-mode` block in `AGENTS.md` or `CLAUDE.md` already lists them), then
pick one track. Open your reply with it in two lines (track, language, commands)
before writing any file. Switch at once if the user disagrees.

| Track | Choose when |
|---|---|
| **Tier 0: not Arrow** | No domain logic to isolate: pass-through CRUD, a listing, a form bound to an endpoint, styling. Say so, then do the task the repo's normal way, rejecting bad input at the boundary. Skip Steps 2 and 3. No gates. |
| **Tier 1: simple** | Stateless logic worth isolating: a calculation, filter, mapping, validation rule, or formatter. No lifecycle. |
| **Tier 2: stateful core** | A lifecycle whose stages carry different data, money or ledger math, authorization or approval, or any rule where a wrong state is costly or irreversible. |
| **Refactor slice** | Changing or fixing legacy code where callers must keep working. Extract a pure core for the touched behaviour only. |
| **Refactor module** | The user asked to rewrite a whole module or service into contract, pure core, and shell. |

New behaviour added beside legacy code is Tier 1 or Tier 2, and the legacy code
stays as it is. Changing what legacy code already does is a refactor slice.
When two tracks fit, take the lighter one. Escalate at Gate 1 if writing the
contract turns up a lifecycle. If the repo has no test runner and the track is
Tier 1 or above, say so in the classification lines and name the runner you
would add.

## Step 2: load

Read these, and nothing else from `references/`:

- [references/principles.md](references/principles.md), the four rules every
  stage enforces.
- The section for your track in [references/tracks.md](references/tracks.md).
- The idiom sheet for the repo's language in `references/idioms/`:
  [go](references/idioms/go.md), [typescript](references/idioms/typescript.md),
  [rust](references/idioms/rust.md), [dart](references/idioms/dart.md),
  [java](references/idioms/java.md), [python](references/idioms/python.md),
  or [generic](references/idioms/generic.md) for anything else.
- The file for the stage you are about to run.

## Step 3: run the pipeline

| Stage | File | Ends with |
|---|---|---|
| 1. Contract | [references/contract.md](references/contract.md) | **Gate 1.** Stop. |
| 2. Pure core and tests | [references/core.md](references/core.md) | **Gate 2.** Stop. |
| 3. Shell and audit | [references/shell.md](references/shell.md) | Completion report. |

A stage is done when its checks ran and passed in this session. Paste the
command and its last lines into the gate summary. If a check cannot run, say
so there instead of claiming it passed.

## Resume

With no contract file named, run `grep -rl ARROW-STUB` over the source tree.
Each hit is a contract waiting for Stage 2. Report what you found and what
comes next, and start only when the user says to.

Given a contract file in a fresh session, decide the stage from disk:

| On disk | Stage |
|---|---|
| `ARROW-STUB` still present in the contract's package | 2 |
| No `ARROW-STUB`, core tests pass, nothing outside tests calls the core | 3 |
| Callers exist | Run the audit in [references/shell.md](references/shell.md) and report. |

The user pointing you at a contract file is their Gate 1 approval of that
file. Running Stage 3 is their Gate 2 approval.

## Delegating a stage

Hand a subagent or another session the paths to
[references/worker-brief.md](references/worker-brief.md), the contract file,
and the idiom sheet. The worker reports to you. You check its diff against the
contract lock, rerun the checks yourself, and present the gate. A worker never
opens a gate.
