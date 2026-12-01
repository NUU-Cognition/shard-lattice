---
description: "Attach files and images to a file or image property of a record: write one from inline content with lattice files add, upload local files in a terminal, list them, give a signed read address, download them, remove them, and count the files of a lattice"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start lat` if you haven't already.

# Skill: Attach Files

Put files into a property of the kind `file` or `image` of one record. A cell of these kinds holds 1 to 20 files. Images render in the app.

# Input

- The lattice, the record, and the property (its kind is `file` or `image`)
- The content of the file (text, or base64 bytes), or the paths of local files in a terminal
- (Optional) The bin: `lattice` (production) or `lattice-dev` (dev data)

# Actions

1. **Check the property.** Run `lattice describe <lat> --json`, and check that the kind of the property is `file` or `image`. For `image`, send only image files.
2. **Add a file from inline content.** Run `lattice files add <lat> <record> <prop> --name <file name> --text "<content>" --json` for text, or `--base64 <bytes>` for any bytes. The extension of `--name` gives the content type (`notes.md` is `text/markdown`); `--content-type` sets another one. The files that were there stay. This is the only way through the NUU MCP.
3. **Upload local files (terminal only).** Run `lattice files upload <lat> <record> <prop> <path>… --json` (25 MB each at most). The NUU MCP refuses this command: use `files add`.
4. **List.** Run `lattice files ls <lat> <record> <prop> --json` to see the files of the cell, each with its id, name, size, and content type. `--urls` adds a signed address for each file.
5. **Give a read address.** Run `lattice files url <lat> <record> <prop> [<file>…] --json`. Each address ends in 1 to 2 hours, and anyone with the address can read the file until then: give it only to the person who asked.
6. **Remove.** Run `lattice files remove <lat> <record> <prop> <file>… --json` to take a file out of the cell (by id or name). The stored file stays with the lattice, so an undo or a restore keeps it whole.
7. **Download (terminal only).** To save the files of a cell on this machine, run `lattice files download <lat> <record> <prop> --out <dir>` (all files, or name them). Add `--force` only to write over a file that exists. Through the NUU MCP, use `files url`.
8. **Count.** `lattice files usage <lat>` gives the count of the files of the lattice and the most that it can hold (5000).
9. **Read back.** Run `lattice files ls` again, and check the count against the request.

# Output

- The files of the cell after the change, each with its id and its name
- Each refusal with its code (for example `too_large` above 20 files, `invalid` for a wrong kind, `embed_unsupported` for a local file through the NUU MCP)
