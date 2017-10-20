# Server
A ```Server``` may be run as a ```standalone``` or a ```discoverable``` instance. A 
```discoverable``` instance automatically registers its network address in a ```Registry``` so that 
the various clients can dynamically discover its location. Service discovery is implemented on top 
of ZooKeeper and Curator. While Curator does already provide an implementation of 
[service discovery][3], I found it to be a verbose, unintuitive interface and so I elected to 
implement my own version instead. Due to assumptions made by my underlying dependencies, the 
implementation of service discovery __requires__ ZooKeeper 3.4.10 and differences in version numbers 
may cause undefined behavior.  A ```standalone``` instance operates in isolation and is only 
accessible by clients with prior knowledge of their network address. An instance of each type may be 
bootstrapped in the following manner.

```
./pants run caustic-service/src/main/scala:standalone
./pants run caustic-service/src/main/scala:discoverable
```

Configuration overrides may be passed directly on the command line or through an optionally provided 
path to a configuration file that overrides the [default server configuration][1]. Because a 
```Registry``` uses ZooKeeper as an underlying source of consistency and durability, 
[further configuration parameters][2] are required for ```discoverable``` instances.

```
docker run -d \                                           # Run as a background process.
  -p 9090:9090 \                                          # Expose the server port.
  -v /host/application.conf:/docker/application.conf      # Optionally map a config file.
  ashwin153/caustic \                                     # Run the caustic container.
  ./pants run caustic-service/src/main/scala:standalone \ # Bootstrap a standalone server.
  /docker/application.conf                                # Optionally specify path to config file.
  -- -Dsome.property=value -Dother.property=value         # Optionally override config properties.
```

# Client
A ```Client``` may either be a ```Connection``` or a ```Client```.

- A ```Connection``` is a direct connection to a server instance, and is the only way to connect to 
  a ```standalone``` instance.

```scala
val client = Connection("localhost", 9090)
```

- A ```Cluster``` is a connection to all the instances in a ```Registry```, and is the recommended 
  way to connect to a ```discoverable``` instance.

```scala
val registry = Registry("/path/to/application.conf")
val client = Cluster(registry)
```

- Once a ```Client``` is established, it can be used to execute transactions.

```scala
client.execute(write("x", 3))
```

- Be sure to clean up when you're done!

```scala
client.close()
registry.close()
```

# Appendix
The ```caustic-service``` package exposes a more convenient interface for expressing transactions 
than the ```caustic-runtime``` that includes support for additional compound operations. The 
following appendix enumerates all the supported operations and a brief description of their 
function.

