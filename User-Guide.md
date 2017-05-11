# Setup
```scala
import com.schema.runtime._
import com.schema.runtime.syntax._
```

The first import for is the runtime itself, and the second is for convenient syntactic sugar. The syntax package relies on a ```Database``` implementation being implicitly available. Schema currently provides the in-memory ```LockFreeDatabase``` and ```SynchronizedDatabase```.

```scala
implicit val db = local.SynchronizedDatabase.empty
```

Finally, the library requires an implicitly available ```ExecutionContext``` and optionally requires an implicit Akka ```ActorSystem``` to be implicitly available in order to perform automatic retries with backoff for failed transactions.

```scala
import scala.concurrent.ExecutionContext.Implicits.global

implicit val system = ActorSystem("NameOfSystem")
```

# Getting Started
Let's examine the following transaction in closer detail. The ```Schema``` subroutine is the main entry point to the library and it takes, as an argument, a function that generates a ```Transaction``` on an underlying, implicitly available ```Context```. This ```Context``` is what enables the library's elegant syntax, and we'll see later on how we can use this ```Context``` to construct more complex transactions.

Objects in the library are *dynamically typed*. In the following example, by calling ```x.foo = "Hello"``` we are indicating to the library that ```foo``` is a *field* of ```x``` whose value we would like to update to ```4```. Schema stores every key-value pair as a ```String```; however, the library provides convenient implicit conversions to implicitly map ```Numeric```, ```Boolean```, and ```String``` types.

```scala
Schema { implicit ctx =>
  // Select the Object x with key "id".
  val x = Select("id")

  // Set the value of the foo field of x to 4.
  x.foo = 4
}
```

## References
```scala
Schema { implicit ctx =>
  // Select the Object, x, with key "xid".
  val x = Select("xid")
  // Select the Object, y, with key "yid".
  val y = Select("xid")
  // Set the value of the foo reference of x to y.
  x.foo = y
  // Set the value of the bar field of y referenced by the foo field of x to "Goodbye".
  x.foo.bar = "Goodbye"
  // Delete the object y referenced by the foo field of x.
  Delete(x.foo)
}
```

## Indices
```scala
Schema { implicit ctx =>
  // Select the Object, x, with key "xid".
  val x = Select("xid")
  // Set the item referenced by 3 in the foo index of x to refer to y.
  x.foo(3) = y
  // Set the item referenced by "hello" in the bar index of x to "Goodbye"
  x.bar("hello") = "Goodbye"
}
```

## Control Flow
```scala
Schema { implicit ctx =>
  // Select the Object, x, with key "xid".
  val x = Select("xid")
  // Conditionally modify the foo field of x.
  If (x.foo < x.bar) {
    x.foo = "Hello"
  }
  // Conditionally modify the bar field of x.
  If (x.bar / 2 > 4) {
    x.bar = x.bar * 4
  } Else {
    x.bar = x.bar - 3
  }
}
```

## Local Variables
```scala
Schema { implicit ctx =>
  // Select the Object, x, with key "xid".
  val x = Select("xid")
  // Set the counter variable to 0.
  ctx.counter = 0
  // Loop while the counter is less than 10.
  While (ctx.counter < 10) {
    x.bar(ctx.counter) = 4
  }
}
```