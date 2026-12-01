---
description: "Every command of the lattice CLI, one line each, grouped, with the important options: the bins, the global rules (--json, refs, values, inline data, errors, exit codes, addresses), lattices, describe and apply, fns and call, record types, properties, options, stages, table views, layout, grids (read, write, construct, lift, place, format, direction, shape, views, mentions, links), sheets (cells, records and titles, regions, rows and columns, joins, format, layout), records and search, files, addresses, automations, webhooks, inbound hooks, keys, shares, Recovery, displaced cells, duplicate names, activity, events, the local home, and export, import, and upload"
---

# Knowledge: The lattice CLI

Each command of the `lattice` CLI, one line each, with its important options. The model behind the commands is in [[dev-knw-lat-model]]; command sequences for common jobs are in [[dev-knw-lat-recipes]]. The help of the CLI is the truth: add `--help` to a command for all its arguments, options, and examples, or to a group for its commands (`lattice grids --help`).

The examples use the lattice `acme-crm` with the record types `Person`, `Company`, and `Task`. `Task` has `Status` (select: Todo, Doing, Done), `Due` (date), `Owner` (relation to Person), and the stage set `Pipeline`.

## The Bins

| Bin | Data | Deployment | Login | On the machine |
|---|---|---|---|---|
| `lattice` | Production | `https://kindred-cat-661.convex.cloud` | `nuu login`, `flint login`, or `ops login` (one sign-in file) | The npm package `@nuucognition/lattice-cli`, or a checkout of the NUU monorepo |
| `lattice-dev` | Dev | `https://fortunate-opossum-228.convex.cloud` | `nuu-dev login` | A checkout of the NUU monorepo only |

- Install: `npm install -g @nuucognition/lattice-cli` (Node.js 24 or newer). When npm does not have the package yet, a checkout of the NUU monorepo links its build with `ndv use lattice prod`. `lattice --version` prints the version.
- `--local` (or `LATTICE_HOME=local`) sends any command to the local home of this machine in place of the deployment (§ The Local Home).

- `LATTICE_CONVEX_URL` replaces the deployment of the bin. It takes only `https://<name>.convex.cloud` or a local backend (`127.0.0.1`, `localhost`); another URL refuses with `unsafe_url` (exit 2) unless `LATTICE_ALLOW_ANY_URL=1`. A note on stderr names the host.
- The CLI calls the public functions of the backend directly with a short NUU CLI token. It never prints the token. The CLI has no login of its own: `lattice login` only says how to sign in.
- `lattice` and `lattice-dev` take the same commands. Each example below works with both.
- The same commands are the tools `lattice.<group>.<verb>` of the NUU MCP ([[dev-init-lat]] § Through the NUU MCP).

## Global Rules

| Rule | Detail |
|---|---|
| `--json` | Works on each command, anywhere on the line. Stdout holds exactly one JSON document. Notes go to stderr |
| Errors | Without `--json`: `error <code>: <message>` on stderr, with hints below it. With `--json`: one document `{ "ok": false, "error": { "code", "message", "data"?, "hints"? } }` on stderr |
| Exit codes | `0` success; `1` refused or failed; `2` usage (a wrong flag or argument, a missing file, an unsafe URL, or a missing `--yes`) |
| `<lat>` | A lattice: a slug, an old slug, an id, a name, or a v1 address |
| `<type>`, `<property>`, `<record>`, `<grid>` | A name (exact, no case), an id, or a v1 address. An ambiguous name refuses with `invalid` and the count: use the id or the address |
| `<sheet>`, `<view>`, `<automation>`, `<webhook>`, `<hook>` | A name or an id |
| `--type <type>` | On a record command: the record type of a record name, when records of two types have the name |
| Names with spaces | Quote them: `"Jane Smith"` |
| `--yes` | Each command that destroys data, or does a change that a restore cannot undo, needs it. Without it the command refuses with `confirm_required` (exit 2) and names what goes |
| `--dry-run`, `--preview` | Show what a command does; change nothing |
| Inline data | Each command that takes data has an inline option: `--data` (rows), `--spec` (a JSON spec), `--cells` (cells as JSON), `--table` (a CSV table), `--text` (CSV text or the text of a file). `--file <path>` reads the same data from a local file (`-` reads stdin). The NUU MCP has no local files: use the inline option there |
| Addresses in JSON | Each output with an address gives `idAddress` (the id form; put it in notes) and `displayAddress` (the slug form; show it to a person) |
| `-h`, `--help` | The help of each command and group, with examples |

### Values on the Command Line

`--set <property>=<value>` is repeatable and parses by the kind of the property ([[dev-knw-lat-model]] § Values by Kind):

| Kind | Example |
|---|---|
| text, markdown, url | `--set Notes="Call **Monday**"`, `--set Website=https://acme.example` |
| number | `--set Budget=4.5` |
| boolean | `--set Active=yes` (`true/false`, `yes/no`, `y/n`, `1/0`, `on/off`) |
| date | `--set Due=2026-11-01` |
| select | `--set Status=Doing` (the option label, no case, or its id) |
| relation | `--set Owner="Jane Smith"` (a record name, id, or address) |
| relations | `--set Members="Jane Smith, Tom Lee"` (`,` separates many) |
| file, image | `--set Logo=<fileId>` (`lattice files add` and `files upload` make file ids) |
| clear | `--set Due=` |

- `--values '<json>'` passes JSON as it is, keyed by property name or id: `--values '{"Due":"2026-11-01","Budget":3}'`. In `records update`, `null` clears a value.
- `--create-missing` makes the related records that do not exist yet (by name). Without it, a relation to a missing record refuses.

## Session and Lattices

