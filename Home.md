# Background
## Race Conditions                                                                                   
Suppose there exists some variable ```x``` that is stored in some shared database between two machines. Each machine would like to read the value of ```x```, increment it, and then write the new value back     to storage. For example, the first machine might read the value of ```x``` to be ```0```, increment it to ```1```, and then write ```x = 1``` back to storage. Consider a situation in which the second mach    ine reads the value of ```x``` after the first machine finishes reading but before it finishes writing. It would also read the value of ```x``` to be ```0```, increment it to ```1```, and then write ```x =     1``` back to storage. Clearly, two increments have been performed (one by the first machine, and the other by the second) but only the *effect* of one is recorded in the database. This behavior is incorre    ct, and it is a specific example of a broader class of errors called [race conditions](https://en.wikipedia.org/wiki/Race_condition).

## Transactions                                                                                      
Databases prevent race conditions between concurrent processes using transactions. Transactions are sequences of operations that are:

- Atomic: Either all operations are applied, or none of them are.                                    
- Consistent: Transactions see the effect of all previous transactions.                              
- Isolated: Concurrent execution produces deterministic behavior.                                    
- Durable: Committed transactions are permanent.   

## Shortcomings                                                                                      
Clearly, the [ACID](https://en.wikipedia.org/wiki/ACID) properties of transaction allows them to mitigate the race condition described in the previous example. However, database transactions are flawed, an    d, like all bad things, they are for three reasons:
                                                                                                    
1. Disparate Interfaces: Every database has its own language for specifying transactions, and, more often than not, these languages are not interoperable. Thus, the design of any transactional application     requires an upfront knowledge of the choice of underlying database. Whenever a decision is made to change the database, all existing transactions must be rewritten to conform to the new specification. Inde    ed, the tremendous expense of rewriting transactions is a significant reason why large companies are locked into their existing database infrastructure and are unable to modernize them.
                                                                                                  
2. Deficient Functionality: Databases generally do not permit complex control flow like loops and conditional branches within a transaction. This makes it incredibly difficult and sometimes outright imposs    ible to express relatively straightforward programs as transactions.

3. Performance Penalties: Most databases that support transactions do so at a significant cost. For example, Redis guarantees that [“All the commands in a transaction are serialized and executed sequential    ly. It can never happen that a request issued by another client is served in the middle of the execution of a Redis transaction. This guarantees that the commands are executed as a single isolated operatio    n.”](https://redis.io/topics/transactions) This means that transactions may only be performed one-at-a-time, and so transactional applications may be forced to sacrifice performance for transactional safet    y.

## Introduction
```Schema``` is a library for expressing and evaluating transactions that addresses (1) by providing a uniform transaction interface over *arbitrary* key-value stores, (2) by supporting complex control flow and computation within a transaction, and (3) by [optimistically](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) executing transactions. As a motiviating example, let's write transactions in MySQL and ```Schema``` that both solve the concurrent increment problem described above.

```sql                                                                                               
CREATE TABLE `counters` (                                                                            
  `key` varchar(250) NOT NULL,                                                                       
  `value` BIGINT,                                                                                    
  PRIMARY KEY (`key`)                                                                                
)
                                                                                              
START TRANSACTION;                                                                                   
INSERT INTO `counters` (`key`, `value`) VALUES ("x", 1)                                              
ON DUPLICATE KEY UPDATE `value` = `value` + 1;                                                     
COMMIT;                                                                                              
```

```scala                                                                                             
Schema { implicit ctx =>                                                                             
  val counter = Select("x")                                                                          
  If (!counter) {                                                                                    
    counter.count = 1                                                                                
  } Else {                                                                                           
    counter.count += 1                                                                               
  }                                                                                                  
}  
```

The ```Schema``` transaction does not require an explicit table definition, and will work on *any* database (including ```MySQL```).