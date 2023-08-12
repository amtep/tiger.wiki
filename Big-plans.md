# Plans for bigger projects

## Language server

It would be nice if tiger could integrate with an IDE to provide its error messages right there in the editor, and to provide things like tab completion based on its extensive database. This would involve a few big changes:

* Ability to reload and revalidate individual changed files instead of first loading everything and then validating everything. The hard part will be purging all traces of the old file from the database.

* A more declarative approach to validation. Instead of calling a function to validate each field, there should be a data structure of schemas that the tab completion logic can inspect. This can be hard to design given all the exceptions and special cases in pdx files.

* And of course support for the language server protocol.

## Mod analyzer

There's some demand for a tool that can load a mod's files and return all the items that were defined in them, in order to analyze mod lists for conflicts.

This would require:

* A way for the `Everything` type to load only a mod, not vanilla.
* Skip validation, just load (this is easy)
* Exporting of the `Item` type and its iterator and to-string methods
* Exporting of the iter_itype method
* Make sure iter_itype works on all item types, even the special-cased ones
* But don't return the ones from the builtin tables as "defined" in every mod
* Give an interface for reading flag-type items as well
* Exporting of Token and Loc
* Make sure loading multiple `Everything` instances in sequence works.

## New parsers

The pdxfile parser is currently the slowest part of the code, followed by the localization parser. It probably spends most of its time skipping spaces. Rewriting it for speed could be helpful. Some ideas:

* skip the utf-8 decoding and operate on byte streams. Utf-8 decoding can be done when it's time to make Tokens. (This is made difficult by the need to track Loc.column)
* get rid of the places where an id is built up char by char, and construct it more efficiently. (This is made difficult by the fact that the input stream can consist of multiple tokens)
* speed up macro re-parsing by keeping a preparsed token stream and intelligently inserting the macro arguments. Perhaps re-parse only the lines containing macro parameters.

A complete rewrite could be done with something like `nom` but I don't know if it will be any faster, given the need to collect `Loc` information for everything.

An alternative would be to skip the parsing step and cache a serialization of the results, and deserialize that if the file hasn't changed. Deserializing is probably faster than parsing.

## Allowing ck3 and vic3 features to be turned on at the same time

Currently the lib compiles with both features on, but it doesn't always work right. Some tables will contain entries they shouldn't, for example the language table will have all the languages from vic3 even when validating ck3.

## Passing scopes from events and on_actions through to the events and on_actions they trigger

It would be nice to be able to validate events and on_actions with strict scopes. This might be possible if the "call graph" between them were traced. Unfortunately the possibilty of loops in the call graph make this difficult.

Starting from the known called-from-code locations might make this easier. Even if there is a loop, the first time through that loop should be possible with just the scopes that you get when starting from such a location.

Reporting errors will be complicated if we want it to make sense to the user. "This scope might not exist if the event is called in a chain from on_action_something to event.52 to event.7 to this event"... Maybe the chain back can be recorded in the ScopeContext.

## Checking variable type consistency

While it would mean some mistaken reports, it would be nice to check that a variable with a certain name has the same scope type whenever you use that name.

It may have to be done by subjecting variables to a deduction system similar to `ScopeContext`, and then maybe rerunning the whole validator several times until the deductions stabilize.

There would definitely have to be an override option in the config if this is done. Maybe even some heuristics, for example that a variable named "target" can be multiple types.

## Standardizing `ScopeContext` creation

Currently the way ScopeContexts are created and supplied to the validator is ad-hoc, and the "key" used to explain the scope context to the reader is mostly based on what's convenient. It would be nice to standardize this. One way is to define a `ScopeContextCreator` callback type, which takes a `key` token and returns a `ScopeContext`. The caller could actually use or ignore the key as it pleases; the creator function can be a closure that takes information from the caller's variables.

The current `_rooted` method variants for simple cases can probably stay for convenience.

## Validator refactorings

### Validator for values as well as blocks

If the Validator can take a `BV` or value as well as a block, it can be used and passed around more consistently. Instead of always matching on block or value first, the bv-handling callers can call both block-validations and value-validations and the Validator checks the ones that apply.

### Pass a single Validator instead of key, block, data

Currently there's a mix of fields that pass "key" and ones that don't, and the data parameter is useless for half the callers. Consistently passing a Validator that contains accessible references to key, block, and data (or plentiful convenience methods) will shorten a lot of code.
It will also save the caller the effort of making its own Validator for every field.

This would be even more useful now, since there is also the max_severity field that would ideally be passed down to each Validator.

Big problem here: the borrow checker doesn't like taking the data reference from a mutable Validator. It will help if all the methods that currently return references to tokens from inside the validator are restructured to be callbacks instead. That way, there won't be so many issues with holding "borrowed data" from the Validator,

### Validate by default

Currently there are `field_value` and `field_block` methods that don't validate, and `field_validated_value` and `field_validated_block` ones that do. This should be turned around, so that *un*validated usage gets called out. In addition, `field_value` currently returns its token and lets the caller do what it wants with that, which is different behavior from all the other validation functions. Users should instead use the callback variant, which is what makes this a big project because there are so many `field_value` calls. It's related to the project above, because the validated version of field_value could then use a Validator in its callback too.

End result would be that grepping for field_unvalidated will yield a nice todo list.

## Scope validation in localization

Currently the localization and datatype validators accept anything that looks like a named scope. For locs where the scope context is known, it would be nice to validate these.

Work on this has started. Not all localizations have gotten this treatment though.

## Automated tests

The automated tests are really minimal, with a few tests for events and decisions.

Mostly I just test stuff on the base game's files, and see if the output changes in expected ways.

It would be nice to have broad coverage of the checks made by the validator. A good first step would be to verify that every item type is validated at all.