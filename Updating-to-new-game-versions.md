# How to update tiger to new versions of the base games

This is a document for developers of `tiger`. Users are not expected to be able to do this.

## git

Keeping the game files in a local git repository is immensely helpful. I use this .gitignore file to filter out big binary files:
CK3:
```
sound/banks
gfx/**/*.dds
gfx/**/*.png
gfx/**/*.mesh
gfx/**/*.tga
localization_editor
*.dll
*.dylib
```

Vic3:
```
*.bank
gfx/**/*.dds
gfx/**/*.bk2
gfx/**/*.png
gfx/**/*.mesh
gfx/**/*.tga
*.dll
*.dylib
soundtrack/
fonts/**/*.otf
fonts/**/*.ttf
```

In addition, keeping the `script_docs` and `dump_data_types` output in a separate git repository is helpful.

## LAST UPDATED

The source code contains `// LAST UPDATED ...` comments, usually above tables of some kind. These help point at the things that may have to be re-checked or re-tested for new game versions. Ideally, the comment also includes which game is meant and where the information in the table came from.

## `script_docs`

The files like `triggers.log` and `effects.log` and `modifiers.log` are sorted alphabetically and then diffed with the previous version of those files. Anything new can be added to tiger (usually in `tables` modules), and anything that got removed can be changed to `Removed` entries or moved to `REMOVED` tables. (If no `REMOVED` option exists for a kind of table then it makes sense to create one; having warnings saying "this was removed in version V and replaced with X" is very helpful for users).

There is a tool `sort-log.py` in the git repo that can do the alphabetic sorting, though not for all of the log file types.

If there are new `Scopes` types, they need to be updated in several places: the general `Scopes` bitflags, the per-game `scope_from_snake_case` function, and the per-game `display_fmt` function.

There is now a tool `munch-script-docs` in the `utils` crate that can do some of the work. It doesn't detect changes in the scope types or block fields used by triggers or effects, though.

## `data_types` logs

There is a tool `munch-data-types` (under the `utils` crate) that can read the data_types logs and update the files under `tables::include` for the given game type. After running it you can check its changes and then check those in to git. Especially check that the tool didn't un-do improvements to the table, such as more specific argument types.

For ck3 you'll have to provide it a list of game concepts (including aliases). I just use some regexps to extract those from common/game_concepts.

`munch-data-types` doesn't work for Imperator because its format is different, but Imperator is not expected to get game updates.

## script diffs

I have the entire ck3, vic3, and imperator script files checked into git locally, so I can diff between the old and new versions. (I use `.gitignore` to avoid storing the huge graphical files).

The diffs are generally too large to study in detail, but it helps to look at any diffs to `.info` files to see what needs to be updated in the `data` modules.

## Directories under common/

I do a `find common -type d` to regenerate the `COMMON_DIRS` table, which is used to warn about files in folders that have the wrong names. I have to manually adjust it to for example remove the directories under `common/decisions/`, which can have multiple subdirectories.

Any new directories should be noted, because they show a need for new `data` modules to load and validate that type of content.

# Step by step

## Victoria 3

### Collect files
1. Open the launcher to make sure the update has been installed. Note the version number in the lower right corner.
2. Check the new files into git: `git add .` followed by `git commit`. Use the version number as the commit message.
3. Disable any mods you have active.
4. Run the game in debug mode and do the following two commands in the console: `script_docs` `dump_data_types`
5. Copy the files from the Vic3 `docs/` and `logs/data_types` into your git repository for the logs
6. Copy `logs/event_scopes.log` into the same git repository.
7. Check those files into git.

### Version
1. Edit the new version number into `vic3-tiger/src/lib.rs`

### Data types
1. Load the new `data_types` info: `cargo run -p utils --release --bin munch-data-types -- --game vic3 --logs YOUR_REPO/data_types --out src/vic3/tables/include/`