| Command | What it does |
|---|---|
| `lattice login` | Says how to sign in (`nuu login`, or `nuu-dev login` for `lattice-dev`). With `--local`: the local home has no sign-in |
| `lattice whoami` | The signed-in person: the subject, the email, and the orgs with their roles |
| `lattice ls` | The lattices that you can open |
| `lattice show <lat>` | One lattice: name, slug, owner, address, capabilities, and counts |
| `lattice create <name> [--org <slug>] [--slug <slug>] [--description <text>] [--capabilities <list>]` | Make a lattice in one of your orgs (default: your personal org). Default capabilities: all but automations, webhooks, and api |
| `lattice rename <lat> <name>` | Rename a lattice |
| `lattice slug <lat> <slug>` | Change the slug; the old slug still opens the lattice |
| `lattice description <lat> <text>` | Set the description (an empty text clears it). The description is the README of the lattice for an agent: `describe` shows it |
| `lattice capabilities <lat> [--on <list>] [--off <list>]` | Show or change the capabilities: ids or names separated by commas. Turning one off keeps its data |
| `lattice owner <lat> <org>` | Move a lattice to another org of yours. Its API keys stop working |
| `lattice delete <lat> --yes` | Delete a lattice and everything in it, forever |

## Schema in One Read and One Write

| Command | What it does |
|---|---|
| `lattice describe <lat> [--type <type>]` | The whole schema in one read: the description of the lattice, the capabilities that are on, the record types with their descriptions, properties, options, stage sets, and views, the grids with their axes, and the sheets. `--type` describes one record type only (for a lattice that is too large for one read) |
| `lattice apply <lat> --spec <json> [--dry-run] [--skip-conflicts] [--descriptions] [--capabilities]` | Make or extend the schema from one JSON spec: it creates the missing record types, properties, options, stage sets, stages, and grids (matched by name, no case). It never deletes, renames, or changes the kind of a thing; a second run of the same spec changes nothing. `--dry-run` prints the plan; `--skip-conflicts` applies the rest when a property or a grid exists with another kind, target, or axes (default: refuse before any write); `--descriptions` also sets the descriptions of things that exist; `--capabilities` turns on the capabilities that the spec needs (default: refuse and name them). `--file <path>` reads the spec from a file |

The spec of `apply`: `{ "types": [ { "name", "description"?, "properties": [ { "name", "kind", "options"?: [names], "relationTo"?: <record type> } ], "stageSets"?: [ { "name", "stages": [names] } ] } ], "grids"?: [ { "name", "axes": [record types], "description"?, "cellType"?, "symmetric"? } ] }`. It has the shape of `describe --json` with names in place of ids, and the exact output of `describe --json` is also accepted: `describe` of one lattice, then `apply` to another, copies the schema.

```bash
lattice describe acme-crm --json
lattice apply acme-crm --spec '{"types":[{"name":"Company","properties":[{"name":"Website","kind":"url"}]},{"name":"Person","properties":[{"name":"Employer","kind":"relation","relationTo":"Company"}]}],"grids":[{"name":"Who owns what","axes":["Person","Company"]}]}' --dry-run
lattice describe acme-crm --json > model.json; lattice apply other-lattice --file model.json --dry-run
```

## Functions

| Command | What it does |
|---|---|
| `lattice fns [<filter>]` | The catalog: each public function, its kind (`query`, `mutation`, `action`), and its arguments. The filter is a part of the path, any case (`entities`, `:create`) |
| `lattice call <path> [--args <json>] [--query \| --mutation \| --action]` | Call any public function. `--args` is a JSON object, `-` (stdin), or `@file.json`. The kind comes from the catalog; a kind flag that the catalog contradicts refuses (exit 2). Use a flag only for a path that the catalog does not have |

```bash
lattice fns grids
lattice call entities:get --args '{"id":"<record id>"}' --json
```

## Record Types

| Command | What it does |
|---|---|
| `lattice types ls <lat> [--all]` | The record types (`--all` adds the system types of stages, options, and values) |
| `lattice types show <lat> <type>` | One record type: its properties and its stage sets |
| `lattice types create <lat> <name> [--description <text>] [--props <spec>]` | Make a record type, with its properties: `--props "Due:date, Status:select(Todo\|Doing\|Done), Owner:relation(Person), Notes:markdown"` (a name with no kind is text) |
| `lattice types rename <lat> <type> <name>` | Rename a record type |
| `lattice types describe <lat> <type> <text>` | Set the description (an empty text clears it) |
| `lattice types card <lat> <type> [--show a,b,c] [--style compact\|card] [--names \| --no-names] [--clear]` | Show or change the card of a type (the board, grid cells, sheet cells). No option: show it. `--clear`: each property shows |
| `lattice types delete <lat> <type>` | Move the type to Recovery, with its records and the grids on its axes |

## Properties

| Command | What it does |
|---|---|
| `lattice props ls <lat> <type>` | The properties of a type, in order |
| `lattice props add <lat> <type> <name> --kind <kind> [--relation-to <type>] [--options a,b,c] [--stage-set <set>] [--stage <stage>]` | Add a property. `--stage-set` and `--stage` show it only in a stage set or at one stage |
| `lattice props rename <lat> <type> <property> <name>` | Rename a property |
| `lattice props kind <lat> <type> <property> <kind> [--relation-to <type>] [--options a,b,c] [--dry-run] [--yes]` | Change the kind. The preview counts the values that convert, go, or lose a part, with samples. `--yes` is necessary when values go. A change to select takes the distinct values as options unless `--options` names them |
| `lattice props scope <lat> <type> <property> [--stage-set <set>] [--stage <stage>] [--clear]` | Show a property only in a stage set, or only at one stage of it; `--clear` shows it everywhere |
| `lattice props delete <lat> <type> <property> --yes` | Delete a property and its values forever (an owner or an admin of the org) |
| `lattice props reorder <lat> <type> <property>…` | Put the named properties first, in this order; the others follow |
| `lattice props axis <lat> <type> <property>` | Let a date property be an axis of a grid: make its value set (one record for each date), or bring it in step |
| `lattice props axis-candidates <lat>` | The date properties that can be an axis of a grid, and the ones that are an axis now |

