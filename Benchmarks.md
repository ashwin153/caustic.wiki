# Specifications
- MacBook Pro (Retina, 13-inch, Mid 2014)
- 2.6 GHz Intel Core i5
- 16 GB 1600 MHz DDR3
- [JProfiler][3]
- [Scalameter][4]

# YCSB
- How does ```Caustic``` perform relative to other databases?
- How does ```Caustic``` perform with different underlying storage implementations?

An implementation of Caustic in YCSB is available in my [fork][1] of YCSB.

# Database Latency
- How does ```get``` performance degrade with the number of keys read?
- How does ```put``` performance degrade with the number of keys depended and changed?
- How does ```get``` and ```put``` performance degrade under contention?
- How does ```get``` and ```put``` performance degrade with database size?

# Transaction Latency
- How does transaction execution degrade with transaction size?
- How does transaction execution degrade under contention? 
- How significantly does transaction execution degrade database performance?

## Results
| Read Operations | Mean Latency (ms) | Confidence Interval |
|:---------------:|:-----------------:|:-------------------:|
| 32              | 0.52              | (0.39, 0.66)        |
| 64              | 0.68              | (0.50, 0.86)        |
| 128             | 1.09              | (0.79, 1.39)        |
| 256             | 1.86              | (1.45, 2.27)        |
| 512             | 3.38              | (2.85, 3.90)        |
| 1024            | 6.74              | (5.52, 7.96)        |

Clearly, the mean latency scales linearly with the number of reads operations. The trendline is 
```l(n) = 6.265E-3 * n + 0.273``` with ```R^2 = 0.999```. Raw numbers are unimportant, however the 
asymptotic trend is. Databases themselves will degrade linearly or worse as the number of keys read 
increases. **Therefore, transaction execution adds a constant time overhead to database 
performance.**

### Effect of Contention
What happens to performance under contention? We may model the number of retries required to execute 
a transaction as a [negative binomial distribution][2] in which the probability of success *p* is 
the *contention probability*. Therefore, ```A ~ 1 + NB(p, 1)``` is the distribution of attempts. We 
may use known results about the negative binomial distribution, to make predictions about the mean 
and variance of transaction execution latency under contention. The contention probability is 
determined by a number of factors including: the number of keys that are read and written, the 
number of database reads and writes, and the latency of database reads and write. 

[1]: https://github.com/ashwin153/YCSB
[2]: https://en.wikipedia.org/wiki/Negative_binomial_distribution
[3]: https://www.ej-technologies.com/products/jprofiler/overview.html
[4]: https://scalameter.github.io/
