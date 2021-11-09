`RETransform` is the basic building block of all GameObjects, they always contain one. 

Inherits from `REComponent`.

# Methods
## `RETransform:calculate_base_transform(joint)`
Returns a `Matrix4x4f`. Returns the reference pose for a specific joint relative to the transform's origin (in local transform space).