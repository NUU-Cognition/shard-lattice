# Lattice

Read, write, and change NUU Lattice data from the terminal with the `lattice` CLI: the data model, every command, the local home, the lattice archive, and the safe ways to use them.

This is the source of the Lattice shard (shorthand `lat`, package `@nuucognition/lattice`). Install the shard into a Flint with `flint shard install @nuucognition/lattice`, and load it with `flint shard start lat`.

The CLI is `apps/cli-lattice` of the Main repo of NUU Cognition, published to npm as `@nuucognition/lattice-cli` (`npm install -g @nuucognition/lattice-cli`, Node.js 24 or newer). The same commands are the tools `lattice.*` of the NUU MCP. The contract is `(Notepad) 013 Lattice Addresses . (Spec) Lattice CLI Contract` of the NUU Lattice Flint.

## Files

| File | Purpose |
|---|---|
| `dev-init-lat.md` | The model in short, the CLI and its install, the local home and the archive, the safety rules, the error codes, the NUU MCP, and the `# Headless` section |
| `knowledge/dev-knw-lat-model.md` | The data model, the places of a lattice, and the value form of each kind |
| `knowledge/dev-knw-lat-cli.md` | Every command, one line each, with the important options |
| `knowledge/dev-knw-lat-recipes.md` | Command sequences for common jobs, the recipes for agents, and the recipes for the terminal |
| `skills/dev-sk-lat-read.md` | Read a lattice |
| `skills/dev-sk-lat-write.md` | Create and change records |
| `skills/dev-sk-lat-schema.md` | Make a model with `apply`, change the schema, with the loss check |
| `skills/dev-sk-lat-grids.md` | Grids and sheets: read, write, construct, lift, sheets to grids |
| `skills/dev-sk-lat-import.md` | Write many records from inline rows, and export them |
| `skills/dev-sk-lat-files.md` | Attach files and images |
| `skills/dev-sk-lat-call.md` | Call any public function |
| `skills/dev-sk-lat-local.md` | The local home, and a whole lattice moved with `export`, `import`, and `upload` |

## Build and Release

Edit the files here. Then run `flint shard build lattice` to build the shard in `Shards/Lattice/`, and `flint shard start lat` to load it. To publish a version, raise `version` in `shard.yaml`, commit, push, and run `flint shard release lattice`.

When the CLI changes, compare `knowledge/dev-knw-lat-cli.md` with `lattice --help` and the help of each group and command. Every command, option, and example must be a real one of the CLI. Run the recipes for agents on dev in a probe lattice after a change.