The kinds: `text`, `markdown`, `number`, `date`, `boolean`, `select`, `url`, `relation`, `relations`, `file`, `image`.

## Options

| Command | What it does |
|---|---|
| `lattice options ls <lat> <type> <property>` | The options of a select, with the records and the grid cells that use each one |
| `lattice options add <lat> <type> <property> <name>` | Add an option at the end (a name that exists: no change) |
| `lattice options rename <lat> <type> <property> <option> <name>` | Rename an option; the values follow |
| `lattice options remove <lat> <type> <property> <option>` | Move an option to Recovery, with the values and the cells that use it |
| `lattice options set <lat> <type> <property> <names>` | Make the options equal to this comma-separated list, in this order: a name that exists keeps its option, a new name adds one, and an option that is not named moves to Recovery |

## Stages

| Command | What it does |
|---|---|
| `lattice stages ls <lat> <type>` | The stage sets of a type, with their stages and the count of records at each stage |
| `lattice stages create <lat> <type> <name> [--stages a,b,c] [--description <text>]` | Make a stage set (the capability "Stages") |
| `lattice stages rename <lat> <type> <set> <name>` | Rename a stage set |
| `lattice stages reorder <lat> <type> <set>…` | Put the stage sets of a type in this order |
| `lattice stages delete <lat> <type> <set> --yes` | Delete a stage set and its stages forever; each record loses its stage in the set |
| `lattice stages add <lat> <type> <set> <stage> [--color <hex>] [--description <text>] [--after <stage>]` | Add a stage at the end, or after a stage |
| `lattice stages edit <lat> <type> <set> <stage> [--name <n>] [--color <hex>] [--description <text>]` | Change a stage (an empty text clears the color or the description) |
| `lattice stages remove <lat> <type> <set> <stage> --yes` | Delete a stage forever: its records move to no stage, and the properties of the stage go with their values |
| `lattice stages order <lat> <type> <set> <stage>…` | Put the stages of a set in this order |
| `lattice stages move <lat> <type> <set> <record> [<stage>] [--after <record> \| --before <record>]` | Move a record to a stage (no stage: the record leaves the set); `--after` and `--before` place the card in the lane |
| `lattice stages move-many <lat> <type> <set> <stage> <record>… [--after <record> \| --before <record>]` | Move many records to one stage in one step |
| `lattice stages history <lat> <record> [--type <type>]` | The stage changes of a record, newest first |

## Table Views and Layout

| Command | What it does |
|---|---|
| `lattice views ls <lat> <type>` | The table views of a type |
| `lattice views show <lat> <type> <view>` | One view: filter, sort, group, columns, mode |
| `lattice views create <lat> <type> <name> [--filter <json>] [--sort <prop[:desc]>]… [--columns a,b] [--hide a,b] [--group <set>] [--board]` | Save a view. In `--filter`, a property is a name or an id ([[dev-knw-lat-model]] § Table Views, Filters, and Sorts) |
| `lattice views update <lat> <type> <view> [the create options] [--table] [--clear-filter] [--clear-sort] [--clear-group]` | Change a view |
| `lattice views rename <lat> <type> <view> <name>` | Rename a view |
| `lattice views duplicate <lat> <type> <view> [--name <name>]` | Copy a view |
| `lattice views card <lat> <type> <view> [--show a,b,c] [--style compact\|card] [--names \| --no-names] [--clear]` | Show or change the card of a board view ("For this view only") |
| `lattice views reorder <lat> <type> <view>…` | Put the views in this order; the others follow |
| `lattice views delete <lat> <type> <view>` | Delete a view (the records do not change) |
| `lattice layout show <lat> <type>` | The table layout of a type |
| `lattice layout set <lat> <type> [--width <prop=px>]… [--order a,b] [--hide a,b] [--show-all] [--format <prop=wrap\|nowrap\|left\|center\|right\|clear>]… [--row-height <px>] [--wrap \| --no-wrap] [--group <set> \| --no-group]` | Change the layout; each option changes only its part. Row heights: 32 compact, 36 default, 56 tall |
| `lattice layout check <lat> <type> [--fit-cap <px>] [--wrap-lines <n>] [--viewport <px>]` | The layout check (writes nothing): the drawn width and wrap of each shown column, the size of its content (p95 and maximum, in px), the problems with a fix for each (`clipped`, `header-clipped`, `wasted-width`, `tall-rows`, `empty-column`, `long-text`, `too-wide`, `stale-key`, `sampled`), and the plan of the fit |
| `lattice layout fit <lat> <type> [--columns a,b] [--only-unset] [--dry-run] [--fit-cap <px>] [--wrap-lines <n>]` | Fit the columns to their content in one change: a column takes the width of its widest value up to the fit cap (320 px); a longer text wraps at the cap when it takes 6 lines or fewer, else it keeps one line (the card shows it). `--only-unset` keeps each stored width and wrap. It also removes the layout of columns that no longer exist |

## Grids

A grid is a relation over two or more record types (the axes). A cell is markdown at one record for each axis, in axis order: `--at "Room 1,Jane Smith"`.

