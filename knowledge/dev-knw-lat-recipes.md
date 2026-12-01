---
description: "Command sequences for common Lattice jobs: first look, a probe lattice, a small schema with records, a safe kind change, a CSV import, a saved view, grid cells, a capability through call, an automation, an address in a note, a restore, and for agents: a domain model with apply and describe, many records with records upsert --data, a grid from a table with grids construct, a grid read as a table, a grid filled with grids write, a sheet turned into records and a grid, a delete checked with recovery impact, and the look of a table checked and fitted; in a terminal: a local lattice uploaded to the cloud, and a whole lattice copied with export and import"
---

# Knowledge: Lattice Recipes

Command sequences for common jobs. Each recipe reads first, writes the smallest change, and reads back. The commands are in [[dev-knw-lat-cli]]; the value forms are in [[dev-knw-lat-model]]. The examples use the lattice `acme-crm`. For a test, use `lattice-dev` and a probe lattice (Recipe 2).

## 1. First Look at a Lattice

```bash
lattice whoami --json                      # the login and the orgs
lattice ls --json                          # the lattices that you can read
lattice describe acme-crm --json           # the record types, properties, options, stage sets, grids
lattice records count acme-crm Task        # how many records
lattice records ls acme-crm Task --limit 20 --json
```

Keep the property names, kinds, and option labels of `describe`. Use them in every later command.

## 2. A Probe Lattice for a Test

```bash
lattice-dev create "CLI Probe Kind Change" --org nuucognition --json   # note the slug in the answer
# … the test, with lattice-dev and that slug …
lattice-dev delete cli-probe-kind-change --yes                          # delete it forever when done
```

The name starts with `CLI Probe`, so a person and a later session can find and remove it. Never test in the Demo lattice or in a lattice of another person. A machine with only the npm package has no `lattice-dev`: make the probe lattice with `lattice` (production) in the same way, and delete it forever after the test.

## 3. A Small Schema with Records

```bash
lattice types create acme-crm Task --description "Work to do"
lattice props add acme-crm Task Status --kind select --options "Todo,Doing,Done"
lattice props add acme-crm Task Due --kind date
lattice props add acme-crm Task Owner --kind relation --relation-to Person
lattice stages create acme-crm Task Pipeline --stages "Backlog,Doing,Review,Done"
lattice records create acme-crm Task "Write the brief" --set Status=Todo --set Due=2026-11-01 --set Owner="Jane Smith"
lattice stages move acme-crm Task Pipeline "Write the brief" Doing
lattice records get acme-crm "Write the brief" --type Task --json      # read back
```

## 4. A Safe Kind Change

```bash
lattice props kind acme-crm Task Score number --dry-run --json   # what converts, what goes
# Tell the person the count of the values that go. Continue only when the person accepts the loss.
lattice props kind acme-crm Task Score number --yes
lattice records ls acme-crm Task --fields Score --limit 20 --json  # read back
```

With no loss, the command needs no `--yes`.

## 5. Import a CSV

`people.csv` has a header row: `name,Email,Company`. `Company` is a relation to `Company`, by name.

```bash
lattice records upsert acme-crm Person --file people.csv --dry-run --json   # the mapping and the first rows
lattice records upsert acme-crm Person --file people.csv --json             # rows, matched, created, ids, unknown, skipped
lattice records ls acme-crm Person --where Company="Acme Ltd" --json        # read back
```

Through the NUU MCP, or when the rows are short, give the rows inline with `--data` in place of `--file` (Recipe 13).

To change records that exist, start from an export with ids (`lattice records export acme-crm Person --format csv --with-id > people.csv`): a row with `_id` updates that record by id, also when two records share a name. A matched record keeps the values that the file does not have. Add `--replace` only when each matched record must keep only the values of the file; when it clears a value, it also needs `--yes`.

## 6. Find Records and Save the View

