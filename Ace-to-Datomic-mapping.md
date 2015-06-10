Ace objects are trees.  Datomic is, for our purposes, a triple store.  In principle, a triple store can model arbitrary graphs (and so could maintain a 100% faithful representation of arbitrary Ace objects).  However, triple stores don't distinguish between top level entities (== Ace objects) and entities representing internal nodes within a tree.  This means that the 100%-faithful Ace representation would be a pain to query (since you'd have to explicitly walk up and down every level of the tree), and probably not perform great either.

We therefore distinguish between "internal tags" in the Ace models (those which exist only to structure the data for display purpose) and "leaf tags", and only retain the leaf tags.  In general, this is fairly straightforward: a tag is a leaf tag if it's followed by either a variable (e.g. Text or ?Gene), a hash-model reference (e.g. #Evidence), or .  E.g. in:

     ?Gene   Evidence #Evidence
             Identity Version UNIQUE Int
                      Name  CGC_name UNIQUE ?Text
                            Sequence_name UNIQUE ?Text
                            Public_name UNIQUE ?Text
		      DB_info Database ?Database ?Database_field ?Text
                      Species UNIQUE ?Species
             Map_info Well_ordered

Leaf tags are Evidence, Version, CGC_name, Sequence_name, Public_name, Database, Species, and Well_ordered, while internal tags are Identity, Name, DB_info, and Map_info.  This rule is sufficient to convert most Ace models into a sensible triple-store model.  The one notable exception is "enum-like structures" (see below).

Because AceDB requires tags to be unique within a class, the set of leaf tags within a class are guaranteed to be uniquely named.  In most cases, their names are also reasonably self-explanatory.  However, there are a few leaf tags with names that only make sense in the context of one or more preceding tags, e.g.:

     ?Gene Disease_info Experimental_model ?DO_term
                        Potential_model ?DO_term

and these will need to be re-named.  The Datomic schema generator allows Datomic attribute names to be [explicitly specified](Augmented-model-file#alternate-name-annotations) in such cases.

## Making names Datomic-friendly

Datomic attribute identifiers are canonically all-lower-case, and use hyphens as word-separators.  Use of underscores, while not prohibited, is generally avoided both for stylistic reasons (Datomic has some LISP heritage) and because underscores are used to indicate reverse-traversal of attributes in the Datomic entity API.

## Object identity
## Simple attributes

## Component attributes

## Cardinality

## Enum-like structures

## Outstanding issues