| Command | What it does |
|---|---|
| `lattice grids ls <lat> [--type <type>]` | The grids of a lattice, or the grids that have a record type on an axis |
| `lattice grids show <lat> <grid>` | One grid: its axes, its cell type, its views, and its count of cells |
| `lattice grids create <lat> <name> --axes a,b[,c] [--description <text>] [--cell-type <type>] [--symmetric]` | Make a grid over record types (the capability "Grids"). The first axis is the rows of the default view. `--symmetric`: an A × A grid where (a, b) and (b, a) are one cell |
| `lattice grids rename <lat> <grid> <name>` | Rename a grid |
| `lattice grids edit <lat> <grid> [--description <text>] [--axis-labels a,b]` | Change the description or the axis labels (an empty label shows the type name) |
| `lattice grids cell-type <lat> <grid> [<type>] [--none]` | Set the record type whose records fill the cells ("Cell types"), or clear it |
| `lattice grids delete <lat> <grid>` | Move a grid to Recovery, with its cells and views |
| `lattice grids read <lat> <grid> [--view <view>] [--rows <axes>] [--columns <axes>] [--format markdown\|csv\|json] [--empty <text>] [--filled]` | Read a grid as a table: the row records down the side, the column records across the top, the text of each cell. Default: markdown, the default view. `--filled` keeps only the rows and columns with a cell. `--json` always gives the JSON document |
| `lattice grids cells <lat> <grid>` | The stored cells as a list: the record of each axis and the text |
| `lattice grids set <lat> <grid> <content> --at a,b[,c]` | Write the text of one cell (an empty text clears it) |
| `lattice grids write <lat> <grid> (--cells <json> \| --table <csv>) [--separator <char>] [--transpose] [--clear-empty] [--create-missing] [--dry-run]` | Write many cells in one command. `--cells '[{"at":["Room 1","Jane Smith"],"content":"…"}]'`; `--table` for a grid of two axes: the first row holds the column records, the first column the row records. An empty table cell changes nothing unless `--clear-empty`. A missing record name refuses before any write unless `--create-missing` |
| `lattice grids construct <lat> <name> (--table <csv>) [--rows-type <name>] [--columns-type <name>] [--column-groups a,b] [--groups-type <name>] [--separator <char>] [--description <text>]` | Make a new grid from a table ("Make grid from table…"): the headers become records (types found by name, or made), the inside becomes the cells. Needs the capability "Sheets" |
| `lattice grids lift <lat> <grid> --at a,b [--type <type>]` | Make a record from the text of a cell; the cell then points at the record ("Make a Talk from this text"). Default type: the cell type of the grid |
| `lattice grids place <lat> <grid> <record> --at a,b [--replace]` | Put a record of the cell type in a cell ("Cell types"). `--replace` takes out the record that holds the cell now |
| `lattice grids unplace <lat> <grid> <record>` | Take a record of the cell type out of its cell; it shows in the band "No place" |
| `lattice grids add <lat> <grid> <name> --at a,b [--set p=v]… [--values <json>]` | Make a record of the cell type in a cell, with its values |
| `lattice grids occupancy <lat> <grid>` | How the records of the cell type fill a grid: one or many for each cell, the cells with two or more, the records with no place |
| `lattice grids format <lat> <grid> --at a,b [--bold] [--italic] [--underline] [--strike] [--wrap] [--color <c>] [--background <c>] [--align left\|center\|right] [--valign top\|middle\|bottom] [--number <kind>] [--decimals <n>] [--currency <code>]` | Format one cell (each flag has a `--no-` form). The grid draws align, valign, background, and wrap |
| `lattice grids direction <lat> <grid> [--direction forward\|both] [--columns <list>] [--forward-label <text>] [--reverse-label <text>]` | Show or change "Columns in record tables" and "Direction" (Grid settings…) of a grid of two axes. `--columns`: `forward`, `reverse`, `forward,reverse`, or `none` |
| `lattice grids mentions <lat> <record> [--type <type>]` | The grid cells whose text mentions a record (`[<name>](entity:<record id>)`) |
| `lattice grids links <lat> <type> [--grid <grid>]` | For each record of a type, the records that share a grid cell with it (the grid columns of its record table) |
| `lattice grids views ls <lat> <grid>` | The views of a grid |
| `lattice grids views create <lat> <grid> <name> [--rows <axes>] [--columns <axes>] [--hide-diagonal]` | Make a view: the axes of the rows and of the columns (indexes `0, 1, …` or type names) |
| `lattice grids views update <lat> <grid> <view> [--rows <axes>] [--columns <axes>] [--default] [--hide-diagonal \| --show-diagonal]` | Change a view; `--default` makes it the default view |
| `lattice grids views duplicate <lat> <grid> <view> [--name <name>]` | Copy a view |
| `lattice grids views layout <lat> <grid> <view> [--wrap \| --no-wrap] [--align …] [--valign …] [--row-height <px>] [--column-width <px>] [--row-header-widths a,b]` | Change the look of a view |
| `lattice grids views check <lat> <grid> <view>` | The layout check of a view (writes nothing): each column with text, the row headers, the wrap, the problems, and the plan |
| `lattice grids views fit <lat> <grid> <view> [--only-unset] [--dry-run]` | Fit a view: each column with text to its content, each row header to its widest title, and the wrap of the view (on when more columns need a wrap than have a long text) |
| `lattice grids views rename <lat> <grid> <view> <name>` | Rename a view |
| `lattice grids views delete <lat> <grid> <view>` | Delete a view (the cells do not change) |

```bash
lattice grids construct acme-crm "Skills" --rows-type Person --columns-type Skill --table $'Person,Design,Code\nJane,Expert,Some\nTom,,Expert'
lattice grids read acme-crm "Skills" --filled
lattice grids write acme-crm "Skills" --cells '[{"at":["Tom","Design"],"content":"Learning"}]'
lattice grids write acme-crm "Skills" --table $'Person,Design,Code\nAda,Some,Expert' --create-missing --dry-run
lattice grids lift acme-crm "Skills" --at "Jane,Design" --type Note
```

### Grid Shape

A change of the shape of a grid can move cells. Each command takes `--dry-run` (show what the change touches), `--yes` (confirm a change that touches cells), `--displace` (move the cells that lose their place to Recovery as displaced cells), `--place <record>` (put the cells at this record of a new axis; it is made when it is missing), `--keep-both <name>` (make a new grid with the new shape; this grid stays), and `--resolve-others first|join` (for cells that want one place: keep the first, or join the texts).

