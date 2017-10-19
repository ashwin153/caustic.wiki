Absolute runtimes and memory footprints do not matter. In fact, they reveal more about the
underlying hardware than they do the system under test. Relative performance can, however, be a 
useful tool for measuring software performance. These benchmarks were last updated on 10/18/2017 and
correspond to 1.3.1 release branch.

# Tools
- MacBook Pro (2.6 GHz Intel Core i5; 16 GB 1600 MHz DDR3)
- [JProfiler][1]
- [Scalameter][2]

# YCSB
- How does ```Caustic``` perform relative to other databases?
- How does ```Caustic``` perform with different underlying storage implementations?

The Yahoo! Cloud Serving Benchmark is now an industry standard for measuring the throughput and
latency of databases on a variety of workloads. The following table describes the differences
between each of the tested workloads.

| Workload | Read (%)   | Update (%) | Insert (%) |
|:--------:|:----------:|:----------:|:----------:|
| A        | 0.50       | 0.95       | 0.00       |
| B        | 0.95       | 0.05       | 0.00       |
| C        | 1.00       | 0.00       | 0.00       |
| D        | 0.95       | 0.00       | 0.05       |

An implementation of Caustic in YCSB is available in a [fork][3] of the project. The following chart
describes the difference in performance between Caustic + MySQL and MySQL alone.

; however, remember
that the YCSB implementation of MySQL is __non transactional__. Much of the significant difference
in performance can be explained by the transactional nature of queries in Caustic.

![YCSB Throughput][4]

These benchmarks reveal that Caustic + MySQL benchmarks an astonishing four times worse than MySQL
does by itself. Where does this disparity in performance come from? The YCSB implementation of MySQL 
is __not transactional__ while queries in Caustic necessarily are. These transactional guarantees 
come with a significant performance cost. Any key that is read by a transaction must be read again
on commit to validate that the version has not changed, and any key that is written by a transaction
must first be read to determine its current version number. Therefore, Caustic must perform
```[num(reads) * 2 + num(writes)] / num(reads)``` times as many reads as MySQL. Furthermore,
limitations in the MySQL syntax require two separate queries to be a performed on commit and an
additional query to be made each time a batch of keys are read. Much of the significant disparity in 
performance can be explained by the equally significant disparity in I/O. 
 

# Profiling
- What is the performance breakdown of ```execute```?

A more detailed analysis of Caustic was performed using [JProfiler][1], which was made available 
thanks to a free. open-source license from EJ Technologies. The full report is available [here][5],
but it convincigly shows that the performance of the underlying database engine dominates the 
performance of the system as a whole. Given a transaction containing 1024 read operations executed
on Caustic + MySQL, the JVM spent more than 10 times longer within the ```java.sql.Driver``` than 
any part of the Caustic codebase.

# Parsing Latency
- How does ```parse``` performance degrade with transaction size?

Before transactions can be executed, they must first be deserialized from their wire
representations. Because this parsing phase must be performed for every transaction, it has a
significant impact on the performance of the system. The results of the benchmarks show that the
cost of transaction parsing increases __linearly__ with the size of the transaction.
 
# Execution Latency
- How does transaction execution degrade with transaction size?
- How does transaction execution degrade under contention? 

Execution latency is by far the most performance intensive part of the runtime. However, the results 
of the benchmarks show that it too scales linearly with the size of the transaction. Therefore,
Caustic adds a linearly overhead to the performance of any underlying database. 

What happens to performance under contention? We may model the number of retries required to execute 
a transaction as a [negative binomial distribution][7] in which the probability of success *p* is 
the *contention probability*. Therefore, ```A ~ 1 + NB(p, 1)``` is the distribution of attempts. We 
may theoretically use known results about the negative binomial distribution, to make predictions 
about the mean and variance of transaction execution latency under contention. The contention 
probability is determined by a number of factors including: the number of keys that are read and 
written, the number of database reads and writes, and the latency of database reads and write. 

[1]: https://www.ej-technologies.com/products/jprofiler/overview.html
[2]: https://scalameter.github.io/
[3]: https://github.com/ashwin153/YCSB
[4]: https://github.com/ashwin153/caustic/blob/master/caustic-assets/images/ycsb-throughput.png
[5]: https://goo.gl/Z6x3Xg
[6]: https://goo.gl/z83JzZ
[7]: https://en.wikipedia.org/wiki/Negative_binomial_distribution
