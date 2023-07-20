## Bugs

* Apply --no-color right away, as well as after reading the config file, in order to make sure that errors in the .mod file are reported without color.
* Don't require capitalization for severity and confidence in the config file
* .mod file optional bom
* `portrait_modifier_overrides` in character history goes inside `portrait_override`

## False positives

* When evaluating game concepts with `|E`, look inside `SelectLocalization` and `Select_CString` to figure out the game concept when needed.
* Special warning for scripted effects and triggers named after common keywords, and ignore them rather than warning about every `if` in the mod.
* Verify whether `1000.10.10.` (with the extra dot) is accepted by the game. Either way, try to say "invalid date" instead of "unknown field" about dates in the history files.

## Features

* The `validation` errorkey is overused, and more specific errorkeys should be broken off from it. One candidate is "structure" for when a value js encountered instead of a block or vice versa.
* Nicer error message when a file starts with double BOM
* When saying a named scope does not exist, list the names of the available ones (if not too many)
* Make some scope types derived directly from a scope's name, so that for example `scope:activity` is always expected to be an activity.
* Check that relation flags actually belong to the relation they are used with
* The validations in [[Ideas]]
* Hundreds of TODO comments in the code

## Refactoring



