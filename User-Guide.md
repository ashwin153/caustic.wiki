# Setup
```scala
import caustic.runtime._
import caustic.runtime.syntax._

val db: Database = local.SynchronizedDatabase.empty
```

# Getting Started
```scala
db.execute { implicit ctx =>
  val x = Select("xid")
  val y = Select("yid"

  x.foo = 4                 // Value
  x.bar = y                 // Reference
  x.baz("hello") = "world!" // Index

  Return(Stitch(x))
```
- Transactions are generated on the ```implicit``` context parameter.
- Transactions are executed on the underlying database.
- Transactions are generated using a dynamically-typed DSL.
- Objects are denormalized and stored independently from their fields.
- Fields may contain a value, a reference, or an index.
- Objects may be "stitched" together into [JSON](http://www.json.org/). 
- Library prefixes all its internal fields with "$".

## Operations
```scala
db.execute { implicit ctx =>
  val x = Select("id")
  x.foo = 4 + 3 * sin(x.bar)
  x.baz = x.baz.substring(0, 4) ++ ", World!"
}
```
- Uses Scala's default rules for [operator precedence][1].
- All arithmetic is floating point.

## Control Flow
```scala
db.execute { implicit ctx =>
  val x = Select("xid")
  If (x.bar < 0) {
    x.bar = abs(x.bar)
  }

  If (x.foo === "Hello") {
    x.foo = x.foo ++ ", World!"
  } Else {
    x.foo = x.foo.substring(0, 2)
  }
} 
```
- ```If``` clause is required, ```Else``` clause is optional.
- Structurally typed.

## Local Variables
```scala
db.execute { implicit ctx =>
  ctx.count = 1
  ctx.count = ctx.count * 3
  Return(ctx.count)
}
```
- Mutable, local variables. 
- Variables are initialized to the empty string by default.
- Library prefixes all its internal variables with "$".

## Loops
```scala
db.execute { implicit ctx =>
  val x = Select("id")

  While (x.bar < 0) {
    x.bar = x.bar + 1
  }

  // Bad: Does not automatically prefetch keys.
  For (ctx.i, 2, 10) {
    x.foo(ctx.i) = "Hello"
  }

  // Good: Automatically prefetches all keys.
  Foreach (ctx.key, x.foo) {
    x.foo(ctx.key) = "Hello"
  }
}
```
- Prefer ```Foreach``` when iterating over collections, because it automatically prefetches keys.
- Automatically detects trivial infinite ```While``` loops before loop execution.

## References
```scala
db.execute { implicit ctx =>
  val x = Select("xid")
  val y = Select("yid")

  x.foo = y
  x.foo.bar = "Hello"
}
```
- One-to-One, Many-to-One relationships
- All references are weak references.
- If ```y``` is deleted, ```x.foo``` will still point to the old key of ```y```.

## Indicies
```scala
db.execute { implicit ctx =>
  val x = Select("xid")
  x.foo(3) = y
  x.bar("hello") = "Goodbye"

  Foreach (ctx.key, x.bar) {
    x.bar(ctx.key) = "Changed"
  }
}
```
- Collections of objects.
- Dictionaries with arbitrary indices.
- One-to-Many, Many-to-Many relationships.
- Index iteration is **prefetched**.

## Rollback
```scala
db.execute { implicit ctx =>
  val x = Select("xid")
  If (x.foo > 3) {
    Rollback(x.foo)
  } Else {
    x.foo += 1
  }
}
```
- Rollback converts the transaction into a *read-only* transaction.

## Automatic Retries
```scala
import caustic.runtime.Backoff._

retry(Seq(100 millis, 250 millis)) {
  db.execute { implicit ctx =>
    ...
  }
}
```
- Automatic retries with backoff for transaction execution.

[1]: http://stackoverflow.com/questions/2922347/operator-precedence-in-scala