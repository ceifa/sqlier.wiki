# Drivers
## Default Drivers
- `mysqloo`: Requires the [MySQLOO](https://github.com/FredyH/MySQLOO) Module, Also requires `conninfo`
- `sqlite`: No requirements, uses builtin SQL
- `file`: Uses files to store data instead of SQL

## Driver Creation

**I highly recommend you use SQLite as an example**

1. Create a file in `sqlier/drivers/`, this files name will be the name of your driver (aka `sqlier/drivers/mysqloo`)
2. From that file return a table with the following methods
    - `initialize()`: Called when driver is included
    - `validateSchema(table schema)`: Called when the schema needs to be validated,
    - `query(string query, function callback)`: Called when the user makes a query, do your interfacing here
    - `get(table schema, string identity, function callback(data))`: Same as Model:get(identity, callback)
    - `find(table schema, string filter, function callback(table data))`: Same as Model:find(filter, callback)
    - `filter(table schema, string filter, function callback(table data))`: Same as Model:filter(filter, callback)
    - `update(table schema, table object, function callback)`: Updates an object
    - `increment(table schema, table object, function callback)`: Increments an object
    - `decrement(table schema, table object, function callback)`: Decrements an object
    - `delete(table schema, table identity, function callback(table identity))`: Deletes an object from the schema table
    - `insert(table schema, table object, function callback(last_insert_rowid))`: Inserts a value into the schema table
 3. Done :)