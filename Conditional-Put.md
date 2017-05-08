# Conditional Put
Schema works on any key-value store that implements the ```Database``` trait, which includes the ```get``` (retrieve the version and value for a set of keys) and ```put``` (conditionally update the values for a set of keys if and only if the versions of another set of keys remains unchanged) operations. Performing a ```get``` is relatively straightforward; however, implementations of ```put``` vary widely from database to database. Broadly speaking, distributed databases utilize four different techniques for implementing ```put```.

## Two-Phase Commit
- [MySQL](https://dev.mysql.com/doc/refman/5.7/en/xa.html)
- [Oracle](http://stackoverflow.com/a/1463943/1447029)

## Time
- [Spanner](https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf)
- [Percolator](http://cloudgroup.neu.edu.cn/papers/model/incrprocess_osdi_2010.pdf)

## Shared Log
- [Tango](http://www.cs.cornell.edu/~taozou/sosp13/tangososp.pdf)
- [vCorfu](https://www.cs.princeton.edu/~mfreed/docs/vcorfu-nsdi17.pdf)

## Paxos
- [Calvin](http://cs.yale.edu/homes/thomson/publications/calvin-sigmod12.pdf)