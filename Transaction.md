A __transaction__ is composed of a sequence of 29 primitive __expressions__ that transform values
of 4 different __literal__ types. Expressions include ```read``` and ```write``` which get and set 
the value of keys, ```branch``` and ```repeat``` which perform conditional branches and loops, and 
```add``` and ```equal``` which add and compare. Everything in the Caustic language, from objects
and functions to variables and pointers, can be represented by these 29 primitive expressions, and
so everything in Caustic is transactional.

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
