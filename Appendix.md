# Literals
| Operation                      | Description                                                              |
|:-------------------------------|:-------------------------------------------------------------------------|
| ```text("Hello")```            | String literal.                                                          |
| ```real(1)```                  | Numeric literal.                                                         |
| ```real(2.5)```                | Numeric literal.                                                         |
| ```flag(true)```               | Boolean literal.                                                         |

# Implicit Conversions
| Operation                | Description                                                                    |
|:-------------------------|:-------------------------------------------------------------------------------|
| ```"Hello"```            | Equivalent to ```text("Hello")```.                                             |
| ```1```                  | Equivalent to ```real(1.0)```.                                                 |
| ```2.5```                | Equivalent to ```real(2.5)```.                                                 |
| ```true```               | Equivalent to ```flag(true)```.                                                |

# Constants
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

# Core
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

# Logical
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

# Math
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

# String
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