---
description: "Read a lattice with the lattice CLI: find it, read its schema and its README in one call, list and filter records, get one record, search, read a grid or a sheet as a table, and read what changed"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start lat` if you haven't already.

# Skill: Read a Lattice

Answer a question from the data of a lattice. This skill only reads: it changes nothing.

# Input

- The lattice: a slug, an id, a v1 address, or a name that `lattice ls` shows
- The question: which records, which properties, which grid
- (Optional) The bin: `lattice` (production, the default) or `lattice-dev` (dev data)

# Actions

1. **Check the login.** Run `lattice whoami --json`. When it exits 1 with `Not signed in`, stop: the person must run `nuu login`. An agent cannot sign in.
2. **Find the lattice.** When you do not know the slug, run `lattice ls --json` and pick the lattice by its name. Keep its slug.
3. **Read the schema.** Run `lattice describe <lat> --json`. Read the description of the lattice first: it is the README of the lattice for an agent. Note each record type with its description and its properties (name, kind, options), its stage sets, the grids with their axes, and the sheets. Use this to choose the names for the next steps. Do not guess a property name. For a lattice that is too large for one read, add `--type <type>`.
4. **Read the records.**
   - All records of a type, in pages: `lattice records ls <lat> <type> --limit 100 --json`. The answer is `{ lattice, type, records, count, cursor, isDone }`. When `isDone` is `false`, read the next page with `--cursor <cursor>`. Each record is `{ _id, name, values }`, with `stages` (`{ <stage set>: <stage> }`) when the type has stage sets; `values` are keyed by property name, with option labels and record names.
   - Only some records: add `--where <prop>=<value>` (repeatable; see [[dev-knw-lat-cli]] § Records and Search), or `--filter '<json>'` for other operators ([[dev-knw-lat-model]] § Table Views, Filters, and Sorts).
   - Order: `--sort <prop>` or `--sort <prop>:desc`. Fewer columns: `--fields <a>,<b>`.
   - Every record of a type in one call: `lattice records export <lat> <type> --json` (or `--format csv`).
5. **Read one record.** Run `lattice records get <lat> <record> --json`. The answer is `{ record: { _id, name, values }, type, idAddress, displayAddress }`. A record is a name, an id, or an address. When two records of different types have the name, add `--type <type>`. Add `--raw` for the stored form: values keyed by property id, with option ids and record ids. `lattice records backlinks <lat> <record> --json` lists what points at the record.
6. **Search.** To find a record by text in any type, run `lattice search <lat> "<text>" --json`.
7. **Read a grid.** Run `lattice grids read <lat> <grid>` for a markdown table: the row records down the side, the column records across the top, the text of each cell. Add `--filled` to keep only the rows and the columns with a cell, `--format csv` for CSV, or `--json` for the ids and the names of each row and column. `lattice grids show <lat> <grid> --json` gives the axes, the cell type, and the views. `lattice grids mentions <lat> <record>` lists the cells whose text mentions a record.
8. **Read a sheet.** Run `lattice sheets show <lat> <sheet> --format markdown` for the sheet as a table with the column letters and the row numbers (`--range A1:D20` for a part). The default list form gives each cell with text, its kind (`text`, `record`, `grid`), and its title. The text of a grid cell comes from its grid.
9. **Read what changed.** `lattice activity <lat> --limit 50` gives the changes in the words of the app, newest first. `lattice events <lat> --since 2h --json` gives the raw events with their kinds and snapshots.
10. **Give the addresses.** For each record in the answer that a person can open, give its `displayAddress` from `lattice records get`, or run `lattice address <lat> record <record id> --json`. Put `idAddress` into a note, and show `displayAddress` to a person.

Through the NUU MCP, each step is a read tool (`lattice.describe`, `lattice.records.ls`, `lattice.grids.read`, …) that runs with `nuu_use_read`.

# Output

- The answer to the question, from the JSON that the commands gave
- The address of each record or grid that the answer names
- No change to the lattice
