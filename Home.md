# Motivation
```Caustic``` is motivated by the following three assumptions:
1. Key value stores are more scalable than relational databases.
2. Relational databases are easier to use than key-value stores.
3. Transactional consistency is a necessary component of any database architecture.

# Overview
```Caustic``` converts any database into a *transactional key-value-store with relational 
semantics*. ```Caustic``` consists of two core components: ```caustic-runtime``` which 
[optimistically][1] executes transactions on arbitrary databases, and ```caustic-syntax``` which 
defines a object-oriented, cross-language DSL for expressing transactions. ```Caustic``` ships with 
out-of-box support for a number of popular databases including ```MySQL``` and ```PostgreSQL```, and 
provides the ability to implement custom drivers for other data stores.

# Contributors
- Ashwin Madavan: <ashwin.madavan@gmail.com>

[1]: https://en.wikipedia.org/wiki/Optimistic_concurrency_control
