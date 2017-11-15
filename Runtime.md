# Runtime
The __runtime__ can ```execute``` [transactions][2] on any key-value store that supports ```get``` and 
```cput```. A ```get``` retrieves the [revisions][3] of a set of keys a ```cput``` *conditionally* 
updates a set of keys if and only if a set of dependent revisions do not cause conflicts. Given 
these implementations, the runtime will ```execute``` transactions according to the following
procedure.

1. __Retrieve__: Call ```get``` on all keys that are read and written by the transaction, and add 
   the returned revisions to a local snapshot. In order to guarantee snapshot isolation, ```get``` 
   is only called when a key is read or written *for the first time*. By batching reads and writes 
   and avoiding duplicate fetches, the runtime is guaranteed to perform a minimal number of 
   roundtrips to and from the database. 
2. __Evaluate__: Recursively replace all expressions that have literal operands with their 
   corresponding literal result. For example, ```add(real(1), sub(real(0), real(2)))``` returns 
   ```real(-1)```. The result of all ```write```expressions is saved to a local buffer and the 
   result of all ```read``` expressions is the latest value of the key in either the local buffer or 
   snapshot.  
3. __Repeat__: Re-evaluate the transaction until it reduces to a single literal value. Because all 
   expressions with literal operands return a literal value, all transactions eventually reduce to a 
   literal.
4. __Commit__: Call ```cput``` on all keys that are written by the transaction conditioned on all
   the keys that are read *or* written by the transaction remaining unchanged.

Because the runtime executes transactions with snapshot isolation, transactions are guaranteed to be 
__serializable__. Serializability implies that concurrent execution has the *same effect* as 
sequential execution. It is from this property that the runtime derives its guarantee that 
transaction execution will be robust against race conditions.

## Transactions
A __transaction__ is an abstract syntax tree that is composed of literals and expressions. A
__literal__ is a primitive value of type ```flag```, ```real```, ```text```, or ```none```. These
types correspond to ```boolean```, ```double```, ```string```, and ```null``` respectively in most
modern programming languages. An __expression__ corresponds to a transformation applied to a 
literal or to the result of other expressions. The following table enumerates all the supported 
expressions.

| Expression               | Description                                                           |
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
| ```pow(x, y)```          | Returns ```x``` raised to the power ```y```.                          | 
| ```prefetch(k)```        | Reads the values of the common delimited list of keys ```k```.        |
| ```read(k)```            | Reads the value of the key ```k```.                                   |
| ```repeat(c, b)```       | Repeatedly executes ```b``` while ```c``` is true.                    |
| ```rollback(r)```        | Discards all writes and returns ```r```.                              |
| ```sin(x)```             | Sine of ```x```.                                                      | 
| ```slice(x, l, h)```     | Returns the substring of ```x``` between ```[l, h)```.                |
| ```store(n, v)```        | Stores the value ```v``` for the variable ```n```.                    |
| ```sub(x, y)```          | Difference of ```x``` and ```y```.                                    |
| ```write(k, v)```        | Writes the value ```v``` for the key ```k```.                         |

## Revisions
Internally, the runtime tracks changes to keys using [Multiversion Concurrency Control][1]. Each
key is associated with a __revision__, or versioned value, whose version number is incremented 
each time that that its value is modified. A revision of a key ```A``` __conflicts__ with 
```B``` if the version of ```A``` is greater than ```B```. Conflict is an asymmetric relation; 
if ```A``` conflicts with ```B```, then ```B``` does not conflict with ```A```.

## Transaction
A __transaction__ is an abstract syntax tree that is composed of literals and expressions. A
__literal__ is a primitive value of type ```flag```, ```real```, ```text```, or ```none```. These
types correspond to ```boolean```, ```double```, ```string```, and ```null``` respectively in most
modern programming languages. An __expression__ corresponds to a transformation applied to a 
literal or to the result of other expressions. The following table enumerates all the supported 
expressions.

| Expression               | Description                                                           |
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
| ```pow(x, y)```          | Returns ```x``` raised to the power ```y```.                          | 
| ```prefetch(k)```        | Reads the values of the common delimited list of keys ```k```.        |
| ```read(k)```            | Reads the value of the key ```k```.                                   |
| ```repeat(c, b)```       | Repeatedly executes ```b``` while ```c``` is true.                    |
| ```rollback(r)```        | Discards all writes and returns ```r```.                              |
| ```sin(x)```             | Sine of ```x```.                                                      | 
| ```slice(x, l, h)```     | Returns the substring of ```x``` between ```[l, h)```.                |
| ```store(n, v)```        | Stores the value ```v``` for the variable ```n```.                    |
| ```sub(x, y)```          | Difference of ```x``` and ```y```.                                    |
| ```write(k, v)```        | Writes the value ```v``` for the key ```k```.                         |

## Caching
One of the many benefits of Multiversion Concurrency Control is that it allows the runtime to cache 
incoherently without sacrificing data integrity. The runtime may speculate about the value of a key 
by reading a potentially stale version from cache, and then validate the cached version on commit. 
Multilevel, write-through caching is directly integrated into the runtime. Caustic implements 
caching on any key-value store that supports ```fetch```, ```update```, and ```invalidate```. A
```fetch``` retrieves a set of keys, an ```update``` changes a set of keys (unconditionally), and
```invalidate``` deletes a set of keys. Cache coherency is maintaining by augmenting steps (1) and 
(4) in transaction execution with the following procedure.

1. Whenever ```get``` is called on a set of keys, first ```fetch``` from cache. If ```fetch``` fails 
   to return a revision for a subset of keys, then call ```get``` for those keys on the underlying 
   database and ```update``` the keys with the returned revisions in cache.
4. Whenever a transaction is committed successfully, call ```update``` on all keys modified by 
   the transaction. Whenever a transaction is committed unsuccessfully, call ```invalidate``` on all
   keys with conflicting revisions.

While the implementation of caching is fault tolerant and correct, it is particularly vulnerable to 
thrashing under contention. Consider if runtime ```A``` and runtime ```B``` read a key ```K``` from 
cache. Suppose ```A``` updates the value of ```K```, and then subsequently updates the value of 
```K``` in cache. When ```B``` tries to update the value of ```K``` it will cause a conflict, and so 
it will subsequently invalidate ```K``` in cache. A potential solution might be to remove the 
invalidation step from the procedure; however, the implementation would no longer be fault tolerant. 
Consider if ```A``` updates ```K``` but fails to write the new value to cache. Now the value in 
cache will remain stale until its evicted, but a key under high contention may never be evicted from 
cache. 

[1]: https://en.wikipedia.org/wiki/Multiversion_concurrency_control
[2]: https://github.com/ashwin153/caustic/wiki/Runtime#transactions
[3]: https://github.com/ashwin153/caustic/wiki/Runtime#revisions