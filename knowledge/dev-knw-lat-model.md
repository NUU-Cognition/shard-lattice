---
description: "The data model of NUU Lattice v1 for the CLI: lattices, record types, properties and the value form of each kind, stages, grids, cells, views, sheets, table views with the filter JSON, automations, access, the cloud and the local home, capabilities, recovery, addresses, limits, and error codes"
---

# Knowledge: The Lattice Model

The data model that the `lattice` CLI reads and writes, with the exact value forms. The backend is the Convex app `apps/nuu-lattice` of the Main repo (`convex/schema.ts`). The commands are in [[dev-knw-lat-cli]].

## Layers

```
Lattice (container: owner org, slug, capabilities)
├── Record types ──── Properties (kind, options, relationTo)
│   └── Records ───── values { propertyId: value }, stages { stageSetId: stageId }
├── Stage sets ────── Stages (ordered)
├── Grids ─────────── axes = record types; Cells = markdown at one record per axis
│   └── Views ─────── which axes are rows, which are columns
├── Sheets ────────── free cells with their own kind and format
├── Table views ───── saved filter, sort, columns, mode on a record type
├── Automations, Webhooks, Inbound hooks, API keys, Shares
├── Events ────────── one row per data change
└── Recovery ──────── deleted objects and displaced cells
```

- **The description of a lattice is its README for an agent.** `lattice describe` shows it first. Write in it what the lattice is for and what each record type means.
- **Lattices are isolated.** A value, a cell, or a relation never points at a thing of another lattice (`cross_lattice`).
- **The code names.** The backend names a record type `entityTypes` and a record `entities`. Function paths and JSON keep these names (`entities:update`, `typeId`, `entityId`). Text for a person says "record type" and "record".
- **System record types.** A stage set, the options of a `select`, and the value set of a date axis each have a hidden system record type. `lattice describe` shows them inside their owner; do not write to them directly.

## Record Types and Records

| Field | Meaning |
|---|---|
| `name` | The name of the record type, or the name of the record. The name of a record is its display identity |
| `description` | Free text of a record type |
| `order` | The order in lists |
| `values` | A record's values, keyed by property id |
| `stages` | A record's stage in each stage set: `{ stageSetId: stageId }`. An absent key is "no stage" |
| `card` | What a record type shows on a card ("Card shows") |
| `layout` | The column widths, order, hidden columns, formats, row height, and wrap of the record table |

**Unique names.** A lattice can turn on unique names. Then a create or a rename refuses a name that a live record of the type already has (`duplicate_name`, with `data.existingId`). With unique names off, two records can share a name: then use the id or the address.

## Values by Kind

The value of a property is stored in `values[propertyId]`. The CLI parses `--set <prop>=<text>` by the kind of the property. `--values '<json>'` passes JSON as it is, keyed by property name or id.

| Kind | Interface label | Stored value | `--set` text | JSON value |
|---|---|---|---|---|
| `text` | Text | string | as is | `"Hello"` |
| `markdown` | Rich text | string (markdown) | as is | `"**Bold** and [Jane](entity:<id>)"` |
| `number` | Number | finite number | `42`, `3.5` | `42` (a string `"42"` is refused) |
| `boolean` | Checkbox | `true` or `false` | `true/false`, `yes/no`, `y/n`, `1/0`, `on/off` | `true` |
| `date` | Date | string `YYYY-MM-DD` (an ISO datetime that starts with it is accepted) | `2026-11-01` | `"2026-11-01"` (never a number) |
| `url` | Web address | string | `https://acme.example` or `acme.example/path` | `"https://acme.example"` |
| `select` | Select | the **id of the option** | the option label (case-insensitive) or the option id | an option id, or a live option name |
| `relation` | Relation | one record id | a record name, id, or address | `"<recordId>"` |
| `relations` | Relations | an array of record ids, no duplicates | names, ids, or addresses separated by `,` | `["<id1>", "<id2>"]` |
| `file` | File | an array of 1 to 20 file items | registered file ids separated by `,` (use `lattice files upload`) | `["<fileId>"]` |
| `image` | Image | an array of 1 to 20 file items (images only) | registered file ids separated by `,` | `["<fileId>"]` |