```bash
lattice records ls acme-crm Task --where Status!=Done --where Due<2026-11-01 --sort Due --json
lattice views create acme-crm Task "Due soon" --filter '{"op":"and","items":[{"property":"Status","operator":"is-not","value":"Done"},{"property":"Due","operator":"is-within","value":{"unit":"day","amount":7}}]}' --sort Due
lattice views show acme-crm Task "Due soon" --json
```

## 7. Write Grid Cells

A cell of a grid is markdown at one record for each axis, in axis order.

```bash
lattice grids create acme-crm "Who owns what" --axes Person,Company
lattice grids set acme-crm "Who owns what" "Account owner since **2025**" --at "Jane Smith,Acme Ltd"
lattice grids cells acme-crm "Who owns what" --json        # read back
lattice grids views create acme-crm "Who owns what" "By company" --rows Company --columns Person
```

`grids set` with an empty text clears the cell. A change of the axes of the grid moves the cells that lose their place to Recovery.

## 8. Turn On a Capability

```bash
lattice capabilities acme-crm --json                # the capabilities that are on
lattice capabilities acme-crm --on automations      # turn one on (ids or names, comma-separated)
```

The capabilities that a capability needs are turned on with it. Turn a capability on only when the person asked for it. Turning a capability off (`--off`) keeps the data.

The same change through `lattice call` (the skill [[dev-sk-lat-call]] shows when to use it): `lattices:setCapabilities` replaces the whole list, so read the list first and add to it.

```bash
lattice show acme-crm --json                        # the lattice id and its capabilities
lattice call lattices:setCapabilities --args '{"id":"<lattice id>","capabilities":["grids","stages","entity-cells","construct","export","automations"]}' --json
```

## 9. An Automation from a Spec File

The capability "Automations" must be on (Recipe 8). A spec can name record types, properties, options, stages, grids, records, and inbound hooks; the CLI sends ids.

```bash
lattice automations example > flag-overdue.json      # a whole spec with names (the reference goes to stderr)
# Change the trigger, the conditions, and the actions in flag-overdue.json.
lattice automations create acme-crm --file flag-overdue.json --json   # made off
# Inline, with no file (the form for the NUU MCP): lattice automations create acme-crm --spec '<the JSON of the spec>'

lattice automations run acme-crm "Flag overdue" --record "Write the brief" --test
lattice automations show acme-crm "Flag overdue" --runs 5 --json
lattice automations enable acme-crm "Flag overdue"
```

Templates fill text from the trigger: `"Overdue since {{now}}"`, `"{{entity.name}} is late"`, `"{{entity.values.Due}}"`.

## 10. Put the Address of a Record into a Note

```bash
lattice records get acme-crm "Jane Smith" --type Person --json   # the record id
lattice address acme-crm record "<record id>" --json             # idAddress: the id form; displayAddress: the slug form
```

Write the id form into the note (it never changes), for example `[@Jane Smith](@v1/acme/lattice/<lattice id>/record/<record id>#lattice)`. Show the display form to a person. `lattice resolve "<address>"` reads an address back.

## 11. Restore a Deleted Record

```bash
lattice recovery ls acme-crm --json                 # the deleted objects with their ids
lattice records restore acme-crm "<record id>" --json
lattice records get acme-crm "<record id>" --json     # read back
```

A delete hid the record and what depended on it; the restore brings all of it back. Recipe 18 checks a delete before it runs.

# Recipes for Agents

These recipes use the inline options, so they work the same in a terminal and through the NUU MCP. They start from a lattice with no record types (Recipe 2 makes one). Run them in order: each recipe uses the records of the recipes before it.

## 12. Model a Domain with `apply` and `describe`

Write the whole schema as one JSON spec. `apply` makes the missing things and never deletes, renames, or changes a kind, so a second run is safe.

