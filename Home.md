Caustic is a performant, programmable, and interoperable database language. 

# Motivation
Recent years have seen incredible advances in storage technology and an explosion in the sheer 
number of databases - each featuring their own unique syntax, functionality, and quirks. But
these databases were not popularized because of their query languages, they were in spite of
them. While storage engines have made incredible advances and now operate at an unfathomable
scale, similar strides are glaringly absent in the development of query languages. SQL is by 
far the most dominant among them, but it has remained more or less the same for the past 43 
years. Name one other ubiquitous technology that hasn't changed significantly in the last four 
decades. Go ahead, I'll wait.

Caustic is a transactional programming language that interoperates with any key-value store. It 
boasts a programmable syntax and a performant runtime. The underlying storage engine is pluggable, 
but the external query language always remains consistent. It features constructs like loops, 
conditionals, and functions that have existed in modern programming languages for at least a few 
decades, but still have not yet found their way into the SQL specification. Furthermore, programs
are transactionally consistent and so they may be distributed arbitrary and executed concurrently.

# Contributors
- Ashwin Madavan: <ashwin.madavan@gmail.com>
- Christopher J. Rossbach <rossbach@cs.utexas.edu>
