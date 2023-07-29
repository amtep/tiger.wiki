# Coding style

## Formatting

Code is formatted with `cargo fmt` at the default settings except that `use_small_heuristics = "Max"` is set to make better use of the screen space.
The `rustfmt.toml` file in the repo root directory takes care of this.

Some of the huge tables could probably benefit from an exception to this formatting, to keep their rows as single lines, but that hasn't been done yet.

## Variable names

Short-term variables are often just named after their type or role.
If you have a key and its block, just call them "key" and "block"; no need to get creative.
A `Validator` is always called "vd", a `ScopeContext` is always called "sc", the `&Everything` reference is always called "data", etc.
Using consistent names for each type, and only using other names when it really matters, will lighten the cognitive load for the reader once they are familiar with these conventions.

## Function arguments

Function arguments are in a fairly consistent order: key, block or bv, data, sc, vd where applicable, followed by any booleans.
Lookup functions take an `Item` and then a `&str` or `Token`. Validator functions start with the field name.
(These last two rules sometimes conflict, giving us `vd.field_item(name, item)` and `data.verify_exists(item, name)`).

## Features

The validator defines a *feature* for each game it supports (`ck3`, `vic3` and `imperator`).
Normal `cargo` rules are that features must be additive, not conflicting, but we're breaking that rule.
You can turn on either `ck3` or `vic3` or `imperator` but not more than one.
This is done by deciding whether to build the `ck3-tiger` or the `vic3-tiger` or the `imperator-tiger` crate.
Each contains a binary and depends on the feature it needs.

The code should be buildable with each feature without emitting warnings. This can sometimes involve silencing warnings with `#[allow(...)]` attributes in the code.

**NOTE:** There is ongoing work to make the features additive after all, in order to make "cargo doc" work right.
It means you can no longer rely on the features to decide which game's logic to apply.
To support correct operation when there is more than one feature defined, there is the `Game` type, with some functions to query which game is being validated.
You will often have to do *both* a `#[cfg(feature = "X")]` check and a `Game::is_X` check to make some game-specific code both compile and run right.

## Imports

`use` statements go at the top of the file, with imports from `std` in a separate block at the top, then imports from other crates, then `crate::` imports from the validator itself.
Each block is sorted alphabetically.
Multiple items are combined into `{` lists `}` only when they come from the same module, with the exception of `data` modules which are combined to avoid repeating the `#[cfg(feature = ...)]` over and over.

## Clippy

While "cargo clippy" is used as a guide, it is not necessary to keep the clippy warnings at zero. Occasionally going through and fixing the most easily fixed clippy warnings is enough. There are also cases where clippy gives bad advice; feel free to ignore those.