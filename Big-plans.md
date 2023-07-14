# Plans for bigger projects

## Language server

It would be nice if tiger could integrate with an IDE to provide its error messages right there in the editor, and to provide things like tab completion based on its extensive database. This would involve a few big changes:

* Ability to reload and revalidate individual changed files instead of first loading everything and then validating everything. The hard part will be purging all traces of the old file from the database.

* A more declarative approach to validation. Instead of calling a function to validate each field, there should be a data structure of schemas that the tab completion logic can inspect. This can be hard to design given all the exceptions and special cases in pdx files.

* And of course support for the language server protocol.