- **Clear a value.** `--set <prop>=` (an empty value). In JSON, `null`, `""`, or `[]` in a patch clears the value.
- **A file item** is `{ id, name, size, type, url, width?, height? }`. At most 20 files in one cell, 25 MB for one file, and 5000 files in one lattice. An `image` takes only png, jpeg, gif, webp, avif, and svg. An automation cannot set a `file` or an `image`.
- **A relation** must point at a record of the type `relationTo`, in the same lattice.
- **A `select` value is an option id.** A JSON read gives the id. `lattice describe` maps each option id to its label. A rename of an option keeps every value.
- **Rich text mentions.** A mention of a record of the lattice is `[Name](entity:<recordId>)`. A mention of another NUU thing is `[@Title](@v1/…)`.
- **Unknown properties.** The friendly commands refuse an unknown property name with `not_found` and list the properties. Through `lattice call`, the backend drops an unknown property id with no error: check the ids against `lattice describe` first.

### Patch and Replace

- `entities:update` takes `patch` (a merge: the keys that you do not send stay) or `values` (a replace of the whole record). Send `patch`. `lattice records update` sends a patch.
- `entities:bulkUpsert` **replaces** the values of a record that it matches: a property that the row does not have is cleared. `lattice records upsert` merges each row onto the stored values first, so the values that the file lacks stay. `lattice records upsert --replace` keeps the replace. With `lattice call entities:bulkUpsert`, send every property that must stay.

## Stages

- A stage set belongs to one record type, and a record type can have many stage sets. The stages of a set are ordered.
- A record is at zero or one stage of each set. A move writes a `stageTransitions` row and a `stage.changed` event.
- A board is a table view in the mode `board`: one lane for each stage of a stage set.
- A property can be scoped to a stage set or to one stage. Its value stays on the record when the record leaves the stage.

## Grids, Cells, and Views

- A **grid** has two or more ordered **axes**. Each axis is a record type; one type can be on two axes (A × A, with the labels "From" and "To").
- A **cell** is markdown at one tuple: one record for each axis (`at`, in axis order). A cell keeps its text when a view changes. A cell can also point at one record ("Make a <Type> from this text", `grids lift`): the text stays, and the cell then shows the record.
- **Cell type** ("Cell types" capability): a record type whose records sit in the cells of a grid. It has one derived relation property for each axis, so the place of a record and its relations are one fact. A grid can allow one or many records for each place.
- **Direction**: an A × A grid can be symmetric. Then (a, b) and (b, a) are one cell.
- A **view** of a grid chooses which axes are rows and which are columns, in what order. A view never changes a cell.
- A change of the axes of a grid can move cells out of their place. These cells become **displaced cells** in Recovery. Nothing is lost.

## Sheets

A sheet (code name `scratchpad`) is a free grid of cells in a lattice, with A1 addresses (`B3`; a range is `A1:D10`). A sheet has at most 2000 rows and 200 columns. Each cell holds markdown and its own format. A sheet needs the capability "Sheets" (`construct`).

- **Record cell.** A cell that holds exactly one mention of a record (`[Name](entity:<recordId>)`). "Make records" turns the text of cells into records of one record type, and the cells into record cells.
- **Title.** A record cell can be a title: "Column title" (it holds the cells below it), "Row title" (the cells right of it), or "Both". A title holds the cells until the next title on that axis. A title directly after another title of the same axis joins its chain, so a cell can have two or more row titles or column titles.
- **Grid cell.** A cell that a row title and a column title hold. Its text lives in a grid, not in the sheet: the grid whose axes are the record types of the titles, row titles first. A write to a grid cell writes the grid, and a read of it reads the grid.
- **Region.** The grid cells of one chain of row titles and one chain of column titles. A region shows one grid. The first text of a region makes its grid (named after the axes, "Room × Day"). A bind points a region at another grid with the same axes; no cell moves. The interface shows a region as its grid.
- **Join.** A joined cell spans a rectangle. A join keeps the texts of the cells, one paragraph each; a joined title holds each column or row of its span.
- An insert or a delete of rows or columns moves the stored cells, the formats, the joins, and the titles. A step that would move a grid cell refuses: the text of a grid cell lives in its grid under the records of its titles.

