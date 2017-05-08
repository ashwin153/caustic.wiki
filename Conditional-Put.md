# Implementation
Schema works on any key-value store that implements the ```Database``` trait, which includes the ```get``` (retrieve the version and value for a set of keys) and ```put``` (conditionally update the values for a set of keys if and only if the versions of another set of keys remains unchanged) operations. Performing a ```get``` is relatively straightforward; however, implementations of ```put``` vary widely from database to database. Broadly speaking, distributed databases utilize four different techniques for implementing ```put```.

| Technique              | Examples                      |
|:-----------------------|:------------------------------|
| Two-Phase Commit (2PC) | [MySQL][1], [Oracle][2]       |
| Time                   | [Spanner][3], [Percolator][4] |
| Shared Log             | [Tango][5], [vCorfu][6]       |
| Paxos                  | [Calvin][7]                   |

## Which is best?
Each technique has its own advantages and disadvantages. For example, time-based methods enable strongly consistent snapshots (view of data at a *specific point in time*, prevents [write-skew anomalies](https://en.wikipedia.org/wiki/Snapshot_isolation#Definition); however, they typically require extremely precise clocks in order to bound clock drift across a distributed cluster. Similarly, two-phase commit is simple to understand and implement, but makes it extremely difficult to reason about failures.

[1]: https://dev.mysql.com/doc/refman/5.7/en/xa.html
[2]: http://stackoverflow.com/a/1463943/1447029
[3]: https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf
[4]: http://cloudgroup.neu.edu.cn/papers/model/incrprocess_osdi_2010.pdf
[5]: http://www.cs.cornell.edu/~taozou/sosp13/tangososp.pdf
[6]: https://www.cs.princeton.edu/~mfreed/docs/vcorfu-nsdi17.pdf
[7]: http://cs.yale.edu/homes/thomson/publications/calvin-sigmod12.pdf