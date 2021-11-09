## `sdk.game_namespace`
## `sdk.get_thread_context()`
## `sdk.get_native_singleton(name)`
## `sdk.get_managed_singleton(name)`
## `sdk.find_type_definition(name)`
## `sdk.call_native_func(object, type_definition, method_name, args...)`
## `sdk.call_object_func(managed_object, method_name, args...)`
## `sdk.get_native_field(object, type_definition, field_name)`
## `sdk.set_native_field(managed_object, field_name, value)`
## `sdk.get_primary_camera()`
## `sdk.hook(method_definition, pre_function, post_function)`
pre_function and post_function looks like so:
```
function pre_function(args)
end

function post_function(retval)
    return retval
end
```