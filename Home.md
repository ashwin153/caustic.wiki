Caustic is a performant, programmable, and interoperable database language. 

# Motivation
Recent years have seen incredible advances in storage technologies and an explosion in the sheer 
number of databases - each featuring their own unique syntax, functionality, and quirks. Their 
designers are primarily focused on developing high-performance storage engines, and, as a result, 
their query languages often feel like an afterthought. I'm not arguing that their priorities are 
misplaced. They're not. Their innovations have pushed storage engines to the limits of the CAP 
Theorem by operating them at an unfathomable scale. But these databases were not popularized because 
of their query languages, they were in spite of them. While storage engines have made incredible 
advances, similar strides are glaringly absent in the development of query languages. SQL is by far 
the most dominant query language, but it has remained more or less the same for the past 43 years. 
Name one other widespread technology that hasn't changed significantly in the last four decades. Go 
ahead, I'll wait.
  
Caustic is a transactional programming language that interoperates with any key-value store. It 
boasts a programmable syntax and a performant runtime. The underlying storage engine is pluggable, 
but the exposed interface always remains consistent. It features constructs like loops, 
conditionals, and functions that have existed in modern programming languages for a few decades, but 
still have not yet found their way into the SQL specification. Programs are transactionally 
consistent, so they may be distributed arbitrarily and executed concurrently. Most importantly,
Caustic is extensible and customizable.

# Contributors
- Ashwin Madavan: <ashwin.madavan@gmail.com>
- Christopher J. Rossbach <rossbach@cs.utexas.edu>
