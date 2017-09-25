While the language exposed by the runtime is robust and fully-featured, it can become verbose and unintuitive as transactions get larger in size and broader in scope. In this section, we'll implement the ```Caustic``` programming language.

# Motivations
Before introducing the ```Caustic``` programming language, by first describing the motivations of its origins.

## Limitations of Relational Algebra
Every program can be phrased as repeated applications of the following procedure. The underlying storage and the nature of the changes will vary depending on preferences and use-cases. However, the general procedure remains the same regardless of the situation. 

1. ```Fetch```: Data is retrieved from storage.
2. ```Modify```: Data is changed.
3. ```Update```: Changes are persisted to storage.

The language of SQL specifically and [relational algebra][1] generally is particularly conducive to expressing tasks of the first and third variety. However, it is woefully inadequate for expressing the second. Why is this the case? Relational algebras force developers to think in __set theoretic__ terms. This mindset is very intuitive for retrieving collections of objects, but (a) not all programs operate on collections of data and (b) retrieval is only part of the problem. Primitive procedural constructs like loops and conditionals are difficult to express in a relational algebra, and this makes it incredibly challenging to write large, complex, relational queries.

Clearly, the language of relational algebras is not sufficient to specify programs. Because of these large deficiencies in the language itself, developers have started turning towards ["language-specific frontends that hide the SQL in our regular every-day programming languages, and treating SQL as the protocol for talking to relational databases."][2] SparkQL, SchemeQL, and HaskellDB are all examples of this kind of library. But if SQL is just used as a transport layer between language-specific frontends and the underlying relational database, then why use it at all? Why restrict ourselves to relational databases? Why use different languages for different parts of a program? Why restrict ourselves to the limiting language of relational algebras? __Caustic provides a runtime with broad interoperability and a syntax that is unencumbered by the restrictions of a relational algebra__.

## Programmability vs. Performance
Relational databases have remained dominant particularly because of the programmability of SQL. SQL provides developers with robust schemas that make it easy to structure and debug database queries. However, relational database are notoriously difficult to support at scale, and so developers are increasingly turning towards more specialized NoSQL systems that scale well by shedding functionality. While some NoSQL databases have started to expose SQL-like interfaces, there still exists a significant tradeoff between programmability and performance. __Caustic provides the programmability of a relational database with the performance of a key-value store__.

## Lack of Uniform Interface
Furthermore, every database has its own query language. Even databases that implement the same SQL specification usually support disparate subsets of the language. This has the effect of tightly coupling the underlying database and the procedures that are run against it. The lack of a uniform interface makes the choice of database effectively permanent. __Caustic provides a uniform syntax over arbitrary databases__.

## Language Deficiencies
While SQL has previously enjoyed remarkable popularity, the language is deeply flawed. In his letter entitled "Some Principles of Good Language Design", CJ Date outlines a number of these flaws as well as a criteria for evaluating languages in general. Date argues that well-designed languages should have a consistent syntax, a canonical implementation, a terse grammar, statement atomicity, and intuitive structure, and provides examples that show how SQL fails to satisfy each of these fundamental requirements. Clearly, there are significant deficiencies in traditional query languages. __Caustic provides a minimal yet robust syntax that is both expressive and intuitive__.

[1]: https://en.wikipedia.org/wiki/Relational_algebra
[2]: https://stackoverflow.com/a/2497377/1447029