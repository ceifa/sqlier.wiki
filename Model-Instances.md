## What are ModelInstances
ModelInstances are created whenever you call a [Model](https://github.com/ceifa/sqlier/wiki/Models) object, basically a row

## Methods
- `ModelInstance:save(function callback)`: Saves the current instance into the database 
- `ModelInstance:delete(function callback)`: Deletes the current instance from the database and marks itself deleted 
- `ModelInstance:deleted()`: Returns if the current instance is deleted (**ONLY AVAILABLE ONCE THE OBJECT IS DELETED ITSELF**)