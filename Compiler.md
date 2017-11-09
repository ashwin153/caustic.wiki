While the language exposed by the runtime is robust, it is insufficient for expressing complex 
transactions because it is verbose and specialized. The Caustic language reintroduces familiar
idioms from imperative programming to simplify the expression of transactions.

# What's Wrong With SQL?
While SQL has enjoyed remarkable popularity over the past four decades, the language is inherently
flawed. In his letter entitled "Some Principles of Good Language Design," CJ Date, one of the
original designers of SQL at IBM and a pioneer in relational database theory, outlines a number of
important qualities of well-designed languages including a consistent syntax, canonical 
implementation, statement atomicity, intuitive structure, and terse grammar and systematically shows
how SQL fails to satisfy any of these fundamental requirements.

In my personal experience (and hopefully yours), I've found SQL to be far better suited to data
retrieval and not manipulation. Therefore, I'm forced to write two programs whenever I use a
relational database - one in SQL that interacts with my database and another in a higher level
programming language like Java or Python that manipulates my data. While SQL is intuitive to use
and easy to pick up, it falls well short of providing the functionality required to build anything
meaningful by itself.

In a particularly revealing [Stack Overflow][1], Ken Bloom admits that "there aren't any 
alternatives to SQL for speaking to relational databases" but suggests a variety of "language 
specific frontends that hide the SQL in our regular every-day programming languages, and SQL as the
protocol for talking to relational databases." If SQL is just a transport layer, then why use it at
all? Why would programmers prefer using language-specific frontends if not because of deficiencies
in the SQL language?

[1]: https://stackoverflow.com/a/2497377/1447029