```bash
lattice describe acme-crm --json                     # what exists: keep the names
lattice apply acme-crm --spec '{"types":[{"name":"Company","description":"A customer company","properties":[{"name":"Website","kind":"url"},{"name":"Size","kind":"number"}]},{"name":"Person","properties":[{"name":"Role","kind":"select","options":["Lead","Member"]},{"name":"Employer","kind":"relation","relationTo":"Company"}]},{"name":"Task","properties":[{"name":"Status","kind":"select","options":["Todo","Doing","Done"]},{"name":"Due","kind":"date"},{"name":"Owner","kind":"relation","relationTo":"Person"}],"stageSets":[{"name":"Pipeline","stages":["Backlog","Doing","Done"]}]}],"grids":[{"name":"Who owns what","axes":["Person","Company"]}]}' --dry-run
# The plan: one "+ create" line for each new thing, and each conflict. Read it, then run the same command with no --dry-run.
lattice description acme-crm "Customers, the people at them, and the work for them. Task Status is the state; Pipeline is the board."
lattice describe acme-crm                            # read back: the description, the types, the grids
```

- A relation needs its target type in the same spec or in the lattice. Put the types in any order: `apply` makes the types first.
- A property that exists with another kind is a conflict: `apply` refuses before any write and names it. `--skip-conflicts` applies the rest. Change a kind only with `props kind` (Recipe 4).
- When the spec needs a capability that is off (Stages, Grids, Cell types), `apply` refuses and names it. Add `--capabilities` only when the person asked for that capability.
- The description of the lattice is its README for the next agent: `describe` shows it first. Write in it what each record type is for.
- To copy a schema: `lattice describe <from> --json > model.json`, then `lattice apply <to> --file model.json --dry-run` (in a terminal).

## 13. Write Many Records with `records upsert --data`

```bash
lattice records add acme-crm Company --data '[{"name":"Acme Ltd","Website":"https://acme.example"},{"name":"Globex","Size":40}]'
lattice records upsert acme-crm Person --data '[{"name":"Jane Smith","Role":"Lead","Employer":"Acme Ltd"},{"name":"Tom Lee","Role":"Member","Employer":"Acme Ltd"}]' --dry-run
lattice records upsert acme-crm Person --data '[{"name":"Jane Smith","Role":"Lead","Employer":"Acme Ltd"},{"name":"Tom Lee","Role":"Member","Employer":"Acme Ltd"}]' --json
lattice records upsert acme-crm Person --data $'name,Role\nTom Lee,Lead\nAda Park,Member'   # CSV text: Tom changes, Ada is new
lattice records ls acme-crm Person --fields Role,Employer --json                              # read back
```

- `records add` only makes new records: a name that exists is skipped and never changed. `records upsert` makes new records and changes the records that match by name.
- A matched record keeps the values that the row does not have: after the CSV row, Tom Lee is a Lead and still has the Employer Acme Ltd.
- A relation takes the name of a record. A missing related record refuses the row: make the related records first (as `records add` does here for Company), or add `--create-missing`. A `--dry-run` also refuses a missing related record when `--create-missing` is given, so make the related records first when you want a dry run.
- The JSON answer of `upsert` is `{ type, rows, matched, created, ids, dryRun, unknown, skipped }`. Check `unknown` (columns that match no property) and `skipped`.

## 14. Make a Grid from a Table with `grids construct`

```bash
lattice grids construct acme-crm "Skills" --rows-type Person --columns-type Skill --table $'Person,Design,Code\nJane Smith,Expert,Some\nTom Lee,,Expert'
lattice grids show acme-crm "Skills"                  # the axes Person × Skill and the count of cells
```

- The first row holds the column records, the first column the row records; the first cell is ignored. The inside becomes the cells; an empty value makes no cell.
- `--rows-type` and `--columns-type` find a record type by name, else make it. A header name finds the record of that name (Jane Smith above is the record of Recipe 13), else makes it.
- `--column-groups a,b,…` adds a third axis between the rows and the columns (one group record for each column).
- The command needs the capability "Sheets".

## 15. Read a Grid as a Table with `grids read`

