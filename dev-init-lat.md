---
required-reading:
  - "[[dev-knw-lat-model]]"
  - "[[dev-knw-lat-cli]]"
---

# Lattice

NUU Lattice (written **Λ**) is the data substrate of NUU Cognition: typed record types, records, and grids of markdown cells. The `lattice` CLI reads, writes, and changes any lattice online. It calls the Lattice backend (Convex) directly, with the NUU login and the access of the person. The same commands are the tools `lattice.*` of the NUU MCP (§ Through the NUU MCP). The CLI also keeps lattices on this machine with no account (the local home), and moves a whole lattice as one file (`export`, `import`, `upload`). This shard teaches an agent the model, the commands, and the safe ways to use them.

## Required Reading

| File | Why |
|---|---|
| [[dev-knw-lat-model]] | The model, the value form of each kind, the filter and automation JSON, access, addresses, and limits |
| [[dev-knw-lat-cli]] | Each command of the CLI, one line each, with the important options |

Read [[dev-knw-lat-recipes]] too before a job that it covers: a probe lattice, a kind change, an import, a grid cell, a capability, an automation, a restore, a domain model with `apply`, many records with `--data`, a grid from a table, a grid read as a table, a sheet turned into a grid, a delete check, a local lattice that goes to the cloud, or a copy of a whole lattice.

## The Model

A lattice is a container. Everything below belongs to one lattice, and lattices are isolated from each other.

| Term | Meaning | Code name (function paths) |
|---|---|---|
| Lattice | A container with an owner org, a name, a slug, and a set of capabilities | `lattices` |
| Record type | A name, a description, and an ordered list of properties. Its rows are the records | `entityTypes` (`typeId`) |
| Record | One row of a record type. Its name is its display identity | `entities` (`entityId`) |
| Property | A typed field of a record type. Its kind decides the value form | `properties` |
| Kind | `text`, `markdown` ("Rich text"), `number`, `date`, `boolean`, `select`, `url` ("Web address"), `relation`, `relations`, `file`, `image` | `kind` |
| Option | One choice of a `select` property. The stored value is the id of the option | `optionsTypeId` |
| Stage set, stage | An ordered set of stages on a record type. A record is at zero or one stage of each set | `stageSets`, `stages` |
| Grid | A relation over two or more record types (the axes). Each tuple of records is a cell | `grids` |
| Cell | Markdown text bound to one record for each axis of a grid | `cells` |
| View | A way to show a grid: which axes are rows and which are columns. It never changes a cell | `views` |
| Table view | A saved filter, sort, group, column set, and mode (table or board) on a record type | `tableViews` |
| Sheet | A free grid of positions; each cell has its own kind and format | `scratchpads` |
| Automation | A trigger, optional conditions, and an ordered list of actions | `automations` |
| Webhook, inbound hook | A signed delivery of events out; a tokened URL that takes events in | `webhooks`, `inboundHooks` |
| API key | A hashed key with the scopes `read` and `write` for the REST API | `apiKeys` |
| Share | The access of one invited person: `viewer` or `editor` | `latticeShares` |
| Recovery | The deleted objects and the displaced cells of a lattice | `recovery`, `displaced` |
| Event | One row for each data change. Automations and webhooks consume events | `events` |
| Address | The v1 address of a lattice, a grid, a record type, or a record | `addresses` |

**Vocabulary.** To a person, say "record type" and "record". Never say "entity" or "entity type" in text for a person. The code names stay in function paths and JSON: `entities:update`, `typeId`, `entityId`. The interface labels of the kinds are "Rich text" for `markdown` and "Web address" for `url`.

## Lifecycle: Live, Deleted, Restored, Deleted Forever

A record, a record type, a grid, and a sheet have one lifecycle. A delete is not the end.

```
live ──delete──▶ deleted (in Recovery) ──restore──▶ live
                        │
                        └──purge (--yes)──▶ gone forever
```

| State | Meaning | Commands |
|---|---|---|
| live | The object shows in the app and in each read | `recovery impact` (what a delete also hides), `records delete`, `types delete`, `grids delete`, `sheets delete`, `options remove` |
| deleted | The object and what depends on it are hidden. Nothing is lost | `records restore`, `recovery restore`, `recovery purge --yes` |
| gone forever | The data is destroyed. It cannot be undone | — |

A lattice has no Recovery: `lattice delete <lat> --yes` destroys it at once. A change of the axes of a grid moves the cells that lose their place to Recovery as displaced cells.

## The CLI

