See also [[Coding style]]

# Core concepts and terminology

## `Token` and `Loc`
A `Token` is a small piece of script from the game, together with a `Loc`: its location in the game code.
A token is the smallest piece of script produced by the parser, and is usually the smallest meaningful part, but there are methods
 to break a token up into subtokens; for example to handle scope chains like `root.primary_title.tier` which is one token that can
 be broken up into three smaller ones by the validator.

A `Loc` specifies the pathname to the file in which a `Token` appears (starting from the game directory or the mod directory), as 
well as the line number and column number within that file. It is mostly used for error reporting, both in the reports themselves 
and to control what gets reported.

Most tokens are directly from the script files, but there are also synthetic tokens that represent the logical value, not the lite
ral value, of a piece of script. This occurs mostly in macro processing.

Two tokens compare equal if their strings are equal, regardless of their locs.

## Integers and Numbers and `CFixedPoint`

"Number" generally means a Pdx fixed-point value, represented in the validator as `f64`. The fixed-point quantity is really a 64-bit value scaled down by a factor of 100,000. This gives it 5 decimals and about 47 bits of precision in the integral part. These properties mean that the `f64` representation is lossy, but that hasn't caused problems so far.

Numbers with more precision than that are called `precise_number` and are rarely used. They mostly show up in the `gfx` parts of the script. They are also represented as `f64` in the validator; the difference is in the checks done on the numeric literal in the script.

"Number" is often contrasted with "integer" in the code. Integer is usually also a Pdx fixed-point value, just one that is constrained to be a whole number. "Numeric" and "integer" are contrasted in a similar way.

## Pdx script

Pdx script is what's in nearly all the `.txt` files in the game.
The language doesn't have an official name.
In fact, most of the terms in this section are made up for the validator and don't come from Pdx.

The language is mostly declarative, with some bits of imperative logic (the *effects*) and conditionals (the *triggers*).
Pdx script is parsed into Rust datatypes by the `parse::pdxfile` module.

### `Block`

The core of the representation of Pdx script is the `Block`.
Blocks are delimited by `{` and `}`.
An entire file is also a `Block`.
Blocks can contain a mix of these kinds of items:

* Assignments: `key = value`
* Definitions: `key = { ... }`
* Loose sub-blocks: `{ ... } { ... } ...`
* Loose values: `value value ...`
* Comparisons: `key < value` for a variety of comparators, including `=` for equality
* `key < { ... }` is accepted by the parser but is not used anywhere

The same key can occur multiple times in a block.
Sometimes they are added together into a list of some sort, sometimes they override each other (latest key wins).
Overriding is often an error and is reported by the validator.

Note that there is overlap between comparisons and assignments.
The parser cannot distinguish them and doesn't try.
They are handled the same and it's up to the validator to accept only `=` or also other comparators.

#### Tagged block
A block may be *tagged* by a special token in front of it, for example `color = hsv { 1.0 0.5 0.5 }`.
This is handled specially by the parser for a limited number of tags, so that it is treated as a definition of `color` rather than a `color = hsv` assignment followed by a loose block.

### `BlockItem`
A `Block` contains a vector of `BlockItem` to represent its contents.
A `BlockItem` represents the variations listed above. It is an `enum` that is either a keyed `Field`, a loose `Block`, or a loose `Value`.

### `Field`
A `Field` contains a key, a comparator, and either a block or a value.
It's handled this way, rather than distinguishing between assignments and definitions at this level, because the validator often needs to look up a key regardless of whether it is in front of a block or a value.

### `BV`
A `BV` is an `enum` that is either a block or a value.
It is returned when you look up a key without specifying whether you want only values or only blocks.
The code is careful to always call a variable of this type a "bv" and not something confusing like "value".
A `BV` contains convenience methods `expect_block` and `expect_value` to return the expected type and emit a warning if it doesn't contain the expected type.

### Keys and values
Both keys and values are represented by `Token`.
You will often see a `Value` being called "token" in the code rather than "value", because "value" is a bit vague.
Values (and sometimes keys) can be converted into numbers or dates if they are valid tokens of that type.

## Localization

**TODO**

## Items

Pdx script defines a huge variety of different kinds of database items: faiths, landed titles, characters, buildings, coats of arms, and a hundred more.
These are all categorized by the giant `Item` enum, which is used as a lookup key (together with a string or `Token` to identify the item) in many places.

Each validator in the `data` directory loads and validates one kind of item or a small group of related items.

Because of the name of the enum, the code does not make much distinction between "item" and "item type", though you will see "itype" used in some older parts of the code. This distinction may be worth improving.

## Scopes

**TODO**

# Parsing, loading and validation

**TODO**