```bash
lattice grids read acme-crm "Skills"                  # markdown: the row records down the side, the column records across the top
lattice grids read acme-crm "Skills" --format csv
lattice grids read acme-crm "Skills" --filled --json  # only the rows and columns with a cell; the ids and the names of each row and column
```

- The rows are all the records of the row axis: Ada Park shows with empty cells. `--filled` keeps only the rows and the columns that have a cell.
- `--view <view>` uses the rows and the columns of a saved view; `--rows` and `--columns` choose the axes in place of a view.
- A cell with a record shows the record in brackets after its text, for example `Expert [Expert]` after `grids lift`.

## 16. Fill a Grid with `grids write`

```bash
lattice grids write acme-crm "Skills" --cells '[{"at":["Tom Lee","Design"],"content":"Learning"}]' --dry-run
lattice grids write acme-crm "Skills" --cells '[{"at":["Tom Lee","Design"],"content":"Learning"}]'
lattice grids write acme-crm "Skills" --table $'Person,Design,Writing\nAda Park,Some,Expert' --create-missing   # Writing is a new Skill
lattice grids read acme-crm "Skills" --filled         # read back
```

- `--cells` names one record for each axis in `at`, in axis order. An empty `content` clears the cell.
- `--table` works for a grid of two axes. An empty table cell changes nothing; add `--clear-empty` to clear those cells.
- A record name that does not exist refuses before any write and names it ("These records do not exist. Skill: Writing."). Add `--create-missing` only when the new records are part of the request.
- To make a record from the text of a cell, run `lattice grids lift acme-crm "Skills" --at "Jane Smith,Design" --type <record type>`. The record type must exist when the grid has no cell type.

## 17. Turn a Sheet into Records and a Grid

A person often starts with a table on a sheet. The titles turn it into a grid: the records of the column titles and the row titles are the axes, and the cells between them are the grid cells.

```bash
lattice sheets create acme-crm "Room plan"
lattice sheets paste acme-crm "Room plan" A1 --text $',Mon,Tue\nRoom 1,Jane Smith,\nRoom 2,,Tom Lee'
lattice sheets make-records acme-crm "Room plan" B1:C1 --new-type Day --heads column
lattice sheets make-records acme-crm "Room plan" A2:A3 --new-type Room --heads row     # the cells B2:C3 move into a grid
lattice sheets regions acme-crm "Room plan" --json     # the region, its grid (name and _id), and its titles
lattice grids rename acme-crm "<grid id>" "Room days"  # the grid id of the region
lattice grids read acme-crm "Room days"
```

- `make-records --heads` makes the records and the titles in one step. The second step makes the region: its cells move into a new grid named after the axes ("Room × Day"). Rename the grid by its id.
- `sheets show acme-crm "Room plan" --format markdown` shows the sheet as a person sees it, with the text of the grid cells.
- To show the cells of a grid that exists, run `sheets bind <lat> <sheet> <region> --grid <grid>`. A bind moves no cell: the cells of the grid of before stay in that grid. So use `bind --new` only for a region with no cells yet.
- `sheets construct --header-row <n> --header-col <letter> --name <grid>` makes a separate grid from a table on the sheet, and the sheet stays as it is.

## 18. Check a Delete with `recovery impact`

```bash
lattice recovery impact acme-crm "Tom Lee" --type Person   # what the delete also hides (grid cells, …), or why it is refused
lattice recovery impact acme-crm Person --kind type        # a record type: here refused, because Task › Owner points at Person
lattice records delete acme-crm "Tom Lee" --type Person
lattice recovery ls acme-crm                               # Tom Lee is in Recovery
lattice recovery restore acme-crm "Tom Lee" --kind record
lattice records get acme-crm "Tom Lee" --type Person --fields Role,Employer   # read back: the values came back
```

- Tell the person what `recovery impact` names before a delete of a record type, a grid, or many records.
- A restore brings the record back with its values and its grid cells. Only `recovery purge --yes` destroys a deleted item.