**Install.** On a machine with Node.js 24 or newer: `npm install -g @nuucognition/lattice-cli`. When npm does not have the package yet, use a checkout of the NUU monorepo: `ndv use lattice prod` links the build of the checkout. Then sign in one time with `nuu login`, `flint login`, or `ops login`: the three commands write the same sign-in (`~/.nuucognition/auth.json`). `lattice --version` prints the version.

| Bin | Data | Login | On the machine |
|---|---|---|---|
| `lattice` | Production: the data that people use | `nuu login` (or `flint login`, `ops login`) | The npm package, or a checkout |
| `lattice-dev` | The dev deployment: test data | `nuu-dev login` | A checkout of the NUU monorepo only |

- Every command takes `--json`. With `--json`, stdout holds exactly one JSON document. An error goes to stderr as one document `{ "ok": false, "error": { "code": "…", "message": "…", "hints"?: […] } }`. Without `--json`, an error is one line `error <code>: <message>` on stderr, with the hints below it.
- Exit codes: `0` success; `1` the backend refused or the command failed; `2` a usage error (a wrong flag or argument, or a missing `--yes`).
- A lattice argument `<lat>` is a slug, an id, a name, or a v1 address. A record type, a property, a record, or a grid is a name (exact, case-insensitive), an id, or a v1 address. Quote a name with spaces.
- `lattice describe <lat> --json` gives the whole schema in one read: the description of the lattice (its README for an agent), the capabilities, the record types with their properties and options, the stage sets, the grids, and the sheets. Read it before you write. `lattice apply <lat> --spec '<json>'` makes the missing parts of a schema from one spec of the same shape.
- Each command that takes data has an inline option: `--data` (rows), `--spec` (a JSON spec), `--cells` (cells), `--table` (a CSV table), `--text` (CSV text, or the text of a file). `--file <path>` is the terminal form of the same data.
- The friendly commands cover the common work. `lattice call <path> --args '<json>'` calls any public function, and `lattice fns [<filter>]` lists each public function, its kind, and its arguments.
- Not signed in: the CLI exits 1 with `error auth_required: Not signed in. Run: nuu login` (`nuu-dev login` for `lattice-dev`). An agent cannot sign in: ask the person, or return the blocker.
- `LATTICE_CONVEX_URL` replaces the deployment of the bin. It takes only a Convex cloud deployment or a local backend; another URL refuses with `unsafe_url`. Use it only when the person names another deployment.
- `--local` (or `LATTICE_HOME=local`) runs a command on the local home of this machine in place of the cloud. `lattice export`, `import`, and `upload` move a whole lattice as one file. See § The Local Home and the Archive.

## The Local Home and the Archive

- **The local home** keeps lattices on this machine only: one local backend for all the local lattices, with no sign-in, no NUU account, and no org (the owner of each local lattice is `local`). `lattice local start` creates it on the first run. Then each command takes `--local`: `lattice --local ls`, `lattice --local create "Notes"`. `lattice local status` shows the folder, the state, and each version; `lattice local backup`, `backups`, and `restore` keep its data.
- **The local home needs a checkout.** It pushes the Lattice functions from `apps/nuu-lattice` of a checkout of the NUU monorepo. The npm package has no functions: `lattice local start` refuses with `local_no_source` and makes nothing. Then use the cloud, or ask the person for a checkout.
- **The archive** is one JSON file that holds one whole lattice: the schema, the records with their values and stages, the grid cells, and the sheet text, with names in place of ids. `lattice export <lat> --out <file>` writes it. `lattice import <file>` makes a new lattice from it. `lattice upload <local lattice>` copies a lattice of the local home to the cloud in one step. An import never changes a lattice that exists, and an upload keeps the local lattice.
- **An archive leaves things out.** It has no files of file properties, no table views or grid views, no automations, webhooks, inbound hooks, API keys, or shares, no event history, and nothing from Recovery. The field `leftOut` of the file names each one. Tell the person what a copy loses before the export.
- **Private data.** The home folder (`~/.nuucognition/lattice/local`) and each archive file hold the data of the person. Keep them out of a Flint, out of Git, and out of a message. Write an archive into the scratch folder of the session.

## Safety Rules

