# Setup: route this repo to Arrow

After setup the user stops typing `/arrow-mode`. The repo's own agent
instructions send the right tasks here, in every harness that reads them, and
they record the commands so no session has to rediscover them.

## Steps

1. **Pick the file.** Use `AGENTS.md` if it exists, else `CLAUDE.md` if it
   exists, else create `AGENTS.md`. If `CLAUDE.md` exists and does not mention
   `AGENTS.md`, write the block to `CLAUDE.md`.

2. **Find the facts.** From the repo, not from memory:
   - Language, and the idiom sheet that matches it.
   - Where domain code lives. If there is no such place yet, propose one.
   - The type-check command, the test command for one file, and the full
     check. Run each once to confirm it works.
   - The property-testing and Result libraries already installed, or `none`.

3. **Write the block.** Replace an existing block between the markers. Add
   nothing outside them.

   ```markdown
   <!-- arrow-mode:start -->
   ## Arrow

   Use the `arrow-mode` skill when a task adds or changes a business rule, a
   calculation, a validation, or a state transition, or refactors code that
   mixes such logic with I/O. Work directly, without it, for styling, copy,
   config, dependency bumps, and pass-through CRUD.

   - Language: <language> (idiom sheet: <name>)
   - Domain code: <path>
   - Type-check: `<command>`
   - Test one file: `<command>`
   - Full check: `<command>`
   - Property tests: <library or none>
   - Result type: <library, the repo's own type and its path, or none>
   <!-- arrow-mode:end -->
   ```

4. **Report.** Show the block and the file it went into. Say that deleting
   the block turns routing off, and that `/arrow-mode setup` refreshes it.

Do not start any Arrow work in the same turn.
