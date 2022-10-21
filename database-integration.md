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
how to [insert records per-ent-type and per-record](#configuring-insertion).

## next-jdbc

To use the next-jdbc helper, first add the library
`party.donut/datapotato-next-jdbc` to your dependencies. Its version number
should match datapotato's version number.

Next, configure your `potato-db` to use the next-jdbc helper:

```

```

## datomic

To use the datomic, first add the library `party.donut/datapotato-datomic` to
your dependencies. Its version number should match datapotato's version number.


## xtdb

To use the datomic, first add the library `party.donut/xtdb` to your
dependencies. Its version number should match datapotato's version number.


## Writing your own integration

## Configuring insertion