| Operation                | Description                                                           |
|:-------------------------|:----------------------------------------------------------------------|
| ```"Hello"```            | Equivalent to ```text("Hello")```.                                    |
| ```1```                  | Equivalent to ```real(1.0)```.                                        |
| ```2.5```                | Equivalent to ```real(2.5)```.                                        |
| ```E```                  | Equivalent to ```real(2.7182818284590452354)```.                      |
| ```Empty```              | Equivalent to ```text("")```.                                         |
| ```False```              | Equivalent to ```flag(false)```.                                      |
| ```Half```               | Equivalent to ```real(0.5)```.                                        |
| ```None```               | Equivalent to ```None```                                              |
| ```One```                | Equivalent to ```real(1.0)```.                                        |
| ```Pi```                 | Equivalent to ```real(3.14159265358979323846)```.                     |
| ```True```               | Equivalent to ```flag(true)```.                                       |
| ```Two```                | Equivalent to ```real(2.0)```.                                        |
| ```Zero```               | Equivalent to ```real(0.0)```.                                        |
| ```abs(x)```             | Equivalent to ```branch(less(x, 0), sub(0, x), x)```.                 |
| ```add(x, y)```          | Sum of ```x``` and ```y```.                                           | 
| ```both(x, y)```         | Bitwise AND of ```x``` and ```y```.                                   |
| ```branch(c, p, f)```    | Executes ```p``` if ```c``` is true, or ```f``` otherwise.            | 
| ```ceil(x)```            | Equivalent to ```add(floor(x), 1)```.                                 |
| ```charAt(x, y)```       | Equivalent to ```slice(x, y, y + 1)```.                               |
| ```concat(x, y)```       | Equivalent to ```add(x, y)```.                                        |
| ```cons(a, b)```         | Executes ```a``` and then ```b```.                                    | 
| ```contains(x, y)```     | Returns whether ```x``` contains ```y```.                             |
| ```cos(x)```             | Cosine of ```x```.                                                    |
| ```cosh(x)```            | Equivalent to ```div(add(exp(x), exp(sub(0, x))), 2)```.              |
| ```cot(x)```             | Equivalent to ```div(cos(x), sin(x))```.                              |
| ```coth(x)```            | Equivalent to ```div(cosh(x), sinh(x))```.                            |
| ```csc(x)```             | Equivalent to ```div(1, sin(x))```.                                   |
| ```csch(x)```            | Equivalent to ```div(1, sinh(x))```.                                  |
| ```div(x, y)```          | Quotient of ```x``` and ```y```.                                      |
| ```either(x, y)```       | Bitwise OR of ```x``` and ```y```.                                    |
| ```endsWith(x, y)```     | Equivalent to ```equal(slice(x, length(x) - length(y)), y)```.        |
| ```equal(x, y)```        | Returns whether ```x``` and ```y``` are equal.                        |
| ```exp(x)```             | Equivalent to ```pow(E, x)```.                                        |
| ```flag(true)```         | Literal ```bool```.                                                   |
| ```floor(x)```           | Floor of ```x```.                                                     |
| ```greater(x, y)```      | Equivalent to ```not(or(equal(x, y), less(x, y)))```.                 |
| ```greaterEqual(x, y)``` | Equivalent to ```not(less(x, y))```.                                  |
| ```indexOf(x, y)```      | Returns the index of the first occurrence of ```y``` in ```x```.      | 
| ```length(x)```          | Returns the number of characters in ```x```.                          |
| ```less(x, y)```         | Returns whether ```x``` is strictly less than ```y```.                |
| ```lessEqual(x, y)```    | Equivalent to ```or(equal(x, y), less(x, y))```.                      |
| ```load(n)```            | Loads the value of the variable ```n```.                              |
| ```log(x)```             | Natural log of ```x```.                                               |
| ```matches(x, y)```      | Returns whether or not ```x``` matches the regex pattern ```y```.     |
| ```max(x, y)```          | Equivalent to ```branch(less(x, y), y, x)```.                         |
| ```min(x, y)```          | Equivalent to ```branch(less(x, y), x, y)```.                         |
| ```mod(x, y)```          | Remainder of ```x``` divided by ```y```.                              |
| ```mul(x, y)```          | Product of ```x``` and ```y```.                                       | 
| ```negate(x)```          | Bitwise negation of ```x```.                                          |
| ```not(x)```             | Equivalent to ```not(x)```.                                           |
| ```notEqual(x, y)```     | Equivalent to ```not(equal(x, y))```.                                 |
| ```None```               | Literal ```null```.                                                   | 
| ```pow(x, y)```          | Returns ```x``` raised to the power ```y```.                          | 
| ```prefetch(k)```        | Reads the values of the common delimited list of keys ```k```.        |
| ```read(k)```            | Reads the value of the key ```k```.                                   |
| ```real(1.0)```          | Literal ```double```.                                                 |
| ```repeat(c, b)```       | Repeatedly executes ```b``` while ```c``` is true.                    |
| ```rollback(r)```        | Discards all writes and returns ```r```.                              |
| ```round(x)```           | Equivalent to ```floor(x) + branch(x - floor(x) < 0.5), 0, 1)```.     |
| ```sec(x)```             | Equivalent to ```div(1, cos(x))```.                                   |
| ```sech(x)```            | Equivalent to ```div(1, cosh(x))```.                                  |
| ```sin(x)```             | Sine of ```x```.                                                      | 
| ```sinh(x)```            | Equivalent to ```div(sub(exp(x), exp(sub(0, x))), 2)```.              |
| ```slice(x, l)```        | Equivalent to ```slice(x, l, length(x))```.                           |
| ```slice(x, l, h)```     | Returns the substring of ```x``` between ```[l, h)```.                |
| ```sqrt(x)```            | Equivalent to ```pow(x, 0.5)```.                                      |
| ```startsWith(x, y)```   | Equivalent to ```equal(slice(x, 0, length(y)), y)```.                 |
| ```store(n, v)```        | Stores the value ```v``` for the variable ```n```.                    |
| ```sub(x, y)```          | Difference of ```x``` and ```y```.                                    |
| ```tan(x)```             | Equivalent to ```div(sin(x), cos(x))```.                              |
| ```tanh(x)```            | Equivalent to ```div(sinh(x), cosh(x))```.                            |
| ```text("foo")```        | Literal ```string```.                                                 |
| ```true```               | Equivalent to ```flag(true)```.                                       |
| ```write(k, v)```        | Writes the value ```v``` for the key ```k```.                         |

[1]: https://github.com/ashwin153/caustic/blob/master/caustic-runtime/src/main/resources/reference.conf
[2]: https://github.com/ashwin153/caustic/tree/master/caustic-service/src/main/resources/reference.conf
[3]: https://github.com/Netflix/curator/wiki/Service-Discovery
