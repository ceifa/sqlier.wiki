# File-Based Database Connections
If you would like, you can (instead of [sqlier.Initialize](https://github.com/ceifa/sqlier/wiki/Library-Reference#sqlierinitialize)), create a `.json` file in `sqlier/database/` with your information

## File Connection Information
- File name (excluding the `.json`) is the database name, aka the first argument passed to [sqlier.Initialize](https://github.com/ceifa/sqlier/wiki/Library-Reference#sqlierinitialize)
- JSON inside the file must have a key called `driver`, this is the same as the second argument (see [Drivers](https://github.com/ceifa/sqlier/wiki/Drivers))
- Every other key is the same as `conninfo`