## Table Views, Filters, and Sorts

A table view is a saved `filter`, `sort`, `groupBy` (a stage set), `hiddenColumns`, `columnOrder`, and `mode` (`table` or `board`) on a record type. It never changes a record.

**FilterGroup**: `{ "op": "and" | "or", "items": [FilterCondition | FilterGroup, …] }`, nested at most 8 deep.
**FilterCondition**: `{ "property": <key>, "operator": <op>, "value"?: <value> }`. The key is a property id, `"name"`, or `"stage:<stageSetId>"`.
**SortSpec**: `{ "property": <key>, "direction": "asc" | "desc" }`.

| Kind | Operators | Value |
|---|---|---|
| text, markdown, url, `name` | `is`, `is-not`, `contains`, `does-not-contain`, `starts-with`, `ends-with`, `is-empty`, `is-not-empty` | string, case-insensitive |
| number | `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `is-empty`, `is-not-empty` | number; `between` takes `[low, high]` |
| date | `is`, `is-before`, `is-after`, `is-on-or-before`, `is-on-or-after`, `is-within`, `is-empty`, `is-not-empty` | `"YYYY-MM-DD"`; `is-within` takes `{ "unit": "day" \| "week" \| "month", "amount": n }` (a negative amount is the past) |
| boolean | `is-true`, `is-false` | none |
| select | `is`, `is-not`, `is-any-of`, `is-none-of`, `is-empty`, `is-not-empty` | option **id**; a list for `is-any-of` and `is-none-of` |
| relation, relations | `contains`, `does-not-contain`, `is-empty`, `is-not-empty` | record id or a list of ids |
| stage (`stage:<stageSetId>`) | `is`, `is-not`, `is-any-of`, `is-empty` | stage id or a list |
| file, image | `contains`, `is-empty`, `is-not-empty` | part of a file name |

```json
{ "op": "and", "items": [
  { "property": "<statusPropertyId>", "operator": "is-any-of", "value": ["<optionId1>", "<optionId2>"] },
  { "op": "or", "items": [
    { "property": "<duePropertyId>", "operator": "is-within", "value": { "unit": "day", "amount": 7 } },
    { "property": "name", "operator": "contains", "value": "urgent" } ] } ] }
