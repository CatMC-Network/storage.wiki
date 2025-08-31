# PostgreSQL

The `storage-postgres` module provides a simple way to interact with a PostgreSQL database.

### Usage

```java
// Initialize the PostgreSQL connection
Postgres postgres = new Postgres("localhost", 5432, "mydatabase", "user", "password", true);
postgres.init();

// Get a connection
Connection connection = postgres.getConnection();

// ... perform operations with the connection

// Close the connection
postgres.end();