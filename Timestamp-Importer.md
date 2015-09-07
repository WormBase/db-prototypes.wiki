# Timestamp importer


NB. please use [this](https://github.com/WormBase/db/blob/master/pseudoace/src/clj/pseudoace/ts_import.clj) importer in preference to the original importer -- there's little difference in performance, it sidesteps some issues which made the [old importer](https://github.com/WormBase/db/blob/master/pseudoace/src/clj/pseudoace/import.clj) memory-intensive when handling very large objects, and the old importer is no longer maintained.

## Preparation

The importer process uses a dump of the target ACeDB -- it never actually connects to ACeDB directly.  Make a dump from the xace "admin" menu, being sure to include timestamps.  It's fine to include comments as well, but they will be ignored by the importer.

Once the dump is complete, I usually compress it with gzip (ace files are huge! - compressed ~ 2.2G).  Make a note of the highest dump-file number.

On the development server you can run the following command to get the latest release:

     tar -zcvf acedb-WS25-2015-09-04.tar.gz /usr/local/wormbase/tmp/staging/<release>/acedmp

Then secure copy the file onto the machine you are working on

## Alternatively, dump out the ACE data using tace:

      % mkdir -p /nfs/panda/ensemblgenomes/wormbase/tmp/WS250_dump
      % tace /nfs/panda/ensemblgenomes/wormbase/DATABASES/current_DB/
      > Dump -T /nfs/panda/ensemblgenomes/wormbase/tmp/WS250_dump			 # NB it doesn't work if there is a '/' at the end of the path
      > quit


## Environment

Currently, there aren't any command-line driver scripts (although they would be reasonably straightforward to add if there's demand).  But for now, the expectation is that you'll run most of this from a Clojure REPL.  Either type `lein repl` at the command line, or use a REPL interface of your choice (e.g. CIDER if you like Emacs, Cursive if you prefer a newfangled GUI).

## Schema generation

      (use 'clojure.java.io)
      (use 'pseudoace.model)
      (use 'pseudoace.model2schema)

      (def models (parse-models (reader "models/models.wrm.WS248.annot")))
      (def schema (models->schema models))

## Creating the DB and loading them schema

It's fine to use an in-memory database (datomic:mem://...) for testing purposes so long as you're not planning to load the whole database.

      (require '[datomic.api :as d])
      (def uri "datomic:free://localhost:4334/wb248-imp1")
      (d/create-database uri)
      (def con (d/connect uri))

      (defn tx-quiet
         "Run a transaction but suppress the (potentially-large) report if it succeeds." 
         [con tx]
         @(d/transact con tx)
         nil)

     (use 'pseudoace.metadata-schema)
     (use 'pseudoace.locatable-schema)
     (use 'pseudoace.wormbase-schema-fixups)
     
     ;; Built-in schemas include explicit 1970-01-01 timestamps.
     (tx-quiet con metaschema)      ; pace namespace, used by importer
     (tx-quiet con basetypes)       ; Datomic equivalents for some ACeDB builtin types
     (tx-quiet con locatable-schema)

     ;; Need to explicitly timestamp the auto-generated schema.
     (tx-quiet con (conj schema
                      {:db/id          #db/id[:db.part/tx]
                       :db/txInstant   #inst "1970-01-01T00:00:01"}))

     (tx-quiet con locatable-extras) ; pace metadata for locatable schema,
                                     ; needs to be transacted after the main
                                     ; schema.

     (tx-quiet con schema-fixups)

## Making a datomic-schema view of the schema

Not required, but potentially useful to see what's going on.

     (use 'pseudoace.schema-datomic)
     (use 'pseudoace.utils)
     (use 'clojure.pprint)
     
     (with-outfile "schema248.edn"
        (doseq [s (schema-from-db (d/db con))]
          (pprint s)
          (println)))

## Converting ace dumps to Datomic-log format

This assumes that the acefiles are gzipped, which saves lots of space and certainly won't harm performance.  The log files are also written in gzip format (specifically, sequences of short gzip streams -- which are legal).

     (use 'pseudoace.import)    ;; still needed for some support code
     (use 'pseudoace.ts-import)
     (use 'acetyl.parser)

     (import java.io.FileInputStream)
     (import java.util.zip.GZIPInputStream)

     (def imp (importer con))                     ;; Helper object, holds a cache of schema data.
     (def log-dir (file "/work/import1-logs/"))   ;; Must be an empty directory
     (doseq [fid (range 1 2500)    ;; highest dump-file number + 1.
             :let [f (str "/Users/tdown/Projects/wormbase247-dump/dump_2015-02-19_A." fid ".ace.gz")]]
        (println "Doing" f)
        (doseq [blk (->> (FileInputStream. f)
                         (GZIPInputStream.)
                         (ace-reader)
                         (ace-seq)
                         (partition-all 20))]   ;; Larger block size may be faster if
                                                ;; you have plenty of memory.
          (split-logs-to-dir imp blk log-dir)))

## Sorting log segments

This bit is currently done from the shell.  Some segments are large and take a while to sort -- it may be possible to improve this by throwing RAM at the problem...

     for i in `ls *.edn.gz`; do 
         bn=`basename $i .edn.gz`; 
         echo $bn; 
         gzip -dc $bn.edn.gz | sort -T sort-temp -k1,1 -s | gzip -c >$bn.edn.sort.gz; 
     done
     
## Playing logs back into Datomic

     (def log-files (->> (.listFiles log-dir)
                         (filter #(.endsWith (.getName %) ".edn.sort.gz"))
                         (sort-by #(.getName %))))

     (doseq [f log-files]
        (println "Playing" (.getName f))
        (play-logfile con (GZIPInputStream. (FileInputStream. f))))

Once all the log segments are replayed, your DB is ready to test.  Once you're happy with it, you'll probably want to do:

     (d/transact con [{:db/id #db/id[:db.part/user] 
                       :db/excise :importer/temp}])

To clear-out all the import scaffolding IDs.  Note that while the transaction will complete very quickly, the actual excision job runs asynchronously and will take quite a while (1 hour?).  You'll still see the :importer/temp attributes until the whole excision has completed.

Finally, the DB storage will be quite big at this point.  You can save much space by doing a `datomic backup-db`, then a `datomic restore-db` into clean storage.

Running gc-storage occasionally during the log-replay phase helps keep storage requirements down somewhat, but they'll still climb to be substantially higher than reimporting the finished database into clean storage.  Note that gc-storage may take several hours -- watch the logs for :kv-cluster/delete events to see how things are going.

It's definitely worth running gc-storage before excising the scaffolding IDs, and (if you're not doing a full dump and restore) afterwards as well.

