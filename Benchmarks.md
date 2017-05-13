# Overview
Benchmarks were performed using Scalameter on my MacBook Pro with:
- 2.6 GHz Intel Core i5
- 16GB 1600 MHz DDR3

## Transaction Size (5/13/17)
- Time it takes to sequentially run the specified number of ```read``` queries.
- The runtime has to ```cons``` each ```read``` query together, so it is actually evaluating ```2 * reads - 1``` operations in the specified amount of time.
- Transaction is executed on a local, ```SynchronizedDatabase```.

| Reads | Total | Running Time (ms) |
|:-----:|:-----:|:-----------------:|
| 2     | 3     | 0.11              |
| 4     | 7     | 0.12              |
| 8     | 15    | 0.10              |
| 16    | 31    | 0.12              |
| 32    | 63    | 0.12              |
| 64    | 127   | 0.16              |
| 128   | 255   | 0.21              |
| 256   | 511   | 0.33              |
| 512   | 1023  | 0.52              |
| 1024  | 2047  | 0.97              |
