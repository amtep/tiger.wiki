## Bugs

* tiger thinks root for is_valid in activity phases is Character, but docs say it's Activity

## False positives

* `GetScriptValueBreakdown` is a new macro in `data_binding` with CK3 1.10, but it's also a defined promote and function for `TopScope`. Need to verify which one wins in-game, and whether it depends on the number of arguments, and fix tiger to behave the same way.
* Allow multiple `alias` fields in game concepts
* Allow "icon" in artifact slots
* Any game rule flag should be accepted, because they can be checked with GameRuleSetting.HasFlag

## Features

* recognize abs = yes in script values
* command-line flag to specify location of conf file
* Give loca macros a "from here" link just like script macros
* Straighten out checking of args in datatypes when the type is unknown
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



