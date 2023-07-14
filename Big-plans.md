# Plans for bigger projects

## Language server

It would be nice if tiger could integrate with an IDE to provide its error messages right there in the editor, and to provide things like tab completion based on its extensive database. This would involve a few big changes:

* Ability to reload and revalidate individual changed files instead of first loading everything and then validating everything. The hard part will be purging all traces of the old file from the database.

* A more declarative approach to validation. Instead of calling a function to validate each field, there should be a data structure of schemas that the tab completion logic can inspect. This can be hard to design given all the exceptions and special cases in pdx files.

* And of course support for the language server protocol.

## Standardizing `ScopeContext` creation

Currently the way ScopeContexts are created and supplied to the validator is ad-hoc, and the "key" used to explain the scope context to the reader is mostly based on what's convenient. It would be nice to standardize this. One way is to define a `ScopeContextCreator` callback type, which takes a `key` token and returns a `ScopeContext`. The caller could actually use or ignore the key as it pleases; the creator function can be a closure that takes information from the caller's variables.

The current `_rooted` method variants for simple cases can probably stay for convenience.

## Validator for values as well as blocks

If the Validator can take a `BV` or value as well as a block, it can be used and passed around more consistently. Instead of always matching on block or value first, the bv-handling callers can call both block-validations and value-validations and the Validator checks the ones that apply.

Longer term, this might mean being able to consistently pass a Validator where there's now a Block or BV, and save the caller the effort of making its own new Validator. (Big problem here: the borrow checker doesn't like taking the data reference from a mutable Validator)