## 19. Check and Fit the Look of a Table

```bash
lattice layout check acme-crm Task                  # each column: width, wrap, content p95/max, the problems with a fix, the plan
lattice layout fit acme-crm Task --dry-run          # the changes of the fit; writes nothing
lattice layout fit acme-crm Task                    # write them: widths to the content, long text wraps at 320 px
lattice layout fit acme-crm Task --columns Notes --fit-cap 400   # one column, with a wider cap
lattice layout check acme-crm Task --json           # read back: "counts": { "warnings": 0, … }
lattice grids views check acme-crm "Room Hosts" Default
lattice sheets fit acme-crm "Plan" --dry-run
```

- The rule: a column takes the width of its widest value up to the fit cap (320 px). A wider text wraps at the cap when it takes 6 lines or fewer; a longer text keeps one line, and the card shows it. A checkbox and a grid column are not measured.
- The bulk writes (`records upsert`, `records add`, `grids construct`, `sheets paste`) fit the columns with no stored width or wrap after the write; `--no-fit` turns that off. A width that a person set never changes there.
- `too-wide` means that the shown columns do not fit a screen of 1440 px (`--viewport`). The fit does not hide a column: ask the person which columns to hide (`lattice layout set … --hide`), or make a view with fewer columns.
- The check measures with the width table of Inter, the font of the tables, within a few px of the app. It reads the first 2000 records of a type (`sampled` says when there are more).

# Recipes for the Terminal

These recipes need a terminal: the NUU MCP refuses the local home and the archive commands (`embed_unsupported`). An archive file holds the data of the person: write it into the scratch folder of the session, never into a Flint or Git, and remove it after the job.

## 20. Keep a Lattice on This Machine, Then Upload It

The local home needs the CLI of a checkout of the NUU monorepo (the npm package refuses `local start` with `local_no_source`).

```bash
lattice local status                                   # the folder, the state, the versions; "This CLI cannot make a local home" stops here
lattice local start                                    # create the home on the first run, else start it
lattice --local create "Field Notes" --json            # a local lattice: no account, the owner is local
lattice --local apply field-notes --spec '{"types":[{"name":"Note","properties":[{"name":"Topic","kind":"text"}]}]}'
lattice --local records add field-notes Note --data '[{"name":"First visit","Topic":"Site"}]'
lattice local backup                                   # a backup before a large change (the home keeps the newest 5)
lattice upload field-notes --json                      # a new lattice in the personal org of the cloud; the local lattice stays
lattice describe field-notes                           # read back in the cloud (the note of the upload names another slug when this one is taken)
```

- Name the place in each answer: a command with `--local` is the local home; a command without it is the cloud.
- `lattice local restore <backup>` puts back a backup, and it puts the data of now into a new backup first. Run it only when the person asks for it.

## 21. Copy a Whole Lattice with `export` and `import`

```bash
lattice export acme-crm --out "$ORBH_SCRATCH_DIR/acme-crm.lattice.json"   # the counts, and what the archive leaves out
lattice import "$ORBH_SCRATCH_DIR/acme-crm.lattice.json" --slug acme-crm-copy --name "Acme CRM copy" --json
lattice describe acme-crm-copy                                            # read back: the types, the grids, the sheets
lattice records count acme-crm-copy Task                                  # compare with the counts of the export
rm "$ORBH_SCRATCH_DIR/acme-crm.lattice.json"
```

- The archive leaves out files, views, automations, webhooks, API keys, shares, the event history, and Recovery: tell the person before the copy.
- An import always makes a new lattice. Records of one name in one record type become one record: the export names each such record type.
- `lattice --local import <file>` puts the copy into the local home; `lattice --local export <lat>` copies a local lattice.
- When an import stops, its hint names the new lattice that stays with a part of the archive. Delete it only when the person agrees (`lattice delete <slug> --yes`), fix the cause, and import again.
