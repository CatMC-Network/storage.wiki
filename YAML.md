# YAML

The `storage-yml` module provides a simple way to interact with YAML files.

### Usage

```java
// Initialize the YAML handler
Yml yml = new Yml("config.yml");
yml.load();

// Get the data
Map<String, Object> data = yml.getData();

// ... perform operations with the data

// Save the data
yml.save();