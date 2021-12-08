Container for unknown ValueTypes.

## Methods
### `self:call(name, args...)`
### `self:get_field(name)`
### `self:set_field(name, value)`
Note that this does not change anything in-game. `Bytes` is just a local copy.

You'll need to pass the `Bytes` somewhere that would make use of the changed data.
### `self:byte()`
### `self:word()`
### `self:dword()`
### `self:qword()`
### `self:address()`
### `self:get_type_definition()`
### `self.type`
### `self.data`
`std::vector<uint8_t>`