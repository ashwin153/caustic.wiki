# Transactions
```Transactions``` are [abstract-syntax trees](https://en.wikipedia.org/wiki/Abstract_syntax_tree) that are composed of ```Operations``` performed on ```Literals```. Without loss of generality, we may assume that all ```Literals``` are character strings because all digital information can be encoded as a string of ones of zeroes. The following tables describe the various ```Operations``` that are supported by the runtime. 

## Core Operations
| Operator | Arity | Description                                            |
|:---------|:-----:|:-------------------------------------------------------|
| read     |   1   | Lookup the version and value of a key.                 |
| write    |   2   | Update the version and value of a key.                 |
| literal  |   1   | Converts the argument to a literal value.              |
| cons     |   2   | Sequentially evaluate arguments.                       |
| branch   |   3   | Jump to third if first is empty, and second otherwise. |
| purge    |   1   | Delete a list of keys delimited by ListDelimiter.      |

## String Operations
| Operator | Arity | Description                                            |
|:---------|:-----:|:-------------------------------------------------------|
| length   |   1   | Number of characters in the argument.                  |
| slice    |   3   | Substring of the first argument bounded by the others. |
| concat   |   2   | Concatenation of the two arguments.                    |

## Numeric Operations
| Operator | Arity | Description                                            |
|:---------|:-----:|:-------------------------------------------------------|
| add      |   2   | Sum of the two arguments.                              |
| sub      |   2   | Difference of the two arguments.                       |
| mul      |   2   | Product of the two arguments.                          |
| div      |   2   | Quotient of the two arguments.                         |
| mod      |   2   | Modulo of the two arguments.                           |
| pow      |   2   | Power of the first argument to the second.             |
| log      |   1   | Natural logarithm of the argument.                     |
| sin      |   1   | Sine of the argument.                                  |
| cos      |   1   | Cosine of the argument.                                |
| floor    |   1   | Largest integer less than the argument.                |

## Logical Operations
| Operator | Arity | Description                                            |
|:---------|:-----:|:-------------------------------------------------------|
| equal    |   2   | Checks that the two arguments are equal.               |
| matches  |   2   | Regular expression of second argument matches first.   |
| and      |   2   | Checks that both arguments are non-empty.              |
| not      |   1   | Opposite of the argument.                              |
| or       |   2   | Checks that either argument is non-empty.              |
| less     |   2   | Checks that the first argument is less than the other. |

# Execution
```Databases``` execute a ```Transaction``` by repeatedly partially evaluating a transaction until it reduces to a ```Literal```. Because all ```Operations``` with ```Literal``` arguments can be reduced to a ```Literal``` and all ```Transactions``` are composed of ```Operations``` and ```Literals```, all ```Transactions``` are eventually reducible to a ```Literal```. For example, ```mul(read("x"), add(literal("1"), literal("2)))``` reduces to the literal value of the key "x" multiplied by 3.

In order to guarantee transactional consistency, ```Databases``` maintain a revision number for each key that is persisted alongside its value. ```Databases``` track the revision number of all keys that are ```read``` by a ```Transaction``` during execution, and conditionally perform all ```write``` operations in the ```Transaction``` if and only if these revision numbers remain unchanged. This is known as [Multiversion Concurrency Control](https://en.wikipedia.org/wiki/Multiversion_concurrency_control) and enables the lock-free, consistent execution of concurrent transactions.
