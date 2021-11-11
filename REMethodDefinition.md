Method descriptor.

## Methods
### `self:get_name()`

### `self:get_return_type()`
Returns an `RETypeDefinition*`.

### `self:get_function()`
Returns a `void*`. Pointer to the actual function in memory.

### `self:get_declaring_type()`
Returns an `RETypeDefinition*` corresponding to the class/type that declared this method.

### `self:get_num_params()`
Returns the number of parameters required to call the function.

### `self:is_static()`

### `self:call(obj, args...)`
Equivalent to calling `obj:call(args...)`