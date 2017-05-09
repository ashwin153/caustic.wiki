Schema may be used on any key-value store that implements the ```Database``` trait.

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
Implementation of the ```get``` operation is relatively straightforward. It is equivalent to the following query in any SQL database and is a fundamental operation on any database.

```sql 
SELECT version, value FROM table WHERE key IN (k0, ..., kn)
```

## Conditional Put
Implementation of the ```put``` operation is particularly challenging in a distributed database, because it requires some form of coordination between the various nodes involved in the execution of a transaction. Distributed databases generally use the following four different techniques to implement conditional put. Each technique has its own advantages and disadvantages. For example, time-based methods enable strongly consistent snapshots (view of data at a *specific point in time*, prevents [write-skew anomalies](https://en.wikipedia.org/wiki/Snapshot_isolation#Definition)); however, they require extremely precise clocks or some other form of time synchronization ([NTP][9], [Marzullo's Algorithm][10], etc.) to mitigate the impact of clock drift across the database cluster.

- **Two-Phase Commit (2PC)**: [MySQL][1], [Oracle][2]
- **Time**: [Spanner][3], [Percolator][4]
- **Shared Log**: [Tango][5], [vCorfu][6]
- **Paxos**: [Calvin][7], [Cassandra][8]

### NP-Hardness
**Problem:** A conditional put operation *U* conflicts with *V* if either operation depends on a key that the other changes or if they both change the same key. Given a set of potentially conflicting put operations, finding the schedule of operations with minimal [makespan][14] is NP-Hard. 

**Proof:** Construct a disjunctive graph *G* in which vertices are put operations and undirected edges connect conflicting operations. The schedule of put operations with minimal makespan, can be found by [finding an acyclic orientation of *G* with the minimal longest path][11]. Because all edges of *G* are initially undirected by construction, finding the acyclic orientation with the minimal longest path is equivalent to finding an optimal graph coloring of *G* by the [Gallai–Hasse–Roy–Vitaver Theorem][12]. Because [graph coloring is NP-Complete][13], the conditional put operation must be NP-Hard.

Because finding the optimal schedule of operations is computationally hard, implementations of conditional put typically search for *any* valid schedule of operations.

### Fault Tolerance
Distributed databases are typically implemented as two-layer systems in which stateless *coordinators* orchestrate queries over stateful, replicated *storage nodes*. Implementations of the conditional put operation must be resilient to arbitrary coordinator failures and failures to a minority of replicas for any key in order to guarantee the availability of the system.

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