1. **Use `--json` when you parse the output.** Read the human form only to show it to a person.
2. **Read before you write.** Run `lattice describe` and `lattice records get` first. Resolve each name to one thing. An ambiguous name refuses with `invalid` and names the count: then use the id or the address.
3. **Write the smallest change.** `lattice records update <lat> <record> --set <prop>=<value>` changes only the properties that you name. Do not send all the values of a record again.
4. **`--yes` only for a loss that the person asked for.** These commands refuse without `--yes` (`confirm_required`, exit 2) and name what goes: `lattice delete`, `recovery purge`, `displaced remove`, `props delete`, `props kind` when values go, `stages delete`, `stages remove`, `records merge` (a restore does not undo it), `records upsert --replace` when it clears values, `grids shape …` when cells move, and on a sheet `sheets clear`, `sheets delete-rows`, `sheets delete-columns`, `sheets resize` (smaller), and `sheets join` (into a record cell) when text goes. Read the loss in the refusal (or in `--dry-run`, `--preview`, and `recovery impact`) first, and tell it to the person.
5. **A delete is not the end.** `delete` moves an object to Recovery, and `restore` brings it back whole. Run `lattice recovery impact <lat> <thing>` before a delete: it names what the delete also hides. Only "delete forever" (`lattice delete`, `lattice recovery purge`, `lattice displaced remove`) destroys data, and it cannot be undone.
6. **Experiments go into a probe lattice.** Make a lattice whose name starts with `CLI Probe`, do the test there, then delete it forever. Never write to the Demo lattice or to a lattice of another person unless the person asked for that write.
7. **`lattice` writes production data.** Use `lattice-dev` for tests and for checks of a new command when the machine has it (a checkout). With only the npm package, do a test in a probe lattice of production (rule 6), and delete it after the test.
8. **Never print a token.** The CLI never prints one. Do not put a token or an API key into a command, a note, a commit, or a result.
9. **Your access is the access of the person.** A lattice that the person cannot read answers `not_found`, the same as a missing lattice.
10. **Read in pages.** A read stops at 3500 rows or 12 MB with `too_large`. Use `--limit` and `--cursor` on `lattice records ls`.
11. **Name the place.** A command with `--local` reads and writes the local home, not the cloud. Say in each answer which place you read or changed: the local home, production, or dev.

## Error Codes

| Code | Meaning | What to do |
|---|---|---|
| `usage` | A wrong flag or argument, a missing file, or a kind flag of `call` that the catalog contradicts (exit 2) | Run the command with `--help` |
| `unsafe_url` | `LATTICE_CONVEX_URL` is not a Convex cloud deployment or a local backend (exit 2) | Unset it, or ask the person |
| `confirm_required` | The command destroys data and has no `--yes` (exit 2) | Read the loss in the message; pass `--yes` only when the person accepts it |
| `auth_required` | Not signed in | Ask the person to run `nuu login`, `flint login`, or `ops login` (or `nuu-dev login` for `lattice-dev`) |
| `not_found` | The thing does not exist, or you have no access | Check the ref with `lattice describe` or `lattice resolve` |
| `invalid` | A wrong argument or value, or an ambiguous name | Read the message; use an id or an address |
| `invalid_args` | The `--args` of `lattice call` do not match the function | Read the args of the function in `lattice fns <path>` |
| `function_not_found` | `lattice call` names no public function | Run `lattice fns` |
| `duplicate_name` | The lattice has unique names on, and the name is taken | Use another name, or update the record that has it |
| `cross_lattice` | The value points at a thing of another lattice | Use a record of the same lattice |
| `collision` | Two things want one place (for example a cell of a grid) | Read the message; move or merge first |
| `constraint` | A rule of the model refuses the write | Read the message |
| `too_large` | The read or the write is above the budget | Use pages, or write in smaller parts |
| `in_use` | The thing is still in use (for example an option with values) | Move the values first, or use `--yes` when the command offers it |
| `capability-disabled` | The capability of the command is off in this lattice (for example Automations) | Ask the person, or run `lattice capabilities <lat> --on <id>` when the request includes that |
| `unauthenticated` | The login is missing or expired | Ask the person to run `nuu login` (or `flint login`, `ops login`) |
| `network` | The CLI did not reach the backend | Try again; check the network |
| `embed_unsupported` | Through the NUU MCP: a local file, a local folder, or a command that needs the terminal (exit 2) | Use the inline option (`--data`, `--text`, `--spec`, `--cells`, `--table`), `files add` in place of `files upload`, or `files url` in place of `files download` |
| `local_missing` | This machine has no local home yet | Run `lattice local start` when the person wants a local home |
| `local_no_source` | This CLI has no Lattice functions to push (the npm package), so it cannot make or fill a local home | Use the cloud, or the CLI of a checkout of the NUU monorepo |
| `archive_newer` | The archive file has a newer format than this CLI reads | Update the Lattice CLI |
| `import_incomplete` | An import stopped after it made the new lattice (an error with its own code keeps that code and gets the same hint) | Read the hint: it names the lattice that stays. Delete that lattice, fix the cause, and import again |

## Through the NUU MCP

The same commands are tools of the NUU MCP (`mcp.nuucognition.com`) for Claude, ChatGPT, and Grok. The gateway runs each command in-process for the signed-in person, with the access of that person.

