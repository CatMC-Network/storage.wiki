# MySQL

The `storage-mysql` module provides a simple way to interact with a MySQL database.

### Usage

```java
// Initialize the MySQL connection
MySQL mysql = new MySQL("localhost", 3306, "mydatabase", "user", "password", true);
mysql.init();

// Get a connection
Connection connection = mysql.getConnection();

// ... perform operations with the connection

// Close the connection
mysql.end();