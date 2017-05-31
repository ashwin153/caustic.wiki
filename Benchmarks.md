# Transaction Latency
## Specifications
- MacBook Pro (Retina, 13-inch, Mid 2014)
- 2.6 GHz Intel Core i5
- 16 GB 1600 MHz DDR3

## Benchmark
| Read Operations | Mean Latency (ms) | Confidence Interval |
|:---------------:|:-----------------:|:-------------------:|
| 32              | 0.52              | (0.39, 0.66)        |
| 64              | 0.68              | (0.50, 0.86)        |
| 128             | 1.09              | (0.79, 1.39)        |
| 256             | 1.86              | (1.45, 2.27)        |
| 512             | 3.38              | (2.85, 3.90)        |
| 1024            | 6.74              | (5.52, 7.96)        |

Clearly, the average transaction latency scales linearly with the number of operations. We may model the number of attempts required to execute a transaction as a negative binomial distribution in which the probability of success *p* is the *contention probability*. Therefore, the average transaction latency under contention is approximately ```l(s, c) = (6.265E-3 * s + 0.273) * (1 + c / (1 - c))```. Clearly, the average transaction latency grows exponentially under contention.