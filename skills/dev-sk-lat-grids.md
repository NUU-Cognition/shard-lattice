---
description: "Work with grids and sheets with the lattice CLI: read a grid as a table, write many cells, make a grid from a table, make a record from a cell, fill the cells with records of the cell type, read and write a sheet, and turn a sheet into records, titles, and a grid"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start lat` if you haven't already.

# Skill: Grids and Sheets

A grid holds the facts that sit between records: one markdown cell for each tuple of records, one record for each axis ("Jane Smith × Design: Expert"). A sheet is a free table where a person starts; its titles turn a part of it into a grid. Use this skill to read and write that structured text. The model is in [[dev-knw-lat-model]] § Grids, Cells, and Views and § Sheets; the commands are in [[dev-knw-lat-cli]] § Grids and § Sheets; Recipes 14 to 17 of [[dev-knw-lat-recipes]] show each path.

# Input

- The lattice, and the grid or the sheet (a name or an id)
- The job: read, write cells, make a grid from a table, make records from cells, or turn a sheet into a grid
- (Optional) The bin: `lattice` (production) or `lattice-dev` (dev data)

# Actions

1. **Read the schema.** Run `lattice describe <lat> --json`. Note each grid with its axes (record types, in order) and its cell type, and each sheet. The capability "Grids" must be on for a grid, and "Sheets" for a sheet and for `grids construct`.
2. **Read a grid.** Run `lattice grids read <lat> <grid>`: a markdown table with the row records down the side, the column records across the top, and the text of each cell. Add `--filled` to keep only the rows and the columns with a cell, `--format csv` for CSV, `--json` for the ids and the names of each row and column, and `--view <view>` (or `--rows` and `--columns`) for another layout. `lattice grids cells <lat> <grid> --json` gives the stored cells as a list.
3. **Write cells.**
   - Many cells: `lattice grids write <lat> <grid> --cells '[{"at":["<record of axis 0>","<record of axis 1>"],"content":"<markdown>"}]'`. An empty `content` clears the cell. `[<name>](entity:<record id>)` in the text mentions a record.
   - A table, for a grid of two axes: `lattice grids write <lat> <grid> --table $'<corner>,<col 1>,<col 2>\n<row 1>,<text>,<text>'`. An empty table cell changes nothing unless `--clear-empty`. `--transpose` swaps the axes of the table.
   - Run `--dry-run` first for a large write. A record name that does not exist refuses before any write and names it: add `--create-missing` only when the new records are part of the request.
   - One cell: `lattice grids set <lat> <grid> "<markdown>" --at "<record>,<record>"`.
4. **Make a grid from a table.** Run `lattice grids construct <lat> "<grid name>" --rows-type <type> --columns-type <type> --table '<csv>'`. The first row gives the column records, the first column the row records, and the inside the cells. A type or a record that exists is found by name; the others are made. `--column-groups a,b,…` adds a third axis.
5. **Make a record from a cell.** Run `lattice grids lift <lat> <grid> --at "<record>,<record>" --type <type>`: a record of the type gets the text of the cell as its name, and the cell then points at it ("Make a <Type> from this text"). With no `--type`, the cell type of the grid is used; a grid with no cell type needs `--type` of a type that exists.
6. **Records in the cells (Cell types).** When the grid has a cell type (`lattice grids cell-type <lat> <grid> <type>`), its records sit in the cells: `lattice grids add <lat> <grid> "<name>" --at … --set <prop>=<value>` makes one in a cell, `grids place` and `grids unplace` move one in and out, and `grids occupancy` shows the cells with two or more records and the records with no place.
7. **Read a sheet.** Run `lattice sheets show <lat> <sheet> --format markdown` (`--range A1:D20` for a part). The list form (the default, or `--json`) gives each cell with text, its kind (`text`, `record`, `grid`), and its title. A grid cell gives the text of its grid.
8. **Write a sheet.** `lattice sheets write <lat> <sheet> --cells '{"A1":"Task","B1":"Owner"}'` writes many cells; `lattice sheets paste <lat> <sheet> A1 --text '<csv>'` writes a block from CSV text. A write to a grid cell writes its grid. `lattice sheets clear <lat> <sheet> <range>` clears text: it names the cells and needs `--yes`.
9. **Turn a sheet into records and a grid.**
   - Make the records of the column titles: `lattice sheets make-records <lat> <sheet> <range> --type <type> --heads column` (or `--new-type <name>`; with no type option, the CLI uses the type of `sheets suggest-type`).
   - Make the records of the row titles: the same with `--heads row`. Now the cells between the titles are grid cells, and their text moves into the grid of the region (named after the axes, for example "Room × Day").
   - Read the regions: `lattice sheets regions <lat> <sheet> --json` gives each region with its cell range, its axes, its grid (name and id), and its titles. Rename the grid by its id with `lattice grids rename`.
   - To show a grid that exists, run `lattice sheets bind <lat> <sheet> <region> --grid <grid>` (`sheets region-grids` lists the grids with the same axes). A bind moves no cell.
   - To make a separate grid from a table on the sheet and keep the sheet as it is, run `lattice sheets construct <lat> <sheet> --header-row <n> --header-col <letter> --name "<grid name>"` after `make-records` on one header cell or more of each header.
10. **Change the structure with care.** `lattice sheets delete-rows`, `delete-columns`, `resize` (smaller), and `join` (into a record cell) need `--yes` when text goes; read the refusal first and tell the person what goes. A grid cell keeps its text in its grid. A change of the axes of a grid (`grids shape …`) is in the skill [[dev-sk-lat-schema]].
11. **Read back.** Run `lattice grids read <lat> <grid> --filled` or `lattice sheets show <lat> <sheet> --format markdown`, and check the cells against the request.

Through the NUU MCP, `lattice.grids.read`, `lattice.grids.cells`, `lattice.sheets.show`, and `lattice.sheets.regions` are read tools; the writes are write tools. Give each table and each list of cells inline (`table`, `cells`, `text`): `--file` is refused there.

# Output

- The grid or the sheet that changed, with its id and its address (`lattice address <lat> grid <grid> --json`)
- The count of the cells written or cleared, and each record that the command made
- Each refusal with its code and its message (for example `not_found` for a missing record name, `confirm_required` for a loss of text)
