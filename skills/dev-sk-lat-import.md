---
description: "Write many records into a record type in one call with lattice records upsert or records add, from JSON rows or CSV text given inline with --data (or from a file in a terminal), keyed by name, and export a record type to JSON or CSV"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start lat` if you haven't already.

# Skill: Import and Export Records

Create or update many records in one step, and read the records of a type in one step. An upsert matches each row to a record by its key: it updates a match and creates a new record for a row with no match. An add only creates: a row whose name exists is skipped.

> [!warning] `--replace` clears the values that the rows lack
> By default, a matched record keeps the values that the row does not have. With `--replace`, a matched record keeps only the values of the row, and each other property is cleared. When `--replace` clears a value, the command needs `--yes`. Pass `--replace` and `--yes` only when the request asks for that loss.

# Input

- The lattice and the record type
- The rows: a JSON array of objects (`[{"name":"Jane","Role":"Lead"}]`) or CSV text with a header row, keyed by the property names of the type, with a `name` column and an optional `_id` column
- (Optional) The key: `name` (the default) or another column (`--key <column>`)
- (Optional) The bin: `lattice` (production) or `lattice-dev` (dev data)

# Actions

1. **Read the schema.** Run `lattice describe <lat> --json`. Make sure that each column is a property of the type, or `name`. Write each value in the form of its kind ([[dev-knw-lat-model]] § Values by Kind): a `select` by option label, a `relation` by record name, a `date` as `YYYY-MM-DD`.
2. **Choose the command.**
   - Only new records, and never a change to a record that exists: `lattice records add <lat> <type> --data '<rows>'`. A name that exists is skipped; a row that does not fit fails with its reason, and the other rows are written.
   - New records and changes to records that exist: `lattice records upsert <lat> <type> --data '<rows>'`.
3. **Give the rows inline.** `--data` takes the rows themselves: JSON when the text starts with `[` or `{`, else CSV (`--format json|csv` decides otherwise). In a terminal, `--file <path>` reads the same rows from a file; through the NUU MCP, only `--data` works. Keep a copy of rows that you made in the scratch folder of the session.
4. **Make the related records first.** A relation names a record by name. A missing related record refuses the row. Make the related records first (`lattice records add <lat> <related type> --data '<rows>'`), or add `--create-missing` only when the request asks for new related records. A `--dry-run` refuses a missing related record also with `--create-missing`.
5. **Match by id when names repeat.** A row with an `_id` column updates that record by id; a row with no `_id` matches by name. When a name matches two records, or repeats in the rows, the upsert refuses with the ids: then add an `_id` column. To change records that exist, start from `lattice records export <lat> <type> --format csv --with-id`.
6. **Dry run.** Run `lattice records upsert <lat> <type> --data '<rows>' --dry-run --json`. It maps the rows to the properties and shows the first rows, and it writes nothing. Fix each column that does not map.
7. **Try it on dev first** when the import is large or new: run the same import with `lattice-dev` into a probe lattice with the same types.
8. **Import.** Run the command with no `--dry-run`, with `--json`. The upsert prints `Created N, updated M`. Its JSON answer is `{ type, rows, matched, created, ids, dryRun, unknown, skipped }`: `rows` given, `matched` existing records (updated), `created` new records, `ids` of each written record, `unknown` columns that match no property, and `skipped` rows (for example a row with no name).
9. **Read back.** Run `lattice records ls <lat> <type> --fields <a>,<b> --limit 100 --json` and check some rows against the request.
10. **Export.** To read every record of a type in one call, run `lattice records export <lat> <type> --json` (or `--format csv`; `--fields a,b` for some properties; `--with-id` for the `_id` column).

Through the NUU MCP, `lattice.records.add` and `lattice.records.upsert` are write tools with the input key `data`; `lattice.records.export` is a read tool.

# Output

- The counts: rows given, records created, records updated (`matched`), skipped rows
- Each unknown column and each skipped or failed row, or the refusal with its code and its message
- For an export: the count of records and the format