| Command | What it does |
|---|---|
| `lattice grids shape add-axis <lat> <grid> <type> [--label <label>] [--index n]` | Add an axis of a record type (default: last) |
| `lattice grids shape remove-axis <lat> <grid> <axis>` | Remove an axis (by index, label, or type name) |
| `lattice grids shape change-axis <lat> <grid> <axis> <type>` | Change the record type of an axis |
| `lattice grids shape symmetric <lat> <grid> on\|off` | A × A only: `on` makes (a, b) and (b, a) one cell |
| `lattice grids shape single <lat> <grid> on\|off` | `on`: one record of the cell type for each cell; `off`: many records in one cell |

## Sheets

A sheet is a free grid of cells with A1 addresses (`B3`, ranges `A1:D10`). A record cell holds one mention of a record. A record cell can be a title: "Column title", "Row title", or "Both". The cells between row titles and column titles are grid cells: their text lives in the grid of the titles (a region). Each write needs the capability "Sheets". Large inputs go in parts of 500 cells.

| Command | What it does |
|---|---|
| `lattice sheets ls <lat>` | The sheets of a lattice |
| `lattice sheets show <lat> <sheet> [--range A1:D10] [--format list\|markdown\|csv]` | Read a sheet: each cell with text, with the text of the grid cells, its kind (text, record, grid), and its title; or a range as a markdown table (column letters and row numbers) or as CSV (the form that `sheets paste` reads) |
| `lattice sheets get <lat> <sheet> <cell>` | The text of one cell (a grid cell gives the text of its grid) |
| `lattice sheets set <lat> <sheet> <cell> <content> [--wrap]` | Write the text of one cell (an empty text clears it) |
| `lattice sheets write <lat> <sheet> --cells <json>` | Write many cells: `{"A1":"text","B2":"text"}` or `[{"cell":"A1","content":"text","wrap":true}]` |
| `lattice sheets paste <lat> <sheet> <cell> --text <csv> [--tsv]` | Write a block of cells from CSV or TSV text; the first value goes to the start cell (`--file <path>` reads a file) |
| `lattice sheets clear <lat> <sheet> <range> --yes` | Clear the text of each cell of a range, grid cells too; the formats stay, and the records of record cells stay in their record types. Without `--yes` it names the cells |
| `lattice sheets create <lat> [<name>] [--description <text>]` | Make a blank sheet (default name: Sheet N) |
| `lattice sheets rename <lat> <sheet> <name>` | Rename a sheet |
| `lattice sheets describe <lat> <sheet> <text>` | Set the description (an empty text removes it) |
| `lattice sheets delete <lat> <sheet>` | Move a sheet to Recovery with its cells (the grid cells between its titles stay in their grids) |
| `lattice sheets make-records <lat> <sheet> <range> [--type <type> \| --new-type <name>] [--heads column\|row\|both]` | "Make records": each text cell of the range finds or makes a record of one record type and becomes a record cell. No type option: the type that `suggest-type` gives, else a refusal. `--heads` also makes the cells titles |
| `lattice sheets suggest-type <lat> <sheet> <range>` | The record type that holds the most of the names of the range |
| `lattice sheets clear-records <lat> <sheet> <range>` | The record cells of a range become plain text; the records stay |
| `lattice sheets heads <lat> <sheet> <range> --as column\|row\|both\|none` | Make each record cell of a range a title (or remove the title mark); text cells stay as they are |
| `lattice sheets head <lat> <sheet> <cell> (--as column\|row\|both \| --clear)` | Make one record cell a title, or remove its title mark; refuses a cell that is not a record cell |
| `lattice sheets regions <lat> <sheet>` | The regions: the number, the cell range, the axes, the grid (or none yet), and the titles of each |
| `lattice sheets region-grids <lat> <sheet> <region>` | The grids that a region can show (the same axes in the same order). A region is its number, a cell of it (`B2`), or its key |
| `lattice sheets bind <lat> <sheet> <region> (--grid <grid> \| --new <name>)` | Make a region show another grid, or a new grid; no cell moves, and the cells of the grid of before stay in that grid |
| `lattice sheets construct <lat> <sheet> --header-row <n> --header-col <letter\|n> --name <grid> [--group-row <n>] [--description <text>]` | Make a new grid from a table on the sheet: the header row gives the columns, the header column the rows. Each header needs one record cell or more first (`make-records`); the other labels become records of that type. Needs "Grids" |
| `lattice sheets insert <lat> <sheet> rows\|columns <at> [--count n]` | Insert empty rows (at a row number) or columns (at a letter); the cells move with their formats, joins, and titles |
| `lattice sheets delete-rows <lat> <sheet> <row> [--count n] [--yes]` | Delete rows; `--yes` when they hold text. A grid cell keeps its text in its grid |
| `lattice sheets delete-columns <lat> <sheet> <column> [--count n] [--yes]` | Delete columns; `--yes` when they hold text |
| `lattice sheets resize <lat> <sheet> [--rows n] [--columns n] [--yes]` | Set the size (at most 2000 rows, 200 columns); `--yes` when cells with text fall outside |
| `lattice sheets move-rows <lat> <sheet> <range> (--order 5,2,3 \| --by <column> [--desc])` | Put the rows of a range in a new order (a sort); a range with a title, a grid cell, or a joined cell refuses |
| `lattice sheets join <lat> <sheet> <range> [--yes]` | "Join cells": the texts of the other cells go into the first cell; `--yes` when the first cell is a record cell (then the other texts go) |
| `lattice sheets split <lat> <sheet> <cell>` | "Split cell" |
| `lattice sheets format <lat> <sheet> <range> [--bold] [--italic] [--underline] [--strike] [--wrap] [--color <c>] [--background <c>] [--align …] [--valign …] [--number <kind>] [--decimals n] [--currency <code>] [--clear <formats>]` | Set or clear the format of each cell of a range |
| `lattice sheets layout <lat> <sheet> [--frozen-rows n] [--frozen-columns n] [--row-height px] [--wrap \| --no-wrap] [--column-width B=200,C=default] [--row-heights 3=40] [--hidden-rows 3:2,10] [--hidden-columns C:2 \| none]` | Show the layout (no option), or change it |
| `lattice sheets check <lat> <sheet>` | The layout check of a sheet (writes nothing): each column with text, the wrap, the problems, and the plan |
| `lattice sheets fit <lat> <sheet> [--only-unset] [--dry-run]` | Fit a sheet: each column with text to its content, and the wrap of the sheet. The columns with no text keep their width |
| `lattice sheets display <lat> <sheet> <cell> chip\|card` | Show a record cell as a chip or as a card |

