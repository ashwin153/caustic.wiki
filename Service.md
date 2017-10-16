The ```caustic-service``` package provides the tools for bootstrapping ```Server``` instances, establishing ```Client``` connections, and constructing ```Transaction``` objects.


# Server
A ```Server``` may be run as a ```standalone``` or a ```discoverable``` instance. A ```discoverable``` instance automatically registers its network address in a ```Registry``` so that the various clients can dynamically discover its location. Service discovery is implemented on top of ZooKeeper and Curator. While Curator does already provide an implementation of [service discovery][3], I found it to be a verbose, unintuitive interface and so I elected to implement my own version instead. Due to assumptions made by my underlying dependencies, the implementation of service discovery __requires__ ZooKeeper 3.4.10 and differences in version numbers may cause undefined behavior.  A ```standalone``` instance operates in isolation and is only accessible by clients with prior knowledge of their network address. An instance of each type may be bootstrapped in the following manner.

```
./pants run caustic-service/src/main/scala:standalone
./pants run caustic-service/src/main/scala:discoverable
```

Configuration overrides may be passed directly on the command line or through an optionally provided path to a configuration file that overrides the [default server configuration][1]. Because a ```Registry``` uses ZooKeeper as an underlying source of consistency and durability, [further configuration parameters][2] are required for ```discoverable``` instances.

```
./pants run caustic-service/src/main/scala:standalone /path/to/application.conf -- -Dprop=value
```

Servers are more easily run using Docker.

```
docker run -d -p 9090:9090 ashwin153/caustic ./pants run caustic-service/src/main/scala:standalone
docker run -d -p 9090:9090 ashwin153/caustic ./pants run caustic-service/src/main/scala:discoverable
```

# Client
A ```Client``` may either be a ```Connection``` or a ```Client```. A ```Connection``` is a direct connection to a server instance, and is the only way to connect to a ```standalone``` instance. A ```Cluster``` is a connection to all the instances in a ```Registry```, and is the recommended way to connect to a ```discoverable``` instance.

```scala
import caustic.service.client._
val client = Connection("localhost", 9090)
val registry = Registry("/path/to/application.conf")
val client = Cluster(registry)
```

Once a ```Client``` is constructed, it can be used to execute transactions.

```scala
import caustic.service.client._
client.execute(write("x", 3))
```

Be sure to clean up when you're done!

```scala
client.close()
registry.close()
```

# Transactions
The ```caustic-service``` package exposes a more convenient interface for expressing transactions than the ```caustic-runtime``` that includes support for additional compound operations. The following appendix enumerates all the supported operations and a brief description of their function.

## Literals
| Operation                      | Description                                                              |
|:-------------------------------|:-------------------------------------------------------------------------|
| ```text("Hello")```            | String literal.                                                          |
| ```real(1)```                  | Numeric literal.                                                         |
| ```real(2.5)```                | Numeric literal.                                                         |
| ```flag(true)```               | Boolean literal.                                                         |
| ```"Hello"```                  | Equivalent to ```text("Hello")```.                                       |
| ```1```                        | Equivalent to ```real(1.0)```.                                           |
| ```2.5```                      | Equivalent to ```real(2.5)```.                                           |
| ```true```                     | Equivalent to ```flag(true)```.                                          |

## Constants
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```True```               | Equivalent to ```flag(true)```.                                                |
| ```False```              | Equivalent to ```flag(false)```.                                               |
| ```E```                  | Equivalent to ```real(2.7182818284590452354)```.                               |
| ```Pi```                 | Equivalent to ```real(3.14159265358979323846)```.                              |
| ```Zero```               | Equivalent to ```real(0.0)```.                                                 |
| ```Half```               | Equivalent to ```real(0.5)```.                                                 |
| ```One```                | Equivalent to ```real(1.0)```.                                                 |
| ```Two```                | Equivalent to ```real(2.0)```.                                                 |
| ```Empty```              | Equivalent to ```text("")```.                                                  |

## Core
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```branch(c, p, f)```    | Executes ```p``` if ```c``` is true, or ```f``` otherwise.                     |
| ```cons(a, b)```         | Executes ```a``` and then ```b```.                                             |
| ```load(n)```            | Loads the value of the variable ```n```.                                       |
| ```prefetch(k)```        | Reads the values of the common delimited list of keys ```k```.                 |
| ```read(k)```            | Reads the value of the key ```k```.                                            |
| ```repeat(c, b)```       | Repeatedly executes ```b``` while ```c``` is true.                             |
| ```rollback(r)```        | Discards all writes and returns ```r```.                                       |
| ```store(n, v)```        | Stores the value ```v``` for the variable ```n```.                             |
| ```write(k, v)```        | Writes the value ```v``` for the key ```k```.                                  |

