# Setup
```scala
import schema.runtime._
import schema.runtime.syntax._

val db: Database = local.SynchronizedDatabase.empty
```

# Getting Started
```scala
db.execute { implicit ctx =>
  val x = Select("xid")
  val y = Select("yid")

  x.foo = 4
  x.bar = y
  x.baz("hello") = "world!"

  Delete(x.bar)
  Return(Stitch(x))
}
```
- Generates a transaction on the ```implicit ctx``` parameter, and executes the transaction on the underlying database by calling the ```Schema``` subroutine.
- Transactions return the result of the last executed statement.
- Language is dynamically-typed.
- Objects are stored separately from their fields.
- Fields may be a value, a reference, or an index.
- When an object is deleted, all of its fields are automatically deleted.
- Objects and their various fields may be serialized to Json.

## Operations
```scala
db.execute { implicit ctx =>
  val x = Select("id")
  x.foo = 4 + 3 * sin(x.bar)
  x.baz = x.baz.substring(0, 4) ++ ", World!"
}
```
- Uses Scala's rules for [operator precedence](http://stackoverflow.com/questions/2922347/operator-precedence-in-scala)
- All arithmetic is floating point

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
- ```Else``` clause is optional.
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
- Library prefixes all its variables with "$".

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
import schema.runtime.Backoff._

retry(Seq(100 millis, 250 millis)) {
  db.execute { implicit ctx =>
    ...
  }
}
```
- Automatic retries with backoff for transaction execution

# Conventions
- Fields and local variable names should not begin with ```$```, because these identifiers are reserved for library use.
- Fields and local variable names should not be operators (ex. ```+```, ```+=```, ```%```, etc.) or library methods (ex. ```exists```).

(http://doc.akka.io/docs/akka/current/scala/scheduler.html#Some_examples).