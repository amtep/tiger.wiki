These are some development branches that weren't merged yet because of various problems.

## `different-titles`

This branch aims to detect cases of feeding a duchy to an iterator that expects a county scope, or using a county where a barony was expected. It does it by splitting `Scopes::LandedTitle` into five smaller scope types (one for each tier), and making `LandedTitle` itself the combination of those types.

Unfortunately this mostly finds false positives, because of cases like a list of titles where titles of various tiers are thrown together. The `ScopeContext` tries to narrow that down to a single scope type, meaning in this case a single rank.

Before this can be merged, `ScopeContext` will have to be smarter about deliberately multi-typed lists, or else get some special case handling for the `LandedTitle` subtypes.

## `new-lexer`

This branch aims to replace the pdxfile parser by a two-stage system, a lexer followed by a parser. The hope is that this improves performance by optimizing the lexer for lexing, and specializing it for the macro and non-macro cases. The lexer code is written, but the parser needs to be adapted to use it.

~~The current design writes all the lexer tokens to a Vec before handing it to the parser. If that's slow, implementing the lexer as an iterator is an alternative to try.~~

The new lexer should probably be reworked to call functions directly in the parser, like the current lex loop does.

Before this can be merged, the parser part needs to be implemented and it needs to be verified that performance is improved (or at least not impacted).

## `scope-context-maker`

This branch is an experiment for making it easier to base `ScopeContext` on a field's key. It involves passing a closure instead of a `&mut ScopeContext` to the `Validator` functions. However, to keep the number of functions from exploding, it adds a `ScopeContextMaker` trait that can take either such a closure, or an `&mut ScopeContext`, or a `Scopes` for the same function, and it either makes a new `ScopeContext` or passes down the received one.

Unfortunately I haven't found a way to make this work with the type system. I tried implementing the trait specifically for the `&mut` version of `ScopeContext`, but that still makes the borrow checker think the `sc` is being consumed by the call.

Before this can be merged, I need a solution to the types problem.

## `stringtable`

This branch implements global table storage for the strings used by `Token`, so that `Token` itself contains only a `&static str`. This should make it smaller and faster, because there's no `String` to clone when cloning the `Token`. In the future, this can also lighten the load of `to_lowercase` by storing a lowercased `&static str` next to the main one.

Unfortunately it makes the program slower instead. Possibly because of the global lock around the string table? Or maybe the work of copying the strings into the string table. It might help to make some abuses that make `Token` hold entire files go away.

The `new-lexer` branch may end up making this branch faster too, by allowing the whole file to be put into the string table and then constructing Tokens as `&'static str` into that file.

Before this can be merged, it needs to be optimized so that it's actually faster.

## `test-windows`

This branch is not meant for merging. It is used by `.github/workflows/test-windows.yml` to make builds for Windows, so that they can be tested by contributors before a release is made.