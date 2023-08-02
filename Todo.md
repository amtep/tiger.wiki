## Bugs

## False positives

* Change how game concepts are handled in Ck3. Instead of starting with the |E and expecting a game concept, start with the game concept and complain if there's no |E.
* Currently all localizations are validated without scope information, even if they are also validated with scope information. Change this around so that they are only validated without if there was no validation with. This will cut down on false positive "unknown datafunction" errors from scope names that start with uppercase.

## Features

* Warn about a switch with no cases
* When a datatype expression ends with `)]` and there are too many `)`, say so instead of "unexpected character". Also warn at only untidy level if the extra parens are at the end.
* Make load_mod config option work with Vic3
* The `validation` errorkey is overused, and more specific errorkeys should be broken off from it. One candidate is "structure" for when a value is encountered instead of a block or vice versa.
* Check that relation flags actually belong to the relation they are used with
* The validations in [[Ideas]]
* Hundreds of TODO comments in the code

## Refactoring



