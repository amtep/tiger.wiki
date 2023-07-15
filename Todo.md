## Bugs

* No bugs!

## False positives

* Do something about `;` at the end of lines in gui files. Does it break anything? If not, stop warning.

## Features

* Possibly controversial: make some scope types derived directly from a scopes name, so that for example `scope:activity` is always expected to be an activity.
* Check that relation flags actually belong to the relation they are used with
* The error output should highlight non-printing characters in the code, to bring clarity to some confusing bugs. Example: `Custom('﻿GetNotableCharacteristic')` in `localization/russian/event_localization/activities/petition_liege_events_l_russian.yml`
* The validations in [[Ideas]]
* Hundreds of TODO comments in the code

## Refactoring

* The `munch_data_types.py` script has an ever-growing list of overrides. It should instead be smart enough to parse the existing Rust tables and only add/remove the functions that changed. That way, the overrides can be done directly in Rust code.
* Make each `Block` carry a copy of its key so that we don't have to pass key parameters around everywhere.

