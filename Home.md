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

Caustic is a transactional programming language that interoperates with any key-value store. It 
boasts a programmable syntax and a performant runtime. It exposes a consistent query language
over pluggable storage engines. It features constructs like loops, conditionals, and functions 
that have existed in modern programming languages for at least a few decades, but still have not 
yet found their way into the SQL specification. It is transactionally consistent, so programs 
may be distributed arbitrarily and executed concurrently.

# Contributors
- Ashwin Madavan: <ashwin.madavan@gmail.com>
- Christopher J. Rossbach <rossbach@cs.utexas.edu>
