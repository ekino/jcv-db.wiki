## Database connection

For each of your assertions, you can define a connection to a database, to specify on which database the assertion will be made. If you use the same database for several assertion,
you should use [Builder](Builder.md) to avoid too high connection number to the same database.

### JDBC

```java
assertThatQuery("SELECT id, code, label FROM table_test")
     .using(DriverManager.getConnection("jdbc://localhost:5432/database-name", "username", "password"))
     .isValidAgainst(loadFile("table_currency_expected.json"));
```

### Cassandra

CQL : 
```java
assertThatCollection("select * from cassandra_table_type")
     .using(new CassandraDataSource("cassandra_dc_test", "localhost", 5425))
     .isValidAgainst(loadFile("table_currency_expected.json"));
```

Query Builder :
```java
assertThatCollection(QueryBuilder.selectFrom("cassandratest", "cassandra_table_type").all())
     .using(new CassandraDataSource("cassandra_dc_test", "localhost", 5425))
     .isValidAgainst(loadFile("table_currency_expected.json"));
```

