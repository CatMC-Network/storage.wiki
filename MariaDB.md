# MariaDB

The `storage-mariadb` module provides a simple way to interact with a MariaDB database.

### Usage

```java
// Initialize the MariaDB connection
MariaDB mariadb = new MariaDB("localhost", 3306, "mydatabase", "user", "password", true);
mariadb.init();

// Get a connection
Connection connection = mariadb.getConnection();

// ... perform operations with the connection

// Close the connection
mariadb.end();