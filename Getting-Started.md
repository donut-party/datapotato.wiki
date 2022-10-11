This guide will show you how to use Datapotato for the most common use case of
generating and inserting records that have simple relationships. The examples
will be for a dream journal app.

* Create a data generating schema
* Configure the potato-db

## Create a data generating schema

To get started, we'll need a way to generate example records. Libraries like
[clojure.spec](https://clojure.org/guides/spec) and
[malli](https://github.com/metosin/malli) allow you to create schemas that
specify the shape of your data, which you can then use to generate examples.
We're going to use malli. Let's create a schema for user records:

```clojure
(ns dream-journal
  (:require
   [donut.datapotato.atom :as da]
   [donut.datapotato.core :as dc]
   [malli.generator :as mg]))

(def User
  [:map
   [:id pos-int?]
   [:username string?]])
   
;; use mg/generate to generate examples
(mg/generate User)

;; =>
{:id 37550, :username "EiaB5V3xqYDa11x7rZ"}
```

## Configure the potato-db

Now we need to tell Datapotato how to generate these records and insert them
into a database. In lieu of an actual database, we're going to use an atom as
the data store so that you can inspect it and so that you don't have to set up a
real db. Here's the code:

```clojure
(def fixture-atom (atom []))

(def potato-schema
  {:user {:generate {:schema User}}})

(def potato-db
  {:schema   potato-schema
   :generate {:generator mg/generate}
   :fixtures {:insert da/insert
              :atom   fixture-atom}})
```

Starting at the bottom, `potato-db` is a map that includes configuration
necessary to generate data and insert it.

Its `:schema` key references `potato-schema`, a map that describes the _ent
types_ in your system (in this case, `:user`), how to generate examples with
them (`{:generate {:schema User}}`), and how generated entities reference each
other (you'll see this in an upcoming sections). You can think of ent types as
corresponding to database tables.

`potato-db`'s `:generate` key configures the generator function to use with
`{:generator mg/gen}`. For clojure.spec, this would probably be `{:generator
(comp clojure.spec.gen.alpha/generate clojure.spec.alpha/gen)}`.

The `:fixtures` key configures insertion behavior. The `:insert` function is
used to insert each example record individually. This function is specific to
your datastore; in this case, we're using a function that datapotato ships with,
`da/insert`. This function expects your atom to be specified under the `:atom`
key.

## Insert fixtures
