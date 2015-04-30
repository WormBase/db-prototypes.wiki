Datomic transactions are first class entities and can be annotated with arbitrary properties.  It's straightforward to query the transaction associated with any datom as part of a query, e.g. find who assigned gene names using a query like:

       [:find ?gene-id ?name ?curator
        :where [?gene :gene/id ?gene-id]
               [?gene :gene/public-name ?name ?tx]   ;; NB fourth item is transaction ID.
               [?tx :wormbase/curator ?curator]]

This trivially acts as a provenance mechanism roughly equivalent to ACeDB timestamps (and improving on them, since historical data can still be queried).

But we might be able to simplify the data model by moving more information onto transactions...

### Recording imports

### Replacing "evidenced links".

### Other ideas?