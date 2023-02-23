## Description

The `marketplace` is a service that interacts with a database (CouchDB) to save, store, and retrieve items built using `term-world` style (i.e. `ItemSpec`, `BoxSpec`, `FixtureSpec`). Purchase will eventually integrate with `chompchange`, though this library should be built as independent from currency. The use of world currency should be an opt-in experience.

## Features

* Ability for users to list new items on the marketplace
* Ability for users to select and download items from the marketplace
* Ability for users to list/search items in the marketplace:
  * Based on free text
  * Based on author
  * Based on category

## Technical requirements

* Integration with `couchsurf` service to transact with database
* Transmission of encoded Python files to database to save roundtrip time?
* Ability to version files (i.e. allow authors to update their files)
* Authentication or verification of identity (i.e. no one can steamroll someone else's work?)
* ...?

## Alternate methods

There may be a way to use a local `git` repository to do this with an organization-by-organization backup. A database feels a bit too much, but a `git` repository would mean that we'd need to add data structures to allow efficient search. This would also create a potential single point of failure.

I think I've talked myself back into a database.