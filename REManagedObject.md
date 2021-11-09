REManagedObjects are the basic building blocks of most types in the engine (unless they're native types).

They are returned from methods like:
* `sdk.call_native_func`
* `sdk.call_object_func`
* `sdk.get_managed_singleton`
* `REManagedObject:call`

Example usage:
```

```

## Methods
### `self:call(method_name, args...)`
Return value is dependent on the method's return type. Wrapper over `sdk.call_object_func`.
### `self:get_type_definition()`
Returns an `RETypeDefinition*`.
### `self:get_field(name)`
Return type is dependent on the field type.
### `self:set_field(name, value)`
### `self:get_address()`