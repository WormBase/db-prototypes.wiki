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

## Dump a database

        # The transactor must be running.
        # Shut down all unused repls and groovy shells using up memory 
           otherwise you may run out of memory.
        # Make the dump directory and set it to be group writeable:
        % sudo mkdir /mnt/data/datomic-dumps/database_name_dump
        % sudo chgrp opsworks /mnt/data/datomic-dumps/database_name_dump
        % sudo chmod g+w /mnt/data/datomic-dumps/database_name_dump
        # Run backup-db using the same amount of memory as you used for the transactor:
        % bin/datomic -Xmx4g -Xms4g backup-db "datomic:free://localhost:4334/name_of_database" "file:/mnt/data/datomic-dumps/database_name_dump"
        # it complains a bit about not being able to write to the
          datomic-free*/log/2015-09-01.log file if you do not have write-permission, but seems to work.
        # The database dump is a directory containing binary files. It is not
          worth trying to gzip these binary files.
        # You can backup the same database at different points in time to a
          single backup URI. It will only move the changed data.
        # If you backup a database repeatedly to the same URI, differential
          backup will substantially reduce backup times. This approach is
          strongly recommended, especially for large databases.

