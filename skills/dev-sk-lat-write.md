---
description: "Write records with the lattice CLI: create one or many, update by patch, rename, move to a stage one by one or many at a time, reorder, check a delete with recovery impact, delete to Recovery, restore, duplicate, and merge, then read back"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start lat` if you haven't already.

# Skill: Write Records

Create and change the records of a lattice. Change only what the request names, then read the result back.

# Input

- The lattice and the record type
- The change: the records to create, or the records and the properties to change
- (Optional) The bin: `lattice` (production) or `lattice-dev` (dev data). For a test, use `lattice-dev` and a probe lattice (a name that starts with `CLI Probe`)

# Actions

1. **Read the schema.** Run `lattice describe <lat> --json`. For each property that you write, note its kind and, for a `select`, its option labels. The value form of each kind is in [[dev-knw-lat-model]] § Values by Kind.
2. **Find the record.** For an update, run `lattice records get <lat> <record> --json`. When the name is ambiguous, use the id or the address from `lattice records ls`.
3. **Create.**
   - One record: `lattice records create <lat> <type> "<name>" --set <prop>=<value> --set <prop>=<value> --json`.
   - Many records: `lattice records add <lat> <type> --data '[{"name":"…","<prop>":"…"}]' --json` (JSON rows or CSV text with a header row). A name that exists is skipped and never changed. To create and change records in one step, use the skill [[dev-sk-lat-import]] (`records upsert --data`).
   - A `select` takes the option label. A `relation` takes a record name, id, or address; a `relations` property takes many, separated by `,`.
   - For a value that `--set` cannot say, use `--values '<json>'` with the property names or ids as keys.
   - A relation to a record that does not exist refuses. Add `--create-missing` only when the request asks for new related records.
   - `--stage <set>=<stage>` puts the new record at a stage (with one stage set: `--stage <stage>`).
4. **Update.** `lattice records update <lat> <record> --set <prop>=<value> --json`. The update is a patch: the properties that you do not name stay as they are. `--set <prop>=` clears one value.
5. **Rename.** `lattice records rename <lat> <record> "<new name>" --json`. When the lattice has unique names on, a taken name refuses with `duplicate_name`. `lattice duplicates ls <lat>` lists the names that two or more records share.
6. **Move to a stage.** `lattice stages move <lat> <type> <set> <record> <stage> --json`. Leave out the stage to clear it. For many records: `lattice stages move-many <lat> <type> <set> <stage> <record>… --json`. `--after <record>` and `--before <record>` place the cards in the lane.
7. **Order.** `lattice records reorder <lat> <type> <record>…` puts the named records first in the default order of the table.
8. **Delete.** First run `lattice recovery impact <lat> <record>… --json`: it says what the delete also hides (grid cells, …), or why it is refused, and changes nothing. Then `lattice records delete <lat> <record>… --json` moves the records to Recovery. `lattice records restore <lat> <record> --json` (or `lattice recovery restore <lat> <item>… --kind record`) brings them back whole; `lattice recovery ls <lat>` lists them. Tell the person that a delete goes to Recovery.
9. **Duplicate or merge.** `lattice records duplicate <lat> <record> --json` makes a copy ("<name> copy"). To merge two records, run `lattice records merge <lat> <source> <target> --preview --json` first: the relations, mentions, and cells of the source move to the target, and the source goes to Recovery. A restore does not undo a merge. Run it again with `--yes` (no `--preview`) only when the preview matches the request.
10. **Read back.** Run `lattice records get <lat> <record> --json` for each changed record, and check each value against the request.

Through the NUU MCP, each write step is a write tool (`lattice.records.create`, `lattice.records.add`, …) that runs with `nuu_use_write`; `lattice.recovery.impact` is a read tool.

# Output

- The created or changed records, each with its id and its address
- Each refusal with its code (for example `duplicate_name`, `invalid`, `cross_lattice`) and the value that caused it