```bash
lattice sheets paste acme-crm "Plan" A1 --text $',Mon,Tue\nRoom 1,Jane,\nRoom 2,,Tom'
lattice sheets make-records acme-crm "Plan" B1:C1 --new-type Day --heads column
lattice sheets make-records acme-crm "Plan" A2:A3 --new-type Room --heads row
lattice sheets regions acme-crm "Plan"
lattice sheets show acme-crm "Plan" --format markdown
```

## Records and Search

| Command | What it does |
|---|---|
| `lattice records ls <lat> <type> [--where <cond>]… [--filter <json>] [--sort <prop[:desc]>]… [--limit n] [--all] [--cursor c] [--fields a,b]` | List records in pages (default 100; `--all`: each record) |
| `lattice records count <lat> <type>` | Count the records of a type |
| `lattice records get <lat> <record> [--type <type>] [--fields a,b] [--raw]` | One record with its values by property name. JSON: `{ record, type, idAddress, displayAddress }`. `--raw`: values by property id, options and relations as ids |
| `lattice records create <lat> <type> [<name>] [--set p=v]… [--values <json>] [--stage <set=stage>]… [--create-missing]` | Make one record. `--stage` puts it at a stage (one stage set alone: `--stage <stage>`) |
| `lattice records add <lat> <type> --data <rows> [--key <column>] [--format json\|csv] [--create-missing]` | Make many new records in one call from JSON or CSV rows. A name that exists in the type is skipped and never changed; a row that does not fit fails with its reason, and the other rows are written |
| `lattice records upsert <lat> <type> --data <rows> [--key <column>] [--format json\|csv] [--create-missing] [--replace [--yes]] [--dry-run]` | Create or change many records from JSON or CSV rows, matched by name (a row with `_id` matches by id). A matched record keeps the values that the row lacks; `--replace` keeps only the values of the row and needs `--yes` when it clears a value. A name that matches two records, or repeats, refuses with the ids |
| `lattice records update <lat> <record> [--type <type>] [--name <name>] [--set p=v]… [--values <json>] [--create-missing]` | Change only the given properties (`--set p=` clears) |
| `lattice records rename <lat> <record> <name> [--type <type>]` | Rename a record |
| `lattice records delete <lat> <record>… [--type <type>]` | Move records to Recovery (`recovery impact` says first what the delete also hides) |
| `lattice records restore <lat> <record>` | Restore a deleted record (by name or id; `recovery ls` lists them) |
| `lattice records duplicate <lat> <record> [--type <type>]` | Copy a record ("<name> copy") |
| `lattice records merge <lat> <source> <target> [--type <type>] [--preview] [--yes]` | Merge the source into the target: relations, mentions, and cells move to the target, and the source moves to Recovery. A restore does not undo it, so it needs `--yes` |
| `lattice records backlinks <lat> <record> [--type <type>]` | What points at a record: grid cells, mentions, relation values, and stages |
| `lattice records export <lat> <type> [--format json\|csv] [--fields a,b] [--with-id]` | Each record of a type in one call (default JSON). `--with-id` adds the `_id` column that `upsert` matches by |
| `lattice records reorder <lat> <type> <record>…` | The default order of the table: the given records first, in this order |
| `lattice search <lat> <text> [--limit n]` | Find records by name in each record type (default 20, at most 200) |

`--where` takes `prop=value` (is), `prop!=value` (is not), `prop~text` (contains), `prop!~text` (does not contain), and `prop>n`, `prop<n`, `prop>=n`, `prop<=n`. `prop=` is "is empty", and `prop!=` is "is not empty". A select takes the option label; a relation and a stage (`stage:<set>`) take a name or an id. For a boolean, `Active=false` also matches an empty value. Repeat `--where`: all conditions must hold. `--sort` takes a property, `name`, or `stage:<set>`. For an `or`, a date range, or another operator, use `--filter` with a FilterGroup.

`--data` takes a JSON array of objects (`[{"name":"Jane","Role":"Lead"}]`) or CSV text with a header row (`$'name,Role\nJane,Lead'`). `--format` decides when the text does not show it (JSON when it starts with `[` or `{`). `--file <path>` reads the rows from a file.

```bash
lattice records ls acme-crm Task --where Status=Doing --sort Due --limit 50 --json
lattice records create acme-crm Task "Write the brief" --set Status=Todo --set Due=2026-11-01 --set Owner="Jane Smith"
lattice records add acme-crm Person --data '[{"name":"Jane Smith","Role":"Lead"},{"name":"Tom Lee"}]'
lattice records upsert acme-crm Person --data $'name,Role\nJane Smith,Member' --dry-run
lattice records update acme-crm "Write the brief" --type Task --set Status=Done --set Due=
lattice records export acme-crm Person --format csv --with-id
```

## Files

