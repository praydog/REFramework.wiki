Type descriptor for objects in the RE Engine. 

Returned from things like `REManagedObject:get_type_definition()` or `sdk.find_type_definition(name)`

## Methods
### `self:get_method(name)`
Returns an `REMethodDefinition`. To be used in things like `sdk.hook`.

### `self:get_methods()`
Returns a list of `REMethodDefinition`

Filters out methods that are potentially just stubs or null.

### `self:get_parent_type()`
Returns the `RETypeDefinition` this type inherits from.

### `self:get_runtime_type()`
Returns a `System.Type`. Useful for methods that require this. Equivalent to `typeof` in C#.

### `self:create_instance()`
Returns an `REManagedObject`.