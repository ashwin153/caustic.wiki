# Language
Because manually constructing ```Transactions``` from the various primitive ```Operations``` is tedious and cumbersome, the library provides a more convenient [dynamically-typed](https://en.wikipedia.org/wiki/Dynamic_programming_language), and Turing complete language for generating and executing ```Transactions```.

## Proxies
A ```Proxy``` is the dynamically-typed primitive on which the language is built. A ```Proxy``` may be an object, a field, a reference, or an array. Exactly which of the four it is depends entirely on the way that it is used. The following table highlights how operations on ```Proxies```, ```x``` and ```y```, are interpreted by the language. Any ```Proxy``` is implicitly convertible into a ```Transaction```. Therefore, any ```Operation``` that can be performed on a ```Transaction``` can also be performed on a ```Proxy```.

| Operation           | Interpretation                                                                        |
|:--------------------|:--------------------------------------------------------------------------------------|
| ```x.foo```         | Returns a ```Proxy``` to the ```foo``` field of object ```x```.                       |
| ```x.foo.bar```     | Returns a ```Proxy``` to the ```bar``` field of the object referenced by ```x.foo```. |
| ```x(3)```          | Returns a ```Proxy``` to the third item in array ```x```.                             |
| ```x.foo(3)```      | Returns a ```Proxy``` to the third item in array ```x.foo```.                         |
| ```x.foo = "baz"``` | Updates the ```foo``` field of object ```x``` to "baz".                               |
| ```x.foo = y```     | Updates the ```foo``` reference of object ```x``` to point to ```y```.                |
| ```x(3) = y```      | Updates the third item in array ```x``` to point to ```y```.                          |

## Subroutines
The library provides a few named subroutines for convenience.

| Function | Description                                                      |
|:---------|:-----------------------------------------------------------------|
| Select   | Returns a ```Proxy``` to the object with the specified key.      |
| Delete   | Deletes the specified ```Proxy``` object and its various fields. |
| If/Else  | Conditionally branch based on the result of some comparison.     |
| Return   | Return a value from a transaction (note: last return wins).      |
