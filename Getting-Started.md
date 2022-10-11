This guide will show you how to use datapotato for the most common use case of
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

## Inserting fixtures

Now we need to tell datapotato how to generate these records and insert them
into a database. In lieu of an actual database, we're going to use an atom as
the data store so that you can inspect it and so that you don't have to set up a
real db. Here's the code:

```clojure
(def fixture-atom (atom []))

(def potato-schema
  {:user {:prefix   :u
          :generate {:schema User}}})

(def potato-db
  {:schema   potato-schema
   :generate {:generator mg/generate}
   :fixtures {:insert da/insert
              :atom   fixture-atom}})

;; populate fixture-atom
(dc/with-fixtures potato-db
  (dc/insert-fixtures {:user [{:count 3}]}))
```

Starting at the bottom, the last two lines populate the "database" with user
records:

```clojure
[[:user {:id 82, :username "14u0S8q1l6"}]
 [:user {:id 19591, :username "8Bs2709B0Xqw0qa7oT4VL2u751"}]
 [:user {:id 269, :username "VKhJ44eSI325np"}]]
```

`dc/with-fixtures` is a macro that sets some dynamic bindings and does some
useful bookkeeping. We'll look at the bookkeeping aspect more later.

`dc/insert-fixtures` generates examples and inserts them. Here it's taking a
single argument, `{:user [{:count 3}]}`, which is a query that describes the
type of records to insert, and how many of them. We'll look at the query syntax
in a bit more detail later in this guide.

Next we have `potato-db`, a map that includes configuration necessary to
generate data and insert it.

Its `:schema` key references `potato-schema`, a map that describes the _ent
types_ in your system (in this case, `:user`). You can think of ent types as
corresponding to database tables. `:generate {:schema User}` shows how to
specify what schema to use to generate examples.

Ent types need a `:prefix`, specified above with `:prefix :u`. This is by
potato-db to assign names to every entity it generates. For example, if you
generate three entites, they'll be named `:u0`, `:u1`, and `:u2`. These names
are used internally, but you'll also soon see how you can use them to retrieve
the values datapotato generates.

`potato-db`'s `:generate` key configures the generator function to use with
`{:generator mg/gen}`. For clojure.spec, this would probably be `{:generator
(comp clojure.spec.gen.alpha/generate clojure.spec.alpha/gen)}`.

The `:fixtures` key configures insertion behavior. The `:insert` function is
used to insert each example record individually. This function is specific to
your datastore; in this case, we're using a function that datapotato ships with,
`da/insert`. This function expects your atom to be specified under the `:atom`
key.

## Queries



