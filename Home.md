# Motivation
```Caustic``` is motivated by the following three assumptions:
1. Key value stores are more scalable than relational databases.
2. Relational databases are easier to use than key-value stores.
3. Transactional consistency is a necessary component of any database architecture.

# Overview
```Caustic``` converts any database into a *transactional key-value-store with relational semantics.* ```Caustic``` consists of two core components: ```caustic-runtime``` which [optimistically][1] executes transactions on arbitrary databases, and ```caustic-syntax``` which defines a object-oriented, cross-language DSL for expressing transactions. ```Caustic``` ships with out-of-box support for a number of popular databases including ```MySQL``` and ```PostgreSQL```, and provides the ability to implement custom drivers for other data stores.

# Contents
- [User Guide][2]: How to use?
- [Implementation][3]: How it works?
- [Benchmarks][4]: How it performs?
- [Appendix][5]: All library features.
- [Caustic vs. SQL][6]: How it differs from SQL?
- [Release][7]: How to release artifacts?

# Contributors
- Ashwin Madavan: <ashwin.madavan@gmail.com>

[1]: https://en.wikipedia.org/wiki/Optimistic_concurrency_control
[2]: https://github.com/ashwin153/caustic/wiki/User-Guide
[3]: https://github.com/ashwin153/caustic/wiki/Implementation
[4]: https://github.com/ashwin153/caustic/wiki/Benchmarks
[5]: https://github.com/ashwin153/caustic/wiki/Appendix
[6]: https://github.com/ashwin153/caustic/wiki/Caustic-vs.-SQL
[7]: https://github.com/ashwin153/caustic/wiki/Release