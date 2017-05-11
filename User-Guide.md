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

The library generates a transactions on the implicit ```Context``` parameter, and executes it on the underlying database through a call to the ```Schema``` subroutine. In this example, we select the object in the database with key "id" and set the ```foo``` field to the value ```4```.

## Operations
```scala
Schema { implicit ctx =>
  val x = Select("id")
  x.foo = 4 + 3 * sin(x.bar)
  x.baz = x.baz.substring(0, 4) ++ ", World!"
}
```

## Control Flow
```scala
Schema { implicit ctx =>
  val x = Select("xid")
  If (x.bar < 0) {
    x.bar = abs(x.bar)
  }

  If (x.foo === "Hello") {
    x.foo = x.foo ++ ", World!
  } Else {
    x.foo = x.foo.substring(0, 2)
  }
} 
```

## Loops
```scala
Schema { implicit ctx =>
  val x = Select("id")
  While (x.bar < 0) {
    x.bar = x.bar + 1
  }
}
```

## Local Variables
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
```scala
Schema { implicit ctx =>
  val x = Select("xid")
  val y = Select("yid")

  // Update the foo reference of x to y, and update the bar field of y to "Goodbye".
  x.foo = y
  x.foo.bar = "Goodbye"
}
```

## Indices
```scala
Schema { implicit ctx =>
  // Select the Object, x, with key "xid".
  val x = Select("xid")
  x.foo(3) = y
  x.bar("hello") = "Goodbye"
}
```
