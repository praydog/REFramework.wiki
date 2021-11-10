Easy-to-use wrapper over `System.Array`. Functions calls that return arrays or objects will automatically get converted to `SystemArray` types if eligible.

Inherits from `REManagedObject`.

## Methods
### `self:get_elements()`
Returns the array's elements as a lua table.
### `self:get_element(index)`
### `self:get_size()`

## Meta-methods
### `SystemArray[]`
Wrapper for `self:get_element(index)`