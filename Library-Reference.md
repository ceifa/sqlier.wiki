# Functions
### sqlier.Initialize
1. `string` `name`: Identifier for the database
2. `string` `driver`: Driver to be used, see drivers section
3. `optional` `table` `conninfo`: Connection information, accepts the following:
    - `string` `address`: Host Address
    - `string` `port`: Port to connect with
    - `string` `database`: Database name
    - `string` `user`: User Name
    - `string` `password`: User Password

#### **Example**
For Builtin SQLite
```lua
sqlier.Initialize("db_example", "sqlite")
```

For External MySQLoo 
```lua
sqlier.Initialize("db_example", "mysqloo", {
    address = "127.0.0.1",
    port = "3306",
    database = "db_example_database",
    user = "username",
    pass = "pass"
})
```