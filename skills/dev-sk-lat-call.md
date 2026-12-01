---
description: "Call any public Lattice function with lattice call when no friendly command does the job: find it in lattice fns, build the args from its validator, read first, then write"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start lat` if you haven't already.

# Skill: Call a Function

Use `lattice call` to reach a public function of the Lattice backend that no friendly command covers. The call runs with the access of the person, as each friendly command does.

# Input

- The job: what to read or change
- The lattice
- (Optional) The bin: `lattice` (production) or `lattice-dev` (dev data)

# Actions

1. **Look for a friendly command first.** Check [[dev-knw-lat-cli]]. A friendly command resolves names and parses values for you. Use `lattice call` only when no command fits.
2. **Find the function.** Run `lattice fns <word> --json` (for example `lattice fns grids`). Each row gives the path `<module>:<function>`, the kind (`query`, `mutation`, or `action`), and the args validator.
3. **Get the ids.** Function args take ids, not names. Get them from `lattice describe <lat> --json`, or from `lattice resolve <address>`.
4. **Read first.** When the module has a query for the same thing, call it first to see the current state: `lattice call <module>:<query> --args '<json>' --json`.
5. **Call.** Run `lattice call <path> --args '<json>' --json` (`--args` is a JSON object, `-` for stdin, or `@file.json`). The CLI takes the kind from the catalog. A kind flag that the catalog contradicts refuses with `usage` and names the real kind: add `--query`, `--mutation`, or `--action` only when the catalog has no row for the path.
6. **Check the answer.** A refusal comes as `{ "ok": false, "error": { "code", "message" } }` on stderr with exit 1. Read the code ([[dev-init-lat]] § Error Codes). Do not retry a refused write with other args by guessing: read the validator again.
7. **Read back** with the query of step 4.

Through the NUU MCP, `lattice.call` is a write tool (`nuu_use_write`), also for the path of a query, and `lattice.fns` is a read tool. `--args` takes the JSON object inline there: `-` and `@file.json` need stdin or a local file.

# Output

- The path and the args of the call
- The answer, or the refusal with its code
- What changed, with the address of each changed thing