| Command | What it does |
|---|---|
| `lattice files add <lat> <record> <prop> --name <file name> (--text <content> \| --base64 <bytes>) [--content-type <type>] [--type <type>]` | Write one file into a file or image property from inline content (the current files stay). The extension of `--name` gives the content type |
| `lattice files upload <lat> <record> <prop> <path>… [--type <type>]` | Upload local files (25 MB each at most) and add them to the property. Terminal only |
| `lattice files ls <lat> <record> <prop> [--type <type>] [--urls]` | The files of the property; `--urls` adds a signed address for each file |
| `lattice files url <lat> <record> <prop> [<file>…] [--type <type>]` | A signed read address for each file, with the time when it ends (1 to 2 hours). Anyone with the address can read the file until then |
| `lattice files remove <lat> <record> <prop> <file>… [--type <type>]` | Take files out of the property (by id or name); the stored file stays with the lattice |
| `lattice files download <lat> <record> <prop> [<file>…] [--out <dir>] [--force] [--type <type>]` | Save the files into a local folder. Terminal only |
| `lattice files usage <lat>` | The count of the files of a lattice, and the most that it can hold |

## Addresses

| Command | What it does |
|---|---|
| `lattice address <lat> [<kind> <ref>]` | The v1 address of a lattice, a record type, a record, or a grid. `<kind>` is `lattice`, `type`, `record`, or `grid` (default: `lattice`) |
| `lattice resolve <address>` | The thing of a v1 address (the id form or the slug form): its kind, id, and name. An old slug or alias answers with the current thing |
| `lattice alias <lat> <kind> <ref> [<name>] [--remove]` | Give a thing a name in its address, or take it away. The name of a lattice is its slug. Owners only |

## Automations

The capability "Automations" must be on. The spec is in [[dev-knw-lat-model]] § Automations.

| Command | What it does |
|---|---|
| `lattice automations ls <lat>` | The automations: name, on or off, id |
| `lattice automations show <lat> <automation> [--runs <n>]` | One automation (When, Only if, Do); `--runs` adds the last runs |
| `lattice automations example` | Print a whole spec with names on stdout, and the reference of the triggers, conditions, actions, and templates on stderr |
| `lattice automations create <lat> --spec <json>` | Make an automation from a JSON spec `{ name, description?, trigger, conditions?, actions?, enabled? }`. Names of types, properties, options, stages, grids, records, and hooks become ids (`--file` reads the spec from a file) |
| `lattice automations update <lat> <automation> --spec <json>` | Change the fields of the spec (`"conditions": null` clears them) |
| `lattice automations enable\|disable <lat> <automation>` | Turn an automation on or off (off keeps the spec and the runs) |
| `lattice automations run <lat> <automation> [--record <record>] [--test]` | Run it now (a manual trigger), on one record when given; `--test` makes a test run |
| `lattice automations runs <lat> <automation> [--limit n]` | The last runs, newest first, with the count of steps |
| `lattice automations run-show <lat> <run>` | One run: its status, its record, and each step with its action, status, output, and error |
| `lattice automations reorder <lat> <automation>…` | The order of the automations; the automations of one trigger run in this order |
| `lattice automations delete <lat> <automation>` | Delete an automation |

## Webhooks and Inbound Hooks

The capability "Webhooks" must be on.

| Command | What it does |
|---|---|
| `lattice webhooks ls <lat>` | The outgoing webhooks |
| `lattice webhooks create <lat> <name> --url <url> [--kinds a,b] [--types a,b]` | Send signed events to a URL. It prints the signing secret once: store it in a secret store at once |
| `lattice webhooks update <lat> <webhook> [--name] [--url] [--kinds] [--types]` | Change a webhook (`--kinds` and `--types` replace the old ones) |
| `lattice webhooks enable\|disable <lat> <webhook>` | Turn a webhook on or off |
| `lattice webhooks rotate <lat> <webhook>` | Make a new signing secret; it prints the secret once |
| `lattice webhooks test <lat> <webhook>` | Send a test event |
| `lattice webhooks deliveries <lat> <webhook> [--limit n]` | The delivery log |
| `lattice webhooks redeliver <delivery>` | Send one delivery again |
| `lattice webhooks delete <lat> <webhook>` | Delete a webhook |
| `lattice inbound ls <lat>` | The inbound hooks: tokened URLs that turn a POST into a `webhook.received` event |
| `lattice inbound create <lat> <name>` | Make an inbound hook; it prints its POST address |
| `lattice inbound url <lat> <hook>` | Print the POST address (`<site>/hooks/<token>`) |
| `lattice inbound rename <lat> <hook> <name>` | Rename an inbound hook; its POST address stays |
| `lattice inbound rotate <lat> <hook>` | Give it a new POST address; the old address stops at once, the automations stay |
| `lattice inbound requests <lat> <hook> [--limit n] [--cursor c]` | The last requests that it got, newest first, with the JSON body |
| `lattice inbound enable\|disable <lat> <hook>` | Turn an inbound hook on or off (off: a POST is refused) |
| `lattice inbound delete <lat> <hook>` | Delete an inbound hook |

## API Keys and Shares

| Command | What it does |
|---|---|
| `lattice keys ls <lat>` | The API keys of the REST API under `/api/v1`: name, prefix, scopes (never the key) |
| `lattice keys create <lat> <name> [--scopes read,write]` | Make a key (default scope: `read`). The key shows once: put it in a secret store, never in a note. Needs "API" and an owner |
| `lattice keys revoke <lat> <key>` | Stop a key; it stays in the list |
| `lattice keys delete <lat> <key>` | Delete a key |
| `lattice shares ls <lat>` | The people the lattice is shared with: email, role, status |
| `lattice shares invite <lat> <email> [--role viewer\|editor]` | Invite a person (default: `viewer`) |
| `lattice shares role <lat> <share> <role>` | Change the role of a share (by email or id) |
| `lattice shares remove <lat> <share>` | Remove a share: the person loses access |
| `lattice shares invites` | The open invites of the signed-in person |
| `lattice shares accept <invite>` | Accept an invite (by id or the name of its lattice) |
| `lattice shares decline <invite>` | Decline an invite |
| `lattice shares leave <lat>` | Leave a lattice that is shared with you; only a new invite gives the access back |