### Event scopes
1. Use `git show -- event_scopes.log` to compare the old and new scope list.
2. Edit `src/scopes.rs` and add any new scope types to the vic3 list.
3. If any were removed, remove them from `src/scopes.rs`. This is rare. It will lead to compilation errors that you will fix later on.

### Event targets
1. Sort both the old and the new `event_targets.log` files. (TODO: check in this tool)
2. diff the two logs and note which entries have been added and removed.a
3. Edit `src/vic3/tables/targets.rs`
4. Add the new ones to `SCOPE_PREFIX` if they have `Requires Data: yes`, otherwise add them to `SCOPE_TO_SCOPE`.
5. Add the removed ones to `SCOPE_TO_SCOPE_REMOVED` and remove them from `SCOPE_TO_SCOPE`. (No support for `SCOPE_PREFIX` removals yet).
6. Note things like changed input and output scopes and adjust the tables to match.

### On Actions
1. `git show on_actions.log` and look for changes to the ones with `From Code: Yes`
2. Look up each of the changed ones in the game files, to find the comments explaining which scopes are set.
3. Edit the changes into `src/vic3/tables/on_action.rs`

### Modifiers
1. `git show modifiers.log` to see what changed.
2. Edit the changes into `src/vic3/tables/modifs.rs`
3. Check if changes have already been captured by code in `lookup_modif`.
4. If necessary, add new patterns there.
5. Edit the remaining changes into `MODIF_TABLE` and `MODIF_REMOVED_TABLE`

### To be continued

## Crusader Kings 3

### Collect files
1. Open the launcher to make sure the update has been installed. Note the version number in the lower right corner.
2. Check the new files into git: `git add .` followed by `git commit`. Use the version number as the commit message.
3. Disable any mods you have active.
4. Run the game in debug mode and do the following two commands in the console: `script_docs` `dump_data_types`
5. Copy the relevant files from the CK3 `logs/` and `logs/data_types` into your git repository for the logs. These are: `effects.log`, `event_scopes.log`, `event_targets.log`, `modifiers.log`, `on_actions.log`, `triggers.log`, and everything in `data_types`.
7. Check those files into git.

### Version
1. Edit the new version number into `ck3-tiger/src/lib.rs`

### Data types
1. Load the new `data_types` info: `cargo run -p utils --release --bin munch-data-types -- --game ck3 --logs YOUR_REPO/data_types --out src/ck3/tables/include/`

### Event scopes
1. Use `git show -- event_scopes.log` to compare the old and new scope list.
2. Edit `src/scopes.rs` and add any new scope types to the vic3 list.
3. If any were removed, remove them from `src/scopes.rs`. This is rare. It will lead to compilation errors that you will fix later on.

### Event targets
1. Sort both the old and the new `event_targets.log` files. (TODO: check in this tool)
2. diff the two logs and note which entries have been added and removed.
3. Edit `src/ck3/tables/targets.rs`
4. Add the new ones to `SCOPE_PREFIX` if they have `Requires Data: yes`, otherwise add them to `SCOPE_TO_SCOPE`.
5. Add the removed ones to `SCOPE_TO_SCOPE_REMOVED` and remove them from `SCOPE_TO_SCOPE`. (No support for `SCOPE_PREFIX` removals yet).
6. Note things like changed input and output scopes and adjust the tables to match.

### On Actions
1. `git show on_actions.log` and look for changes to the ones with `From Code: Yes`
2. Look up each of the changed ones in the game files, to find the comments explaining which scopes are set.
3. Edit the changes into `src/ck3/tables/on_action.rs`

### Modifiers
1. Sort both the old and the new `modifiers.log` files. (TODO: check in this tool)
2. diff the two logs and note which entries have been added and removed.
3. Edit `src/ck3/tables/modifs.rs`
4. Check if changes have already been captured by code in `lookup_modif`.
5. If necessary, add new patterns there.
6. Edit the remaining changes into `MODIF_TABLE` and `MODIF_REMOVED_TABLE`

### To be continued