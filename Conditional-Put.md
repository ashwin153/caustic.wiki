Schema works on any database that supports *get* (retrieve the version and value for a set of keys) and *conditional put* (update a set of keys if and only if the versions of a set of keys remains unchanged). Implementation of the get operation is relatively straightforward; however, databases employ a variety of different techniques of implementing the condition put operation.

# Two-Phase Commit
- [MySQL](https://dev.mysql.com/doc/refman/5.7/en/xa.html)
- [Oracle](http://stackoverflow.com/a/1463943/1447029)

# Time
- [Spanner](https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf)
- [Percolator](Large-scale Incremental Processing Using Distributed Transactions and Notifications)

# Shared Log
- [Tango](http://www.cs.cornell.edu/~taozou/sosp13/tangososp.pdf)
- [vCorfu](https://www.cs.princeton.edu/~mfreed/docs/vcorfu-nsdi17.pdf)

# Paxos
- [Calvin](http://cs.yale.edu/homes/thomson/publications/calvin-sigmod12.pdf)