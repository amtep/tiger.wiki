## Bugs

## False positives

* This is valid: `#TOOLTIP:GAME_TRAIT,lifestyle_physician,[GetNullCharacter] #L Physician#!#!` but tiger complains about the `[GetNullCharacter]` there.

## Features

* Make load_mod config option work with Vic3
* The `validation` errorkey is overused, and more specific errorkeys should be broken off from it. One candidate is "structure" for when a value is encountered instead of a block or vice versa.
* Check that relation flags actually belong to the relation they are used with
* The validations in [[Ideas]]
* Hundreds of TODO comments in the code

## Refactoring