## Logical
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```and(x, y)```          | Equivalent to ```and(x, y)```.                                                 |
| ```equal(x, y)```        | Equivalent to ```equal(x, y)```.                                               |
| ```greaterEqual(x, y)``` | Equivalent to ```not(less(x, y))```.                                           |
| ```greaterThan(x, y)```  | Equivalent to ```not(or(equal(x, y), less(x, y)))```.                          |          
| ```lessEqual(x, y)```    | Equivalent to ```or(equal(x, y), less(x, y))```.                               |
| ```lessThan(x, y)```     | Equivalent to ```less(x, y)```.                                                |
| ```max(x, y)```          | Equivalent to ```branch(less(x, y), y, x)```.                                  |
| ```min(x, y)```          | Equivalent to ```branch(less(x, y), x, y)```.                                  |
| ```not(x)```             | Equivalent to ```not(x)```.                                                    |
| ```notEqual(x, y)```     | Equivalent to ```not(equal(x, y))```.                                          |
| ```or(x, y)```           | Equivalent to ```or(x, y)```.                                                  |

## Math
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```abs(x)```             | Equivalent to ```branch(less(x, 0), sub(0, x), x)```.                          |
| ```add(x, y)```          | Sum of ```x``` and ```y```.                                                    |
| ```ceil(x)```            | Equivalent to ```add(floor(x), 1)```.                                          |
| ```cos(x)```             | Cosine of ```x```.                                                             |
| ```cosh(x)```            | Equivalent to ```div(add(exp(x), exp(sub(0, x))), 2)```.                       |
| ```cot(x)```             | Equivalent to ```div(cos(x), sin(x))```.                                       |
| ```coth(x)```            | Equivalent to ```div(cosh(x), sinh(x))```.                                     |
| ```csc(x)```             | Equivalent to ```div(1, sin(x))```.                                            |
| ```csch(x)```            | Equivalent to ```div(1, sinh(x))```.                                           |
| ```div(x, y)```          | Quotient of ```x``` and ```y```.                                               |
| ```exp(x)```             | Equivalent to ```pow(E, x)```.                                                 |
| ```floor(x)```           | Floor of ```x```.                                                              |
| ```log(x)```             | Natural log of ```x```.                                                        |
| ```mod(x, y)```          | Remainder of ```x``` divided by ```y```.                                       |
| ```mul(x, y)```          | Product of ```x``` and ```y```.                                                |
| ```neg(x)```             | Equivalent to ```sub(0, x)```.                                                 |
| ```pow(x, y)```          | ```x``` raised to the power ```y```.                                           |
| ```round(x)```           | Equivalent to ```floor(x) + branch(x - floor(x) < 0.5), 0, 1)```.              |
| ```sec(x)```             | Equivalent to ```div(1, cos(x))```.                                            |
| ```sech(x)```            | Equivalent to ```div(1, cosh(x))```.                                           |
| ```sin(x)```             | Sine of ```x```.                                                               |
| ```sinh(x)```            | Equivalent to ```div(sub(exp(x), exp(sub(0, x))), 2)```.                       |
| ```sqrt(x)```            | Equivalent to ```pow(x, 0.5)```.                                               |
| ```sub(x, y)```          | Difference of ```x``` and ```y```.                                             |
| ```tan(x)```             | Equivalent to ```div(sin(x), cos(x))```.                                       |
| ```tanh(x)```            | Equivalent to ```div(sinh(x), cosh(x))```.                                     |

## String
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```charAt(x, y)```       | Equivalent to ```slice(x, y, y + 1)```.                                        |
| ```concat(x, y)```       | Equivalent to ```add(x, y)```.                                                 |
| ```contains(x)```        | Equivalent to ```contains(x)```.                                               |
| ```indexOf(x, y)```      | Returns the index of the first occurrence of ```y``` in ```x```.               |
| ```length(x)```          | Returns the number of characters in ```x```.                                   |
| ```matches(x, y)```      | Returns whether or not ```x``` matches the regex pattern ```y```.              |
| ```slice(x, l)```        | Equivalent to ```slice(x, l, length(x))```.                                    |
| ```slice(x, l, h)```     | Returns the substring of ```x``` between ```[l, h)```.                         |

[1]: https://github.com/ashwin153/caustic/blob/master/caustic-runtime/src/main/resources/reference.conf
[2]: https://github.com/ashwin153/caustic/tree/master/caustic-service/src/main/resources/reference.conf
[3]: https://github.com/Netflix/curator/wiki/Service-Discovery