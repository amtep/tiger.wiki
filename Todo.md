## Bugs

## False positives

* Don't warn about "this `if` does not affect the script value" if the if's limit saves temporary scope values
* Don't do strict scope checking of scripted list definitions. Instead, do the script scope checking at every use.

## Features

* "Duplicate children with the same name override previous widgets."
* "Animation has more than one property specified in the animation block which is not allowed"
* Make load_mod config option work with Vic3
* The `validation` errorkey is overused, and more specific errorkeys should be broken off from it.
* Check that relation flags actually belong to the relation they are used with
* The validations in [[Ideas]]
* Hundreds of TODO comments in the code

## Refactoring