```

An operator that needs a value and has none is ignored. `lattice records ls --where <prop>=<value>` builds an `is` condition for you (for a select, from the label).

## Automations

An automation has a `trigger`, optional `conditions` (a FilterGroup on the record of the trigger), and an ordered list of `actions`. A new automation is off (`enabled: false`). Chains stop at depth 3. The capability "Automations" must be on.

**Names or ids.** The backend stores ids. Through `lattice automations create` and `update`, each record type (`typeId`), property (a key of `values`, a condition, `properties`), option, stage set (`stageSetId`), stage (`stageId`, `toStageId`), grid (`gridId`), record (`entityId`, `at`), and inbound hook (`hookId`) can be a name: the CLI sends ids. Through `lattice call automations:create`, send ids. `lattice automations example` prints a whole spec with names and the reference.

| Trigger `kind` | Fields |
|---|---|
| `entity.created`, `entity.deleted`, `entity.restored` | `typeId` |
| `entity.updated` | `typeId`, `properties?` (property ids; empty is any property) |
| `entity.matches` | `typeId`, `filter` |
| `stage.changed` | `typeId`, `stageSetId`, `toStageId?` |
| `cell.updated`, `cell.displaced`, `cell.restored`, `grid.shape_changed` | `gridId` |
| `schedule` | `every`: `hour`, `day`, or `week`; `at?` `"HH:MM"` (UTC); `typeId?`; `filter?` (needs `typeId`) |
| `webhook` | `hookId` (an inbound hook) |
| `manual` | `typeId?` |

| Action `kind` | Fields |
|---|---|
| `update-entity` | `target`: `"trigger"` or `{ "entityId": … }`; `values`: `{ propertyId: template }` |
| `create-entity` | `typeId`, `name`, `values` |
| `delete-entity` | `target: "trigger"` |
| `move-stage` | `target: "trigger"`, `stageSetId`, `stageId` |
| `set-cell` | `gridId`, `at` (one template for each axis, at least 2), `content` |
| `send-webhook` | `url`, `method` (`POST` or `PUT`), `body`, `headers?` |
| `condition` | `filter`, `then` (actions), `else?` (actions); at most 4 levels |
| `log` | `message` |

A value of an action is a template: text with `{{…}}` slots. The slots are `{{entity.name}}`, `{{entity.id}}`, `{{entity.values.<property>}}` (a property name through the CLI, else its id), `{{event.kind}}`, `{{payload.<path>}}` (the body of an inbound hook), `{{cell.content}}`, and `{{now}}`. The rendered text is converted to the kind of the property: a number is parsed, `true/yes/1/on/checked` and `false/no/0/off/unchecked` give a boolean, relations split on `,`, and an empty text clears the value.

```json
{ "name": "Flag overdue", "enabled": false,
  "trigger": { "kind": "entity.updated", "typeId": "Task", "properties": ["Due"] },
  "conditions": { "op": "and", "items": [
    { "property": "Due", "operator": "is-before", "value": "2026-10-20" },
    { "property": "Status", "operator": "is-not", "value": "Done" } ] },
  "actions": [
    { "kind": "update-entity", "target": "trigger", "values": { "Status": "Blocked", "Notes": "Overdue since {{now}}" } },
    { "kind": "log", "message": "{{entity.name}} is overdue ({{entity.values.Due}})" } ] }
```

This spec uses names, so it works with `lattice automations create`. The CLI sends only `name`, `description`, `trigger`, `conditions`, `actions`, and `enabled`; it drops `id`, `_id`, and `latticeId` with a note. With `lattice call automations:create`, replace each name with its id and add `"latticeId"`.

## Access

- Each lattice has an **owner org** (`lattices.owner`, an org slug of NUU Orgs). The members of the org read and change the lattice. The owners and admins of the org also delete it, move it to another org, and make API keys.
- A **share** gives one person access by email: `viewer` (read) or `editor` (read and write). A share is `pending` until the person accepts it. At most 50 shares in a lattice.
- The CLI uses the access of the person who signed in. A lattice with no access answers `not_found`, the same as a missing lattice.
- An **API key** (for the REST API under `/api/v1`) has the scopes `read` and `write`, works only while the lattice keeps its owner org, and is shown once at the create. The CLI does not need an API key.

## The Cloud and the Local Home

A lattice lives in one place:

| Place | Bin and flag | Access |
|---|---|---|
| The cloud, production | `lattice` | The NUU login; the owner org of the lattice and its shares decide the access |
| The cloud, dev | `lattice-dev` (a checkout only) | The dev login |
| The local home of this machine | `--local` on each command | No sign-in and no org: one person, and the owner of each lattice is `local` |

- A lattice never moves between places. `lattice export` and `lattice import` copy it through an archive file, and `lattice upload` copies a local lattice to the cloud in one step. A copy is a new lattice with new ids.
- The local home runs the same Lattice functions as the cloud, so each command and each rule of this file works there. It needs the functions of a checkout of the NUU monorepo.

## Capabilities

A capability is a module that a lattice turns on or off with `lattice capabilities <lat> --on <list>` or `--off <list>`. Turning a capability off keeps the data. A call that needs a capability that is off refuses with `capability-disabled`.

| Id | Label | Needs | On in a new lattice |
|---|---|---|---|
| `grids` | Grids | — | Yes |
| `stages` | Stages | — | Yes |
| `entity-cells` | Cell types | `grids` | Yes |
| `construct` | Sheets | `grids` | Yes |
| `export` | Export | `grids` | Yes |
| `automations` | Automations | — | No |
| `webhooks` | Webhooks | — | No |
| `api` | API | — | No |

## Recovery

- **Delete** hides an object and what depends on it. The kinds are `entity` (a record), `entityType` (a record type), `grid`, and `scratchpad` (a sheet). A restore brings the object back whole.
- **Delete forever** destroys data and cannot be undone: `recovery:purge` of a deleted object, `displaced:remove`, and `lattices:remove` (the whole lattice).
- **Displaced cells** are cells that lost their place when the shape of a grid changed. They hold a snapshot and can be restored into a grid with a check.
- `removeMany` and `restoreMany` take at most 600 records in one call.

## Events

Every data change writes an event: `kind` (for example `entity.created`, `entity.updated`, `stage.changed`, `cell.updated`, `cells.changed`), `source` (`ui`, `api`, `automation`, `seed`, `system`, `webhook`), `changedProperties`, `before`, `after`, and `depth`. A write of more than 20 cells of one grid emits one `cells.changed` event. Events stay 90 days.

## Addresses

Each lattice, grid, record type, and record has a v1 address. The place is always `#lattice`, and the owner is the org slug of the lattice.

