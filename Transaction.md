A __transaction__ is an abstract syntax tree that is composed of 33 different operations. An
__expression__ is a "node" in a transaction, and a __literal__ is a "leaf". Expressions include
```read``` and ```write``` which get and set the value of keys, ```branch``` and ```repeat``` 
which perform conditional branches and loops, and ```add``` and ```equal``` which add and compare. 
Literals include ```flag``` for booleans, ```real``` for decimal numbers, ```text``` for strings,
and ```none``` for nulls. The following table enumerates all possible expressions and literals.

| Operation                | Description                                                           |
|:-------------------------|:----------------------------------------------------------------------|
| ```add(x, y)```          | Sum of ```x``` and ```y```.                                           | 
| ```both(x, y)```         | Bitwise AND of ```x``` and ```y```.                                   |
| ```branch(c, p, f)```    | Executes ```p``` if ```c``` is true, or ```f``` otherwise.            | 
| ```cons(a, b)```         | Executes ```a``` and then ```b```.                                    | 
| ```contains(x, y)```     | Returns whether ```x``` contains ```y```.                             |
| ```cos(x)```             | Cosine of ```x```.                                                    |
| ```div(x, y)```          | Quotient of ```x``` and ```y```.                                      |
| ```either(x, y)```       | Bitwise OR of ```x``` and ```y```.                                    |
| ```equal(x, y)```        | Returns whether ```x``` and ```y``` are equal.                        |
| ```flag(true)```         | Literal ```bool```.                                                   |
| ```floor(x)```           | Floor of ```x```.                                                     |
| ```indexOf(x, y)```      | Returns the index of the first occurrence of ```y``` in ```x```.      | 
| ```length(x)```          | Returns the number of characters in ```x```.                          |
| ```less(x, y)```         | Returns whether ```x``` is strictly less than ```y```.                |
| ```load(n)```            | Loads the value of the variable ```n```.                              |
| ```log(x)```             | Natural log of ```x```.                                               |
| ```matches(x, y)```      | Returns whether or not ```x``` matches the regex pattern ```y```.     |
| ```mod(x, y)```          | Remainder of ```x``` divided by ```y```.                              |
| ```mul(x, y)```          | Product of ```x``` and ```y```.                                       | 
| ```negate(x)```          | Bitwise negation of ```x```.                                          |
| ```None```               | Literal ```null```.                                                   | 
| ```pow(x, y)```          | Returns ```x``` raised to the power ```y```.                          | 
| ```prefetch(k)```        | Reads the values of the common delimited list of keys ```k```.        |
| ```read(k)```            | Reads the value of the key ```k```.                                   |
| ```real(1.0)```          | Literal ```double```.                                                 |
| ```repeat(c, b)```       | Repeatedly executes ```b``` while ```c``` is true.                    |
| ```rollback(r)```        | Discards all writes and returns ```r```.                              |
| ```sin(x)```             | Sine of ```x```.                                                      | 
| ```slice(x, l, h)```     | Returns the substring of ```x``` between ```[l, h)```.                |
| ```store(n, v)```        | Stores the value ```v``` for the variable ```n```.                    |
| ```sub(x, y)```          | Difference of ```x``` and ```y```.                                    |
| ```text("foo")```        | Literal ```string```.                                                 |
| ```write(k, v)```        | Writes the value ```v``` for the key ```k```.                         |
