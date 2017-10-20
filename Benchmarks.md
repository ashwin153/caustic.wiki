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
between each of the tested [workloads][3]. An implementation of Caustic in YCSB is available in a
[fork][4] of the project. The following charts describe the difference in performance between 
Caustic + MySQL and MySQL alone.

<img src="https://github.com/ashwin153/caustic/blob/master/caustic-assets/images/ycsb-throughput.png" width="49%" style="float: left"/>
<img src="https://github.com/ashwin153/caustic/blob/master/caustic-assets/images/ycsb-runtime.png" width="49%" style="float: right"/>

These benchmarks reveal that Caustic + MySQL benchmarks an astonishing four times worse than MySQL
does by itself. Where does this disparity in performance come from? The YCSB implementation of MySQL 
is not transactional while queries in Caustic necessarily are. These transactional guarantees 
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
significant impact on the performance of the system. The [results][6] of the benchmarks show that the
cost of transaction parsing increases __linearly__ with the size of the transaction.
 
# Execution Latency
- How does transaction execution degrade with transaction size?
- How does transaction execution degrade under contention? 

Transaction execution is by far the most performance intensive part of the runtime. However, the 
[results][6] of the benchmarks show that it too scales __linearly__ with the size of the 
transaction. Therefore, Caustic adds a linearly overhead to the performance of any underlying 
database. 

# Contention
- What happens to performance under contention? 

We may theoretically model the number retries required to successfully execute a transaction as a
[negative binomial distribution][7] in which the probability of success *p* is the *contention 
probability*. Therefore, ```A ~ 1 + NB(p, 1)``` is the distribution of total attempts. We 
may then use known results about the negative binomial distribution, to make predictions 
about the mean and variance of transaction execution latency under contention. 

How exactly is this mysterious contention probability ```p``` defined? Consider two sets ```X``` and 
```Y``` each containing ```l``` integers selected uniformly at random from the set ```[0, n)```. 
With what probability do ```X``` and ```Y``` have at least one element in common? Equivalently, we 
may find the complement of the probability that ```X``` and ```Y``` have no elements in common. 
Intuitively, the probability that ```X``` and ```Y``` are disjoint is equal to the probability that 
```Y``` is drawn from the set ```[0, n) - X```. Therefore, the probability that ```X``` and ```Y``` 
have at least one element in common is ```p = 1 - C(n - l, l) / C(n, l)``` where ```C(a, b)``` 
corresponds to the number of ways to choose ```b``` items from a set of size ```a```.

We may use this formula for the probability that two randomly generated sets of integers overlap to
define the contention probability ```p``` between two randomly generated transactions. Suppose two
transactions ```T1``` and ```T2``` each modify ```l``` keys chosen uniformly at random from a key
space of size ```n``` and are executed simultaneously. The probability that they will conflict is
exactly equal to the probability defined above! Crucially, defining contention probability in this
manner allows us to analyze performance under contention *relative to performance in isolation*
because both benchmarks were defined in terms of transaction size. 

```scala
def factorial(x: BigInt): BigInt =
  if (x == 0) 1 else x * factorial(x - 1)

def combinations(n: BigInt, k: BigInt): BigInt =
  if (k > n) 0 else factorial(n) / (factorial(k) * factorial(n - k))

def contention(n: BigInt, l: BigInt): BigDecimal =
  1.0 - BigDecimal(combinations(n - l, l)) / BigDecimal(combinations(n, l))
```

Does this theoretical definition of contention probability match empirical results? To verify my
hypothesis, I constructed a Monte Carlo simulation in which two threads repeatedly generate 
transactions that randomly increment a set of ```l``` keys and execute them on an underlying 
database while monitoring the total number of failures.

```scala
import caustic.runtime._
import scala.util.Random
import scala.concurrent.duration._
import scala.concurrent.ExecutionContext.Implicits.global

def gen(n: Int, l: Int): Transaction =
  Random.shuffle(Seq.range(0, n))
    .take(l)
    .map(i => text(i.toString))  
    .map(k => write(k, branch(equal(read(k), None), real(1), add(real(1), read(k)))))
    .reduce(cons)

def simulate(t: Int, n: Int, l: Int)(db: Database): Int = {
  // Asynchronously generate and execute transactions t times.
  def run(): Future[Int] = Future {
    (0 until t).count(_ => Await.ready(db.execute(gen(n, l)), Duration.Inf).value.get.isFailure)
  }

  // Create two competing threads and return the total number of failures.
  Await.result(Future.sequence(Seq.fill(2)(run)), Duration.Inf).sum
} 
```  

We would expect that ```simulate(t, n, l)``` should produce ```contention(n, l) * t``` failures. We
also require an additional correctness criteria that the sum of all the values in the database
should equal the total number of successful increments or ```l * (2t - simulate(t, n, l)```. I found
both criteria to be empirically satisfied, and the reader is encouraged to verify my claims for
themselves.

Most practical use cases will have far more than two concurrently executing transactions. Can we
generalize this probabalistic argument to an arbitrary number of concurrently executing 
transactions? I confess that I lack the mathematical acumen to analytically derive the contention
probability in this generalized scenario. However, the contention probability can be numerically
determined by increasing the number of threads in the Monte Carlo simulation.

How can we apply what we know about contention probabilities and the negative binomial distribution
to determine the performance degradation of the system under contention? For example, suppose we 
have a key space of size ```1K``` and two contending processes that randomly mutate ```10``` keys.
This implies a contention probability of ```0.096```. Therefore, we would expect each transaction to 
require ```1 + p / (1 - p) = 1.106``` attempts and so the mean throughput of the system will be 
```1.106``` times less under contention. The following charts show how the contention probability
and the average attempts grows with ```n``` and ```l```.

<img src="https://github.com/ashwin153/caustic/blob/master/caustic-assets/images/caustic-contention.png" width="49%" style="float: left"/>
<img src="https://github.com/ashwin153/caustic/blob/master/caustic-assets/images/caustic-attempts.png" width="49%" style="float: right"/>

[1]: https://www.ej-technologies.com/products/jprofiler/overview.html
[2]: https://scalameter.github.io/
[3]: https://github.com/brianfrankcooper/YCSB/wiki/Core-Workloads
[4]: https://github.com/ashwin153/YCSB
[5]: https://goo.gl/Z6x3Xg
[6]: https://goo.gl/z83JzZ
[7]: https://en.wikipedia.org/wiki/Negative_binomial_distribution
