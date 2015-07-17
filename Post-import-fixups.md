Once you've imported the data, you may want to transact various small "fixups".  These mostly exist to support the curation interface, and might change or be rationalized in the future.

When commands include a `butlast` form, this is because some of the fixups include time-stamps, but we're going to ignore them since we usually apply these fixups after the main import

     (use 'web.users)
     (use 'wb.curation-schema)
     (use 'pseudoace.wormbase-schema-fixups)

     @(d/transact con users-schema) 
     @(d/transact con (butlast curation-schema))
     @(d/transact con (butlast curation-init))
     @(d/transact con (butlast curation-fns))
     @(d/transact con (butlast schema-fixups))

If you have some seed users data, you can apply this using something like:

     (def users-data (read-string (slurp "users.edn")))
     @(d/transact con users-data)