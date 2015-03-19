# Timestamp importer

NB. please use this in preference to the original importer -- there's little difference in performance, it sidesteps some issues which made the old importer memory-intensive when handling very large objects, and the old importer is no longer maintained.

## Environment

Currently, there aren't any command-line driver scripts (although they would be reasonably straightforward to add if there's demand).  But for now, the expectation is that you'll run most of this from a Clojure REPL.  Either type `lein repl` at the command line, or use a REPL interface of your choice (e.g. CIDER if you like Emacs, Cursive if you prefer a newfangled GUI).

## Schema generation

      (use 'clojure.java.io)
      (use 'pseudoace.model)
      (use 'pseudoace.model2schema)

      (def models (parse-models (reader "models.wrm.WS247.annot")))
      (def schema (mapcat model->schema models))

## Creating the DB and loading them schema

It's fine to use an in-memory database (datomic:mem://...) for testing purposes so long as you're not planning to load the whole database.

      (require 'datomic.api :as d)
      (def uri "datomic:free://localhost/wb247-imp1")
      (d/create-database uri)
      (def con (d/connect uri))

      (defn tx-quiet
         "Run a transaction but suppress the (potentially-large) report if it succeeds." 
         [con tx]
         @(d/transact con tx)
         nil)

     (use 'pseudoace.metadata-schema)
     (use 'pseudoace.location-schema)
     
     ;; Built-in schemas include explicit 1970-01-01 timestamps.
     (tx-quiet con metaschema)      ; pace namespace, used by importer
     (tx-quiet con basetypes)       ; Datomic equivalents for some ACeDB builtin types
     (tx-quiet con location-schema)

     ;; Need to explicitly timestamp the auto-generated schema.
     (tx-quiet con (conj schema
                      {:db/id        #db/id[:db.part/tx]
                       :db/txInstant     #inst "1970-01-01T00:00:01"}))