# Motivation
Caustic is a performant, programmable, and interoperable database language. Recent years have 
seen incredible advances in storage technologies and an explosion in the number of databases - each 
featuring their own unique syntax, functionality, and quirks. These databases are primarily focused 
on developing high performance storage engines and often their query languages are an afterthought. 
As a result, their functionality is most often reflective of what the storage engine does well and 
not what is most intuitive to the programmer. These innovations in database technologies are 
important. Their designers have pushed the boundaries of the CAP Theorem by building storage engines 
that operate at an unfathomable scale. Each database has its place in the arsenal of tools available 
to a programmer. However, similar strides in their respective query languages is glaringly. SQL is 
by far the most dominant query language and it has remained more or less the same for the past 43 
years. Name one other widespread technology that's remained the same for the last four decades. Go 
ahead, I'll wait.
  
Caustic is a transactional programming language that interoperates with any key-value store. It 
boasts a thoughtful syntax and a performant runtime. The underlying storage engine is pluggable, but
the exposed interface remains consistent. It features constructs like loops, conditionals, and
functions which have existed in modern programming languages for two decades, but still have not yet
made their way into the SQL specification. Programs are transactionally consistent, so they may be
distributed arbitrarily and executed concurrently.

# Contributors
- Ashwin Madavan: <ashwin.madavan@gmail.com>
- Christopher J. Rossbach <rossbach@cs.utexas.edu>
