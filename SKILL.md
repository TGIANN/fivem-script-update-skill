---
name: fivem-script-update-skill
description: Update FiveM resources on a server to new versions while carrying the server's own settings over onto the new version. Use when the user drops new versions of one or more scripts into a folder and says "update these scripts", "a new version came out", "replace the old script but keep my settings", or points at a downloaded zip of a script they already run. Covers matching new folders to installed resources, a full backup, finding the server's own changes (three-way, from old stock, the server's copy, new stock), installing the new version untouched, re-applying the changes in the new version's format (Lua config files compared key by key, renamed keys, configs moved to data/*.json, editable files, language files), escrowed (FXAP) files, and the final report.
---

# FiveM script update

The user gives a folder with new versions of scripts they already run. For each one: back up the installed copy, find what the server changed in it, remove it completely, install the new version as shipped, then re-apply the server's changes so they fit the new version. Then report.

"Ours" below means the server's installed copy and every change the server owner made to it. "Old stock" is the version the vendor shipped and the server installed. "New stock" is the new download.

## Hard rules

1. **Back up first, always.** Before anything is deleted, copy every resource you will touch to a backup folder **outside** the server's `resources` folder (a copy inside it is loaded as a second resource). Use a dated folder such as `<server root>/../script-update-backup/<date>/<name>/`, or a folder the user names. Git, if the server uses it, is extra safety, not a replacement for the backup.
2. **Never copy an old file over a new one.** Every changed file is rebuilt from the new version's file, with our values written into the new structure. The new version may have changed comments, order, keys, types, defaults, or moved settings to another file.
3. **Delete the old resource fully before installing.** UI builds, streamed files and file lists change between versions; files left over from the old version cause bugs.
4. **Removed options stay removed.** If no code in the new version reads an option, do not add it back. List it in the report with its old value.
5. **New options keep the new default**, unless one of our old settings clearly maps to it (a renamed or moved key). Then carry our value.
6. **Carry values exactly.** Coordinates, item names, prices, job names, texts and behavior are copied as they are, never "improved".
7. **Stay inside the job.** Work only in the drop folder, the matched resource folders and the backup folder. Do not edit `server.cfg`, other resources or the database.
8. **Do not restart resources, run SQL or commit.** Say which resources need a restart and which SQL must be run; the user does it. Commit only if the user asks.
9. **Secrets stay with the owner.** Never print license keys, database passwords, bot tokens, API keys or webhook URLs in chat output or logs. A file that holds them and that the vendor did not change is restored whole from the backup (a file copy, nothing passes through the chat). Only when such a value would have to be rewritten into a changed file, leave it at the new default and list the file and key in the report so the owner puts the value back.
10. **The server should be stopped**, or at least the resource stopped, while you rewrite its files. Scripts with an in-game admin panel save `data/*.json` while running and can overwrite your work.

## 1. Inventory

- List the drop folder. Each folder with an `fxmanifest.lua` (or `__resource.lua`) is a resource. A folder may also be a `[category]` wrapper or a zip: unpack zips into a new empty folder first and treat the content as untrusted (do not run anything from it).
- Find our copy by folder name across the server's `resources` tree (also inside `[category]` folders). Keep our location, not the drop's. If there is no match or more than one, ask. A resource with no installed copy is only installed if the user says so.
- Read both `fxmanifest.lua` files: `version`, `escrow_ignore`, `files`, scripts, dependencies. Note the version jump (old → new). If the "new" version is lower than ours, or the drop is missing files our copy has, stop and ask: it may be an older build.
- Show the user the matched list (name, our path, old → new version) before deleting anything, unless they already said to go ahead.

## 2. Backup and safety checks

For each matched resource:

- Copy the whole resource folder to the backup folder (hidden files included). This also saves runtime files that are not in any download: saved JSON data, caches, uploaded media, databases kept in files, API keys written by the script.
- If the server is a git repository:
  - `git status --porcelain -- <path>`: uncommitted changes are ours too. Compare against the working tree, not only `HEAD`.
  - `git ls-files --others --ignored --exclude-standard -- <path>` lists git-ignored runtime files; make sure the backup has them.
- Note folders that hold live data and must survive the update (for example a media or storage folder the script writes into). If the new download also ships that folder, its files would overwrite ours: keep our copy from the backup and check what the download adds there.

## 3. Find our changes (three-way)

We need three trees: **old stock**, **ours**, **new stock**.

Old stock, in order of preference:

1. **The old download** the user kept (the zip of the version they installed). Unpack it next to the drop.
2. **Git history**: the commit that installed the old version (`git log --follow -- <path>/fxmanifest.lua`, look for the change of `version` to the old value). Check that commit did not also contain our edits; if it did, take the commit before it for the stock files.
3. **Neither exists**: compare ours with new stock directly and decide per difference whether it is ours or the vendor's. Vendor changes: comments, many defaults changing at once, new keys, restructured tables that match the new version's style. Ours: single values such as coordinates, prices, job and item names, translated texts, toggles set to `false`. When a difference cannot be decided, ask. Say in the report that the old stock was not available.

Then:

- `diff -r <oldStock> <ours>` (or `git diff <stockCommit> -- <path>`) lists everything we changed. Read it fully.
- `diff -r <oldStock> <newStock>` shows what the vendor changed: added or removed files, renamed keys, moved sections, changed editable functions.
- Read the vendor's update notes for this version, if the script's documentation has an "Updating from an older version" section or a changelog. Read it **before** changing anything: it may say that old data is not read any more, that a config moved to an admin panel, or that SQL must be run.
- Our changes can be anywhere: `config*.lua`, `configs/*`, `languages/*` or `locales/*`, `*editable*.lua`, `data/*.json`, `fxmanifest.lua`, SQL files, item images, sounds, streamed files, and for open-source resources real code patches in client, server or UI files.
- Line endings: downloads are usually LF, a server checked out on Windows may be CRLF. Strip `\r` before comparing, or every line shows as changed.
- Escrowed files: a file whose content starts with `FXAP` is encrypted. Only files listed in `escrow_ignore` are readable and editable. Never try to compare or edit FXAP files; take them from the new download as they are.
- Our own binary files: images, logos, sounds and streamed assets are binary too, but not every binary difference is the vendor's. Compare each non-FXAP binary file with old stock: if ours differs from old stock, it is ours and must be put back.
- An escrowed build may add `dependency '/assetpacks'` to `fxmanifest.lua`. That line is not our change.
- A change in our copy may be a fix the vendor gave the server by hand before the release. If the new version already contains it, there is nothing to carry.

## 4. Install the new version

- Delete our folder completely, then copy the new folder to the same path, hidden files included.
- Folders that belong to the server and not to the vendor (live data folders from step 2, a tool's own notes folder such as `.claude/`) are put back from the backup right after the copy.
- Restore runtime files from the backup only if the new version still uses them in the same format; otherwise convert or drop them and say so in the report.

## 5. Re-apply, file by file

For each of our changes from step 3, find where that setting lives in the new version and write our value there, in the new format:

- **File the vendor did not change** (new stock == old stock) but we did: put our file back as it is. No merging needed.
- **File both of us changed**: a three-way merge (`git merge-file -p --diff3 <ours> <oldStock> <newStock>`) does most of the work. Resolve every conflict by hand; never leave conflict markers.
- **Lua config files** (`config.lua`, `configs/*.lua`, `shared/config.lua`; every script): these are tables of settings, the same kind of data as `data/*.json` below, only written in Lua. Treat them the same way:
  - Compare by key path, not by line: read old stock, ours and new stock as tables (`Config.shops[3].coords`, `config.payment.method`) and list the paths where ours differs from old stock. Only those paths are carried; every other value keeps the new default. This also catches values that only moved to another line or file.
  - Start from the new file and write each of our values into it in place. Keep the new file's comments, order, indentation and style. Never regenerate the whole file from a parsed table: comments and layout are lost.
  - Same key in the new file: set our value.
  - Renamed or restructured key: find the new key by reading the code that uses it (search the new version for the old key name, its comment text, its default value). Convert the value to the new shape (for example `payment = "cash"` became `paymentMethods = { cash = true }`).
  - Key moved to another config file: write our value in the file it lives in now.
  - Lists (locations, shops, items, jobs, blips): match entries by their id or name, not their position. Entries we added stay, entries we removed stay removed, entries we edited keep our values. New fields on our entries get the new default; entries that are new in this version are added as shipped.
  - Keep Lua types exactly: `vector3(...)` / `vec3(...)` stay vectors, numbers stay numbers (`1` and `1.0` can differ), `false` is not `nil`. Functions inside configs are code: carry their body like an editable function.
  - When the parsed values are needed (big lists), read the tables with a small Lua table reader or a real Lua interpreter, never by regex over lines. Check the result parses (`luac -p`).
- **Config moved to `data/*.json`** (tgiann scripts and other scripts with an in-game admin panel): the script reads and writes these files with `LoadResourceFile` / `SaveResourceFile`. Read the new version's loader and the shipped JSON to learn the schema, then write our old config values into the JSON in exactly that schema (same field names, types, id format, ordering and indentation as the shipped file). Validate that the JSON parses.
  - Before converting by hand, check whether the new version migrates old data itself (a `migrate` / `upgrade` function, a schema `version` that increases). If it does, leave the old file as it is and let the script convert it on start.
  - If the vendor's shipped `data/*.json` was produced from the old default config, rebuild that conversion on old stock first and compare with the shipped file until they match; only then run it on our values. It reveals hidden rules (offsets, renamed ids).
  - Start from the vendor's file and change only the fields where ours differs from old stock. Everything else keeps the new default.
  - New optional flags on list entries: an existing entry without the field may count as "off" even if the panel's default for new entries is "on". Check that adding a flag does not silently change existing entries' behavior, and ask in the report.
- **Our existing `data/*.json`** (tgiann scripts with an admin panel: data the owner edited live, such as locations, shops, prices): this is our data, not stock. Carry it over. Same schema: put it back as it is. Changed schema: convert it field by field following the new loader. Never replace it with the vendor's sample. If the vendor's notes say old data is reset, still convert ours unless the user decides otherwise.
- **Editable files** (`client/editable.lua`, `server/editable.lua`, `shared/editable.lua` and similar): start from the new file and re-apply each of our function bodies. If the vendor changed a function's parameters or return value, adapt our code to the new contract. New functions keep their new default. If our change has no place any more, report it.
- **Our change is now inside an escrowed file:** it cannot be carried. Report it with the old code.
- **Removed option:** confirm that no readable file of the new version reads it. Escrowed files cannot be searched, so if the vendor's docs or notes do not confirm the removal, report it as "not found in readable files" instead of "removed".
- **Language files:** keep our text for every key that still exists. New keys: add them to every language file we use, translated into that language in the same tone as our existing texts. Removed keys: drop. If placeholders changed (`%s`, `{name}`), update our text to the new placeholders and keep their order.
- **fxmanifest.lua:** use the new one; re-add only our own additions that still make sense (an extra file, a dependency we need). Never change `version` or `escrow_ignore`.
- **SQL:** compare old and new SQL files. New tables, columns or indexes go into the report as SQL the user must run. Some frameworks and libraries create or update tables by themselves on start; check the script's docs before telling the user to run anything.
- **Assets** (`stream/`, images, sounds): take the vendor's; re-add files we added ourselves if they are still referenced.

Then check the other resources that use this one: search the server's `resources` for `exports['<name>']`, `exports["<name>"]`, `exports.<name>` and `'<name>:` (events and callbacks). If the new version renamed or removed an export or event our scripts use, report it with the call sites. Fix our other scripts only if the user asks.

## 6. Verify

- Compare our updated folder with new stock: every remaining difference must be one of our changes. Nothing from the old version may remain that the new version does not ship (except runtime files and folders restored on purpose).
- Every Lua file you edited parses (`luac -p`, or a Lua linter if one is installed; otherwise read it carefully). Every JSON file parses.
- Every config key you set exists in the new code (search for it).
- Compare our values with old stock one more time: every value we had changed is either carried or listed in the report.

## 7. Report

One section per resource, in the user's language:

- name, path, old → new version, where the backup is
- what the vendor changed that matters to this server (short)
- carried settings: file → where they went in the new version, especially anything moved to `data/*.json` or renamed
- not carried: removed options, changes inside now-escrowed files, functions that no longer exist, each with the old value so the owner can decide
- secrets left empty: file and key, for the owner to fill in
- new options left at their default that the owner may want to set
- SQL to run; exports or events used by other scripts that changed
- runtime files restored or dropped
- restart needed: list of resources, in order if dependencies changed

End with anything that needs the owner's decision. Facts only, no filler.
