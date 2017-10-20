Caustic is a performant, programmable, and interoperable database language. 

# Introduction
Recent years have seen a rapid proliferation in databases - each featuring their own unique 
syntax, functionality, and quirks. But these databases were not popularized because of their 
query languages, they were *in spite of them*. While their underlying storage engines have made 
incredible advances and are capable of operating at an unfathomable scale, similar strides are 
glaringly absent in the development of their respective query languages. SQL is by far the most 
dominant among them, but even it has remained more or less the same for the past 43 years. Name 
one other ubiquitous technology that hasn't significantly changed in the past four decades. Go 
ahead, I'll wait.

Caustic is a transactional programming language that interoperates with any key-value store that 
boasts a programmable syntax and a performant runtime. 

# Features
- __Uniform Interface__: While the underlying storage engine is pluggable, the external query
  language always remains consistent. This enables developers to select a database that best
  suits their use case, without worrying about how they will interface with it.
- __Turing Completeness__: Arbitrary limitations of traditional query languages force 
  developers to write two programs - one that interacts with the database and another that
  interacts with data. Caustic provides constructs like loops, conditionals, and functions 
  that have existed in modern programming languages for at least a few decades but are
  absent in most common query languages, to allow developers to write a single program
  that performs both tasks.
- __Transactional Consistency__: Caustic guarantees that programs will be transactionally
  executed. Therefore, programs may be distributed arbitrarily and executed concurrently
  without any explicit synchronization.

# Contributors
- Ashwin Madavan: <ashwin.madavan@gmail.com>
- Christopher J. Rossbach <rossbach@cs.utexas.edu>
