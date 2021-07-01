## Explaination
Sqlier has builtin support for [util.Promise](https://gist.github.com/ceifa/766ffadf3e95fce8e66ef4fafcefe08b), this allows you to do things in a semi-asynchronous way through coroutines

## Methods
These methods are only available when `util.Promise` is enabled

All of these methods return a [Promise](https://gist.github.com/ceifa/766ffadf3e95fce8e66ef4fafcefe08b#file-promises-lua-L8) object

- `Model:getAsync(identity, callback)`
- `Model:findAsync(filter, callback)`
- `Model:filterAsync(filter, callback)`
- `ModelInstance:saveAsync()`
- `ModelInstance:deleteAsync()`

