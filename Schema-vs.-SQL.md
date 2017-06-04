# Programmability or Scalability
SQL stands for "structured query language" and it is precisely the structure, or [schema][1], that SQL provides that has traditionally made relational databases so popular. While schemas provide an intuitive, organizational structure that simplifies data manipulation, they are notoriously difficult to support at scale. Large tech companies are increasingly turning towards "schema-less" key-value stores like [Google's Spanner][2], [Facebook's Cassandra][3], and [Amazon's DynamoDB][4]. Clearly, developers are now forced to make a conscious tradeoff between the *programmability* of a schema and the *scalability* of a NoSQL/NewSQL key-value store. **Why can't we have both?**

Schema provides a dynamically-typed schema over *any* key-value store. Therefore, developers get both the usability of a relational structure and the performance of a key-value store.

# Disparate Interfaces
SQL syntax varies wildly from database to database, particularly when writing transactions. Because most of these "dialects" of SQL are not interoperable, it is extremely challenging to change the underlying database once development is under way. The tremendous expense of rewriting database queries is a significant reason why larger companies are locked into their existing database infrastructure and are unable to modernize them. **Why does the syntax of the query language have to depend on the underlying database?**

Schema provides a *uniform* interface for expressing and executing database transactions. This means, for example, that the same transaction will work without modification on MySQL, PostgreSQL, and Cassandra.

# Deficient Functionality
SQL lacks functionality that is common to most modern programming languages. Because SQL has no concept of important constructs like conditional branching, loops, and local variables, it is extremely difficult to express programs in SQL that are relatively straightforward in other languages. This has the effect of making SQL extremely difficult to correctly write and easily maintain. **Why can't SQL be as expressive and comprehensible as other programming languages?**

Schema's features include local variables, loops (While/For/Foreach), conditional branching (If/Else), references, secondary indices, json results, automatic memory management, and transaction rollback, many of which are difficult or impossible to express in SQL. An exhaustive enumeration of supported operations can be found in the [Appendix][5].

[1]: https://en.wikipedia.org/wiki/Database_schema
[2]: https://en.wikipedia.org/wiki/Spanner_(database)
[3]: https://en.wikipedia.org/wiki/Apache_Cassandra
[4]: https://en.wikipedia.org/wiki/Amazon_DynamoDB
[5]: https://github.com/ashwin153/schema/wiki/Appendix