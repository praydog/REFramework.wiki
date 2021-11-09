Type descriptor for objects in the RE Engine. 

Returned from things like `REManagedObject:get_type_definition()` or `sdk.find_type_definition(name)`

# Methods
## `RETypeDefinition:get_method(name)`
Returns an `REMethodDefinition`. To be used in things like `sdk.hook`.