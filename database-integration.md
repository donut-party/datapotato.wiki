Datapotato is written in a database-agnostic way so that you can use it with
your standard relational dbs, or something more esoteric like datomic or xtdb,
or anything you want.

It comes with helper libraries that should handle the majority of use cases if
you're using one of the following:

* [next-jdbc](#next-jdbc)
* [datomic](#datomic)
* [xtdb](#xtdb)

This doc covers using the helper libraries, as well as [writing your own
integration](#writing-your-own-integration). It also shows how you can specify
how to [insert records per-ent-type and per-record](#configuring-insertion). It
assumes you've gone through the [[Getting Started]] doc.

This doc also assumes you've added the [matcher
combinators](https://github.com/nubank/matcher-combinators) library to your
dependencies. This isn't necessary for working with datapotato, but it's
generally useful for testing random data.


## next-jdbc

[Example namespace showing how you can use the next-jdbc helper in
tests](https://github.com/donut-power/datapotato/docs/examples/database_integrations/next_jdbc_example.clj)

### Add a dependency

To use the next-jdbc helper, first add the library
`party.donut/datapotato-next-jdbc` to your dependencies. Its version number
should match datapotato's version number.

### Require namespaces

Next, you'll want to include the following namespaces in your test namespace:

```
[donut.datapotato.core :as dc]
[donut.datapotato.next-jdbc :as dnj]
[matcher-combinators.test]
[next.jdbc :as jdbc]
[next.jdbc.sql :as sql]
```

### Define `potato-db`

Then define a `potato-db`:

```
(def potato-db
  {:schema   potato-schema ;; <1>
   :generate {:generator mg/generate} ;; <2>
   :fixtures (merge dnj/config  ;; <3>
                    {:dbspec {:dbtype         "sqlite"
                              :connection-uri "jdbc:sqlite::memory:"} ;; <4>
                     :setup  (fn [_]
                               (create-tables dc/*connection*))})}) ;; <5>
```

1. Your `potato-schema` should be defined. See [[Getting Started]] for an
   explanation of potato-schemas.
2. See [[Getting Started]] data generation config details
3. Here we're constructing the configuration for `:fixtures` by merging
   `dnj/config` with some project-specific values. `dnj/config` includes the
   keys `:insert`, `:get-connection`, and `:close-connection`.
   
   * `:insert` is a function used to actually insert a generated record in a
     database. See [Writing your own integration](#writing-your-own-integration)
     below for more details.
   * `:get-connection` is a function that takes the potato-db as its argument
     and that should return a JDBC connection. The function provided in
     `dnj/config` is:
     
     ```clojure
     (fn next-jdbc-get-connection [potato-db]
       (jdbc/get-connection (get-in potato-db [:fixtures :dbspec])))
     ```
     
     The `with-fixtures` macro binds the `dc/*connection*` dynamic var to the
     value returned by `:get-connection`.
   * If `:close-connection` is set, it gets called after everything else in the
     body of `dc/with-fixtures`
4. The `:fixtures` map should include a `:dbspec` key. this is passed directly
   to `next.jdbc/get-connection`. Check out next-jdbc's [Datasources and
   Connections
   docs](https://github.com/seancorfield/next-jdbc/blob/develop/doc/all-the-options.md#datasources-and-connections)
   for more info on the keys that `:dbspec` can take.
5. The `:setup` function is called when you use the `dc/with-fixtures` macro
   before anything in the macro body is evaluated. This is a good place to empty
   your database or do whatever tidying you need for your tests.


### _OPTIONAL_ define a `get-inserted` method

Datapotato and its database-specific helper libraries have to handle a very
specific use case: setting foreign key values based on the data that actually
exists *in the database*. Datapotato must handle this scenario because sometimes
the database is responsible for generating values, like when it autogenerates
primary keys.

For example, if you're inserting a `DreamJournal` that references a `User` via
`:created-by-id`, the `DreamJournal` record's `:created-by-id` field must be set
to the `User`'s actual `:id` in the database. If you don't do this, then you'll
likely violate a foreign key constraint and encounter an exception.

To deal with this, the next-jdbc helper library defines the `get-inserted`
multimethod, which is used to retrieve a record after it has been inserted in
the database. The retrieved record is then used to set foreign keys.

`get-inserted` is a multimethod because the method for retrieving a record after
insertion varies across database vendors (postgres, sqlite, etc).

The default method for `get-inserted` simply returns the TODO 

### Write tests

Now you're ready to use datapotato in a test:

```clojure
(deftest inserts-simple-generated-data
  (dc/with-fixtures potato-db
    (dc/insert-fixtures {:user [{:count 2}]})
    (is (match? [#:users{:id 1 :username string?}
                 #:users{:id 2 :username string?}]
                (sql/query dc/*connection* ["SELECT * FROM users"])))))
```

Note the reliance on the `dc/*connection*` dynamic var. This is set by the
`with-fixtures` macro.

### dnj/config



## datomic

To use the datomic, first add the library `party.donut/datapotato-datomic` to
your dependencies. Its version number should match datapotato's version number.


## xtdb

To use the datomic, first add the library `party.donut/xtdb` to your
dependencies. Its version number should match datapotato's version number.


## Writing your own integration

## Configuring insertion
