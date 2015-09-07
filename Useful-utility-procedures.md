# Useful utility procedures

These are a set of useful utility procedures for doing various house-keeping operations with the Datomic databases. They will probably become obvious when we become more adept at using Datomic, but for now they should be useful.

## Checking on names in a database

Using a Groovy shell:

        % cd datomic-free-0.9.5206/
        % bin/groovysh
        > import datomic.Peer
        > Peer.getDatabaseNames("datomic:free://localhost:4334/*")
        ===> ("wb248-imp1" "ga3" "ga2" "wb249-imp1")


Using lein repl:

        % bin/repl
        (require '[datomic.api :as d])
        (d/get-database-names "datomic:free://localhost:4334/*")
