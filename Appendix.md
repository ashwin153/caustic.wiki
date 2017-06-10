# Functions
| Name           | Description                                                      |
|:---------------|:-----------------------------------------------------------------|
| ```Select```   | Returns the object with the specified key.                       |
| ```Delete```   | Deletes the specified object and its various fields.             |
| ```If/Else```  | Conditionally branch based on the result of some condition.      |
| ```Stitch```   | Serializes the object and its various fields to JSON.            |
| ```While```    | Repeats a block while a condition is satisfied.                  |
| ```For```      | Loops an index over a range while performing a block.            |
| ```Foreach```  | Loops with prefetching over the specified collection of keys.    |
| ```Return```   | Returns a value or list of values.                               |
| ```Rollback``` | Converts the transaction into *read-only* mode.                  |

# Operations
## Numeric Operations
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```x + y```              | Equivalent to ```add(x, y)```.                                                 |
| ```x - y```              | Equivalent to ```sub(x, y)```.                                                 |
| ```x * y```              | Equivalent to ```mul(x, y)```.                                                 |
| ```x / y```              | Equivalent to ```div(x, y)```.                                                 |
| ```x % y```              | Equivalent to ```mod(x, y)```.                                                 |
| ```-x```                 | Equivalent to ```sub(0, x)```.                                                 |
| ```abs(x)```             | Equivalent to ```branch(less(x, 0), sub(0, x), x)```.                          |
| ```pow(x, y)```          | Equivalent to ```pow(x, y)```.                                                 |
| ```log(x)```             | Equivalent to ```log(x)```.                                                    |
| ```sin(x)```             | Equivalent to ```sin(x)```.                                                    |
| ```cos(x)```             | Equivalent to ```cos(x)```.                                                    |
| ```tan(x)```             | Equivalent to ```div(sin(x), cos(x))```.                                       |
| ```cot(x)```             | Equivalent to ```div(cos(x), sin(x))```.                                       |
| ```sec(x)```             | Equivalent to ```div(1, cos(x))```.                                            |
| ```csc(x)```             | Equivalent to ```div(1, sin(x))```.                                            |
| ```exp(x)```             | Equivalent to ```pow(E, x)```.                                                 |
| ```floor(x)```           | Equivalent to ```floor(x)```.                                                  |
| ```ceil(x)```            | Equivalent to ```add(floor(x), 1)```.                                          |
| ```sqrt(x)```            | Equivalent to ```pow(x, 0.5)```.                                               |
| ```sinh(x)```            | Equivalent to ```div(sub(exp(x), exp(sub(0, x))), 2)```.                       |
| ```cosh(x)```            | Equivalent to ```div(add(exp(x), exp(sub(0, x))), 2)```.                       |
| ```tanh(x)```            | Equivalent to ```div(sinh(x), cosh(x))```.                                     |
| ```coth(x)```            | Equivalent to ```div(cosh(x), sinh(x))```.                                     |
| ```sech(x)```            | Equivalent to ```div(1, cosh(x))```.                                           |
| ```csch(x)```            | Equivalent to ```div(1, sinh(x))```.                                           |
| ```round(x)```           | Equivalent to ```floor(x) + branch(x - floor(x) < 0.5), 0, 1)```.              |

## Logical Operations
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```x < y```              | Equivalent to ```less(x, y)```.                                                |
| ```x > y```              | Equivalent to ```not(or(equal(x, y), less(x, y)))```.                          |          
| ```x === y```            | Equivalent to ```equal(x, y)```.                                               |
| ```x <> y```             | Equivalent to ```not(equal(x, y))```.                                          |
| ```x <= y```             | Equivalent to ```or(equal(x, y), less(x, y))```.                               |
| ```x >= y```             | Equivalent to ```not(less(x, y))```.                                           |
| ```x max y```            | Equivalent to ```branch(less(x, y), y, x)```.                                  |
| ```x min y```            | Equivalent to ```branch(less(x, y), x, y)```.                                  |
| ```x && y```             | Equivalent to ```and(x, y)```.                                                 |
| ```x \|\| y```           | Equivalent to ```or(x, y)```.                                                  |
| ```!x```                 | Equivalent to ```not(x)```.                                                    |

## String Operations
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```x ++ y```             | Equivalent to ```concat(x, y)```.                                              |
| ```exists(x)```          | Equivalent to ```not(equal(read(x), ""))```.                                   |
| ```x.charAt(y)```        | Equivalent to ```slice(x, y, y + 1)```.                                        |
| ```x.contains(y)```      | Equivalent to ```matches(x,  ".*y.*")```.                                      |
| ```x.substring(l)```     | Equivalent to ```slice(x, l, length(x))```.                                    |
| ```x.substring(l, h)```  | Equivalent to ```slice(x, l, h)```.                                            |
| ```x.startsWith(y)```    | Equivalent to ```equal(x.substring(0, length(y)), y)```.                       |
| ```x.endsWith(y)```      | Equivalent to ```equal(x.substring(length(x) - length(y)), y)```.              |
| ```x.indexOf(y, f)```    | Equivalent to Scala's ```indexOf``` (```f``` defaults to 0).                   |

## Constants
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```E```                  | Equivalent to ```literal(2.7182818284590452354)```.                            |
| ```Pi```                 | Equivalent to ```literal(3.14159265358979323846)```.                           |
| ```True```               | Equivalent to ```literal(true)```.                                             |
| ```False```              | Equivalent to ```literal(false)```.                                            |
| ```Zero```               | Equivalent to ```literal(0.0)```.                                              |
| ```Half```               | Equivalent to ```literal(0.5)```.                                              |
| ```One```                | Equivalent to ```literal(1.0)```.                                              |
| ```Two```                | Equivalent to ```literal(2.0)```.                                              |
| ```Empty```              | Equivalent to ```literal("")```.                                               |

## Conversions
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```"Hello"```            | Equivalent to ```literal("Hello")```.                                          |
| ```1```                  | Equivalent to ```literal(1.0)```.                                              |
| ```2.5```                | Equivalent to ```literal(2.5)```.                                              |
| ```true```               | Equivalent to ```literal(true)```.                                             |

# Dynamic Typing
When a ```Select``` is performed on a key, the library initially returns a dynamically-typed ```Object```. Objects are composed of fields which may be values, references or indices, depending on the way in which the field is used. The following table highlights how different operations change the library's interpretation of a field for objects ```x``` and ```y```.

| Operation           | Interpretation                                                                        |
|:--------------------|:--------------------------------------------------------------------------------------|
| ```x.foo```         | Returns the ```foo``` field of ```x```.                                               |
| ```x.foo.bar```     | Returns the ```bar``` field of the object referenced by ```x.foo```.                  |
| ```x.foo(3)```      | Returns the third item in index ```foo``` of ```x```.                                 |
| ```x.foo = "baz"``` | Updates the ```foo``` field of ```x``` to "baz".                                      |
| ```x.foo = y```     | Updates the ```foo``` reference of ```x``` to point to ```y```.                       |
| ```x.foo("a") = y```| Updates the ```"a"``` item in index ```foo``` of ```x``` to point to ```y```.         |