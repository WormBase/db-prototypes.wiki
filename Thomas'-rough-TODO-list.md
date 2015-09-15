# Dead code


# Importer

- Possible: Support the REPEAT tag.  Only used from ?Grid and ?Position_matrix.  I've ignored this and written an import-custom method for ?Position_matrix instead.  Could do the same for ?Grid, but I'm not sure how important that class really is.  Some temptation just to drop it...

- Possible: better integration of the ?Feature_data and ?Homol_data importers (see locatable-import.clj).  Is this really helpful, or should some/all of this data be moved outside of the core database (bigBeds or similar)?

# Tree-viewer

The front-end side of this could benefit from a general cleanup -- wasn't really sure where this was going when I started!

# Colonnade

- Currently this isn't suitable for public consumption because it relies on POSTing Datalog to the server and thus offers a vector for arbitrary Datalog injection.  Thus, it requires a logged on user even when TRACE_REQUIRE_LOGIN is unset.

- May be better to shift the query generation server side instead.  This wouldn't actually be very hard because it's written in Clojure(script).  Support for .cljc files in current tooling (wasn't available when I started) makes this easier.

- Navigation around components: if you follow a link to the component, it may be better to default to giving the first positional property of the component, rather than the component entity itself.  Then do something analogous to "Right from" in tablemaker if you want to access other positional properties or evidence.

# Curation forms

# Web API code

# General stuff

- Would be good to have a little admin interface for managing user data!

- It may be better to move user information into its own DB.  Makes rebuilding the main DB easier, and avoids the possibility of people using the curation forms to transact new user data.  This should be a very straightforward change.  Only issue is it will be necessary to store WBPerson IDs for curators, rather than links to the relevant Person entity
