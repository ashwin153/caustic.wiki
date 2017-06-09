# Databases
Caustic implements transactions on top of any key-value store that implements the ```Database``` trait described below. Caustic assumes, without loss of generality, that the underlying database maps keys of type ```String``` to tuples containing a ```Long``` revision number (which it uses to implement [MVCC][15]) and a ```String``` value.

```scala
/**
 * An asynchronous, key-value store.
 */
trait Database {

  /**
   * Asynchronously returns the versions and values of the specified keys.
   *
   * @param keys Keys to lookup.
   * @param ec Implicit execution context.
   * @return Version and values of specified keys.
   */
  def get(keys: Set[Key])(
    implicit ec: ExecutionContext
  ): Future[Map[Key, (Revision, Value)]]

  /**
   * Asynchronously applies the specified changes if and only if the revisions 
   * of the specified dependent keys remain their expected values and returns 
   * an exception on conflict. The consistency, durability, and availability of 
   * the system depends on the implementation of this "conditional" put operator.
   *
   * @param depends Version dependencies.
   * @param changes Updates.
   * @param ec Implicit execution context.
   * @return Future that completes when successful, or an exception otherwise.
   */
  def put(depends: Map[Key, Revision], changes: Map[Key, (Revision, Value)])(
    implicit ec: ExecutionContext
  ): Future[Unit]

}
```
## Get
Implementation of the ```get``` operation is relatively straightforward. It is equivalent to the following query in SQL and is a fundamental operation on any database. 

```sql 
SELECT version, value FROM table WHERE key IN (k0, ..., kn)
```

## Conditional Put
Implementation of the ```put``` operation is particularly challenging in a distributed database, because it requires some form of coordination between the various nodes involved in the execution of a transaction. Distributed databases generally use the following four techniques to implement conditional put. Each technique has its own advantages and disadvantages. For example, time-based methods enable strongly consistent snapshots (view of data at a *specific point in time*, prevents [write-skew anomalies](https://en.wikipedia.org/wiki/Snapshot_isolation#Definition)); however, they require extremely precise clocks or some other form of time synchronization ([NTP][9], [Marzullo's Algorithm][10], etc.) to mitigate the impact of clock drift across the database cluster.

- **Two-Phase Commit (2PC)**: [MySQL][1], [Oracle][2]
- **Time**: [Spanner][3], [Percolator][4]
- **Shared Log**: [Tango][5], [vCorfu][6]
- **Paxos**: [Calvin][7], [Cassandra][8]

### Difficulty
A conditional put operation *U* conflicts with *V* if either operation depends on a key that the other changes or if they both change the same key. Concurrent application of conflicting put operations can lead to data inconsistencies and race conditions. Given a set of potentially conflicting put operations, correct implementations will find a schedule such that no conflicting operations are ever performed simultaneously and optimal implementations will find a correct schedule with minimal [makespan][14]. We show below, by a reduction to graph coloring, that finding an optimal schedule is NP-Hard. Because the optimal schedule problem is intractable, most systems are concerned with solving the much weaker correct schedule problem. Even then, designing an efficient, fault-tolerant, and decentralized solution can be extremely challenging.

**Proof:** Construct a disjunctive graph *G* in which vertices represent put operations and undirected edges connect conflicting operations. The schedule of put operations with minimal makespan, can be found by [finding an acyclic orientation of *G* with the minimal longest path][11]. Because all edges of *G* are initially undirected by construction, finding the acyclic orientation with the minimal longest path is equivalent to finding an optimal graph coloring of *G* by the [Gallai–Hasse–Roy–Vitaver Theorem][12]. Because [graph coloring is NP-Complete][13], finding the schedule of operations with minimal makespan is NP-Hard.

### Resources
- [DynamoDB Transactions](https://github.com/awslabs/dynamodb-transactions/blob/master/DESIGN.md)
- [RAMP Transactions](http://www.bailis.org/papers/ramp-sigmod2014.pdf)
- [FIT Tradeoff](http://cs-www.cs.yale.edu/homes/dna/papers/fit.pdf)

# Transactions
A ```Transaction``` is an [abstract-syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) that is composed of ```Operations``` performed on ```Literals```. We may assume without loss of generality that every ```Literal``` is a character string, because all types may be encoded as a ```String```. Each ```Operation``` is eventually reducible to a ```Literal``` and takes ```Literals``` or other ```Operations``` as arguments  (e.x. add("4", sub("1", "3")) reduces to "2"). Every ```Transaction``` has a readset and a writeset which correspond to all the keys in the underlying ```Database``` that are accessed and modified by the ```Transaction```. At a high level, transactions may be optimistically executed on a database by (1) performing a ```get``` for the version and value for all keys in the transaction's readset and writeset, (2) evaluating the transaction's AST, and (3) performing a ```put`` on the changes made by a transaction conditioned on the versions of the keys in the transaction's readset and writeset not changing. This is known as [MVCC][15] and it guarantees [snapshot isolation](https://en.wikipedia.org/wiki/Snapshot_isolation)

[1]: https://dev.mysql.com/doc/refman/5.7/en/xa.html
[2]: http://stackoverflow.com/a/1463943/1447029
[3]: https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf
[4]: http://cloudgroup.neu.edu.cn/papers/model/incrprocess_osdi_2010.pdf
[5]: http://www.cs.cornell.edu/~taozou/sosp13/tangososp.pdf
[6]: https://www.cs.princeton.edu/~mfreed/docs/vcorfu-nsdi17.pdf
[7]: http://cs.yale.edu/homes/thomson/publications/calvin-sigmod12.pdf
[8]: https://www.datastax.com/dev/blog/lightweight-transactions-in-cassandra-2-0
[9]: https://en.wikipedia.org/wiki/Network_Time_Protocol
[10]: https://en.wikipedia.org/wiki/Marzullo%27s_algorithm
[11]: https://en.wikipedia.org/wiki/Disjunctive_graph
[12]: https://en.wikipedia.org/wiki/Gallai%E2%80%93Hasse%E2%80%93Roy%E2%80%93Vitaver_theorem
[13]: https://en.wikipedia.org/wiki/Graph_coloring#Computational_complexity
[14]: https://en.wikipedia.org/wiki/Makespan
[15]: https://en.wikipedia.org/wiki/Multiversion_concurrency_control