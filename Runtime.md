# Database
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
  def cput(depends: Map[Key, Revision], changes: Map[Key, (Revision, Value)])(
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
Implementation of the ```cput``` operation is particularly challenging in a distributed database, because it requires some form of coordination between the various nodes involved in the execution of a transaction. Distributed databases generally use the following four techniques to implement conditional put. Each technique has its own advantages and disadvantages. For example, time-based methods enable strongly consistent snapshots (view of data at a *specific point in time*, prevents [write-skew anomalies](https://en.wikipedia.org/wiki/Snapshot_isolation#Definition)); however, they require extremely precise clocks or some other form of time synchronization ([NTP][9], [Marzullo's Algorithm][10], etc.) to mitigate the impact of clock drift across the database cluster.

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
A ```Transaction``` is represented by an [abstract-syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree). A ```Literal``` corresponds to a leaf of this tree and an ```Expression``` corresponds to a node. The runtime respects three different types of literals ```Real```, ```Text```, and ```Flag``` (corresponding to ```Double```, ```String```, and ```Boolean``` respectively) and thirty different kinds of expressions. With just these types and operations, the runtime is able to emulate a modern programming language complete with conditional branching, loops, and local variables. For example, the transaction ```write(text("x"), add(read(text("x")), real(1)))``` increments the counter ```x```. While this language is fully featured, it is extremely verbose and very unintuitive. In another section, we'll implement a more convenient syntax for expressing transactions than these primitive syntax trees.

Transactions are executed through repeated partial evaluation, according to the following procedure.

1. __Fetch__: Call ```get``` on all keys that are read and written by the transaction, and add the returned revisions to a local snapshot. In order to guarantee snapshot isolation, ```get``` is only called when a key is read or written *for the first time*. By batching reads and writes and avoiding duplicate fetches, the runtime is guaranteed to perform a minimal number of roundtrips to and from the database.
2. __Evaluate__: Recursively replace all expressions that have literal operands with their corresponding literal result. For example, ```add(real(1), sub(real(0), real(2)))``` returns ```real(-1)```. The result of all ```write```expressions is saved to a local buffer and all ```read``` expressions return the latest value of the key in either the local buffer or snapshot.
3. __Repeat__: Re-evaluate the transaction until it reduces to a single literal value. Because all expressions with literal operands return a literal value, all transactions eventually reduce to a literal.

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