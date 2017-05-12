# Setup
```scala
import com.schema.runtime._
import com.schema.runtime.syntax._
```

The first import for is the runtime itself, and the second is for convenient syntactic sugar.

```scala
implicit val db = local.SynchronizedDatabase.empty
```
The syntax package relies on a ```Database``` implementation being implicitly available. Schema currently provides the in-memory ```LockFreeDatabase``` and ```SynchronizedDatabase```.

```scala
import scala.concurrent.ExecutionContext.Implicits.global
implicit val system = ActorSystem("NameOfSystem")
```

Finally, the library requires an implicitly available ```ExecutionContext``` and optionally requires an implicit Akka ```ActorSystem``` to be implicitly available in order to perform automatic retries with backoff for failed transactions.

# Getting Started
I'm of the opinion that the best way to learn something is to use it. A more detailed explanation of the various library functions can be found in the [Appendix](/Appendix).

```scala
Schema { implicit ctx =>
  val x = Select("id")
  x.foo = 4
}
```

The library generates a transactions on the implicit ```Context``` parameter, and executes it on the underlying database through a call to the ```Schema``` subroutine. In this example, we select the object in the database with key "id" and set the ```foo``` field to the value ```4```. Like Scala, the last statement that is executed in a transaction is returned as output.

## Rollback vs. Abort
- Rolls the transaction back, and does not perform writes but performs reads.
- Guaranteed to still be transactionally consistent.
- Abort rolls the transaction back, and does not perform writes or reads.

## Operations
- Uses Scala's rules for operator precedence
- All arithmetic is floating point

```scala
Schema { implicit ctx =>
  val x = Select("id")
  x.foo = 4 + 3 * sin(x.bar)
  x.baz = x.baz.substring(0, 4) ++ ", World!"
}
```

## Control Flow
- Else clause is optional
- Structurally typed

```scala
Schema { implicit ctx =>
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

## Loops
- The ```Foreach``` loop automatically prefetches all keys that are read/written in the body of the loop before calling the loop. Prefer the ```Foreach``` loop because it reduces the number of reads on the database.

```scala
Schema { implicit ctx =>
  val x = Select("id")
  While (x.bar < 0) {
    x.bar = x.bar + 1
  }
}
```

## Local Variables
- Mutable state
- Local to transaction
- Schema runtime variables are prefixed with "$", do not use!

```scala
Schema { implicit ctx =>
  val x = Select("xid")
  ctx.fac = 1

  For (ctx.i, 2, 10) {
    ctx.fac = ctx.fac * ctx.i
  }
}
```

## References
- One-to-One, Many-to-One Relationships

```scala
Schema { implicit ctx =>
  val x = Select("xid")
  val y = Select("yid")

  // Update the foo reference of x to y, and set the bar field of y to "Hello".
  x.foo = y
  x.foo.bar = "Hello"
}
```

## Collections
- Arbitrary indices
- Loop over keys (with prefetching)
- One-to-Many, Many-to-Many Relationships
 
```scala
Schema { implicit ctx =>
  val x = Select("xid")
  x.foo(3) = y
  x.bar("hello") = "Goodbye"

  Foreach (ctx.key, x.bar) {
    x.bar(ctx.key) = "Changed"
  }
}
```

# Result Sets
- Serialize objects to json

Schema { implicit ctx =>
  val x = Select("xid")
  Json(x)
}
