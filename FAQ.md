# Why not SQL?
While SQL has enjoyed remarkable popularity over the past four decades, the language is inherently
flawed. In his letter entitled "Some Principles of Good Language Design," CJ Date, one of the
original designers of SQL at IBM and a pioneer in relational database theory, outlined a number of
important qualities of well-designed languages, including a consistent syntax, a canonical 
implementation, and a terse grammar, and he systematically showed how SQL fails to satisfy all of 
these fundamental requirements.

In my personal experience (and hopefully yours), I've found SQL to be far better suited to tasks
involving data retrieval and not data manipulation. Therefore, I'm forced to write *two* programs 
whenever I use a relational database - one in SQL that interacts with my storage system and another 
in a language like Java or Python that manipulates the returned data. While SQL is intuitive to use
and easy to pick up, it falls well short of providing the functionality required to build anything
meaningful by itself.

In a particularly revealing Stack Overflow [post][1], Ken Bloom admits that "there aren't any 
alternatives to SQL for speaking to relational databases" but suggests a variety of "language 
specific frontends that hide the SQL in our regular every-day programming languages, and use SQL 
as the protocol for talking to relational databases." If SQL is just a transport layer, then why use 
it at all? Why would programmers prefer using language-specific frontends if not because of 
deficiencies in the SQL language?

# How is ```cput``` implemented?
A ```cput```, or conditional put, is a nontrivial operation in a distributed database. In general,
transactions may involve keys that are physically located on different machines, and so these 
machines must coordinate with each other in order to safely commit the transaction. Databases
typically use one of four methods to implement conditional put.

- **Two-Phase Commit (2PC)**: [MySQL][2], [Oracle][3]
- **Time**: [Spanner][4], [Percolator][5]
- **Shared Log**: [Tango][6], [vCorfu][7]
- **Paxos**: [Calvin][8], [Cassandra][9]

Given a set of potentially conflicting transactions, *correct* implementations of conditional put 
will find a schedule such that no two conflicting transactions are ever executed simultaneously and 
*optimal* implementations will find a schedule with minimal [makespan][10]. We show below, by a
reduction to graph coloring, that finding an optimal schedule is NP-Hard. Because the optimal
schedule problem is intractable, most systems should be concerned with solving the much simpler
correct schedule problem. Even then, designing an efficient, fault-tolerant, and decentralized
solution is extremely challenging.

__Proof__: Construct a disjunctive graph *G* in which vertices represent put operations and 
undirected edges connect conflicting operations. The schedule of put operations with minimal 
makespan, can be found by [finding an acyclic orientation of *G* with the minimal longest path][11]. 
Because all edges of *G* are initially undirected by construction, finding the acyclic orientation 
with the minimal longest path is equivalent to finding an optimal graph coloring of *G* by the 
[Gallai–Hasse–Roy–Vitaver Theorem][12]. Because [graph coloring is NP-Complete][13], finding the 
schedule of operations with minimal makespan is NP-Hard.

# How is this different from an [ORM][14]?
At a high level, both Caustic and ORMs try to expose more convenient interfaces for accessing
and modifying entries in a database. They both provide a mapping between the representation of data 
on disk and in a programming language of choice. Unlike a traditional ORM, however, Caustic is not
limited by deficiencies in the underlying database query language. Caustic provides a number of 
features, including conditional branching, static types, functions, and variables, that are absent 
in most ORMs. Caustic also performs optimizations that significantly improve the performance of 
transaction execution. For example, Caustic batches reads and writes to minimize the number of
roundtrips to and from the underlying database.

[1]: https://stackoverflow.com/a/2497377/1447029
[2]: https://dev.mysql.com/doc/refman/5.7/en/xa.html
[3]: http://stackoverflow.com/a/1463943/1447029
[4]: https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf
[5]: http://cloudgroup.neu.edu.cn/papers/model/incrprocess_osdi_2010.pdf
[6]: http://www.cs.cornell.edu/~taozou/sosp13/tangososp.pdf
[7]: https://www.cs.princeton.edu/~mfreed/docs/vcorfu-nsdi17.pdf
[8]: http://cs.yale.edu/homes/thomson/publications/calvin-sigmod12.pdf
[9]: https://www.datastax.com/dev/blog/lightweight-transactions-in-cassandra-2-0
[10]: https://en.wikipedia.org/wiki/Makespan
[11]: https://en.wikipedia.org/wiki/Disjunctive_graph
[12]: https://en.wikipedia.org/wiki/Gallai%E2%80%93Hasse%E2%80%93Roy%E2%80%93Vitaver_theorem
[13]: https://en.wikipedia.org/wiki/Graph_coloring#Computational_complexity
[14]: https://en.wikipedia.org/wiki/Object-relational_mapping
