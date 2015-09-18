There is an extra, **optional** import step for "lightweight" feature data, i.e. Feature and Homol lines in Feature_data, Homol_data, Protein, and Sequence objects.

**NB: Don't try this until you've tried and fully understood the basic import procedure**

## Overview.

In principle, the locatable importer creates extra "log" data which is simply appended to the primary log segments.  The accumulated logs are then sorted together and played back into the database as a single operation.

There's on complication, though, and it's a pretty nasty one: ?Feature_data and ?Homol_data objects sometimes reflect just a portion of their parent ?Sequence.  This isn't replicated in the Datomic model, => this feature data needs to be remapped into sequence coordinates.  To store the mappings, we need an extra ("helper") database.

## Procedure

### Decide what you want to import

You may not want to import all the data that the `locatable-import` system can theoretically handle.  E.g. get protein and sequence features, but ignore all the Homol_data (which is *huge* and mostly consists of EST alignments).

Look at what objects end up in what acedb dump files and make a note of which dump files you'll need.

### Convert primary data to "log" format.

Follow the main [[import instructions||Timestamp Importer]] up to and including "Converting ace dumps to Datomic-log format".

Don't sort your log data yet!  But might be worth taking a backup of it.  If something goes wrong during the locatables import, you can revert to this backup and try again (or just import the primary data).

### Create a helper DB.

Create an extra Datomic database to contain the mapping between Sequence coordinates and Feature_data/Homol_data coordinates.  This database won't be huge, and it might be okay to use in-memory storage (but this hasn't been tested).

Transact the schema as for the main database.

Then locate the "helper.edn.gz" file from your log directory and play (just) this into the helper database:

