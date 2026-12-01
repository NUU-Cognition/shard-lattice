---
description: "Change the schema of a lattice with the lattice CLI: a whole model from one JSON spec with apply, record types with their properties, kind changes with the loss check, select options, stage sets, table views, grids and their shape, and the README of the lattice"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start lat` if you haven't already.

# Skill: Change the Schema

Add, rename, reorder, and delete the record types, properties, options, stages, views, and grids of a lattice. A schema change can lose data: check the loss before each destructive step.

# Input

- The lattice
- The schema change: what to add, rename, change, or delete
- (Optional) The bin: `lattice` (production) or `lattice-dev` (dev data)

# Actions

1. **Read the schema.** Run `lattice describe <lat> --json`. Keep the current state: you compare it with the result at the end. The description of the lattice is its README for an agent: read it first.
2. **A whole model, or many things at once: `apply`.** Write the record types, their properties and options, the stage sets, and the grids as one JSON spec ([[dev-knw-lat-cli]] § Schema in One Read and One Write; Recipe 12 of [[dev-knw-lat-recipes]]). Run `lattice apply <lat> --spec '<json>' --dry-run` and read the plan: one `+ create` line for each new thing, and each conflict. Then run it with no `--dry-run`. `apply` matches by name (no case), makes only what is missing, and never deletes, renames, or changes a kind, so a second run changes nothing.
   - A conflict (a property or a grid that exists with another kind, target, or axes) refuses before any write. Add `--skip-conflicts` only to apply the rest; change a kind with step 5.
   - A capability that the spec needs and that is off refuses with its name. Add `--capabilities` only when the person asked for that capability.
   - `--descriptions` also sets the descriptions of the record types and grids that exist.
3. **Record types.**
   - Add: `lattice types create <lat> "<name>" --description "<text>" --props "<name>:<kind>, <name>:select(A|B), <name>:relation(<type>)" --json`.
   - Rename: `lattice types rename <lat> <type> "<new name>" --json`. Describe: `lattice types describe <lat> <type> "<text>"`.
   - Delete: run `lattice recovery impact <lat> <type> --kind type` first: it says what goes with the type, or why the delete is refused. Then `lattice types delete <lat> <type> --json`: the type, its records, and what depends on them go to Recovery together.
4. **Properties.**
   - Add: `lattice props add <lat> <type> "<name>" --kind <kind> --json`. A `relation` or `relations` property needs `--relation-to <type>`. A `select` can take `--options "A,B,C"`.
   - Rename: `lattice props rename <lat> <type> <prop> "<new name>" --json`.
   - Reorder: `lattice props reorder <lat> <type> <prop>… --json` (the named properties come first, in this order; the others follow).
   - A date as a grid axis: `lattice props axis <lat> <type> <prop>` (`lattice props axis-candidates <lat>` lists the date properties that can be one).
   - Delete: `lattice props delete <lat> <type> <prop> --json` refuses with `confirm_required`; the values of the property go forever. Pass `--yes` only when the person accepts that loss.
5. **Kind change (loss check).** Run `lattice props kind <lat> <type> <prop> <newKind> --dry-run --json` first. It counts the values that convert, go, or lose a part, with samples `before → after`. Give these counts to the person. Then run the command with no `--dry-run`; when values go, it needs `--yes`. Pass `--yes` only when the person accepts the loss. A headless session never passes `--yes` unless its prompt asks for that exact loss.
6. **Select options.** `lattice options ls|add|rename|remove|set <lat> <type> <prop> …`. A rename keeps the values: the value is the id of the option. Read [[dev-knw-lat-cli]] § Options before a remove or a set.
7. **Stages.** `lattice stages create <lat> <type> "<set>" --stages "A,B,C"` makes a stage set; `stages add`, `edit`, `order`, and `remove` change its stages. `stages delete` and `stages remove` need `--yes`: the stage of each record goes.
8. **Table views and layout.** `lattice views create|update <lat> <type> …` saves a filter, a sort, columns, a group, and a mode (table or board) on a type; `views reorder` orders them. `lattice layout set <lat> <type> …` changes the record table. `lattice layout check <lat> <type>` names each problem of the look of the table (cut text, cut headers, wasted width, tall rows, a table too wide) with its fix, and `lattice layout fit <lat> <type>` writes the fix (`--dry-run` first). The bulk writes (`records upsert`, `records add`, `grids construct`, `sheets paste`) fit the columns with no stored width already; `--no-fit` turns that off. `lattice types card` and `lattice views card` change what a card shows. They change no record.
9. **Grids.** `lattice grids create <lat> "<name>" --axes <type>,<type> --json` makes a grid over two or more record types (`--symmetric` for an A × A grid, `--cell-type <type>` for records in the cells). `lattice grids views create|update|layout` changes its views; `lattice grids direction` changes "Columns in record tables" and "Direction"; `lattice grids edit` changes the description and the axis labels. The cells, a grid from a table, and sheets are in the skill [[dev-sk-lat-grids]].
10. **Grid shape (loss check).** To add, remove, or change an axis, or to change symmetry or one record for each cell, run the command of the group `grids shape` (`add-axis`, `remove-axis`, `change-axis`, `symmetric`, `single`) with `--dry-run --json` first. Give the person what the change touches. Then choose with the person: `--displace` (cells that lose their place go to Recovery as displaced cells), `--place <record>`, or `--keep-both <name>` (a new grid; this grid stays). Pass `--yes` only when the person accepts the change. `lattice displaced ls|plan|restore` brings displaced cells back into a grid.
11. **The README.** When the schema changes the meaning of the lattice, update its description: `lattice description <lat> "<what the lattice is for and what each record type means>"`. The next agent reads it in `describe`.
12. **Check.** Run `lattice describe <lat> --json` again. Compare it with step 1: each requested change is there, and nothing else changed.

Through the NUU MCP, `lattice.apply` and each change are write tools (`nuu_use_write`); `lattice.describe` is a read tool.

# Output

- The schema changes, each with the name and the id of the changed thing
- The loss count of each kind change, and whether the person accepted it
- Each refusal with its code
