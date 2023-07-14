## Bugs

* No bugs!

## False positives

* Stop warning about = in gui files (with blocks and blockoverrides etc) because it seems to simply work. Make sure the templates are processes either way.
* The `ObjectsEqual` datafunction can take either a function or a promote as the last in the chain
* Do something about `;` at the end of lines in gui files. Does it break anything? If not, stop warning.
* Smarter check for ^Z at the end of files: accept any amount of whitespace after them. But warn at untidy level. And give a much more explicit warning if there's code after the ^Z.
* Rigorous treatment of the new `ai_army_comparison(root)` syntax. It should work with every trigger that has a `value = CompareValue`

## Features

* Possibly controversial: make some scope types derived directly from a scopes name, so that for example `scope:activity` is always expected to be an activity.
* Check that relation flags actually belong to the relation they are used with
* The error output should highlight non-printing characters in the code, to bring clarity to some confusing bugs
* The validations in [[Ideas]]
* Hundreds of TODO comments in the code

## Refactoring

* The `munch_data_types.py` script has an ever-growing list of overrides. It should instead be smart enough to parse the existing Rust tables and only add/remove the functions that changed. That way, the overrides can be done directly in Rust code.
* Make each `Block` carry a copy of its key so that we don't have to pass key parameters around everywhere.
* Make `Validator` able to take a `BV` or `Token` and validate values as well as blocks, for more uniform code.
