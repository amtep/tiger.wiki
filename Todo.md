## Bugs

## False positives

* `GetScriptValueBreakdown` is a new macro in `data_binding` with this patch, but it's also a defined promote and function for `TopScope`. Need to verify which one wins in-game, and whether it depends on the number of arguments, and fix tiger to behave the same way.

## Features

* `sounds/GUIDs.txt` is no longer useful. Use a list extracted from CK3, like with the other games.
* Validate the cultural tradition categories
* `good = yes` is only for genetic traits
* "Duplicate children with the same name override previous widgets."
* In gui, `fontsize_min` should be greater than 0 and less than 12
* "Animation has more than one property specified in the animation block which is not allowed"
* The `validation` errorkey is overused, and more specific errorkeys should be broken off from it.
* Check that relation flags actually belong to the relation they are used with
* Support `prev.prev` in Imperator
* The validations in [[Ideas]]
* Hundreds of TODO comments in the code

## Refactoring



