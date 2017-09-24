While the language exposed by the runtime is robust and fully-featured, it can become verbose and unintuitive as transactions get larger in size and broader in scope. In this section, we'll introduce the Caustic programming language.

# Why Not SQL?
Relational databases have remained dominant particularly because of the programmability of SQL. SQL provides developers with robust schemas that make it easy to structure and debug database queries. However, relational database are notoriously difficult to support at scale, and so developers are increasingly turning towards more specialized NoSQL systems that scale well by shedding functionality. While some NoSQL databases have started to expose SQL-like interfaces, there still exists a significant tradeoff between __programmability and performance__. 

Furthermore, every database has its own query language. Even databases that implement the same SQL specification usually support disparate subsets of the language. This has the effect of tightly coupling the underlying database and the procedures that are run against it. The __lack of a uniform interface__ makes the choice of database effectively permanent.

While SQL has previously enjoyed remarkable popularity, the language is deeply flawed. In his letter entitled "Some Principles of Good Language Design", CJ Date outlines a number of these flaws as well as a criteria for evaluating languages in general. Date argues that well-designed languages should have a consistent syntax, a canonical implementation, a terse grammar, and an intuitive structure and provides examples that show how SQL fails to satisfy each of these fundamental requirements. Clearly, there are significant __deficiencies in traditional query languages__.

# Automatic Concurrency
One of the most important features of the language is automatic concurrency. Because all programs written in Caustic compile into transactions on the Caustic runtime, all programs are automatically thread-safe. Developers no longer have to worry about fancy synchronization mechanisms in order to build parallelizable programs.

[1]: https://en.wikipedia.org/wiki/Database_schema
[2]: https://github.com/ashwin153/caustic/wiki/Appendix