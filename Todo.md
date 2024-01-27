## Bugs

* In vic3, there are `validate_modifs` calls that accept any modif type. Unfortunately the `validate_modifs` internals try to narrow it down to one type. This is not the desired behavior here.

## False positives

* `GetScriptValueBreakdown` is a new macro in `data_binding` with CK3 1.10, but it's also a defined promote and function for `TopScope`. Need to verify which one wins in-game, and whether it depends on the number of arguments, and fix tiger to behave the same way.
* Character names are rarely localized even though they should be. Suppress the warning for languages that use latin alphabets, or maybe make it "untidy" level. Exception: still warn if the name contains `_` characters.
* CK3 as of 1.11 has a macro call with `OPERATOR = >=` and the parser doesn't like it

## Features

* gui: allow `mirror = horizontal|vertical`
* ck3: support for the named house unity stages
* ck3: cultural parameters are localized with `cultural_parameter_{key}` but the key is lowercased
* ck3: Warn about characters who die before they're born
* Warn about folders that should be under common/ but aren't 
* vic3: `state_building_$BUILDING$_max_level_add` modifiers should be dynamic based on which buildings have `has_max_level`
* vic3: laws can have any modifiers, even nonexistent ones, as long as they have a modifier definition. It's assumed that the mod implements them by checking for the law.
* vic3: special warning for `building_input_$GOODS$_mult`, which doesn't exist (while `_add` does exist, and `state_building_input_mult` also exists)
* Do some checks on variable names: don't allow `.` or `:`
* it seems `after` doesn't get executed if there's no `option` (common in hidden events)
* conf setting for --unused
* command-line flag to specify location of conf file
* `good = yes` is only for genetic traits
* gui: "Duplicate children with the same name override previous widgets."
* In gui, `fontsize_min` should be greater than 0 and less than 12
* "Animation has more than one property specified in the animation block which is not allowed"
* The `validation` errorkey is overused, and more specific errorkeys should be broken off from it.
* Check that relation flags actually belong to the relation they are used with
* Support `prev.prev` in Imperator
* The validations in [[Ideas]]
* Hundreds of TODO comments in the code

## Refactoring