## Recovery, Displaced Cells, and Duplicate Names

| Command | What it does |
|---|---|
| `lattice recovery impact <lat> <item>… [--kind record\|type\|grid\|sheet] [--type <type>]` | Read before each delete: what a delete of a live thing also hides, or why the delete is refused. It changes nothing |
| `lattice recovery ls <lat>` | The deleted records, record types, grids, and sheets, newest first, with the id of each |
| `lattice recovery counts <lat>` | The count of the deleted items and the displaced cells |
| `lattice recovery restore <lat> <item>… [--kind record\|type\|grid\|sheet]` | Restore deleted items whole, in one step (when one refuses, none comes back) |
| `lattice recovery purge <lat> <item>… [--kind …] [--yes]` | Delete items in Recovery forever. Without `--yes` it names what goes and changes nothing |
| `lattice displaced ls <lat>` | The displaced cells (cells that lost their place when the axes of their grid changed), by origin grid and reason |
| `lattice displaced targets <lat> <id>…` | The live grids that can take the cells (the same axis types, in order) |
| `lattice displaced plan <lat> <id>… --grid <grid> [--map <json>]` | Read before a restore: the cells that are ready, need a record, have other axes, or find their place taken. It changes nothing |
| `lattice displaced restore <lat> <id>… --grid <grid> [--map <json>] [--replace <ids>]` | Restore the ready cells into a grid; the others stay in Recovery |
| `lattice displaced remove <lat> <id>… [--yes]` | Delete displaced cells forever. Without `--yes` it names what goes |
| `lattice duplicates ls <lat> [<type>]` | The names that more than one record of a type has: a count for each type, or each name with the ids and what points at each record |
| `lattice duplicates enforce <lat>` | Turn on unique names (refused while a duplicate name exists). The CLI cannot turn it off |

## Activity and Events

| Command | What it does |
|---|---|
| `lattice activity <lat> [--limit n] [--cursor c]` | The changes in the words a person reads (the Activity page), newest first, with the source |
| `lattice events <lat> [--since <time>] [--kinds a,b] [--kind <kind>]… [--limit n]` | The raw events (the feed of automations and webhooks), with kind, source, record, and snapshots; the newest `--limit`, oldest first. `--since` takes epoch ms, an ISO date, or an age such as `2h` or `7d` |

## The Local Home

One local backend on this machine holds all the local lattices, with no sign-in, no NUU account, and no org. Each command works on it with `--local`. The home needs the Lattice functions of a checkout of the NUU monorepo: the CLI of the npm package refuses `local start` with `local_no_source`. The folder `~/.nuucognition/lattice/local` (`~/.nuucognition/lattice-dev/local` for `lattice-dev`; `LATTICE_LOCAL_DIR` replaces it) is private data.

| Command | What it does |
|---|---|
| `lattice local start [--allow-dirty]` | Start the local home (create it on the first run), and update it when this CLI is newer. `--allow-dirty` pushes functions whose source has changes that are not committed |
| `lattice local stop` | Stop the backend. The data stays; the next local command starts it again |
| `lattice local status` | The folder, the state, each version (backend, functions, this CLI), the update that the home needs, the migrations, and the backups |
| `lattice local update [--allow-dirty] [--force]` | Update the home to this CLI: a backup, the newer backend program, the functions, and the migrations. `--force` pushes the functions also when the home has the same version and source |
| `lattice local backup` | Copy the data into a new backup (the backend stops for the copy). The home keeps the newest 5 |
| `lattice local backups` | The backups, newest first, with the versions of each |
| `lattice local restore <backup>` | Restore the data and the versions of a backup. The data of now goes into a new backup first |
| `lattice --local <command>` | Any other command, on the local home: `lattice --local ls`, `lattice --local create "Notes"`, `lattice --local records ls notes Task` |

## Export, Import, and Upload

A lattice archive is one JSON file with one whole lattice: the schema, the records with their values and stages, the grid cells, and the sheet text, with names in place of ids. It leaves out the files of file properties, table views, grid views, card settings, automations, webhooks, inbound hooks, API keys, shares, the event history, deleted things, the order of the cards of a board lane, the records of a cell type in grid cells, and the record links, titles, joins, formats, and regions of sheets (the field `leftOut` names them). An archive file is private data. The NUU MCP refuses these commands (`embed_unsupported`).

| Command | What it does |
|---|---|
| `lattice export <lat> [--out <file>]` | Write one whole lattice to an archive (default: `<slug>.lattice.json` in this folder; `-` writes to stdout). With `--local`: a lattice of the local home |
| `lattice import <file> [--org <slug>] [--slug <slug>] [--name <name>]` | Make a new lattice from an archive (`-` reads stdin). The default org is your personal org (`local` on the local home); the default slug and name are those of the archive. A taken slug gets another slug, with a note. It never changes a lattice that exists. With `--local`: in the local home |
| `lattice upload <lat> [--org <slug>] [--slug <slug>] [--name <name>]` | Copy a lattice of the local home to the cloud in one step (a new lattice there; the local lattice stays). Needs the NUU login |

- An import matches records by name: two records of one name in one record type become one record, and the export names each such record type.
- An import that stops after it made the new lattice keeps the error code (`import_incomplete` when the cause has no code) and adds a hint that names the lattice that stays.
- An archive of a newer format refuses with `archive_newer`: update the CLI.

```bash
lattice --local export notes --out notes.lattice.json     # a local lattice to a file
lattice import notes.lattice.json --org acme              # the file to a new lattice in the cloud
lattice --local import notes.lattice.json --slug notes-2  # the file to a new lattice in the local home
lattice upload notes --org acme                           # export from the local home and import into the cloud, in one step
```