- **Start.** Read `nuu_start` with `{"app": "lattice"}`. Find a tool with `nuu_tool`. Run a read tool with `nuu_use_read` and a write tool with `nuu_use_write`. A read run refuses each write before the network call.
- **Tool names.** `lattice.<group>.<verb>` for a command of a group (`lattice.records.upsert`, `lattice.grids.read`, `lattice.sheets.make-records`), and `lattice.<command>` for a command with no group (`lattice.describe`, `lattice.apply`, `lattice.search`). The description, the arguments, the options, and the examples of a tool are the help of its command.
- **Input keys.** The arguments and the options of the command in camelCase: `lattice`, `type`, `record`, `createMissing`, `dryRun`, `headerRow`. A flag is `true` or `false` (`false` gives the `--no-` form when the command has one). A repeatable option (`set`, `where`, `sort`) and a list argument (`records`, `items`) are arrays. A JSON input (`data`, `cells`, `spec`, `values`, `filter`) can be the object or the array itself: the gateway sends its JSON text. Add `"json": true` to get the `--json` document of the command. An unknown key refuses with `usage` and lists the keys of the tool.
- **No local files.** The gateway refuses a local file or folder (`--file`, `--out`) and the commands `login`, `files upload`, and `files download` with `embed_unsupported`. Give the data inline: `--data` (records), `--text` (sheet paste, files add), `--spec` (apply, automations), `--cells` (grids write, sheets write), `--table` (grids write, grids construct). Use `files add` and `files url` for files.
- **The same rules.** Read with `lattice.describe` first, write the smallest change, and pass `yes` only for a loss that the person asked for.
- **Terminal only.** The local home (`lattice local …`) and the archive commands (`export`, `import`, `upload`) refuse with `embed_unsupported`: the gateway runs on a server, with no local home and no local files.

# Headless

A headless or subagent Orbh session has no person at the terminal. It loads this init with `flint shard start lat`. The rules above do not change. In particular, a headless session never passes `--yes` unless its prompt asks for that exact loss, it writes to production (`lattice`) only when its prompt names production, and it uses the local home (`--local`, `lattice local …`) only when its prompt names the local home. It never runs `lattice local restore` unless its prompt asks for that restore.

## Interaction Model

| Interactive | Headless |
|---|---|
| Ask the person before a write to a lattice of another person | Write only to the lattices that the prompt names |
| Show the loss count and ask before `--yes` | Do not pass `--yes`. Put the refusal and its count in the result |
| Ask the person to run `nuu login` | Return the blocker: "Not signed in. Run: nuu login" |
| Show the result in a table | Put the changed things with their addresses in the result |

## Orbh Interface Keys

Report progress with `flint orbh session set <key> <value>`. The dispatcher and the operator read the keys on the Page and in `flint orbh active`.

| Key | Type | Description | When to update |
|---|---|---|---|
| `phase` | string | The current phase of the work | At each change of phase |
| `progress` | string | The count of the done steps, for example `40/120 records` | During a long write or import |
| `blockers` | string | What stops the work, or `none` | When a refusal or a login stops the work |

### Phase Values

| Phase | Meaning |
|---|---|
| `reading-lattice` | `describe`, `records ls`, and other reads |
| `changing-schema` | Record types, properties, options, stages, views, grids |
| `writing-records` | Creates, updates, deletes, stage moves |
| `importing` | A bulk upsert or a file upload |
| `verifying` | Reading back what the session wrote |
| `blocked` | A login, an access refusal, or a loss that needs a person |
| `complete` | The work is done; the result is next |

## Result Delivery

End the turn with `flint orbh session return --finish "<result>"` (or `--await` when the dispatcher asked for follow-up). The result names the lattice and the bin (`lattice` or `lattice-dev`), each thing that the session made or changed with its address, the counts, and each refusal with its code. A subagent that is blocked puts the blocker and the exact question in the result.

# What Is Here

`flint shard start lat` lists each skill and each knowledge file with its description. Each job is one skill; a job with a person gate is a skill with a stop before `--yes`, so the shard has no workflow. The shard makes no Mesh artifact and has no template: the data lives in Lattice.

- **Skills:** read ([[dev-sk-lat-read]]), write records ([[dev-sk-lat-write]]), change the schema ([[dev-sk-lat-schema]]), grids and sheets ([[dev-sk-lat-grids]]), many records ([[dev-sk-lat-import]]), files ([[dev-sk-lat-files]]), any function ([[dev-sk-lat-call]]), and the local home and the archive ([[dev-sk-lat-local]]).
- **Knowledge:** the model ([[dev-knw-lat-model]]), each command ([[dev-knw-lat-cli]]), and the recipes ([[dev-knw-lat-recipes]]).
