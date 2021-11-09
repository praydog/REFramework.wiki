REManagedObjects are returned from methods like `sdk.get_managed_singleton`, or even a result from `REManagedObject:call`.

Example usage:
```

```

# Methods
## `REManagedObject:call(method_name, args...)`
Return value is dependent on the method's return type. Wrapper over `sdk.call_object_func`.
## `REManagedObject:get_type_definition()`
Returns an `RETypeDefinition*`.
## `REManagedObject:get_field(name)`
Return type is dependent on the field type.
## `REManagedObject:set_field(name, value)`
## `REManagedObject:get_address()`