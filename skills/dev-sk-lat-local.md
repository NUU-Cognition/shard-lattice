---
description: "Keep lattices on this machine with the local home of the lattice CLI (start, status, update, backup, restore, and --local on each command), and move a whole lattice as one archive file with lattice export, import, and upload, with the private-data rules"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start lat` if you haven't already.

# Skill: The Local Home and the Archive

Keep lattices on this machine with no NUU account, and move a whole lattice between places as one file. The local home is one local backend for all the local lattices of the machine: it has no sign-in and no org. An archive is one JSON file with one whole lattice, with names in place of ids, so an import works on the cloud and on the local home. The commands are in [[dev-knw-lat-cli]] § The Local Home and § Export, Import, and Upload; Recipes 20 and 21 of [[dev-knw-lat-recipes]] show each path.

> [!warning] The home folder and each archive file are private data
> They hold the data of the person. Keep them out of a Flint, out of Git, and out of a message. Write an archive into the scratch folder of the session, and remove it when the job is done.

# Input

- The job: start or check the local home, work in a local lattice, back up or restore the local home, export a lattice, import an archive, or upload a local lattice to the cloud
- The lattice or the archive file
- (Optional) The org of a new lattice in the cloud (default: the personal org of the person)

# Actions

1. **Check the place.** Each command without `--local` works on the cloud: `lattice` is production, `lattice-dev` is dev. Each command with `--local` (or with `LATTICE_HOME=local`) works on the local home. Name the place in each answer.
2. **Check the local home.** Run `lattice local status`. It shows the folder, the state, the version of the backend, of the functions, and of this CLI, the update that the home needs, and the backups.
   - "This CLI cannot make a local home" means that the CLI has no Lattice functions (the npm package). `lattice local start` then refuses with `local_no_source` and makes nothing. Stop and tell the person: the local home needs the CLI of a checkout of the NUU monorepo. The cloud commands still work.
   - "Local home none" means that the machine has no local home. Make one only when the person asks for it.
3. **Start the local home.** Run `lattice local start`. The first run creates the home (`~/.nuucognition/lattice/local`), gets the backend program, and pushes the functions. A later run starts it, and updates it when this CLI is newer (a backup first). `lattice local stop` stops the backend; the next local command starts it again.
4. **Work in a local lattice.** Put `--local` on each command: `lattice --local create "Notes"`, `lattice --local ls`, `lattice --local describe notes --json`. The other skills of this shard work the same way with `--local`. A local lattice has the owner `local`, and the local home has no sign-in: `lattice --local whoami` prints the local person.
5. **Back up and restore.** `lattice local backup` copies the data into a new backup (the backend stops for the copy; the home keeps the newest 5). `lattice local backups` lists them with their versions. `lattice local restore <backup>` puts back the data and the versions of a backup, and puts the data of now into a new backup first. Run a restore only when the person asks for it, and name the backup that it made.
6. **Export a lattice.** Run `lattice export <lat> --out "<scratch folder>/<slug>.lattice.json"` (`--local` for a lattice of the local home). The text names the counts and what the archive leaves out: files of file properties, table views, grid views, card settings, automations, webhooks, inbound hooks, API keys, shares, the event history, deleted things, the order of the cards of a board lane, and the titles, joins, formats, and regions of sheets. A record type with two records of one name gets a note: an import makes one record of each name. Tell the person what the copy loses.
7. **Import an archive.** Run `lattice import <file> [--org <slug>] [--slug <slug>] [--name <name>]` for the cloud, or `lattice --local import <file> [--slug <slug>]` for the local home. An import always makes a new lattice; it never changes one that exists. When the slug is taken, the new lattice gets another slug, and a note names it.
8. **Upload a local lattice.** Run `lattice upload <local lattice> [--org <slug>] [--slug <slug>] [--name <name>]`. It exports from the local home and imports into the cloud in one step. It needs the NUU login; the local lattice stays.
9. **When an import stops.** An import that stops after it made the new lattice leaves a part of the archive in that lattice. The error keeps its code (`import_incomplete` when the cause has no code), and its hint names the lattice. Tell the person. Delete that lattice only when the person agrees (`lattice delete <slug> --yes`, with `--local` on the local home), fix the cause, and import again.
10. **Read back.** Run `lattice describe <new lattice> --json` and `lattice records count <new lattice> <type>` (with `--local` when the lattice is local), and compare the counts with the text of the export.
11. **Clean up.** Remove each archive file that the session wrote when the job is done.

Through the NUU MCP, the local home and the archive commands refuse with `embed_unsupported`: the gateway runs on a server, with no local home and no local files.

# Output

- The place of each lattice that the job read or made: the local home, production, or dev
- The new lattice of an import or an upload, with its slug and its address
- The counts of the export and the import, and what the archive left out
- Each refusal with its code (for example `local_no_source`, `local_missing`, `archive_newer`)
- The path of each archive file that stays, or the note that the session removed it