| Thing | Id form (stored) | Display form (with an alias) |
|---|---|---|
| Lattice | `@v1/<org>/lattice/<latticeId>#lattice` | `@v1/<org>/lattice/<slug>#lattice` |
| Grid | `@v1/<org>/lattice/<latticeId>/grid/<gridId>#lattice` | `@v1/<org>/lattice/<slug>/grid/<alias>#lattice` |
| Record type | `@v1/<org>/lattice/<latticeId>/record-type/<typeId>#lattice` | `@v1/<org>/lattice/<slug>/record-type/<alias>#lattice` |
| Record | `@v1/<org>/lattice/<latticeId>/record/<recordId>#lattice` | `@v1/<org>/lattice/<slug>/record/<alias>#lattice` |

- The slug of a lattice is its alias. A grid, a record type, or a record has an alias only after a person adds one; the alias is unique for each kind in the lattice.
- An old alias or an old slug still resolves to the same thing, with the answer `moved` and the current address. An old alias never names another thing.
- Only an owner of the lattice adds or changes an alias (`owner-only`). A taken alias refuses with `name-taken`.
- A thing with no alias shows its id in the display form, after the slug: `@v1/<org>/lattice/<slug>/record/<recordId>#lattice`.
- `lattice resolve` takes both forms. In JSON, every CLI output with an address gives `idAddress` and `displayAddress`.
- Put the id form into a note or another system: it never changes. Show the display form to a person.

## Limits

| Limit | Value |
|---|---|
| A read of a whole record type (kind change, merge, reorder, duplicate check) | 3500 rows or 12 MB, then `too_large` |
| One page of records (`entities:pageByType`) | 1 to 1000 rows, 8 MB |
| One operation | 24000 documents or 12 MB read; 8000 documents or 8 MB written |
| `entities:search` | 20 hits by default, at most 200 |
| A delete or a restore of many records | 600 records in one call |
| One sheet | 20 000 cells, 8 MB of text, 2000 linked records; one insert or delete moves at most 6000 cells |
| One sheet write (`scratchpads:setCells`) | 8000 cells; the CLI sends parts of 500 cells |
| One format of a sheet range | 2500 places; the CLI sends row bands |
| Files | 20 in one cell, 25 MB for one file, 5000 in one lattice |

## Error Codes

| Code | Meaning |
|---|---|
| `invalid` | A wrong argument or value, an ambiguous name, or an access refusal such as a view-only share |
| `not_found` (also `not-found`) | Missing, archived where a live object is needed, or no access |
| `cross_lattice` | A reference leaves its lattice |
| `duplicate_name` | A live record or record type has this name; `data.existingId` holds its id |
| `collision` | Two cells or records want one place; `data.collisions` lists them |
| `constraint` | A rule of a grid refuses the write |
| `too_large` | The read or the write is above the budget |
| `in_use` | The thing is in use; `data.properties` names where |
| `capability-disabled` | The capability of the call is off in the lattice |
| `unauthenticated` | No valid login |
| `network` | The CLI did not reach the backend (a CLI code, not a backend code) |
